# InnoDB 内存结构

> 梳理 InnoDB 的内存架构：Buffer Pool 的缓存内容与内部管理、Change Buffer / 自适应哈希索引 / Log Buffer 等组件，以及进程内存与内核内存的边界、InnoDB 为何自建 Buffer Pool 而不直接依赖 OS Page Cache、`innodb_flush_method` 与 O_DIRECT 到底绕过了什么。整理自 [MySQL 8.0 Reference Manual - InnoDB Buffer Pool](https://dev.mysql.com/doc/refman/8.0/en/innodb-buffer-pool.html)、[InnoDB In-Memory Structures](https://dev.mysql.com/doc/refman/8.0/en/innodb-in-memory-structures.html) 以及 Linux 内存管理相关资料。

## 目录

- [InnoDB 内存结构](#innodb-内存结构)
  - [目录](#目录)
  - [一、内存整体架构](#一内存整体架构)
  - [二、Buffer Pool（缓冲池）](#二buffer-pool缓冲池)
    - [2.1 缓存了什么](#21-缓存了什么)
    - [2.2 内部管理：三个链表](#22-内部管理三个链表)
    - [2.3 改良 LRU（young / old 两段）](#23-改良-lruyoung--old-两段)
    - [2.4 预读（read-ahead）](#24-预读read-ahead)
    - [2.5 缓冲池实例与 chunk](#25-缓冲池实例与-chunk)
  - [三、其他内存组件](#三其他内存组件)
    - [3.1 Change Buffer（变更缓冲）](#31-change-buffer变更缓冲)
    - [3.2 自适应哈希索引（AHI）](#32-自适应哈希索引ahi)
    - [3.3 Log Buffer（日志缓冲）](#33-log-buffer日志缓冲)
    - [3.4 Log Buffer 为什么不缓存 binlog](#34-log-buffer-为什么不缓存-binlog)
  - [四、进程内存 vs 内核内存](#四进程内存-vs-内核内存)
    - [4.1 虚拟地址空间划分](#41-虚拟地址空间划分)
    - [4.2 逐项对比](#42-逐项对比)
    - [4.3 用户态 / 内核态切换](#43-用户态--内核态切换)
  - [五、为什么 InnoDB 自建 Buffer Pool](#五为什么-innodb-自建-buffer-pool)
    - [5.1 三块内存要分清](#51-三块内存要分清)
    - [5.2 内核 Page Cache 的局限](#52-内核-page-cache-的局限)
    - [5.3 直接用 Page Cache 的问题](#53-直接用-page-cache-的问题)
    - [5.4 innodb\_flush\_method：到底绕不绕过 Page Cache](#54-innodb_flush_method到底绕不绕过-page-cache)
    - [5.5 为什么数据文件能用 O\_DIRECT，redo log 却不用](#55-为什么数据文件能用-o_directredo-log-却不用)
    - [5.6 InnoDB vs PostgreSQL](#56-innodb-vs-postgresql)
  - [六、调优与工程实践](#六调优与工程实践)
  - [参考资料](#参考资料)

---

## 一、内存整体架构

InnoDB 的内存结构主要分为两大块，配合磁盘上的表空间、Redo/Undo 日志共同工作：

```
                  InnoDB 内存结构
┌───────────────────────────────────────────────┐
│  Buffer Pool（缓冲池，占绝大部分内存）           │
│    ├─ 数据页 / 索引页（16KB）                    │
│    ├─ Change Buffer（变更缓冲）                  │
│    ├─ 自适应哈希索引（AHI）                      │
│    └─ 锁信息、数据字典等                          │
├───────────────────────────────────────────────┤
│  Log Buffer（日志缓冲）                          │
│    └─ 尚未刷盘的 Redo Log 记录                   │
└───────────────────────────────────────────────┘
             │ 刷盘
             ▼
       磁盘：表空间(.ibd) / Redo Log / Undo Log
```

- **Buffer Pool**：缓存表数据和索引页，是 InnoDB 性能的关键，读写都尽量在内存完成。
- **Log Buffer**：暂存尚未落盘的 Redo Log（详见《Redo Log 机制》一篇）。

## 二、Buffer Pool（缓冲池）

### 2.1 缓存了什么

Buffer Pool 是一块常驻内存区域，缓存 InnoDB 访问过的**页（page，默认 16KB）**，避免每次读写都访问磁盘：

- **数据页 / 索引页**：表的行数据、B+ 树索引节点。
- **Undo 页**：回滚段数据。
- **Change Buffer**：对二级索引的修改缓存。
- **自适应哈希索引（AHI）**：热点页的哈希加速结构。
- **锁信息、数据字典**等元数据。

修改数据时先改 Buffer Pool 里的页（形成**脏页 dirty page**），再由后台线程异步刷盘，把随机写延迟与事务提交解耦。

### 2.2 内部管理：三个链表

Buffer Pool 用三条逻辑链表管理这些页：

| 链表 | 作用 |
|------|------|
| **Free List** | 空闲页链表，记录还未使用的缓存页 |
| **LRU List** | 已使用的页，按访问热度排序，决定淘汰谁 |
| **Flush List** | 脏页链表，记录被修改、待刷盘的页（按最早修改的 LSN 排序） |

读一个页时优先从 Free List 拿空闲页装载；Free List 空了就从 LRU List 尾部淘汰一个页（若是脏页需先刷盘）。

### 2.3 改良 LRU（young / old 两段）

朴素 LRU 有个致命问题：**全表扫描 / 预读**会一次性读入大量"只用一次"的页，把真正的热点页从链表头挤到尾部淘汰掉，造成**缓存污染**。

InnoDB 用**分段 LRU** 解决：

```
LRU List
┌──────────────── young 区（约 5/8）────────────────┬─── old 区（约 3/8）───┐
│  热点页，频繁访问                                  │  新读入的页先放这里    │
└───────────────────────────────────────────────────┴───────────────────────┘
       ▲ 晋升                                              │ 头部
       └──────────────────────────────────────────────────┘
```

- 新读入的页先插入 **old 区头部**，而非整个链表头部。
- 只有页在 old 区停留超过 `innodb_old_blocks_time`（默认 1000ms）**且再次被访问**，才晋升到 young 区。
- 全表扫描产生的"一次性页"只在 old 区短暂停留，很快被淘汰，**不冲刷 young 区热点**。

相关参数：`innodb_old_blocks_pct`（old 区占比，默认 37%）、`innodb_old_blocks_time`。

### 2.4 预读（read-ahead）

InnoDB 预测将要用到的页，提前异步读入 Buffer Pool：

- **线性预读（linear read-ahead）**：由 `innodb_read_ahead_threshold` 控制，一个 extent（64 页）中被顺序访问的页数超过阈值时，预读下一个 extent。
- **随机预读（random read-ahead）**：同一 extent 中已有足够多页在 Buffer Pool 时，预读该 extent 剩余页（默认关闭，`innodb_random_read_ahead`）。

### 2.5 缓冲池实例与 chunk

- **多实例（`innodb_buffer_pool_instances`）**：把 Buffer Pool 切成多个独立实例，各自有自己的链表和 mutex，**降低并发锁争用**。仅当总大小 ≥ 1GB 时生效。
- **chunk（`innodb_buffer_pool_chunk_size`）**：Buffer Pool 以 chunk 为单位分配，支持运行时**在线调整** `innodb_buffer_pool_size`（无需重启）。

---

## 三、其他内存组件

### 3.1 Change Buffer（变更缓冲）

针对**非唯一二级索引**页的写优化。当修改的二级索引页不在 Buffer Pool 时，InnoDB 不立即从磁盘读入，而是把变更（INSERT/UPDATE/DELETE）缓存到 Change Buffer，等该页因其他原因被读入时再**合并（merge）**。

- **为什么只对二级索引**：聚簇索引（主键）通常有序、插入接近顺序；而二级索引往往随机，若每次都读盘代价高。
- **为什么必须非唯一**：唯一索引插入前要检查唯一性，必须读页判断是否冲突，无法省掉这次读盘，也就无法缓冲。
- 相关参数：`innodb_change_buffering`（缓冲哪些操作）、`innodb_change_buffer_max_size`（占 Buffer Pool 比例上限，默认 25%）。

### 3.2 自适应哈希索引（AHI）

InnoDB 监控索引查找模式，对**频繁访问**的页自动构建哈希索引，把"B+ 树多层查找"变成"哈希一次定位"，加速等值查询。

- 完全自动、无需干预，由 `innodb_adaptive_hash_index` 控制开关。
- 适合等值查询多的场景；若是大量范围扫描或写密集，AHI 维护开销可能反而拖累性能，此时可关闭。

### 3.3 Log Buffer（日志缓冲）

暂存尚未刷盘的 Redo Log 记录，由 `innodb_log_buffer_size` 控制（默认 16MB）。大事务或高并发写场景调大它，可减少刷盘频率。刷盘时机由 `innodb_flush_log_at_trx_commit` 决定（详见《Redo Log 机制》）。

### 3.4 Log Buffer 为什么不缓存 binlog

Log Buffer 只服务 redo log。binlog 有自己的缓存——**binlog cache**（`binlog_cache_size`，超出后溢出到临时文件）。两者不共用一块内存，原因不只是"分层不同"这一条。

**1. 分层归属**

redo log 是 InnoDB 私有的（MyISAM 就没有），binlog 在 Server 层、所有引擎共用。binlog 写进 InnoDB 的内存结构，插件式引擎架构就破了。

**2. 缓存作用域相反（最本质的一条）**

| | Log Buffer | binlog cache |
|---|---|---|
| 归属 | **全局共享**一块内存 | **每个会话线程私有** |
| 多事务的记录 | 按 LSN 顺序**交叉写入**，不区分事务 | 一个事务的 events **必须连续**，中间不能插进别人的 |
| 何时写文件 | 随时（后台线程 / buffer 过半 / 每秒） | 只在事务提交时一次性 write |

一个要求交叉、一个禁止交叉，内存结构没法统一。binlog 必须先在线程私有缓存里攒齐整个事务，才能保证写进文件的 event 序列是按事务成块的。

**3. 刷盘时机不能一致**

redo 允许在事务**尚未提交**时就落盘——它幂等，恢复时重放完再靠 undo 回滚即可（见《Redo Log 机制》崩溃恢复一节）。而 binlog 在事务提交前**绝不能落盘**：一旦落了盘、事务又回滚，从库收到了主库没有的变更，主从直接不一致。

共用 buffer 就意味着 redo 的提前刷盘会把未提交事务的 binlog 一起带下去。

**4. 持久化强度要独立可调**

`innodb_flush_log_at_trx_commit` 管 redo、`sync_binlog` 管 binlog，两者正交。共用一块 buffer 就没法分别控制。

两者在日志形态（物理 vs 逻辑）、写入方式（循环覆写 vs 追加）、保留周期上的差异，以及提交时如何用两阶段提交协调，见《Redo Log 机制》§8.1、§8.2。

---

## 四、进程内存 vs 内核内存

理解 InnoDB 为什么自建缓存，先要分清"MySQL 自己的内存"和"操作系统内核的内存"是两回事。

### 4.1 虚拟地址空间划分

每个进程都有独立的**虚拟地址空间**，被划分成两半：

```
高地址
┌─────────────────────┐
│   内核空间           │  ← 所有进程共享同一份
│   (kernel space)    │     内核代码/数据/内核栈，用户态不能直接访问
├─────────────────────┤  ← 分界线
│   用户空间           │
│   (user space)      │  ← 每个进程独立、私有
│   栈 / 堆 / 代码段    │     进程自己的内存
└─────────────────────┘
低地址
```

### 4.2 逐项对比

| 维度 | 进程内存（用户态） | 内核内存（内核态） |
|------|-------------------|-------------------|
| **归属** | 每个进程私有、独立 | 全系统共享一份 |
| **隔离性** | 进程 A 看不到进程 B 的内存 | 所有进程映射同一块物理内核内存 |
| **访问权限** | CPU 处于用户态（ring 3） | 仅 CPU 处于内核态（ring 0）才能访问 |
| **谁在用** | 程序代码、变量、堆栈（如 MySQL 的 Buffer Pool） | 内核代码、驱动、page cache、内核数据结构 |
| **崩溃影响** | 进程挂了不影响系统 | 内核崩溃 = 整机宕机（kernel panic） |
| **可换出** | 可被换到 swap | 大部分常驻，不可换出 |

### 4.3 用户态 / 内核态切换

用户程序**不能直接**访问内核内存。要用内核功能（读文件、发网络包、分配内存），必须通过**系统调用（syscall）**触发一次"用户态 → 内核态"切换：

```
应用程序 (用户态)
    │ 调用 write() 系统调用
    ▼
CPU 切换到内核态 (ring 0)  ← 有开销（上下文切换、权限检查）
    │
    ▼
内核代码执行，把数据拷进 OS page cache（内核内存）
    │
    ▼
返回用户态，继续执行
```

**为什么这么设计**：安全与稳定性。若用户程序能随意读写内核内存，一个 bug 或恶意程序就能篡改内核、读别的进程数据、搞垮系统。硬件层面（CPU 特权级 + MMU 页表权限位）强制隔离，用户态越权访问会直接触发 segfault。

---

## 五、为什么 InnoDB 自建 Buffer Pool

### 5.1 三块内存要分清

一个常见混淆点：Redo Log Buffer、Buffer Pool、OS Page Cache 是**三块不同的内存**，且 Redo 与数据页走**两条独立的 I/O 链路**。

```
MySQL 进程内存（用户态）              内核内存（内核态）        磁盘
┌─────────────────────────┐        ┌──────────────┐      ┌────────────┐
│ ① redo log buffer       │─write→ │ OS page cache│─fsync→│ redo 文件   │
│    (redo 日志记录)       │        │  (redo 部分) │      │(ib_logfile) │
│                         │        └──────────────┘      └────────────┘
│ ② Buffer Pool           │        ┌──────────────┐      ┌────────────┐
│    (数据页/脏页 16KB)    │─write→ │ OS page cache│─fsync→│ 数据文件    │
│                         │        │  (数据页部分) │      │  (.ibd)    │
└─────────────────────────┘        └──────────────┘      └────────────┘
```

- **redo log buffer / Buffer Pool**：在 MySQL 进程的**用户态内存**里，MySQL 自己管理，别的进程看不到。
- **OS page cache**：在**内核内存**里，所有进程读写文件都共用，由 Linux 内核统一管理。**≠ MySQL 数据页**。
- **两条链路分开的意义**（WAL）：redo 写是顺序 I/O，事务提交时同步刷，保证不丢数据；数据页刷盘是随机 I/O，异步延迟做（后台线程 / checkpoint）。提交时只需保证 redo 落盘，数据页慢慢刷，崩溃后用 redo 重放。

> 上图画的是**默认（`innodb_flush_method=fsync`）**路径——两条链路都过 page cache。数据页那条链路是否绕过 page cache 取决于 `innodb_flush_method`，见 [5.4](#54-innodb_flush_method到底绕不绕过-page-cache)。

### 5.2 内核 Page Cache 的局限

内核的 page cache、预读、刷盘时机都为**通用负载**设计，把所有文件一视同仁。而数据库对自己的页有精确认知，能做内核做不到的优化：

1. **更聪明的淘汰算法**：内核用通用 LRU 变体，全表扫描会用"一次性页"污染缓存、挤掉热点。InnoDB 用**改良 LRU（young/old 两段）**——新页先进 old 区，一段时间后再次被访问才晋升 young 区，全表扫描的一次性页待在 old 区很快被淘汰，不冲刷热点。
2. **缓存"解析后的结构"**：Buffer Pool 里的页挂着 InnoDB 元数据——B+ 树节点指针、**自适应哈希索引（AHI）**、**change buffer**（非唯一二级索引修改先缓存后合并）。这些都是 InnoDB 层概念，page cache 只认"文件第几字节块"。
3. **精确控制刷盘顺序（正确性）**：WAL 要求"redo 先落盘、数据页后落盘"。若交给内核，内核可能在 redo 未落盘时就刷了数据页，破坏 crash-safe。自管 Buffer Pool 才能保证"flush 数据页前，对应 redo 一定已 fsync"。

### 5.3 直接用 Page Cache 的问题

- **双重缓冲（double buffering）**：同一个 16KB 页既在 Buffer Pool 又在 page cache，占两份内存；而且 page cache 的 LRU 跟 InnoDB 的想法不一致，反而干扰。配 `innodb_flush_method=O_DIRECT` 可以**绕过 page cache** 消除这份重复——这恰恰说明 InnoDB 不想要内核那层缓存。
- **刷盘不可控 → 延迟抖动**：内核 writeback 会攒一批脏页统一刷，可能突然刷一大坨造成 I/O 尖峰。InnoDB 自控可平滑后台刷脏页（`innodb_io_capacity` 控速），延迟更可预测。

### 5.4 innodb_flush_method：到底绕不绕过 Page Cache

"InnoDB 自己管缓存和刷盘"容易被理解成"它不受 OS page cache 影响"，这是**错的**。自建 Buffer Pool 只是多了一层缓存，InnoDB 写文件走的仍是普通 `write()`，数据默认还是先进 page cache。真正决定绕不绕过的是 `innodb_flush_method`。

默认路径：

```
Buffer Pool 脏页 --write()--> OS Page Cache --fsync()--> 磁盘
                                                （盘/RAID 卡还可能有自己的写缓存）
```

`write()` 返回时数据只在内核内存里，靠 `fsync()` 才真正落盘——这也是 `innodb_flush_log_at_trx_commit=1` 和 `sync_binlog=1` 能保证持久化的前提。

**O_DIRECT 是什么**

`O_DIRECT` 是 Linux `open()` 的标志位，含义是"这个文件的 I/O 绕过内核页缓存，直接在用户态缓冲区和块设备之间传输"：

```c
int fd = open("data.ibd", O_RDWR | O_DIRECT);
```

普通 `write()` 是把用户 buffer **拷贝**到 page cache 的页里、标脏就返回，落盘由 writeback 异步做。带 `O_DIRECT` 时内核走另一条实现路径（`->direct_IO` 而非 `->write_begin/write_end`）：不分配 page cache 页，而是把**用户态那块内存本身** pin 住交给块层做 DMA，设备直接从它搬数据。所以"绕过"不是加了个开关跳过查缓存，而是换了一整套 direct I/O 实现。

代价是三个**对齐**要求（不满足直接返 `EINVAL`）：

1. 用户缓冲区**地址**按块大小对齐 → 得用 `posix_memalign()`，不能 `malloc()`
2. 传输**长度**是块大小整数倍
3. 文件**偏移量**是块大小整数倍

InnoDB 天生满足：页固定 16KB、按页号定位，偏移必然是 16KB 的倍数。这也是数据库特别适合 O_DIRECT、而普通应用用起来很别扭的原因。

**四个取值的实际行为**

| 值 | 数据文件 | redo log 文件 |
|---|---|---|
| `fsync` | `write` + `fsync`（过 page cache） | `write` + `fsync` |
| `O_DSYNC` | `write` + `fsync` | 以 `O_SYNC` 打开，写即同步 |
| `O_DIRECT` | **O_DIRECT 绕过 page cache**，仍调 `fsync`（刷元数据） | `write` + `fsync`（**不绕过**） |
| `O_DIRECT_NO_FSYNC` | O_DIRECT，且省掉数据写后的 `fsync` | `write` + `fsync` |

两个容易记错的点：

1. **`O_DIRECT` 只作用于数据文件（`.ibd`/`ibdata`），redo log 始终过 page cache + fsync。** 原因见 [5.6](#56-为什么数据文件能用-o_directredo-log-却不用)。
2. **`O_DIRECT` ≠ 不用 fsync。** 文件大小、块分配这些**元数据**变更还得 fsync 才落盘，所以 `innodb_flush_method=O_DIRECT` 依然会调 fsync。`O_DIRECT_NO_FSYNC` 是省掉数据写后那次 fsync，但 8.0.14 起 InnoDB 在创建文件、扩展文件、关闭文件时仍会 fsync，避免元数据丢失。

MySQL 8.0 在 Linux 上默认是 `fsync`；8.4 起默认改为 `O_DIRECT_NO_FSYNC`（不支持时回退）。用 O_DIRECT 系的前提是 **Buffer Pool 足够大**，否则少了 page cache 兜底，读性能会掉。

**还有几层 InnoDB 管不到的**

- **设备写缓存**：`fsync()` 返回不代表数据在盘片/闪存上，得靠带电池的 RAID BBU 或支持 FUA 的盘。
- **预读叠加**：不绕过时，InnoDB 自己的 linear/random read-ahead 和内核预读同时生效，可能读进一堆没用的页。
- **写对齐**：`innodb_log_write_ahead_size` 就是为了避免写 redo 时块不对齐、导致文件系统做 read-modify-write。

一句话：**正确性由 fsync 保证，跟绕不绕 page cache 无关；O_DIRECT 解决的是内存重复占用和缓存替换权，而且只管数据文件。**

### 5.5 为什么数据文件能用 O_DIRECT，redo log 却不用

不是技术上做不到，是**收益小、代价大**，所以官方 MySQL 默认不做。

**1. 消除双重缓冲这个主要收益，对 redo log 不成立**

redo log 正常运行期间**从不读**（只在崩溃恢复时顺序读一遍），Buffer Pool 里也没有任何东西是它的副本，谈不上重复；文件大小固定且循环覆写，page cache 占用有上界（热点只有尾部几个页）。绕过它省不下多少内存，也拿不回什么调度权。

**2. 写入粒度不匹配——尾块反复重写（最实质的障碍）**

| | 数据文件 | redo log |
|---|---|---|
| 写入单位 | 固定 16KB 页 | 512 字节 log block，且**按当前 LSN 截断** |
| 偏移 | 页号 × 16KB，天然对齐 | 由 LSN 决定，通常落在块中间 |
| 同一位置重写 | 不会（一次刷完整页） | **会**，尾块要被写很多次 |

设想尾块只填了 100 字节，一次 commit 要求刷到该 LSN，就得把这个 512 字节的块写出去；接着又来 200 字节 redo，下次 commit 又写**同一个块**。一个块填满前可能被写十几次。

现在的盘物理扇区多是 4KB。O_DIRECT 下写 512 字节 → 设备/文件系统被迫做 **read-modify-write**（先读回 4KB、改掉那 512 字节、再写回），延迟翻倍。而缓冲 I/O 下这 4KB 页本来就在 page cache 里，内核直接整页写出，不用读。`innodb_log_write_ahead_size`（默认 8192）就是为缓解这个问题存在的——把写请求填充到不小于块大小以避免 read-on-write，但这是打补丁，不如让 page cache 天然吸收。

**3. redo 写在提交的同步关键路径上**

缓冲写的好处是 `write()` 进 page cache 就返回，极快，InnoDB 能频繁推进 `write_lsn`；真正的开销集中在 `fsync()`，而 fsync 可以被**组提交**摊薄到一批事务上。"已写入"和"已持久化"这两个状态解耦了才有优化空间。O_DIRECT 下每次 `write()` 都要等设备确认，这层解耦就没了。

顺带说：`innodb_flush_method=O_DSYNC` 恰好体现了对 log 文件的真实需求——想要的是**同步落盘**（`O_SYNC`），不是**绕过缓存**（`O_DIRECT`），两件事别混。

**4. 恢复时 page cache 反而有用**

崩溃恢复要顺序扫 redo log，内核预读正好帮上忙，O_DIRECT 会让这段变慢。

> Percona Server 提供了 `innodb_flush_method=ALL_O_DIRECT`，对数据文件和 log 文件都用 O_DIRECT，说明技术上做得到。但它有明确前置条件——需要配合调整 log block size 去匹配设备扇区，否则就撞上第 2 条的 RMW。官方 MySQL 权衡后认为默认不值得。

### 5.6 InnoDB vs PostgreSQL

两种缓存哲学各有取舍：

| | InnoDB（自管为主） | PostgreSQL（依赖内核） |
|---|---|---|
| 缓存控制 | 精细，自己说了算 | 部分交给内核 |
| 内存利用 | 可配 O_DIRECT 避免双缓冲 | 可能双重缓冲 |
| 复杂度 | 数据库层更重 | 更简单，借力内核 |
| 淘汰策略 | 数据库定制 | 通用内核策略 |

PG 用较小的 `shared_buffers`，主动依赖 OS page cache 做二级缓存，理由是"别跟内核抢内存管理"。

---

## 六、调优与工程实践

- **`innodb_buffer_pool_size` 是最重要的参数**：通常设为物理内存的 60%~80%。配了 O_DIRECT 绕过 page cache 后可以偏上限（不用给内核留太多缓存空间）；若用默认 `fsync`，则要给 page cache 留出余量。
- **缓冲池命中率**：通过 `SHOW ENGINE INNODB STATUS` 或 `information_schema.INNODB_BUFFER_POOL_STATS` 观察命中率（`Buffer pool hit rate`），命中率长期偏低说明内存不足或存在大量全表扫描。
- **多实例降争用**：内存较大时（≥1GB），设置 `innodb_buffer_pool_instances` 拆分实例，减少并发下的 mutex 争用。
- **预热避免冷启动**：`innodb_buffer_pool_dump_at_shutdown` / `innodb_buffer_pool_load_at_startup` 让重启后自动加载热点页，避免冷缓存导致的性能抖动。
- **警惕缓存污染**：一次性大范围扫描、备份（`mysqldump`）可能冲刷缓存；分段 LRU 已缓解，但仍应关注 old 区参数。
- **内存统计视角**：`RSS`（进程实际物理内存）是用户态视角；page cache 算内核的，不计入进程堆内存，但会影响机器整体内存压力。

---

## 参考资料

- [MySQL 8.0 Reference Manual - InnoDB Buffer Pool](https://dev.mysql.com/doc/refman/8.0/en/innodb-buffer-pool.html)
- [MySQL 8.0 Reference Manual - InnoDB In-Memory Structures](https://dev.mysql.com/doc/refman/8.0/en/innodb-in-memory-structures.html)
- [MySQL 8.0 Reference Manual - Change Buffer](https://dev.mysql.com/doc/refman/8.0/en/innodb-change-buffer.html)
- [MySQL 8.0 Reference Manual - Adaptive Hash Index](https://dev.mysql.com/doc/refman/8.0/en/innodb-adaptive-hash.html)
- [MySQL 8.0 Reference Manual - innodb_flush_method](https://dev.mysql.com/doc/refman/8.0/en/innodb-parameters.html#sysvar_innodb_flush_method)
- [MySQL 8.0 Reference Manual - The Binary Log（binlog_cache_size）](https://dev.mysql.com/doc/refman/8.0/en/binary-log.html)
- [Linux man page - open(2)，O_DIRECT 语义与对齐要求](https://man7.org/linux/man-pages/man2/open.2.html)
- [PostgreSQL Documentation - Resource Consumption (shared_buffers)](https://www.postgresql.org/docs/current/runtime-config-resource.html)
