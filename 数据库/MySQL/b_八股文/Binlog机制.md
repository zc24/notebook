# Binlog 机制

> 梳理 MySQL Binlog 的定位、磁盘文件与 Event 结构、STATEMENT / ROW / MIXED 三种格式、ROW 模式的事务事件和行镜像、写入与刷盘流程，以及常用查看方式。Binlog 属于 MySQL Server 层，主要服务于复制、PITR（Point-in-Time Recovery，基于时间点恢复）和 CDC（Change Data Capture，变更数据捕获）；它与 InnoDB Redo Log 的区别及内部两阶段提交见《[Redo Log 机制](./RedoLog机制.md#八redo-log-vs-undo-log-vs-binlog)》。

## 目录

- [Binlog 机制](#binlog-机制)
  - [目录](#目录)
  - [一、Binlog 是什么](#一binlog-是什么)
  - [二、磁盘文件与物理结构](#二磁盘文件与物理结构)
    - [2.1 文件组织](#21-文件组织)
    - [2.2 Event 结构](#22-event-结构)
  - [三、三种记录格式](#三三种记录格式)
  - [四、ROW 模式如何记录一个事务](#四row-模式如何记录一个事务)
  - [五、ROW 模式会记录哪些列](#五row-模式会记录哪些列)
    - [5.1 FULL](#51-full)
    - [5.2 MINIMAL](#52-minimal)
    - [5.3 NOBLOB](#53-noblob)
    - [5.4 INSERT、DELETE、UPDATE 的镜像](#54-insertdeleteupdate-的镜像)
  - [六、行数据如何编码](#六行数据如何编码)
  - [七、写入与刷盘流程](#七写入与刷盘流程)
  - [八、如何查看 Binlog](#八如何查看-binlog)
  - [九、面试速记](#九面试速记)
  - [参考资料](#参考资料)

---

## 一、Binlog 是什么

Binlog 是 MySQL **Server 层**按事务提交顺序追加写入的逻辑变更日志。它不存完整数据页，主要记录会改变数据或元数据的操作，用于：

- 主从复制；
- 基于时间点恢复；
- Canal、Debezium、Flink CDC 等变更订阅；
- 数据同步、审计和问题排查。

这里强调**提交顺序**而非时间顺序：Event Header 里的 timestamp 记录的是语句开始时间，一个长事务的 Event 时间戳可能早于“后开始但先提交”的事务，因此 Binlog 中的时间戳并不单调递增。真正决定复制与 PITR 正确性的是事务写入 Binlog 的先后，即提交顺序。

Binlog 与 Redo Log 不同：

| | Binlog | Redo Log |
|---|---|---|
| 所属层级 | MySQL Server 层，所有存储引擎共用 | InnoDB 引擎层 |
| 记录内容 | SQL语句或行的逻辑变更 | 数据页的物理修改 |
| 核心用途 | 复制、PITR、CDC | 崩溃恢复、保证持久性 |
| 写入方式 | 追加写，文件轮转，旧文件按 `binlog_expire_logs_seconds` 等策略清理 | 固定容量循环写，可覆盖已 checkpoint 的部分 |

开启 Binlog 后，MySQL 通过内部两阶段提交保证事务提交与 Binlog 写入的一致性：提交成功的事务一定有完整的 Binlog 记录。若 MySQL 在提交过程中崩溃，恢复时发现 Redo Log 已进入 prepare 阶段、但 Binlog 中没有完整的事务记录，InnoDB 会把该事务视为未提交，并通过 Undo Log 撤销其修改。

## 二、磁盘文件与物理结构

### 2.1 文件组织

Binlog 通常由一组递增编号的二进制文件和一个文本索引文件组成：

```text
mysql-bin.000001
mysql-bin.000002
mysql-bin.000003
mysql-bin.index
```

- `mysql-bin.000001` 等文件保存真正的二进制事件；
- `mysql-bin.index` 记录当前 Binlog 文件列表；
- 文件大小达到 `max_binlog_size`（单个 Binlog 文件的容量上限，默认 1GB）、MySQL 重启或执行 `FLUSH LOGS` 等操作时会发生轮转；
- 单个事务不会被拆分到两个文件，所以文件实际大小可能超过 `max_binlog_size`。

常用查询：

```sql
SHOW VARIABLES LIKE 'log_bin%';
SHOW BINARY LOGS;
```

每个 Binlog 文件开头有 4 字节魔数：

```text
FE 62 69 6E       -- 0xFE + "bin"
```

后面是连续排列的 Event，且开头两个 Event 是固定的：

```text
文件魔数
  → FORMAT_DESCRIPTION_EVENT    -- 声明 Binlog 版本、公共头长度、校验和算法
  → PREVIOUS_GTIDS_EVENT        -- 之前文件中已提交事务的 GTID 集合（开启 GTID 时）
  → Event 3 → Event 4 → ...
```

`FORMAT_DESCRIPTION_EVENT`（简称 FDE）值得单独一提：**下文的 19 字节公共头长度和校验和算法都是由它声明的**，解析工具必须先读它才能正确切分后续 Event。
`GTID` 是 `Global Transaction Identifier`（全局事务标识符），用于在 MySQL 主从复制中唯一标识一个已提交事务。

### 2.2 Event 结构

常见 Event 由固定头、变长事件体和可选校验和组成：

```text
+----------------------+
| Event Header（19B）  |
+----------------------+
| Event Body（变长）   |
+----------------------+
| Checksum（可选）     |
+----------------------+
```

其中 `B` 表示 Byte（字节）。常见的 19 字节 Event Header：

| 字段 | 长度 | 含义 |
|------|------|------|
| `timestamp` | 4B | 事件产生时间（语句开始时间，非提交时间） |
| `event_type` | 1B | Event 类型 |
| `server_id` | 4B | 产生事件的 MySQL 实例编号 |
| `event_size` | 4B | 整个 Event 的大小 |
| `log_pos` | 4B | 下一个 Event 的文件位置 |
| `flags` | 2B | 事件标志 |

校验和由 `binlog_checksum`（控制 Event 校验和算法的系统变量）决定：MySQL 5.6 起默认为 CRC32（32 位循环冗余校验算法，占 4 字节），用来检测 Event 是否损坏；设为 `NONE` 则不写校验和——这就是上图中 Checksum 一栏标注“可选”的原因。实际使用哪种算法同样记录在 FDE 中。

## 三、三种记录格式

三种格式由系统变量 `binlog_format` 控制。它同时具有 Global 和 Session 作用域，可以按会话单独设置（需要设置 restricted session 变量的权限）：

```sql
SHOW VARIABLES LIKE 'binlog_format';
SET SESSION binlog_format = 'ROW';
```

| 格式 | 记录内容 | 优点 | 缺点 |
|------|----------|------|------|
| `STATEMENT` | 执行过的 SQL | 日志可能较小，批量更新优势明显 | 含 `UUID()`（生成通用唯一标识符的函数）、随机数或不确定执行顺序等语句时可能导致副本不一致；且 InnoDB 在 READ COMMITTED / READ UNCOMMITTED 下实际只能使用 ROW，切到 STATEMENT 会很快报错 |
| `ROW` | 实际发生变化的行 | 结果确定，复制一致性好，适合 CDC | 大批量修改时日志可能很大 |
| `MIXED` | 默认按 STATEMENT 记录，遇到不安全语句自动切换为 ROW | 尝试兼顾体积与一致性 | 行为和排查复杂度高于固定使用 ROW |

**现代 MySQL 最主流的格式是 ROW，也是 MySQL 8.x 的默认值。** 更进一步，`binlog_format` 自 **MySQL 8.0.34 起已被标记为弃用**，官方计划在后续版本中移除该参数、只保留 ROW，因此新系统没有理由再选 STATEMENT 或 MIXED。常见生产配置为：

```ini
binlog_format=ROW
binlog_row_image=FULL
```

ROW 成为主流的关键原因是它记录最终结果。例如：

```sql
UPDATE user SET token = UUID() WHERE id = 1;
```

STATEMENT 记录 SQL，副本重新执行 `UUID()` 可能得到不同结果；ROW 记录主库实际生成的 `token` 值，复制结果更加确定。代价是一次更新一百万行时，STATEMENT 可能只记录一条 SQL，而 ROW 需要记录一百万行的变更。

需要注意一个常见误解：**ROW 模式只影响 DML，DDL 始终以 STATEMENT 形式记录**，在 Binlog 中体现为一个携带原始 SQL 的 `QUERY_EVENT`。`ALTER TABLE` 不会被展开成大量行变更事件。

## 四、ROW 模式如何记录一个事务

假设执行：

```sql
BEGIN;
UPDATE account SET balance = balance - 100 WHERE id = 1;
COMMIT;
```

开启 GTID（Global Transaction Identifier，全局事务标识，用于跨实例唯一标识一个已提交事务）后，Binlog 中大致是：

```text
GTID_EVENT
QUERY_EVENT              -- BEGIN
TABLE_MAP_EVENT          -- test.account → table_id=108
UPDATE_ROWS_EVENT        -- 修改前/修改后的行镜像
XID_EVENT                -- 事务 COMMIT
```

常见 ROW 事件：

| Event | 含义 |
|-------|------|
| `TABLE_MAP_EVENT` | 把临时 `table_id` 映射到具体库、表，并提供列类型等解析信息 |
| `WRITE_ROWS_EVENT` | INSERT 产生的行变更 |
| `UPDATE_ROWS_EVENT` | UPDATE 产生的行变更 |
| `DELETE_ROWS_EVENT` | DELETE 产生的行变更 |
| `XID_EVENT` | 事务提交；XID 是协调 Server 层与存储引擎事务的事务标识 |

关于 `table_id` 要特别说明：它**不是**某张表在 Binlog 文件内的稳定编号，而是来自 Server 端 open table cache 的槽位标识。同一张表被淘汰后重新打开会拿到不同的 `table_id`，不同的表也可能复用同一个 `table_id`，即使在同一个 Binlog 文件内也是如此。所以 `table_id` **只对紧随其后的 Rows Event 有效**——这正是解析工具必须为每个 Rows Event 回溯最近一个 `TABLE_MAP_EVENT` 的原因，而不能在文件开头建一张 `table_id → 表名` 的全局映射表一直用下去。

`XID_EVENT` 也有前提：只有事务型引擎（如 InnoDB）的事务才以它结尾。非事务语句和 DDL 不产生 XID，而是以 `QUERY_EVENT(COMMIT)` 结束。

一个事务可以包含多个 Table Map 和 Rows Event；Rows Event 也可以批量容纳多行变化，不是“一行必然对应一个 Event”。

## 五、ROW 模式会记录哪些列

**ROW 只表示按行记录，不表示永远只记录发生变化的列。** 具体记录哪些列由 `binlog_row_image`（控制 ROW Event 中记录哪些列值的系统变量）决定：

```sql
SHOW VARIABLES LIKE 'binlog_row_image';
```

假设原行是：

```text
id=1, name='张三', age=18, address='北京'
```

执行：

```sql
UPDATE user SET age = 19 WHERE id = 1;
```

### 5.1 FULL

`FULL` 是 MySQL 8.x 的默认值，无条件记录所有列。UPDATE 会记录完整的修改前镜像和修改后镜像：

```text
before: id=1, name='张三', age=18, address='北京'
after:  id=1, name='张三', age=19, address='北京'
```

因此，未修改的 `name` 和 `address` 也会在前后镜像中出现。

- 优点：信息完整，复制、CDC、审计和数据恢复更稳妥；
- 缺点：日志更大，大字段较多时尤为明显。

### 5.2 MINIMAL

只记录复制所必需的信息：

```text
before: id=1     -- 定位旧行所需的列
after:  age=19   -- 实际发生变化后的列值
```

- 修改前镜像通常记录能唯一定位旧行的主键或唯一键列；
- 修改后镜像通常只记录发生变化的列；
- 如果表没有合适的主键或唯一键，为了可靠定位旧行，修改前镜像仍可能需要记录很多列，甚至所有列。

所以 `MINIMAL` 的准确含义是“记录复制所需的最少列”，不是“无条件只记录主键和被修改列”。

### 5.3 NOBLOB

整体接近 `FULL`，但没有变化且非定位必需的 `BLOB`（Binary Large Object，二进制大对象）、`TEXT`（大文本）等大对象列通常不记录，是完整性与日志体积之间的折中。

### 5.4 INSERT、DELETE、UPDATE 的镜像

| 操作 | 需要的镜像 | 原因 |
|------|------------|------|
| INSERT | 修改后镜像 | 在副本插入新行 |
| DELETE | 修改前镜像 | 在副本找到并删除旧行 |
| UPDATE | 修改前镜像 + 修改后镜像 | 找到旧行，再应用新值 |

`FULL` 与 `MINIMAL` 在 UPDATE 上最容易看出差异：

```text
FULL:     旧行全部列 → 新行全部列
MINIMAL:  定位旧行所需列 → 实际改变后的列
```

JSON（JavaScript Object Notation，一种结构化文本数据格式）字段还可能受 `binlog_row_value_options=PARTIAL_JSON` 影响，以部分更新形式记录，而非每次记录完整的新 JSON 值。它生效有几个前提，容易被忽略：

- **只作用于修改后镜像**，修改前镜像仍然写完整的 JSON 文档；
- 只对 `JSON_SET()`、`JSON_REPLACE()`、`JSON_REMOVE()` 组成的 UPDATE 有效，服务器无法生成部分更新时会退回完整文档；
- 因此在上文推荐的 `binlog_row_image=FULL` 配置下节省有限（前镜像仍是完整文档），官方建议配合 `MINIMAL` 或 `NOBLOB` 才能最大化收益。

## 六、行数据如何编码

ROW Event 不是 JSON，也不是字段名与值组成的文本，而是紧凑的二进制编码，大致包含：

```text
TABLE_MAP_EVENT
  库名、表名、table_id
  列数量、列类型、类型元数据、NULL 属性

UPDATE_ROWS_EVENT
  table_id、flags、列数量
  columns-present bitmap 1   -- 修改前镜像包含哪些列
  columns-present bitmap 2   -- 修改后镜像包含哪些列（仅 UPDATE 有第二个）
  每一行重复：
    null bitmap + before values   -- 该行的修改前镜像
    null bitmap + after values    -- 该行的修改后镜像
```

这里有两个容易画错的细节：**UPDATE 有两个 columns-present bitmap**（前后镜像各一个，INSERT/DELETE 只有一个）；**前后镜像按行交错存放**，即 `(before₁, after₁), (before₂, after₂) ...`，而不是先排完所有前镜像再排所有后镜像，并且每个镜像各自携带一个 null bitmap。

bitmap（位图）是用每一个二进制位表示某列“存在/不存在”或“是/不是 NULL”的紧凑结构。不同字段类型按各自的 MySQL 内部格式编码：

- `INT`、`BIGINT`：定长二进制整数；
- `VARCHAR`：长度字段 + 字符串字节；
- `DECIMAL`：压缩十进制格式；
- `DATETIME`、`TIMESTAMP`：内部时间格式；
- `BLOB`、`TEXT`：长度字段 + 内容；
- `NULL`：由 NULL bitmap 标识，值本身不占字节。

在默认的 `binlog_row_metadata=MINIMAL` 下，ROW Event 不会像 SQL 一样携带每个字段名，CDC 工具要把 `@1` 还原为 `id`、把二进制值按正确字段解析，就需要额外的表结构元数据或 DDL（Data Definition Language，定义或修改数据库结构的语句）历史。MySQL 8.0 提供了 `binlog_row_metadata=FULL`，会把列名、`ENUM`/`SET` 的字符串值、主键信息一并写入 `TABLE_MAP_EVENT`——这个选项正是为副本处理表结构差异和外部工具解码 Row Event 而设计的，开启后可以显著降低 CDC 对外部元数据的依赖，代价是 Binlog 体积增加。

## 七、写入与刷盘流程

事务先使用 Binlog Cache（每个会话暂存当前事务 Binlog Event 的内存缓存，过大时可溢写临时文件）。提交阶段由 `sync_binlog`（控制多少次事务提交执行一次 Binlog 磁盘同步的系统变量）决定何时调用 `fsync`（要求操作系统把文件数据同步到持久化设备的系统调用）。整体流程大致为：

```text
事务执行
  → 写入当前会话/事务的 Binlog Cache
  → 事务提交时把完整事务追加到 Binlog 文件
  → 根据 sync_binlog 决定何时 fsync 到磁盘
  → 提交完成
```

提交时再把私有 Binlog Cache 整体追加到文件，可以保证同一事务的 Event 连续，不会与其他事务交叉。高并发提交时，MySQL 可以通过组提交合并多个事务的刷盘操作。

核心参数：

```sql
SHOW VARIABLES LIKE 'sync_binlog';
```

| 值 | 行为 | 风险 |
|----|------|------|
| `1` | 每个 Binlog 提交组在提交完成**前** fsync 一次 | 可靠性最高，刷盘开销也最大 |
| `0` | 由操作系统决定何时刷盘 | 宕机可能丢失已写到 OS Cache（操作系统文件缓存）、尚未落盘的 Binlog |
| `N` | 每 N 个提交组同步一次 | 在性能与可靠性之间折中 |

表格中刻意写“提交组”而不是“每次事务提交”：开启组提交后，一次 fsync 覆盖的是一整组事务，并非字面意义上的一事务一次 fsync。更关键的是 `1` 的语义中“**在提交完成之前**”这半句——正因为 fsync 先于提交完成，Binlog 落盘才能成为两阶段提交里真正的 commit point，崩溃恢复才可以拿“Binlog 中是否有完整事务”作为提交与否的判据。

常见高可靠配置是：

```ini
innodb_flush_log_at_trx_commit=1
sync_binlog=1
```

前者保证 Redo Log 持久化，后者保证 Binlog 持久化，两者再由内部两阶段提交协调。

## 八、如何查看 Binlog

Binlog 是二进制文件，不能直接用 `cat` 阅读。`mysqlbinlog`（MySQL 官方提供的 Binlog 解析命令行工具）可以查看普通解码结果：

```bash
mysqlbinlog /var/lib/mysql/mysql-bin.000001
```

查看 ROW 模式下的行变更：

```bash
mysqlbinlog --base64-output=DECODE-ROWS -vv \
  /var/lib/mysql/mysql-bin.000001
```

UPDATE 可能被解码为：

```text
### UPDATE `test`.`account`
### WHERE
###   @1=1
###   @2=1000
### SET
###   @1=1
###   @2=900
```

- `@1`、`@2` 表示第一列、第二列；
- `WHERE` 是修改前镜像；
- `SET` 是修改后镜像；
- 这些文本是 `mysqlbinlog` 解码生成的，原文件中存的是二进制 Event。

也可以粗略查看事件列表：

```sql
SHOW BINLOG EVENTS IN 'mysql-bin.000001';
```

但它对 ROW Event 的展示有限，分析具体行值通常使用 `mysqlbinlog -vv`。

## 九、面试速记

1. **Binlog 是什么？**  
   Server 层的二进制逻辑变更日志，按 Event 追加写，主要用于复制、PITR 和 CDC。

2. **Binlog 文件内部是什么样？**  
   4 字节文件魔数后连续存放 Event，首个 Event 固定是 `FORMAT_DESCRIPTION_EVENT`，它声明了公共头长度与校验和算法；Event 一般由 19 字节公共头、变长事件体和可选 CRC32 校验和组成。

3. **现在最主流的格式是什么？**  
   ROW，是现代 MySQL 的主流选择，也是 MySQL 8.x 默认值；结果确定、复制一致性好，代价是批量变更时日志较大。`binlog_format` 自 8.0.34 起已弃用，未来只保留 ROW。注意 DDL 在 ROW 模式下仍以 STATEMENT 形式记录。

4. **ROW 是否只记录被修改列？**  
   不一定。由 `binlog_row_image` 决定：`FULL` 记录完整前后镜像；`MINIMAL` 记录定位旧行和应用变化所需的最少列；`NOBLOB` 通常省略未变化且非必需的大对象列。

5. **一次 ROW 事务有哪些关键事件？**  
   通常是 `GTID/BEGIN → TABLE_MAP → WRITE/UPDATE/DELETE_ROWS → XID(COMMIT)`。

6. **Binlog 和 Redo Log 有何区别？**  
   Binlog 属于 Server 层，记录逻辑变更并服务复制；Redo 属于 InnoDB，记录页修改并服务崩溃恢复。二者通过内部两阶段提交保持一致。

## 参考资料

- [MySQL 8.0 Reference Manual - The Binary Log](https://dev.mysql.com/doc/refman/8.0/en/binary-log.html)
- [MySQL 8.0 Reference Manual - Binary Logging Formats](https://dev.mysql.com/doc/refman/8.0/en/binary-log-formats.html)
- [MySQL 8.0 Reference Manual - `binlog_row_image`](https://dev.mysql.com/doc/refman/8.0/en/replication-options-binary-log.html#sysvar_binlog_row_image)
- [MySQL 8.0 Reference Manual - `binlog_row_metadata`](https://dev.mysql.com/doc/refman/8.0/en/replication-options-binary-log.html#sysvar_binlog_row_metadata)
- [MySQL 8.0 Reference Manual - `binlog_row_value_options`](https://dev.mysql.com/doc/refman/8.0/en/replication-options-binary-log.html#sysvar_binlog_row_value_options)
- [MySQL 8.0 Reference Manual - Setting The Binary Log Format](https://dev.mysql.com/doc/refman/8.0/en/binary-log-setting.html)
- [MySQL 8.0 Reference Manual - `mysqlbinlog` Row Event Display](https://dev.mysql.com/doc/refman/8.0/en/mysqlbinlog-row-events.html)
- [MariaDB - ROWS_EVENT 协议格式](https://mariadb.com/docs/server/reference/clientserver-protocol/replication-protocol/rows_event_v1v2-rows_compressed_event_v1)
