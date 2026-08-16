# InnoDB 事务

> 梳理 InnoDB 的事务实现：ACID 与四个底层机制的对应、事务边界（autocommit / 隐式事务 / 显式 `BEGIN`）、只读事务优化、Undo Log 版本链与 MVCC 的可见性判断、四种隔离级别与读异常、快照读与当前读的加锁差异、元数据锁，以及事务能否跨库（同实例跨 schema、XA、柔性事务）。redo 的物理结构与两阶段提交见《[Redo Log 机制](./RedoLog机制.md)》，隐藏字段的字节布局与 purge 流程见《[InnoDB 存储结构与索引](./InnoDB存储结构与索引.md)》。整理自 [MySQL 8.0 Reference Manual - InnoDB Locking and Transaction Model](https://dev.mysql.com/doc/refman/8.0/en/innodb-locking-transaction-model.html)。

## 目录

- [InnoDB 事务](#innodb-事务)
  - [目录](#目录)
  - [一、ACID 与实现机制](#一acid-与实现机制)
  - [二、事务边界：autocommit 与显式事务](#二事务边界autocommit-与显式事务)
    - [2.1 autocommit=1 的真相](#21-autocommit1-的真相)
    - [2.2 DML 照写 redo 与 undo](#22-dml-照写-redo-与-undo)
    - [2.3 批量写入为什么要显式 BEGIN](#23-批量写入为什么要显式-begin)
    - [2.4 autocommit=0 与 DDL 的隐式提交](#24-autocommit0-与-ddl-的隐式提交)
  - [三、只读事务优化](#三只读事务优化)
    - [3.1 单条 SELECT 省掉了什么](#31-单条-select-省掉了什么)
    - [3.2 什么情况下退化成读写事务](#32-什么情况下退化成读写事务)
  - [四、Undo Log 与版本链](#四undo-log-与版本链)
    - [4.1 两类 undo 的生命周期不同](#41-两类-undo-的生命周期不同)
    - [4.2 版本链的形成](#42-版本链的形成)
  - [五、MVCC：Read View 与可见性判断](#五mvccread-view-与可见性判断)
    - [5.1 Read View 的四个字段](#51-read-view-的四个字段)
    - [5.2 可见性算法](#52-可见性算法)
    - [5.3 RR 与 RC 的唯一区别](#53-rr-与-rc-的唯一区别)
  - [六、隔离级别与读异常](#六隔离级别与读异常)
  - [七、快照读与当前读](#七快照读与当前读)
  - [八、行锁、间隙锁与 next-key lock](#八行锁间隙锁与-next-key-lock)
  - [九、元数据锁（MDL）](#九元数据锁mdl)
  - [十、事务能跨库吗](#十事务能跨库吗)
    - [10.1 同实例、不同 schema：原生原子](#101-同实例不同-schema原生原子)
    - [10.2 不同实例：BEGIN 管不了](#102-不同实例begin-管不了)
    - [10.3 XA 事务](#103-xa-事务)
    - [10.4 柔性事务](#104-柔性事务)
  - [十一、长事务的危害与排查](#十一长事务的危害与排查)
  - [参考资料](#参考资料)

---

## 一、ACID 与实现机制

事务的四个特性并不是四个独立模块，而是由几个底层机制交叉支撑的：

| 特性 | 含义 | 靠什么实现 |
|------|------|-----------|
| **原子性**（Atomicity） | 要么全成功，要么全回滚 | **Undo Log**：记录反向操作，回滚时逐条撤销 |
| **一致性**（Consistency） | 数据始终满足约束与业务规则 | 其余三者 + 约束检查（主键/外键/唯一/CHECK）共同保证 |
| **隔离性**（Isolation） | 并发事务互不干扰 | **MVCC**（快照读）+ **锁**（当前读、写写互斥） |
| **持久性**（Durability） | 提交后不丢 | **Redo Log** + WAL，见《[Redo Log 机制](./RedoLog机制.md)》 |

一致性是**目标**，另外三个是**手段**。

## 二、事务边界：autocommit 与显式事务

### 2.1 autocommit=1 的真相

MySQL 默认 `autocommit = 1`，它的含义**不是"不用事务"，而是"每条语句自动包一层事务"**：

```sql
INSERT INTO t VALUES (1);

-- 实际等价于
BEGIN;
INSERT INTO t VALUES (1);
COMMIT;
```

执行期间在 `information_schema.INNODB_TRX` 里能查到这条事务，只是存活时间极短。

所以 `BEGIN` 的作用从来不是"启用事务"，而是**扩大事务边界**——把多条语句圈进同一个原子单元。

> `autocommit=1` 时执行 `BEGIN` / `START TRANSACTION`，会**隐式关闭** autocommit 直到 `COMMIT` 或 `ROLLBACK`，之后自动恢复。

### 2.2 DML 照写 redo 与 undo

不管有没有敲 `BEGIN`，一条 `INSERT` / `UPDATE` / `DELETE` 该做的事都会做：

| 机制 | 是否写 | 原因 |
|------|--------|------|
| redo log | 写 | 崩溃恢复的地基，任何页面修改都得先有 redo（WAL） |
| undo log | 写 | 语句可能失败要回滚；其他事务的快照读要靠它找旧版本 |
| binlog | 写（若开启） | 主从复制、时间点恢复 |
| 行锁 | 加 | 只是 commit 得快，锁持有时间短 |

undo log 本身也存在页里，改 undo 页同样产生 redo（这也是两阶段提交里 commit 阶段那条 redo 的来源，见 [RedoLog §8.2](./RedoLog机制.md#82-两阶段提交2pc)）。

**单条语句是原子的**，这点靠 undo 保证。`INSERT ... SELECT` 插 1000 行，第 500 行撞了唯一键，整条语句回滚，不会留下半截数据——没有 undo 做不到。

### 2.3 批量写入为什么要显式 BEGIN

`innodb_flush_log_at_trx_commit = 1`（默认）意味着**每次 commit 都要 fsync 刷 redo**。autocommit 下 1000 条单行 INSERT = 1000 个事务 = 1000 次 fsync：

```sql
-- 慢：1000 次 fsync
INSERT INTO t VALUES (1);
INSERT INTO t VALUES (2);
...

-- 快：1 次 fsync
BEGIN;
INSERT INTO t VALUES (1);
...
COMMIT;

-- 也快，还省了 1000 次 SQL 解析与网络往返
INSERT INTO t VALUES (1),(2),...,(1000);
```

fsync 是同步等待磁盘持久化的操作，这里的差距通常是数量级级别的（具体取决于磁盘与是否有掉电保护缓存）。高并发下 InnoDB 的[组提交](./RedoLog机制.md#六组提交group-commit)会把多个事务的 fsync 合并，能摊薄一部分，但**单线程串行写入吃不到这个红利**。

### 2.4 autocommit=0 与 DDL 的隐式提交

- **`autocommit = 0` 不等于"没事务"，而是相反**：第一条语句就隐式开启事务，且不自动提交，必须显式 `COMMIT` / `ROLLBACK`。忘了提交就是长事务——undo 堆积、锁不释放、purge 被阻塞。
- **DDL 不吃这套**：`ALTER TABLE`、`CREATE TABLE`、`TRUNCATE` 等会**隐式提交**当前事务（前后各一次）。MySQL 8.0 的 atomic DDL 保证 DDL 本身原子，但它不能被 `ROLLBACK` 撤销。

## 三、只读事务优化

单条 `SELECT` 在 autocommit 下同样"是一个事务"，但 InnoDB 对它做了大幅减负——**read-only transaction 优化**。

### 3.1 单条 SELECT 省掉了什么

| 项目 | 读写事务 | 只读事务 |
|------|---------|---------|
| 分配 `trx_id` | 要（全局计数器，高并发下有争抢） | **不分配** |
| 挂进全局读写事务链表 | 要 | **不挂** |
| 分配 undo segment | 要 | **不分配** |
| 写 redo / undo | 写 | **都不写** |
| 加行锁 | 加 | **不加**（走快照读） |

触发条件：`autocommit=1` + 单条 `SELECT` + 不带 `FOR UPDATE` / `FOR SHARE`；或显式声明 `START TRANSACTION READ ONLY`。

所以它"是事务"，但成本接近于零。核心只留下一样：**Read View**，用来配合 undo 版本链做 MVCC，保证语句执行期间看到的是一个静止快照——哪怕扫全表扫了 10 秒，中途别人改了数据也不会读到。

### 3.2 什么情况下退化成读写事务

```sql
SELECT ... FOR UPDATE;   -- 排他锁
SELECT ... FOR SHARE;    -- 共享锁（旧写法 LOCK IN SHARE MODE）
```

这些是**当前读**，要加行锁，必须分配 `trx_id`，退化成读写事务。

而且在 autocommit 下**语句一结束锁就释放了**，拿不到任何互斥效果。想靠它锁住一行再做后续判断，必须包在显式事务里：

```sql
BEGIN;
SELECT * FROM t WHERE id = 1 FOR UPDATE;   -- 锁住
-- 业务判断
UPDATE t SET ... WHERE id = 1;
COMMIT;                                     -- 到这里才放锁
```

## 四、Undo Log 与版本链

Undo Log 记录的是**逻辑上的反向操作**：`INSERT` 的 undo 记主键（回滚时删掉），`UPDATE` / `DELETE` 的 undo 记被改动列的旧值。它同时服务两个用途——**回滚**（原子性）和**MVCC 快照读**（隔离性）。

### 4.1 两类 undo 的生命周期不同

| 类型 | 用途 | 提交后能否立刻丢弃 |
|------|------|-----------------|
| **insert undo** | 只用于回滚 | **可以**。插入的行在提交前对别人不可见，没有"旧版本"需要保留 |
| **update / delete undo** | 回滚 + MVCC | **不能**。要等 purge 线程确认没有活跃事务的 Read View 还需要这个旧版本 |

这就是长事务卡住 purge 的机制：一个开着不提交的老事务，其 Read View 可能需要任意旧版本，purge 不敢清，undo 表空间持续膨胀。

### 4.2 版本链的形成

每行聚簇索引记录带两个隐藏字段（字节布局见[存储结构 §4.2](./InnoDB存储结构与索引.md#42-compact-行格式的字节布局)）：

- **`DB_TRX_ID`**（6B）：最后一次修改这行的事务 ID。
- **`DB_ROLL_PTR`**（7B）：指向该行上一个版本的 undo 记录。

多次修改就串成一条**版本链**，链头在聚簇索引叶子页（最新版本），历史版本在 undo 里：

```
聚簇索引叶子记录（当前版本）
  [id=1, name=王五, trx_id=300, roll_ptr]──┐
                                           ▼
                        undo: [name=李四, trx_id=200, roll_ptr]──┐
                                                                 ▼
                                            undo: [name=张三, trx_id=100, roll_ptr=NULL]
```

读取时沿着 `roll_ptr` 从新到旧遍历，找到**第一个对当前 Read View 可见**的版本返回；若整条链都不可见（例如这行是在本事务快照之后才插入的），则该行对本事务不存在。

> 二级索引叶子**没有**这两个字段，所以二级索引上的可见性判断要**回表**到聚簇索引。页头的 `PAGE_MAX_TRX_ID` 用于先做一次页级粗判，判不了才回表，详见[存储结构 §5](./InnoDB存储结构与索引.md#五聚簇索引与二级索引)。

## 五、MVCC：Read View 与可见性判断

MVCC（Multi-Version Concurrency Control）让**读不加锁、读写不阻塞**：写操作生成新版本，读操作按自己的快照去版本链上挑一个能看的版本。

### 5.1 Read View 的四个字段

Read View 是生成快照那一刻的**活跃事务清单**：

| 字段 | 含义 |
|------|------|
| `m_ids` | 生成快照瞬间，所有**活跃**（已开始未提交）读写事务的 ID 集合 |
| `min_trx_id` | `m_ids` 中的最小值 |
| `max_trx_id` | 系统**下一个将要分配**的事务 ID（注意是"下一个"，不是当前最大） |
| `creator_trx_id` | 创建该 Read View 的事务自己的 ID（只读事务为 0） |

### 5.2 可见性算法

拿版本链上某个版本的 `DB_TRX_ID` 逐条比对，命中即停：

```
① trx_id == creator_trx_id  → 可见     （自己改的）
② trx_id <  min_trx_id      → 可见     （快照前就已提交）
③ trx_id >= max_trx_id      → 不可见   （快照后才开启的事务）
④ min_trx_id <= trx_id < max_trx_id：
      trx_id ∈ m_ids  → 不可见         （快照瞬间还活跃，即未提交）
      trx_id ∉ m_ids  → 可见           （快照瞬间已提交）
```

不可见就顺着 `DB_ROLL_PTR` 取上一个版本，重复判断。

情形 ④ 是这套算法的关键：事务 ID 是**开启**时分配的，而提交顺序和开启顺序无关。ID 落在区间内的事务可能已经提交（可见），也可能还在跑（不可见），只看 ID 大小判断不出来，必须查 `m_ids` 这份名单。

### 5.3 RR 与 RC 的唯一区别

两者的可见性算法完全一样，差别只在**什么时候生成 Read View**：

| 隔离级别 | 生成时机 |
|---------|---------|
| **RC**（读已提交） | **每条**快照读语句都新建一个 |
| **RR**（可重复读，MySQL 默认） | 事务内**第一次**快照读时建立，之后一直复用到事务结束 |

所以"可重复读"只在**显式事务内**才体现得出来：

```sql
-- autocommit 下：两次可能读到不同结果
SELECT * FROM t WHERE id = 1;   -- Read View A，用完即弃
SELECT * FROM t WHERE id = 1;   -- Read View B（全新）

-- 显式事务内，RR 下必定相同
BEGIN;
SELECT * FROM t WHERE id = 1;   -- 建立 Read View
SELECT * FROM t WHERE id = 1;   -- 复用同一个
COMMIT;
```

autocommit 下"一条语句 = 一个事务"，RR 和 RC 的行为看不出区别。

> `START TRANSACTION WITH CONSISTENT SNAPSHOT` 会在**开启事务时立即**建立 Read View，不等第一条 SELECT。

## 六、隔离级别与读异常

三种读异常：

- **脏读**：读到别的事务**未提交**的修改。
- **不可重复读**：同一事务内两次读**同一行**，值变了（别人提交了 UPDATE）。
- **幻读**：同一事务内两次读**同一范围**，行数变了（别人提交了 INSERT）。

不可重复读针对**单行的值**，幻读针对**范围内的行数**，这是两者的分界。

| 隔离级别 | 脏读 | 不可重复读 | 幻读 | 实现方式 |
|---------|------|-----------|------|---------|
| **READ UNCOMMITTED** | 可能 | 可能 | 可能 | 直接读最新版本，不做可见性判断 |
| **READ COMMITTED** | 不会 | 可能 | 可能 | 每条语句新建 Read View |
| **REPEATABLE READ**（默认） | 不会 | 不会 | 基本不会 | 事务级 Read View + next-key lock |
| **SERIALIZABLE** | 不会 | 不会 | 不会 | 普通 SELECT 隐式转成 `FOR SHARE`，读写互斥 |

关于 RR 下的幻读，要分两种读来看：

- **快照读**：天然没有幻读。Read View 固定，新提交的行 `trx_id >= max_trx_id`，走可见性算法情形 ③，一律不可见。
- **当前读**：靠 **next-key lock** 锁住范围，阻止别的事务往区间里插入。

写"基本不会"而不是"不会"，是因为混用两种读时仍能构造出异常。典型例子：

```sql
-- 事务 A（RR）
BEGIN;
SELECT * FROM t WHERE id = 5;        -- 快照读，空（无此行）
-- 事务 B：INSERT INTO t VALUES (5, 'x'); COMMIT;
UPDATE t SET name = 'y' WHERE id = 5; -- 当前读，改到了这行（影响 1 行！）
SELECT * FROM t WHERE id = 5;        -- 这行突然可见了 —— 幻读
```

原因是 `UPDATE` 走当前读，改完把该行的 `trx_id` 置成了事务 A 自己的 ID，于是走可见性算法情形 ①，本事务可见。所以 RR 的幻读防护并不彻底，它防的是"当前读之后别人再插入"，防不了"快照读之后自己再当前读"。

> SERIALIZABLE 的隐式加锁只在 `autocommit = 0` 时生效。`autocommit = 1` 下的单条 `SELECT` 自成一个只读事务，不加锁也能满足串行化语义，走的还是[只读事务优化](#三只读事务优化)那条路径。

> **为什么 MySQL 默认 RR**：多数数据库（PostgreSQL、Oracle、SQL Server）默认 RC，MySQL 是少数派。历史原因是早期 binlog 只有 STATEMENT 格式，RC 下间隙锁不足，语句在从库重放可能得到不同结果，造成主从不一致。ROW 格式普及后这个约束消失了，但默认值保留了下来。互联网业务常主动改成 RC——间隙锁少、锁范围小、并发更好，且能避开上面那类混用异常。

## 七、快照读与当前读

InnoDB 里的读分两类，走完全不同的路径：

| | 快照读（一致性非锁定读） | 当前读（锁定读） |
|---|---|---|
| **语句** | 普通 `SELECT` | `SELECT ... FOR UPDATE` / `FOR SHARE`、`INSERT`、`UPDATE`、`DELETE` |
| **看到什么** | Read View 对应的历史版本 | **最新已提交版本** |
| **加锁** | 不加 | 加行锁（+ RR 下的间隙锁） |
| **靠什么** | MVCC 版本链 | 锁 |

关键点：**所有写操作都隐含一次当前读**。`UPDATE t SET a = a + 1 WHERE id = 1` 必须先读到最新值才能加 1——如果读的是快照，就会基于过期数据计算，造成丢失更新。

这也解释了一个常见困惑：

```sql
BEGIN;
SELECT balance FROM account WHERE id = 1;  -- 快照读，读到 100（旧版本）
-- 别的事务已把 balance 改成 50 并提交
UPDATE account SET balance = balance - 10 WHERE id = 1;  -- 当前读，基于 50 → 40
SELECT balance FROM account WHERE id = 1;  -- 40，不是 90
COMMIT;
```

同一事务内两条 SELECT 结果不一致，但这不违反 RR——中间那条 `UPDATE` 是当前读，它把行的 `trx_id` 改成了本事务 ID，后续快照读按情形 ① 判定可见。

**工程含义**：读出来的值不能直接用于写回。要么用 `SET col = col - 10` 让数据库自己算，要么 `SELECT ... FOR UPDATE` 把读也变成当前读，要么带版本号做乐观锁（`WHERE version = ?`）。

## 八、行锁、间隙锁与 next-key lock

InnoDB 的行锁**加在索引上**，不是加在数据行上。这条决定了很多加锁行为：

- 走**唯一索引等值**查询：只锁命中的那条记录。
- 走**普通索引**：锁住所有命中记录，RR 下还锁前后间隙。
- **没有索引可用**：退化成扫全表，**给扫过的每一行都加锁**——效果接近锁表。这是"没索引的 UPDATE 把表锁死"的真正原因，不是 InnoDB 升级成了表锁。

RR 下的三种行锁形态：

| 锁类型 | 锁什么 | 作用 |
|--------|-------|------|
| **Record Lock** | 单条索引记录 | 防止别的事务改/删这行 |
| **Gap Lock** | 两条记录之间的**开区间** | 防止别的事务往区间里插入 |
| **Next-Key Lock** | Record + 它前面的 Gap，**左开右闭** | 上面两者的组合，RR 的默认加锁单位 |

```
索引上已有值：  5      10      15
可加锁区间： (-∞,5] (5,10] (10,15] (15,+∞)
                ↑ next-key lock 的粒度：左开右闭
```

例如 `SELECT * FROM t WHERE id = 8 FOR UPDATE`（`id` 无此值）会锁住 `(5, 10)` 这个间隙，此时别的事务插入 6、7、9 都会被阻塞——这就是 RR 防幻读的手段。

补充两点：

- **Insert Intention Lock（插入意向锁）**：`INSERT` 前先在目标间隙上申请，它与 Gap Lock 冲突（所以被间隙锁挡住），但**插入意向锁之间不冲突**——同一间隙的不同位置可以并发插入。
- **RC 下基本没有间隙锁**，只保留唯一键冲突检查和外键约束检查所必需的部分。锁范围小、并发好，代价是当前读会有幻读。

> 死锁多数来自**多个事务以不同顺序加锁**。InnoDB 有死锁检测（`innodb_deadlock_detect`，默认开），发现环就回滚代价小的那个事务，报 `ERROR 1213`。业务侧的对策是统一加锁顺序 + 让事务尽量短。`SHOW ENGINE INNODB STATUS` 的 `LATEST DETECTED DEADLOCK` 段能看到最近一次死锁的双方持锁与等锁情况。

## 九、元数据锁（MDL）

除了行锁，任何访问表的语句都会拿一把**表级元数据锁**，防止执行期间表结构被改：

| 语句 | MDL 类型 |
|------|---------|
| `SELECT` | `SHARED_READ` |
| `INSERT` / `UPDATE` / `DELETE` | `SHARED_WRITE` |
| `ALTER TABLE` 等 DDL | `EXCLUSIVE`（与所有其他 MDL 互斥） |

MDL 是 **5.5 引入**的，且**持有到事务结束**才释放，不是语句结束。这带来一个典型的线上事故链：

```
① 事务 A：一个跑很久（或忘了提交）的 SELECT，持 SHARED_READ
② 事务 B：ALTER TABLE，申请 EXCLUSIVE → 被 A 挡住，进入等待队列
③ 事务 C、D、E…：普通 SELECT，申请 SHARED_READ
     → 虽然与 A 兼容，但排在 B 后面，也一起被阻塞
④ 连接数迅速打满，整张表不可用
```

关键在第 ③ 步：MDL 请求是**排队**的，一个等待中的 EXCLUSIVE 会把后面所有请求全堵住，哪怕它们彼此兼容。所以卡住的不是一个 DDL，而是这张表的全部流量。

实践对策：

- 改表前先查 `information_schema.INNODB_TRX` 有没有长事务，必要时先 kill。
- 执行 DDL 的会话里先调小 `lock_wait_timeout`（默认 31536000 秒，即一年），让它拿不到锁就快速失败退出，而不是无限期排队堵住整张表。注意这个参数管的是 MDL 等待，与管行锁的 `innodb_lock_wait_timeout` 是两个独立参数。
- 用 gh-ost / pt-online-schema-change，把改表拆成影子表 + 增量追平 + 短暂切换，只在最后切换那一刻需要极短的排他窗口。

## 十、事务能跨库吗

分两种情况，答案完全相反。

### 10.1 同实例、不同 schema：原生原子

MySQL 里的"库"（database / schema）只是个**命名空间**，底层对应数据目录下的一个子目录。InnoDB 的 redo log、undo log、事务系统都是**实例级**的，不按 schema 划分。所以：

```sql
BEGIN;
INSERT INTO solar_sdc.t1 VALUES (...);
UPDATE solar_bond.t2 SET ...;
DELETE FROM db_paper.t3 WHERE ...;
COMMIT;   -- 三个库一起提交，一起回滚
```

这是一个完整事务，ACID 都成立。不需要 `USE` 切库，直接用 `库名.表名` 限定即可。

两个前提：

- **所有表都是 InnoDB**。混了 MyISAM / CSV 这类非事务引擎，那部分改动无法回滚，MySQL 只给一个 warning，原子性就破了。
- 连接账号对这些库都有权限。

> **主从复制的坑**：如果用了 `binlog-do-db` / `replicate-do-db` 这类**库级过滤**，跨库事务会被切开或误过滤，导致主从不一致。要过滤建议用 `replicate-wild-do-table`（表级），或者干脆不跨库写。

### 10.2 不同实例：BEGIN 管不了

事务是绑在**单个连接**上的。两个 mysqld 进程是两套独立的事务系统，各自的 redo / undo 互不知情。在 A 提交成功、B 提交失败，没有任何机制帮你回滚 A。

想要跨实例的原子性，只有这几条路：

| 方案 | 机制 | 现实评价 |
|------|------|---------|
| **MySQL XA** | 原生 2PC | 能用但难用，见 §10.3 |
| **柔性事务** | 本地消息表 / MQ 事务消息 / TCC / Saga | 互联网业务主流，见 §10.4 |
| **分布式数据库** | TiDB、OceanBase、PolarDB-X 等内部做 2PC + 全局时间戳 | 换存储层，最省心 |
| **中间件** | ShardingSphere、DTM、seata-go | 本质是帮你编排上面两种 |

### 10.3 XA 事务

MySQL 原生支持 XA（`XA START` / `END` / `PREPARE` / `COMMIT` / `ROLLBACK`），由外部**事务协调者**驱动两阶段提交。少有人用，原因：

- **锁持有时间长**。`XA PREPARE` 之后行锁不释放，要等协调者下发 `XA COMMIT`。协调者宕了，这些 prepared 事务会悬挂着不放锁，后面请求全堵住，得靠 `XA RECOVER` 介入清理。
- **性能差**。一次业务操作至少两轮网络往返 + 两次刷盘。
- **历史坑**。5.7 之前 prepared 状态的 XA 事务不写 binlog，主从切换会丢数据。5.7 修了，但老环境要留意。
- **协调者本身要做高可用**，否则它就成了新的单点。

所以 XA 通常只出现在一致性要求极高、并发不大的场景（如金融对账），或被中间件封装后间接使用。

> 注意区分：这里说的是**外部 XA**（跨实例）。InnoDB 与 binlog 之间的[两阶段提交](./RedoLog机制.md#82-两阶段提交2pc)是**内部 XA**，单实例内自动完成，两者名字像但不是一回事。

### 10.4 柔性事务

如果业务能接受**最终一致**，优先柔性事务。以 MQ 事务消息为例：

```
① 发半消息到 MQ（此时消费者看不到）
② 执行本地库 A 的事务
③ 本地成功 → commit 半消息；失败 → rollback 半消息
④ MQ 回查本地事务状态兜底（防止第 ③ 步的确认丢了）
⑤ 消费者收到消息，更新库 B，失败则重试
```

代价是库 B 有延迟，且消费端必须**幂等**（重试会重复投递）。业务上能容忍中间态就划算得多。

> **分库分表的隐性变化**：如果 8 个分片都在同一实例上（只是 schema 不同），跨分片写入依然是一个原生事务。一旦分片被拆到不同实例，同样的代码就悄悄失去了原子性——这是扩容时最容易漏掉的一处语义变化，拆之前应先盘清有哪些写操作会跨分片。

## 十一、长事务的危害与排查

长事务是 InnoDB 里牵连面最广的一类问题，一个事务不提交会同时拖累四条链路：

| 影响 | 机制 |
|------|------|
| **undo 表空间膨胀** | 它的 Read View 可能需要任意旧版本，purge 不敢清理 update/delete undo |
| **行锁长期不放** | 锁到事务结束才释放，其他事务排队等锁直至超时（`innodb_lock_wait_timeout`，默认 50s） |
| **MDL 阻塞 DDL** | 见 §九，还会连带堵住后续所有普通查询 |
| **redo 无法推进 checkpoint** | 影响 redo 空间回收，见 [RedoLog §四](./RedoLog机制.md#四lsn-与-checkpoint) |

排查手段：

```sql
-- 当前运行超过 60 秒的事务
SELECT trx_id, trx_state, trx_started,
       TIMESTAMPDIFF(SECOND, trx_started, NOW()) AS duration_sec,
       trx_rows_locked, trx_query
FROM information_schema.INNODB_TRX
WHERE TIMESTAMPDIFF(SECOND, trx_started, NOW()) > 60
ORDER BY trx_started;
```

- `SHOW ENGINE INNODB STATUS` 的 **History list length** 反映待 purge 的 undo 数量，持续增长说明 purge 跟不上或被长事务卡住。
- `performance_schema.data_locks` / `data_lock_waits`（8.0）查看具体的持锁与等锁关系。

预防：

- **事务里只放必须原子的数据库操作**。RPC 调用、发 MQ、读文件、发邮件这类外部 I/O 一律挪到事务外——它们的耗时不可控，一次网络超时就能把事务拖到几十秒。
- 大批量 DML 分批提交（`LIMIT 5000` 循环），不要一个事务删几百万行。
- 应用侧别把 `autocommit=0` 和长生命周期连接组合使用；连接池归还连接前确保已 `COMMIT` / `ROLLBACK`。
- 加监控告警：事务存活时间超阈值就告警，别等表不可用了才查。

---

## 参考资料

- [MySQL 8.0 Reference Manual - InnoDB Locking and Transaction Model](https://dev.mysql.com/doc/refman/8.0/en/innodb-locking-transaction-model.html)
- [MySQL 8.0 Reference Manual - InnoDB Locking](https://dev.mysql.com/doc/refman/8.0/en/innodb-locking.html)
- [MySQL 8.0 Reference Manual - Transaction Isolation Levels](https://dev.mysql.com/doc/refman/8.0/en/innodb-transaction-isolation-levels.html)
- [MySQL 8.0 Reference Manual - Consistent Nonlocking Reads](https://dev.mysql.com/doc/refman/8.0/en/innodb-consistent-read.html)
- [MySQL 8.0 Reference Manual - InnoDB Multi-Versioning](https://dev.mysql.com/doc/refman/8.0/en/innodb-multi-versioning.html)
- [MySQL 8.0 Reference Manual - Undo Logs](https://dev.mysql.com/doc/refman/8.0/en/innodb-undo-logs.html)
- [MySQL 8.0 Reference Manual - XA Transactions](https://dev.mysql.com/doc/refman/8.0/en/xa.html)
- [MySQL 8.0 Reference Manual - Metadata Locking](https://dev.mysql.com/doc/refman/8.0/en/metadata-locking.html)
- [MySQL 8.0 Reference Manual - Statements That Cause an Implicit Commit](https://dev.mysql.com/doc/refman/8.0/en/implicit-commit.html)
