# TDengine 项目实战教程

## 一、TDengine 简介

TDengine 是面向物联网、工业互联网、车联网和监控系统设计的时序数据库。它适合保存设备指标、传感器数据、应用监控数据等带有时间戳且持续增长的数据。

TDengine 的核心数据模型包括：

- **数据库（Database）**：保存一类业务的时序数据。
- **超级表（STable）**：定义同类设备共有的数据列和标签列，相当于表模板。
- **子表（Table）**：一台设备通常对应一张子表，继承超级表结构。
- **普通列（Column）**：随时间变化的采集数据，如温度、电压。
- **标签（Tag）**：相对稳定的设备属性，如设备编号、区域、型号。

本文实现一个简单的环境监测项目：设备定时上报温度、湿度和电压，服务端将数据写入 TDengine，并提供历史数据与聚合数据查询接口。

## 二、项目技术栈

- TDengine 3.x
- Docker Compose
- Java 17
- Spring Boot 3.x
- MyBatis（可选，本文使用 JDBC 直接演示）
- Maven

> 不同 TDengine 小版本的镜像标签、驱动版本和配置项可能存在差异。实际项目应统一服务端、客户端驱动和连接器的版本，并以对应版本的官方文档为准。

## 三、使用 Docker 部署 TDengine

### 1. 创建 Docker Compose 文件

新建 `compose.yaml`：

```yaml
services:
  tdengine:
    image: tdengine/tdengine:latest
    container_name: tdengine
    restart: unless-stopped
    hostname: tdengine
    ports:
      - "6030:6030"
      - "6041:6041"
      - "6043-6049:6043-6049"
      - "6043-6049:6043-6049/udp"
    volumes:
      - ./data:/var/lib/taos
      - ./log:/var/log/taos
```

端口说明：

| 端口 | 用途 |
| --- | --- |
| 6030 | TDengine 原生连接端口 |
| 6041 | REST/WebSocket 服务端口 |
| 6043～6049 | 集群及相关服务使用的端口 |

### 2. 启动服务

```shell
docker compose up -d
docker compose ps
docker logs -f tdengine
```

### 3. 进入 TDengine CLI

```shell
docker exec -it tdengine taos
```

进入命令行后检查版本：

```sql
SELECT SERVER_VERSION();
SELECT CLIENT_VERSION();
```

## 四、设计时序数据模型

### 1. 创建数据库

```sql
CREATE DATABASE IF NOT EXISTS iot_demo
KEEP 3650
DURATION 10
WAL_LEVEL 1;

USE iot_demo;
```

常用参数说明：

| 参数 | 说明 |
| --- | --- |
| KEEP | 数据保留天数，示例为 3650 天 |
| DURATION | 单个数据文件保存数据的时间跨度，单位为天 |
| WAL_LEVEL | WAL 级别，生产环境应结合可靠性与性能要求配置 |

> 数据库参数与可用取值可能随版本调整，生产建库前应先在目标版本执行 `SHOW CREATE DATABASE iot_demo` 验证。

### 2. 创建超级表

```sql
CREATE STABLE IF NOT EXISTS sensor_data (
    ts          TIMESTAMP,
    temperature FLOAT,
    humidity    FLOAT,
    voltage     FLOAT,
    status      TINYINT
) TAGS (
    device_id   VARCHAR(64),
    region      VARCHAR(64),
    model       VARCHAR(32)
);
```

设计原则：

- 第一列必须是时间戳。
- 经常变化的值放在普通列中。
- 稳定且经常作为过滤条件的属性放在标签中。
- 一台设备对应一个子表，避免把设备编号重复存入每一行。
- 标签不适合保存频繁变化的设备状态。

### 3. 创建子表

```sql
CREATE TABLE IF NOT EXISTS sensor_beijing_001
USING sensor_data
TAGS ('BJ-001', 'beijing', 'TH-100');

CREATE TABLE IF NOT EXISTS sensor_shanghai_001
USING sensor_data
TAGS ('SH-001', 'shanghai', 'TH-200');
```

实际项目不必提前创建所有子表，可以在首次写入时使用自动建表语法。

## 五、数据写入与查询

### 1. 普通写入

```sql
INSERT INTO sensor_beijing_001 VALUES
    (NOW,       26.5, 61.2, 3.70, 1)
    (NOW + 1s,  26.7, 60.8, 3.69, 1)
    (NOW + 2s,  27.0, 60.1, 3.68, 1);
```

### 2. 自动建表并写入

```sql
INSERT INTO sensor_guangzhou_001
USING sensor_data
TAGS ('GZ-001', 'guangzhou', 'TH-100')
VALUES (NOW, 29.5, 72.1, 3.66, 1);
```

### 3. 查询设备最新数据

```sql
SELECT *
FROM sensor_beijing_001
ORDER BY ts DESC
LIMIT 1;
```

### 4. 按标签查询

```sql
SELECT ts, device_id, temperature, humidity
FROM sensor_data
WHERE region = 'beijing'
  AND ts >= NOW - 1h
ORDER BY ts DESC;
```

### 5. 时间窗口聚合

查询设备最近一天每 10 分钟的平均温度：

```sql
SELECT _WSTART AS window_start,
       AVG(temperature) AS avg_temperature,
       MAX(temperature) AS max_temperature,
       MIN(temperature) AS min_temperature
FROM sensor_beijing_001
WHERE ts >= NOW - 1d
INTERVAL(10m);
```

### 6. 查询最后一条记录

```sql
SELECT LAST_ROW(*)
FROM sensor_data
PARTITION BY device_id;
```

## 六、创建 Spring Boot 项目

### 1. 项目目录

```text
tdengine-iot-demo
├── pom.xml
└── src/main
    ├── java/com/example/tdengine
    │   ├── TdengineApplication.java
    │   ├── controller/SensorController.java
    │   ├── dto/SensorDataRequest.java
    │   ├── model/SensorData.java
    │   ├── repository/SensorRepository.java
    │   └── service/SensorService.java
    └── resources
        └── application.yml
```

### 2. 添加 Maven 依赖

下面的 `taos-jdbcdriver` 版本仅作为占位示例。请从 Maven Central 或 TDengine 官方兼容性说明中选择与服务端匹配的稳定版本。

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-jdbc</artifactId>
    </dependency>

    <dependency>
        <groupId>com.taosdata.jdbc</groupId>
        <artifactId>taos-jdbcdriver</artifactId>
        <version>${taos.jdbc.version}</version>
    </dependency>

    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <optional>true</optional>
    </dependency>
</dependencies>
```

在 `pom.xml` 的 `properties` 中配置实际驱动版本：

```xml
<properties>
    <java.version>17</java.version>
    <taos.jdbc.version>请替换为实际版本</taos.jdbc.version>
</properties>
```

### 3. 配置数据源

使用 WebSocket 连接时，应用无需在本机额外安装 TDengine 客户端：

```yaml
server:
  port: 8080

spring:
  datasource:
    driver-class-name: com.taosdata.jdbc.ws.WebSocketDriver
    url: jdbc:TAOS-WS://localhost:6041/iot_demo?charset=UTF-8&locale=en_US.UTF-8&timezone=Asia/Shanghai
    username: root
    password: taosdata

  jackson:
    time-zone: Asia/Shanghai
    date-format: yyyy-MM-dd HH:mm:ss.SSS
```

> 示例使用默认账号仅用于本地学习。生产环境必须修改默认密码、限制网络访问，并使用专用的最小权限账号。

## 七、实现数据采集接口

### 1. 请求对象

```java
package com.example.tdengine.dto;

import java.time.LocalDateTime;

public record SensorDataRequest(
        LocalDateTime timestamp,
        String deviceId,
        String region,
        String model,
        Float temperature,
        Float humidity,
        Float voltage,
        Integer status
) {
}
```

### 2. 查询结果对象

```java
package com.example.tdengine.model;

import java.time.LocalDateTime;

public record SensorData(
        LocalDateTime timestamp,
        String deviceId,
        Float temperature,
        Float humidity,
        Float voltage,
        Integer status
) {
}
```

### 3. Repository

```java
package com.example.tdengine.repository;

import com.example.tdengine.dto.SensorDataRequest;
import com.example.tdengine.model.SensorData;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Repository;

import java.sql.Timestamp;
import java.time.LocalDateTime;
import java.util.List;

@Repository
public class SensorRepository {

    private final JdbcTemplate jdbcTemplate;

    public SensorRepository(JdbcTemplate jdbcTemplate) {
        this.jdbcTemplate = jdbcTemplate;
    }

    public void save(SensorDataRequest request) {
        String tableName = toSafeTableName(request.deviceId());
        LocalDateTime time = request.timestamp() == null
                ? LocalDateTime.now()
                : request.timestamp();

        // 表名不能作为 JDBC 参数绑定，因此必须由服务端规则生成并严格校验。
        String sql = "INSERT INTO " + tableName
                + " USING sensor_data TAGS (?, ?, ?) VALUES (?, ?, ?, ?, ?)";

        jdbcTemplate.update(sql,
                request.deviceId(),
                request.region(),
                request.model(),
                Timestamp.valueOf(time),
                request.temperature(),
                request.humidity(),
                request.voltage(),
                request.status());
    }

    public List<SensorData> findHistory(String deviceId,
                                         LocalDateTime start,
                                         LocalDateTime end) {
        String tableName = toSafeTableName(deviceId);
        String sql = "SELECT ts, device_id, temperature, humidity, voltage, status "
                + "FROM " + tableName + " WHERE ts >= ? AND ts < ? ORDER BY ts";

        return jdbcTemplate.query(sql,
                (rs, rowNum) -> new SensorData(
                        rs.getTimestamp("ts").toLocalDateTime(),
                        rs.getString("device_id"),
                        rs.getFloat("temperature"),
                        rs.getFloat("humidity"),
                        rs.getFloat("voltage"),
                        rs.getInt("status")),
                Timestamp.valueOf(start),
                Timestamp.valueOf(end));
    }

    private String toSafeTableName(String deviceId) {
        if (deviceId == null || !deviceId.matches("[A-Za-z0-9_-]{1,64}")) {
            throw new IllegalArgumentException("设备编号格式不正确");
        }
        return "sensor_" + deviceId.toLowerCase().replace('-', '_');
    }
}
```

关键安全点：

- 不允许客户端直接传入表名。
- 表名由设备编号按照固定规则生成。
- 设备编号必须经过白名单正则校验，防止 SQL 注入。
- 数据值使用占位符绑定，不使用字符串拼接。

> 部分 TDengine JDBC 驱动或版本对自动建表语句中的参数绑定支持可能不同。如果当前版本不支持，应使用驱动提供的参数绑定/批量写入 API，标签值也必须经过安全处理，禁止直接拼接不可信输入。

### 4. Service

```java
package com.example.tdengine.service;

import com.example.tdengine.dto.SensorDataRequest;
import com.example.tdengine.model.SensorData;
import com.example.tdengine.repository.SensorRepository;
import org.springframework.stereotype.Service;

import java.time.LocalDateTime;
import java.util.List;

@Service
public class SensorService {

    private final SensorRepository repository;

    public SensorService(SensorRepository repository) {
        this.repository = repository;
    }

    public void report(SensorDataRequest request) {
        repository.save(request);
    }

    public List<SensorData> history(String deviceId,
                                    LocalDateTime start,
                                    LocalDateTime end) {
        if (start == null || end == null || !start.isBefore(end)) {
            throw new IllegalArgumentException("查询时间范围不正确");
        }
        if (start.isBefore(end.minusDays(31))) {
            throw new IllegalArgumentException("单次查询不能超过 31 天");
        }
        return repository.findHistory(deviceId, start, end);
    }
}
```

### 5. Controller

```java
package com.example.tdengine.controller;

import com.example.tdengine.dto.SensorDataRequest;
import com.example.tdengine.model.SensorData;
import com.example.tdengine.service.SensorService;
import org.springframework.format.annotation.DateTimeFormat;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.time.LocalDateTime;
import java.util.List;

@RestController
@RequestMapping("/api/sensors")
public class SensorController {

    private final SensorService sensorService;

    public SensorController(SensorService sensorService) {
        this.sensorService = sensorService;
    }

    @PostMapping("/report")
    public ResponseEntity<Void> report(@RequestBody SensorDataRequest request) {
        sensorService.report(request);
        return ResponseEntity.noContent().build();
    }

    @GetMapping("/{deviceId}/history")
    public List<SensorData> history(
            @PathVariable String deviceId,
            @RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE_TIME)
            LocalDateTime start,
            @RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE_TIME)
            LocalDateTime end) {
        return sensorService.history(deviceId, start, end);
    }
}
```

## 八、接口测试

### 1. 上报数据

```shell
curl -X POST "http://localhost:8080/api/sensors/report" \
  -H "Content-Type: application/json" \
  -d '{
    "timestamp": "2026-07-22T10:30:00",
    "deviceId": "BJ-001",
    "region": "beijing",
    "model": "TH-100",
    "temperature": 26.8,
    "humidity": 61.5,
    "voltage": 3.69,
    "status": 1
  }'
```

### 2. 查询历史数据

```shell
curl "http://localhost:8080/api/sensors/BJ-001/history?start=2026-07-22T00:00:00&end=2026-07-23T00:00:00"
```

## 九、批量写入建议

逐条写入容易受到网络往返次数影响。设备数量较多时，可以采用以下流程：

```text
设备/MQTT -> Kafka 或消息队列 -> 消费服务 -> 内存批次 -> TDengine
```

建议：

- 按数量或时间组成批次，例如 500～5000 条或 100～500 毫秒提交一次。
- 使用 TDengine 驱动当前版本推荐的批量写入方式。
- 根据设备编号或业务分区保证必要的局部有序性。
- 消费失败时进行有限次数重试，超过次数后进入死信队列。
- 使用业务唯一键或消息编号设计幂等策略。
- 对积压量、写入延迟、失败率和磁盘使用率设置监控告警。

## 十、常用运维命令

### 1. 查看数据库和超级表

```sql
SHOW DATABASES;
USE iot_demo;
SHOW STABLES;
SHOW TABLES;
DESCRIBE sensor_data;
```

### 2. 查看建表语句

```sql
SHOW CREATE DATABASE iot_demo;
SHOW CREATE STABLE sensor_data;
```

### 3. 查看节点

```sql
SHOW DNODES;
SHOW MNODES;
SHOW VNODES;
```

### 4. 删除测试数据

```sql
DROP TABLE IF EXISTS sensor_beijing_001;
DROP STABLE IF EXISTS sensor_data;
DROP DATABASE IF EXISTS iot_demo;
```

> 删除数据库和表会永久删除数据，执行前必须确认环境、对象名称和备份状态。

## 十一、常见问题

### 1. 应用连接失败

依次检查：

- TDengine 容器是否正常运行。
- 6041 端口是否已映射并被防火墙放行。
- JDBC URL、驱动类、账号和密码是否正确。
- JDBC 驱动与服务端版本是否兼容。
- 应用在容器内运行时，连接地址是否错误地使用了 `localhost`。

### 2. 提示表不存在

检查当前 JDBC URL 是否指定了 `iot_demo` 数据库，或者 SQL 是否执行了 `USE iot_demo`。同时确认超级表已初始化，设备编号生成的子表名称与查询名称一致。

### 3. 时间相差八小时

统一以下配置：

- Linux 或容器时区。
- TDengine 服务端时区。
- JDBC URL 中的 `timezone`。
- JVM 时区。
- JSON 序列化时区。

跨地区系统推荐内部统一保存和传输 UTC 时间，在展示层转换为用户所在时区。

### 4. 查询速度变慢

- 查询必须包含合理的时间范围。
- 使用标签过滤设备类型、区域等维度。
- 避免一次返回过多明细数据，接口应分页或限制时间跨度。
- 展示趋势时优先使用 `INTERVAL` 聚合，避免拉取全部原始数据后在 Java 中计算。
- 检查磁盘性能、数据保留策略、分区规模和集群资源。

## 十二、生产环境检查清单

- 固定并记录 TDengine 镜像、JDBC 驱动和 Java 版本。
- 修改默认密码，创建业务专用账号并控制权限。
- 只向可信网络开放必要端口。
- 数据目录使用独立磁盘并配置容量告警。
- 按业务要求设置数据保留周期和备份恢复方案。
- 使用 NTP 保证所有服务器时钟一致。
- 压测后确定批次大小、连接数、并发数和查询时间范围。
- 监控节点状态、CPU、内存、磁盘、写入延迟、查询延迟和错误率。
- 上线前执行故障恢复与备份恢复演练。

## 十三、学习路线

1. 使用 Docker 启动 TDengine，并通过 CLI 完成增删改查。
2. 理解超级表、子表、普通列和标签的区别。
3. 完成 Spring Boot 单条写入和时间范围查询。
4. 增加时间窗口聚合、最新值查询和分页限制。
5. 接入 MQTT 或 Kafka，实现批量消费与失败重试。
6. 开展容量评估、压力测试、监控告警和备份恢复演练。

