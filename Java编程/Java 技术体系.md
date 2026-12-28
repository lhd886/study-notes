下面给出一套面向 **Java 初级开发工程师 → 高级开发工程师 → Java 全栈工程师 → 技术专家 → 系统架构师** 的完整技术体系图谱。

沿用前面 AI Agent 技术体系的表达方式，使用 Markdown 树形结构，方便直接保存到个人知识库中，作为长期学习路线和技术能力查漏补缺的参考。

这套体系以企业级 Java 服务端开发为核心，同时覆盖前端、分布式系统、云原生、系统架构、AI 应用开发等扩展方向，不局限于 Spring Boot 业务开发。

# **一、Java 开发完整技术体系图谱**

## **01. Java 语言基础**

```
Java 语言基础
│
├── 基础语法
│   ├── 基本数据类型
│   ├── 引用数据类型
│   ├── 运算符
│   ├── 流程控制
│   ├── 数组
│   ├── 方法与参数传递
│   └── 自动装箱与拆箱
│
├── 面向对象编程（OOP）
│   ├── 封装
│   ├── 继承
│   ├── 多态
│   ├── 抽象类
│   ├── 接口
│   ├── 内部类
│   ├── 枚举
│   └── Record
│
├── Java 核心机制
│   ├── 泛型（Generics）
│   ├── 反射（Reflection）
│   ├── 注解（Annotation）
│   ├── 异常处理
│   ├── SPI 机制
│   ├── 动态代理
│   ├── Method Handle
│   └── 序列化与反序列化
│
├── 集合框架（Collections）
│   ├── List
│   │   ├── ArrayList
│   │   └── LinkedList
│   ├── Set
│   │   ├── HashSet
│   │   ├── LinkedHashSet
│   │   └── TreeSet
│   ├── Map
│   │   ├── HashMap
│   │   ├── LinkedHashMap
│   │   ├── TreeMap
│   │   └── ConcurrentHashMap
│   ├── Queue / Deque
│   ├── Iterator
│   ├── Comparable / Comparator
│   └── 集合底层数据结构与源码
│
├── IO 与 NIO
│   ├── 字节流与字符流
│   ├── 文件操作
│   ├── 缓冲流
│   ├── BIO
│   ├── NIO
│   ├── AIO
│   ├── Buffer
│   ├── Channel
│   ├── Selector
│   ├── 内存映射文件
│   └── 零拷贝（Zero Copy）
│
├── 函数式编程
│   ├── Lambda 表达式
│   ├── 函数式接口
│   ├── 方法引用
│   ├── Stream API
│   ├── Collector
│   └── Optional
│
├── 常用 API
│   ├── String / StringBuilder
│   ├── BigDecimal
│   ├── Date / LocalDateTime
│   ├── 正则表达式
│   ├── Objects / Arrays / Collections
│   └── UUID
│
└── 现代 Java 特性
    ├── Java 8
    ├── Java 11
    ├── Java 17
    ├── Java 21
    ├── Java 25
    ├── Module System
    ├── Text Blocks
    ├── Sealed Classes
    ├── Pattern Matching
    ├── Virtual Threads
    └── Foreign Function & Memory API
```

## **02. 数据结构与算法**

```
数据结构与算法
│
├── 算法基础
│   ├── 时间复杂度
│   ├── 空间复杂度
│   ├── 递归
│   └── 迭代
│
├── 基础数据结构
│   ├── 数组
│   ├── 链表
│   ├── 栈
│   ├── 队列
│   ├── 哈希表
│   └── 跳表
│
├── 树结构
│   ├── 二叉树
│   ├── 二叉搜索树
│   ├── AVL 树
│   ├── 红黑树
│   ├── B 树
│   ├── B+ 树
│   ├── Trie 树
│   └── 堆（Heap）
│
├── 图结构
│   ├── 有向图与无向图
│   ├── BFS / DFS
│   ├── 最短路径
│   └── 拓扑排序
│
├── 常用算法
│   ├── 排序算法
│   ├── 二分查找
│   ├── 双指针
│   ├── 滑动窗口
│   ├── 分治算法
│   ├── 贪心算法
│   ├── 回溯算法
│   └── 动态规划
│
└── 工程常用算法
    ├── LRU / LFU
    ├── 布隆过滤器
    ├── 一致性哈希
    ├── Snowflake
    ├── 令牌桶
    ├── 漏桶算法
    ├── 滑动窗口限流
    └── 负载均衡算法
```

## **03. 计算机基础**

```
计算机基础
│
├── 操作系统
│   ├── 进程与线程
│   ├── 用户态与内核态
│   ├── CPU 调度
│   ├── 上下文切换
│   ├── 虚拟内存
│   ├── 内存分页
│   ├── 文件系统
│   ├── 系统调用
│   ├── IO 多路复用
│   └── select / poll / epoll
│
├── 计算机网络
│   ├── OSI 七层模型
│   ├── TCP/IP 四层模型
│   ├── TCP / UDP
│   ├── TCP 三次握手与四次挥手
│   ├── 流量控制与拥塞控制
│   ├── DNS
│   ├── HTTP / HTTPS
│   ├── HTTP/1.1 / HTTP/2 / HTTP/3
│   ├── TLS
│   ├── WebSocket
│   ├── SSE
│   └── QUIC
│
├── 计算机组成原理
│   ├── CPU
│   ├── 寄存器
│   ├── CPU Cache
│   ├── 缓存一致性
│   ├── 指令重排序
│   ├── 内存屏障
│   └── 磁盘与存储设备
│
└── Linux
    ├── 常用命令
    ├── 用户与权限
    ├── 文件与目录管理
    ├── 进程管理
    ├── 网络管理
    ├── Shell 编程
    ├── Systemd
    ├── Cron
    └── 系统性能分析
```

## **04. Java 并发编程**

```
Java 并发编程（JUC）
│
├── 线程基础
│   ├── Thread
│   ├── Runnable
│   ├── Callable
│   ├── 线程生命周期
│   ├── 线程中断
│   ├── 守护线程
│   └── 线程上下文切换
│
├── Java 内存模型（JMM）
│   ├── 原子性
│   ├── 可见性
│   ├── 有序性
│   ├── Happens-before
│   ├── 指令重排序
│   └── 内存屏障
│
├── 锁与同步机制
│   ├── synchronized
│   ├── volatile
│   ├── CAS
│   ├── AQS
│   ├── ReentrantLock
│   ├── ReentrantReadWriteLock
│   ├── StampedLock
│   ├── LockSupport
│   ├── Condition
│   ├── 公平锁与非公平锁
│   └── 乐观锁与悲观锁
│
├── 原子类
│   ├── AtomicInteger
│   ├── AtomicLong
│   ├── AtomicReference
│   ├── AtomicStampedReference
│   └── LongAdder
│
├── 并发容器
│   ├── ConcurrentHashMap
│   ├── CopyOnWriteArrayList
│   ├── ConcurrentLinkedQueue
│   └── BlockingQueue
│
├── 并发工具类
│   ├── CountDownLatch
│   ├── CyclicBarrier
│   ├── Semaphore
│   ├── Phaser
│   └── Exchanger
│
├── 线程池
│   ├── Executor
│   ├── ExecutorService
│   ├── ThreadPoolExecutor
│   ├── ScheduledThreadPoolExecutor
│   ├── ForkJoinPool
│   ├── 拒绝策略
│   ├── 线程池参数设计
│   └── 动态线程池
│
├── 异步编程
│   ├── Future
│   ├── CompletableFuture
│   ├── CompletionService
│   ├── Reactive Streams
│   ├── Project Reactor
│   └── RxJava
│
├── 现代并发模型
│   ├── Virtual Threads（虚拟线程）
│   ├── Structured Concurrency（结构化并发）
│   └── Scoped Values
│
└── 并发问题排查
    ├── 死锁
    ├── 活锁
    ├── 线程饥饿
    ├── 竞态条件
    ├── ABA 问题
    ├── ThreadLocal 内存泄漏
    └── 线程池耗尽
```

## **05. JVM 与 Java 底层原理**

```
JVM 技术体系
│
├── JVM 基础
│   ├── JVM / JRE / JDK
│   ├── Class 文件结构
│   ├── Java 字节码
│   ├── 字节码指令
│   └── JVM 执行引擎
│
├── 类加载机制
│   ├── ClassLoader
│   ├── 双亲委派模型
│   ├── 加载
│   ├── 验证
│   ├── 准备
│   ├── 解析
│   └── 初始化
│
├── JVM 运行时数据区
│   ├── 程序计数器
│   ├── Java 虚拟机栈
│   ├── 本地方法栈
│   ├── 堆
│   ├── 方法区 / 元空间实现
│   └── 直接内存（堆外内存）
│
├── 对象与内存分配
│   ├── 对象创建过程
│   ├── 对象内存布局
│   ├── 对象头
│   ├── TLAB
│   ├── 逃逸分析
│   └── 标量替换
│
├── 垃圾回收（GC）
│   ├── 可达性分析
│   ├── GC Roots
│   ├── 标记清除
│   ├── 标记整理
│   ├── 复制算法
│   ├── 分代收集
│   ├── Serial GC
│   ├── Parallel GC
│   ├── G1 GC
│   ├── ZGC
│   └── Shenandoah GC
│
├── JVM 编译优化
│   ├── JIT
│   ├── C1 / C2
│   ├── 方法内联
│   ├── 锁消除
│   ├── 锁粗化
│   └── AOT
│
├── 字节码增强
│   ├── ASM
│   ├── Javassist
│   ├── Byte Buddy
│   ├── Java Agent
│   └── Instrumentation
│
└── JVM 性能调优
    ├── JVM 参数
    ├── GC 日志分析
    ├── Heap Dump
    ├── Thread Dump
    ├── OOM 排查
    ├── 内存泄漏分析
    ├── jps / jstack / jmap / jstat
    ├── jcmd
    ├── JFR / JMC
    ├── Arthas
    ├── MAT
    └── Async-profiler
```

## **06. 软件设计与代码质量**

```
软件设计与代码质量
│
├── 软件设计原则
│   ├── SOLID
│   ├── DRY
│   ├── KISS
│   ├── YAGNI
│   ├── 高内聚低耦合
│   └── 组合优于继承
│
├── 创建型设计模式
│   ├── 单例模式
│   ├── 工厂方法模式
│   ├── 抽象工厂模式
│   ├── 建造者模式
│   └── 原型模式
│
├── 结构型设计模式
│   ├── 代理模式
│   ├── 适配器模式
│   ├── 装饰器模式
│   ├── 桥接模式
│   ├── 外观模式
│   ├── 组合模式
│   └── 享元模式
│
├── 行为型设计模式
│   ├── 策略模式
│   ├── 模板方法模式
│   ├── 责任链模式
│   ├── 观察者模式
│   ├── 状态模式
│   ├── 命令模式
│   ├── 迭代器模式
│   ├── 中介者模式
│   ├── 备忘录模式
│   ├── 访问者模式
│   └── 解释器模式
│
├── 企业级设计模式
│   ├── Repository
│   ├── DTO / DAO
│   ├── Unit of Work
│   ├── Specification
│   ├── Domain Event
│   └── Pipeline
│
├── 代码质量
│   ├── Clean Code
│   ├── 代码规范
│   ├── 代码重构
│   ├── Code Review
│   ├── 防御式编程
│   └── 技术债务管理
│
└── 代码质量工具
    ├── SonarQube
    ├── Checkstyle
    ├── SpotBugs
    ├── PMD
    └── JaCoCo
```

## **07. Java Web 与 Spring 生态**

```
Java Web 与 Spring 生态
│
├── Java Web 基础
│   ├── Servlet
│   ├── Filter
│   ├── Listener
│   ├── Cookie / Session
│   ├── RESTful API
│   ├── HTTP 请求与响应
│   ├── JSON 序列化
│   └── Jakarta EE
│
├── Web 容器
│   ├── Tomcat
│   ├── Jetty
│   ├── Undertow
│   └── Netty
│
├── Spring Framework
│   ├── IoC
│   ├── DI
│   ├── AOP
│   ├── Bean 生命周期
│   ├── BeanFactory
│   ├── ApplicationContext
│   ├── BeanPostProcessor
│   ├── FactoryBean
│   ├── Spring Event
│   ├── 循环依赖
│   ├── 事务管理
│   └── Spring 扩展机制
│
├── Spring MVC
│   ├── DispatcherServlet
│   ├── HandlerMapping
│   ├── HandlerAdapter
│   ├── Interceptor
│   ├── 参数解析
│   ├── 数据绑定
│   ├── 全局异常处理
│   └── 请求响应转换
│
├── Spring Boot
│   ├── 自动配置原理
│   ├── Starter 机制
│   ├── 自定义 Starter
│   ├── 配置文件与 Profile
│   ├── 配置属性绑定
│   ├── Spring Boot Actuator
│   ├── 内嵌 Web 容器
│   ├── 启动流程
│   └── AOT 与 Native Image
│
├── Spring Security
│   ├── 认证（Authentication）
│   ├── 授权（Authorization）
│   ├── SecurityFilterChain
│   ├── RBAC / ABAC
│   ├── JWT
│   ├── OAuth 2.0
│   ├── OpenID Connect
│   └── SSO 单点登录
│
├── Spring 扩展生态
│   ├── Spring Data
│   ├── Spring Batch
│   ├── Spring Integration
│   ├── Spring WebFlux
│   ├── Spring Session
│   ├── Spring AMQP
│   ├── Spring Kafka
│   ├── Spring Retry
│   ├── Spring Modulith
│   └── Spring AI
│
└── 其他 Java 框架
    ├── Quarkus
    ├── Micronaut
    ├── Vert.x
    ├── Javalin
    └── Helidon
```

## **08. 关系型数据库与数据访问**

```
关系型数据库
│
├── SQL 基础
│   ├── DDL
│   ├── DML
│   ├── DQL
│   ├── DCL
│   ├── TCL
│   ├── JOIN
│   ├── 子查询
│   ├── CTE
│   ├── 窗口函数
│   └── 存储过程与触发器
│
├── 数据库产品
│   ├── MySQL
│   ├── PostgreSQL
│   ├── Oracle
│   ├── SQL Server
│   ├── MariaDB
│   └── SQLite
│
├── MySQL 底层原理
│   ├── InnoDB
│   ├── B+ Tree
│   ├── 聚簇索引
│   ├── 二级索引
│   ├── 联合索引
│   ├── 覆盖索引
│   ├── 索引下推
│   ├── Buffer Pool
│   ├── Redo Log
│   ├── Undo Log
│   ├── Binlog
│   └── Doublewrite Buffer
│
├── 事务与锁
│   ├── ACID
│   ├── 事务隔离级别
│   ├── MVCC
│   ├── Read View
│   ├── 行锁
│   ├── 表锁
│   ├── 间隙锁
│   ├── 临键锁
│   └── 数据库死锁
│
├── 数据库设计
│   ├── ER 模型
│   ├── 数据库范式
│   ├── 反范式设计
│   ├── 主键设计
│   ├── 索引设计
│   ├── 数据字典
│   └── 数据生命周期管理
│
├── SQL 性能优化
│   ├── EXPLAIN
│   ├── 执行计划
│   ├── 慢查询日志
│   ├── 索引优化
│   ├── 深分页优化
│   ├── 批量写入优化
│   └── SQL 执行成本分析
│
├── Java 数据访问
│   ├── JDBC
│   ├── MyBatis
│   ├── MyBatis-Plus
│   ├── JPA
│   ├── Hibernate
│   ├── Spring Data JPA
│   ├── jOOQ
│   └── QueryDSL
│
├── 数据库连接池
│   ├── HikariCP
│   ├── Druid
│   └── 连接池调优
│
├── 数据库版本管理
│   ├── Flyway
│   ├── Liquibase
│   └── Schema Migration
│
└── 数据库高可用
    ├── 主从复制
    ├── 读写分离
    ├── 分库分表
    ├── ShardingSphere
    ├── 数据备份与恢复
    ├── CDC 数据同步
    ├── Debezium
    └── 数据迁移
```

## **09. 缓存与 NoSQL**

```
缓存与 NoSQL
│
├── 缓存基础
│   ├── 本地缓存
│   ├── 分布式缓存
│   ├── 多级缓存
│   ├── Cache Aside
│   ├── Read Through
│   ├── Write Through
│   └── Write Behind
│
├── 本地缓存
│   ├── Caffeine
│   ├── Guava Cache
│   └── Ehcache
│
├── Redis
│   ├── String
│   ├── Hash
│   ├── List
│   ├── Set
│   ├── ZSet
│   ├── Bitmap
│   ├── HyperLogLog
│   ├── GEO
│   ├── Stream
│   ├── Lua Script
│   ├── Pipeline
│   ├── Redis Transaction
│   ├── RDB / AOF
│   ├── 过期策略
│   ├── 内存淘汰策略
│   ├── 主从复制
│   ├── Sentinel
│   └── Redis Cluster
│
├── Java Redis 客户端
│   ├── Jedis
│   ├── Lettuce
│   ├── Redisson
│   └── Spring Data Redis
│
├── 缓存问题
│   ├── 缓存穿透
│   ├── 缓存击穿
│   ├── 缓存雪崩
│   ├── 缓存一致性
│   ├── 热 Key
│   ├── 大 Key
│   └── 缓存预热
│
└── 其他 NoSQL 数据库
    ├── MongoDB
    ├── Cassandra
    ├── HBase
    ├── Neo4j
    ├── RocksDB
    └── Valkey
```

## **10. 消息队列与事件驱动**

```
消息队列与事件驱动
│
├── 消息队列基础
│   ├── 异步解耦
│   ├── 流量削峰
│   ├── 发布订阅
│   ├── 点对点消息
│   ├── Producer / Consumer
│   └── Broker
│
├── 消息中间件
│   ├── RocketMQ
│   ├── Kafka
│   ├── RabbitMQ
│   ├── Pulsar
│   ├── ActiveMQ
│   └── Redis Stream
│
├── 消息可靠性
│   ├── 消息确认
│   ├── 消息持久化
│   ├── 消息重试
│   ├── 死信队列
│   ├── 消息幂等
│   ├── 消息去重
│   ├── 消息顺序性
│   ├── 延迟消息
│   ├── 事务消息
│   └── 消息积压处理
│
├── 消息投递语义
│   ├── At-most-once
│   ├── At-least-once
│   └── Exactly-once（特定边界与条件下）
│
└── 事件驱动架构（EDA）
    ├── Domain Event
    ├── Event Bus
    ├── Event Sourcing
    ├── Transactional Outbox
    ├── Inbox Pattern
    ├── CDC
    └── Event Replay
```

## **11. 网络编程与通信协议**

```
网络编程与通信协议
│
├── Java 网络编程
│   ├── Socket
│   ├── ServerSocket
│   ├── TCP / UDP 编程
│   ├── Java NIO
│   └── Java HttpClient
│
├── Netty
│   ├── Reactor 线程模型
│   ├── EventLoop
│   ├── Channel
│   ├── ChannelPipeline
│   ├── ChannelHandler
│   ├── ByteBuf
│   ├── 编解码器
│   ├── 粘包与拆包
│   ├── 心跳检测
│   └── 内存池
│
├── HTTP 客户端
│   ├── OkHttp
│   ├── Apache HttpClient
│   ├── RestClient
│   ├── WebClient
│   └── OpenFeign
│
├── RPC 框架
│   ├── Dubbo
│   ├── gRPC
│   ├── Thrift
│   └── 自定义 RPC
│
├── 序列化协议
│   ├── JSON
│   ├── XML
│   ├── Protobuf
│   ├── Avro
│   ├── Kryo
│   └── MessagePack
│
└── 实时通信
    ├── WebSocket
    ├── SSE
    ├── MQTT
    ├── AMQP
    ├── STOMP
    └── RSocket
```

## **12. 微服务架构**

```
微服务架构
│
├── 微服务基础
│   ├── 服务拆分
│   ├── 服务边界
│   ├── 服务自治
│   ├── 服务通信
│   ├── 服务治理
│   └── 服务生命周期管理
│
├── Spring Cloud
│   ├── Spring Cloud Gateway
│   ├── Spring Cloud LoadBalancer
│   ├── OpenFeign
│   ├── Spring Cloud Config
│   ├── Spring Cloud Stream
│   ├── Spring Cloud Bus
│   └── Spring Cloud CircuitBreaker
│
├── Spring Cloud Alibaba
│   ├── Nacos
│   ├── Sentinel
│   └── Seata
│
├── 注册与配置中心
│   ├── Nacos
│   ├── Consul
│   ├── Eureka
│   ├── ZooKeeper
│   └── Apollo
│
├── API 网关
│   ├── Spring Cloud Gateway
│   ├── Nginx
│   ├── Kong
│   ├── APISIX
│   └── Envoy
│
├── 服务容错
│   ├── 限流
│   ├── 熔断
│   ├── 降级
│   ├── 超时控制
│   ├── 重试与退避
│   ├── 舱壁隔离
│   ├── Sentinel
│   └── Resilience4j
│
├── 服务治理
│   ├── 负载均衡
│   ├── 灰度发布
│   ├── 服务路由
│   ├── 流量染色
│   ├── API 版本管理
│   └── 服务依赖管理
│
└── Service Mesh
    ├── Sidecar
    ├── Istio
    ├── Envoy
    ├── Linkerd
    └── 服务间流量治理
```

## **13. 分布式系统**

```
分布式系统
│
├── 分布式理论
│   ├── CAP
│   ├── BASE
│   ├── PACELC
│   ├── FLP 不可能性
│   ├── 一致性模型
│   └── 分布式故障模型
│
├── 分布式一致性
│   ├── Paxos
│   ├── Raft
│   ├── Zab
│   ├── Quorum
│   ├── Leader Election
│   └── Replication
│
├── 分布式事务
│   ├── 2PC
│   ├── 3PC
│   ├── XA
│   ├── TCC
│   ├── Saga
│   ├── 本地消息表
│   ├── 事务消息
│   └── Seata
│
├── 分布式锁
│   ├── Redis 分布式锁
│   ├── Redisson
│   ├── ZooKeeper 分布式锁
│   ├── Etcd Lease
│   ├── 锁续期
│   └── Fencing Token
│
├── 分布式 ID
│   ├── UUID
│   ├── Snowflake
│   ├── 数据库号段
│   ├── Leaf
│   └── 时间回拨处理
│
├── 分布式任务
│   ├── Quartz Cluster
│   ├── XXL-JOB
│   ├── ElasticJob
│   ├── PowerJob
│   └── 分布式任务协调
│
├── 分布式时间
│   ├── NTP
│   ├── 时钟漂移
│   ├── Lamport Clock
│   └── Vector Clock
│
└── 分布式系统设计
    ├── 幂等性
    ├── 最终一致性
    ├── 数据分片
    ├── 数据复制
    ├── 脑裂处理
    ├── 故障转移
    ├── 分布式协调
    └── 容错与恢复
```

## **14. 任务调度与工作流引擎**

```
任务调度与工作流
│
├── 单机任务调度
│   ├── Timer
│   ├── ScheduledExecutorService
│   ├── Spring Task
│   ├── Quartz
│   └── Cron Expression
│
├── 分布式任务调度
│   ├── XXL-JOB
│   ├── PowerJob
│   ├── ElasticJob
│   ├── 任务分片
│   ├── 任务路由
│   └── 执行器管理
│
├── 调度系统设计
│   ├── 任务注册
│   ├── 任务生命周期
│   ├── 任务依赖
│   ├── DAG 调度
│   ├── Misfire 策略
│   ├── 失败重试
│   ├── 任务补偿
│   ├── 执行日志
│   └── 任务告警
│
├── 业务流程引擎
│   ├── BPMN
│   ├── Flowable
│   ├── Activiti
│   └── Camunda
│
├── 持久化工作流
│   ├── Temporal
│   ├── Conductor
│   ├── Durable Execution
│   └── Checkpoint / Replay
│
└── 规则引擎与状态机
    ├── Drools
    ├── LiteFlow
    ├── AviatorScript
    ├── Spring Statemachine
    └── 有限状态机（FSM）
```

## **15. 搜索引擎与数据处理**

```
搜索引擎与数据处理
│
├── 全文搜索
│   ├── Lucene
│   ├── Elasticsearch
│   ├── OpenSearch
│   ├── 倒排索引
│   ├── 分词器
│   ├── BM25
│   ├── Mapping
│   ├── Query DSL
│   ├── Aggregation
│   ├── Shard / Replica
│   └── 搜索性能优化
│
├── 数据同步
│   ├── Canal
│   ├── Debezium
│   ├── DataX
│   ├── SeaTunnel
│   └── Kafka Connect
│
├── 大数据处理
│   ├── Hadoop
│   ├── HDFS
│   ├── Spark
│   ├── Flink
│   ├── Hive
│   └── Trino
│
├── OLAP 数据库
│   ├── ClickHouse
│   ├── Apache Doris
│   ├── StarRocks
│   └── Apache Druid
│
├── 时序数据库
│   ├── InfluxDB
│   ├── TimescaleDB
│   └── TDengine
│
└── 数据工程
    ├── ETL / ELT
    ├── 数据仓库
    ├── 数据湖
    ├── 湖仓一体
    ├── 批处理
    ├── 流处理
    ├── 数据质量
    └── 数据治理
```

## **16. 文件系统与对象存储**

```
文件系统与对象存储
│
├── 文件操作
│   ├── 文件上传与下载
│   ├── 分片上传
│   ├── 断点续传
│   ├── 文件秒传
│   ├── 大文件流式处理
│   ├── 文件压缩与解压
│   └── 文件校验
│
├── 存储系统
│   ├── 本地文件系统
│   ├── NAS
│   ├── NFS
│   ├── SMB
│   ├── MinIO
│   ├── Amazon S3
│   ├── 阿里云 OSS
│   ├── Ceph
│   └── HDFS
│
├── 文档处理
│   ├── Apache POI
│   ├── Apache Tika
│   ├── PDFBox
│   ├── iText
│   ├── JasperReports
│   └── LibreOffice 文档转换
│
└── 文件服务设计
    ├── 文件元数据管理
    ├── 文件版本管理
    ├── 文件去重
    ├── 文件权限控制
    ├── 预签名 URL
    ├── 文件生命周期
    └── CDN 加速
```

## **17. 系统安全**

```
系统安全
│
├── 安全基础
│   ├── 对称加密
│   ├── 非对称加密
│   ├── AES
│   ├── RSA / ECC
│   ├── SHA-256
│   ├── HMAC
│   ├── 数字签名
│   └── 数字证书
│
├── 身份认证
│   ├── Session
│   ├── Token
│   ├── JWT
│   ├── OAuth 2.0
│   ├── OpenID Connect
│   ├── SAML
│   ├── LDAP
│   ├── SSO
│   └── MFA
│
├── 权限管理
│   ├── RBAC
│   ├── ABAC
│   ├── ACL
│   ├── 菜单权限
│   ├── 接口权限
│   ├── 数据权限
│   └── 多租户隔离
│
├── Web 安全
│   ├── SQL Injection
│   ├── XSS
│   ├── CSRF
│   ├── SSRF
│   ├── CORS 安全配置
│   ├── 反序列化漏洞
│   ├── 文件上传漏洞
│   ├── 路径遍历
│   └── 越权访问
│
├── API 安全
│   ├── 请求签名
│   ├── 防重放攻击
│   ├── Timestamp / Nonce
│   ├── API Key
│   ├── 限流与防刷
│   └── 接口访问控制
│
├── 数据安全
│   ├── 数据脱敏
│   ├── 字段加密
│   ├── 密钥管理
│   ├── 敏感数据保护
│   └── 操作审计
│
└── 安全工程化
    ├── OWASP Top 10
    ├── SAST / DAST
    ├── SCA
    ├── SBOM
    ├── CVE 漏洞管理
    ├── Vault
    └── 软件供应链安全
```

## **18. 软件测试体系**

```
软件测试体系
│
├── 测试基础
│   ├── 单元测试
│   ├── 集成测试
│   ├── 系统测试
│   ├── 回归测试
│   ├── 契约测试
│   └── 端到端测试
│
├── Java 测试框架
│   ├── JUnit 5
│   ├── TestNG
│   ├── Mockito
│   ├── AssertJ
│   ├── Spring Boot Test
│   ├── Testcontainers
│   ├── WireMock
│   └── REST Assured
│
├── 性能测试
│   ├── JMeter
│   ├── Gatling
│   ├── k6
│   ├── JMH
│   ├── 压力测试
│   ├── 负载测试
│   └── 稳定性测试
│
├── 测试设计
│   ├── 等价类划分
│   ├── 边界值分析
│   ├── Mock / Stub / Fake
│   ├── TDD
│   ├── BDD
│   └── Property-based Testing
│
└── 高级测试
    ├── Chaos Engineering
    ├── 故障注入
    ├── 流量录制与回放
    ├── 自动化回归
    └── 测试覆盖率分析
```

## **19. 可观测性与性能优化**

```
可观测性与性能优化
│
├── 日志体系（Logging）
│   ├── SLF4J
│   ├── Logback
│   ├── Log4j2
│   ├── MDC
│   ├── 结构化日志
│   ├── 日志采集
│   ├── ELK / EFK
│   └── Loki
│
├── 指标监控（Metrics）
│   ├── Micrometer
│   ├── Prometheus
│   ├── Grafana
│   ├── JVM Metrics
│   ├── 系统资源监控
│   └── 业务指标监控
│
├── 链路追踪（Tracing）
│   ├── OpenTelemetry
│   ├── SkyWalking
│   ├── Zipkin
│   ├── Jaeger
│   ├── Trace ID
│   └── Span
│
├── 性能指标
│   ├── QPS / TPS
│   ├── RT
│   ├── P50 / P95 / P99
│   ├── 吞吐量
│   ├── 并发数
│   └── 错误率
│
├── 性能优化
│   ├── JVM 优化
│   ├── SQL 优化
│   ├── 缓存优化
│   ├── IO 优化
│   ├── 网络优化
│   ├── 线程池优化
│   ├── 连接池优化
│   └── 内存分配优化
│
└── 生产故障排查
    ├── CPU 使用率过高
    ├── 内存泄漏
    ├── Full GC 频繁
    ├── 接口响应缓慢
    ├── 数据库连接池耗尽
    ├── 消息队列积压
    ├── 线程阻塞
    ├── 火焰图分析
    └── 故障根因分析（RCA）
```

## **20. 开发工具与工程化**

```
开发工具与工程化
│
├── IDE
│   ├── IntelliJ IDEA
│   ├── Eclipse
│   └── VS Code
│
├── 构建工具
│   ├── Maven
│   ├── Gradle
│   ├── 多模块工程
│   ├── 依赖管理
│   ├── BOM
│   └── Maven Plugin
│
├── 版本控制
│   ├── Git
│   ├── GitHub
│   ├── GitLab
│   ├── Gitee
│   ├── Git Flow
│   ├── Trunk-based Development
│   └── 分支与版本管理
│
├── 制品管理
│   ├── Nexus
│   ├── Artifactory
│   ├── Maven Repository
│   └── Harbor
│
├── API 工程化
│   ├── OpenAPI
│   ├── Swagger
│   ├── Knife4j
│   ├── Postman
│   ├── Apifox
│   └── API 契约管理
│
├── 常用工具库
│   ├── Jackson
│   ├── Gson
│   ├── Lombok
│   ├── MapStruct
│   ├── Guava
│   ├── Hutool
│   └── Apache Commons
│
└── 项目工程规范
    ├── 项目目录结构
    ├── 多环境配置
    ├── 统一异常处理
    ├── 统一响应结构
    ├── 错误码管理
    ├── 参数校验
    ├── 国际化
    ├── SDK 封装
    └── 公共组件开发
```

## **21. DevOps 与自动化运维**

```
DevOps 与自动化运维
│
├── 操作系统与脚本
│   ├── Linux
│   ├── Windows Server
│   ├── Bash
│   ├── PowerShell
│   └── Python 自动化脚本
│
├── Web 服务器与代理
│   ├── Nginx
│   ├── Apache HTTP Server
│   ├── HAProxy
│   ├── 正向代理
│   ├── 反向代理
│   ├── 负载均衡
│   └── TLS 证书管理
│
├── CI/CD
│   ├── Jenkins
│   ├── GitHub Actions
│   ├── GitLab CI
│   ├── 自动化构建
│   ├── 自动化测试
│   ├── 自动化部署
│   └── 自动化回滚
│
├── 自动化运维
│   ├── Ansible
│   ├── SaltStack
│   ├── Terraform
│   ├── OpenTofu
│   └── Packer
│
├── 发布策略
│   ├── 滚动发布
│   ├── 蓝绿发布
│   ├── 金丝雀发布
│   ├── 灰度发布
│   └── Feature Flag
│
└── 运维体系
    ├── 环境管理
    ├── 配置管理
    ├── 制品管理
    ├── CMDB
    ├── 服务巡检
    ├── 自动化备份
    ├── 告警管理
    └── 应急响应
```

## **22. 容器化与云原生**

```
容器化与云原生
│
├── Docker
│   ├── Image
│   ├── Container
│   ├── Dockerfile
│   ├── Docker Compose
│   ├── Docker Network
│   ├── Volume
│   ├── Registry
│   ├── Namespace
│   └── Cgroups
│
├── Kubernetes
│   ├── Pod
│   ├── Deployment
│   ├── StatefulSet
│   ├── DaemonSet
│   ├── Job / CronJob
│   ├── Service
│   ├── Ingress / Gateway API
│   ├── ConfigMap
│   ├── Secret
│   ├── PV / PVC
│   ├── HPA / VPA
│   ├── RBAC
│   ├── Scheduler
│   └── Operator / CRD
│
├── Kubernetes 工程化
│   ├── Helm
│   ├── Kustomize
│   ├── Argo CD
│   ├── Flux
│   ├── GitOps
│   └── Kubernetes Observability
│
├── 云原生技术
│   ├── Service Mesh
│   ├── Serverless
│   ├── FaaS
│   ├── Dapr
│   ├── OpenTelemetry
│   └── Cloud Native Buildpacks
│
├── Java 云原生优化
│   ├── GraalVM
│   ├── Native Image
│   ├── AOT
│   ├── CDS / AppCDS
│   ├── 容器感知 JVM
│   └── 应用启动与内存优化
│
└── 云计算平台
    ├── AWS
    ├── Microsoft Azure
    ├── Google Cloud
    ├── 阿里云
    ├── 腾讯云
    └── 华为云
```

## **23. 系统架构与领域驱动设计**

```
系统架构与领域驱动设计
│
├── 架构基础
│   ├── 单体架构
│   ├── 模块化单体
│   ├── 分层架构
│   ├── SOA
│   ├── 微服务架构
│   ├── 事件驱动架构
│   └── Serverless 架构
│
├── 软件架构模式
│   ├── MVC
│   ├── MVP / MVVM
│   ├── Clean Architecture
│   ├── Hexagonal Architecture
│   ├── Onion Architecture
│   ├── CQRS
│   └── Event Sourcing
│
├── DDD 战略设计
│   ├── Domain
│   ├── Subdomain
│   ├── Bounded Context
│   ├── Ubiquitous Language
│   ├── Context Mapping
│   └── Anti-Corruption Layer
│
├── DDD 战术设计
│   ├── Entity
│   ├── Value Object
│   ├── Aggregate
│   ├── Aggregate Root
│   ├── Repository
│   ├── Domain Service
│   ├── Application Service
│   ├── Domain Event
│   └── Factory
│
├── 架构设计方法
│   ├── 需求分析
│   ├── 领域建模
│   ├── 系统边界划分
│   ├── 技术选型
│   ├── 容量评估
│   ├── 架构权衡
│   ├── 架构演进
│   └── ADR 架构决策记录
│
├── 架构文档
│   ├── UML
│   ├── C4 Model
│   ├── Mermaid
│   ├── PlantUML
│   ├── ER Diagram
│   ├── Sequence Diagram
│   └── Deployment Diagram
│
└── 架构质量属性
    ├── 可维护性
    ├── 可扩展性
    ├── 可测试性
    ├── 可用性
    ├── 可靠性
    ├── 安全性
    ├── 性能
    └── 成本效益
```

## **24. 高并发、高性能与高可用架构**

```
高并发、高性能与高可用架构
│
├── 高并发设计
│   ├── 无状态服务
│   ├── 水平扩展
│   ├── 异步处理
│   ├── 批量处理
│   ├── 请求合并
│   ├── 读写分离
│   ├── 多级缓存
│   └── 热点数据处理
│
├── 流量治理
│   ├── 限流
│   ├── 熔断
│   ├── 降级
│   ├── 排队
│   ├── 削峰填谷
│   ├── 背压（Backpressure）
│   └── 负载均衡
│
├── 高可用设计
│   ├── 集群部署
│   ├── 主备切换
│   ├── 多副本
│   ├── 故障转移
│   ├── 健康检查
│   ├── 故障隔离
│   └── 消除单点故障
│
├── 容灾设计
│   ├── 同城双活
│   ├── 异地多活
│   ├── 两地三中心
│   ├── 数据备份
│   ├── 灾难恢复
│   ├── RPO
│   └── RTO
│
├── 容量规划
│   ├── QPS 估算
│   ├── 存储容量估算
│   ├── 网络带宽估算
│   ├── CPU / 内存估算
│   ├── Little's Law
│   └── 弹性扩缩容
│
└── SRE 可靠性工程
    ├── SLA
    ├── SLO
    ├── SLI
    ├── Error Budget
    ├── MTTR / MTBF
    ├── 混沌工程
    └── 故障复盘
```

## **25. 前端与全栈开发**

```
前端与全栈开发
│
├── 前端基础
│   ├── HTML5
│   ├── CSS3
│   ├── JavaScript
│   ├── TypeScript
│   ├── DOM / BOM
│   ├── Flex / Grid
│   └── 响应式布局
│
├── JavaScript 核心
│   ├── 原型与原型链
│   ├── 闭包
│   ├── Event Loop
│   ├── Promise
│   ├── Async / Await
│   └── ES Module
│
├── 前端框架
│   ├── Vue 3
│   ├── React
│   ├── Angular
│   ├── Nuxt
│   └── Next.js
│
├── Vue 生态
│   ├── Composition API
│   ├── Vue Router
│   ├── Pinia
│   ├── Element Plus
│   └── Naive UI
│
├── React 生态
│   ├── React Hooks
│   ├── React Router
│   ├── Redux Toolkit
│   ├── Zustand
│   ├── TanStack Query
│   └── Ant Design
│
├── 前端工程化
│   ├── Node.js
│   ├── npm / pnpm / yarn
│   ├── Vite
│   ├── Webpack
│   ├── ESLint
│   ├── Prettier
│   └── Monorepo
│
├── 前端高级技术
│   ├── Axios / Fetch
│   ├── ECharts
│   ├── Three.js
│   ├── Canvas / SVG
│   ├── Web Worker
│   ├── PWA
│   ├── 微前端
│   └── 前端性能优化
│
└── 跨平台开发
    ├── Electron
    ├── Tauri
    ├── Flutter
    ├── React Native
    └── Uni-app
```

## **26. AI 与大模型应用开发**

```
AI 与大模型应用开发
│
├── AI 应用基础
│   ├── LLM API
│   ├── Prompt Engineering
│   ├── Token 管理
│   ├── Structured Output
│   ├── Streaming
│   └── Multimodal
│
├── Java AI 框架
│   ├── Spring AI
│   ├── Spring AI Alibaba
│   ├── LangChain4j
│   ├── Semantic Kernel Java
│   └── DJL
│
├── RAG 知识库
│   ├── Document Parsing
│   ├── Chunking
│   ├── Embedding
│   ├── Vector Search
│   ├── Hybrid Search
│   ├── Rerank
│   └── GraphRAG
│
├── 向量数据库
│   ├── Milvus
│   ├── Qdrant
│   ├── Weaviate
│   ├── pgvector
│   ├── Elasticsearch Vector Search
│   └── Redis Vector Search
│
├── AI Agent
│   ├── Function Calling
│   ├── Tool Use
│   ├── ReAct
│   ├── Planning
│   ├── Reflection
│   ├── Agent Loop
│   ├── Agent Harness
│   ├── Context Engineering
│   ├── Memory System
│   ├── MCP
│   ├── Agent Skills
│   ├── A2A
│   └── Multi-Agent
│
├── AI 工程化
│   ├── Model Gateway
│   ├── 模型路由
│   ├── 模型降级
│   ├── Prompt 版本管理
│   ├── Agent 安全
│   ├── Agent 评估
│   └── Token 与成本监控
│
└── Python AI 生态扩展
    ├── Python
    ├── FastAPI
    ├── Pydantic
    ├── LangChain
    ├── LangGraph
    ├── PyTorch
    └── 模型推理服务
```

## **27. 企业级业务系统设计**

```
企业级业务系统设计
│
├── 通用基础能力
│   ├── 用户管理
│   ├── 组织架构
│   ├── 角色权限
│   ├── 数据字典
│   ├── 参数配置
│   ├── 操作日志
│   ├── 消息通知
│   └── 文件管理
│
├── 企业应用架构
│   ├── SaaS
│   ├── 多租户
│   ├── PaaS
│   ├── 私有化部署
│   ├── 插件化架构
│   ├── 模块化架构
│   └── 低代码平台
│
├── 通用业务设计
│   ├── 审批流程
│   ├── 业务状态机
│   ├── 编码生成规则
│   ├── 动态表单
│   ├── 动态报表
│   ├── 数据导入导出
│   ├── 数据版本管理
│   └── 历史记录追溯
│
├── 电商与交易系统
│   ├── 商品系统
│   ├── 订单系统
│   ├── 库存系统
│   ├── 支付系统
│   ├── 优惠券系统
│   ├── 秒杀系统
│   └── 对账与补偿
│
├── 制造业与工业软件
│   ├── ERP
│   ├── MES
│   ├── WMS
│   ├── PLM
│   ├── APS
│   ├── SCADA
│   ├── 工业物联网（IIoT）
│   ├── OPC UA
│   ├── Modbus
│   ├── 设备数据采集
│   └── 生产任务调度
│
└── 基础平台系统
    ├── 统一认证平台
    ├── API 开放平台
    ├── 消息通知平台
    ├── 任务调度平台
    ├── 文件存储平台
    ├── 自动化部署平台
    ├── 数据集成平台
    ├── 监控告警平台
    └── AI Agent 管理平台
```

## **28. Java 高级扩展与技术研究**

```
Java 高级扩展与技术研究
│
├── 框架源码研究
│   ├── JDK
│   ├── Spring Framework
│   ├── Spring Boot
│   ├── MyBatis
│   ├── Netty
│   ├── Dubbo
│   ├── RocketMQ
│   └── Quartz
│
├── 框架与中间件开发
│   ├── 自定义 IoC 容器
│   ├── 自定义 ORM 框架
│   ├── 自定义 RPC 框架
│   ├── 自定义 Web 框架
│   ├── 自定义任务调度框架
│   ├── 自定义消息队列
│   └── 自定义缓存框架
│
├── Java 插件化技术
│   ├── ClassLoader 隔离
│   ├── Java SPI
│   ├── ServiceLoader
│   ├── PF4J
│   ├── OSGi
│   ├── 插件生命周期
│   └── 插件热加载
│
├── Java 与原生程序交互
│   ├── JNI
│   ├── JNA
│   ├── FFM API
│   ├── ProcessBuilder
│   └── GraalVM Polyglot
│
├── 动态语言与脚本
│   ├── Groovy
│   ├── Kotlin
│   ├── Scala
│   ├── JavaScript Engine
│   └── 动态表达式引擎
│
└── 技术专家能力
    ├── 技术预研
    ├── 技术选型
    ├── POC 验证
    ├── 源码分析
    ├── 技术规范制定
    ├── 公共组件沉淀
    ├── 技术平台建设
    └── 开源项目贡献
```

# **二、Java 企业级系统架构分层**

前面的 28 个模块属于**技术知识体系**，下面则是从实际系统建设角度进行的架构分层。两者的组织方式不同。

## **1. 整体架构图**

\#chatgpt-mermaid-_r_qk_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_qk_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_qk_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_qk_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-_r_qk_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-_r_qk_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_qk_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_qk_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_qk_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_qk_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_qk_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_qk_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_qk_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_qk_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-_r_qk_ p{margin:0;}#chatgpt-mermaid-_r_qk_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_qk_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_qk_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_qk_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_qk_ .label text,#chatgpt-mermaid-_r_qk_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_qk_ .node rect,#chatgpt-mermaid-_r_qk_ .node circle,#chatgpt-mermaid-_r_qk_ .node ellipse,#chatgpt-mermaid-_r_qk_ .node polygon,#chatgpt-mermaid-_r_qk_ .node path{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-_r_qk_ .rough-node .label text,#chatgpt-mermaid-_r_qk_ .node .label text,#chatgpt-mermaid-_r_qk_ .image-shape .label,#chatgpt-mermaid-_r_qk_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_qk_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_qk_ .rough-node .label,#chatgpt-mermaid-_r_qk_ .node .label,#chatgpt-mermaid-_r_qk_ .image-shape .label,#chatgpt-mermaid-_r_qk_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_qk_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_qk_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_qk_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-_r_qk_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-_r_qk_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-_r_qk_ .edgeLabel{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_qk_ .edgeLabel p{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-_r_qk_ .edgeLabel rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_qk_ .labelBkg{background-color:rgba(0, 0, 0, 0.5);}#chatgpt-mermaid-_r_qk_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-_r_qk_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_qk_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_qk_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_qk_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_qk_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_qk_ .icon-shape,#chatgpt-mermaid-_r_qk_ .image-shape{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_qk_ .icon-shape p,#chatgpt-mermaid-_r_qk_ .image-shape p{background-color:rgb(0, 0, 0);padding:2px;}#chatgpt-mermaid-_r_qk_ .icon-shape .label rect,#chatgpt-mermaid-_r_qk_ .image-shape .label rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_qk_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_qk_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_qk_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-_r_qk_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_qk_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_qk_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_qk_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_qk_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_qk_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_qk_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_qk_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_qk_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-_r_qk_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_qk_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_qk_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_qk_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_qk_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_qk_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_qk_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_qk_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_qk_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_qk_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_qk_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_qk_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-_r_qk_ .node rect,#chatgpt-mermaid-_r_qk_ .node circle,#chatgpt-mermaid-_r_qk_ .node ellipse,#chatgpt-mermaid-_r_qk_ .node polygon,#chatgpt-mermaid-_r_qk_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_qk_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_qk_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2,2;}#chatgpt-mermaid-_r_qk_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_qk_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_qk_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}客户端层Web / App / Desktop /Open API流量接入层CDN / WAF / Nginx / APIGateway应用服务层Spring Boot / Spring MVC /WebFlux业务领域层Service / DDD / DomainModel基础能力层RPC / MQ / Workflow /Scheduler数据访问层MyBatis / JPA / JDBC数据存储层MySQL / Redis / ES / MinIO运行环境层JVM / JDK / Linux / Docker/ K8s计算资源层CPU / Memory / Disk /Network横向支撑体系安全 / 测试 / 监控 / DevOps

## **2. 纯 Markdown 架构分层**

```
Java Enterprise Architecture
│
├── 01. 客户端层（Client Layer）
│   ├── Web
│   ├── Mobile App
│   ├── Desktop
│   └── Third-party System
│
├── 02. 流量接入层（Access Layer）
│   ├── DNS
│   ├── CDN
│   ├── WAF
│   ├── Nginx
│   ├── Load Balancer
│   └── API Gateway
│
├── 03. 应用服务层（Application Layer）
│   ├── Controller
│   ├── Application Service
│   ├── DTO
│   ├── API
│   ├── 参数校验
│   └── 用例编排
│
├── 04. 业务领域层（Domain Layer）
│   ├── Entity
│   ├── Value Object
│   ├── Aggregate
│   ├── Domain Service
│   ├── Domain Event
│   └── Business Rules
│
├── 05. 基础能力层（Capability Layer）
│   ├── RPC
│   ├── Message Queue
│   ├── Workflow
│   ├── Scheduler
│   ├── Distributed Lock
│   ├── Distributed ID
│   ├── Search Engine
│   └── AI Service
│
├── 06. 数据访问层（Persistence Layer）
│   ├── Repository Implementation
│   ├── DAO / Mapper
│   ├── MyBatis
│   ├── JPA
│   └── JDBC
│
├── 07. 数据存储层（Storage Layer）
│   ├── MySQL / PostgreSQL
│   ├── Redis
│   ├── MongoDB
│   ├── Elasticsearch
│   ├── MinIO
│   └── Vector Database
│
├── 08. 运行环境层（Runtime Layer）
│   ├── JDK
│   ├── JVM
│   ├── Tomcat / Netty
│   ├── Linux / Windows
│   ├── Docker
│   └── Kubernetes
│
├── 09. 计算资源层（Resource Layer）
│   ├── CPU
│   ├── Memory
│   ├── Disk
│   ├── Network
│   └── Cloud Infrastructure
│
└── 10. 横向支撑体系（Cross-cutting）
    ├── Security
    ├── Testing
    ├── Observability
    ├── DevOps
    ├── Configuration Management
    ├── Governance
    └── High Availability
```

这是一种逻辑职责划分，并非要求所有 Java 项目都采用十层架构。对于 DDD、六边形架构等设计，还需要区分运行时调用关系与代码依赖方向。

# **三、Java 技术能力成长路线**

### **L1**

**Java 初级开发工程师**

能够独立完成常规业务功能开发

Java 基础、集合、SQL、Spring Boot、MyBatis、Git、Maven

### **L2**

**Java 中级开发工程师**

能够独立负责业务模块和常规技术方案

并发编程、Redis、MQ、Spring 原理、数据库优化、设计模式、Docker

### **L3**

**Java 高级开发工程师**

能够设计复杂业务系统并解决生产环境问题

JVM 调优、微服务、分布式系统、Netty、高并发、可观测性

### **L4**

**Java 资深开发工程师**

能够主导核心系统建设与技术难题攻关

DDD、源码研究、中间件开发、云原生、高可用、技术平台

### **L5**

**技术专家 / 系统架构师**

能够进行跨系统架构设计、技术治理与长期演进

架构设计、容量规划、容灾、SRE、技术选型、架构治理

全栈开发、AI 应用开发、大数据开发等属于横向专业方向，并不一定需要先达到 L5 才能学习。

# **四、Java 技术体系学习优先级**

不是所有技术都需要精通，建议将上述 28 个模块按照学习价值进行划分。

| 技术模块            | 学习优先级 | 建议掌握程度 |
| ------------------- | ---------- | ------------ |
| Java 语言基础       | P0         | 精通         |
| 数据结构与算法      | P0         | 熟练         |
| 计算机基础          | P0         | 熟练         |
| Java 并发编程       | P0         | 精通         |
| JVM                 | P0         | 熟练至精通   |
| 软件设计与设计模式  | P0         | 精通         |
| Spring 生态         | P0         | 精通         |
| 关系型数据库        | P0         | 精通         |
| Redis 与缓存        | P0         | 精通         |
| 消息队列            | P0         | 熟练         |
| 开发工具与工程化    | P0         | 精通         |
| 软件测试            | P0         | 熟练         |
| 系统安全            | P0         | 熟练         |
| 网络编程            | P1         | 熟练         |
| 微服务架构          | P1         | 熟练至精通   |
| 分布式系统          | P1         | 熟练至精通   |
| 任务调度与工作流    | P1         | 熟练         |
| 搜索引擎            | P1         | 熟练         |
| 文件与对象存储      | P1         | 熟练         |
| 可观测性与性能优化  | P1         | 精通         |
| DevOps              | P1         | 熟练         |
| 容器化与云原生      | P1         | 熟练         |
| 系统架构与 DDD      | P1         | 熟练至精通   |
| 高并发与高可用      | P1         | 熟练至精通   |
| 企业级业务系统设计  | P1         | 精通         |
| 前端与全栈开发      | P2         | 按方向深入   |
| AI 与大模型开发     | P2         | 按方向深入   |
| Java 高级扩展与研究 | P2         | 按方向深入   |

- **P0：** Java 工程师的核心基本功。
- **P1：** 高级 Java 工程师与架构师的核心进阶能力。
- **P2：** 根据个人职业发展方向进行专项深入。

# **五、Java 技术发展方向**

\#chatgpt-mermaid-_r_ta_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_ta_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_ta_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_ta_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-_r_ta_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-_r_ta_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_ta_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_ta_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_ta_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_ta_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_ta_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_ta_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_ta_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_ta_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-_r_ta_ p{margin:0;}#chatgpt-mermaid-_r_ta_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_ta_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_ta_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_ta_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_ta_ .label text,#chatgpt-mermaid-_r_ta_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_ta_ .node rect,#chatgpt-mermaid-_r_ta_ .node circle,#chatgpt-mermaid-_r_ta_ .node ellipse,#chatgpt-mermaid-_r_ta_ .node polygon,#chatgpt-mermaid-_r_ta_ .node path{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-_r_ta_ .rough-node .label text,#chatgpt-mermaid-_r_ta_ .node .label text,#chatgpt-mermaid-_r_ta_ .image-shape .label,#chatgpt-mermaid-_r_ta_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_ta_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_ta_ .rough-node .label,#chatgpt-mermaid-_r_ta_ .node .label,#chatgpt-mermaid-_r_ta_ .image-shape .label,#chatgpt-mermaid-_r_ta_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_ta_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_ta_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_ta_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-_r_ta_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-_r_ta_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-_r_ta_ .edgeLabel{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_ta_ .edgeLabel p{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-_r_ta_ .edgeLabel rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_ta_ .labelBkg{background-color:rgba(0, 0, 0, 0.5);}#chatgpt-mermaid-_r_ta_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-_r_ta_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_ta_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_ta_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_ta_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_ta_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_ta_ .icon-shape,#chatgpt-mermaid-_r_ta_ .image-shape{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_ta_ .icon-shape p,#chatgpt-mermaid-_r_ta_ .image-shape p{background-color:rgb(0, 0, 0);padding:2px;}#chatgpt-mermaid-_r_ta_ .icon-shape .label rect,#chatgpt-mermaid-_r_ta_ .image-shape .label rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_ta_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_ta_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_ta_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-_r_ta_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_ta_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_ta_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_ta_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_ta_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_ta_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_ta_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_ta_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_ta_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-_r_ta_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_ta_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_ta_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_ta_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_ta_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_ta_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_ta_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_ta_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_ta_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_ta_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_ta_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_ta_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-_r_ta_ .node rect,#chatgpt-mermaid-_r_ta_ .node circle,#chatgpt-mermaid-_r_ta_ .node ellipse,#chatgpt-mermaid-_r_ta_ .node polygon,#chatgpt-mermaid-_r_ta_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_ta_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_ta_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2,2;}#chatgpt-mermaid-_r_ta_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_ta_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_ta_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}Java 核心技术企业级后端开发高级 Java 工程师Java 技术专家系统架构师Java 全栈工程师AI Agent 工程师云原生工程师大数据工程师中间件研发工程师

| 发展方向        | 核心技术能力                               |
| --------------- | ------------------------------------------ |
| Java 后端开发   | Spring、MySQL、Redis、MQ                   |
| Java 全栈开发   | Java、Vue、React、TypeScript               |
| Java 技术专家   | JVM、JUC、源码、性能优化                   |
| 系统架构师      | DDD、分布式、高可用、架构治理              |
| 中间件研发      | Netty、RPC、存储引擎、一致性算法           |
| 云原生工程师    | Docker、K8s、Service Mesh、DevOps          |
| 大数据工程师    | Kafka、Flink、Spark、OLAP                  |
| AI Agent 工程师 | Spring AI、Python、RAG、MCP、Agent Harness |
| 工业软件工程师  | MES、设备通信、任务调度、工业物联网        |

# **六、结合你的情况推荐的技术路线**

结合你之前关注的任务调度、Java 程序自动化部署、数据库同步、制造业软件以及 AI Agent 开发，我更建议你采用 **Java 全栈 + 系统架构 + AI Agent** 的复合型技术路线。

```
个人技术能力体系
│
├── 核心技术栈
│   ├── Java
│   ├── Spring Boot
│   ├── MyBatis
│   ├── MySQL / PostgreSQL
│   ├── Redis
│   └── RocketMQ / Kafka
│
├── 底层技术能力
│   ├── JVM
│   ├── JUC
│   ├── Netty
│   ├── 数据库底层原理
│   └── 框架源码
│
├── 系统架构能力
│   ├── DDD
│   ├── 微服务
│   ├── 分布式系统
│   ├── 高并发与高可用
│   └── 公共技术平台建设
│
├── 全栈开发能力
│   ├── TypeScript
│   ├── Vue 3
│   ├── React
│   ├── 前端工程化
│   └── 桌面应用开发
│
├── 工程化能力
│   ├── Linux / Windows Server
│   ├── Docker
│   ├── Kubernetes
│   ├── CI/CD
│   ├── 自动化运维
│   └── 可观测性
│
├── AI 开发能力
│   ├── Python
│   ├── FastAPI
│   ├── Spring AI
│   ├── LangGraph
│   ├── RAG
│   ├── MCP
│   ├── Agent Skills
│   ├── Agent Harness
│   └── Multi-Agent
│
└── 行业业务能力
    ├── 制造业软件
    ├── 工业自动化
    ├── 企业管理系统
    ├── 任务调度平台
    ├── 自动化部署平台
    └── AI 智能化平台
```

这套技术体系的目标不是学习尽可能多的框架，而是形成以下完整的技术闭环：

**需求分析**

理解业务与系统目标

**架构设计**

系统建模、技术选型、架构权衡

**全栈开发**

前端、后端、数据库、中间件

**质量保障**

测试、安全、代码质量

**部署上线**

容器化、CI/CD、自动化部署

**运行维护**

监控、告警、故障排查

**性能优化**

高并发、高性能、高可用

**架构演进**

重构、平台化、智能化

以上 28 个技术模块属于一套广覆盖的参考知识体系，并不是官方统一标准。其中部分框架是替代关系，部分技术与具体 JDK 版本相关，还有一些属于专项研究方向，不需要全部掌握。真正重要的是具备从需求分析、系统设计、开发实现、部署上线，到生产问题排查和架构演进的完整能力。