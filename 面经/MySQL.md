# MySQL 面经：40 道常见面试题

> 以 **MySQL 8.0.22+、InnoDB** 为例。前 6 题是一场模拟面试：从一条订单查询开始，追问到分页、超卖、重复下单和读写一致性。后面按专题拆解，最后有 4 道 SQL 手写题和一套可复用的练习数据。
>
> **面试前只有 15 分钟**：先遮住答案口述 Q01～Q06，再看 Q14 的执行计划、Q19 的双会话实验、Q23 的死锁处理和 Q27 的崩溃恢复。

## 目录

| 章节 | 题号 | 重点 |
| --- | --- | --- |
| [一、模拟面试](#一模拟面试) | Q01～Q06 | 订单列表、深分页、扣库存、幂等、写后读 |
| [二、索引与执行计划](#二索引与执行计划) | Q07～Q15 | B+ 树、回表、最左前缀、慢 SQL |
| [三、事务与锁](#三事务与锁) | Q16～Q24 | MVCC、幻读、锁范围、死锁、长事务 |
| [四、日志与复制](#四日志与复制) | Q25～Q31 | WAL、两阶段提交、主从延迟、误删恢复 |
| [五、表设计与常见陷阱](#五表设计与常见陷阱) | Q32～Q36 | 引擎、字段、NULL、删除、分库分表 |
| [六、手写 SQL](#六手写-sql) | Q37～Q40 | 分组前 N、外连接、复购、连续下单 |
| [七、练习数据](#七练习数据) | 建表与样例 | 8 笔订单、4 个商品，可直接对照答案 |

## 一、模拟面试

**场景**：一个订单只买一种商品。订单表 `sales_order` 的主键是 `id`，业务单号 `order_no` 唯一；`order_status` 为 0 表示待支付，1 表示已支付。库存表 `sku_stock` 以 `sku_id` 为主键。[建表和样例数据](#七练习数据)在文末。

### Q01. 查某个用户最近 20 笔已支付订单，怎么建索引？

```sql
SELECT id, created_at, total_amount
FROM sales_order
WHERE user_id = 42 AND order_status = 1
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

**我会建 `(user_id, order_status, created_at, id)`。** 先用前两列等值定位到这个用户的已支付订单，再沿索引倒序取 20 条。加 `id` 是为了让同一毫秒创建的订单也有确定的先后顺序。

**追问：为什么不把金额也放进去？** 当前索引不含 `total_amount`。如果按上述路径取到 20 条再回表，成本可能已经很低。只有实测回表是瓶颈，才考虑在末尾加金额做覆盖；代价是索引更宽，改价还要维护索引。

**追问：主键不是自带的吗？** 是的。InnoDB 二级索引会补入缺失的主键列，这里全是升序键，声明前三列通常也能利用隐含的 `id` 排序。显式写出来是为了说明顺序；若加金额做覆盖，注意别让金额排到 `id` 前面。[索引扩展](https://dev.mysql.com/doc/refman/8.0/en/index-extensions.html) · [排序优化](https://dev.mysql.com/doc/refman/8.0/en/order-by-optimization.html)

### Q02. 现在用户可以选“全部状态”，原索引还能用吗？

**能用来找用户，但通常不能直接给出跨状态的时间顺序。** 同一个用户的记录先按状态分组，组内才按时间排。把两个组各自倒过来读，并不等于把它们按时间合并。

- “全部状态”很少查、单用户订单不多：先复用原索引，接受少量排序。
- 这是高频入口，且有用户积累了几十万笔订单：考虑再建 `(user_id, created_at, id)`，对比两类请求的扫描行数、排序和写入成本。

**反问**：如果只留第二个索引呢？可以按时间找最新订单，但如果最近一万笔都没支付，为了凑够 20 笔已支付订单，就得继续往前扫。要看数据分布，不能只数 SQL 里有几个条件。

### Q03. 翻过 5 万页后很慢，怎么改？只用时间做游标行不行？

`LIMIT 1000000, 20` 即便按索引顺序读，也要先找到再跳过前 100 万条匹配记录。**连续翻页可以记住上一页最后一行的完整排序键，下一页从它之后开始。**

```sql
-- 上一页最后一条：created_at = '2026-06-03 10:00:00.000'，id = 4
SELECT id, created_at, total_amount
FROM sales_order
WHERE user_id = 42 AND order_status = 1
  AND (created_at < '2026-06-03 10:00:00.000'
       OR (created_at = '2026-06-03 10:00:00.000' AND id < 4))
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

用文末数据，已支付订单顺序是 **4、3、2、1**。假设第一页只取了 4，下一页应该从 3 开始。只写时间 `<` 会漏掉同一时刻的 3；改成 `<=` 又会重复 4。

**代价**：游标不能直接跳到任意页，也不保证翻页期间的数据不变。必须跳页时，可以先用窄索引分页取主键，再关联取详情，减少回表，但跳过记录的工作还在。导出要求固定数据集时，还得单独设计快照或导出任务。

### Q04. 最后一件库存，两个人同时买，怎么防超卖？

**让库存判断和扣减在同一条 UPDATE 里完成。** 先校验购买数量是正整数。下面买 1 件，假设库存行存在。

```sql
UPDATE sku_stock
SET available_stock = available_stock - 1
WHERE sku_id = 101 AND available_stock >= 1;
```

两个请求更新同一条主键记录。第一个拿到排他锁并扣到 0，第二个等待；第一个提交后，第二个按当前值重新判断，条件不成立，影响 0 行。若第一个回滚，第二个仍有机会成功。

**实际下单**：库存扣减和订单写入放在同一事务里。影响 1 行才能继续，影响 0 行就回滚；SQL 报错或超时不能当成“库存不足”。先普通 `SELECT` 再把应用里算好的库存写回，两个请求都可能以为自己成功。

### Q05. 数据库提交了，但客户端超时重试，会不会扣两次？

**会。防超卖限制库存下界，幂等限制同一请求只能生效一次。** 假设库存有 10 件，同一个请求重发两次，Q04 的两次更新都可能成功。

1. 第一次请求前生成稳定的 `order_no`，重试必须复用。表上用 `UNIQUE NOT NULL` 约束业务单号。
2. 开事务，先插入待支付订单，再执行 Q04 的条件扣减。两步都成功才提交，否则回滚。
3. 若冲突的是业务单号唯一键，先回滚本次事务，再用新事务到主库查原单。核对用户、商品、数量等关键参数，相同才返回原结果，不同则拒绝复用该单号。
4. 若 `COMMIT` 时断网，结果是**未知**。按原单号查证或走同一套幂等重试流程，不能换个单号再扣一次。

**追问：先查有没有订单再插入不行吗？** 两个请求可能同时查到不存在。前置查询可以优化重复请求，最终仍要由唯一约束处理并发竞争。跨服务发消息、调用支付还需各自的幂等机制。

### Q06. 下单返回成功，立刻查订单却查不到，怎么排查？

**先确认写已提交，再确认读到了哪个实例、哪个快照。** 记录订单号、提交结果、实际读写节点和事务边界。同一订单在主库的新事务能查到，再分别排查从库延迟、旧的 RR 快照和缓存的空结果。

- 订单成功页要求写后立刻可见：优先读主库，且不要复用写入前的旧快照。
- 启用 GTID 且能拿到本次提交的 GTID：在目标从库限时等待 `WAIT_FOR_EXECUTED_GTID_SET` 成功，再在**同一实例**开启新的读事务；超时回主库。
- 历史列表允许短暂滞后：可以读从库。固定睡 100 ms 并不能保证已经回放。

**追问：开了半同步还会发生吗？** 会。从库确认收到日志和从库已经执行完事务是两件事，见 Q29。[GTID 等待函数](https://dev.mysql.com/doc/refman/8.0/en/gtid-functions.html)

## 二、索引与执行计划

### Q07. 一条 SELECT 从发出到返回，经历了什么？

连接建立并完成认证后，服务端解析 SQL、解析表和列、检查权限，优化器根据统计信息和成本选择访问路径、连接顺序等。执行器按计划向存储引擎取数据，完成过滤、聚合、排序等操作，把结果返回客户端。

**追问：第二次查更快，是 MySQL 缓存了结果吗？** [MySQL 8.0 已移除查询缓存](https://dev.mysql.com/doc/refman/8.0/en/mysql-nutshell.html)。常见原因是 InnoDB 的 Buffer Pool 已经缓存了索引页和数据页，不必再从磁盘读。它缓存的是页，不是这条 SQL 的最终结果。

### Q08. InnoDB 普通索引为什么用 B+ 树，不用哈希表或二叉树？

- **比二叉树矮**：一个索引页能容纳很多分隔键和子页指针，分支多，访问一条记录通常只需要经过少量层级。
- **适合范围和排序**：叶子页有序且相互链接，定位起点后可以顺序向前或向后读。哈希擅长等值定位，不能直接提供这种顺序。
- **和 B 树相比**：B+ 树把完整的数据记录放在叶子层，内部节点主要负责导航，通常能容纳更多分支。

**追问：三层树能放多少行？** 先问页大小、键宽、行宽和填充率。假设每个内部页平均指向 1,000 个子页，每个叶子页平均 80 行，根、内部、叶子三层约容纳 `1000 × 1000 × 80 = 8000 万` 行。这是估算，不是分表阈值；三层树也不等于每次必做三次磁盘 I/O。

### Q09. 聚簇索引和二级索引有什么区别？没主键怎么办？

聚簇索引的叶子存行记录，一张 InnoDB 表只有一种聚簇顺序。二级索引叶子存二级键和定位行所需的聚簇键，不是数据行的物理地址。

聚簇键选择顺序：**显式主键 → 第一个所有列都为 NOT NULL 的唯一索引 → InnoDB 生成的隐藏行 ID**。最后一种情况下隐藏行 ID 是 6 字节，应用不能把它当业务主键使用。[聚簇索引与二级索引](https://dev.mysql.com/doc/refman/8.0/en/innodb-index-types.html)

### Q10. 为什么常用自增 BIGINT 做主键？UUID 一定不行吗？

短主键能减少二级索引占用；递增插入通常集中在树的右端，比随机插入有更好的局部性。随机 UUID 若还按 36 个字符存，会同时增加键宽和随机写入开销。

**取舍**：自增键在多库独立生成时需要解决冲突，高并发还可能有尾页热点。需要分布式生成时可考虑趋势递增 ID，或用紧凑的二进制格式保存有序 UUID。自增值可能因回滚等原因跳号，分配顺序也不代表事务提交顺序。

### Q11. 回表、覆盖索引和索引下推有什么区别？

按 Q01 的索引来解释：

| 概念 | 用订单查询举例 | 节省了什么 |
| --- | --- | --- |
| 回表 | 从二级索引找到 `id`，再到聚簇索引取 `total_amount` | 这是额外的查找成本 |
| 覆盖索引 | 只查 `id, created_at`，查询所需的列都在该二级索引里 | 通常不必为取列回表 |
| 索引条件下推（ICP） | 扫描某用户多个状态的记录时，先在二级索引判断时间条件，符合才回表拿金额 | 过滤掉一部分原本要回表的候选记录 |

**区别**：覆盖回答“需要的列够不够”，下推回答“能否在回表前先筛掉一些行”。即使列已覆盖，某些 MVCC 可见性检查仍需访问聚簇记录。[ICP](https://dev.mysql.com/doc/refman/8.0/en/index-condition-pushdown-optimization.html) · [多版本实现](https://dev.mysql.com/doc/refman/8.0/en/innodb-multi-versioning.html)

### Q12. 联合索引 (a, b, c)，遇到范围查询后面的列就失效了吗？

**要区分缩小扫描区间、过滤记录和覆盖查询。** 索引先按 a 排，同一个 a 内按 b 排，同一个 (a, b) 内再按 c 排。下表讨论常规 B+ 树查找，不假设特殊优化。

| 条件 | 通常如何利用索引 |
| --- | --- |
| `b = 2 AND a = 1` | 用 (a, b) 定位，WHERE 书写顺序不影响 |
| `a = 1 AND c = 3` | 用 a 定位，跨过了 b，c 可用于过滤 |
| `a = 1 AND b > 2 AND c = 3` | 用 a、b 确定范围，c 仍可能用于 ICP 或覆盖 |
| `a = 1 AND b IN (2, 4) AND c = 3` | 可以拆成多个等值区间，三列都有机会用于定位 |
| `b = 2` | 缺 a，通常不能直接按最左前缀定位；仍可能走全索引扫描或满足条件时用跳跃扫描 |

所以面试时别只答“用了几列”，还要说清楚每列做了什么。[范围优化](https://dev.mysql.com/doc/refman/8.0/en/range-optimization.html)

### Q13. 哪些写法容易让索引派不上用场？

| 写法 | 原因或改法 |
| --- | --- |
| `DATE(created_at) = '2026-06-01'` | 普通时间索引存的是原值。改成 `created_at >= '2026-06-01' AND created_at < '2026-06-02'`，也不会漏掉小数秒 |
| 字符串列 `order_no = 123` | 可能把列转成数值比较。按字符串绑定参数，避免把 `'00123'` 和 `'123'` 混为一谈 |
| `order_no LIKE '%123'` | 不知道索引起点；前缀搜索 `LIKE '123%'` 才有机会按范围定位 |
| 过滤后仍需返回大部分行的 `SELECT *` | 大量随机回表可能比全表扫描更贵，优化器可能主动放弃二级索引 |

**追问：用了 OR、!=、IS NULL 就一定不走索引吗？** 不一定。要看是否能构造有效范围、是否覆盖、统计信息和估算成本。能用索引和实际选择它是两回事。

### Q14. EXPLAIN 重点看什么？怎么知道估得准不准？

先在 Q01 的查询前加 `EXPLAIN FORMAT=TRADITIONAL`，再按下面的顺序看：

| 字段 | 要回答的问题 |
| --- | --- |
| `type` | 如何访问？`const` 常见于唯一键单值命中，`eq_ref` 是连接时每个外层组合至多匹配一行，`ref` 是等值查找，`range` 是范围扫描 |
| `possible_keys` / `key` / `key_len` | 候选索引、选中的索引、用于查找的键长度上限。长度按字节算，受类型、字符集、可空性等影响 |
| `rows` / `filtered` | 每次访问预计检查多少行、过滤后剩余百分比。估计 `10000 × 2% = 200` 行流向下一步，不是实测 |
| `Extra` | `Using index` 常表示覆盖；`Using index condition` 是 ICP；`Using filesort` 表示额外排序，不一定写磁盘；`Using temporary` 表示用到临时表 |

**两个误区**：`type=index` 是全索引扫描，不是精准查找；`ALL` 是全表扫描，但在小表或需要大部分行时可能合理。

**拿 Q01 读一遍计划**：用文末数据在 MySQL 8.4.5 上执行，得到 `type=ref`、`key_len=9`、`rows=4`、`Extra=Backward index scan`。9 字节正好对应 `user_id`（8 字节）和 `order_status`（1 字节）。**后两列没计入查找长度，却仍然贡献了排序顺序**，所以可以逆向扫描，不必额外排序。数据分布不同，计划也可能不同。

再用 `EXPLAIN ANALYZE` 看实际执行树。重点比较估算与实际行数，结合 `loops` 看重复执行成本。例如内层每次平均返回 50 行、执行 2,000 次，总计约 10 万行。父节点耗时包含子节点，不要逐层相加。

> `EXPLAIN ANALYZE` **会实际执行语句**。先在可控环境用代表性参数验证，别直接拿线上重查询试跑。[执行计划字段](https://dev.mysql.com/doc/refman/8.0/en/explain-output.html) · [EXPLAIN ANALYZE](https://dev.mysql.com/doc/refman/8.0/en/explain.html)

### Q15. 线上一条 SQL 平时 10 ms，偶尔 3 s，你怎么排查？

**第一步不是加索引，而是把 3 秒花在哪儿找出来。**

1. **分段计时**：应用等连接、网络、数据库执行、拉取结果各多久？对齐慢日志、链路追踪和异常时间段，避免把连接池排队算成 SQL 慢。
2. **看等待**：若扫描量没变但耗时暴涨，先查行锁、元数据锁、磁盘延迟、CPU 和并发。锁等待看 Q23、Q24。
3. **看工作量**：找慢请求的真实参数，对比 `Rows_examined` 和 `Rows_sent`。同一模板对普通用户很快，对大用户可能要扫描几十万行。用 Q14 检查计划、数据倾斜、排序和回表。
4. **验证改动**：同数据量、同参数、相近并发下，比较优化前后的 P95/P99、扫描行数、写入耗时和索引空间。只拿一次热缓存结果不能说明问题。

**面试里怎么讲项目？** 用自己的数据讲清楚“慢在哪个请求 → 用什么证据排除了什么 → 改了什么 → 指标和代价”。没有测过的数字不要编。

延伸阅读：[InnoDB 存储结构与索引](../数据库/MySQL/b_八股文/InnoDB存储结构与索引.md) · [InnoDB 内存结构](../数据库/MySQL/b_八股文/InnoDB内存.md)

## 三、事务与锁

### Q16. 用下单解释 ACID。开了事务就一定不会超卖吗？

| 特性 | 下单场景 | 主要手段 |
| --- | --- | --- |
| 原子性 A | 创建订单、扣库存要么都成功，要么都不生效 | 事务边界、undo 回滚 |
| 一致性 C | 成功订单对应正确的扣减，库存不能为负 | 唯一约束、条件更新、正确的业务逻辑等 |
| 隔离性 I | 两个买家并发下单，不能随意覆盖对方的修改 | 隔离级别、MVCC、锁 |
| 持久性 D | 返回提交成功后，即使实例崩溃，仍能恢复已提交结果 | redo、刷盘策略和可靠存储 |

**只开事务不够。** 两人都读到库存为 1，再各自写入 0，仍可能创建两笔订单。数据库不知道业务要求“每笔订单都要扣一次”，必须把约束写进更新条件，或在读取时就加合适的锁。

**追问：默认每条 SQL 都在同一个事务里吗？** 不是。默认 `autocommit=1` 时，事务外的每条成功 DML 会单独提交。要把多条语句放在一起，应在同一连接上显式开启事务，并处理好提交、回滚和异常。

### Q17. 四种隔离级别有什么区别？RC 和 RR 怎么选？

先分清三个现象：**脏读**是看到别人还没提交的值；**不可重复读**是再次读取同一行，值被别人改了；**幻读**是再次按相同条件查，符合条件的记录集合变了。

| 隔离级别 | InnoDB 中的关键行为 |
| --- | --- |
| READ UNCOMMITTED（RU） | 普通读可能读到未提交版本 |
| READ COMMITTED（RC） | 每次一致性读获取新快照，能看到该次快照建立前的新提交 |
| REPEATABLE READ（RR，默认） | 同一事务的普通一致性读通常复用首次快照；范围加锁读还可保护间隙 |
| SERIALIZABLE | 更强的隔离；关闭自动提交时，普通 SELECT 隐式按共享加锁读处理，并发等待可能增加 |

需要同一事务内多次查询基于同一视图，例如分批核对明细与总数，可考虑 RR。短事务并发更新多、能接受每条语句读到不同提交时点，可评估 RC。RC 通常减少范围更新的间隙锁竞争，但不会消除死锁，也不会替代业务并发控制。[事务隔离级别](https://dev.mysql.com/doc/refman/8.0/en/innodb-transaction-isolation-levels.html)

### Q18. MVCC 怎么判断某个版本能不能看？

**不是给每个事务复制一张表。** 聚簇记录里有最近修改它的事务 ID（`DB_TRX_ID`）和回滚指针（`DB_ROLL_PTR`）。普通一致性读先判断当前版本是否可见，不可见时沿 undo 版本链找旧版本。

可以把 Read View 理解为“拍快照时还有哪些写事务没提交”。假设创建快照时，活跃写事务是 `{10, 12}`，下一可分配事务 ID 是 13。忽略只读事务 ID 分配细节，先判断是不是自己写的：

| 版本来自 | 是否可见 | 为什么 |
| --- | --- | --- |
| 本事务先前的写入 | 是 | 可以读到自己的修改 |
| 事务 9 | 是 | 早于最小活跃 ID，已提交 |
| 事务 10 或 12（其他事务） | 否 | 建快照时还没提交，即使之后提交也不改变这份快照 |
| 事务 11 | 是 | 位于区间内但不在活跃集合，建快照时已经提交 |
| 事务 13 或更大（其他事务） | 否 | 快照建立后才分配 ID |

**为什么不能只比 ID 大小？** 事务 10 可以比事务 11 更晚提交。ID 分配顺序并不等于提交顺序。

### Q19. 同一事务先读到 1，再读到 0，最后又读到 1，可能吗？

可能。**普通 SELECT 读快照，SELECT ... FOR UPDATE 读当前版本并加锁。** 用文末初始库存，打开两个连接，按表格顺序执行。不要先执行 Q04 的扣减。

| 步骤 | 会话 A | 会话 B |
| --- | --- | --- |
| 1 | `SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;` 然后 `START TRANSACTION;` | |
| 2 | `SELECT available_stock FROM sku_stock WHERE sku_id = 101;` → **1**，建立快照 | |
| 3 | | `START TRANSACTION;` 然后 `UPDATE sku_stock SET available_stock = 0 WHERE sku_id = 101;` 再 `COMMIT;` |
| 4 | `SELECT available_stock FROM sku_stock WHERE sku_id = 101 FOR UPDATE;` → **0** | |
| 5 | `SELECT available_stock FROM sku_stock WHERE sku_id = 101;` → **1** | |
| 6 | `ROLLBACK;` 释放锁 | `UPDATE sku_stock SET available_stock = 1 WHERE sku_id = 101;` 恢复样例并提交 |

第 4 步没有修改记录，也不会更新第 2 步的快照，所以第 5 步又读到 1。把隔离级别换成 RC 重做，结果是 **1 → 0 → 0**。如果第 4 步是 A 自己成功更新该行，后续普通读则能看到自己的修改。

**追问：RR 的快照在 BEGIN 时就创建了吗？** 一般不是，通常是第一次一致性读。RR 下显式 `START TRANSACTION WITH CONSISTENT SNAPSHOT` 可以在启动时建立快照。[一致性非锁定读](https://dev.mysql.com/doc/refman/8.0/en/innodb-consistent-read.html)

### Q20. RR 到底能不能防幻读？

回答时先问两次读分别是什么：

- **两次普通快照读**：同一 RR 事务复用快照，忽略本事务自己的写入时，其他事务后来插入并提交的行不会突然出现。它没有阻止别人插入。
- **从第一次就做范围加锁读**：InnoDB 通常用 next-key lock 保护扫描的索引范围，其他事务向受保护间隙插入时要等锁。
- **先普通读，再加锁读**：第一次没锁间隙，别人可以提交新行；第二次读当前版本，就可能看到新行。两次读的依据不同。

所以不能笼统地说“RR 完全靠 MVCC 解决幻读”，也不能把 RR 当成串行化。比如限制每人最多 3 个进行中订单，两个事务都先数到 2 再插入，就可能超过上限。可以让所有创建路径先锁同一用户的配额行，再原子地校验、占用名额。

### Q21. 行锁锁在哪里？查一条不存在的记录会加锁吗？

**InnoDB 的记录锁加在索引记录上。** 假设 RR 下主键只有 10、20、30，在显式事务里用主键索引做 `SELECT ... FOR UPDATE`：

| 锁 | 示例 | 效果 |
| --- | --- | --- |
| 记录锁（Record Lock） | 唯一等值命中 `id = 20` | 锁住 20 这条记录，不需要锁它前面的间隙 |
| 间隙锁（Gap Lock） | 唯一等值未命中 `id = 15` | 可锁住 (10, 20)，阻止其他事务插入 15，甚至 16 |
| 临键锁（Next-Key Lock） | 以 20 为右端点的一把临键锁 | 保护 (10, 20]，即前面的间隙加记录本身 |

**追问：共享锁、排他锁、意向锁又是什么？** 上表描述“锁住哪里”，共享（S）和排他（X）描述“允许谁同时持有”。对于同一条记录，不同事务的 S 锁可以共存，X 锁与 S、X 都冲突。`FOR SHARE`、`FOR UPDATE` 分别申请共享、排他记录锁，并先在表级取得相应的意向锁 IS、IX，让整表加锁时不必逐行检查。两个事务都持有 IX，不代表它们不能分别更新不同行。

**追问：没索引是不是升级成表锁？** 不是。找不到合适索引时可能扫描聚簇索引，在 RR 下锁住大量扫描到的记录和间隙，效果像整表写入受阻，但不是行锁自动升级。走二级索引加排他记录锁时，还要考虑对应的聚簇记录。

**答锁范围的顺序**：隔离级别 → 普通读还是加锁读 → 实际走的索引 → 是否完整唯一等值命中 → 实际扫描范围。RC 下常规搜索通常不锁间隙，外键和重复键检查等除外。[锁类型](https://dev.mysql.com/doc/refman/8.0/en/innodb-locking.html) · [语句加锁规则](https://dev.mysql.com/doc/refman/8.0/en/innodb-locks-set.html)

### Q22. 乐观锁和悲观锁怎么选？乐观锁真的不加锁吗？

**悲观锁**：先在事务里 `SELECT ... FOR UPDATE` 锁住目标行，再基于读取结果做多步判断和更新，最后提交。适合竞争较多且确实需要先读后算的场景。不要持锁调用远程接口。

**乐观锁**：读出版本号，提交修改时检查版本没变。假设读到版本 7：

```sql
UPDATE sku_stock
SET available_stock = available_stock - 1, version = version + 1
WHERE sku_id = 102 AND version = 7 AND available_stock >= 1;
```

影响 0 行可能是版本冲突、库存不足或记录不存在。按业务重新读取并判断，不要无限重试。乐观锁只是读取时不预先独占记录，真正的 UPDATE 仍会加锁。**用版本号的前提是所有相关写入都维护版本**；本例与 Q04 是两种方案，单纯扣库存通常用 Q04 就够了。

### Q23. 死锁和锁等待超时有什么区别？线上怎么办？

事务 A 锁住商品 101，事务 B 锁住 102。A 再要 102，只是等待；B 同时再要 101，才形成循环等待。

| 情况 | InnoDB 默认行为 | 应用如何处理 |
| --- | --- | --- |
| 死锁 `1213` | 开启死锁检测时，选择一个受害事务回滚整个事务 | 确认幂等，有限次数退避重试整个事务 |
| 行锁等待超时 `1205` | 默认只回滚超时的那条语句，之前的修改和锁可能还在 | 显式回滚整个业务事务，再决定是否重试 |

```sql
-- 当前谁在等谁：等待方、阻塞方、表、索引
SELECT waiting_pid, blocking_pid, locked_table_schema, locked_table_name, locked_index
FROM sys.innodb_lock_waits;

-- 已经结束的死锁：查输出中的 LATEST DETECTED DEADLOCK
SHOW ENGINE INNODB STATUS;
```

复盘双方的 SQL、持有的锁和申请顺序。多商品下单可以按 `sku_id` 从小到大逐个更新，统一加锁顺序；同时缩短事务、减少扫描范围。死锁解除后实时等待视图可能为空，不能因此断言没发生过死锁。[InnoDB 错误处理](https://dev.mysql.com/doc/refman/8.0/en/innodb-error-handling.html)

### Q24. 长事务有什么危害？只做 SELECT 为什么也能堵住 ALTER TABLE？

- **旧快照**：长时间持有的 Read View 可能让 purge 无法清理仍可见的旧版本，undo 历史堆积。
- **数据锁**：长写事务迟迟不提交，其他请求排队；回滚大量修改也需要时间。
- **元数据锁（MDL）**：显式事务读过一张表后，即使查询已返回，通常仍持有这张表的元数据锁。DDL 等待排他元数据锁，之后的新查询也可能排队。

```sql
-- 活跃事务的起始时间；连接空闲时 trx_query 可能为 NULL
SELECT trx_mysql_thread_id, trx_started, trx_state, trx_query
FROM information_schema.innodb_trx
ORDER BY trx_started;

-- 元数据锁等待与阻塞关系
SELECT object_schema, object_name, waiting_pid, blocking_pid
FROM sys.schema_table_lock_waits;
```

**追问：Online DDL 是不是全程无锁？** 不是。即使允许并发 DML，切换表定义时仍需排他 MDL。变更前检查长事务，评估具体操作支持的算法、锁级别和空间需求，为 DDL 会话设置合适的 `lock_wait_timeout`。别把它和行锁等待参数 `innodb_lock_wait_timeout` 搞混。[Online DDL 限制](https://dev.mysql.com/doc/refman/8.0/en/innodb-online-ddl-limitations.html)

延伸阅读：[InnoDB 事务](../数据库/MySQL/b_八股文/InnoDB事务.md)

## 四、日志与复制

### Q25. redo log、undo log、binlog 分别干什么？

假设把库存从 10 改成 9：

| 日志 | 所属层 | 记录和用途 |
| --- | --- | --- |
| redo log | InnoDB | 记录重做页修改所需的信息。崩溃恢复时，重放还没体现在数据文件里的修改 |
| undo log | InnoDB | 保存回滚、构造旧版本需要的信息。如用修改前的 10 恢复旧值 |
| binlog | MySQL Server | 记录事务变更事件，供复制和基于时间点的恢复使用。ROW 格式记录行变更，STATEMENT 记录语句，MIXED 按条件选择 |

**追问：只要 redo，能不能找回昨天误删的订单？** 不能把它当历史归档。redo 空间会循环复用，服务于实例崩溃恢复；已提交的误删也是合法修改，要靠备份和保留的 binlog 等恢复，见 Q31。

### Q26. 数据页还没写回磁盘，为什么就能返回提交成功？

**WAL（Write-Ahead Logging）要求对应的 redo 先于脏页持久化。** 更新通常先改 Buffer Pool 里的页并生成日志。提交时，按持久化配置保证必要日志已落盘，不要求每个数据页都同步写回。崩溃后可以利用 redo 恢复页，再处理未完成事务。

**追问：为什么 redo 空间紧张会让写入突然变慢？** 旧日志只有在不再被崩溃恢复需要时才能复用。脏页刷盘跟不上，checkpoint 推进慢，可复用空间越来越少，就可能出现集中刷盘和前台写入等待。

### Q27. redo 和 binlog 为什么要两阶段提交？中途宕机怎么办？

如果 InnoDB 独自完成提交后还没写 binlog 就宕机，主库有订单，从库却收不到；反过来，如果 binlog 已完整持久化但引擎无法恢复该事务，也会不一致。

开启 binlog 后，普通 InnoDB 事务的内部两阶段提交可以简化成：

1. **Prepare**：InnoDB 将事务置为可恢复的准备状态。
2. **记录提交决定**：Server 写入该事务的 binlog，按配置完成同步。
3. **Commit**：InnoDB 完成提交。

假设采用可靠刷盘配置，重启时对仍处于 prepare 状态的内部事务，用事务标识 XID 和有效的 binlog 事务记录核对：

| 崩溃时可恢复的状态 | 恢复决定 |
| --- | --- |
| 已 prepare，但没有对应的完整 binlog 事务 | 回滚 |
| 已 prepare，且 binlog 中有对应的完整事务 | 补提交 |
| 引擎已经提交，但成功应答丢失 | 已提交；客户端按 Q05 查证 |

这是单个 MySQL 实例协调引擎与 binlog 的机制，不代表跨服务业务已经原子提交。[二进制日志与崩溃恢复](https://dev.mysql.com/doc/refman/8.0/en/binary-log.html)

### Q28. “双 1”指什么？能保证主库宕机切换后不丢数据吗？

- `innodb_flush_log_at_trx_commit = 1`：事务提交要求 redo 写入并刷到持久存储。设为 2 时每次提交写入操作系统缓存，周期性刷盘；设为 0 时写出和刷盘主要靠周期任务。
- `sync_binlog = 1`：每个 binlog 提交组同步一次。组提交可以让多个事务分摊同步成本，不是每个事务必定独占一次系统调用。

**双 1 主要解决本机日志持久性**，前提是存储正确兑现刷盘语义。若主库永久损坏，异步从库恰好还没收到最新事务，提升这台从库仍可能丢数据。[redo 刷盘参数](https://dev.mysql.com/doc/refman/8.0/en/innodb-parameters.html#sysvar_innodb_flush_log_at_trx_commit) · [binlog 刷盘参数](https://dev.mysql.com/doc/refman/8.0/en/replication-options-binary-log.html#sysvar_sync_binlog)

### Q29. 主从复制怎么工作？异步、半同步差在哪儿？

主库产生 binlog → 从库接收线程拉取并写入 relay log → 从库应用线程读取并执行 → 事务在从库提交后，新快照才能读到。

- **异步**：主库返回成功不必等从库确认，延迟较低，但存在主库已确认、从库未收到的窗口。
- **半同步**：正常生效时，主库等待规定数量的从库确认事务日志已写入并刷到 relay log，再向客户端返回成功。**不等于从库已经应用。** 等待超时还可能退回异步。

**GTID 是什么？** 为事务提供全局标识，方便跟踪某个事务是否执行过、复制定位和切换。它本身不让复制变成同步，也不能保证随便选一台从库就读到最新数据。[半同步复制](https://dev.mysql.com/doc/refman/8.0/en/replication-semisync.html)

### Q30. 主从延迟怎么定位？Seconds_Behind_Source = 0 就没问题吗？

在从库查看 `SHOW REPLICA STATUS`，先分清是**还没收到日志**还是**已收到但尚未回放完**。

| 看什么 | 可能的问题 | 下一步 |
| --- | --- | --- |
| `Replica_IO_Running`、`Last_IO_Error`、接收进度 | 网络抖动、接收中断、主库发送慢 | 对比主库已提交与从库已接收的进度 |
| `Replica_SQL_Running`、`Last_SQL_Error`、应用进度 | 回放报错、大事务、热点锁、从库 I/O 饱和 | 看应用线程、锁等待和大事务，评估拆批及并行回放 |
| GTID 模式下的 `Retrieved_Gtid_Set`、`Executed_Gtid_Set` | 已接收的目标事务还未应用 | 关注目标来源和事务，别只比较字符串长度 |

**0 不保证一致。** 接收线程本身落后时，应用线程可能已经追平本机 relay log。要验证某笔订单，直接检查该笔事务的 GTID 或在新快照中查证。[SHOW REPLICA STATUS](https://dev.mysql.com/doc/refman/8.0/en/show-replica-status.html)

### Q31. 误删一批订单且已经提交，怎么办？

1. **控制影响**：停止错误任务，保留备份、binlog 和审计信息，确定误操作的时间、事务范围及受影响主键。普通从库可能也已经执行了删除。
2. **隔离恢复**：在独立实例恢复误操作之前的可用备份，从对应日志位置重放到错误事务之前。确认日志连续、事务边界正确。[基于时间点的恢复](https://dev.mysql.com/doc/refman/8.0/en/point-in-time-recovery.html)
3. **核对再修复**：比对恢复实例和线上当前数据，处理误删后发生的合法写入、关联表和唯一键冲突。生成可审计、可分批回滚的修复方案，验证后再执行。
4. **验收**：核对订单数、金额、状态、库存关联及下游影响。不要把整库直接覆盖回昨天而丢失今天的正确交易。

延伸阅读：[Redo Log 机制](../数据库/MySQL/b_八股文/RedoLog机制.md) · [Binlog 机制](../数据库/MySQL/b_八股文/Binlog机制.md)

## 五、表设计与常见陷阱

### Q32. InnoDB 和 MyISAM 有什么区别？订单表怎么选？

| 比较项 | InnoDB | MyISAM |
| --- | --- | --- |
| 事务与恢复 | 支持事务、回滚和崩溃恢复 | 不支持事务回滚 |
| 并发 | 支持行级锁、MVCC | 主要使用表级锁 |
| 索引叶子 | 聚簇索引存行，二级索引带聚簇键 | 数据和索引分离，索引保存数据记录位置 |
| 外键 | 支持 | 不支持 |
| 单表无条件精确计数 | 需统计当前事务可见的行 | 可利用维护的行数 |

订单和库存都用 InnoDB。即使 SQL 写了 `START TRANSACTION`，如果其中一张表不支持事务，也无法靠一次 `ROLLBACK` 撤销两张表的修改。

### Q33. 金额、时间、订单号分别怎么选字段类型？

| 字段 | 常见选择 | 需要说明的边界 |
| --- | --- | --- |
| 金额 | `DECIMAL(12,2)` 或以最小货币单位存整数 | 12 是总有效位数，2 是小数位数。避免用近似浮点数做精确结算；多币种要约定精度和舍入 |
| 时间 | `DATETIME(3)` 或 `TIMESTAMP(3)` | 3 表示毫秒。TIMESTAMP 会按会话时区与 UTC 转换，MySQL 8.0 上限在 2038 年；DATETIME 范围更大，不自动做这种转换 |
| 订单号 | 固定长度可用 `CHAR`，变长可用 `VARCHAR` | 保留前导零。若大小写敏感，显式选择匹配的排序规则，否则唯一键可能认为 `A1`、`a1` 相同 |
| 用户昵称 | `VARCHAR` 配 `utf8mb4` | 声明长度按字符，存储和索引预算按字节。`utf8mb4` 能表示四字节字符 |

**追问：时间精度提高到微秒，就不用给排序补主键了吗？** 仍不能保证唯一。时间精度和排序是否稳定是两个问题，见 Q03。[日期时间类型](https://dev.mysql.com/doc/refman/8.0/en/datetime.html)

### Q34. COUNT(*)、COUNT(1)、COUNT(列) 有什么区别？NULL 有哪些坑？

- `COUNT(*)` 和 `COUNT(1)` 都统计结果行数，InnoDB 对两者没有固定的性能差异。`COUNT(列)` 只统计该列非 NULL 的行。
- 无条件统计全表时，InnoDB 通常遍历较小的二级索引；没有合适的二级索引时扫聚簇索引。不同事务看到的行数可能不同，不能直接返回全局计数。
- `col = NULL` 不会得到真，判断空值用 `IS NULL`。唯一索引允许多个 NULL，因此用来保证幂等的业务单号还要加 `NOT NULL`。
- `NOT IN` 的候选集合若含 NULL，原本不匹配的值可能得到 UNKNOWN，被 WHERE 过滤。做“找没有订单的商品”时，可用相关子查询 `NOT EXISTS` 表达。

一个口算题：结果是 `[10, NULL, 10]`，则 `COUNT(*) = 3`、`COUNT(列) = 2`、`COUNT(DISTINCT 列) = 1`。[聚合函数](https://dev.mysql.com/doc/refman/8.0/en/aggregate-functions.html)

### Q35. DELETE、TRUNCATE、DROP 有什么区别？

| 操作 | 删除范围 | 普通 InnoDB 持久表上的事务行为 |
| --- | --- | --- |
| `DELETE` | 可按 WHERE 删行，保留表结构 | DML，未提交时可以回滚；大批量删除会产生锁和 undo 压力 |
| `TRUNCATE TABLE` | 清空整表，保留表定义，重置自增计数 | DDL，会隐式提交，不能靠用户事务回滚 |
| `DROP TABLE` | 移除表定义和数据 | DDL，会隐式提交，不能靠用户事务回滚 |

**追问：删除一半数据后文件为什么没小一半？** 删除记录、清理旧版本、页内空间可复用、文件空间返还操作系统是不同阶段。大量 DELETE 后表空间通常可以内部复用，不代表数据文件会自动缩小。是否重建表，要权衡空间收益、额外磁盘和变更风险。[隐式提交](https://dev.mysql.com/doc/refman/8.0/en/implicit-commit.html)

### Q36. 单表到了 2,000 万行就要分库分表吗？

**没有统一行数阈值。** 先看瓶颈：是少数查询扫描过多、热点行串行，还是单实例的存储、写入、备份恢复时间确实超出目标？一个热门 SKU 的扣库存都在同一行，按用户拆订单表并不能解决它。

1. 先评估索引与 SQL 优化、冷热归档、读写分离是否足够。分区能帮助分区裁剪和历史数据管理，不会自动把写入分散到多台实例。
2. 如果按 `user_id` 分片，查个人历史订单方便；只给 `order_no` 查订单就需要路由信息或映射表。跨用户统计、全局排序、扩容迁移都有额外成本。
3. 回到 Q05：不同分片上的本地唯一键不能直接保证全局唯一。相同幂等请求必须路由到同一位置；订单和库存若跨库，还要重新设计事务与补偿。

## 六、手写 SQL

以下均使用[文末数据](#七练习数据)。约定“已支付”按当前 `order_status = 1` 判断，“下单日”按 `created_at` 取自然日，不把下单时间当成支付时间。

### Q37. 每个用户最近两笔已支付订单怎么查？

先筛已支付，再按用户分组编号。外层筛序号，最后显式排序输出。

```sql
WITH ranked_order AS (
    SELECT user_id, id, created_at,
           ROW_NUMBER() OVER (
               PARTITION BY user_id ORDER BY created_at DESC, id DESC
           ) AS row_num
    FROM sales_order
    WHERE order_status = 1
)
SELECT user_id, id, created_at
FROM ranked_order
WHERE row_num <= 2
ORDER BY user_id, row_num;
```

**预期订单 ID**：用户 7 → 7、6；用户 9 → 8；用户 42 → 4、3。若先编号再过滤，用户 42 的待支付订单 5 会占一个名额。

**追问：并列怎么办？** 对分数 100、100、90，`ROW_NUMBER` 编为 1、2、3，`RANK` 为 1、1、3，`DENSE_RANK` 为 1、1、2。若题目改成“最近两个不同下单时刻的全部订单”，用 `DENSE_RANK`，窗口内只按时间排序，不能再用唯一 ID 打破并列。[窗口函数](https://dev.mysql.com/doc/refman/8.0/en/window-function-descriptions.html)

### Q38. 每个商品有多少笔已支付订单？没卖出的也要展示 0

```sql
SELECT s.sku_id, COUNT(o.id) AS paid_count
FROM sku_stock AS s
LEFT JOIN sales_order AS o
       ON o.sku_id = s.sku_id AND o.order_status = 1
GROUP BY s.sku_id
ORDER BY s.sku_id;
```

**预期**：101 → 4，102 → 3，103 → 0，104 → 0。商品 103 只有待支付单，104 一笔订单也没有，两个都要保留。

**两个坑**：把 `o.order_status = 1` 放进 WHERE 会过滤掉右表补 NULL 的行；改成 `COUNT(*)` 又会把补出来的行算成 1。若问的是卖了多少件，应改为 `COALESCE(SUM(o.quantity), 0)`。

### Q39. 查 6 月下单且已支付至少两次的用户，统计订单数和总额

```sql
SELECT user_id, COUNT(*) AS paid_count, SUM(total_amount) AS paid_amount
FROM sales_order
WHERE order_status = 1
  AND created_at >= '2026-06-01' AND created_at < '2026-07-01'
GROUP BY user_id
HAVING COUNT(*) >= 2
ORDER BY paid_count DESC, user_id;
```

**预期**：用户 42 有 4 笔、70.00 元；用户 7 有 2 笔、50.00 元。WHERE 先过滤参与统计的行，HAVING 再过滤分组结果。若要求“6 月内至少两个不同下单日”，改用 `HAVING COUNT(DISTINCT DATE(created_at)) >= 2`。

### Q40. 找出连续至少 3 天都有已支付订单的用户，返回连续区间

**思路**：先按用户和自然日去重。连续日期每天加 1，行号也加 1，两者相减得到同一个分组标记。遇到断档，标记就变了。

```sql
WITH order_day AS (
    SELECT DISTINCT user_id, DATE(created_at) AS order_date
    FROM sales_order
    WHERE order_status = 1
), numbered_day AS (
    SELECT user_id, order_date,
           ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY order_date) AS day_num
    FROM order_day
)
SELECT user_id, MIN(order_date) AS start_date, MAX(order_date) AS end_date,
       COUNT(*) AS day_count
FROM numbered_day
GROUP BY user_id, DATE_SUB(order_date, INTERVAL day_num DAY)
HAVING COUNT(*) >= 3
ORDER BY user_id, start_date;
```

**预期**：只有用户 42，区间为 2026-06-01 至 2026-06-03，共 3 天。6 月 3 日的两笔订单只能算一天。用户 7 在 1 日、3 日各下一单，中间断了一天，不能算连续。

## 七、练习数据

在**独立的空练习库**执行一次。Q01、Q03 和 Q37～Q40 只读；Q04、Q19、Q22 会改库存，单独练习时记得回滚或恢复初始值。样例表很小，优化器选全表扫描也正常，不要拿 8 行数据推断生产性能。

```sql
CREATE TABLE sku_stock (
    sku_id BIGINT UNSIGNED NOT NULL COMMENT '商品规格 ID',
    available_stock INT UNSIGNED NOT NULL COMMENT '可售库存',
    version BIGINT UNSIGNED NOT NULL DEFAULT 0 COMMENT '乐观锁版本号',
    PRIMARY KEY (sku_id)
) ENGINE = InnoDB DEFAULT CHARSET = utf8mb4 COMMENT = '商品库存';

CREATE TABLE sales_order (
    id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT COMMENT '订单主键',
    order_no VARCHAR(32) CHARACTER SET ascii COLLATE ascii_bin NOT NULL COMMENT '业务单号',
    user_id BIGINT UNSIGNED NOT NULL COMMENT '下单用户 ID',
    sku_id BIGINT UNSIGNED NOT NULL COMMENT '商品规格 ID',
    quantity INT UNSIGNED NOT NULL COMMENT '购买件数',
    order_status TINYINT UNSIGNED NOT NULL COMMENT '订单状态：0 待支付，1 已支付',
    total_amount DECIMAL(12,2) NOT NULL COMMENT '订单总额，单位元',
    created_at DATETIME(3) NOT NULL COMMENT '下单时间，按业务时区记录',
    PRIMARY KEY (id),
    UNIQUE KEY uk_order_no (order_no),
    KEY idx_user_id_order_status_created_at_id (user_id, order_status, created_at, id)
) ENGINE = InnoDB DEFAULT CHARSET = utf8mb4 COMMENT = '单商品订单';

INSERT INTO sku_stock (sku_id, available_stock, version) VALUES
    (101, 1, 0), (102, 10, 7), (103, 3, 0), (104, 20, 0);

INSERT INTO sales_order
    (id, order_no, user_id, sku_id, quantity, order_status, total_amount, created_at)
VALUES
    (1, 'A1', 42, 101, 1, 1, 10.00, '2026-06-01 10:00:00'),
    (2, 'A2', 42, 102, 1, 1, 20.00, '2026-06-02 10:00:00'),
    (3, 'A3', 42, 101, 1, 1, 15.00, '2026-06-03 10:00:00'),
    (4, 'A4', 42, 102, 2, 1, 25.00, '2026-06-03 10:00:00'),
    (5, 'A5', 42, 103, 1, 0, 30.00, '2026-06-04 10:00:00'),
    (6, 'B1',  7, 101, 1, 1, 30.00, '2026-06-01 09:00:00'),
    (7, 'B2',  7, 102, 1, 1, 20.00, '2026-06-03 09:00:00'),
    (8, 'C1',  9, 101, 1, 1, 10.00, '2026-06-02 08:00:00');
```
