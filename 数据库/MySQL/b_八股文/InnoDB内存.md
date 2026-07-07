# InnoDB 内存结构

> 梳理 InnoDB 的内存架构：Buffer Pool 的缓存内容与内部管理、Change Buffer / 自适应哈希索引 / Log Buffer 等组件，以及进程内存与内核内存的边界、InnoDB 为何自建 Buffer Pool 而不直接依赖 OS Page Cache。整理自 [MySQL 8.0 Reference Manual - InnoDB Buffer Pool](https://dev.mysql.com/doc/refman/8.0/en/innodb-buffer-pool.html)、[InnoDB In-Memory Structures](https://dev.mysql.com/doc/refman/8.0/en/innodb-in-memory-structures.html) 以及 Linux 内存管理相关资料。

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
  - [四、进程内存 vs 内核内存](#四进程内存-vs-内核内存)
    - [4.1 虚拟地址空间划分](#41-虚拟地址空间划分)
    - [4.2 逐项对比](#42-逐项对比)
    - [4.3 用户态 / 内核态切换](#43-用户态--内核态切换)
  - [五、为什么 InnoDB 自建 Buffer Pool](#五为什么-innodb-自建-buffer-pool)
    - [5.1 三块内存要分清](#51-三块内存要分清)
    - [5.2 内核 Page Cache 的局限](#52-内核-page-cache-的局限)
    - [5.3 直接用 Page Cache 的问题](#53-直接用-page-cache-的问题)
    - [5.4 InnoDB vs PostgreSQL](#54-innodb-vs-postgresql)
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

### 5.2 内核 Page Cache 的局限

内核的 page cache、预读、刷盘时机都为**通用负载**设计，把所有文件一视同仁。而数据库对自己的页有精确认知，能做内核做不到的优化：

1. **更聪明的淘汰算法**：内核用通用 LRU 变体，全表扫描会用"一次性页"污染缓存、挤掉热点。InnoDB 用**改良 LRU（young/old 两段）**——新页先进 old 区，一段时间后再次被访问才晋升 young 区，全表扫描的一次性页待在 old 区很快被淘汰，不冲刷热点。
2. **缓存"解析后的结构"**：Buffer Pool 里的页挂着 InnoDB 元数据——B+ 树节点指针、**自适应哈希索引（AHI）**、**change buffer**（非唯一二级索引修改先缓存后合并）。这些都是 InnoDB 层概念，page cache 只认"文件第几字节块"。
3. **精确控制刷盘顺序（正确性）**：WAL 要求"redo 先落盘、数据页后落盘"。若交给内核，内核可能在 redo 未落盘时就刷了数据页，破坏 crash-safe。自管 Buffer Pool 才能保证"flush 数据页前，对应 redo 一定已 fsync"。

### 5.3 直接用 Page Cache 的问题

- **双重缓冲（double buffering）**：数据既在 Buffer Pool 又在 page cache，占两份内存。InnoDB 默认用 `O_DIRECT`（`innodb_flush_method=O_DIRECT`）**绕过 page cache**，直接读写磁盘避免浪费——这恰恰说明它不想要内核那层缓存。
- **刷盘不可控 → 延迟抖动**：内核 writeback 会攒一批脏页统一刷，可能突然刷一大坨造成 I/O 尖峰。InnoDB 自控可平滑后台刷脏页（`innodb_io_capacity` 控速），延迟更可预测。

### 5.4 InnoDB vs PostgreSQL

两种缓存哲学各有取舍：

| | InnoDB（自管为主） | PostgreSQL（依赖内核） |
|---|---|---|
| 缓存控制 | 精细，自己说了算 | 部分交给内核 |
| 内存利用 | 用 O_DIRECT 避免双缓冲 | 可能双重缓冲 |
| 复杂度 | 数据库层更重 | 更简单，借力内核 |
| 淘汰策略 | 数据库定制 | 通用内核策略 |

PG 用较小的 `shared_buffers`，主动依赖 OS page cache 做二级缓存，理由是"别跟内核抢内存管理"。

---

## 六、调优与工程实践

- **`innodb_buffer_pool_size` 是最重要的参数**：通常设为物理内存的 60%~80%。因为 InnoDB 用 O_DIRECT 绕过 page cache，不用给内核留太多缓存空间。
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
- [PostgreSQL Documentation - Resource Consumption (shared_buffers)](https://www.postgresql.org/docs/current/runtime-config-resource.html)
