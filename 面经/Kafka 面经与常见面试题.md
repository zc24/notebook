# Kafka 面经：40 道常见面试题

> **面试前只有 15 分钟**：先口述 Q01～Q06，再算 Q15 需要确认的副本数和 Q37 的提交位点。最后看 Q38 为什么手动提交仍会漏处理，以及 Q39 如何估算积压恢复时间。
>
> **版本约定**：以 Apache Kafka 4.1 和 Java 客户端为例。消费组题默认用 `KafkaConsumer.subscribe()` 自动分配分区，不讨论手动 `assign()` 或 Share Group。场景中的吞吐量和耗时都是练习数据。

## 目录

| 题号 | 章节 | 典型追问 |
| --- | --- | --- |
| Q01～Q06 | [一、模拟面试](#一模拟面试) | 支付成功了，为什么积分没到账？ |
| Q07～Q12 | [二、架构与存储](#二架构与存储) | Kafka 为什么快？消费完会删除消息吗？ |
| Q13～Q20 | [三、生产者与副本](#三生产者与副本) | 三副本、最小同步副本数为 2，写入要等几份？ |
| Q21～Q28 | [四、消费组与位点](#四消费组与位点) | 心跳正常，为什么分区还是被收走了？ |
| Q29～Q32 | [五、事务与失败处理](#五事务与失败处理) | Kafka 事务能保证积分只加一次吗？ |
| Q33～Q36 | [六、容量规划与监控](#六容量规划与监控) | 分区怎么估？扩分区会打乱顺序吗？ |
| Q37～Q40 | [七、现场题](#七现场题) | 算位点、改代码、查积压、安全回放 |
| 速记 | [八、面试前速记](#八面试前速记) | 一分钟讲清项目，纠正容易说错的结论 |

## 一、模拟面试

**场景**：订单 `O42` 支付成功，支付单号 `P88`。积分服务要加 100 分，通知服务要发支付提醒。两个下游都允许短暂延迟，但不能因为重试多发积分。

```text
支付服务 ── 同一个数据库事务 ──▶ 支付单 + 待发送事件（Outbox）
                                         │
                                     投递程序
                                         ▼
                         Kafka Topic: order-events
                         key=O42, eventId=E17, type=Paid
                              ├── points-group  → 积分流水、余额
                              └── notify-group  → 支付提醒
```

### Q01. 你们项目里为什么用 Kafka？同步调用不行吗？

**支付接口只需要确认支付结果，不必等积分和通知都完成。** 如果同步串行调用，短信服务超时就可能拖慢支付响应，用户重试还会放大故障。我们把支付成功记录成事件，让积分和通知用不同消费组独立处理。以后新增报表服务，还能从保留的历史事件重建报表。

代价是支付成功与积分到账之间存在时间差，必须能查进度、处理重复和补发。如果业务规定“扣款成功前必须确认额度已冻结”，这个前置条件就不能简单改成事后异步通知。

### Q02. 支付表更新成功，发消息前进程挂了，怎么办？

**把“需要发什么”与支付状态写进同一个本地事务。** 只写两行“更新数据库，再发 Kafka”，在两步之间宕机会漏发；交换顺序，又可能在数据库回滚后发出一笔不存在的支付。

1. 在本地事务里将 `P88` 从待支付改为已支付。只有状态首次变更成功，才插入 Outbox 事件 `E17`，一起提交。
2. 投递程序扫描待发送记录，或通过 CDC（变更数据捕获）读取已提交的变更。扫描方案中，收到 Kafka 成功确认后再标记已发送。
3. 失败可重试，监控最老待发送记录的年龄；超过阈值告警，定期对比已支付订单和事件记录。

**追问：Kafka 已写入，标记已发送前又挂了呢？** 恢复后可能再发一次。重发沿用 `E17`，消费端做幂等。Outbox 解决的是投递任务不会随进程消失，不承诺只投递一次。[Transactional Outbox 模式](https://microservices.io/patterns/data/transactional-outbox.html)

### Q03. 面试官问“怎么保证消息不丢”，你会怎么答？

我会先问“丢”指的是 **Kafka 没收到、已确认的数据丢了，还是业务没执行**。每一段都有不同的失败窗口。

| 环节 | 典型故障 | 处理方式 |
| --- | --- | --- |
| 业务到生产者 | 本地事务完成后进程退出 | Outbox 持久化发送意图，失败可恢复 |
| 生产者到 Broker | 异步发送失败却没人处理 | 检查同步异常与异步结果；启用幂等，区分可重试错误和永久错误 |
| Broker 存储 | Leader 确认后宕机，其他副本没跟上 | 例如跨故障域放 3 副本、`acks=all`、`min.insync.replicas=2`，避免不安全选主 |
| Broker 到消费者 | 消费组停太久，未读数据已过期 | 保留窗口覆盖最长故障和追赶时间，告警关注最老未处理事件 |
| 消费者到业务库 | 先提交位点，写库前宕机 | 业务事务成功后再提交位点，容忍重放并做幂等 |

最后按支付单对账。副本同时损坏、误删 Topic、超过保留期都不是一个 `acks` 配置能兜住的。

### Q04. 积分已经加了 100 分，提交位点前宕机，会再加一次吗？

**消息可能再读一次，积分不应该再加一次。** 假设业务规则是每笔支付只奖励一次，就在积分流水上建唯一约束 `(payment_id, action)`，本次取 `(P88, PAY_REWARD)`。

- **首次处理**：在同一个数据库事务里插入奖励流水、给目标账户加 100 分。检查账户更新成功，任一步失败都回滚。数据库提交后才推进 Kafka 位点。
- **重复处理**：若命中这条业务唯一约束，回滚本次事务，核对已有流水的用户、金额和状态。确认已经成功才跳过加分；其他数据库错误不能当成重复。
- **并发处理**：靠唯一约束裁决。两个线程都可能通过“先查有没有”的判断，不能只靠应用层查询。

**追问：为什么不用 `topic + partition + offset` 去重？** 它标识日志中的一条记录。投递程序把同一笔支付重新发了一次，可能拿到新 Offset。稳定的 `eventId` 能识别同一事件重投；业务唯一键还能防住同一笔奖励被错误生成两个事件。[幂等消费者模式](https://microservices.io/post/microservices/patterns/2020/10/16/idempotent-consumer.html)

### Q05. 支付后马上退款，怎么防止先扣积分再发积分？

**Kafka 保证的是分区追加顺序，业务要保证写入顺序和执行顺序。**

1. **源头**：同一订单的支付和退款带递增版本，例如 `Paid(v1)`、`Refunded(v2)`。投递程序按订单串行发，不能让两个扫描线程抢到两条记录后先把退款发出去。
2. **路由**：两种事件写到同一 Topic，用相同序列化方式的 `orderId` 做 Key，保持分区规则和分区数稳定。
3. **消费**：同一订单串行处理。若本地只有 `v0` 却收到 `v2`，先持久化待处理事件并补查缺失版本，不能直接覆盖状态，也不能无限堵住排在后面的 `v1`。

**追问：要全局有序呢？** 可以用单分区、统一的写入顺序和串行处理，代价是吞吐受限。单分区也无法推断两个独立服务谁在现实中先发生。

### Q06. 用户说“支付成功十分钟了，积分没到账”，你先查什么？

**从这一笔支付查起，不先重启整个消费组。** 用 `P88 → E17 → Topic/分区/Offset → 积分流水` 串起来。假设发送回执是 `order-events / 2 / 815`：

| 看到的证据 | 下一步 |
| --- | --- |
| 支付成功，没有 Outbox 记录 | 查支付状态变更与事件是否同事务，是否遗漏某个支付入口 |
| 有 Outbox 记录，无成功回执 | 查投递任务、发送错误、重试时间；没有回执不等于没写入 |
| 积分组在 P2 已提交 `800` | 还没提交到 `815` 之后。查前序慢消息、在途任务和分区积压 |
| 积分组在 P2 已提交 `816`，却没有流水 | 查是否提前提交、错误过滤、进入重试或死信、幂等键误判 |
| 流水和余额都正确，用户仍看不到 | 查读副本延迟、缓存和前端展示链路 |

补偿前先确认是否已经入账。只缺这一笔时，优先按原业务键定向补偿，不要为一个用户回退整个组。

## 二、架构与存储

### Q07. 怎么用一分钟解释 Kafka 的核心概念？

**Kafka 可以理解成一组可持久化、可复制、可回放的分区日志。** Producer 写入事件，Consumer 按位置读取，Broker 承载分区副本。

| 概念 | 用订单场景解释 |
| --- | --- |
| Topic | 一类事件的逻辑集合，如 `order-events` |
| Partition | Topic 的一个有序分片，也是普通消费组分配工作的单位 |
| Offset | 记录在分区内的位置。P0 的 `100` 和 P1 的 `100` 无法比较先后 |
| Replica | 一个分区的副本。副本因子为 3 是 1 个 Leader 加 2 个 Follower |
| Consumer Group | 一组共同完成消费任务的实例。不同组分别保存读取进度 |

**追问：6 个分区、3 副本有几份日志？** 共 18 个分区副本，正常情况下有 6 个分区 Leader。同组消费并行度看 6 个分区，不是 18 个副本。[Kafka 核心概念](https://kafka.apache.org/41/getting-started/introduction/#main-concepts-and-terminology)

### Q08. 现在 Kafka 还需要 ZooKeeper 吗？Controller 和 Coordinator 有什么区别？

**Kafka 4.0 起已移除 ZooKeeper 模式，使用 KRaft 管理集群元数据。** 面试聊旧集群时先说明版本。

- **Controller**：控制器节点用 Raft 复制集群元数据，由活跃控制器管理 Broker 注册、分区 Leader 选举等。3 个投票节点可容忍 1 个故障，5 个可容忍 2 个。
- **分区 Leader**：负责该分区的写入，Follower 从它拉取数据。业务消息不经过 Controller 转发。
- **Group Coordinator**：由 Broker 承担，管理消费组成员、协调分区分配并处理位点提交。

不要把元数据的 Raft 多数派和业务分区的 ISR 复制混为一谈。[版本升级说明](https://kafka.apache.org/41/getting-started/upgrade/) · [KRaft](https://kafka.apache.org/41/operations/kraft/) · [消费位点存储](https://kafka.apache.org/41/implementation/distribution/)

### Q09. Kafka 为什么吞吐量高？零拷贝到底省了什么？

- **写入**：分区内追加写，把大量小写入合并成批次，降低请求次数和随机 I/O。
- **缓存**：利用操作系统 Page Cache。消费者紧跟生产者时，常能从内存读到刚写入的数据。
- **传输**：批量压缩摊薄协议开销，减少网络和磁盘字节数；代价是压缩、解压消耗 CPU。
- **并行**：多个分区分散到不同 Broker，生产和消费都能并行。

**追问：零拷贝是不是完全不拷贝？** 不是。以 Linux 下发送日志文件为例，`sendfile` 可以省掉“内核页缓存 → 应用缓冲区 → 内核套接字缓冲区”的用户态往返。Kafka 4.1 启用 SSL 时不走这条 `sendfile` 路径。[存储与传输设计](https://kafka.apache.org/41/design/design/#efficiency)

### Q10. 给定一个 Offset，Broker 怎么找到消息？

一个分区的日志切成多个 Segment。`.log` 存记录批次，`.index` 存稀疏的 Offset 到文件位置的映射，`.timeindex` 辅助按时间定位。

假设要读 `1058`，相邻两段起始 Offset 是 `1000` 和 `2000`：

1. 先定位起始 Offset 为 `1000` 的段。
2. 在该段稀疏索引里二分查找不大于目标的最近索引项，例如 `1050` 对应的文件位置。
3. 从该位置向后扫描记录批次，找到覆盖目标位置的批次。若 `1058` 已被压实清理，消费者可从后续仍存在的记录继续读。

稀疏索引省空间，代价是定位后还要做一小段扫描。Offset 既不是字节地址，也不保证连续。[日志实现](https://kafka.apache.org/41/implementation/log/) · [OffsetIndex 源码](https://github.com/apache/kafka/blob/4.1/storage/src/main/java/org/apache/kafka/storage/internals/log/OffsetIndex.java)

### Q11. 消费完消息会删除吗？Delete 和 Compact 有什么区别？

**提交位点只更新这个消费组的进度，不会删除消息。** 保留策略与哪些组读过无关。

| `cleanup.policy` | 行为 | 适用场景 |
| --- | --- | --- |
| `delete` | 按保留时间或分区大小清理旧日志段 | 订单事件、访问日志，需要一段时间内的完整历史 |
| `compact` | 后台按 Key 清理旧值，保留最新状态；不会即时去重 | 用户资料、商品最新价格 |
| `compact,delete` | 对保留范围内的数据做压实，旧段仍可过期 | 只需一段时间内的状态变更 |

**追问：怎么从压实日志删除一个 Key？** 发一条相同 Key、Value 为 `null` 的墓碑记录（Tombstone），不是字符串 `"null"`。墓碑在保留窗口后也可能被清理，离线太久的增量消费者可能错过删除事件。[Topic 清理配置](https://kafka.apache.org/41/configuration/topic-configs/#cleanup.policy) · [日志压实](https://kafka.apache.org/41/design/design/#log-compaction)

### Q12. Kafka 和 RocketMQ 怎么选？

**先问业务最依赖什么能力。** 如果是多个团队订阅同一事件流、要求历史回放和流式聚合，我会优先评估 Kafka。如果重点是“下单 30 分钟后检查关单”或需要消息系统回查本地事务状态，我会评估 RocketMQ 的定时消息和事务消息。

两者的“事务”容易混淆：Kafka 事务可以把多个 Kafka 分区的输出与消费位点一起提交；RocketMQ 的半消息与事务回查是为了协调本地事务结果和消息是否可投递。两者都不能替下游完成业务幂等。[Kafka 事务](https://kafka.apache.org/41/design/design/#using-transactions) · [RocketMQ 定时消息](https://rocketmq.apache.org/zh/docs/featureBehavior/02delaymessage/) · [RocketMQ 事务消息](https://rocketmq.apache.org/zh/docs/featureBehavior/04transactionmessage/)

## 三、生产者与副本

### Q13. 调用 `send()` 后发生了什么？消息怎么选分区？

Producer 通过 `bootstrap.servers` 里的地址发现集群，获取 Topic 分区和 Leader 元数据。消息序列化、选分区后，进入对应分区的批次，后台发送线程按目标 Broker 组织请求，再根据确认结果完成 Future 或调用回调。

Java 客户端默认分区逻辑：

1. 显式指定分区，直接用指定值。
2. 未指定分区，有 Key 且未配置忽略 Key，按序列化后的 Key 做哈希映射。
3. 没有 Key，采用黏性分区策略，一段时间内聚集到同一分区以形成批次，并非每条严格轮询。

**追问：`send()` 正常返回就是发成功了？** 通常只是进入客户端缓冲区。除了捕获序列化等同步异常，还要检查回调或 Future。`acks=0` 时即使 Future 成功，也没有 Broker 确认。[KafkaProducer API](https://kafka.apache.org/41/javadoc/org/apache/kafka/clients/producer/KafkaProducer.html) · [分区策略](https://kafka.apache.org/41/configuration/producer-configs/#partitioner.class)

### Q14. `acks=0、1、all` 有什么区别？

| 配置 | 生产者等到什么时候 | 风险或代价 |
| --- | --- | --- |
| `0` | 不等 Broker 回应 | 不知道 Broker 是否收到，无法靠响应判断是否需要重试 |
| `1` | Leader 追加到本地日志就可回应 | 其他副本还没复制时 Leader 故障，已确认数据可能丢失 |
| `all` 或 `-1` | 达到最小同步副本数要求，且写入被当前 ISR 全部复制 | 受慢副本影响，ISR 不足时写入可能失败 |

**追问：`acks=all` 是不是每个副本都执行了 `fsync`？** 不是。复制确认和强制刷盘是两件事；常规写入可以先进入操作系统页缓存，再由系统刷盘。[acks 配置](https://kafka.apache.org/41/configuration/producer-configs/#acks) · [刷盘配置](https://kafka.apache.org/41/configuration/topic-configs/#flush.messages)

### Q15. 三副本、`min.insync.replicas=2`、`acks=all`，到底要等几个副本？

**2 是成功写入的最低门槛，不是固定等两份。** ISR（In-Sync Replicas）是当前保持同步的副本集合，包含 Leader。Follower 失联或落后太久会被移出，追上后可重新加入。

假设 A 是 Leader，写入期间 ISR 保持不变：

| 当前 ISR | 能否成功 | 为什么 |
| --- | --- | --- |
| A、B、C | 可以 | 需要 A、B、C 三份都有这批数据 |
| A、B | 可以 | 达到门槛，等 A、B 两份，不等已退出 ISR 的 C |
| A | 不行 | 低于门槛，不能成功确认 `acks=all` 的写入 |

**追问：检查时有两份，追加后掉到一份呢？** 可能收到 `NotEnoughReplicasAfterAppendException`。写入失败不代表 Leader 日志里一定没有这条记录。此时要按结果不确定处理，不能据此生成新的业务事件号。[最小同步副本数](https://kafka.apache.org/41/configuration/topic-configs/#min.insync.replicas)

### Q16. LEO、HW、消费组提交位点有什么区别？

把几个量都按“下一条的位置”来画。假设日志从 0 开始，没有事务和空洞：

```text
分区 P2          0 ... 99 | 100 ... 107 | 108 ... 109
                          ↑             ↑             ↑
消费组提交位点            100           HW=108        Leader LEO=110
```

- **LEO（Log End Offset）**：某个副本日志的写入末端。Leader 下一条可写 `110`，Follower 的 LEO 可能更小。
- **HW（High Watermark）**：分区的复制提交边界。普通消费者最多读到 `107`，即使 `108、109` 已经在 Leader 上。
- **Committed Offset**：某个消费组的恢复位置。这个组重启后从 `100` 开始，可以读到 `100～107` 共 8 条。

**两个“提交”不一样**：HW 表示日志复制进度，消费组提交位点表示这个组把恢复点记在哪。事务消费者还要看 Q31 的 LSO。[副本复制](https://kafka.apache.org/41/design/design/#replication) · [KafkaConsumer 的读取边界](https://kafka.apache.org/41/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html#endOffsets(java.util.Collection))

### Q17. Leader 挂了，谁来接管？为什么不随便挑个活着的副本？

Controller 优先从 ISR 中选择新 Leader，生产者刷新元数据后向新 Leader 发送。落后副本可能缺少已经向客户端确认的记录；强行让它接管，其他副本按新 Leader 对齐时可能截掉这些记录。

**版本追问**：Kafka 4.1 新建集群默认启用 ELR（Eligible Leader Replicas）。ISR 为空时，控制器还可考虑被跟踪为安全候选的 ELR。这不等于打开 `unclean.leader.election.enable`，后者允许以数据丢失风险换取可用性。回答旧集群问题时要先确认版本和特性开关。[ELR 选主规则](https://kafka.apache.org/41/operations/eligible-leader-replicas/) · [不安全选主](https://kafka.apache.org/41/configuration/topic-configs/#unclean.leader.election.enable)

### Q18. 幂等生产者怎么去重？重试会乱序吗？

Broker 根据生产者 ID、Epoch 和分区内的序列号识别重复批次。例如第一批已经写入但响应丢了，客户端按原序列号重试，Broker 能识别这是同一批。

- Java 4.1 客户端在没有冲突配置时默认启用幂等。要求 `acks=all`、`retries > 0`、`max.in.flight.requests.per.connection <= 5`。
- 关闭幂等且允许多个请求在途时，批次 A 失败重试，批次 B 先写成功，顺序就可能变成 B、A。
- 开启幂等并满足配置约束，不必为了客户端重试有序一律把在途请求数降到 1。

**边界**：应用自己再调一次 `send()`，即使 Key、Value 完全相同，也可能是新记录。生产者幂等不识别“同一笔支付”，更不负责消费端去重。[幂等配置](https://kafka.apache.org/41/configuration/producer-configs/#enable.idempotence) · [批次与序列号](https://kafka.apache.org/41/implementation/message-format/)

### Q19. 生产者报超时，怎么判断卡在哪一步？

| 参数 | 对应阶段 | 优先排查 |
| --- | --- | --- |
| `max.block.ms` | 调用 `send()` 时等待元数据或缓冲区空间 | Topic、网络可达性、元数据获取、缓冲区是否耗尽 |
| `request.timeout.ms` | 单次请求等待响应 | Broker 请求排队、网络抖动、磁盘和副本同步 |
| `delivery.timeout.ms` | `send()` 返回后直到报告投递结果的总时间上限 | 批次等待、请求耗时、重试及退避 |

`delivery.timeout.ms` 应不小于 `request.timeout.ms + linger.ms`。如果是响应丢失，Broker 可能已经写成功。保留原事件标识，优先让客户端处理可重试错误，最终失败再交给可恢复的投递任务。[生产者超时配置](https://kafka.apache.org/41/configuration/producer-configs/#delivery.timeout.ms)

### Q20. 如何提高生产者吞吐，又不让延迟失控？

先查是否在循环里每条都 `send(...).get()`，把异步发送变成串行等待。改成有界的异步发送并处理每条结果，再看批次和压缩。

- `batch.size` 是每个分区的批次大小配置，单位是字节，不是条数。
- `linger.ms` 控制为了凑批次愿意额外等待多久，批次满了可以提前发。Java 客户端从 4.0 起默认值由 0 改为 5 ms。
- 对比 `lz4`、`zstd` 等压缩方案的网络收益与 CPU 成本。分区过多、单分区流量太小，批次反而难填满。

压测时固定消息大小和 Key 分布，同时看吞吐、发送 P99、平均批次大小、重试率与缓冲区等待。不要靠把关键事件改成 `acks=0` 来提高成绩。[批量发送配置](https://kafka.apache.org/41/configuration/producer-configs/#batch.size) · [生产者指标](https://kafka.apache.org/41/operations/monitoring/#producer-monitoring)

## 四、消费组与位点

### Q21. 一个 Topic 有 6 个分区，同组启动 8 个消费者会怎样？

**如果这个组只订阅这一个 Topic，最多 6 个成员能分到分区，至少 2 个空闲。** 稳定分配后，同一分区在组内只分给一个成员，一个成员可以负责多个分区。

积分和通知都想收到全部事件，就分别用 `points-group` 和 `notify-group`。如果两个服务误用了同一组，它们会分摊分区，表现为各自“漏掉”一部分订单。组内独占分区不等于同一条记录永远不会被重放。[消费组与订阅](https://kafka.apache.org/41/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html)

### Q22. Kafka 是推还是拉？没消息时会一直空转吗？

**消费者主动拉取，Broker 支持长轮询。** 本地日志场景下，数据不足 `fetch.min.bytes` 时，Broker 可等待更多数据，最多等到 `fetch.max.wait.ms`。这让消费者能批量读取，又不必不停发空请求。

`poll(Duration)` 是应用从客户端取记录，底层 Fetch 是客户端向 Broker 取数据，不是一一对应。`max.poll.records` 限制一次 `poll` 返回的记录数，不限制底层单次 Fetch 的字节数。[拉取设计](https://kafka.apache.org/41/design/design/#push-vs-pull) · [消费配置](https://kafka.apache.org/41/configuration/consumer-configs/#max.poll.records)

### Q23. `position` 和 `committed offset` 为什么不一样？位点存在哪？

`position` 是客户端下一次要交给应用的记录位置，随 `poll()` 返回数据而推进；`committed offset` 是已经提交、故障恢复时使用的位置。标准组提交由 Group Coordinator 写入内部 Topic `__consumer_offsets`，逻辑上按 `group + topic + partition` 区分。

例如已提交 `100`，一次拉到 `100～109`，此时 `position=110`。即使只处理完 `100～102`，`position` 也不会退回 `103`。这时安全的恢复位置是 `103`；如果完全没提交就崩溃，则从 `100` 重读。[位点存储](https://kafka.apache.org/41/implementation/distribution/) · [消费者位置](https://kafka.apache.org/41/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html)

### Q24. 自动提交和手动提交怎么选？同步和异步提交呢？

这是两个问题：**谁决定提交时机，以及提交时是否等待结果。**

| 方式 | 适用条件与风险 |
| --- | --- |
| 自动提交 | 客户端按配置周期提交消费位置，不知道线程池任务是否完成。下一次 `poll` 前未处理完上一批，可能提前推进 |
| `commitSync` | 等待提交结果，容易处理失败，但频繁同步提交会增加延迟 |
| `commitAsync` | 不阻塞等待结果，需要回调观察错误；不能无条件重提较旧的位点覆盖新进度 |

关键业务通常设置 `enable.auto.commit=false`。简单串行场景整批成功后提交；并发场景显式传入每个分区的安全位点。**无参数 `commitSync()` 按已返回给应用的记录提交，不知道哪些记录已经写库成功。** [手动提交示例](https://kafka.apache.org/41/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html)

### Q25. 设置 `auto.offset.reset=earliest`，为什么重启后没有从头消费？

**这个配置只有在没有初始位点，或位点已无效时才生效。** 如果组已提交 `500` 且该位置有效，重启仍从 `500` 继续。

- `earliest`：从当前仍保留的最早位置读，不一定是 0。
- `latest`：从当时的日志末端开始，可能跳过已有数据。
- `none`：没有可用位点就报错，适合不允许静默跳过的业务。
- Kafka 4.1 还支持 `by_duration:<duration>`，按指定时长向前定位。

需要主动回放时，用独立消费组或受控重置位点，见 Q40。[auto.offset.reset](https://kafka.apache.org/41/configuration/consumer-configs/#auto.offset.reset)

### Q26. 什么是 Rebalance？一定会让整个组停止消费吗？

当成员加入、退出、失联，或订阅的分区集合变化时，消费组需要重新分配分区。交接期间，未提交的工作可能被新成员重做，旧成员的位点提交也可能失败。

- **Classic 协议**：传统 Eager 策略会先撤销全部分区；使用 CooperativeStickyAssignor 可减少不必要的迁移。
- **Consumer 协议**：Kafka 4.0 起正式可用，服务端协调分配，增量交接，不需要所有成员在同一个屏障等待。4.1 Java 客户端默认仍是 `classic`，切换需设置 `group.protocol=consumer`。

所以不能笼统地说“每次 Rebalance 都全组停顿”。[新消费组协议](https://kafka.apache.org/41/operations/consumer-rebalance-protocol/) · [分配策略](https://kafka.apache.org/41/configuration/consumer-configs/#partition.assignment.strategy)

### Q27. 心跳明明正常，为什么消费者还被踢出组？

**心跳证明成员还活着，不代表业务线程在继续取数。** 会话超时关注心跳，`max.poll.interval.ms` 关注两次 `poll()` 调用之间的间隔。

假设动态成员一次取 500 条，逐条串行处理，每条 800 ms，一批就要 400 秒，超过默认的 300 秒。即使后台心跳正常，仍可能触发重新分配。先减小单批记录数、限制下游超时，再按实测批次耗时和抖动留出余量。

**追问**：Classic 协议可在客户端配 `session.timeout.ms`、`heartbeat.interval.ms`；新 Consumer 协议的会话和心跳间隔由服务端控制。设置静态成员 ID 后，超过轮询间隔也不一定马上交出分区。[轮询与会话超时](https://kafka.apache.org/41/configuration/consumer-configs/#max.poll.interval.ms)

### Q28. 消费很慢，能不能把同一个 Consumer 丢给多个线程？

**Java 的 `KafkaConsumer` 不是线程安全的。** 可以每个线程独立一个 Consumer；也可以让一个线程负责 `poll`、分配、暂停和提交，工作线程只处理业务。

后一种方案要解决三件事：

1. **顺序**：同分区串行，或按业务 Key 串行。允许乱序完成时，提交位点不能跨过未完成的记录。
2. **背压**：任务队列设上限，积压时由消费线程 `pause` 对应分区，继续调用 `poll` 维持组管理，队列回落后 `resume`。
3. **交接**：分区撤销时停止派发，限时等待并提交安全进度；已经丢失所有权时不要再提交。给每次分配打上标记，忽略上一次分配遗留的任务回调，业务写入仍需幂等。[多线程消费说明](https://kafka.apache.org/41/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html) · [分区撤销与丢失回调](https://kafka.apache.org/41/javadoc/org/apache/kafka/clients/consumer/ConsumerRebalanceListener.html)

## 五、事务与失败处理

### Q29. 最多一次、至少一次、恰好一次怎么区分？

拿“读一条支付事件，生成一条积分指令”做例子，假设输入事件已可靠写入：

| 语义 | 典型做法 | 在两步之间崩溃会怎样 |
| --- | --- | --- |
| At-most-once，最多一次 | 先提交输入位点，再处理 | 可能跳过还没处理的输入 |
| At-least-once，至少一次 | 先确认输出成功，再提交输入位点 | 输入会重读，输出可能重复 |
| Exactly-once，恰好一次 | 在 Kafka 事务里原子提交输出记录和输入位点，下游只读已提交结果 | 可以重新执行，但不会让已中止事务的输出成为可见结果 |

**面试时先说明“哪一步恰好一次”。** 业务函数可能执行多次。若函数中还调用了外部发券接口，Kafka 回滚不了已发出的券，需要外部服务按请求号幂等，超时后先查结果再补偿。[投递语义与外部系统](https://kafka.apache.org/41/design/design/#message-delivery-semantics)

### Q30. 从 Topic A 消费，处理后写入 Topic B，Kafka 事务怎么用？

让输入位点和输出记录一起成功或一起失败。使用稳定的 `transactional.id`，并行运行的不同生产者实例不能共用同一个 ID，否则新实例可能把旧实例隔离。输入端关闭自动提交；读取事务输出的消费者设置 `isolation.level=read_committed`。

```java
// Java 客户端 4.1 的成功路径示意，省略初始化与异常处理
producer.initTransactions(); // 每个生产者实例初始化一次
while (running) {
    var records = consumer.poll(Duration.ofMillis(500));
    if (records.isEmpty()) {
        continue;
    }
    producer.beginTransaction();
    for (var record : records) {
        producer.send(transform(record)); // 返回写往 Topic B 的 ProducerRecord
    }
    producer.sendOffsetsToTransaction(records.nextOffsets(), consumer.groupMetadata());
    producer.commitTransaction();
}
```

**追问：失败后直接继续 `poll` 可以吗？** 不行。可中止的错误要中止事务，并把消费位置恢复到已提交位点再重试，或重建消费者。中止事务不会自动倒退本地 `position`。若 `commitTransaction()` 本身超时，不能断言提交失败并切换成中止，应按 API 约定重试提交或关闭生产者。被隔离等致命错误则停止使用该实例。

不要再单独 `consumer.commitSync()`，否则会破坏输入与输出共同提交的约束。[事务生产者 API](https://kafka.apache.org/41/javadoc/org/apache/kafka/clients/producer/KafkaProducer.html) · [事务设计](https://kafka.apache.org/41/design/design/#using-transactions)

### Q31. 为什么 `read_committed` 消费者读不到后面已经写好的普通消息？

**它不能越过最早未决事务形成的读取边界。** 按 `KafkaConsumer.endOffsets()` 的定义，LSO（Last Stable Offset）取 HW 和最早未完成事务起始位置中的较小值。以下都按右边界不包含来理解：

```text
Offset      20      21          22       23      | HW=24
记录        普通    事务T开始    普通     普通
                    ↑ LSO=21，T 尚未结束
```

- `read_uncommitted`：能读到 HW 之前的记录，包括后来可能中止的事务数据，但不能读过 HW。
- `read_committed`：此时只能读到 `20`。等 T 中止且中止标记可见后，跳过 T 的记录，继续读 `22、23`；如果 T 提交，则 T 的记录也可见。

因此只有事务消费者停在某个位置时，要查是否有长时间未结束的事务，不要只扩消费者。[隔离级别](https://kafka.apache.org/41/configuration/consumer-configs/#isolation.level) · [endOffsets 定义](https://kafka.apache.org/41/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html#endOffsets(java.util.Collection))

### Q32. 遇到一条怎么重试都失败的消息，怎么办？Kafka 会自动进死信队列吗？

**原生 `KafkaConsumer` 不知道业务处理成功还是失败。** 重试次数、退避、死信和补偿要由应用或使用的框架负责。

| 情况 | 处理方式 | 取舍 |
| --- | --- | --- |
| 下游短暂超时 | 有上限地退避重试，必要时暂停该分区，保持轮询 | 保序，但同分区后续消息会等 |
| 单条数据长期失败，允许乱序 | 可靠写入重试 Topic，由调度逻辑控制再次投递时间 | 主流程可继续，后续消息可能超车 |
| 数据格式错误或重试耗尽 | 转入死信 Topic，保留原始数据、事件号、来源分区和位点、错误及尝试次数 | 需要告警、修复和受控回放 |

**追问：写死信和提交原位点之间宕机呢？** 先确认死信写入，再提交原位点，死信接收端按原记录标识去重；同一 Kafka 集群内也可用 Q30 的事务把两步绑定。严格保序时，不能把支付事件转走后直接执行依赖它的退款。

## 六、容量规划与监控

### Q33. 一个 Topic 应该建多少分区？

**按写入和消费两个方向估算，取要求更高的一边。** 在消息大小、压缩、确认方式和下游能力相同的压测条件下，假设：

- 峰值写入 `60,000 条/秒`，单分区可持续写入 `12,000 条/秒`，写入至少要 `5` 个分区。
- 最慢的实时消费组每个分区用一个串行处理单元，可持续处理 `4,000 条/秒`，消费至少要 `15` 个分区。
- 若按峰值的 `1.2` 倍设计，需要 `ceil(72,000 / 4,000) = 18` 个分区，并配套足够的消费并发与数据库容量。

这是 Key 分布均匀时的初估。分区过多会增加副本管理、文件句柄和故障恢复成本，还可能让生产者更难凑满批次。最终要按热点分布和故障降级后的吞吐压测。[分区数量与副本部署](https://kafka.apache.org/41/operations/basic-kafka-operations/#adding-and-removing-topics)

### Q34. 从 6 个分区扩到 12 个，能解决热分区吗？还能保证同 Key 有序吗？

**旧消息不会自动重分布，新消息的分区映射却可能改变。** 用简化的取模公式举例，某个 Key 的哈希值是 17：

```text
扩容前：17 % 6  = 5   → 支付事件仍在 P5
扩容后：17 % 12 = 5   → 这个 Key 恰好没变

另一个 Key 的哈希值是 19：
扩容前：19 % 6  = 1   → 支付事件仍在 P1
扩容后：19 % 12 = 7   → 退款事件进入 P7，可能先被处理
```

- 保序要求严格时，可暂停并排空旧路由的在途消息，确认消费进度后切换；不能停写时考虑新 Topic 分阶段迁移，加业务版本校验。
- 热点来自大量不同 Key 聚集时，重分布可能有帮助。若单个商户占一半流量，扩分区也不会把这个 Key 拆开。只有业务允许把顺序范围缩小到订单级时，才改用 `orderId` 分散压力。
- Kafka 不支持直接缩减已有 Topic 的分区数，缩容一般要新建 Topic 迁移。[扩分区注意事项](https://kafka.apache.org/41/operations/basic-kafka-operations/#modifying-topics)

### Q35. 日志保留 7 天，三副本，大概需要多少磁盘？

假设平均写入 **压缩后的单份日志** 是 `10 MiB/s`，采用 `delete` 策略，不考虑分层存储：

```text
单份 7 天数据 = 10 × 86,400 × 7 = 6,048,000 MiB
三副本总量   = 6,048,000 × 3 ÷ 1,048,576 ≈ 17.3 TiB
按 70% 使用率规划：17.3 ÷ 0.7 ≈ 24.7 TiB 集群磁盘
```

还要校验单节点分布、索引、流量增长、故障迁移和清理滞后的空间。若输入指标已经是全集群各副本写盘总量，就不能再乘 3。

**追问：`retention.ms` 设了 7 天就一定能回放 7 天吗？** 不一定。`retention.bytes` 是每个分区的大小限制，热点分区可能先触发大小清理；清理粒度也是日志段，而非逐条精确到期。[保留大小与时间](https://kafka.apache.org/41/configuration/topic-configs/#retention.bytes)

### Q36. 线上监控哪些指标？Lag 为 0 就能证明积分都到账了吗？

**不能。消费组命令按分区计算 `LAG = LOG-END-OFFSET - CURRENT-OFFSET`，其中 `CURRENT-OFFSET` 是该组已提交的位点。** 如果提前提交、跳过错误记录或把失败消息转入死信，Lag 可能为 0，但积分仍未到账。

| 层次 | 重点指标 | 看到异常先问什么 |
| --- | --- | --- |
| 生产端 | 发送失败率、重试率、请求延迟、缓冲等待 | 发送程序是否卡住？Outbox 是否在增长？ |
| 集群 | `UnderReplicatedPartitions`、`UnderMinIsrPartitionCount`、`OfflinePartitionsCount`、磁盘水位 | 是副本落后、低于写入门槛，还是分区已经离线？ |
| 消费端 | 分区 Lag、消费速率、提交失败、Rebalance 次数 | 是单分区热点，还是整个组变慢？ |
| 业务端 | 支付到入账 P99、最老未完成事件年龄、死信数、对账差异 | 用户等待多久？有没有永久漏处理？ |

客户端的 `records-lag-max` 基于当前消费位置，消费组命令看的则是已提交位点。线程池还没干完活时，前者可能已经很小；压实、事务等也会使位点差不等于实际业务条数。[Kafka 监控指标](https://kafka.apache.org/41/operations/monitoring/)

## 七、现场题

### Q37. 并发处理一批消息，下面两个分区分别能提交多少？

关闭自动提交，表中给出本次 `poll` 返回的全部记录。P1 的 `202` 已被日志压实清理，这次没有返回。假设两分区仍属于当前消费者。

| 分区 | 起始提交位点 | 本批处理结果 | 客户端下一位置 |
| --- | --- | --- | --- |
| P0 | 100 | `100 成功、101 处理中、102 成功` | 103 |
| P1 | 200 | `200 成功、201 成功、203 成功` | 204 |

**答案：P0 提交 `101`，P1 提交 `204`。**

- P0 的恢复不能越过 `101`。如果提交 `103` 后重启，未完成的 `101` 将被跳过。提交 `101` 后重启可能重做 `102`，所以要幂等。
- P1 的实际记录都完成了，可以用这批的 `records.nextOffsets().get(p1)`。不必等一条根本不存在的 `202`。
- 当 P0 的 `101` 也成功后，如果 `102` 的完成状态仍然有效，就可以推进到 `103`。

诀窍：跟踪每个分区**按返回顺序已经全部完成的前缀**，不是取成功记录的最大 Offset 加一。

### Q38. 代码已经手动提交了，为什么重启后仍有订单没加积分？

```java
// 错误示例：提交了线程池任务，不代表任务已经执行成功
var records = consumer.poll(Duration.ofSeconds(1));
for (var record : records) {
    pool.submit(() -> grantPoints(record));
}
consumer.commitSync();
```

**问题**：`pool.submit()` 返回时，任务可能还在排队。此时位点已经提交，进程一旦退出，后续实例会从这批记录之后开始。即使进程不退出，忽略 Future 也可能漏掉任务异常。

**先给出容易验证的串行修复**：关闭自动提交；`grantPointsOnce` 在数据库事务成功或确认已处理后才返回，否则抛异常。以下代码在消费者循环内执行：

```java
var records = consumer.poll(Duration.ofSeconds(1));
for (var record : records) {
    grantPointsOnce(record);
}
if (!records.isEmpty()) {
    consumer.commitSync(records.nextOffsets());
}
```

**追问：中间一条失败，捕获异常后直接进入下一轮可以吗？** 不可以。`poll` 已推进本地位置。这个简化版本出错时要退出循环、关闭消费者并从已提交位置恢复。新组若还没有提交过位点，应提前指定安全的起点，避免用 `latest` 跳过失败的首批数据。若要原地恢复，就要显式定位失败位置并处理好其他分区尚未完成的记录。需要并发时，再用 Q28 和 Q37 的方案。

### Q39. 积压 120 万条，加消费者也没用，怎么排查？多久能追平？

先按分区看，不只看总数。以下命令在 Kafka 安装目录下执行，只查看状态：

```bash
bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --describe --group points-group

bin/kafka-topics.sh --bootstrap-server localhost:9092 \
  --describe --topic order-events
```

假设该 Topic 只有 3 个分区，连续观察多次后，只有 P1 的 Lag 持续增长。以下是某一次的简化输出：

```text
TOPIC         PARTITION  CURRENT-OFFSET  LOG-END-OFFSET  LAG      CONSUMER-ID
order-events  0          800000          800000          0        c1
order-events  1          300000          1500000         1200000  c2
order-events  2          900000          900000          0        c3
```

1. **确认瓶颈**：比较各分区末端增长速度和提交速度。P1 流入更快就查热门 Key；流入相近但 P1 提交慢，就查 c2 的慢 SQL、锁等待、失败重试，以及 P1 所在 Broker 的磁盘和副本状态。
2. **解释为什么扩容没用**：已有 3 个消费者各领一个分区，第 4 个分不到 P1 的一半。先修复瓶颈，再考虑不破坏顺序的并行方式。如果所有分区都慢，优先检查共享下游、频繁 Rebalance 和集群资源。
3. **估算恢复时间**：假设修复后 P1 每秒处理 5,000 条，仍流入 3,000 条，位点差近似等于条数，且速率稳定：

```text
净消化速度 = 5,000 - 3,000 = 2,000 条/秒
追平时间   = 1,200,000 / 2,000 = 600 秒 = 10 分钟
```

如果处理速度不高于流入速度，就没有有限的追平时间。还要检查最老未处理数据离过期还有多久，并限制补消费对数据库的压力。[消费组命令](https://kafka.apache.org/41/operations/basic-kafka-operations/#managing-consumer-groups)

### Q40. 昨天的积分规则写错了，怎么安全回放？直接重置 Offset 行不行？

**先分清是漏发还是发错。** 如果昨天应发 100 分却发了 80 分，原业务键已经存在。原样重放可能被幂等逻辑挡掉；绕过去再加 100 分，又会多发 80 分。

1. **确定范围**：按规则版本、支付时间和业务单号圈定受影响订单，核实数据仍在保留期内。Kafka 记录时间不一定等于支付时间，定位后还要按业务字段过滤。
2. **独立核算**：用独立回放组读取目标区间，记录每个分区的截止位点，先把应发与实发的差额写到核对表，不触发真实通知或加分。
3. **定向补偿**：本例只补 20 分，用 `(修复批次号, 支付单号, 调整类型)` 做补偿幂等键。先小批验证，再限速执行，最后核对笔数和金额。
4. **必须改原组时**：停掉该组全部消费者，保存各分区原位点。先预览范围，复核后再决定是否执行。回退位点不会回滚已经发生的数据库变更。

以 Q06 的 P2 为例，下面用 `--dry-run` 预览将恢复位置改到 `815` 的结果，**不会执行重置**。如果实际重置并重启消费组，P2 会从 `815` 往后重读，而不是只重读这一条。[消费组位点重置说明](https://kafka.apache.org/41/operations/basic-kafka-operations/#managing-consumer-groups)

```bash
bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --group points-group --topic order-events:2 \
  --reset-offsets --to-offset 815 --dry-run
```

## 八、面试前速记

### 一分钟项目回答模板

> 支付完成后，积分和通知不需要阻塞主流程，所以我们把支付事件写入 Kafka，两个服务用独立消费组订阅。为了避免支付成功却漏发事件，支付状态和 Outbox 同事务写入，发送失败可重试。订单号做分区 Key，支付单号和奖励类型做积分流水唯一键，余额与流水在同一事务中更新，成功后再提交消费位点。线上同时看分区积压、支付到入账的耗时和对账差异。这样做缩短了同步调用链，代价是积分有短暂延迟，并且需要处理重放与补偿。

用自己的真实项目替换背景。被追问“效果怎么样”时，准备好峰值流量、改造前后 P99、最长积压和恢复时间；没有实测的数据就说明估算依据。

### 最容易说错的六句话

| 容易说错 | 更准确的回答 |
| --- | --- |
| `acks=all` 就是等多数派 | 等当前 ISR 全部复制，`min.insync.replicas` 是成功门槛 |
| 相同 Key 永远有序 | 同分区保证追加顺序；还要考虑源头顺序、扩分区和并发执行 |
| 消费完 `100` 就提交 `100` | 提交下一次恢复的位置；连续记录中处理完 `100` 应提交 `101` |
| 不提交位点，下一次 `poll` 就会重读 | 本地位置已经推进，重读需要重新定位或从已提交位点恢复 |
| 开了事务，MySQL 也只会写一次 | Kafka 事务覆盖 Kafka 记录和纳入事务的消费位点，外部写入要单独设计 |
| Lag 归零就算修复完成 | 还要核对业务结果、重试和死信，确认没有跳过或重复执行 |
