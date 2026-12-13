# MySQL 运维操作

## 一、日志

### 1. 错误日志

> 错误日志是 MySQL 中最重要的日志之一，它记录了当 mysqld 启动和停止时，以及服务器在运行过 程中发生任何严重错误时的相关信息。当数据库出现任何故障导致无法正常使用时，建议首先查看此日志。

> 该日志是**默认开启**的，默认存放目录 /var/log/，默认的日志文件名为 mysqld.log 。查看日志 位置：

- 查询错误日志

```sql
show variables like '%log_error%';
```

![image-20230828183235747](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_sayf3d.png)



### 2. 二进制日志

#### （1）简介

> 二进制日志（BINLOG）记录了所有的 **DDL**（数据定义语言）语句和 **DML**（数据操纵语言）语句，但 不包括数据查询（SELECT、SHOW）语句。

> **作用**：
>
> ①. 灾难时的数据恢复；
>
> ②. MySQL的主从复制。在MySQL8版本中，**默认二进制日志是开启着的**

- 查询日志的路径

```sql
show variables like '%log_bin%';
```

![image-20230828183852248](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_3dlim0.png)

![image-20230828183904619](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_e9mzdq.png)



#### （2）日志格式

MySQL服务器中提供了多种格式来记录二进制日志，具体格式及特点如下：

| **日志格式** |                           **含义**                           |
| :----------: | :----------------------------------------------------------: |
|  STATEMENT   | 基于SQL语句的日志记录，记录的是SQL语句，对数据进行修改的SQL都会记录在日志文件中。 |
|     ROW      |     基于行的日志记录，记录的是每一行的数据变更。（默认）     |
|    MIXED     | 混合了STATEMENT和ROW两种格式，默认采用STATEMENT，在某些特殊情况下会自动切换为ROW进行记录。 |

```sql
# 查询日志格式
show variables like '%binlog_format%';
```

![image-20230828184047798](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_30qdzd.png)

> 在 /etc/my.cnf 中配置 binlog_format 参数即可。



#### （3）查看日志

> 由于日志是以二进制方式存储的，不能直接读取，需要通过二进制日志查询工具 mysqlbinlog 来查看

> **使用格式**

```shell
mysqlbinlog	[ 参数选项 ] logfilename
	
参数选项：	
-d	指定数据库名称，只列出指定的数据库相关操作。
-o	忽略掉日志中的前n行命令。
-v	将行事件(数据变更)重构为SQL语句
-vv	将行事件(数据变更)重构为SQL语句，并输出注释信息
```

```sql
mysqlbinlog	-v binlog.000001 logfilename
```



#### （4）删除日志

> 对于比较繁忙的业务系统，每天生成的binlog数据巨大，如果长时间不清除，将会占用大量磁盘空间

|                     **指令**                      |                           **含义**                           |
| :-----------------------------------------------: | :----------------------------------------------------------: |
|                   reset master                    | 删除全部 binlog 日志，删除之后，日志编号，将从  binlog.000001重新开始 |
|          purge master logs to 'binlog.*'          |                  删除 * 编号之前的所有日志                   |
| purge master logs before 'yyyy-mm-dd  hh24:mi:ss' |    删除日志为 "yyyy-mm-dd  hh24:mi:ss" 之前产生的所有日志    |

- 查看日志过期时间

```sql
show variables like '%binlog_expire_logs_seconds%';
```



### 3. 查询日志

> 查询日志中记录了客户端的所有操作语句，而二进制日志不包含查询数据的SQL语句。默认情况下，查询日志是未开启的。

![image-20230828184717365](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_t64f0y.png)

- 如果需要**开启查询日志**，可以修改MySQL的配置文件 /etc/my.cnf 文件，添加如下内容：

```properties
#该选项用来开启查询日志 ， 可选值 ： 0 或者 1 ； 0 代表关闭， 1 代表开启
general_log=1
#设置日志的文件名 ， 如果没有指定， 默认的文件名为 host_name.log
general_log_file=mysql_query.log
```

> 开启了查询日志之后，在MySQL的数据存放目录，也就是 /var/lib/mysql/ 目录下就会出现 mysql_query.log 文件。之后所有的客户端的增删改查操作都会记录在该日志文件之中，长时间运行后，该日志文件将会非常大。



### 4. 慢日志

- 配置慢日志参数 /etc/my.cnf

```shell
# 修改配置文件
vi /etc/my.cnf
```

```properties
# 开启慢查询日志 
slow_query_log=1
#设置执行时间参数 默认为10 秒,最小为 0,精度可以到微秒。
long_query_time=2
```

> 默认情况下，不会记录管理语句，也不会记录不使用索引进行查找的查询。可以使用 log_slow_admin_statements和 更改此行为 log_queries_not_using_indexes，如下所述。

```properties
#记录执行较慢的管理语句
log_slow_admin_statements =1
#记录执行较慢的未使用索引的语句
log_queries_not_using_indexes = 1
```

- 监控日志

```shell
tail -f localhost-slow.log
```



## 二、主从复制

### 1. 概述

主从复制是指将主数据库的 DDL 和 DML 操作**通过二进制日志**传到从库服务器中，然后在从库上对这些日志重新执行（也叫重做），从而使得从库和主库的数据保持同步。

MySQL支持一台主库同时向多台从库进行复制， 从库同时也可以作为其他从服务器的主库，实现链状复制。

![image-20230828210046320](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_c6jdmt.png)

> MySQL 复制的优点主要包含以下三个方面：
>
> - 主库出现问题，可以快速切换到从库提供服务。
> - 实现读写分离，降低主库的访问压力。
> - 可以在从库中执行备份，以避免备份期间影响主库服务.



### 2. 原理



![image-20230828210404517](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_4fe64s.png)

> 从上图来看，复制分成三步：
>
> 1. Master 主库在事务提交时，会把数据变更记录在二进制日志文件 Binlog 中。
> 2. 从库读取主库的二进制日志文件 Binlog ，写入到从库的中继日志 Relay Log 。
> 3. slave重做中继日志中的事件，将改变反映它自己的数据。



### 3. 搭建

#### 3.1  准备

- 配置两台服务器，并装好mysql
- 设置防火墙

```shell
# 开放指定防火墙
firewall-cmd --zone=public --add-port=3306/tcp-permanent
firewall-cmd -reload

# 测试时可关闭防火墙
systemctl stop firewalld
systemctl disable firewalld
```



#### 3.2 主库配置

- 修改配置文件

```
vi /etc/my.cnf
```

```properties
#mysql 服务ID，保证整个集群环境中唯一，取值范围：1 – 232-1，默认为
server-id=1
#是否只读,1 代表只读, 0 代表读写
read-only=0

#忽略的数据, 指不需要同步的数据库
#binlog-ignore-db=mysql
#指定同步的数据库
#binlog-do-db=db01
```

- 重启MySQL服务器

```shell
systemctl restart mysqld
```

- 登录mysql，创建远程连接的账号，并授予主从复制权限

```mysql
#创建masteruser用户，并设置密码，该用户可在任意主机连接该MySQL服务
CREATE USER 'masteruser'@'%' IDENTIFIED WITH mysql_native_password BY 'Root@123456';

#为 'masteruser'@'%' 用户分配主从复制权限
GRANT REPLICATION SLAVE ON *.* TO 'masteruser'@'%';
```

- 通过指令，查看二进制日志坐标

```mysql
show master status
```

![image-20230828213631593](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_hqpsd6.png)

> **字段含义说明：**
>
> - file : 从哪个日志文件开始推送日志文件 
>
> - position ： 从哪个位置开始推送日志 
>
> - binlog_ignore_db : 指定不需要同步的数据库



#### 3.3 从库配置

1. 修改配置文件

```
vi /etc/my.cnf
```

```properties
#mysql 服务ID，保证整个集群环境中唯一，取值范围：1 – 232-1，默认为
server-id=2
#是否只读,1 代表只读, 0 代表读写
read-only=1
```

2. 重启MySQL服务器

```shell
systemctl restart mysqld
```

3. 登录mysql，设置主库配置

```mysql
# 8.0.23之后
CHANGE REPLICATION SOURCE TO SOURCE_HOST='192.168.200.200', SOURCE_USER='itcast', SOURCE_PASSWORD='Root@123456', SOURCE_LOG_FILE='binlog.000004',
SOURCE_LOG_POS=663;
```

```mysql
# 8.0.23之前
CHANGE MASTER TO MASTER_HOST='192.168.200.200', MASTER_USER='itcast', MASTER_PASSWORD='Root@123456', MASTER_LOG_FILE='binlog.000004',
MASTER_LOG_POS=663;
```



| **参数名**      | **含义**           | **8.0.23之前**  |
| --------------- | ------------------ | --------------- |
| SOURCE_HOST     | 主库IP地址         | MASTER_HOST     |
| SOURCE_USER     | 连接主库的用户名   | MASTER_USER     |
| SOURCE_PASSWORD | 连接主库的密码     | MASTER_PASSWORD |
| SOURCE_LOG_FILE | binlog日志文件名   | MASTER_LOG_FILE |
| SOURCE_LOG_POS  | binlog日志文件位置 | MASTER_LOG_POS  |



4. 开启同步操作

```sql
start replica; #8.0.22之后
start slave; #8.0.22之前
```



5. 查看主从同步状态

```sql
show replica status ; #8.0.22之后
show slave status ;	#8.0.22之前
```

![image-20230828214514575](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_487sep.png)



## 三、分库分表

### 1. 概述

#### 1.1 拆分策略

分库分表的形式，主要是两种：垂直拆分和水平拆分。而拆分的粒度，一般又分为分库和分表，所以组 成的拆分策略最终如下

![image-20230828215946488](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_w9u5nl.png)





#### 1.2. 垂直拆分

1. **垂直分库**

![image-20230828220036857](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_8c1djb.png)

> 垂直分库：以表为依据，根据业务将不同表拆分到不同库中。特点：
>
> - 每个库的表结构都不一样。
>
> - 每个库的数据也不一样。
>
> - 所有库的并集是全量数据。



2. **垂直分表**

![image-20230828220236439](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_dixdov.png)

> *垂直分表*：以字段为依据，根据字段属性将不同字段拆分到不同表中
>
> 特点：
>
> - 每个表的结构都不一样
> - 每个表的数据也不一样，一般通过一列（主键/外键）关联
> - 所有表的并集是全量数据



#### 1.3. 水平拆分

1. 水平分库

![image-20230828220555137](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_396civ.png)

> 水平分库：以字段为依据，按照一定策略，将一个库的数据拆分到多个库中
>
> 特点：
>
> - 每个库的表结构都一样
> - 每个库的数据都不一样。 
> - 所有库的并集是全量数据。



2. 水平分表

![image-20230828220653211](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_2nr3r4.png)

> 水平分表：以字段为依据，按照一定策略，将一个表的数据拆分到多个表中。
>
> 特点：
>
> - 每个表的表结构都一样。
> - 每个表的数据都不一样。 
> - 所有表的并集是全量数据。



### 2. MyCat概述

#### 2.1 介绍

Mycat是开源的、活跃的、基于Java语言编写的MySQL数据库中间件。可以像使用mysql一样来使用 mycat，对于开发人员来说根本感觉不到mycat的存在。 

开发人员只需要连接MyCat即可，而具体底层用到几台数据库，每一台数据库服务器里面存储了什么数 据，都无需关心。 具体的分库分表的策略，只需要在MyCat中配置即可。

![image-20230828223631689](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_ff4vbd.png)



#### 2.2 下载

> 下载地址： [**http://dl.mycat.org.cn/**](http://dl.mycat.org.cn/)

![image-20230828223741890](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_hgqibp.png)

#### 2.3 安装

Mycat是采用java语言开发的开源的数据库中间件，支持Windows和Linux运行环境，下面介绍 MyCat的Linux中的环境搭建。我们需要在准备好的服务器中安装如下软件。

> MySQL ,JDK,MyCat

| **服务器**      | **安装软件** | **说明**          |
| --------------- | ------------ | ----------------- |
| 192.168.200.210 | JDK、Mycat   | MyCat中间件服务器 |
| 192.168.200.210 | MySQL        | 分片服务器        |
| 192.168.200.213 | MySQL        | 分片服务器        |
| 192.168.200.214 | MySQL        | 分片服务器        |

#### 2.4 目录介绍

![image-20230828223939775](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_gu5j41.png)

> bin : 存放可执行文件，用于启动停止mycat 
>
> conf：存放mycat的配置文件   
>
> lib：存放mycat的项目依赖包（jar） 
>
> logs：存放mycat的日志文件



#### 2.5 概念介绍

在MyCat的整体结构中，分为两个部分：上面的逻辑结构、下面的物理结构。

![image-20230828224051856](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_x7jjh7.png)

在MyCat的逻辑结构主要负责逻辑库、逻辑表、分片规则、分片节点等逻辑结构的处理，而具体的数据存储还是在物理结构，也就是数据库服务器中存储的。

在后面讲解MyCat入门以及MyCat分片时，还会讲到上面所提到的概念。



### 3. MyCat入门

#### 3.1 需求

由于 tb_order 表中数据量很大，磁盘IO及容量都到达了瓶颈，现在需要对 tb_order 表进行数据分片，分为三个数据节点，每一个节点主机位于不同的服务器上, 具体的结构，参考下图：

![image-20230828225205974](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_7roiza.png)



#### 3.2 环境准备

> 准备3台服务器：
>
> - 192.168.200.210：MyCat中间件服务器，同时也是第一个分片服务器
> - 192.168.200.213：第二个分片服务器。
> - 192.168.200.214：第三个分片服务器
>
> 全部需要安装mysql，并都要创建db01数据库

![image-20230828225330598](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_muil5z.png)



#### 3.3 配置

##### 1). schema.xml

> 在schema.xml中配置逻辑库、逻辑表、数据节点、节点主机等相关信息。

```xml
<?xml version="1.0"?>

<!DOCTYPE mycat:schema SYSTEM "schema.dtd">

<mycat:schema xmlns:mycat="http://io.mycat/">

    <schema name="DB01" checkSQLschema="true" sqlMaxLimit="100">
        <table name="TB_ORDER" dataNode="dn1,dn2,dn3" rule="auto-sharding-long"/>
    </schema>

    <dataNode name="dn1" dataHost="dhost1" database="db01" />
    <dataNode name="dn2" dataHost="dhost2" database="db01" />
    <dataNode name="dn3" dataHost="dhost3" database="db01" />
    
    
    <dataHost name="dhost1" maxCon="1000" minCon="10" balance="0" writeType="0" dbType="mysql" dbDriver="jdbc" switchType="1" slaveThreshold="100">
        
        <heartbeat>select user()</heartbeat>
        <writeHost host="master" url="jdbc:mysql://192.168.200.210:3306? useSSL=false&amp;serverTimezone=Asia/Shanghai&amp;characterEncoding=utf8"  user="root" password="1234" />
        
    </dataHost>

    <dataHost name="dhost2" maxCon="1000" minCon="10" balance="0" writeType="0" dbType="mysql" dbDriver="jdbc" switchType="1" slaveThreshold="100">
        <heartbeat>select user()</heartbeat>
        <writeHost host="master" url="jdbc:mysql://192.168.200.213:3306? useSSL=false&amp;serverTimezone=Asia/Shanghai&amp;characterEncoding=utf8"  user="root" password="1234" />
    </dataHost>
    
    <dataHost name="dhost3" maxCon="1000" minCon="10" balance="0" writeType="0" dbType="mysql" dbDriver="jdbc" switchType="1" slaveThreshold="100">
        <heartbeat>select user()</heartbeat>
        <writeHost host="master" url="jdbc:mysql://192.168.200.214:3306? useSSL=false&amp;serverTimezone=Asia/Shanghai&amp;characterEncoding=utf8" user="root" password="1234" />
    </dataHost>
    
</mycat:schema>
```

##### 2). server.xml

```xml
<!--root 用户-->
<user name="root" defaultAccount="true">
    <property name="password">123456</property> 
    <property name="schemas">DB01</property>
    <!-- 表级    DML 权限设置    -->
    <!--
        <privileges check="true">
            <schema name="DB01" dml="0110" >
                <table name="TB_ORDER" dml="1110"></table>
            </schema>
        </privileges>
    -->
</user>

<!--user 用户-->
<user name="user">
    <property name="password">123456</property>
    <property name="schemas">DB01</property>
    <property name="readOnly">true</property>
</user>
```

> 上述的配置表示，定义了两个用户     root 和     user ，这两个用户都可以访问 DB01 这个逻辑库，访 问密码都是123456，但是root用户访问DB01逻辑库，既可以读，又可以写，但是 user用户访问 DB01逻辑库是只读的



#### 3.4 启动MyCat

> 配置完毕后，先启动涉及到的3台分片服务器，然后启动MyCat服务器。切换到Mycat的安装目录，执 行如下指令，启动Mycat：

```shell
#启动
bin/mycat  start 
#停止
bin/mycat  stop
```

> Mycat启动之后，占用端口号     8066。
> 启动完毕之后，可以查看logs目录下的启动日志，查看Mycat是否启动完成。
>
> ```
> tail -f logs/wrapper.log
> ```

![image-20230828230845850](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_8p8lg4.png)



#### 3.5 连接MyCat

- 通过如下指令，就可以连接并登陆MyCat。

```shell
mysql -h 192.168.200.210 -P 8066 -uroot -p123456
```



### 4. MyCat配置

#### 4.1 schema.xml

> schema.xml 作为MyCat中最重要的配置文件之一     , 涵盖了MyCat的逻辑库, 逻辑表, 分片规 则, 分片节点及数据源的配置。

![image-20230828231334530](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_9hgxjk.png)

> 主要包含以下三组标签：
>
> - schema标签
> - datanode标签
> - datahost标签



##### 4.1.1 schema标签

1. schema 定义逻辑库

![image-20230828232237659](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_abk2fj.png)

> schema 标签用于定义 MyCat实例中的**逻辑库** , 一个MyCat实例中, 可以有多个逻辑库 , 可以通 过 schema 标签来划分不同的逻辑库。MyCat中的逻辑库的概念，等同于MySQL中的database概念 , 需要操作某个逻辑库下的表时, 也需要切换逻辑库(use xxx)。
>
> **核心属性：**
>
> - **name**：指定自定义的逻辑库库名
> - **checkSQLschema**：在SQL语句操作时指定了数据库名称，执行时是否自动去除；true：自动去除，false：不自动去除
> - **sqlMaxLimit**：如果未指定limit进行查询，列表查询模式查询多少条记录



2. schema 中的table定义逻辑表

![image-20230828232413186](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_whwh4n.png)

> table 标签定义了MyCat中逻辑库schema下的逻辑表     , 所有需要拆分的表都需要在table标签中定 义。
>
> 核心属性：
>
> - **name**：定义逻辑表表名，在该逻辑库下唯一
> - **dataNode**：定义逻辑表所属的dataNode，该属性需要与dataNode标签中name对应；多个 dataNode逗号分隔
> - **rule**：分片规则的名字，分片规则名字是在rule.xml中定义的
> - **primaryKey**：逻辑表对应真实表的主键
> - **type**：逻辑表的类型，目前逻辑表只有全局表和普通表，如果未配置，就是普通表；全局表，配 置为 global



##### 4.1.2 datanode标签

![image-20230828232515229](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_hjrc2m.png)

> 核心属性：
>
> - name：定义数据节点名称
> - dataHost：数据库实例主机名称，引用自 dataHost 标签中name属性
> - database：定义分片所属数据库



##### 4.1.3 datahost标签

<img src="https://lhd88.oss-cn-chengdu.aliyuncs.com/imgs_md/202308282327474.png" alt="image-20230828232721396"  />

> 该标签在MyCat逻辑库中作为底层标签存在, 直接定义了具体的数据库实例、读写分离、心跳语句。 
> **核心属性：**
>
> - name：唯一标识，供上层标签使用
> - maxCon/minCon：最大连接数/最小连接数
> - balance：负载均衡策略，取值 0,1,2,3
> - writeType：写操作分发方式（0：写操作转发到第一个writeHost，第一个挂了，切换到第二个；1：写操作随机分发到配置的writeHost）
> - dbDriver：数据库驱动，支持 native、jdbc





#### 4.2 rule.xml

rule.xml中**定义所有拆分表的规则**, 在使用过程中可以灵活的使用**分片算法**, 或者对同一个分片算法 使用不同的参数, 它让分片过程可配置化。主要包含两类标签：**tableRule**、**Function**。

![image-20230828232941933](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_nb7fgw.png)



#### 4.3 server.xml

> server.xml配置文件包含了MyCat的系统配置信息，主要有两个重要的标签：system、user

##### 4.3.1 system标签

![image-20230828233054590](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_4ba50g.png)

> 主要配置MyCat中的系统配置信息，对应的系统配置项及其含义，如下

|         **属性**          | **取值**   | **含义**                                                     |
| :-----------------------: | ---------- | ------------------------------------------------------------ |
|          charset          | utf8       | 设置Mycat的字符集, 字符集需要与MySQL的字符集保持一致         |
|     nonePasswordLogin     | 0,1        | 0为需要密码登陆、1为不需要密码登陆 ,默认为0，设置为1则需要指定默认账户 |
|      useHandshakeV10      | 0,1        | 使用该选项主要的目的是为了能够兼容高版本的jdbc驱动, 是否采用 HandshakeV10Packet来与client进行通信, 1:是,  0:否 |
|        useSqlStat         | 0,1        | 开启SQL实时统计, 1 为开启 , 0 为关闭 ;开启之后, MyCat会自动统计SQL语句的执行情况 ; mysql -h  127.0.0.1 -P 9066  -u root -p 查看MyCat执行的SQL, 执行效率比较低的SQL , SQL的整体执行情况、读写比例等 ;  show @@sql ; show  @@sql.slow ; show @@sql.sum ; |
|    useGlobleTableCheck    | 0,1        | 是否开启全局表的一致性检测。1为开启 ，0为关闭 。             |
|     sqlExecuteTimeout     | 1000       | 语句执行的超时时间 , 单位为 s ;                              |
|    sequnceHandlerType     | 0,1,2      | 用来指定Mycat全局序列类型，0 为本地文 件，1 为数据库方式，2 为时间戳列方式，默认使用本地文件方式，文件方式主要用于测试 |
|   sequnceHandlerPattern   | 正则表达式 | 必须带有MYCATSEQ或者 mycatseq进入序列匹配流程 注意MYCATSEQ_有空格的情况 |
| subqueryRelationshipCheck | true,false | 子查询中存在关联查询的情况下,检查关联字段中是否有分片字段 .默认 false |
|      useCompression       | 0,1        | 开启mysql压缩协议 , 0 : 关闭, 1 : 开启                       |
|     fakeMySQLVersion      | 5.5,5.6    | 设置模拟的MySQL版本号                                        |
|     defaultSqlParser      |            | 由于MyCat的最初版本使用了FoundationDB的SQL解析器, 在MyCat1.3后增加了Druid解析器, 所以要设置defaultSqlParser属性来指定默认的解析器; 解析器有两个 : druidparser 和 fdbparser, 在 MyCat1.4之后,默认是druidparser,  fdbparser已经废除了 |
|        processors         | 1,2....    | 指定系统可用的线程数量, 默认值为CPU核心  x 每个核心运行线程数量; processors 会影响processorBufferPool,  processorBufferLocalPercent,  processorExecutor属性, 所有, 在性能调优时, 可以适当地修改processors值 |
|   processorBufferChunk    |            | 指定每次分配Socket Direct Buffer默认值为4096字节, 也会影响BufferPool长度,如果一次性获取字节过多而导致buffer不够用, 则会出现警告, 可以调大该值 |
|     processorExecutor     |            | 指定NIOProcessor上共享 businessExecutor固定线程池的大小;  MyCat把异步任务交给 businessExecutor线程池中, 在新版本的MyCat中这个连接池使用频次不高, 可以适当地把该值调小 |
|     packetHeaderSize      |            | 指定MySQL协议中的报文头长度, 默认4个字节                     |
|       maxPacketSize       |            | 指定MySQL协议可以携带的数据最大大小, 默认值为16M             |
|        idleTimeout        | 30         | 指定连接的空闲时间的超时长度;如果超时,将关闭资源并回收, 默认30分钟 |
|        txIsolation        | 1,2,3,4    | 初始化前端连接的事务隔离级别,默认为  REPEATED_READ , 对应数字为3 READ_UNCOMMITED=1;  READ_COMMITTED=2; REPEATED_READ=3;     SERIALIZABLE=4; |
|     sqlExecuteTimeout     | 300        | 执行SQL的超时时间, 如果SQL语句执行超时,将关闭连接; 默认300秒; |
|        serverPort         | 8066       | 定义MyCat的使用端口, 默认8066                                |
|        managerPort        | 9066       | 定义MyCat的管理端口, 默认9066                                |

##### 4.3.2 user标签

配置MyCat中的用户、访问密码，以及用户针对于逻辑库、逻辑表的权限信息，具体的权限描述方式及配置说明如下：

![image-20230828233923292](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_c53ebg.png)

> 在测试权限操作时，我们只需要将 privileges 标签的注释放开。 在 privileges 下的schema标签中配置的dml属性配置的是逻辑库的权限。 在privileges的schema下的table标签的dml属性中配置逻辑表的权限。



### 5. MyCat分片

#### 5.1 垂直拆分

![image-20230828235928122](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_5iaqhy.png)

##### 5.1.2 配置示例

- schema.xml

```xml
<schema name="SHOPPING" checkSQLschema="true" sqlMaxLimit="100">
    <!--mysql01-->
    <table name="tb_goods_base" dataNode="dn1" primaryKey="id" />
    <table name="tb_goods_brand" dataNode="dn1" primaryKey="id" />
    <table name="tb_goods_cat" dataNode="dn1" primaryKey="id" />
    <table name="tb_goods_desc" dataNode="dn1" primaryKey="goods_id" />
    <table name="tb_goods_item" dataNode="dn1" primaryKey="id" />

    <!--mysql02-->
    <table name="tb_order_item" dataNode="dn2" primaryKey="id" />
    <table name="tb_order_master" dataNode="dn2" primaryKey="order_id" />
    <table name="tb_order_pay_log" dataNode="dn2" primaryKey="out_trade_no" />

    <!--mysql03-->
    <table name="tb_user" dataNode="dn3" primaryKey="id" />
    <table name="tb_user_address" dataNode="dn3" primaryKey="id" /> 
    <table name="tb_areas_provinces" dataNode="dn3" primaryKey="id"/>
    <table name="tb_areas_city" dataNode="dn3" primaryKey="id"/> 
    <table name="tb_areas_region" dataNode="dn3" primaryKey="id"/>
</schema>

<dataNode name="dn1" dataHost="dhost1" database="shopping" />
<dataNode name="dn2" dataHost="dhost2" database="shopping" />
<dataNode name="dn3" dataHost="dhost3" database="shopping" />

<dataHost name="dhost1" maxCon="1000" minCon="10" balance="0" 
          writeType="0" dbType="mysql" dbDriver="jdbc" switchType="1" slaveThreshold="100">
    <heartbeat>select user()</heartbeat>
    <writeHost host="master" url="jdbc:mysql://192.168.200.210:3306? useSSL=false&amp;serverTimezone=Asia/Shanghai&amp;characterEncoding=utf8" user="root" password="1234" />
</dataHost>

<dataHost name="dhost2" maxCon="1000" minCon="10" balance="0" 
          writeType="0" dbType="mysql" dbDriver="jdbc" switchType="1" slaveThreshold="100">
    <heartbeat>select user()</heartbeat>
    <writeHost host="master" url="jdbc:mysql://192.168.200.213:3306? useSSL=false&amp;serverTimezone=Asia/Shanghai&amp;characterEncoding=utf8" user="root" password="1234" />
</dataHost>

<dataHost name="dhost3" maxCon="1000" minCon="10" balance="0" 
          writeType="0" dbType="mysql" dbDriver="jdbc" switchType="1" slaveThreshold="100">
    <heartbeat>select user()</heartbeat>
    <writeHost host="master" url="jdbc:mysql://192.168.200.214:3306? useSSL=false&amp;serverTimezone=Asia/Shanghai&amp;characterEncoding=utf8" user="root" password="1234" />
</dataHost>
```

- server.xml

```xml
<user name="root" defaultAccount="true">
    <property name="password">123456</property>
    <property name="schemas">SHOPPING</property>
    <!-- 表级    DML 权限设置    -->
    <!--
    <privileges check="true">
    <schema name="DB01" dml="0110" >
    <table name="TB_ORDER" dml="1110"></table> </schema>
    </privileges> -->
</user>

<user name="user">
    <property name="password">123456</property>
    <property name="schemas">SHOPPING</property>
    <property name="readOnly">true</property>
</user>
```

##### 5.1.2 全局表

> type类型为global: 解决多表联查

```xml
<table name="tb_areas_provinces" dataNode="dn1,dn2,dn3" primaryKey="id" type="global"/>
<table name="tb_areas_city" dataNode="dn1,dn2,dn3" primaryKey="id" type="global"/>
<table name="tb_areas_region" dataNode="dn1,dn2,dn3" primaryKey="id"type="global"/>
```



#### 5.2 水平拆分

![image-20230829000031192](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_g50nvz.png)

##### 5.2.1 配置示例

- schema.xml

```xml
<schema name="ITCAST" checkSQLschema="true" sqlMaxLimit="100">
    <table name="tb_log" dataNode="dn4,dn5,dn6" primaryKey="id" rule="mod-long" />
</schema>

<dataNode name="dn4" dataHost="dhost1" database="db02" />
<dataNode name="dn5" dataHost="dhost2" database="db02" />
<dataNode name="dn6" dataHost="dhost3" database="db02" />
```

> tb_log表最终落在3个节点中，分别是 dn4、dn5、dn6 ，而具体的数据分别存储在 dhost1、 dhost2、dhost3的itcast数据库中。

- server.xml

>  配置root用户既可以访问 SHOPPING 逻辑库，又可以访问ITCAST逻辑库。

```xml
<user name="root" defaultAccount="true">
    <property name="password">123456</property>
    <property name="schemas">SHOPPING,ITCAST</property>
</user>
```



#### 5.3 分片规则

##### 5.3.1 范围分片

![image-20230829001006319](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_zktt7j.png)

> **配置文件**

- schema.xml逻辑表配置

```xml
<table name="TB_ORDER" dataNode="dn1,dn2,dn3" rule="auto-sharding-long" />
```

- schema.xml数据节点配置

```xml
<dataNode name="dn1" dataHost="dhost1" database="db01" />
<dataNode name="dn2" dataHost="dhost2" database="db01" />
<dataNode name="dn3" dataHost="dhost3" database="db01" />
```

- rule.xml分片规则配置

```xml
<tableRule name="auto-sharding-long">
    <rule>
        <columns>id</columns>
        <algorithm>rang-long</algorithm>
    </rule>
</tableRule>

<function name="rang-long" class="io.mycat.route.function.AutoPartitionByLong">
    <property name="mapFile">autopartition-long.txt</property>
    <property name="defaultNode">0</property>
</function>
```



> 分片规则配置属性含义:

| **属性**    | **描述**                                                     |
| ----------- | ------------------------------------------------------------ |
| columns     | 标识将要分片的表字段                                         |
| algorithm   | 指定分片函数与function的对应关系                             |
| class       | 指定该分片算法对应的类                                       |
| mapFile     | 对应的外部配置文件                                           |
| type        | 默认值为0 ; 0 表示Integer , 1 表示String                     |
| defaultNode | 默认节点 默认节点的所用:枚举分片时,如果碰到不识别的枚举值, 就让它路由到默认节点 ; 如果没有默认值,碰到不识别的则报错 。 |

> 在rule.xml中配置分片规则时，关联了一个映射配置文件 autopartition-long.txt，该配置文件的配置如下：

```txt
# range start-end ,data node index
# K=1000,M=10000.
0-500M=0
500M-1000M=1
1000M-1500M=2
```

> **含义**：0-500万之间的值，存储在0号数据节点(数据节点的索引从0开始) ； 500万-1000万之间的数据存储在1号数据节点 ； 1000万-1500万的数据节点存储在2号节点 ；
>
> 该分片规则，主要是针对于数字类型的字段适用。



##### 5.3.2  取模分片

> 根据指定的字段值与节点数量进行求模运算，根据运算结果, 来决定该数据属于哪一个分片

![image-20230829001538817](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_t7vu5j.png)





> **配置文件**

- schema.xml逻辑表配置

```xml
<table name="tb_log" dataNode="dn4,dn5,dn6" primaryKey="id" rule="mod-long" />
```

- schema.xml数据节点配置

```xml
<dataNode name="dn4" dataHost="dhost1" database="db02" />
<dataNode name="dn5" dataHost="dhost2" database="db02" />
<dataNode name="dn6" dataHost="dhost3" database="db02" />
```

- rule.xml分片规则配置

```xml
<tableRule name="mod-long">
    <rule>
        <columns>id</columns>
        <algorithm>mod-long</algorithm>
    </rule>
</tableRule>

<function name="mod-long" class="io.mycat.route.function.PartitionByMod">
    <property name="count">3</property>
</function>
```



> **分片规则属性说明如下**

| **属性**  | **描述**                         |
| --------- | -------------------------------- |
| columns   | 标识将要分片的表字段             |
| algorithm | 指定分片函数与function的对应关系 |
| class     | 指定该分片算法对应的类           |
| count     | 数据节点的数量                   |

> 该分片规则，主要是针对于数字类型的字段适用。



##### 5.3.3  一致性hash分片

> 所谓一致性哈希，相同的哈希因子计算值总是被划分到相同的分区表中，不会因为分区节点的增加而改变原来数据的分区位置，有效的解决了分布式数据的拓容问题。

![image-20230829002149111](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_o8tlvh.png)





> **配置文件**

- schema.xml中逻辑表配置

```xml
2	<table name="tb_order" dataNode="dn4,dn5,dn6" rule="sharding-by-murmur" />
```

- schema.xml中数据节点配置

```xml
<dataNode name="dn4" dataHost="dhost1" database="db02" />
<dataNode name="dn5" dataHost="dhost2" database="db02" />
<dataNode name="dn6" dataHost="dhost3" database="db02" />
```

- rule.xml中分片规则配置

```xml
<tableRule name="sharding-by-murmur">
    <rule>
        <columns>id</columns>
        <algorithm>murmur</algorithm>
    </rule>
</tableRule>

<function name="mod-long" class="io.mycat.route.function.PartitionByMurmurHash">
    <property name="seed">0</property><!-- 默认是0 -->
    <property name="count">3</property>
    <property name="virtualBucketTimes">160</property>
</function>
```



> **分片规则属性含义**

| **属性**           | **描述**                                                     |
| :----------------- | :----------------------------------------------------------- |
| columns            | 标识将要分片的表字段                                         |
| algorithm          | 指定分片函数与function的对应关系                             |
| class              | 指定该分片算法对应的类                                       |
| seed               | 创建murmur_hash对象的种子，默认0                             |
| count              | 要分片的数据库节点数量，必须指定，否则没法分片               |
| virtualBucketTimes | 一个实际的数据库节点被映射为这么多虚拟节点，默认是160倍，也就是虚拟节点数是物理节点数的160  倍;virtualBucketTimes*count就是虚拟结点数量 ; |
| weightMapFile      | 节点的权重，没有指定权重的节点默认是1。以properties文件的格式填写，以从0开始到count-1的整数值也就是节点索引为key，以节点权重值为值。所有权重值必须是正整数，否则以1代替 |
| bucketMapPath      | 用于测试时观察各物理节点与虚拟节点的分布情况，如果指定了这个属性，会把虚拟节点的murmur hash值与物理节点的映射按行输出到这个文件，没有默认值，如果不指定，就不会输出任何东西 |



##### 5.3.4 枚举分片

> 通过在配置文件中配置可能的枚举值, 指定数据分布到不同数据节点上, 本规则适用于按照省份、性别、状态拆分数据等业务 。

![image-20230829002837012](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_8gstug.png)



> **配置文件**

- schema.xml中逻辑表配置

```xml
<table name="tb_user" dataNode="dn4,dn5,dn6" rule="sharding-by-intfile-enumstatus"/>
```

- schema.xml中数据节点配置

```xml
<dataNode name="dn4" dataHost="dhost1" database="db02" />
<dataNode name="dn5" dataHost="dhost2" database="db02" />
<dataNode name="dn6" dataHost="dhost3" database="db02" />
```

- rule.xml中分片规则配置

```xml
<tableRule name="sharding-by-intfile">
    <rule>
        <columns>sharding_id</columns>
        <algorithm>hash-int</algorithm>
    </rule>
</tableRule>

<!-- 自己增加 tableRule -->
<tableRule name="sharding-by-intfile-enumstatus">
    <rule>
        <columns>status</columns>
        <algorithm>hash-int</algorithm>
    </rule>
</tableRule>

<function name="hash-int" class="io.mycat.route.function.PartitionByFileMap">
    <property name="defaultNode">2</property>
    <property name="mapFile">partition-hash-int.txt</property>
</function>
```

- partition-hash-int.txt

```txt
1=0
2=1
3=2
```



> **分片规则属性含义**

| **属性**    | **描述**                                                     |
| ----------- | ------------------------------------------------------------ |
| columns     | 标识将要分片的表字段                                         |
| algorithm   | 指定分片函数与function的对应关系                             |
| class       | 指定该分片算法对应的类                                       |
| mapFile     | 对应的外部配置文件                                           |
| type        | 默认值为0 ; 0 表示Integer , 1 表示String                     |
| defaultNode | 默认节点 ; 小于0  标识不设置默认节点 , 大于等于0代表设置默认节点 ;默认节点的所用:枚举分片时,如果碰到不识别的枚举值, 就让它路由到默认节点 ; 如果没有默认值,碰到不识别的则报错 。 |



##### 5.3.5 应用指定算法

> 运行阶段由应用自主决定路由到那个分片 , 直接根据字符子串（必须是数字）计算分片号。

![image-20230829003613727](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_oq7b61.png)



> **配置文件**

- schema.xml中逻辑表配置

```xml
<!-- 应用指定算法 -->
<table name="tb_app" dataNode="dn4,dn5,dn6" rule="sharding-by-substring" />
```

- schema.xml中数据节点配置

```xml
<dataNode name="dn4" dataHost="dhost1" database="db02" />
<dataNode name="dn5" dataHost="dhost2" database="db02" />
<dataNode name="dn6" dataHost="dhost3" database="db02" />
```

- rule.xml中分片规则配置

```xml
<tableRule name="sharding-by-substring">
    <rule>
        <columns>id</columns>
        <algorithm>sharding-by-substring</algorithm>
    </rule>
</tableRule>

<function name="sharding-by-substring" class="io.mycat.route.function.PartitionDirectBySubString">
    <property name="startIndex">0</property> <!-- zero-based -->
    <property name="size">2</property>
    <property name="partitionCount">3</property>
    <property name="defaultPartition">0</property>
</function>
```



> **分片规则属性含义**

| **属性**         | **描述**                                                     |
| ---------------- | ------------------------------------------------------------ |
| columns          | 标识将要分片的表字段                                         |
| algorithm        | 指定分片函数与function的对应关系                             |
| class            | 指定该分片算法对应的类                                       |
| startIndex       | 字符子串起始索引                                             |
| size             | 字符长度                                                     |
| partitionCount   | 分区(分片)数量                                               |
| defaultPartition | 默认分片(在分片数量定义时, 字符标示的分片编号不在分片数量内时,使用默认分片) |

> 示例说明: id=05-100000002 , 在此配置中代表根据id中从 startIndex=0，开始，截取siz=2位数字即 05，05就是获取的分区，如果没找到对应的分片则默认分配到defaultPartition 。



##### 5.3.6 固定分片hash算法

> 该算法类似于十进制的求模运算，但是为二进制的操作，例如，取 id 的二进制低 10 位 与 1111111111 进行位 & 运算，位与运算最小值为 0000000000，最大值为1111111111，转换为十进制，也就是位于0-1023之间。

> 特点：
>
> - 如果是求模，连续的值，分别分配到各个不同的分片；但是此算法会将连续的值可能分配到相同的分片，降低事务处理的难度。
> - 可以均匀分配，也可以非均匀分配
> - 分片字段必须为数字类型

![image-20230829132328046](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_1ldndu.png)







> **配置文件**

- schema.xml中逻辑表配置

```xml
<!-- 按自然月分片 -->
<table name="tb_monthpart" dataNode="dn4,dn5,dn6" rule="sharding-by-month" />
```

- schema.xml中数据节点配置

```xml
<dataNode name="dn4" dataHost="dhost1" database="db02" />
<dataNode name="dn5" dataHost="dhost2" database="db02" />
<dataNode name="dn6" dataHost="dhost3" database="db02" />
```

- rule.xml中分片规则配置

```xml
<tableRule name="sharding-by-long-hash">
    <rule>
        <columns>id</columns>
        <algorithm>sharding-by-long-hash</algorithm>
    </rule>
</tableRule>

<!-- 分片总长度为1024，count与length数组长度必须一致； -->
<function name="sharding-by-long-hash"
          class="io.mycat.route.function.PartitionByLong">
    <property name="partitionCount">2,1</property>
    <property name="partitionLength">256,512</property>
</function>
```



> **分片规则属性含义**

| **属性**        | **描述**                         |
| --------------- | -------------------------------- |
| columns         | 标识将要分片的表字段名           |
| algorithm       | 指定分片函数与function的对应关系 |
| class           | 指定该分片算法对应的类           |
| partitionCount  | 分片个数列表                     |
| partitionLength | 分片范围列表                     |

> 约束 : 
>
> 1). 分片长度 : 默认最大2^10 , 为 1024 ; 
>
> 2). count, length的数组长度必须是一致的 ; 
>
> 以上分为三个分区:0-255,256-511,512-1023

示例说明

![image-20230829132540616](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_unfd32.png)



##### 5.3.7 字符串hash解析算法

> 截取字符串中的指定位置的子字符串, 进行hash算法， 算出分片

![image-20230829132607008](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_v2ao95.png)



> **配置文件**

- schema.xml中逻辑表配置

```xml
<!-- 字符串hash解析算法 -->
<table name="tb_strhash" dataNode="dn4,dn5" rule="sharding-by-stringhash" />
```

- schema.xml中数据节点配置

```xml
<dataNode name="dn4" dataHost="dhost1" database="db02" />
<dataNode name="dn5" dataHost="dhost2" database="db02" />
```

- rule.xml中分片规则配置

```xml
<tableRule name="sharding-by-stringhash">
    <rule>
        <columns>name</columns>
        <algorithm>sharding-by-stringhash</algorithm>
    </rule>
</tableRule>

<function name="sharding-by-stringhash"
          class="io.mycat.route.function.PartitionByString">
    <property name="partitionLength">512</property> <!-- zero-based -->
    <property name="partitionCount">2</property>
    <property name="hashSlice">0:2</property>
</function>
```



> **分片规则属性含义**

| **属性**        | **描述**                                                     |
| --------------- | ------------------------------------------------------------ |
| columns         | 标识将要分片的表字段                                         |
| algorithm       | 指定分片函数与function的对应关系                             |
| class           | 指定该分片算法对应的类                                       |
| partitionLength | hash求模基数 ; length*count=1024 (出于性能考虑)              |
| partitionCount  | 分区数                                                       |
| hashSlice       | hash运算位 , 根据子字符串的hash运算 ; 0 代表 str.length()  , -1 代表 str.length()-1 , 大于0只代表数字自身 ; 可以理解为substring（start，end），start为0则只表示0 |

示例说明

![image-20230829132829008](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_dl8gsf.png)



##### 5.3.8 按天分片算法

>  按照日期及对应的时间周期来分片

![image-20230829132905209](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_7e2muv.png)



> **配置文件**

- schema.xml中逻辑表配置

```xml
<!-- 按天分片 -->
<table name="tb_datepart" dataNode="dn4,dn5,dn6" rule="sharding-by-date" />
```

- schema.xml中数据节点配置

```xml
<dataNode name="dn4" dataHost="dhost1" database="db02" />
<dataNode name="dn5" dataHost="dhost2" database="db02" />
<dataNode name="dn6" dataHost="dhost3" database="db02" />
```

- rule.xml中分片规则配置

```xml
<tableRule name="sharding-by-date">
    <rule>
        <columns>create_time</columns>
        <algorithm>sharding-by-date</algorithm>
    </rule>
</tableRule>

<function name="sharding-by-date"
          class="io.mycat.route.function.PartitionByDate">
    <property name="dateFormat">yyyy-MM-dd</property>
    <property name="sBeginDate">2022-01-01</property>
    <property name="sEndDate">2022-01-30</property>
    <property name="sPartionDay">10</property>
</function>
<!--
    从开始时间开始，每10天为一个分片，到达结束时间之后，会重复开始分片插入
    配置表的 dataNode 的分片，必须和分片规则数量一致，例如 2022-01-01 到 2022-12-31 ，每
    10天一个分片，一共需要37个分片。
-->
```



> **分片规则属性含义**

| **属性**    | **描述**                                                     |
| ----------- | ------------------------------------------------------------ |
| columns     | 标识将要分片的表字段                                         |
| algorithm   | 指定分片函数与function的对应关系                             |
| class       | 指定该分片算法对应的类                                       |
| dateFormat  | 日期格式                                                     |
| sBeginDate  | 开始日期                                                     |
| sEndDate    | 结束日期，如果配置了结束日期，则代码数据到达了这个日期的分片后，会重复从开始分片插入 |
| sPartionDay | 分区天数，默认值 10 ，从开始日期算起，每个10天一个分区       |



##### 5.3.9 自然月分片

> 使用场景为按照月份来分片, 每个自然月为一个分片

![image-20230829133226931](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_t8suzt.png)



> **配置文件**

- schema.xml中逻辑表配置

```xml
<!-- 按自然月分片 -->
<table name="tb_monthpart" dataNode="dn4,dn5,dn6" rule="sharding-by-month" />
```

- schema.xml中数据节点配置

```xml
<dataNode name="dn4" dataHost="dhost1" database="db02" />
<dataNode name="dn5" dataHost="dhost2" database="db02" />
<dataNode name="dn6" dataHost="dhost3" database="db02" />
```

- rule.xml中分片规则配置

```xml
<tableRule name="sharding-by-month">
    <rule>
        <columns>create_time</columns>
        <algorithm>partbymonth</algorithm>
    </rule>
</tableRule>

<function name="partbymonth" class="io.mycat.route.function.PartitionByMonth">
    <property name="dateFormat">yyyy-MM-dd</property>
    <property name="sBeginDate">2022-01-01</property>
    <property name="sEndDate">2022-03-31</property>
</function>
<!--
    从开始时间开始，一个月为一个分片，到达结束时间之后，会重复开始分片插入
    配置表的 dataNode 的分片，必须和分片规则数量一致，例如 2022-01-01 到 2022-12-31 ，一
    共需要12个分片。
-->
```



> **分片规则属性含义**

| **属性**   | **描述**                                                     |
| ---------- | ------------------------------------------------------------ |
| columns    | 标识将要分片的表字段                                         |
| algorithm  | 指定分片函数与function的对应关系                             |
| class      | 指定该分片算法对应的类                                       |
| dateFormat | 日期格式                                                     |
| sBeginDate | 开始日期                                                     |
| sEndDate   | 结束日期，如果配置了结束日期，则代码数据到达了这个日期的分片后，会重复从开始分片插入 |



### 6. MyCat管理和监控

#### 6.1 MyCat原理

![image-20230829134800533](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_yijxq6.png)

在MyCat中，当执行一条SQL语句时，MyCat需要进行**SQL解析、分片分析、路由分析、读写分离分析**等操作，最终经过一系列的分析决定将当前的SQL语句到底路由到那几个(或哪一个)节点数据库，数据库将数据执行完毕后，如果有返回的结果，则将结果返回给MyCat，最终还需要在MyCat中**进行结果合并、聚合处理、排序处理、分页处理**等操作，最终再将结果返回给客户端。

而在MyCat的使用过程中，MyCat官方也提供了一个**管理监控平台MyCat-Web（MyCat-eye）**。 Mycat-web 是 Mycat 可视化运维的管理和监控平台，弥补了 Mycat 在监控上的空白。帮 Mycat分担统计任务和配置管理任务。Mycat-web 引入了 ZooKeeper 作为配置中心，可以管理多个节

点。Mycat-web 主要管理和监控 Mycat 的流量、连接、活动线程和内存等，具备 IP 白名单、邮件告警等模块，还可以统计 SQL 并分析慢 SQL 和高频 SQL 等。为优化 SQL 提供依据。



#### 6.2 MyCat管理

> Mycat默认开通2个端口，可以在server.xml中进行修改。
>
> - 8066 数据访问端口，即进行 DML 和 DDL 操作。
>
> - 9066 数据库管理端口，即 mycat 服务管理控制功能，用于管理mycat的整个集群状态

- 连接MyCat的管理控制台

```shell
mysql -h 192.168.200.210 -p 9066 -uroot -p123456
```

| **命令**          | **含义**                    |
| ----------------- | --------------------------- |
| show @@help       | 查看Mycat管理工具帮助文档   |
| show @@version    | 查看Mycat的版本             |
| reload @@config   | 重新加载Mycat的配置文件     |
| show @@datasource | 查看Mycat的数据源信息       |
| show @@datanode   | 查看MyCat现有的分片节点信息 |
| show @@threadpool | 查看Mycat的线程池信息       |
| show @@sql        | 查看执行的SQL               |
| show @@sql.sum    | 查看执行的SQL统计           |





#### 6.3 MyCat-eye

##### 6.3.1 简介

Mycat-web(Mycat-eye)是对mycat-server提供监控服务，功能不局限于对mycat-server使用。他通过JDBC连接对Mycat、Mysql监控，监控远程服务器(目前仅限于linux系统)的cpu、内存、网络、磁盘。

Mycat-eye运行过程中需要依赖zookeeper，因此需要先安装zookeeper。



##### 6.3.2  前置安装

需要安装 1). zookeeper 2). Mycat-web



##### 6.3.3 访问

> **http://192.168.200.210:8082/mycat**

![image-20230829140019714](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_zbzzwk.png)



##### 6.3.4 配置文件

1. 开启MyCat的实时统计功能(server.xml)

```xml
<property name="useSqlStat">1</property> <!-- 1为开启实时统计、0为关闭 -->
```

2. 在Mycat监控界面配置服务地址

![image-20230829140138426](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_vrsbv6.png)



##### 6.3.5 查看监控信息

- **性能监控**

![image-20230829141407278](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_tjlf9v.png)

- **物理节点**

![image-20230829141424342](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_767edd.png)

- **SQL统计**

![image-20230829141447568](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_ghlyo6.png)

- **SQL表分析**

![image-20230829141508682](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_8gn747.png)

-  **SQL监控**

![image-20230829141537626](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_w27w6k.png)

- **高频SQL**

![image-20230829141554407](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_74yxfs.png)





## 四、读写分离

### 1. 介绍

读写分离,简单地说是把对数据库的读和写操作分开,以对应不同的数据库服务器。主数据库提供写操作，从数据库提供读操作，这样能有效地减轻单台数据库的压力。

通过MyCat即可轻易实现上述功能，不仅可以支持MySQL，也可以支持Oracle和SQL Server。

![image-20230829141748088](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_f7zvcq.png)

### 2. 一主一从

#### 2.1 原理

MySQL的主从复制，是基于二进制日志（binlog）实现的。

> 详细步骤在二、主从复制

![image-20230829141936674](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_7cxxij.png)



#### 2.2 读写分离

>  MyCat控制后台数据库的读写分离和负载均衡由schema.xml文件datahost标签的balance属性控制。

##### 2.2.1 schema.xml配置

```xml
<!-- 配置逻辑库 -->
<schema name="ITCAST_RW" checkSQLschema="true" sqlMaxLimit="100" dataNode="dn7">
</schema>

<dataNode name="dn7" dataHost="dhost7" database="itcast" />
<dataHost name="dhost7" maxCon="1000" minCon="10" balance="1" writeType="0"
          dbType="mysql" dbDriver="jdbc" switchType="1" slaveThreshold="100">
    <heartbeat>select user()</heartbeat>
    <writeHost host="master1" url="jdbc:mysql://192.168.200.211:3306?
                                   useSSL=false&amp;serverTimezone=Asia/Shanghai&amp;characterEncoding=utf8"
               user="root" password="1234" >
        <readHost host="slave1" url="jdbc:mysql://192.168.200.212:3306?
                                     useSSL=false&amp;serverTimezone=Asia/Shanghai&amp;characterEncoding=utf8"
                  user="root" password="1234" />
    </writeHost>
</dataHost>
```

> 关联情况如下

![image-20230829142421071](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_w2mn1f.png)

> writeHost代表的是写操作对应的数据库，readHost代表的是读操作对应的数据库。 所以我们要想实现读写分离，就得配置writeHost关联的是主库，readHost关联的是从库。
>
> 而仅仅配置好了writeHost以及readHost还不能完成读写分离，还需要配置一个非常重要的负责均衡的参数 balance，取值有4种，具体含义如下：

| **参数值** | **含义**                                                     |
| :--------: | ------------------------------------------------------------ |
|     0      | 不开启读写分离机制 , 所有读操作都发送到当前可用的writeHost上 |
|     1      | 全部的readHost 与 备用的writeHost 都参与select 语句的负载均衡（主要针对于双主双从模式） |
|     2      | 所有的读写操作都随机在writeHost , readHost上分发             |
|     3      | 所有的读请求随机分发到writeHost对应的readHost上执行, writeHost不负担读压力 |

> 所以，在一主一从模式的读写分离中，balance配置1或3都是可以完成读写分离的。



##### 2.2.2 server.xml配置

> 配置root用户可以访问多个数据库

```xml
<user name="root" defaultAccount="true">
    <property name="password">123456</property>
    <property name="schemas">SHOPPING,DB01,DB02</property>
    <!-- 表级 DML 权限设置 -->
    <!--
    <privileges check="true">
        <schema name="DB01" dml="0110" >
            <table name="TB_ORDER" dml="1110"></table>
        </schema>
    </privileges>
    -->
</user>
```

##### 2.2.3 启动MyCat

```shell
bin/mycat stop
bin/mycat start
```

> 主节点Master宕机之后，业务系统就只能够读，而不能写入数据了



### 3. 二主二从

#### 3.1 简介

一个主机 Master1 用于处理所有写请求，它的从机 Slave1 和另一台主机 Master2 还有它的从 机 Slave2 负责所有读请求。当 Master1 主机宕机后，Master2 主机负责写请求，Master1 、 Master2 互为备机。架构图如下:

![image-20230829143106811](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_qv1wav.png)



#### 3.2 服务器准备

我们需要准备5台服务器，具体的服务器及软件安装情况如下：

| **编号** | **IP**          | **预装软件** | **角色**          |
| -------- | --------------- | ------------ | ----------------- |
| 1        | 192.168.200.210 | MyCat、MySQL | MyCat中间件服务器 |
| 2        | 192.168.200.211 | MySQL        | M1                |
| 3        | 192.168.200.212 | MySQL        | S1                |
| 4        | 192.168.200.213 | MySQL        | M2                |
| 5        | 192.168.200.214 | MySQL        | S2                |

```shell
# 关闭以上所有服务器的防火墙：
systemctl stop firewalld 
systemctl disable firewalld
```



#### 3.3 搭建

##### 3.3.1 主库配置

1. **Master1(192.168.200.211)**

<img src="https://lhd88.oss-cn-chengdu.aliyuncs.com/imgs_md/202308291441432.png" alt="image-20230829144153317" style="zoom:50%;" />

- A. 修改配置文件 /etc/my.cnf

  ```properties
  #mysql 服务ID，保证整个集群环境中唯一，取值范围：1 – 2^32-1，默认为1
  server-id=1
  #指定同步的数据库
  binlog-do-db=db01
  binlog-do-db=db02
  binlog-do-db=db03
  # 在作为从数据库的时候，有写入操作也要更新二进制日志文件
  log-slave-updates
  ```

  

-  B. 重启MySQL服务器

```shell
systemctl restart mysqld
```

- C. 创建账户并授权

```sql
#创建lhd用户，并设置密码，该用户可在任意主机连接该MySQL服务
CREATE USER 'lhd'@'%' IDENTIFIED WITH mysql_native_password BY 'Root@123456'
;
#为 'lhd'@'%' 用户分配主从复制权限
GRANT REPLICATION SLAVE ON *.* TO 'itcast'@'%';
```

- 查看两台主库的二进制日志坐标

```sql
show master status ;
# 获得 File binlog.000002 Postion 663
```

![image-20230829145016353](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_5h3usx.png)





2. **Master2(192.168.200.213)**

<img src="https://lhd88.oss-cn-chengdu.aliyuncs.com/imgs_md/202308291447309.png" alt="image-20230829144739217" style="zoom:50%;" />

- A. 修改配置文件 /etc/my.cnf

```properties
#mysql 服务ID，保证整个集群环境中唯一，取值范围：1 – 2^32-1，默认为1
server-id=3
#指定同步的数据库
binlog-do-db=db01
binlog-do-db=db02
binlog-do-db=db03
# 在作为从数据库的时候，有写入操作也要更新二进制日志文件
log-slave-updates
```

- B. 重启MySQL服务器

```sql
systemctl restart mysqld
```

- C. 创建账户并授权

```sql
#创建lhd用户，并设置密码，该用户可在任意主机连接该MySQL服务
CREATE USER 'lhd'@'%' IDENTIFIED WITH mysql_native_password BY 'Root@123456';
#为 'lhd'@'%' 用户分配主从复制权限
GRANT REPLICATION SLAVE ON *.* TO 'lhd'@'%';
```

- 通过指令，查看两台主库的二进制日志坐标

```sql
show master status ;
# 获得 File binlog.000002 Postion 663
```

![image-20230829145105012](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_v20cv0.png)



##### 3.3.2 从库配置 



1. **Slave1(192.168.200.212)**

<img src="https://lhd88.oss-cn-chengdu.aliyuncs.com/imgs_md/202308291454593.png" alt="image-20230829145412513" style="zoom:50%;" />

- A. 修改配置文件 /etc/my.cnf

```properties
#mysql 服务ID，保证整个集群环境中唯一，取值范围：1 – 232-1，默认为1
server-id=2
```

- B. 重新启动MySQL服务器

```shell
systemctl restart mysqld
```



2. **Slave2(192.168.200.214)**

<img src="https://lhd88.oss-cn-chengdu.aliyuncs.com/imgs_md/202308291457178.png" alt="image-20230829145722090" style="zoom:50%;" />

- A. 修改配置文件 /etc/my.cnf

```properties
#mysql 服务ID，保证整个集群环境中唯一，取值范围：1 – 232-1，默认为1
server-id=4
```

- B. 重新启动MySQL服务器

```shell
systemctl restart mysqld
```



##### 3.3.3 从库关联主库

###### 3.3.3.1 两台从库配置关联的主库

<img src="https://lhd88.oss-cn-chengdu.aliyuncs.com/imgs_md/202308291459921.png" alt="image-20230829145918839" style="zoom:50%;" />



> 需要注意slave1对应的是master1，slave2对应的是master2。

- A. 在 slave1(192.168.200.212)上执行

```sql
CHANGE MASTER TO MASTER_HOST='192.168.200.211', MASTER_USER='itcast',
MASTER_PASSWORD='Root@123456', MASTER_LOG_FILE='binlog.000002',
MASTER_LOG_POS=663;
```

- B. 在 slave2(192.168.200.214)上执行

```sql
CHANGE MASTER TO MASTER_HOST='192.168.200.213', MASTER_USER='itcast',
MASTER_PASSWORD='Root@123456', MASTER_LOG_FILE='binlog.000002',
MASTER_LOG_POS=663;
```

- C. 启动两台从库主从复制，查看从库状态

```sql
start slave;
show slave status \G;
```

![image-20230829150050440](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_unjpvu.png)



###### 3.3.3.2  两台主库相互复制

<img src="https://lhd88.oss-cn-chengdu.aliyuncs.com/imgs_md/202308291503934.png" alt="image-20230829150332816" style="zoom:50%;" />

> Master2 *复制* Master1*，*Master1 *复制* Master2*。*

- A. 在 Master1(192.168.200.211)上执行

```sql
CHANGE MASTER TO MASTER_HOST='192.168.200.213', MASTER_USER='itcast',
MASTER_PASSWORD='Root@123456', MASTER_LOG_FILE='binlog.000002',
MASTER_LOG_POS=663;
```

- B. 在 Master2(192.168.200.213)上执行

```sql
CHANGE MASTER TO MASTER_HOST='192.168.200.211', MASTER_USER='itcast',
MASTER_PASSWORD='Root@123456', MASTER_LOG_FILE='binlog.000002',
MASTER_LOG_POS=663;
```

- C. 启动两台从库主从复制，查看从库状态

```
start slave;
show slave status \G;
```

![image-20230829150736133](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_0i40yg.png)

> 完成后，在Master1,2中执行DML、DDL操作，查看其他数据库执行情况



#### 3.4 读写分离

MyCat控制后台数据库的读写分离和负载均衡由schema.xml文件datahost标签的balance属性控制，通过writeType及switchType来完成失败自动切换的。

##### schema.xml

- 配置逻辑库

```xml
<schema name="ITCAST_RW2" checkSQLschema="true" sqlMaxLimit="100" dataNode="dn7">
</schema>
```

- 配置数据节点

```xml
<dataNode name="dn7" dataHost="dhost7" database="db01" />
```

- 配置节点主机

```xml
<dataHost name="dhost7" maxCon="1000" minCon="10" balance="1" writeType="0"
          dbType="mysql" dbDriver="jdbc" switchType="1" slaveThreshold="100">
    <heartbeat>select user()</heartbeat>
    <writeHost host="master1" url="jdbc:mysql://192.168.200.211:3306?
                                   useSSL=false&amp;serverTimezone=Asia/Shanghai&amp;characterEncoding=utf8"
               user="root" password="1234" >
        <readHost host="slave1" url="jdbc:mysql://192.168.200.212:3306?
                                     useSSL=false&amp;serverTimezone=Asia/Shanghai&amp;characterEncoding=utf8"
                  user="root" password="1234" />
    </writeHost>
    
    <writeHost host="master2" url="jdbc:mysql://192.168.200.213:3306?
                                   useSSL=false&amp;serverTimezone=Asia/Shanghai&amp;characterEncoding=utf8"
               user="root" password="1234" >
        <readHost host="slave2" url="jdbc:mysql://192.168.200.214:3306?
                                     useSSL=false&amp;serverTimezone=Asia/Shanghai&amp;characterEncoding=utf8"
                  user="root" password="1234" />
    </writeHost>
</dataHost>
```

> 具体的对应情况如下

![image-20230829151233062](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E8%BF%90%E7%BB%B4%E6%93%8D%E4%BD%9C/2026_05_05_pooeyx.png)



> 属性说明

> balance="1" 代表全部的 readHost 与 stand by writeHost 参与 select 语句的负载均衡，简 单的说，当双主双从模式(M1->S1，M2->S2，并且 M1 与 M2 互为主备)，正常情况下， M2,S1,S2 都参与 select 语句的负载均衡 ;
>
> writeType
>
> - 0 : 写操作都转发到第1台writeHost, writeHost1挂了, 会切换到writeHost2上; 
> - 1 : 所有的写操作都随机地发送到配置的writeHost上 ; 
>
> switchType 
>
> - -1 : 不自动切换 
>
> - 1 : 自动切换



##### user.xml

配置root用户也可以访问到逻辑库 ITCAST_RW2。

```xml
<user name="root" defaultAccount="true">
    <property name="password">123456</property>
    <property name="schemas">SHOPPING,ITCAST,ITCAST_RW2</property>
    <!-- 表级 DML 权限设置 -->
    <!--
        <privileges check="true">
            <schema name="DB01" dml="0110" >
                <table name="TB_ORDER" dml="1110"></table>
            </schema>
        </privileges>
    -->
</user>
```

