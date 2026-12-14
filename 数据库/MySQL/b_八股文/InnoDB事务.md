# InnoDB 事务

> 梳理 InnoDB 的事务实现：ACID 与四个底层机制的对应、事务边界（autocommit / 隐式事务 / 显式 `BEGIN`）、只读事务优化、Undo Log 版本链与 MVCC 的可见性判断、四种隔离级别与读异常（含生产上降 RC 的取舍与补偿手段）、快照读与当前读的加锁差异、S/X 锁与 next-key lock 的加锁规则、元数据锁，以及事务能否跨库（同实例跨 schema、XA、柔性事务）。redo 的物理结构与两阶段提交见《[Redo Log 机制](./RedoLog机制.md)》，隐藏字段的字节布局与 purge 流程见《[InnoDB 存储结构与索引](./InnoDB存储结构与索引.md)》。整理自 [MySQL 8.0 Reference Manual - InnoDB Locking and Transaction Model](https://dev.mysql.com/doc/refman/8.0/en/innodb-locking-transaction-model.html)。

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
    - [4.1 Undo Record 到底存什么](#41-undo-record-到底存什么)
    - [4.2 两类 undo 的生命周期不同](#42-两类-undo-的生命周期不同)
    - [4.3 版本链的形成](#43-版本链的形成)
  - [五、MVCC：Read View 与可见性判断](#五mvccread-view-与可见性判断)
    - [5.1 Read View 的四个字段](#51-read-view-的四个字段)
    - [5.2 可见性算法](#52-可见性算法)
    - [5.3 RR 与 RC 的 Read View 创建时机](#53-rr-与-rc-的-read-view-创建时机)
  - [六、隔离级别与读异常](#六隔离级别与读异常)
    - [6.1 三种读异常与隔离级别对照](#61-三种读异常与隔离级别对照)
    - [6.2 为什么 MySQL 默认 RR，生产上却常降 RC](#62-为什么-mysql-默认-rr生产上却常降-rc)
    - [6.3 降到 RC 后，一致性靠什么补](#63-降到-rc-后一致性靠什么补)
  - [七、快照读与当前读](#七快照读与当前读)
    - [7.1 当前读会不会读到未提交数据](#71-当前读会不会读到未提交数据)
    - [7.2 先快照读、再当前读、最后普通读](#72-先快照读再当前读最后普通读)
  - [八、行锁、间隙锁与 next-key lock](#八行锁间隙锁与-next-key-lock)
    - [8.1 S 锁与 X 锁](#81-s-锁与-x-锁)
    - [8.2 三种锁形态](#82-三种锁形态)
    - [8.3 加锁规则：两原则、两优化、一个 bug](#83-加锁规则两原则两优化一个-bug)
    - [8.4 间隙锁的性质：为什么它和"一串行锁"不是一回事](#84-间隙锁的性质为什么它和一串行锁不是一回事)
    - [8.5 FOR SHARE 与 FOR UPDATE](#85-for-share-与-for-update)
    - [8.6 gap lock 到底解决了什么](#86-gap-lock-到底解决了什么)
    - [8.7 锁的观测与死锁排查](#87-锁的观测与死锁排查)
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

> `autocommit=1` 时执行 `BEGIN` / `START TRANSACTION`，会开启一个显式多语句事务，但**不会把会话变量 `@@autocommit` 改成 0**。`COMMIT` / `ROLLBACK` 后，该会话继续按原来的 `autocommit=1` 工作。

### 2.2 DML 照写 redo 与 undo

不管有没有敲 `BEGIN`，一条 `INSERT` / `UPDATE` / `DELETE` 该做的事都会做：

| 机制 | 是否写 | 原因 |
|------|--------|------|
| redo log | 写 | 崩溃恢复的地基，任何页面修改都得先有 redo（WAL） |
| undo log | 写 | 语句可能失败要回滚；其他事务的快照读要靠它找旧版本 |
| binlog | 写（若开启） | 主从复制、时间点恢复 |
| 行锁 | 加 | 只是 commit 得快，锁持有时间短 |

undo log 本身也存在页里，改 undo 页同样产生 redo；这是“用 redo 保护 undo”的 WAL 设计，和业务行页的 redo 一样都用于崩溃恢复。InnoDB 与 binlog 的提交协调见 [RedoLog §8.2](./RedoLog机制.md#82-两阶段提交2pc)。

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
- **多数 DDL 不吃这套**：普通 `ALTER TABLE`、`CREATE TABLE`、`TRUNCATE` 等会**隐式提交**当前事务（通常在执行前提交，成功后再提交 DDL 自身事务）。MySQL 8.0 的 atomic DDL 保证 DDL 本身原子，但它不能被用户 `ROLLBACK` 撤销。`CREATE/DROP TEMPORARY TABLE` 等存在例外，应以官方“隐式提交语句”清单为准。

## 三、只读事务优化

单条 `SELECT` 在 autocommit 下同样"是一个事务"，但 InnoDB 对它做了大幅减负——**read-only transaction 优化**。

### 3.1 单条 SELECT 省掉了什么

| 项目 | 执行了写操作的读写事务 | 只做一致性非锁定读的只读事务 |
|------|---------|---------|
| 分配 `trx_id` | 要（全局计数器，高并发下有争抢） | **不分配** |
| 挂进全局读写事务链表 | 要 | **不挂** |
| 分配 undo segment | 要 | **不分配** |
| 写 redo / undo | 写 | **都不写** |
| 加行锁 | 写入目标会加 | **不加**（走快照读） |

典型触发条件：`autocommit=1` + 单条 `SELECT` + 不带 `FOR UPDATE` / `FOR SHARE`；或显式声明 `START TRANSACTION READ ONLY`。这里的“省掉什么”是概念化总结，具体内部对象和分配时机会随版本、语句路径而异，不应理解为所有读写事务都在 `BEGIN` 时立刻分配这些资源。

所以它"是事务"，但成本接近于零。核心只留下一样：**Read View**，用来配合 undo 版本链做 MVCC，保证语句执行期间看到的是一个静止快照——哪怕扫全表扫了 10 秒，中途别人改了数据也不会读到。

### 3.2 什么情况下退化成读写事务

```sql
SELECT ... FOR UPDATE;   -- 排他锁
SELECT ... FOR SHARE;    -- 共享锁（旧写法 LOCK IN SHARE MODE）
```

这些是**当前读**，要进入锁系统，不再属于“autocommit 单条非锁定 SELECT”的快速路径。显式 `START TRANSACTION READ ONLY` 则是硬约束：不能靠执行锁定读或修改普通 InnoDB 表把它自动“升级”为读写事务；需要写或锁定读时应开启普通事务（临时表有特殊规则）。

而且在 autocommit 下，即便语句执行期间取得了锁，**语句提交后锁就释放了**，不能保护后续语句。想靠它锁住一行再做后续判断，必须包在显式事务里：

```sql
BEGIN;
SELECT * FROM t WHERE id = 1 FOR UPDATE;   -- 锁住
-- 业务判断
UPDATE t SET ... WHERE id = 1;
COMMIT;                                     -- 到这里才放锁
```

## 四、Undo Log 与版本链

Undo Log 记录的是**撤销本次修改、重建前一版本所需的结构化二进制信息**，不是一条反向 SQL，也不一定无条件复制整行。它同时服务两个用途——**回滚**（原子性）和**MVCC 快照读**（隔离性）。

### 4.1 Undo Record 到底存什么

Undo 的具体格式随 MySQL 版本、行格式和操作类型而变，但可以抓住以下语义：

- **insert undo**：保存定位新插入记录并撤销它所需的信息，核心是聚簇索引键。回滚时把该记录删除；插入前的逻辑版本就是“不存在”。
- **update undo**：保存记录定位信息、被修改列的旧值、修改前的 `DB_TRX_ID`、修改前的 `DB_ROLL_PTR`，以及回滚、二级索引维护和 purge 所需的附加信息。应用一次 update undo，就能从当前版本构造出上一个逻辑版本。
- **delete undo**：InnoDB 的删除通常先做 **delete-mark**，不是马上物理移除记录；其撤销信息属于 update undo 范畴，用于恢复删除标记和旧版本。等没有 Read View 再需要该记录后，purge 才物理清理索引记录。

例如 `name: Alice -> Bob`，聚簇索引页保存当前的 `Bob`，对应 undo 至少要能表达“旧 `name` 是 `Alice`、旧事务 ID 和旧回滚指针是什么”。下一次又改成 `Carol` 后，逻辑关系是：

```text
聚簇索引当前记录 Carol
        │ DB_ROLL_PTR
        ▼
undo：应用后还原为 Bob
        │ 旧 DB_ROLL_PTR
        ▼
undo：应用后还原为 Alice
```

Undo 的磁盘组织可概括为：

```text
Undo Tablespace
└── Rollback Segment（回滚段）
    └── Undo Log / Undo Segment
        └── Undo Page
            └── Undo Record
```

`DB_ROLL_PTR` 是一个编码后的 7 字节回滚指针，可定位到相应回滚段、Undo Page 和页内记录。Undo Page 自身也是 InnoDB 页面；对普通持久表而言，写 undo 页面也受 redo 保护。

### 4.2 两类 undo 的生命周期不同

| 类型 | 用途 | 提交后能否立刻丢弃 |
|------|------|-----------------|
| **insert undo** | 只用于回滚 | **可以进入清理/复用流程**。插入的行在提交前对别人不可见，没有"旧版本"需要保留；这不等于对应磁盘文件立刻缩小 |
| **update / delete undo** | 回滚 + MVCC | **不能**。要等 purge 线程确认没有活跃事务的 Read View 还需要这个旧版本 |

这就是长快照事务卡住 purge 的机制：事务长时间持有一个旧 Read View，purge 不敢清理该视图仍可能访问的历史版本，undo 表空间持续膨胀。仅仅执行了 `BEGIN` 但尚未建立一致性快照，不能简单等同于“已经钉住所有旧版本”；长写事务自己的 undo 在事务结束前当然也不能清理。

### 4.3 版本链的形成

每行聚簇索引记录都带两个与 MVCC 直接相关的隐藏字段（字节布局见[存储结构 §4.2](./InnoDB存储结构与索引.md#42-compact-行格式的字节布局)）：

- **`DB_TRX_ID`**（6B）：最后一次修改这行的事务 ID。
- **`DB_ROLL_PTR`**（7B）：指向该行上一个版本的 undo 记录。

若表没有主键或合适的非空唯一索引，InnoDB 还会生成 6 字节的 **`DB_ROW_ID`** 作为聚簇索引键；它用于行定位，不参与 Read View 的可见性判断。

多次修改就串成一条**版本链**，链头在聚簇索引叶子页（当前版本），历史版本由 undo 逐步构造。下图为逻辑示意，不表示每条 undo 都保存完整旧行：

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
③ trx_id >= max_trx_id      → 不可见   （Read View 后才分配到 ID 的事务）
④ min_trx_id <= trx_id < max_trx_id：
      trx_id ∈ m_ids  → 不可见         （快照瞬间还活跃，即未提交）
      trx_id ∉ m_ids  → 可见           （快照瞬间已提交）
```

不可见就顺着 `DB_ROLL_PTR` 取上一个版本，重复判断。

情形 ④ 是这套算法的关键：事务 ID 按分配顺序单调递增，但通常是按需、延迟分配，并不等同于 `BEGIN` 顺序；无论如何，**ID 分配顺序与提交顺序都可能不同**。ID 落在区间内的事务可能已经提交（可见），也可能还在运行（不可见），只看 ID 大小判断不出来，必须查 `m_ids` 这份名单。

### 5.3 RR 与 RC 的 Read View 创建时机

**仅就一致性非锁定读的 MVCC 可见性而言**，两者使用同一套版本判断算法，主要差别是**什么时候生成 Read View**：

| 隔离级别 | 生成时机 |
|---------|---------|
| **RC**（读已提交） | **每条**快照读语句都新建一个 |
| **RR**（可重复读，MySQL 默认） | 事务内**第一次**快照读时建立，之后一直复用到事务结束 |

所以“可重复读”主要在**跨多条语句的事务内**体现出来：

```sql
-- autocommit 下：两次可能读到不同结果
SELECT * FROM t WHERE id = 1;   -- Read View A，用完即弃
SELECT * FROM t WHERE id = 1;   -- Read View B（全新）

-- 显式事务内，若本事务未修改该行，RR 下两次快照读相同
BEGIN;
SELECT * FROM t WHERE id = 1;   -- 建立 Read View
SELECT * FROM t WHERE id = 1;   -- 复用同一个
COMMIT;
```

对于 autocommit 下的**单条普通快照读**，RR 和 RC 都只有一个语句级快照，结果语义通常看不出区别；锁定读和加锁范围仍可能不同。

> `START TRANSACTION WITH CONSISTENT SNAPSHOT` 会在**开启事务时立即**建立 Read View，不等第一条 SELECT。

## 六、隔离级别与读异常

### 6.1 三种读异常与隔离级别对照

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

- **快照读**：同一个 Read View 下不会看到快照建立后才提交的新行。新版本要么事务 ID 不小于高水位，要么其创建事务仍在 `m_ids` 中，都会判为不可见。
- **当前读**：靠 **next-key lock** 锁住范围，阻止别的事务往区间里插入。

写“基本不会”而不是“不会”，是因为混用两种读时仍能构造出结果集变化。典型例子：

```sql
-- 事务 A（RR）
BEGIN;
SELECT * FROM t WHERE id = 5;        -- 快照读，空（无此行）
-- 事务 B：INSERT INTO t VALUES (5, 'x'); COMMIT;
UPDATE t SET name = 'y' WHERE id = 5; -- 当前读，改到了这行（影响 1 行！）
SELECT * FROM t WHERE id = 5;        -- 这行突然可见了 —— 幻读
```

原因是 `UPDATE` 基于当前版本找到新行，改完把该行的 `trx_id` 置成了事务 A 自己的 ID，于是走可见性算法情形 ①，本事务可见。这个案例常被称为 RR 下“自己造成的幻读”，严格说它混合了快照读、当前读和本事务写入，并不是另一个事务绕过 next-key lock 插入。

> SERIALIZABLE 的隐式加锁只在 `autocommit = 0` 时生效。`autocommit = 1` 下的单条 `SELECT` 自成一个只读事务，不加锁也能满足串行化语义，走的还是[只读事务优化](#三只读事务优化)那条路径。

### 6.2 为什么 MySQL 默认 RR，生产上却常降 RC

多数数据库（PostgreSQL、Oracle、SQL Server）默认 RC，MySQL 是少数派。历史原因是早期 binlog 只有 STATEMENT 格式，必须靠 RR + 间隙锁才能保证主从一致，详见 [§8.6](#86-gap-lock-到底解决了什么)。ROW 格式普及后这个约束消失了，但默认值保留了下来。

互联网业务常主动降到 RC，收益有三块：

- **间隙锁基本消失**，锁范围小、死锁率显著下降。
- **不匹配的行锁语句结束就释放**（RR 下要等事务提交）。
- **semi-consistent read**：`UPDATE` 撞到被别人锁住的行时，InnoDB 会去读该行最新已提交版本判断是否匹配 `WHERE`，不匹配就直接跳过，不加锁也不等待。RR 下没有这个优化，会老老实实排队。

代价就是 §6.1 表格里那两栏——不可重复读和幻读都放开了。

**硬性前提：不能使用纯 STATEMENT 格式记录 InnoDB 的 RC 事务。** 推荐明确配置 `binlog_format=ROW`；若使用 `MIXED`，这类事务会自动切换为 row-based。RC + STATEMENT 会报错：

```
ERROR 1665 (HY000): Cannot execute statement: impossible to write to binary log
since BINLOG_FORMAT = STATEMENT and at least one table uses a storage engine
limited by row-based logging.
```

```ini
transaction_isolation = READ-COMMITTED
binlog_format = ROW
```

### 6.3 降到 RC 后，一致性靠什么补

RC 不"保证"不可重复读和幻读不发生，前提是**接受**它们，然后在应用层把真正需要一致性的地方显式兜住。四件工具：

**① 把逻辑压进单条 SQL。** 绝大多数"读—改—写"根本不需要跨语句一致：

```sql
-- 不要：基于陈旧值算
SELECT stock FROM item WHERE id = 1;      -- 读到 5
UPDATE item SET stock = 4 WHERE id = 1;

-- 要：计算和条件都交给数据库
UPDATE item SET stock = stock - 1 WHERE id = 1 AND stock >= 1;
-- 检查 affected_rows，0 就是库存不足
```

`UPDATE` / `DELETE` 要基于当前版本加锁和修改，不会沿用事务早先的 Read View；但 RC 与 RR 的扫描加锁范围、未命中锁释放等行为仍有差异。这一条能覆盖大部分场景。

**② 需要跨语句一致读 → 显式加锁。** RC 下 `FOR UPDATE` 的行锁一样持有到提交，重复读就有了：

```sql
BEGIN;
SELECT balance FROM acct WHERE id = 1 FOR UPDATE;
-- 业务判断，期间该行值不会变
UPDATE acct SET balance = ... WHERE id = 1;
COMMIT;
```

**③ 乐观锁。** 高并发下比 `FOR UPDATE` 更常用，不占锁：

```sql
UPDATE acct SET balance = 70, version = version + 1
WHERE id = 1 AND version = 3;
-- affected_rows = 0 → 被别人改过，重试
```

**④ 防"范围内不许插入" → 唯一索引。** 这是 RC 下最需要改思路的地方。没有间隙锁兜底，就别靠"先查再插"：

```sql
-- 不可靠：查完到插入之间别人能插进来
SELECT COUNT(*) FROM booking WHERE room = 1 AND date = '2026-08-20';
INSERT INTO booking ...

-- 可靠：让唯一约束去挡
ALTER TABLE booking ADD UNIQUE KEY uk_room_date (room, date);
INSERT INTO booking ...   -- 冲突报 1062，捕获处理；或用 ON DUPLICATE KEY UPDATE
```

唯一键检查在 RC 下依然加间隙锁，所以这条路有保障。**能建唯一索引就建**，比任何隔离级别都可靠。复杂的范围约束（"这个时段不能有重叠预约"这种建不了唯一键的）才需要上应用层锁或分布式锁。

**兜底：隔离级别可以按事务设。** 全局 RC，个别真需要一致性快照的事务单独升 RR：

```sql
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;  -- 不带 SESSION/GLOBAL，只影响下一个事务
BEGIN;
-- 对账 / 报表 / 多表关联导出
COMMIT;                                            -- 用完自动回到 RC
```

> 一个坑：`START TRANSACTION WITH CONSISTENT SNAPSHOT` 在 RC 下会被**静默忽略**（只发一个 warning），它只对 RR 有效。RC 环境下想拿一致性快照，必须先按上面这样显式切到 RR。

## 七、快照读与当前读

InnoDB 里的读分两类，走完全不同的路径：

| | 快照读（一致性非锁定读） | 当前读（锁定读） |
|---|---|---|
| **语句** | 普通 `SELECT` | `SELECT ... FOR UPDATE` / `FOR SHARE`、`INSERT`、`UPDATE`、`DELETE` |
| **看到什么** | Read View 判定可见的版本 | 成功取得所需锁后可操作的**当前版本**；不会脏读其他事务的未提交值 |
| **加锁** | 不加 | 加行锁（+ RR 下的间隙锁） |
| **靠什么** | Read View + undo 版本链 | 当前版本访问 + 锁 |

关键点：**所有写操作都要基于当前版本定位、加锁和修改**。`UPDATE t SET a = a + 1 WHERE id = 1` 不能沿用本事务早先 Read View 里的旧值来计算。

### 7.1 当前读会不会读到未提交数据

RC 和 RR 下都不会读到**其他事务**未提交的数据。假设事务 A 已经把 `balance` 从 100 改为 200、持有该记录的 X 锁但尚未结束，事务 B 执行：

```sql
SELECT balance FROM account WHERE id = 1 FOR UPDATE;
```

B 也要申请冲突的锁，因此进入 **InnoDB 行锁等待（lock wait）**，而不是绕过锁读到未提交的 200：

```text
A 持有记录 X 锁
        │
B 申请冲突的 X 锁 → 等待
        ├── A COMMIT   → B 获锁，读到已提交的 200
        └── A ROLLBACK → B 获锁，读到回滚后的 100
```

因此“当前读读最新数据”更严谨的说法是：**它试图读取并锁定当前版本；若当前版本受其他未提交事务的冲突锁保护，就等待其提交或回滚，然后基于那时可操作的版本继续执行。** 它不是 dirty read，也不保证值固定在 SQL 刚开始的时刻。

例外不是脏读：事务始终能看到**自己的未提交修改**。另外 `NOWAIT` 可以拿不到锁就立即报错，`SKIP LOCKED` 可以跳过被锁记录。

锁等待的常见结局：

- 超过 `innodb_lock_wait_timeout`，报 `ERROR 1205`。默认只回滚发生超时的语句，不自动回滚整个事务（`innodb_rollback_on_timeout` 会影响此行为），应用通常应显式回滚或重试整个业务事务。
- 形成等待环时，InnoDB 的死锁检测通常选择一个事务回滚，报 `ERROR 1213`。

### 7.2 先快照读、再当前读、最后普通读

假设初值为 100，事务 B 第一次普通 `SELECT` 已建立快照；随后事务 A 把值改成 200 并提交。

**RR，中间只是锁定读：**

```sql
BEGIN;
SELECT balance FROM account WHERE id = 1;             -- ① 快照读：100
-- A 将其更新为 200 并提交
SELECT balance FROM account WHERE id = 1 FOR UPDATE;  -- ② 当前读：200
SELECT balance FROM account WHERE id = 1;             -- ③ 快照读：100
```

结果可以是 `100 -> 200 -> 100`。第 ② 步只是读到并锁住当前版本，**不会刷新第 ① 步的 Read View，也没有产生本事务的新行版本**；第 ③ 步继续使用原 Read View。

**RR，中间实际执行 UPDATE：**

```sql
BEGIN;
SELECT balance FROM account WHERE id = 1;              -- ① 100
-- A 将其更新为 200 并提交
UPDATE account SET balance = 300 WHERE id = 1;         -- ② 基于当前行修改
SELECT balance FROM account WHERE id = 1;              -- ③ 300
```

第 ③ 步能看到 300，因为它是当前事务自己的未提交版本。这不是原 Read View 被刷新，而是“读己之写”的可见性规则。若写法是 `SET balance = balance + 10`，则会基于当前的 200 算出 210，而不是基于旧快照的 100 算出 110。

**RC：** 每条普通 `SELECT` 都创建新 Read View，因此最后一次通常读到 200；它读到的是**该语句新快照下的最新可见已提交版本**，并不是在复用当前读的结果。对同一行而言，前面的 `FOR UPDATE` 通常持锁到事务结束，也会阻止别人随后再修改它。

这也解释了一个常见困惑：

```sql
BEGIN;
SELECT balance FROM account WHERE id = 1;  -- 快照读，读到 100（旧版本）
-- 别的事务已把 balance 改成 50 并提交
UPDATE account SET balance = balance - 10 WHERE id = 1;  -- 基于当前的 50 → 40
SELECT balance FROM account WHERE id = 1;  -- 40，不是 90
COMMIT;
```

同一事务内两条 SELECT 结果不一致，但这不违反 RR——中间那条 `UPDATE` 基于当前版本完成修改，把行的 `trx_id` 改成了本事务 ID，后续快照读按情形 ① 判定可见。

**工程含义**：读出来的值不能直接用于写回。要么用 `SET col = col - 10` 让数据库自己算，要么 `SELECT ... FOR UPDATE` 把读也变成当前读，要么带版本号做乐观锁（`WHERE version = ?`）。

## 八、行锁、间隙锁与 next-key lock

InnoDB 的行锁**加在索引上**，不是加在数据行上。这条决定了很多加锁行为：

- 走**唯一索引等值**查询：只锁命中的那条记录。
- 走**普通索引**：锁住所有命中记录，RR 下还锁前后间隙。
- **没有索引可用**：退化成扫全表，锁定读或 DML 会在扫描期间对访问到的索引记录加锁；RR 下大量锁通常持有到事务结束，效果可能接近锁表。RC 下不匹配记录的锁可以在语句执行中或语句结束前后释放，因此不能一概说“全表所有行都锁到提交”。这不是 InnoDB 自动升级成了表锁。

讨论锁的时候有两个正交的维度，混在一起就说不清了：

- **锁什么范围**：Record Lock / Gap Lock / Next-Key Lock，见 §8.2。
- **以什么模式锁**：S（共享）/ X（排他），见 §8.1。

所以"锁了哪几行"这种说法是不精确的，得说"**哪个索引上、以什么模式、锁了哪些区间**"。

### 8.1 S 锁与 X 锁

S = shared lock（共享锁/读锁），X = exclusive lock（排他锁/写锁），这是 InnoDB 所有锁的两个基础模式。行级兼容性：

| | 请求 S | 请求 X |
|---|---|---|
| 已持有 S | ✅ 兼容 | ❌ 等待 |
| 已持有 X | ❌ 等待 | ❌ 等待 |

**读读共享，读写互斥，写写互斥。** 持有 S 能读、别人也能同时读但谁都不能改；持有 X 能读能改、别人什么都不能做。

**还有一层：表级意向锁 IS / IX。** InnoDB 是多粒度锁，加行锁前会自动在表上加一个意向锁——要加行级 S 就先加表级 **IS**，要加行级 X 就先加表级 **IX**：

| | IS | IX | S | X |
|---|---|---|---|---|
| **IS** | ✅ | ✅ | ✅ | ❌ |
| **IX** | ✅ | ✅ | ❌ | ❌ |
| **S** | ✅ | ❌ | ✅ | ❌ |
| **X** | ❌ | ❌ | ❌ | ❌ |

关键是 **IX 与 IX 兼容**，所以正常并发 DML 之间表级这层从不阻塞，冲突判断全落到行级。它存在的意义是性能：想加表级 X 锁时，不用遍历全表每一行检查行锁，只看表上有没有 IS/IX 就够了，O(1) 而不是 O(n)。表级 S/X 一般来自 `LOCK TABLES ... READ/WRITE` 和部分 DDL。

各语句对应什么锁：

```sql
-- 无锁：RR/RC 下走 MVCC 快照读
SELECT * FROM t WHERE id = 5;

-- IS + 行级 S next-key
SELECT * FROM t WHERE id = 5 FOR SHARE;

-- IX + 行级 X next-key
SELECT * FROM t WHERE id = 5 FOR UPDATE;
UPDATE / DELETE ...

-- IX + 新行 X record lock + 目标间隙的插入意向锁
INSERT INTO t VALUES (7,7,7);
```

`INSERT` 有个坑值得单独记：普通 `INSERT` 发生重复键错误时，会对冲突的唯一索引记录申请 S 锁，多个会话可能因此出现死锁。不要把所有扩展写法都概括成“先 S 后升级 X”：`INSERT ... ON DUPLICATE KEY UPDATE` 对需要更新的冲突行申请 X 锁，`REPLACE` 也需要足以删除/替换冲突行的排他锁；`INSERT IGNORE` 则与普通重复键处理路径更接近。具体锁还取决于冲突发生在主键还是唯一二级索引。

> 另有一套与 InnoDB 行锁完全独立的表级锁：server 层的元数据锁 MDL，见[§九](#九元数据锁mdl)。

### 8.2 三种锁形态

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

最后一条记录到正无穷之间的间隙，由一条叫 **`supremum`** 的伪记录封口，`data_locks` 里显示为 `supremum pseudo-record`。所以 `WHERE id > 15` 会锁到 `(15, +∞)`。

补充两点：

- **Insert Intention Lock（插入意向锁）**：`INSERT` 前先在目标间隙上申请，它与 Gap Lock 冲突（所以被间隙锁挡住），但**插入意向锁之间不冲突**——同一间隙的不同位置可以并发插入。
- **RC 下基本没有间隙锁**，只保留唯一键冲突检查和外键约束检查所必需的部分。锁范围小、并发好，代价见 [§6.3](#63-降到-rc-后一致性靠什么补)。

### 8.3 加锁规则：两原则、两优化、一个 bug

丁奇总结的这套规则**只在 RR 下成立**：

1. **原则 1**：加锁的基本单位是 next-key lock，**前开后闭**。
2. **原则 2**：只有查找过程中**访问到**的对象才加锁。
3. **优化 1**：**唯一索引上的等值查询**，若命中记录，next-key lock 退化成 **record lock**（间隙不锁）。
4. **优化 2**：索引上的等值查询，**向右遍历时最后一个值不满足**等值条件，next-key lock 退化成 **gap lock**（记录本身不锁）。
5. **一个 bug**：**唯一索引上的范围查询**会一直访问到第一个不满足条件的值为止，多锁一个区间。

对着一张具体的表看。`id` 是主键，`c` 上有普通索引：

```sql
CREATE TABLE t (
  id INT PRIMARY KEY,
  c  INT,
  d  INT,
  KEY c(c)
) ENGINE=InnoDB;

INSERT INTO t VALUES (0,0,0),(5,5,5),(10,10,10),(15,15,15),(20,20,20),(25,25,25);
```

```sql
-- ① 唯一索引等值命中 → 优化 1，只锁 id=5 这一行
SELECT * FROM t WHERE id = 5 FOR UPDATE;

-- ② 唯一索引等值未命中：访问到 (5,10]，但 10 不满足 → 优化 2 退化为间隙锁 (5,10)
SELECT * FROM t WHERE id = 7 FOR UPDATE;
--    插入 id=8 阻塞；UPDATE id=10 不阻塞（10 本身没被锁）

-- ③ 普通索引等值：访问 c=5 加 (0,5]，右移到 c=10 不满足 → 退化为 (5,10)
--    最终在索引 c 上锁住 (0,10)，主键上不加锁
SELECT id FROM t WHERE c = 5 FOR SHARE;
--    UPDATE t SET d=1 WHERE id=5 不阻塞（走主键，没碰 c 索引）

-- ④ 唯一索引范围：先等值定位 id=10 → record lock；再范围右移 → next-key (10,15]
SELECT * FROM t WHERE id >= 10 AND id < 11 FOR UPDATE;

-- ⑤ 普通索引范围：不适用优化 1，(5,10] 和 (10,15] 都是完整 next-key lock
SELECT * FROM t WHERE c >= 10 AND c < 11 FOR UPDATE;

-- ⑥ 那个 bug：本该锁到 15 就够，实际多锁一个 (15,20]
SELECT * FROM t WHERE id > 10 AND id <= 15 FOR UPDATE;
```

**间隙由当前实际存在的索引记录切分**，与值是否连续无关。如果上表 `id` 是 1~25 稠密自增，切出的是 `(-∞,1] (1,2] … (24,25] (25,+supremum]` 共 26 个区间，规则完全一样——只不过 `(5,6)` 对 INT 列是空集，塞不进任何值，于是等值查询必然命中（优化 1 生效，间隙锁根本不出现），范围查询的 gap 部分也拦不住任何插入。稠密整数主键上的间隙锁基本是免费的。

但有三处例外仍会咬人：

- **尾部 `(25, +supremum]`** 是唯一非空的间隙，而新的自增插入全落在这。`SELECT * FROM t WHERE id > 20 FOR UPDATE` 会**阻塞所有新插入**，稠密表上最容易踩的就是它。
- **删除会重新打开间隙**。`DELETE` 掉 `id=10` 并提交后，`WHERE id = 10 FOR UPDATE` 变成未命中，走优化 2 退化为 `(9,11)` 的间隙锁。线上表有软删或清理任务就不是真稠密了。
- **非整数类型没有"稠密"这回事**。`DECIMAL` / `VARCHAR` / `DATETIME(6)` 相邻两值之间永远有无穷多个可插入值。

真正的间隙锁麻烦几乎都在**二级索引**上——主键再稠密，`KEY c(c)` 上的 c 值通常重复且离散，例 ③ 那种查询照样锁出一大片。

### 8.4 间隙锁的性质：为什么它和"一串行锁"不是一回事

区别不在锁住多大范围，而在**冲突规则**和**保护对象**：

| | 与 record lock | 与 gap lock | 与插入意向锁 |
|---|---|---|---|
| **record lock** | 冲突 | 不冲突 | 不冲突※ |
| **gap lock** | 不冲突 | **不冲突** | **冲突** |

※ 插入新行不需要抢已存在行的 record lock，除非撞了唯一键（见 §8.1）。

- **record lock 互斥**，它保护"这行现有数据不被改/删"。两个事务不可能同时 X 锁同一行。
- **gap lock 不互斥**，它唯一的作用是**禁止往区间里插入**。两个事务可以同时持有 `(5,10)` 的间隙锁，谁都不用等。

有个反直觉的点：**gap lock 的 S 与 X 没有区别**。官方文档称它是 "purely inhibitive"（纯抑制性），`S,GAP` 与 `X,GAP` 效果完全一样，都只拦插入。而 record lock 的 S/X 是严格区分的。

死锁形态因此完全不同。间隙锁的经典死锁是：A、B 各自拿到同一个间隙锁（不冲突，都成功），然后各自要往里插入，插入意向锁被对方的间隙锁挡住 → 互相等。这个模式在纯 record lock 下不存在。

另外**没法主动要求"只加 record lock"**。RR 下范围扫描 InnoDB 一律给 next-key，不可配。真想要"一串行锁"，只有降到 RC（见 [§6.2](#62-为什么-mysql-默认-rr生产上却常降-rc)）。

### 8.5 FOR SHARE 与 FOR UPDATE

`FOR SHARE`（8.0.1 起的写法，等价于旧的 `LOCK IN SHARE MODE`）加的是 **S 型 next-key lock**，结构与 `FOR UPDATE` 完全一样，加锁规则（§8.3）也一样，只是模式从 X 换成 S。

差异全在 record 部分：多个事务可以同时 `FOR SHARE` 同一行。而 **gap 部分没有 S/X 之分**，所以在防插入这件事上两者能力**相同**，`FOR SHARE` 并不"更轻"——这点常被误解。

**最容易踩的坑是锁升级死锁**：

```sql
-- 事务 A                              -- 事务 B
BEGIN;
SELECT * FROM t WHERE id=1 FOR SHARE;
                                       BEGIN;
                                       SELECT * FROM t WHERE id=1 FOR SHARE;  -- 成功，S 兼容
UPDATE t SET d=d+1 WHERE id=1;         -- 等 B 的 S
                                       UPDATE t SET d=d+1 WHERE id=1;         -- 等 A 的 S → 死锁
```

“先 `FOR SHARE` 查一下，再 `UPDATE`”在多个并发事务都走 S→X 升级时**很容易死锁**。**打算改就直接 `FOR UPDATE`**，别走 S→X 升级。

**覆盖索引下有个不对称**：

```sql
-- 覆盖索引（只取 id），FOR SHARE 只锁索引 c，不回表锁主键
SELECT id FROM t WHERE c = 5 FOR SHARE;
--    UPDATE t SET d=1 WHERE id=5 不阻塞

-- 同样覆盖索引，FOR UPDATE 会顺带给主键 id=5 加行锁
SELECT id FROM t WHERE c = 5 FOR UPDATE;
--    UPDATE t SET d=1 WHERE id=5 阻塞
```

因为 InnoDB 知道 `FOR UPDATE` 意味着接下来要改数据，主键行必须锁上；`FOR SHARE` 没这个语义，覆盖索引下就不回表。不是覆盖索引时（`SELECT *`）两者都会锁主键行，没有区别。

两者都支持 `NOWAIT` / `SKIP LOCKED`（8.0.1+）：

```sql
SELECT * FROM t WHERE id=1 FOR UPDATE NOWAIT;      -- 拿不到锁立刻报 3572，不等待
SELECT * FROM t WHERE c=5 FOR UPDATE SKIP LOCKED;  -- 跳过被锁行，常用于队列取任务
```

`SKIP LOCKED` 返回的结果集不一致，别用在需要精确性的地方。

**`FOR SHARE` 的适用面其实很窄**，主要是外键式的一致性校验——要确认父记录存在且在本事务结束前不被删改，但自己不改它（InnoDB 做外键检查时加的就是 S 锁）：

```sql
SELECT status FROM account WHERE id = 100 FOR SHARE;
INSERT INTO orders (account_id, ...) VALUES (100, ...);
```

其他场景基本没必要：只读用快照读（零锁），要改就 `FOR UPDATE`。

### 8.6 gap lock 到底解决了什么

防幻读的是 **gap lock 那部分**，next-key lock 只是"record + gap"的打包单位。而 gap lock 的用途也不止防幻读。

**为什么行锁不够**：行锁只能锁住**已存在的行**，而"插入一条新记录"改的是记录之间的**间隙**。要拦住它，就得有能锁住"还不存在的行"的东西。

**更硬的历史动机是 binlog 一致性。** 假设没有间隙锁，`d` 列无索引：

```sql
-- A: BEGIN; SELECT * FROM t WHERE d=5 FOR UPDATE;   -- 只锁住 id=5 这一行
-- B: UPDATE t SET d=5 WHERE id=0;  COMMIT;          -- (0,0,0) → (0,0,5)
-- C: INSERT INTO t VALUES (1,1,5); COMMIT;
-- A: UPDATE t SET d=100 WHERE d=5;  COMMIT;
```

主库最终只有 `id=5` 变成 `d=100`。但 binlog 按提交顺序记录，A 的语句排在最后，备库回放 `UPDATE t SET d=100 WHERE d=5` 时 `id=0`、`id=1` 已经在那了，**三行全被改成 100** → 主备不一致。这就是 MySQL 默认 RR 的由来（[§6.2](#62-为什么-mysql-默认-rr生产上却常降-rc)）。

**还有两个跟幻读无关的用途**，这也是 RC 下间隙锁不会完全消失的原因：**唯一键冲突检查**（插入前确认没有重复值）和**外键约束检查**。`SERIALIZABLE` 也是靠这套机制——把普通 `SELECT` 隐式变成 `FOR SHARE`。

**它没解决什么**：RR + next-key lock ≠ serializable。最典型的漏网之鱼是快照读下的丢失更新，见[§七](#七快照读与当前读)结尾——InnoDB 不做 first-committer-wins 检测（PostgreSQL 的 RR 会直接报错回滚），这里会静默丢更新，得靠应用侧的三种写法自己防。

### 8.7 锁的观测与死锁排查

`performance_schema.data_locks`（8.0）能直接看到锁的形态。以 §8.3 那张表为例：

```sql
BEGIN;
SELECT * FROM t WHERE id >= 5 AND id < 11 FOR UPDATE;

SELECT INDEX_NAME, LOCK_TYPE, LOCK_MODE, LOCK_DATA
FROM performance_schema.data_locks WHERE OBJECT_NAME = 't';
```

```
PRIMARY  RECORD  X,REC_NOT_GAP  5     ← 等值定位命中，优化 1，纯行锁
PRIMARY  RECORD  X              10    ← next-key (5,10]
PRIMARY  RECORD  X              15    ← next-key (10,15]，15 不满足条件但照样被锁
```

三种 `LOCK_MODE` 分别对应：`X` = next-key（行 + 前面的间隙）、`X,REC_NOT_GAP` = 纯行锁、`X,GAP` = 纯间隙锁。**它们在视图里分得清，说明确实是不同的锁对象**（§8.4）。

```sql
-- 谁在等谁
SELECT * FROM performance_schema.data_lock_waits;
```

> 5.7 及以前对应的是 `information_schema.innodb_locks` / `innodb_lock_waits`，8.0 已废弃。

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
| **undo 表空间膨胀** | 长时间持有旧 Read View 会阻止 purge 清理其仍可能访问的 update undo；长写事务自身的 undo 也要保留到事务结束 |
| **行锁长期不放** | 锁到事务结束才释放，其他事务排队等锁直至超时（`innodb_lock_wait_timeout`，默认 50s） |
| **MDL 阻塞 DDL** | 见 §九，还会连带堵住后续所有普通查询 |
| **恢复与复制压力增大** | 长事务产生大量修改时会积累大量 undo/redo、延长回滚和崩溃恢复；但“事务未提交”本身不会像旧 Read View 卡 purge 那样直接钉住 redo checkpoint |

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

- `SHOW ENGINE INNODB STATUS` 的 **History list length** 是历史列表中待 purge 的已提交事务 undo log 数量指标，不等于字节数或行数；持续增长通常说明 purge 跟不上，或被旧 Read View 卡住。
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
