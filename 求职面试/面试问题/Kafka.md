# Kafka 中高频面试题全集

> 适用方向：Java 后端、消息队列、数据中台、日志采集、实时计算、微服务异步解耦、金融交易流水、风控事件流。  
> 复习主线：先理解 Topic、Partition、Broker、Consumer Group，再掌握生产者发送、消费者位移、可靠性、顺序性、事务、性能优化和生产故障处理。

## 一、基础概念与应用场景

### 1. Kafka 是什么？

**参考答案：**

Kafka 是一个分布式流式消息平台，核心能力是高吞吐、可持久化、可扩展的消息发布订阅。

它既可以作为消息队列，也可以作为日志系统和实时数据管道。

常见用途：

1. 系统异步解耦。
2. 削峰填谷。
3. 日志采集。
4. 数据同步。
5. 实时计算数据源。
6. 用户行为埋点。
7. 交易、风控、监控事件流。

---

### 2. Kafka 和传统消息队列有什么区别？

**参考答案：**

Kafka：用户行为埋点、日志采集、大数据同步、实时计算。

RabbitMQ/RocketMQ：订单异步通知、短信推送、分布式事务、复杂业务路由。

---

### 3. Kafka 的核心组件有哪些？

**参考答案：**

核心组件：

1. Producer：生产者，发送消息。
2. Consumer：消费者，拉取消息。
3. Broker：Kafka 服务节点。
4. Topic：主题，消息逻辑分类。
5. Partition：分区，Topic 的物理拆分。
6. Replica：副本，保证高可用。
7. Leader：分区主副本，处理读写。
8. Follower：从副本，从 Leader 同步数据。
9. Consumer Group：消费者组，实现负载均衡。
10. Controller：集群控制器，负责分区 Leader 选举等。

---

### 4. Topic 和 Partition 的关系是什么？

**参考答案：**

Topic 是消息的逻辑分类，Partition 是 Topic 的物理分片。

一个 Topic 可以有多个 Partition，每个 Partition 内部消息有序，Topic 全局不保证有序。

Partition 的作用：

1. 提升并发读写能力。
2. 支持横向扩展。
3. 分散数据到多个 Broker。
4. 支持 Consumer Group 并行消费。

---

### 5. Kafka 为什么吞吐量高？

**参考答案：**

主要原因：

1. 顺序写磁盘，性能接近内存写。
2. Page Cache 利用操作系统缓存。
3. 零拷贝，减少数据在内核态和用户态之间复制。
4. 批量发送和批量拉取。
5. 分区并行读写。
6. 数据追加写，避免随机 IO。
7. 网络请求合并和压缩。

---

### 6. Kafka 适合什么场景，不适合什么场景？

**参考答案：**

适合：

1. 高吞吐日志采集。
2. 异步解耦。
3. 削峰填谷。
4. 实时数据流。
5. 可回放事件。
6. 多系统数据分发。

不适合：

1. 极低延迟且消息量很小的强实时请求响应。
2. 复杂延迟队列。
3. 强事务跨系统一致性直接依赖。
4. 单消息复杂路由。
5. 需要服务端按任意条件查询消息。

---

## 二、架构与存储原理

### 1. Kafka 的整体架构是什么？

**参考答案：**

Kafka 由多个 Broker 组成集群。Producer 把消息写入 Topic 的某个 Partition，Partition 有 Leader 和 Follower 副本。

Consumer 以 Consumer Group 的形式消费 Topic。一个 Partition 在同一个消费者组内同一时刻只能被一个 Consumer 消费。

Kafka 通过副本机制保证高可用，通过分区机制保证扩展性和并发能力。

---

### 2. Partition 内部消息如何存储？

**参考答案：**

Partition 本质上是一个追加写日志文件。每条消息都有一个递增 offset。

Kafka 会把 Partition 日志切分成多个 segment 文件。每个 segment 通常包含：

1. `.log`：消息数据文件。
2. `.index`：offset 索引。
3. `.timeindex`：时间索引。

Segment 设计便于顺序写入、快速定位和过期删除。

---

### 3. Offset 是什么？

**参考答案：**

Offset 是消息在 Partition 内的唯一递增编号，用于标识消息位置。

注意：

1. Offset 只在单个 Partition 内有序。
2. 不同 Partition 的 offset 没有可比性。
3. Consumer 通过提交 offset 记录消费进度。
4. Kafka 根据 offset 支持消息回溯消费。

---

### 4. Kafka 为什么使用顺序写？

**参考答案：**

磁盘顺序写性能远高于随机写。Kafka 的 Partition 日志采用追加写模式，新消息只追加到文件末尾。

好处：

1. 写入速度快。
2. 磁盘 IO 更稳定。
3. 便于批量刷盘。
4. 便于 segment 文件滚动和删除。

---

### 5. Kafka 的零拷贝是什么？

**参考答案：**

Kafka 发送消息给消费者时，可以利用操作系统的 `sendfile` 机制，把磁盘文件数据直接从内核页缓存发送到网卡，减少用户态和内核态之间的数据复制。

优势：

1. 减少 CPU 拷贝开销。
2. 降低内存占用。
3. 提高网络发送吞吐。

---

### 6. Page Cache 在 Kafka 中有什么作用？

**参考答案：**

Kafka 依赖操作系统 Page Cache 缓存日志文件。

作用：

1. 生产者写入先进入 Page Cache。
2. 消费者读取热点数据时可直接从 Page Cache 读。
3. 减少磁盘真实 IO。
4. 提高顺序读写性能。

因此 Kafka 通常不建议给 JVM 堆设置过大，要给操作系统留足内存作为 Page Cache。

---

### 7. Broker、Controller、Coordinator 分别是什么？

**参考答案：**

Broker 是 Kafka 服务节点，负责存储和处理消息读写。

Controller 是集群控制器，负责分区 Leader 选举、Broker 上下线处理、元数据变更等。Kafka 集群中同一时刻只有一个 Controller。

Coordinator 主要负责消费者组管理，包括消费者加入、离开、Rebalance、offset 提交等。

---

## 三、生产者原理

### 1. Producer 发送消息的完整流程是什么？

**参考答案：**

流程：

1. Producer 创建 ProducerRecord。
2. 序列化 key 和 value。
3. 根据分区器选择 Partition。
4. 消息写入本地 RecordAccumulator。
5. Sender 线程批量拉取消息。
6. 发送到目标 Partition 的 Leader Broker。
7. Broker 写入日志并按 acks 策略返回结果。
8. Producer 执行 callback。

---

### 2. Producer 如何选择 Partition？

**参考答案：**

分区策略：

1. 指定 partition，则直接写入指定分区。
2. 未指定 partition 但有 key，根据 key hash 选择分区。
3. 没有 key，默认使用粘性分区策略，尽量把一批消息发送到同一分区，提高批量效率。

如果业务要求同一订单或同一用户消息有序，应使用相同 key，让消息进入同一 Partition。

---

### 3. `acks` 参数有什么作用？

**参考答案：**

`acks` 控制生产者发送消息后的确认机制。

常见取值：

1. `acks=0`：不等待 Broker 确认，吞吐最高，可靠性最低。
2. `acks=1`：Leader 写入成功就返回，性能和可靠性折中。
3. `acks=all` 或 `-1`：Leader 等待 ISR 副本都确认后返回，可靠性最高。

生产环境高可靠场景通常使用 `acks=all`，并配合 `min.insync.replicas`。

---

### 4. `retries` 和 `retry.backoff.ms` 有什么作用？

**参考答案：**

`retries` 表示发送失败后的重试次数。`retry.backoff.ms` 表示两次重试之间的间隔。

它们用于处理临时网络抖动、Leader 切换、Broker 短暂不可用等问题。

注意：开启重试可能导致消息重复，因此消费者端通常要设计幂等处理。

---

### 5. Producer 如何保证消息不丢失？

**参考答案：**

常见配置：

1. `acks=all`。
2. `retries` 设置合理值。
3. `enable.idempotence=true`。
4. `min.insync.replicas >= 2`。
5. Topic 副本数至少 3。
6. 发送结果 callback 中处理失败。
7. 不要忽略异常。

业务上还可以把发送失败消息写入本地表或重试队列。

---

### 6. Producer 如何提升吞吐量？

**参考答案：**

优化参数：

1. 增大 `batch.size`。
2. 设置合适 `linger.ms`，等待更多消息组成批次。
3. 开启压缩，如 `compression.type=lz4` 或 `snappy`。
4. 提高 `buffer.memory`。
5. 增加 Topic 分区数。
6. 使用异步发送。
7. 合理设置 `acks`。

吞吐和延迟通常是取舍关系，`linger.ms` 增大可提升吞吐，但会增加等待延迟。

---

### 7. Kafka 生产者幂等性是什么？

**参考答案：**

生产者幂等性用于防止 Producer 重试导致同一条消息被写入多次。

开启：

```properties
enable.idempotence=true
```

Kafka 会为 Producer 分配 Producer ID，并为每个分区维护 sequence number。Broker 根据 PID、分区和序列号去重。

注意：幂等性只能保证单个生产者会话、单个分区内的重复写入问题，不等于业务全局幂等。

---

## 四、消费者原理

### 1. Consumer 消费消息的完整流程是什么？

**参考答案：**

流程：

1. Consumer 加入 Consumer Group。
2. Coordinator 为消费者分配 Partition。
3. Consumer 从分配到的 Partition 拉取消息。
4. 反序列化消息。
5. 执行业务逻辑。
6. 提交 offset。
7. 下一次从已提交 offset 后继续消费。

Kafka 消费是 pull 模式，由消费者主动拉取。

---

### 2. Kafka 为什么使用 Pull 模式，而不是 Push 模式？

**参考答案：**

Pull 模式由消费者控制消费速度。

优点：

1. 消费者可以根据自身处理能力拉取。
2. 支持批量拉取。
3. 避免 Broker 推送过快压垮消费者。
4. 方便重试和回溯。

缺点是如果没有消息，消费者可能空轮询，所以 Kafka 通过 `fetch.min.bytes`、`fetch.max.wait.ms` 等参数优化。

---

### 3. Consumer Group 是什么？

**参考答案：**

Consumer Group 是消费者组。一个 Topic 的多个 Partition 会分配给同一个消费者组内的多个 Consumer 并行消费。

规则：

1. 同一消费者组内，一个 Partition 同一时刻只能被一个 Consumer 消费。
2. 不同消费者组之间互不影响，可以各自消费同一 Topic。
3. Consumer 数量大于 Partition 数时，多余 Consumer 会空闲。

---

### 4. Offset 提交方式有哪些？

**参考答案：**

主要有：

1. 自动提交：`enable.auto.commit=true`。
2. 手动同步提交：`commitSync()`。
3. 手动异步提交：`commitAsync()`。
4. 同步 + 异步组合：正常异步提交，关闭前同步提交。

生产中更推荐手动提交，确保业务处理成功后再提交 offset。

---

### 5. 自动提交 Offset 有什么风险？

**参考答案：**

自动提交可能在业务处理完成前提交 offset。

风险：

1. 消费者拉到消息。
2. offset 自动提交成功。
3. 业务处理失败或进程宕机。
4. 重启后从新 offset 消费，旧消息丢失。

因此关键业务应关闭自动提交，业务处理成功后手动提交。

---

### 6. 如何避免消息丢失和重复消费？

**参考答案：**

避免丢失：

1. 业务处理成功后再提交 offset。
2. 手动提交 offset。
3. 处理失败不提交，等待重试。

避免重复：

1. 消费者业务做幂等。
2. 使用唯一业务 ID 去重。
3. 数据库唯一索引。
4. Redis setnx 去重。
5. 记录消息处理表。

Kafka 通常更容易做到不丢，但重复消费需要业务幂等兜底。

---

### 7. Consumer 如何提升消费能力？

**参考答案：**

方法：

1. 增加 Topic 分区数。
2. 增加同组 Consumer 数量，但不能超过分区数。
3. 批量拉取和批量处理。
4. 优化业务逻辑。
5. 使用线程池处理业务，但要注意 offset 提交和顺序性。
6. 调整 `max.poll.records`。
7. 增大 `fetch.min.bytes` 和 `fetch.max.bytes`。

如果瓶颈在业务处理，单纯增加 Consumer 不一定有效。

---

### 8. 消费者和分区的关系

**分区**：消息最小并行单元，一个分区同一时间**只能给组内 1 个消费线程**；分区内消息有序。

**消费者**：消费实例，可开多线程；1 个线程可绑定**多个分区**。

**消费者组**：一组同组消费者共享分区分配；

- 组内总消费线程 ≤ 分区数：线程分到 1~ 多个分区；
- 组内总消费线程 ＞ 分区数：多余线程闲置；
- 不同组互不干扰，全量消费全部分区数据。

## 五、Rebalance 机制

### 1. Rebalance 是什么？

**参考答案：**

Rebalance 是消费者组内 Partition 重新分配的过程。

触发场景：

1. Consumer 加入组。
2. Consumer 离开组。
3. Consumer 崩溃或超时。
4. Topic 分区数变化。
5. 订阅的 Topic 变化。

Rebalance 期间部分消费会暂停，因此频繁 Rebalance 会影响稳定性。

---

### 2. Rebalance 有什么影响？

**参考答案：**

影响：

1. 消费暂停。
2. 分区重新分配。
3. 可能造成重复消费。
4. 频繁 Rebalance 会导致消费延迟升高。
5. 正在处理但未提交 offset 的消息可能被其他消费者重新消费。

---

### 3. 如何减少 Rebalance？

**参考答案：**

方法：

1. 合理设置 `session.timeout.ms`。
2. 合理设置 `heartbeat.interval.ms`。
3. 避免业务处理超过 `max.poll.interval.ms`。
4. 减小单次拉取处理耗时。
5. 使用静态成员：`group.instance.id`。
6. 使用 Cooperative Sticky Assignor 减少全量重分配。
7. 避免频繁发布消费者实例。

---

### 4. Kafka 常见分区分配策略有哪些？

**参考答案：**

常见策略：

1. RangeAssignor：按 Topic 分区范围分配，可能不均衡。
2. RoundRobinAssignor：轮询分配，更均衡。
3. StickyAssignor：尽量保持上次分配结果，减少迁移。
4. CooperativeStickyAssignor：增量协作式 Rebalance，减少停顿。

生产中较推荐 Sticky 或 Cooperative Sticky。

---

## 六、可靠性、高可用与一致性

### 1. Kafka 副本机制是什么？

**参考答案：**

每个 Partition 可以有多个副本。副本分为 Leader 和 Follower。

Leader 处理读写请求，Follower 从 Leader 拉取数据同步。

当 Leader 所在 Broker 故障时，Kafka 会从符合条件的 Follower 中选举新的 Leader。

---

### 2. ISR 是什么？

**参考答案：**

ISR 是 In-Sync Replicas，表示与 Leader 保持同步的副本集合。

Leader 一定在 ISR 中。Follower 如果长时间落后，会被移出 ISR；追上后可重新加入。

`acks=all` 时，Leader 通常需要等待 ISR 中副本确认后才返回成功。

---

### 3. AR、ISR、OSR 分别是什么？

**参考答案：**

AR 是 Assigned Replicas，表示分区的所有副本。

ISR 是同步副本集合，表示与 Leader 基本同步的副本。

OSR 是 Out-of-Sync Replicas，表示落后太多、不在 ISR 中的副本。

关系：

```text
AR = ISR + OSR
```

---

### 4. `min.insync.replicas` 有什么作用？

**参考答案：**

`min.insync.replicas` 表示最少同步副本数。

当 Producer 使用 `acks=all` 时，如果 ISR 副本数小于该值，Broker 会拒绝写入。

典型配置：

1. 副本数 `replication.factor=3`。
2. `min.insync.replicas=2`。
3. Producer `acks=all`。

这样可以容忍 1 个副本故障，同时避免只写入单副本导致可靠性下降。

---

### 5. Kafka 如何保证消息不丢失？

**参考答案：**

生产端：

1. `acks=all`。
2. 开启幂等。
3. 发送失败重试。
4. callback 处理异常。

Broker 端：

1. 多副本。
2. `min.insync.replicas >= 2`。
3. 禁用不安全 Leader 选举。

消费端：

1. 业务处理成功后再提交 offset。
2. 手动提交 offset。
3. 失败重试或死信队列。

---

### 6. Kafka 会不会重复消费？

**参考答案：**

会。Kafka 默认更偏向至少一次投递，重复消费是正常需要处理的问题。

重复原因：

1. 消费成功但 offset 提交失败。
2. 消费者处理超时触发 Rebalance。
3. Producer 重试导致重复写入。
4. 消费者宕机后重新消费未提交 offset 的消息。

解决：消费者业务必须幂等。

---

### 7. Kafka 如何保证顺序性？

**参考答案：**

Kafka 只能保证单个 Partition 内消息有序，不能保证 Topic 全局有序。

保证同一业务维度有序的方法：

1. 使用相同 key。
2. 让同一 key 的消息进入同一 Partition。
3. 单个消费者顺序处理该 Partition。
4. 避免并发处理破坏顺序。

如果要求全局顺序，只能使用一个 Partition，但会牺牲吞吐和扩展性。

---

### 8. Kafka 如何实现高可用？

**参考答案：**

机制：

1. Broker 集群部署。
2. Partition 多副本。
3. Leader/Follower 副本。
4. ISR 同步副本集合。
5. Leader 故障自动选举。
6. Controller 负责集群元数据和选举。
7. 消费者组自动 Rebalance。

生产建议 Topic 副本数至少为 3。

---

## 七、事务与 Exactly Once

### 1. Kafka 的 Exactly Once 是什么？

**参考答案：**

Kafka 的 Exactly Once 语义指在 Kafka 内部生产和消费处理链路中，配合幂等生产者和事务机制，可以避免消息重复写入目标 Topic，并保证消费位移和结果写入原子提交。

注意：Kafka 的 Exactly Once 不自动保证外部数据库操作也 Exactly Once。涉及 DB 时仍需业务幂等或事务协调。

---

### 2. Kafka 事务解决什么问题？

**参考答案：**

Kafka 事务主要解决：

1. 多个 Partition 写入的原子性。
2. 消费一个 Topic 后生产到另一个 Topic，并提交消费 offset 的原子性。

典型场景是流处理：

```text
消费 Topic A -> 处理 -> 写入 Topic B -> 提交 A 的 offset
```

这些操作要么一起成功，要么一起失败。

---

### 3. 幂等生产者和事务的区别？

**参考答案：**

幂等生产者解决单个 Producer 会话内、单分区重复发送问题。

事务可以保证跨分区、跨 Topic 的多条消息原子提交，并能把消费 offset 纳入事务。

简单说：

1. 幂等保证“不重复写”。
2. 事务保证“一组操作要么都成功，要么都失败”。

---

### 4. `isolation.level` 有什么作用？

**参考答案：**

消费者参数 `isolation.level` 控制是否读取未提交事务消息。

取值：

1. `read_uncommitted`：可以读到未提交事务消息，默认。
2. `read_committed`：只读取已提交事务消息。

如果使用 Kafka 事务，下游消费者通常设置为 `read_committed`。

---

## 八、性能优化

### 1. Kafka Producer 性能优化有哪些？

**参考答案：**

优化点：

1. 增大 `batch.size`。
2. 设置合适 `linger.ms`。
3. 开启压缩。
4. 增大 `buffer.memory`。
5. 增加分区数。
6. 异步发送。
7. 合理设置 `acks`。
8. 避免每条消息同步等待。

---

### 2. Kafka Consumer 性能优化有哪些？

**参考答案：**

优化点：

1. 增加分区数和消费者数。
2. 调整 `max.poll.records`。
3. 批量处理消息。
4. 优化业务处理耗时。
5. 合理使用线程池。
6. 调整 fetch 参数。
7. 减少频繁提交 offset。
8. 避免频繁 Rebalance。

---

### 3. Broker 性能优化有哪些？

**参考答案：**

优化点：

1. 使用 SSD 或高性能磁盘。
2. 合理规划分区数。
3. 合理设置副本数。
4. 避免单 Broker 分区过多。
5. 给 OS Page Cache 留足内存。
6. 开启合适压缩。
7. 分离数据盘和系统盘。
8. 监控磁盘 IO、网络、请求延迟。

---

### 4. 分区数是不是越多越好？

**参考答案：**

不是。

分区多的好处：

1. 提升并行度。
2. 提高吞吐。
3. 支持更多消费者并行消费。

分区过多的问题：

1. 文件句柄更多。
2. Leader 选举更慢。
3. Controller 压力更大。
4. Rebalance 更慢。
5. 小文件和元数据变多。

分区数要根据吞吐、消费者并发、Broker 数量和运维能力评估。

---

### 5. Kafka 如何选择压缩算法？

**参考答案：**

常见压缩：

1. gzip：压缩率高，CPU 消耗较高。
2. snappy：速度快，压缩率一般。
3. lz4：速度快，综合表现好。
4. zstd：压缩率和性能都较好，新版本常用。

选择建议：

1. 追求吞吐和低 CPU：lz4、snappy。
2. 追求压缩率：zstd、gzip。
3. 生产中通过压测选择。

---

## 九、运维与生产问题

### 1. Kafka 消费积压如何排查？

**参考答案：**

排查方向：

1. 查看 consumer lag(消费堆积数量)。
2. 看消费者是否存活。
3. 看是否频繁 Rebalance。
4. 看业务处理是否慢。
5. 看单次 poll 数量是否太小。
6. 看分区数是否不足。
7. 看下游数据库或接口是否瓶颈。
8. 看是否有异常消息阻塞。

解决：

1. 扩容消费者。
2. 增加分区。
3. 批量处理。
4. 优化业务耗时。
5. 临时跳过或隔离异常消息。

---

### 2. Kafka 消息丢失如何排查？

**参考答案：**

从三端排查：

生产端：

1. 是否忽略发送异常。
2. acks 是否为 0 或 1。
3. callback 是否处理失败。

Broker 端：

1. 副本数是否太少。
2. ISR 是否不足。
3. 是否开启不安全 Leader 选举。

消费端：

1. 是否自动提交 offset。
2. 是否处理失败后仍提交。
3. 是否异常吞掉。

---

### 3. Kafka 重复消费如何处理？

**参考答案：**

重复消费无法完全避免，核心是业务幂等。

方案：

1. 数据库唯一键。
2. 业务流水号去重。
3. Redis setnx。
4. 消息处理表。
5. 状态机判断。
6. 幂等接口。

例如订单支付消息，可以用支付流水号作为唯一键，重复消息不会重复入账。

---

### 4. Kafka 如何处理异常消息？

**参考答案：**

常见方案：

1. 重试一定次数。
2. 失败后写入死信队列。
3. 记录失败原因和原始消息。
4. 告警人工处理。
5. 支持后台重新投递。

不要让一条异常消息长期阻塞整个分区消费。

---

### 5. Kafka 常用监控指标有哪些？

**参考答案：**

核心指标：

1. Broker 存活状态。
2. Under Replicated Partitions。
3. Offline Partitions。
4. ISR 变化。
5. Producer 请求延迟。
6. Consumer Lag。
7. 消息写入 TPS。
8. 消息读取 TPS。
9. 磁盘使用率。
10. 网络 IO。
11. 请求队列大小。
12. GC 和 JVM 内存。

Consumer Lag 是消费侧最常看的指标。

---

### 6. Kafka 如何扩容 Topic 分区？

**参考答案：**

可以增加 Topic 分区数，但不能减少分区数。

注意：

1. 分区增加后，key 到分区的 hash 结果可能变化。
2. 可能影响同一 key 的顺序性。
3. 消费者组会触发 Rebalance。
4. 新分区没有历史数据。

如果业务强依赖 key 顺序，扩分区要谨慎。

---

### 7. Kafka 数据保留策略有哪些？

**参考答案：**

Kafka 按 Topic 配置数据保留：

1. 按时间：`retention.ms`。
2. 按大小：`retention.bytes`。
3. 按日志压缩：`cleanup.policy=compact`。
4. 删除策略：`cleanup.policy=delete`。

普通消息流常用 delete；状态变更类 key-value 日志可用 compact。

---

### 8. Kafka 的日志压缩 compact 是什么？

**参考答案：**

Log Compaction 会为每个 key 保留最新的一条消息，删除旧版本消息。

适用场景：

1. 用户最新状态。
2. 配置变更。
3. 数据库变更日志。
4. 需要按 key 恢复最新状态的场景。

它不是普通压缩算法，而是一种按 key 清理旧消息的日志保留策略。

---

## 十、场景设计题

### 1. 如何用 Kafka 实现异步下单？

**参考答案：**

流程：

1. 用户请求下单。
2. 订单服务先落库，状态为待处理。
3. 发送订单事件到 Kafka。
4. 库存、优惠券、积分等服务消费事件。
5. 各服务处理成功后更新状态或发送结果事件。
6. 失败时重试或进入补偿流程。

注意：

1. 消息发送和本地事务一致性。
2. 消费者幂等。
3. 失败重试和死信队列。
4. 状态机防重复处理。

---

### 2. 如何保证数据库写入和 Kafka 消息发送一致？

**参考答案：**

常见方案：

1. 本地消息表：业务数据和消息表同库事务提交，再异步投递 Kafka。
2. Outbox Pattern：写业务表和 outbox 表，后台可靠发布。
3. 事务消息或最终一致方案。
4. Binlog 订阅：通过 Canal/Debezium 读取数据库变更并发送 Kafka。

不推荐简单业务双写，因为 DB 成功、Kafka 失败会导致不一致。

---

### 3. 如何设计 Kafka 消费者幂等？

**参考答案：**

方案：

1. 消息中带唯一业务 ID。
2. 处理前检查是否已处理。
3. 数据库唯一索引防重复插入。
4. Redis setnx 防短期重复。
5. 处理完成记录消息 ID。
6. 重复消息直接返回成功。

幂等要根据业务语义设计，不能只依赖 Kafka offset。

---

### 4. 如何保证同一订单消息按顺序处理？

**参考答案：**

做法：

1. 以 orderId 作为消息 key。
2. Producer 根据 key 发送到同一 Partition。
3. Consumer 单线程顺序处理该 Partition。
4. 不要把同一订单消息并发提交到多个线程乱序处理。
5. 如果使用线程池，可按 orderId 分发到同一执行队列。

Kafka 只能保证 Partition 内有序。

---

### 5. Kafka 消费积压严重，如何快速恢复？

**参考答案：**

短期处理：

1. 临时扩容消费者实例。
2. 如果分区不足，先评估能否增加分区。
3. 批量消费和批量写库。
4. 暂停非核心逻辑。
5. 跳过或隔离异常消息。
6. 提高下游处理能力。

长期优化：

1. 优化业务耗时。
2. 拆分 Topic。
3. 合理规划分区。
4. 建立 Lag 告警。
5. 增加限流和削峰策略。

---

## 十一、必要补充题

### 1. Kafka 和 RabbitMQ 如何选型？

**参考答案：**

Kafka 适合高吞吐、日志流、事件流、可回放、大数据实时处理。

RabbitMQ 适合复杂路由、低延迟任务队列、灵活交换机模型、传统业务消息。

简单选择：

1. 日志、埋点、实时计算：Kafka。
2. 业务命令、复杂路由、延迟队列：RabbitMQ 更常见。
3. 高吞吐事件流：Kafka。

---

### 2. Kafka 和 RocketMQ 如何选型？

**参考答案：**

Kafka 更偏日志流和大数据生态，吞吐高，回放能力强。

RocketMQ 更偏业务消息，支持延迟消息、事务消息、顺序消息等业务 MQ 能力。

选择：

1. 日志采集、实时计算：Kafka。
2. 电商交易、延迟消息、事务消息：RocketMQ 常见。
3. 公司已有生态优先复用。

---

### 3. Kafka 为什么不适合大量小 Topic？

**参考答案：**

大量 Topic 通常意味着大量分区和日志文件。

问题：

1. 元数据膨胀。
2. Controller 压力变大。
3. 文件句柄增多。
4. 分区 Leader 选举变慢。
5. 监控和运维复杂。

建议按业务域合理划分 Topic，不要为每个小事件都创建独立 Topic。

---

### 4. Kafka 消息能否按时间查询？

**参考答案：**

Kafka 不适合像数据库一样任意条件查询消息。

但 Kafka 提供时间索引，可以根据时间查找对应 offset，然后从该 offset 开始消费。

典型 API 是 `offsetsForTimes()`。

---

### 5. Kafka 能否删除某一条消息？

**参考答案：**

Kafka 不支持像数据库一样按 offset 精确删除单条消息。

Kafka 的数据删除主要依赖：

1. Topic 保留时间。
2. Topic 保留大小。
3. Segment 级别删除。
4. Log Compaction。

如果需要删除敏感数据，应从业务设计上避免把敏感明文写入 Kafka，或使用加密、脱敏和较短保留期。

---

### 6. Kafka 消息堆积会不会影响生产者？

**参考答案：**

一般情况下，消费者积压不会直接阻塞生产者，因为 Kafka 按日志追加写入。

但如果积压导致磁盘占满、Broker IO 压力过高、保留策略无法及时清理，就会影响生产者写入。

所以要监控磁盘、Lag 和 Broker 请求延迟。

---

### 7. Kafka 如何做延迟消息？

**参考答案：**

Kafka 原生不擅长复杂延迟消息。

可选方案：

1. 使用多个延迟 Topic，例如 5s、1min、10min。
2. 消费者判断未到时间则转发到后续延迟 Topic。
3. 使用时间轮组件。
4. 使用 RocketMQ、RabbitMQ 等更适合延迟消息的 MQ。

如果业务强依赖延迟消息，不建议硬用 Kafka 实现复杂延迟队列。

---

### 8. Kafka 如何限流？

**参考答案：**

限流方式：

1. Producer 端控制发送速率。
2. Consumer 端控制 poll 和处理速率。
3. Broker quota 限制客户端带宽。
4. 下游慢时暂停消费：`pause()`。
5. 处理恢复后继续消费：`resume()`。
6. 业务层令牌桶或漏桶。

---

### 9. Kafka 消费者线程模型如何设计？

**参考答案：**

常见模型：

1. 一个 Consumer 一个线程，简单可靠，适合顺序消费。
2. Consumer 拉取消息后交给业务线程池，提高处理能力。
3. 每个 Partition 对应一个队列，保证分区内顺序。

注意：KafkaConsumer 本身不是线程安全的，不能多个线程同时调用同一个 Consumer。

---

### 10. Kafka 面试回答的核心思路是什么？

**参考答案：**

建议按“概念 -> 原理 -> 参数 -> 风险 -> 生产方案”回答。

例如问消息不丢失：

1. Producer：acks=all、重试、幂等、callback。
2. Broker：多副本、ISR、min.insync.replicas。
3. Consumer：处理成功后手动提交 offset。
4. 业务：失败重试、死信队列、幂等。

这样回答更完整，也更像真实项目经验。

---

## 十二、背诵版总结

Kafka 是一个高吞吐、分布式、可持久化的流式消息平台，常用于异步解耦、削峰填谷、日志采集、实时计算和事件驱动架构。

Kafka 的核心是 Topic 和 Partition。Topic 是逻辑主题，Partition 是物理分片。Partition 内消息通过 offset 保证有序，Topic 全局不保证有序。Consumer Group 通过分区分配实现并行消费。

Kafka 高性能来自顺序写磁盘、Page Cache、零拷贝、批量发送、批量拉取、压缩和分区并行。

可靠性主要依赖 Producer 的 `acks=all`、重试和幂等，Broker 的多副本、ISR 和 `min.insync.replicas`，Consumer 的手动提交 offset 和业务幂等。

Kafka 通常可以做到消息不轻易丢失，但重复消费很常见，因此消费者必须设计幂等。Kafka 只能保证单分区有序，如果要保证同一业务对象有序，应使用相同 key 发送到同一 Partition。

生产排障重点关注 Consumer Lag、Rebalance、ISR、磁盘、网络、Broker 请求延迟、生产失败和消费者处理耗时。
