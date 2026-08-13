# Redo Log 机制

> InnoDB 保证事务持久性的核心机制。梳理 Redo Log 的作用、WAL 写入流程、物理结构、LSN 与 Checkpoint、刷盘策略、组提交与崩溃恢复，以及与 Undo Log / Binlog 的关系（两阶段提交）。整理自 [MySQL 8.0 Reference Manual - Redo Log](https://dev.mysql.com/doc/refman/8.0/en/innodb-redo-log.html)、[InnoDB Recovery](https://dev.mysql.com/doc/refman/8.0/en/innodb-recovery.html)。

## 目录

- [Redo Log 机制](#redo-log-机制)
  - [目录](#目录)
  - [一、是什么与为什么](#一是什么与为什么)
  - [二、WAL 写入流程](#二wal-写入流程)
  - [三、物理结构与循环写](#三物理结构与循环写)
  - [四、LSN 与 Checkpoint](#四lsn-与-checkpoint)
  - [五、刷盘策略：innodb\_flush\_log\_at\_trx\_commit](#五刷盘策略innodb_flush_log_at_trx_commit)
  - [六、组提交（Group Commit）](#六组提交group-commit)
  - [七、崩溃恢复](#七崩溃恢复)
  - [八、Redo Log vs Undo Log vs Binlog](#八redo-log-vs-undo-log-vs-binlog)
    - [8.1 三者对比](#81-三者对比)
    - [8.2 两阶段提交（2PC）](#82-两阶段提交2pc)
  - [九、调优与工程实践](#九调优与工程实践)
  - [参考资料](#参考资料)

---

## 一、是什么与为什么

Redo Log 是 InnoDB 保证事务 **持久性（Durability）** 的核心机制，记录的是"**物理层面对数据页做了什么修改**"（如：把表空间 X 的 Y 页 Z 偏移写入某值）。它是 **WAL（Write-Ahead Logging，预写日志）** 的实现，核心原则是：**先写日志，再写数据页**。

为什么需要它：InnoDB 修改数据不是直接刷盘，而是先改内存 Buffer Pool 中的**脏页**。若此时崩溃，未落盘的脏页就丢了。有了 Redo Log，崩溃重启后可以用它把"已提交但未刷盘"的修改**重放**回来，做到 crash-safe。

它解决的核心矛盾：数据页刷盘是**随机 I/O**、慢；若每次提交都同步刷数据页，性能极差。Redo Log 用**顺序 I/O** 记录修改，把"保证不丢"和"数据页慢慢刷"解耦——提交时只要 redo 落盘即可，数据页可以延迟异步刷。

## 二、WAL 写入流程

事务修改数据时，Redo 的落盘路径分三级（对应内存 → 内核 → 磁盘）：

```
事务修改数据（改 Buffer Pool 脏页）
   → 写 redo log buffer（MySQL 进程内存）
   → write() 刷到 OS page cache（内核内存）
   → fsync() 到磁盘 redo log 文件（ib_logfile / #innodb_redo）
```

> 注意：这里刷到的 OS page cache 是**内核给 redo 文件用的缓存**，不是 MySQL 内存里的数据页。数据页在 Buffer Pool 里，走的是另一条独立的刷盘链路（详见《InnoDB 内存结构》）。

一条 redo 记录的粒度是"对某个页的某处做了什么改动"（physical + logical 混合，称为 physiological logging），保证幂等——重放多次结果一致。

## 三、物理结构与循环写

Redo Log 由固定大小的文件组成，**循环写（ring buffer）**：

```
       ┌──────────────────────────────────────┐
       │  ib_logfile0        ib_logfile1  ...  │  （MySQL 8.0.30 后为 #innodb_redo 目录）
       └──────────────────────────────────────┘
              ▲ write pos            ▲ checkpoint
              │  （当前写到哪）        │（已刷盘数据的位置）
              └──── 之间是"已写入但对应数据页尚未刷盘"的部分 ────┘
```

- **write pos**：当前写入位置，边写边后移，写到末尾回到开头。
- **checkpoint**：已完成数据页刷盘的位置，可被覆盖的边界。
- **write pos 追上 checkpoint** 时，说明 redo 写满，必须**停下来强制刷脏页**，推进 checkpoint 位置才能继续写入——表现为写入抖动/卡顿。
- **配置**：MySQL 8.0.30 之前用 `innodb_log_file_size` × `innodb_log_files_in_group`；8.0.30 起改用单参数 `innodb_redo_log_capacity`（默认 100MB），文件放在数据目录的 `#innodb_redo` 下。

## 四、LSN 与 Checkpoint

**LSN（Log Sequence Number，日志序列号）** 是一个单调递增的字节偏移量，是贯穿整个持久化体系的"时间戳"：

- 每产生一条 redo 记录，LSN 递增。
- 每个数据页头部记录 **FIL_PAGE_LSN**：该页最后一次被修改对应的 LSN。
- 几个关键 LSN：
  - **Log Sequence Number**：当前最新写入 redo buffer 的 LSN。
  - **Log flushed up to**：已 fsync 到磁盘 redo 文件的 LSN。
  - **Pages flushed up to**：脏页已刷盘对应的 LSN。
  - **Last checkpoint at**：最近一次 checkpoint 的 LSN。

**Checkpoint（检查点）**：把 Flush List 中的脏页刷盘，并推进 checkpoint LSN，从而释放 redo 空间。恢复时只需从 checkpoint LSN 开始重放，无需从头扫。InnoDB 采用**模糊检查点（fuzzy checkpoint）**，后台持续小批量推进而非一次性全刷。

## 五、刷盘策略：innodb_flush_log_at_trx_commit

该参数控制 Redo 落盘的时机与强度，是**性能与安全**权衡的核心开关：

| 值 | 行为 | 崩溃后果 |
|----|------|----------|
| **1**（默认） | 每次事务提交都 `write` + `fsync` 到磁盘 | 最安全，不丢数据，满足 ACID 的 D，性能最低 |
| **2** | 每次提交 `write` 到 OS cache，每秒 `fsync` 一次 | MySQL 进程崩溃不丢（数据已在内核 cache），机器宕机可能丢 1 秒 |
| **0** | 每秒才由后台线程 `write` + `fsync` 一次 | MySQL 崩溃也可能丢 1 秒，性能最高 |

- **值 1** 与 `sync_binlog=1` 配合是金融级"双 1"配置，最安全。
- **值 2** 是常见的性能折中：数据已交给内核，MySQL 崩溃（如 kill）不丢，只有整机断电才可能丢最近 1 秒。
- 无论哪种值，redo buffer 满、或后台每秒任务，都会触发刷盘。

## 六、组提交（Group Commit）

高并发下若每个事务都单独 `fsync`，磁盘刷盘会成为瓶颈。**组提交**把多个并发事务的 redo 刷盘合并成一次 `fsync`：

- 多个事务在同一时间窗口提交，它们的 redo 记录攒在一起，一次 `fsync` 全部落盘，**摊薄单次刷盘成本**。
- 开启 binlog 时，InnoDB 与 binlog 通过**两阶段提交**协调，二者都支持组提交（binlog 组提交分 flush / sync / commit 三阶段）。
- 相关参数：`binlog_group_commit_sync_delay`、`binlog_group_commit_sync_no_delay_count`，可人为增加延迟凑更大的批，用微小延迟换吞吐。

## 七、崩溃恢复

InnoDB 重启时自动执行 crash recovery，分两个阶段：

```
1. Redo 阶段（前滚 redo / roll-forward）
   从 last checkpoint LSN 开始扫描 redo log，
   对每个页比较 redo 记录 LSN 与页头 FIL_PAGE_LSN：
     redo LSN > 页 LSN → 重放该修改（把已提交但未刷盘的改动补回）
   结果：所有已提交事务的修改都恢复到数据页

2. Undo 阶段（回滚 undo / roll-back）
   利用 Undo Log 回滚"崩溃时仍未提交"的事务
   结果：未提交的修改被撤销，保证原子性
```

关键点：redo 保证**已提交不丢**（Durability），undo 保证**未提交能撤销**（Atomicity）。恢复是幂等的——即使恢复过程中再次崩溃，重来一遍结果一致。

## 八、Redo Log vs Undo Log vs Binlog

### 8.1 三者对比

| | Redo Log | Undo Log | Binlog |
|---|----------|----------|--------|
| **层级** | InnoDB 引擎层 | InnoDB 引擎层 | MySQL Server 层 |
| **记录内容** | 物理：页的物理修改 | 逻辑：反向操作（记录旧值/如何回滚） | 逻辑：SQL 语句 或 行变更（row/statement/mixed） |
| **主要作用** | crash-safe，持久性（前滚） | 事务回滚、MVCC 快照读（原子性、隔离性） | 主从复制、时间点恢复（PITR） |
| **写入方式** | 循环写，满了覆盖 | 存于 Undo 表空间，可被 purge 清理 | 追加写，不覆盖，可长期保留 |
| **是否所有引擎** | 仅 InnoDB | 仅 InnoDB | 所有引擎（Server 层） |

### 8.2 两阶段提交（2PC）

开启 binlog 时，一个事务的修改要同时写 redo（引擎层）和 binlog（Server 层）。若二者写入顺序不当，崩溃后会导致**主从数据不一致**。InnoDB 用**内部两阶段提交**保证两者原子一致：

```
1. Prepare 阶段：写 redo log，标记为 prepare 状态并 fsync
2. 写 binlog 并 fsync
3. Commit 阶段：写 redo log，标记为 commit 状态
```

**为什么 prepare 已经写过 redo，commit 还要再写一次？** 两次写的不是同一份东西：

| | Prepare 阶段的 redo | Commit 阶段的 redo |
|---|---|---|
| **内容** | 整个事务所有数据页的物理修改（几 KB ~ 几 MB），此外把 undo log header 的状态改为 `TRX_UNDO_PREPARED`，并把 XID 记进去 | 一条状态变更记录，几十字节，不含任何数据 |
| **是否 fsync** | 必须刷盘 | 不刷盘 |

Commit 阶段做的事是 `trx_write_serialisation_history`：把 undo log header 的状态从 PREPARED 改成 finish（undo 段进入 cached 或待释放），写入 trx_no，挂进 purge 队列。这是对 **undo 页**的修改，而 WAL 规则要求任何页改动都得先落 redo，所以**被动**产生了一条 redo record——不是"重复写数据"，而是"改了个状态位，顺带留了条 redo"。

注意所谓"标记为 commit 状态"，这个状态实际存在 undo log header 里，redo 中并没有一个独立的 commit 类型记录。

这条 redo 之所以不用 fsync：真正的 commit point 是 **binlog 的 fsync**，commit 标记丢了完全无害，恢复时能从 binlog 重新推导出结论。

那这个标记的价值是什么？**省恢复开销**——有它，恢复时扫到已提交的事务直接跳过；没它，每个 prepared 事务都要拿 XID 去 binlog 里翻一遍才能定性。

> 由此可纠正一个常见的数错：开"双 1"时一个事务是 **2 次 fsync**（prepare 的 redo + binlog），不是 3 次，commit 阶段不刷盘。

崩溃恢复时的判定规则：

- redo 处于 **commit** → 事务完整，提交。
- redo 处于 **prepare** 且 **binlog 存在完整记录** → 提交（binlog 已写，从库可能已复制）。
- redo 处于 **prepare** 但 **binlog 缺失/不完整** → 回滚。

这保证了"redo 提交"与"binlog 写入"的最终一致，是主从复制不丢不错的基础。

## 九、调优与工程实践

- **`innodb_redo_log_capacity`（或旧版 log_file_size）不宜太小**：太小会导致 checkpoint 频繁、write pos 频繁追上 checkpoint，引发强制刷脏页的性能抖动。通常设到能容纳 1~2 小时的写入量。
- **`innodb_log_buffer_size`**：大事务或高并发写场景调大（默认 16MB），减少刷盘频率。
- **"双 1"配置**：`innodb_flush_log_at_trx_commit=1` + `sync_binlog=1`，数据最安全，金融级默认；对可容忍少量丢失、追求吞吐的场景可放宽到 2。
- **监控 checkpoint 压力**：`SHOW ENGINE INNODB STATUS` 的 LOG 段可看 `Log sequence number` 与 `Last checkpoint at` 的差距，差距持续增大说明刷脏跟不上写入。
- **避免长事务**：长事务会让 undo 无法及时 purge、redo 不能及时推进 checkpoint，拖累整体。

---

## 参考资料

- [MySQL 8.0 Reference Manual - Redo Log](https://dev.mysql.com/doc/refman/8.0/en/innodb-redo-log.html)
- [MySQL 8.0 Reference Manual - innodb_flush_log_at_trx_commit](https://dev.mysql.com/doc/refman/8.0/en/innodb-parameters.html#sysvar_innodb_flush_log_at_trx_commit)
- [MySQL 8.0 Reference Manual - InnoDB Recovery](https://dev.mysql.com/doc/refman/8.0/en/innodb-recovery.html)
- [MySQL 8.0 Reference Manual - Undo Logs](https://dev.mysql.com/doc/refman/8.0/en/innodb-undo-logs.html)
- [MySQL 8.0 Reference Manual - The Binary Log](https://dev.mysql.com/doc/refman/8.0/en/binary-log.html)
