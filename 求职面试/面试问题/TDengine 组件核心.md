# TDengine 3.x 组件核心



TDengine 3.x 可以分成三层理解：

```
客户端与工具层
    ↓
接入服务层
    ↓
TDengine 集群核心层
```

其中最核心的是 `taosd`。`mnode、vnode、qnode、snode` 等并不是独立安装的软件，而是运行在 `taosd` 数据节点中的逻辑角色。

## 一、总体组件结构

```
应用程序、设备、MQTT、数据库
            │
            ▼
┌──────────────────────────────────────┐
│ JDBC / Python / Go / C / REST / WS   │
└──────────────────────────────────────┘
            │
            ▼
┌──────────────────────────────────────┐
│ taosAdapter：REST、WebSocket、协议接入│
│ taosX：数据迁移、同步、复制           │
└──────────────────────────────────────┘
            │
            ▼
┌──────────────── taosd ───────────────┐
│ dnode                                 │
│ ├── mnode：集群元数据管理             │
│ ├── vnode：时序数据存储               │
│ ├── qnode：查询计算                   │
│ └── snode：流计算                     │
└──────────────────────────────────────┘
            │
            ▼
┌──────────────────────────────────────┐
│ WAL、TSDB数据文件、对象存储/文件系统  │
└──────────────────────────────────────┘
```

## 二、taosd：核心服务进程

`taosd` 是 TDengine 数据库服务器的核心进程。

它负责：

- 接收客户端连接
- 集群管理
- SQL执行
- 数据写入
- 数据查询
- 数据压缩和持久化
- 数据分片与副本
- 流计算
- 消息订阅
- 节点间通信

启动方式通常为：

```
systemctl start taosd
```

一个 TDengine 集群可以由多个运行 `taosd` 的服务器组成：

```
服务器1：taosd
服务器2：taosd
服务器3：taosd
```

安装在一台物理机或虚拟机上的 `taosd` 实例，在集群逻辑中称为 `dnode`。

## 三、dnode：数据节点

`dnode` 是 Data Node 的缩写，可以理解为一个加入 TDengine 集群的 `taosd` 实例。

```
一台服务器
    ↓
一个taosd进程
    ↓
一个dnode
```

查看节点：

```
SHOW DNODES;
```

典型结果包括：

```
id
endpoint
vnode数量
状态
```

需要区分：

- `taosd` 是操作系统进程。
- `dnode` 是这个进程在 TDengine 集群中的节点身份。

一个 dnode 可以同时承载：

- mnode
- vnode
- qnode
- snode

## 四、mnode：管理节点

`mnode` 即 Management Node，主要负责管理集群元数据。

管理的内容包括：

- 数据库定义
- 超级表结构
- 普通表和子表元数据
- 用户与权限
- dnode信息
- VGroup分布
- 副本信息
- 流任务定义
- Topic定义

可以将它理解为集群的“管理中心”。

```
CREATE DATABASE
CREATE STABLE
CREATE USER
CREATE TOPIC
```

这些操作主要由 mnode 协调完成。

查看 mnode：

```
SHOW MNODES;
```

创建 mnode：

```
CREATE MNODE ON DNODE 2;
```

### mnode 高可用

生产集群通常配置多个 mnode，常见为奇数，例如：

```
3个mnode
```

它们通过一致性机制维护元数据副本。只有一个 mnode 时，如果所在节点不可用，集群的元数据管理能力会受到影响。

注意，mnode 主要管理元数据，不负责存储大规模设备时序数据。

## 五、vnode：虚拟数据节点

`vnode` 即 Virtual Node，是 TDengine 中真正负责时序数据读写和存储的核心单元。

职责包括：

- 接收数据写入
- 管理子表数据
- 写入WAL
- 数据压缩
- 数据持久化
- 执行局部查询
- 维护数据副本

vnode 不是一台真实服务器，而是运行在 dnode 上的逻辑存储单元。

```
dnode 1
├── vnode 1
├── vnode 4
└── vnode 7

dnode 2
├── vnode 2
├── vnode 5
└── vnode 8
```

TDengine 会尽量把 vnode 分散到不同 dnode，实现并行读写和负载分布。

## 六、VGroup：数据分片组

VGroup 是一组 vnode，可以把它理解为 TDengine 的数据分片和副本组。

如果数据库副本数为1：

```
VGroup 1
└── vnode，位于dnode 1
```

如果副本数为3：

```
VGroup 1
├── vnode副本，位于dnode 1
├── vnode副本，位于dnode 2
└── vnode副本，位于dnode 3
```

同一个 VGroup 中的 vnode 保存相同分片的数据副本，其中一个通常负责主要写入，其他副本进行复制。

创建数据库时可以指定：

```
CREATE DATABASE iot
VGROUPS 20
REPLICA 3;
```

含义：

```
VGROUPS 20：数据库被划分为20个VGroup
REPLICA 3 ：每个VGroup拥有3个vnode副本
```

因此逻辑 vnode 副本总数大致为：

```
20 × 3 = 60个vnode副本
```

### 子表如何分配

同一个子表的数据通常固定属于某个 VGroup：

```
设备A的子表 → VGroup 1
设备B的子表 → VGroup 7
设备C的子表 → VGroup 3
```

这样能保证同一设备的数据集中存储，同时不同设备可以并行写入。

VGroup 数量影响：

- 写入并行度
- 查询并行度
- 数据分布
- vnode管理开销
- 集群扩展能力

VGroup 不是越多越好。数量过少会限制并发，数量过多则增加元数据、内存和调度开销。

## 七、WAL：预写日志

WAL 即 Write-Ahead Log，属于 vnode 的持久化机制。

数据写入过程可以简化为：

```
客户端写入
   ↓
写入vnode
   ↓
先记录WAL
   ↓
写入内存结构
   ↓
后台落盘形成TSDB文件
```

WAL 的作用：

- 防止进程异常造成数据丢失
- 支持节点故障恢复
- 支持副本同步
- 为消息订阅提供基础数据
- 为部分实时处理提供数据来源

如果 `taosd` 异常退出，重新启动后可以根据 WAL 恢复尚未完全持久化的数据。

## 八、TSDB存储引擎

TSDB 是 TDengine 的时序存储引擎，负责：

- 时序数据文件组织
- 按时间存储
- 数据压缩
- 数据块管理
- 查询裁剪
- 数据保留和过期
- 冷热数据分层

写入数据先经过 WAL 和内存，随后落入磁盘文件：

```
网络写入
  ↓
WAL
  ↓
内存
  ↓
TSDB数据文件
```

TDengine 会利用时序数据通常按时间增长、字段类型固定、相邻值变化较小等特点进行压缩。

## 九、qnode：查询节点

`qnode` 即 Query Node，主要负责查询计算。

在分布式查询中：

```
客户端SQL
   ↓
生成查询计划
   ↓
任务分发到多个vnode/qnode
   ↓
各节点局部计算
   ↓
聚合、排序、合并
   ↓
返回查询结果
```

qnode 适合承担：

- 多分片结果合并
- 聚合计算
- 排序
- 分组
- 分布式查询执行
- 查询任务调度

查看 qnode：

```
SHOW QNODES;
```

创建 qnode：

```
CREATE QNODE ON DNODE 2;
```

在较大的集群中，可以根据数据存储和查询负载，把部分节点更多地用于查询计算。

需要注意：查询并不是只在 qnode 上运行。vnode 会执行贴近数据的局部查询，qnode 更多承担分布式计算和结果汇总。

## 十、snode：流计算节点

`snode` 即 Stream Node，主要用于执行 TDengine 的流计算任务。

例如持续计算设备每分钟平均温度：

```
CREATE STREAM ...
```

处理过程：

```
设备实时数据
   ↓
写入TDengine
   ↓
流计算任务触发
   ↓
窗口聚合
   ↓
结果写入目标表
```

snode 负责执行：

- 流式聚合
- 时间窗口计算
- 连续计算
- 流任务调度
- 中间状态管理

查看 snode：

```
SHOW SNODES;
```

创建 snode：

```
CREATE SNODE ON DNODE 3;
```

具体流计算语法和节点实现随 TDengine 3.x 小版本演进较快，部署前应以当前小版本文档为准。

## 十一、taosc：原生客户端驱动

`taosc` 是 TDengine 的原生客户端库，负责应用程序与 `taosd` 通信。

常见连接方式：

```
Java JDBC Native
C Connector
部分语言原生Connector
```

大致路径为：

```
Java应用
   ↓ JDBC Native
taosc客户端库
   ↓ TDengine原生协议
taosd
```

特点：

- 性能较高
- 支持TDengine完整能力
- 客户端通常需要安装或加载原生库
- 客户端与服务端版本兼容性需要注意

Java JDBC 原生连接示例：

```
jdbc:TAOS://192.168.1.100:6030/iot
```

TDengine 原生服务常见端口为 `6030`，实际以配置为准。

## 十二、taosAdapter：接入适配服务

`taosAdapter` 是部署在 `taosd` 前面的无状态接入服务。

主要提供：

- REST API
- WebSocket连接
- JDBC WebSocket接入
- 无需本地原生库的客户端接入
- 部分第三方协议数据接入
- Prometheus等生态兼容接口，具体取决于版本

结构：

```
Java/Go/Python/Web应用
       ↓ HTTP或WebSocket
   taosAdapter
       ↓
     taosd
```

Java JDBC WebSocket地址通常类似：

```
jdbc:TAOS-WS://192.168.1.100:6041/iot
```

`6041` 是 taosAdapter 常见端口。

### taosc 与 taosAdapter 的区别

| 项目         | taosc原生连接  | taosAdapter         |
| ------------ | -------------- | ------------------- |
| 通信方式     | 原生协议       | REST/WebSocket      |
| 本地原生库   | 通常需要       | 通常不需要          |
| 部署便利性   | 一般           | 较好                |
| 容器与云环境 | 需要处理依赖   | 更方便              |
| 性能         | 通常较高       | 会增加一层适配      |
| 扩容方式     | 客户端直连集群 | Adapter可以水平扩展 |

现代 Java 项目通常优先考虑 WebSocket JDBC，部署会简单一些；极致性能场景可以测试原生连接。

## 十三、taosKeeper：监控指标采集

`taosKeeper` 用来采集和保存 TDengine 自身的运行监控信息。

常见监控内容包括：

- dnode状态
- vnode状态
- CPU、内存和磁盘使用情况
- 写入吞吐量
- 查询数量与延迟
- 请求成功和失败情况
- 集群节点运行信息

典型结构：

```
taosd / taosAdapter
       ↓ 上报监控指标
   taosKeeper
       ↓
监控数据库 / TDinsight / Grafana
```

它用于监控 TDengine 集群，不用于采集业务设备数据。

## 十四、TDinsight

TDinsight 是 TDengine 的监控展示方案，通常与 Grafana 配合，用于可视化：

- 集群状态
- 节点资源
- 数据库状态
- VGroup分布
- 写入和查询性能
- 错误与异常趋势

简单理解：

```
taosKeeper负责收集
TDinsight/Grafana负责展示
```

具体组件名称和提供方式可能因社区版、企业版及版本而不同。

## 十五、taosX：数据集成与同步

`taosX` 是数据迁移、同步和集成组件，常用于：

- 其他数据库迁移到 TDengine
- MQTT数据写入TDengine
- Kafka数据接入
- TDengine集群之间同步
- 边缘集群向中心集群复制
- 历史数据迁移

典型架构：

```
边缘TDengine
      ↓ taosX
中心TDengine
```

或者：

```
MQTT Broker
      ↓ taosX
TDengine
```

taosX 的部分高级功能可能属于企业版，具体需要根据许可证和版本确认。

## 十六、taos CLI

`taos` 是 TDengine 命令行客户端，可以执行：

- SQL查询
- 建库建表
- 查看集群节点
- 查看VGroup
- 用户管理
- 数据验证

例如：

```
taos
```

进入后：

```
SHOW DATABASES;
SHOW DNODES;
SHOW MNODES;
USE iot;
SHOW STABLES;
SELECT * FROM meters LIMIT 10;
```

它主要用于运维、调试和数据库管理。

## 十七、taosBenchmark

`taosBenchmark` 是 TDengine 的性能测试工具，通常用于：

- 批量创建超级表和子表
- 模拟设备数据写入
- 测试写入吞吐量
- 测试查询性能
- 验证VGroup配置
- 上线前容量评估

典型用途：

```
模拟10万台设备
每台设备每秒写入一条数据
持续写入一小时
观察CPU、磁盘、吞吐和查询延迟
```

规划集群时，不应只根据理论值，最好使用 `taosBenchmark` 模拟接近真实的数据模型。

## 十八、taosdump

`taosdump` 是数据导入导出工具，通常用于：

- 数据备份
- 数据恢复
- 数据库迁移
- 导出表结构
- 导出历史数据

它更适合逻辑备份和迁移。大型生产集群还需要结合企业版备份能力、存储快照或其他灾备方案。

## 十九、消息订阅 TMQ

TMQ 是 TDengine 的消息订阅机制，作用类似 Kafka Consumer 的消费方式。

```
设备数据写入TDengine
       ↓
      TMQ
       ↓
Java消费程序
       ↓
规则计算、业务处理、数据转发
```

常见用途：

- 消费实时写入数据
- 数据流转
- 异步业务处理
- 多系统数据分发
- ETL处理

概念通常包括：

- Topic
- Consumer
- Consumer Group
- Offset
- 分区消费

例如创建 Topic：

```
CREATE TOPIC telemetry_topic
AS SELECT * FROM iot.meters;
```

Java服务可以作为消费者订阅该 Topic。

TMQ 不是一个单独的服务器进程，其能力由 TDengine 服务端和客户端消费接口共同提供。

## 二十、各组件之间的写入流程

物联网平台通过 WebSocket 写入：

```
设备
  ↓ MQTT
MQTT Broker
  ↓ Java采集服务
JDBC WebSocket
  ↓
taosAdapter
  ↓
taosd
  ↓
找到对应VGroup
  ↓
写入对应vnode
  ↓
WAL
  ↓
内存
  ↓
TSDB数据文件
```

如果配置了多个副本：

```
主vnode写入
   ↓
同步到同一VGroup的其他vnode副本
   ↓
满足一致性要求后确认写入
```

## 二十一、查询流程

```
Java应用提交SQL
       ↓
taosAdapter或taosc
       ↓
taosd解析SQL并生成执行计划
       ↓
根据元数据定位相关VGroup
       ↓
多个vnode并行读取和局部计算
       ↓
qnode或协调节点合并结果
       ↓
返回客户端
```

使用标签过滤可以提前减少需要访问的子表和 VGroup：

```
SELECT AVG(temperature)
FROM sensors
WHERE region = 'shanghai'
  AND ts >= NOW - 1h;
```

## 二十二、生产部署示例

一个小型三节点集群可以设计为：

```
节点1
├── taosd
├── mnode
├── vnode
└── qnode

节点2
├── taosd
├── mnode
├── vnode
└── qnode

节点3
├── taosd
├── mnode
├── vnode
└── snode

接入节点
├── taosAdapter × 2
├── 负载均衡
└── taosKeeper
```

访问结构：

```
Java应用
    ↓
负载均衡
    ↓
taosAdapter 1 / taosAdapter 2
    ↓
三个taosd节点
```

需要特别注意，部署3个节点并不代表数据自动拥有3份副本，还需要在数据库级别配置：

```
REPLICA 3
```

## 二十三、最重要的组件关系

| 组件          | 核心作用                | 是否独立进程      |
| ------------- | ----------------------- | ----------------- |
| taosd         | 数据库核心服务          | 是                |
| dnode         | taosd在集群中的节点身份 | 否                |
| mnode         | 元数据与集群管理        | 否，运行在taosd中 |
| vnode         | 时序数据存储与局部计算  | 否，运行在taosd中 |
| VGroup        | 数据分片与副本组        | 否，逻辑概念      |
| qnode         | 分布式查询计算          | 否，运行在taosd中 |
| snode         | 流计算                  | 否，运行在taosd中 |
| WAL           | 写前日志和恢复基础      | 否，存储机制      |
| TSDB          | 时序数据持久化引擎      | 否，存储机制      |
| taosc         | 原生客户端库            | 客户端库          |
| taosAdapter   | REST/WebSocket接入      | 是                |
| taosKeeper    | 集群监控采集            | 是                |
| taosX         | 数据同步与集成          | 是                |
| taos          | 命令行客户端            | 工具进程          |
| taosBenchmark | 性能测试                | 工具进程          |
| taosdump      | 数据导入导出            | 工具进程          |
| TMQ           | 消息订阅机制            | 非独立服务        |

最关键的一条主线是：

```
dnode是物理服务节点
VGroup是数据库的数据分片
vnode是VGroup在dnode上的数据副本
mnode管理元数据
qnode辅助分布式查询
snode执行流计算
taosAdapter负责外部接入
```

如果用于物联网项目，可以将 TDengine 侧简化理解为：

```
MQTT/Java网关
    ↓
taosAdapter
    ↓
taosd集群
    ├── mnode管理表结构和分片
    ├── vnode保存设备时序数据
    ├── qnode处理分布式查询
    └── snode处理实时流计算
```