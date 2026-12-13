# Elasticsearch  Linux安装部署

> Elasticsearch 的官方地址：https://www.elastic.co/cn/
>
> 下载地址：https://www.elastic.co/cn/downloads/past-releases#elasticsearch
>
> 下载网址：https://www.elastic.co/cn/downloads/



## 一、环境相关概念

### 1. 单机 & 集群

> ​	单台 Elasticsearch 服务器提供服务，往往都有最大的负载能力，超过这个阈值，服务器 性能就会大大降低甚至不可用，所以生产环境中，一般都是运行在指定服务器集群中。
>
> 除了负载能力，单点服务器也存在其他问题：
>
> - 单台机器存储容量有限
> - 单服务器容易出现单点故障，无法实现高可用
> - 单服务的并发处理能力有限
>
> 配置服务器集群时，集群中节点数量没有限制，大于等于 2 个节点就可以看做是集群了。一 般出于高性能及高可用方面来考虑集群中节点数量都是 3 个以上。



### 2. 集群 Cluster

> 一个集群就是由一个或多个服务器节点组织在一起，共同持有整个的数据，并一起提供 索引和搜索功能。一个 Elasticsearch 集群有一个唯一的名字标识，这个名字默认就 是”elasticsearch”。这个名字是重要的，因为一个节点只能通过指定某个集群的名字，来加入 这个集群。



### 3. 节点 Node

> ​		集群中包含很多服务器，一个节点就是其中的一个服务器。作为集群的一部分，它存储 数据，参与集群的索引和搜索功能。 
>
> ​		一个节点也是由一个名字来标识的，默认情况下，这个名字是一个随机的漫威漫画角色 的名字，这个名字会在启动的时候赋予节点。这个名字对于管理工作来说挺重要的，因为在 这个管理过程中，你会去确定网络中的哪些服务器对应于 Elasticsearch 集群中的哪些节点。 
>
> ​		一个节点可以通过配置集群名称的方式来加入一个指定的集群。默认情况下，每个节点 都会被安排加入到一个叫做“elasticsearch”的集群中，这意味着，如果你在你的网络中启动了 若干个节点，并假定它们能够相互发现彼此，它们将会自动地形成并加入到一个叫做 “elasticsearch”的集群中。



## 二、Kibana 可视化

​		Kibana 是一个免费且开放的用户界面，能够让你对 Elasticsearch 数据进行可视化，并 让你在 Elastic Stack 中进行导航。你可以进行各种操作，从跟踪查询负载，到理解请求如 何流经你的整个应用，都能轻松完成。

> 下载地址：https://artifacts.elastic.co/downloads/kibana/kibana-7.8.0-windows-x86_64.zip
>
> 

- 解压缩下载的 zip 文件
- 修改 config/kibana.yml 文件

```properties
# 默认端口
server.port: 5601
# ES 服务器的地址
elasticsearch.hosts: ["http://localhost:9200"]
# 索引名
kibana.index: ".kibana"
# 支持中文
i18n.locale: "zh-CN"
```

- Windows 环境下执行 bin/kibana.bat 文件

- 通过浏览器访问 : http://localhost:5601



## 三、Windows 单机

### 1. 下载安装包

> 可以解压

![image-20230521141010521](https://minio.opentoolbox.cn/md-images/md/Elasticsearch%20Linux%E5%AE%89%E8%A3%85%E9%83%A8%E7%BD%B2/2026_05_02_005245.png)

![image-20230521141111828](https://minio.opentoolbox.cn/md-images/md/Elasticsearch%20Linux%E5%AE%89%E8%A3%85%E9%83%A8%E7%BD%B2/2026_05_02_929889.png)



- 目录结构

![image-20230521141133345](https://minio.opentoolbox.cn/md-images/md/Elasticsearch%20Linux%E5%AE%89%E8%A3%85%E9%83%A8%E7%BD%B2/2026_05_02_484150.png)

| 目录    | 含义           |
| ------- | -------------- |
| bin     | 可执行脚本目录 |
| config  | 配置目录       |
| jdk     | 内置 JDK 目录  |
| lib     | 类库           |
| logs    | 日志目录       |
| modules | 模块目录       |
| plugins | 插件目录       |



### 2. 启动

> 进入 解压后的bin 文件目录，点击 elasticsearch.bat 文件启动 ES服务
>
> 9300 端口为 Elasticsearch 集群间组件的通信端口
>
> 9200 端口为浏览器访问的 http 协议 RESTful 端口



##  四、Windows 集群

### 1. 部署集群 

> 创建空闲文件夹，在内部复制三个 elasticsearch 服务
>
> 删除data文件夹和log文件夹下的所有内容

![image-20230522202237671](https://minio.opentoolbox.cn/md-images/md/Elasticsearch%20Linux%E5%AE%89%E8%A3%85%E9%83%A8%E7%BD%B2/2026_05_02_489337.png)



> 修改集群文件目录中每个节点的 config/elasticsearch.yml 配置文件

- node1 节点  端口：1001

```properties
#节点 1 的配置信息：
#集群名称，节点之间要保持一致
cluster.name: my-elasticsearch
#节点名称，集群内要唯一
node.name: node-1001
node.master: true
node.data: true
#ip 地址
network.host: localhost
#http 端口
http.port: 1001
#tcp 监听端口
transport.tcp.port: 9301
#discovery.seed_hosts: ["localhost:9301", "localhost:9302","localhost:9303"]
#discovery.zen.fd.ping_timeout: 1m
#discovery.zen.fd.ping_retries: 5
#集群内的可以被选为主节点的节点列表
#cluster.initial_master_nodes: ["node-1", "node-2","node-3"]
#跨域配置
#action.destructive_requires_name: true
http.cors.enabled: true
http.cors.allow-origin: "*"
```



- node2 节点  端口：1002

```properties
#节点 2 的配置信息：
#集群名称，节点之间要保持一致
cluster.name: my-elasticsearch
#节点名称，集群内要唯一
node.name: node-1002
node.master: true
node.data: true
#ip 地址
network.host: localhost
#http 端口
http.port: 1002
#tcp 监听端口
transport.tcp.port: 9302
#候选主节点的地址，在开启服务后可以被选为主节点
discovery.seed_hosts: ["localhost:9301"]
discovery.zen.fd.ping_timeout: 1m
discovery.zen.fd.ping_retries: 5
#集群内的可以被选为主节点的节点列表
#cluster.initial_master_nodes: ["node-1", "node-2","node-3"]
#跨域配置
#action.destructive_requires_name: true
http.cors.enabled: true
http.cors.allow-origin: "*"
```



- node3 节点  端口：1003

```properties
#节点 3 的配置信息：
#集群名称，节点之间要保持一致
cluster.name: my-elasticsearch
#节点名称，集群内要唯一
node.name: node-1003
node.master: true
node.data: true
#ip 地址
network.host: localhost
#http 端口
http.port: 1003
#tcp 监听端口
transport.tcp.port: 9303
#候选主节点的地址，在开启服务后可以被选为主节点
discovery.seed_hosts: ["localhost:9301", "localhost:9302"]
discovery.zen.fd.ping_timeout: 1m
discovery.zen.fd.ping_retries: 5
#集群内的可以被选为主节点的节点列表
#cluster.initial_master_nodes: ["node-1", "node-2","node-3"]
#跨域配置
#action.destructive_requires_name: true
http.cors.enabled: true
http.cors.allow-origin: "*"
```



### 2. 启动集群

> 分别双击执行 bin/elasticsearch.bat, 启动节点服务器，启动后，会自动加入指定名称的 集群
>
> 需要从上到下依次启动



### 3. 测试集群

```apl
# GET请求 获得集群的状况 
http://127.0.0.1:{port}/_cluster/health

# port 可以是集群中正常运行的任何端口
# eg: http://127.0.0.1:1001/_cluster/health
```

> **响应结果如下**
>
> - status参数
>   - green：所有的分片机和副本分片都正常运行
>   - yellow：所有的分片机都正常运行，副本分片存在异常运行
>   - red：有主分片机异常运行

```json
// 响应的结果
{
    // 集群名
    "cluster_name": "my-elasticsearch",
    "status": "green",
    "timed_out": false,
    "number_of_nodes": 2,
    "number_of_data_nodes": 2,
    // 文档数量
    "active_primary_shards": 2,
    "active_shards": 4,
    "relocating_shards": 0,
    "initializing_shards": 0,
    "unassigned_shards": 0,
    "delayed_unassigned_shards": 0,
    "number_of_pending_tasks": 0,
    "number_of_in_flight_fetch": 0,
    "task_max_waiting_in_queue_millis": 0,
    "active_shards_percent_as_number": 100
}
```



## 五、Linux 单机部署

### 1.  单机部署 ES7

#### 1.1 下载软件

> 软件下载地址：https://www.elastic.co/cn/downloads/past-releases/elasticsearch-7-8-0
>
> 选择LINUX X86_64

![image-20230522205554361](https://minio.opentoolbox.cn/md-images/md/Elasticsearch%20Linux%E5%AE%89%E8%A3%85%E9%83%A8%E7%BD%B2/2026_05_02_945934.png)



#### 1.2 安装软件

- 解压文件

```shell
# 解压缩
tar -zxvf elasticsearch-7.8.0-linux-x86_64.tar.gz -C /usr/local
# 改名
mv elasticsearch-7.8.0 es7.8
```



- 创建用户

> 因为安全问题，Elasticsearch 不允许 root 用户直接运行，所以要创建新用户，在 root 用 户中创建新用户

```shell
#创建分组
groupadd esgroup

#新增 esuser 用户
useradd esuser 

#为 esuser 用户设置密码 密码123456
passwd esuser

#如果错了，可以删除再加
userdel -r es 

#文件夹所有者
chown -R esuser:esgroup /usr/local/es7.8 

#切换到es用户
su esuser
```



- 修改配置文件

> 修改es7.8/config/elasticsearch.yml 文件
>
> vim config/elasticsearch.yml

```properties
# 加入如下配置
cluster.name: elasticsearch
node.name: node-1
network.host: 0.0.0.0
http.port: 9200
cluster.initial_master_nodes: ["node-1"]
```

> 修改/etc/security/limits.conf 
>
> sudo vim /etc/security/limits.conf 

```properties
# 在文件末尾中增加下面内容
# 每个进程可以打开的文件数的限制
es soft nofile 65536
es hard nofile 65536
```

>修改/etc/security/limits.d/20-nproc.conf
>
>vim /etc/security/limits.d/20-nproc.conf

```properties
# 在文件末尾中增加下面内容
# 每个进程可以打开的文件数的限制
es soft nofile 65536
es hard nofile 65536
# 操作系统级别对每个用户创建的进程数的限制
* hard nproc 4096
# 注：* 带表 Linux 所有用户名称
```

> 修改/etc/sysctl.conf
>
> vim /etc/sysctl.conf

```properties
# 在文件中增加下面内容
# 一个进程可以拥有的 VMA(虚拟内存区域)的数量,默认值为 65536
vm.max_map_count=655360
```

> 重新加载

```shell
sysctl -p
```



#### 1.3 启动es7

```shell
# 切换到es用户 不切换会报错
su es

# 切换到解压目录
cd /usr/local/es7.8/
#启动
bin/elasticsearch
#后台启动
bin/elasticsearch -d
```

> 浏览器中输入地址：http://虚拟机地址:9200/
>
> 关闭防火墙
>
> ```shell
> #暂时关闭防火墙
> systemctl stop firewalld
> #永久关闭防火墙
> systemctl enable firewalld.service #打开放货抢永久性生效，重启后不会复原
> systemctl disable firewalld.service #关闭防火墙，永久性生效，重启后不会复原
> ```





### 2. 单机部署 ES8

#### 2.1 下载 ES8

- 下载8以上的elasticsearch

![image-20230523202553097](https://minio.opentoolbox.cn/md-images/md/Elasticsearch%20Linux%E5%AE%89%E8%A3%85%E9%83%A8%E7%BD%B2/2026_05_02_525270.png)

- 上传文件到linux目录，并解压目录

> 我的操作目录是 /usr/local
>
> 自己选择目录，上传elasticsearch-8.1.0-linux-x86_64.tar.gz到 /usr/lcoal/tarfile
>
> 解压文件
>
> tar -xzvf elasticsearch-8.1.0-linux-x86_64.tar.gz  -C /usr/local

- 目录结构

```shell
drwxr-xr-x.  2 root root   4096 Mar  3  2022 bin
drwxr-xr-x.  3 root root    210 May 23 08:24 config
drwxr-xr-x.  9 root root    121 Mar  3  2022 jdk
drwxr-xr-x.  3 root root   4096 Mar  3  2022 lib
-rw-r--r--.  1 root root   3860 Mar  3  2022 LICENSE.txt
drwxr-xr-x.  2 root root      6 Mar  3  2022 logs
drwxr-xr-x. 66 root root   4096 Mar  3  2022 modules
-rw-r--r--.  1 root root 858797 Mar  3  2022 NOTICE.txt
drwxr-xr-x.  2 root root      6 Mar  3  2022 plugins
-rw-r--r--.  1 root root   2710 Mar  3  2022 README.asciidoc
```
| 目录    | 含义           |
| ------- | -------------- |
| bin     | 可执行脚本目录 |
| config  | 配置目录       |
| jdk     | 内置 JDK 目录  |
| lib     | 类库           |
| logs    | 日志目录       |
| modules | 模块目录       |
| plugins | 插件目录       |



#### 2.2 初始化

##### = 初始化配置

- 创建用户esuser

> 无法以root身份运行elasticserch

```shell
#创建分组
groupadd esgroup
#创建用户密码
useradd esuser -p 123456
#给用户分配权限
chown -R esuser:esgroup /usr/local/elasticsearch-8.4.3
```

- 修改/etc/sysctl.conf

```shell
#在文件的最后一行添加
# 解决最大虚拟内存区域vm.max_map_count [65530]太低了，至少增加到 [262144]
vm.max_map_count=262144
```

- 修改/config/elasticsearch.yml

```properties
# 在文件夹的最后一行添加
# 解决[.geoip_databases]  index are active  问题
ngest.geoip.downloader.enabled: false
# 解决跨域
http.cors.enabled: true 
http.cors.enabled: true 
```



##### = 认证

- 修改认证配置

```shell
#切换到root用户
su root
#进入config文件夹
cd /usr/local/elasticsearch-8.4.3/config
#修改elasticsearch.yml 配置信息
vi elasticsearch.yml
```

```properties
#关闭xpack认证 true 改成 false
xpack.security.enabled: true
#与客户端http链接是否加密，先选择不加密 true 改成 false
xpack.security.http.ssl: true
```

- 设置用户密码

```shell
#进入elaticsearch bin目录下面
cd /usr/local/elasticsearch-8.4.3/bin
#设置密码
./elasticsearch-setup-passwords interactive

#重置密码
./elasticsearch-reset-password -u elastic

#设置自己想设置的密码
./elasticsearch-reset-password -u elastic -i
```









#### 2.3 启动 ES8

- 开启端口

```shell
#将9200加入白名单
firewall-cmd --zone=public --add-port=9200/tcp --permanent
#刷新防火墙
systemctl restart firewalld.service
```

- 启动

```shell
bin/elasticsearch
# 第一次启动会出现以下配置，最好复制一下
```

```shell
# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
✅ Elasticsearch security features have been automatically configured!
✅ Authentication is enabled and cluster connections are encrypted.
ℹ️ Password for the elastic user (reset with `bin/elasticsearch-reset-password -u elastic`):
 O3x0hfu7i=ZbQvlktCnd
 
❌ Unable to generate an enrollment token for Kibana instances, try invoking 
`bin/elasticsearch-create-enrollment-token -s kibana`.
❌ An enrollment token to enroll new nodes wasn't generated. To add nodes 
and enroll them into this cluster:
• On this node:
 ⁃ Create an enrollment token with 
`bin/elasticsearch-create-enrollment-token -s node`.
 ⁃ Restart Elasticsearch.
• On other nodes:
 ⁃ Start Elasticsearch with `bin/elasticsearch --enrollment-token <token>`, 
using the enrollment token that you generated.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
━━━━━━━━━━
```

> **Password for the elastic user (reset with `bin/elasticsearch-reset-password -u elastic`)**
>
> **es用户信息密码**: 并且可以通过bin/elasticsearch-reset-password -u elastic重置
>
> **Configure Kibana to use this cluster**
>
> kibana初始化与es链接SSl的token 有效期`30分钟` :过期使用bin/elasticsearch-create-enrollment- token -s kibana 再次创建



#### 2.4 设置开启自启动

- 将elasticsearch 添加到系统服务

```shell
#切换root用户
su root
#进入到目录
cd /etc/init.d   
#创建elasticsearch系统启动服务文件 　　
vi elasticsearch 　
```



- 编写启动脚本

```shell
#!/bin/bash
#chkconfig: 345 63 37
#description: elasticsearch
#processname: elasticsearch-8.4.3
# 这个目录是你Es所在文件夹的目录
export ES_HOME=/usr/local/elasticsearch-8.4.3
case $1 in
start)
    su esuser<<!
    cd $ES_HOME
    ./bin/elasticsearch -d -p pid
    exit
!
    echo "elasticsearch is started"
    ;;
stop)
    pid=`cat $ES_HOME/pid`
    kill -9 $pid
    echo "elasticsearch is stopped"
    ;;
restart)   
    pid=`cat $ES_HOME/pid`
    kill -9 $pid
    echo "elasticsearch is stopped"
    sleep 1
    su esuser<<!
    cd $ES_HOME
    ./bin/elasticsearch -d -p pid
    exit
!
    echo "elasticsearch is started"
    ;;
*)
    echo "start|stop|restart"
    ;;
esac
exit 0
```

- 给elasticsearch 文件赋权限

```shell
chmod 777 elasticsearch
```

- 添加到系统服务

```shell
# 添加系统服务
chkconfig --add elasticsearch
# 删除系统服务
chkconfig --del elasticsearch
```

- 服务启动、重启、关闭

```shell
# 启动服务
service elasticsearch start
# 停止服务
service elasticsearch stop
# 重启服务
service elasticsearch restart
```

- 开机启动服务

```shell
# 开启开机自动启动服务
chkconfig elasticsearch on
# 关闭开机自动启动服务
chkconfig elasticsearch off
```



## 六、Linux 集群部署

### 1. ES7 集群部署

#### （1）集群配置

> 在多台linux系统上分别单机部署elasticsearch7，
>
> 只有config/elasticsearch.yml 的配置方法不同，
>
> 其他的linux和下面配置相同，只需要改不能重复的部分

**node-1**

```properties
# 加入如下配置
#集群名称
cluster.name: cluster-es
#节点名称，每个节点的名称不能重复
node.name: node-1
#ip 地址，每个节点的地址不能重复
network.host: linux1
#是不是有资格主节点
node.master: true
node.data: true
http.port: 9200
# head 插件需要这打开这两个配置
http.cors.allow-origin: "*"
http.cors.enabled: true
http.max_content_length: 200mb
#es7.x 之后新增的配置，初始化一个新的集群时需要此配置来选举 master
cluster.initial_master_nodes: ["node-1"]
#es7.x 之后新增的配置，节点发现
discovery.seed_hosts: ["linux1:9300","linux2:9300","linux3:9300"]
gateway.recover_after_nodes: 2
network.tcp.keep_alive: true
network.tcp.no_delay: true
transport.tcp.compress: true
#集群内同时启动的数据任务个数，默认是 2 个
cluster.routing.allocation.cluster_concurrent_rebalance: 16
#添加或删除节点及负载均衡时并发恢复的线程个数，默认 4 个
cluster.routing.allocation.node_concurrent_recoveries: 16
#初始化数据恢复时，并发恢复线程的个数，默认 4 个
cluster.routing.allocation.node_initial_primaries_recoveries: 16
```



#### （2）测试集群

```apl
# 浏览器输入
http://192.168.56.102:9200/_cat/nodes
```



### 2. ES8 集群部署

#### （1）集群配置

> 按照ES8linux单机部署完成安装下载，在3台linux上
>
> 不通节点的配置会有不同，下面开始配置第一台

##### = 单一节点初始化

> **配置JDK**
>
> 当前安装 ES 版本为 8.1.0，自带 JDK，所以当前 Linux 虚拟机节点无需配置 Java 环境



> **创建 linux 新用户 es**，**数据文件**，**证书目录**, 并修改 Elasticsearch 文件拥有者

```shell
# 新增 es 用户
useradd es
# 为 es 用户设置密码
passwd es
# 创建数据文件目录
mkdir elasticsearch-8.1.0/data
# 创建证书目录
mkdir elasticsearch-8.1.0/config/certs
#切换目录
cd elasticsearch-8.1.0

# 修改文件拥有者
chown -R es:123456 elasticsearch-8.1.0
```



> **设置集群多节点通信密钥**

```shell
# 切换用户
su es

# 签发 ca 证书，过程中需按两次回车键
bin/elasticsearch-certutil ca

# 用 ca 证书签发节点证书，过程中需按三次回车键
bin/elasticsearch-certutil cert --ca elastic-stack-ca.p12

# 将生成的证书文件移动到 config/certs 目录中
mv elastic-stack-ca.p12 elastic-certificates.p12 config/certs
```



> **设置集群多节点 HTTP 证书**

```shell
# 签发 Https 证书
bin/elasticsearch-certutil http
```

```shell
Generate a CSR? [y/N]n

Use an existing CA? [y/N]y
```



```shell
# 指定证书路径
Please enter the full pathname to the Certificate Authority that you wish to
use for signing your new http certificate. This can be in PKCS#12 (.p12), JKS
(.jks) or PEM (.crt, .key, .pem) format.
CA Path: certs/elastic-stack-ca.p12


# 无需密码输入
Reading a PKCS12 keystore requires a password.
It is possible for the keystore's password to be blank,
in which case you can simply press <ENTER> at the prompt
Password for elastic-stack-ca.p12:

# 设置证书失效时间 y代表年
You may enter the validity period in years (e.g. 3Y), months (e.g. 18M), or days (e.g. 90D)

For how long should your certificate be valid? [5y] 20y

# 无需每个节点配置证书
However, if you do not have a common domain name, and you expect to add
additional nodes to your cluster in the future, then you should generate a
certificate per node so that you can more easily generate new certificates when
you provision new nodes.

Generate a certificate per node? [y/N]n

# 输出连接到第一个节点的所有主机名称
However, if you do not have a common domain name, and you expect to add
additional nodes to your cluster in the future, then you should generate a
certificate per node so that you can more easily generate new certificates when
you provision new nodes.

Generate a certificate per node? [y/N]


# 输出连接到第一个节点的所有主机 IP 地址

# 不改变证书选项配置

# 不给证书加密，按键输入两次回车
```



> **获得证书文件**

- 解压刚刚生成的 zip 包

```shell
unzip elasticsearch-ssl-http.zip
```

- 将解压后的证书文件移动到 config/certs 目录中

```shell
mv elasticsearch/http.p12 kibana/elasticsearch-ca.pem config/certs
```



> **修改主配置文件**：config/elasticsearch.yml

```properties
# 设置 ES 集群名称
cluster.name: es-cluster 
# 设置集群中当前节点名称
node.name: es-node-1
# 设置数据，日志文件路径
path.data: /opt/module/elasticsearch-8.1.0/data
path.logs: /opt/module/elasticsearch-8.1.0/log
# 设置网络访问节点
network.host: linux1
# 设置网络访问端口
http.port: 9200
# 初始节点
discovery.seed_hosts: ["linux1"]
# 安全认证
xpack.security.enabled: true
xpack.security.enrollment.enabled: true
xpack.security.http.ssl:
    enabled: true
    keystore.path: /opt/module/elasticsearch-8.1.0/config/certs/http.p12
    truststore.path: /opt/module/elasticsearch-8.1.0/config/certs/http.p12
xpack.security.transport.ssl:
    enabled: true
    verification_mode: certificate
    keystore.path: 
		/opt/module/elasticsearch-8.1.0/config/certs/elastic-certificates.p12
	truststore.path: 
		/opt/module/elasticsearch-8.1.0/config/certs/elastic-certificates.p12
# 此处需注意，es-node-1 为上面配置的节点名称
cluster.initial_master_nodes: ["es-node-1"]
http.host: [_local_, _site_]
ingest.geoip.downloader.enabled: false
xpack.security.http.ssl.client_authentication: none
```



##### = 其他节点配置

> 修改集群中其他节点的配置文件：config/elasticsearch.yml
>
> 证书直接拷贝，其他步骤完全相同，配置文件中修改如下内容即可

```properties
# 设置节点名称
node.name: es-node-2
# 设置网络访问主机
network.host: linux2
```

```properties
# 设置节点名称
node.name: es-node-3
# 设置网络访问主机
network.host: linux3
```



#### （2）启动 ES 软件

```shell
# 启动 ES 软件
bin/elasticsearch
# 第一次成功启动后，会显示密码，请记住，访问时需要。只有第一次才有
```

- 下面输出的信息对于多节点集群配置以及 kibana 配置很重要

```shell
# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
━━━━━━━━━━━
✅ Elasticsearch security features have been automatically configured!
✅ Authentication is enabled and cluster connections are encrypted.
ℹ️ Password for the elastic user (reset with 
`bin/elasticsearch-reset-password -u elastic`):
 O3x0hfu7i=ZbQvlktCnd
❌ Unable to generate an enrollment token for Kibana instances, try invoking 
`bin/elasticsearch-create-enrollment-token -s kibana`.
❌ An enrollment token to enroll new nodes wasn't generated. To add nodes 
and enroll them into this cluster:
• On this node:
 ⁃ Create an enrollment token with 
`bin/elasticsearch-create-enrollment-token -s node`.
 ⁃ Restart Elasticsearch.
• On other nodes:
 ⁃ Start Elasticsearch with `bin/elasticsearch --enrollment-token <token>`, 
using the enrollment token that you generated.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
━━━━━━━━━━
```



> **访问服务器节点** https://虚拟机地址:9200



集群启动

> 依次启动集群的三台服务器节点, 不要忘记切换用户后再启动

```shell
# linux1:
# 后台启动服务
bin/elasticsearch -d


# linux2:
# 后台启动服务
bin/elasticsearch -d


# linux3:
# 后台启动服务
bin/elasticsearch -d
```





## 七、Docker 安装部署

### 1. 前置准备

#### 1.1 系统环境要求（生产级标准）

- 硬件配置：物理内存≥4GB（推荐8GB以上），CPU≥2核心，磁盘≥20GB（SSD优先，避免NAS/SAN），节点间带宽≥1Gbps、延迟<10ms（集群部署要求）；ES8.x最低内存要求为2GB，生产环境建议翻倍配置以保障性能。

- 软件依赖：已安装Docker（20.10+）、Docker Compose（2.10+），确保Docker服务正常运行；ES8.x需依赖Java 11+（镜像内置，无需额外安装），ES7.x依赖Java 8+（镜像内置）。

- 系统优化：ES对系统参数有特殊要求，需提前优化，避免启动失败或性能瓶颈。

#### 1.2 系统参数优化（必做）

执行以下命令优化系统参数，确保ES稳定运行，所有命令需以root账号执行：

```bash
# 1. 修改虚拟内存参数（ES需大量内存映射文件，默认值过小会导致启动失败）
sudo sysctl -w vm.max_map_count=262144  # 临时生效
echo 'vm.max_map_count=262144' | sudo tee -a /etc/sysctl.conf  # 永久生效
sudo sysctl -p  # 重新加载配置
sysctl vm.max_map_count  # 验证修改

# 2. 修改文件描述符限制（ES需要大量文件句柄）
ulimit -n 65536  # 临时生效（当前会话）
sudo vi /etc/security/limits.conf  # 永久生效，末尾添加以下内容
# 新增内容开始
* soft nofile 65536
* hard nofile 65536
* soft nproc 4096
* hard nproc 4096
# 新增内容结束

# 3. 禁用swap（ES对内存访问速度敏感，使用swap会严重影响性能）
sudo swapoff -a  # 临时禁用
sudo vi /etc/fstab  # 永久禁用，注释掉所有含swap的行
free -h  # 验证swap已禁用
```

#### 1.3 镜像拉取

优先拉取官方稳定版镜像，国内用户可配置Docker镜像加速器提升拉取速度；ES7.x推荐7.17.x（长期支持版），ES8.x推荐8.11.x+（稳定版），避免使用latest标签导致版本不可控。

- Docker Hub官方镜像

```bash
# ES7.x 拉取（以7.17.15为例）
docker pull elasticsearch:7.17.15

# ES8.x 拉取（以8.11.1为例）
docker pull elasticsearch:8.11.1

# 验证镜像
docker images | grep elasticsearch
```

- Elastic 官方推荐镜像 ：更新更及时、官方维护、安全策略同步、企业版功能一致   https://www.docker.elastic.co

```bash
# ES7.x 拉取（以7.17.15为例）
docker pull docker.elastic.co/elasticsearch/elasticsearch:7.17.15

# ES8.x 拉取（以8.11.1为例）
docker pull docker.elastic.co/elasticsearch/elasticsearch:8.11.1

# 验证镜像
docker images | grep docker.elastic.co/elasticsearch/elasticsearch
```

#### 1.4 目录准备（数据持久化，必做）

为避免容器删除导致数据丢失，需在宿主机创建目录用于挂载ES的数据、日志、配置文件，并设置正确权限（ES容器内用户默认UID为1000，需确保目录可写）。

```bash
# 通用目录结构（可根据版本创建子目录区分）
# ES7.x 目录
mkdir -p /home/es7/{data,logs,config}
# ES8.x 目录
mkdir -p /home/es8/{data,logs,config}

# 设置权限（关键，避免权限拒绝）
chmod -R 777 /home/es7
chmod -R 777 /home/es8
chown -R 1000:1000 /home/es7  # 匹配容器内用户UID
chown -R 1000:1000 /home/es8
```

### 2. ES7.x 部署（7.17.x为例）

#### 2.1 单机部署

##### 2.1.1 部署命令

生产环境需配置JVM内存、数据持久化、网络映射，关闭不必要的调试功能，确保稳定性：

- 生产场景

```bash
docker run -d \
  --name es7-single \
  --hostname es7-node1 \
  --restart=always  # 容器异常自动重启（生产必配）
  -p 9200:9200  # HTTP访问端口（REST API）
  -p 9300:9300  # 集群通信端口
  -v /home/es7/data:/usr/share/elasticsearch/data  # 数据持久化
  -v /home/es7/logs:/usr/share/elasticsearch/logs  # 日志持久化
  -v /home/es7/config:/usr/share/elasticsearch/config  # 配置挂载
  -e "ES_JAVA_OPTS=-Xms2g -Xmx2g"  # JVM内存（建议为物理内存50%，不超过31GB）
  -e "discovery.type=single-node"  # 单节点模式（禁用集群发现）
  -e "cluster.name=es7-cluster"  # 集群名称（单机可自定义）
  -e "node.name=es7-node1"  # 节点名称（唯一）
  -e "network.host=0.0.0.0"  # 允许外部访问
  docker.elastic.co/elasticsearch/elasticsearch:7.17.15
```

- 测试场景

```bash
docker run -d \
  --name es7-single \
  --hostname es7-node1 \
  --restart=always  # 容器异常自动重启（生产必配）
  -p 9200:9200  # HTTP访问端口（REST API）
  -p 9300:9300  # 集群通信端口
  -e "ES_JAVA_OPTS=-Xms2g -Xmx2g"  # JVM内存（建议为物理内存50%，不超过31GB）
  -e "discovery.type=single-node"  # 单节点模式（禁用集群发现）
  -e "node.name=es7-node1"  # 节点名称（唯一）
  -e "network.host=0.0.0.0"  # 允许外部访问
  docker.elastic.co/elasticsearch/elasticsearch:7.17.15
```



##### 2.1.2 部署验证

```bash
# 1. 查看容器状态（确保Up状态）
docker ps | grep es7-single

# 2. 查看容器日志（无报错即为启动成功）
docker logs -f es7-single

# 3. 访问ES接口（返回JSON即为正常）
curl http://localhost:9200
# 正常返回示例（截取关键部分）
{
  "name" : "es7-node1",
  "cluster_name" : "es7-cluster",
  "version" : {
    "number" : "7.17.15",
    "build_flavor" : "default",
    "build_type" : "docker"
  },
  "tagline" : "You Know, for Search"
}
```

#### 2.2 集群部署（生产高可用场景，3节点为例）

生产集群推荐3节点（奇数，防止脑裂），节点角色分工：1个主节点（负责集群管理）、2个数据节点（负责数据存储与检索）；使用Docker Compose部署，简化配置与运维。

##### 2.2.1 创建Docker Compose配置文件

在宿主机创建 `es7-cluster.yml` 文件，内容如下：

```yaml
version: '3.8'
services:
  # 主节点（es7-master）
  es7-master:
    image: docker.elastic.co/elasticsearch/elasticsearch:7.17.15
    container_name: es7-master
    restart: always
    ports:
      - "9200:9200"
    volumes:
      - /home/es7/master/data:/usr/share/elasticsearch/data
      - /home/es7/master/logs:/usr/share/elasticsearch/logs
      - /home/es7/master/config:/usr/share/elasticsearch/config
    environment:
      - ES_JAVA_OPTS=-Xms2g -Xmx2g
      - cluster.name=es7-cluster
      - node.name=es7-master
      - node.master=true  # 标记为主节点
      - node.data=false  # 不存储数据
      - discovery.seed_hosts=es7-data1,es7-data2  # 集群节点列表
      - cluster.initial_master_nodes=es7-master  # 初始主节点
      - network.host=0.0.0.0

  # 数据节点1（es7-data1）
  es7-data1:
    image: docker.elastic.co/elasticsearch/elasticsearch:7.17.15
    container_name: es7-data1
    restart: always
    ports:
      - "9201:9200"
    volumes:
      - /home/es7/data1/data:/usr/share/elasticsearch/data
      - /home/es7/data1/logs:/usr/share/elasticsearch/logs
    environment:
      - ES_JAVA_OPTS=-Xms2g -Xmx2g
      - cluster.name=es7-cluster
      - node.name=es7-data1
      - node.master=false  # 不成为主节点
      - node.data=true  # 存储数据
      - discovery.seed_hosts=es7-master,es7-data2
      - cluster.initial_master_nodes=es7-master
      - network.host=0.0.0.0

  # 数据节点2（es7-data2）
  es7-data2:
    image: docker.elastic.co/elasticsearch/elasticsearch:7.17.15
    container_name: es7-data2
    restart: always
    ports:
      - "9202:9200"
    volumes:
      - /home/es7/data2/data:/usr/share/elasticsearch/data
      - /home/es7/data2/logs:/usr/share/elasticsearch/logs
    environment:
      - ES_JAVA_OPTS=-Xms2g -Xmx2g
      - cluster.name=es7-cluster
      - node.name=es7-data2
      - node.master=false
      - node.data=true
      - discovery.seed_hosts=es7-master,es7-data1
      - cluster.initial_master_nodes=es7-master
      - network.host=0.0.0.0

# 自定义网络（确保集群节点通信）
networks:
  default:
    name: es7-network
    driver: bridge
```

##### 2.2.2 启动集群

```bash
# 启动集群（后台运行）
docker compose -f es7-cluster.yml up -d

# 查看集群容器状态（3个容器均为Up状态）
docker compose -f es7-cluster.yml ps

# 查看集群日志（可选，排查启动问题）
docker compose -f es7-cluster.yml logs -f
```

##### 2.2.3 集群验证

```bash
# 查看集群健康状态（green为健康，yellow为警告，red为异常）
curl http://localhost:9200/_cluster/health
# 正常返回（green表示所有分片可用）
{
  "cluster_name":"es7-cluster",
  "status":"green",
  "timed_out":false,
  "number_of_nodes":3,
  "number_of_data_nodes":2,
  "active_primary_shards":0,
  "active_shards":0
}

# 查看集群节点列表
curl http://localhost:9200/_cat/nodes?v
```

### 3. ES8.x 部署（8.11.1为例）

ES8.x与7.x核心差异：默认开启安全功能（TLS加密、账号密码认证）、Java版本升级为11+、配置精简、内置向量支持，部署时需重点处理安全配置，其余流程与7.x类似。

#### 3.1 单机部署（生产轻量场景）

##### 3.1.1 部署命令

ES8.x默认开启SSL和账号密码认证，生产环境可根据需求简化（关闭HTTP/Transport SSL，仅保留账号密码），方便业务对接：

- 生产场景

```bash
docker run -d \
  --name es8-single \
  --hostname es8-node1 \
  --restart=always \
  --privileged \
  -p 9200:9200 \
  -p 9300:9300 \
  -v /home/es8/data:/usr/share/elasticsearch/data \
  -v /home/es8/logs:/usr/share/elasticsearch/logs \
  -v /home/es8/config:/usr/share/elasticsearch/config \ # 需要添加自定义的配置，不然无法启动成功
  -e "ES_JAVA_OPTS=-Xms2g -Xmx2g" \
  -e "discovery.type=single-node" \
  -e "cluster.name=es8-cluster" \
  -e "node.name=es8-node1" \
  -e "network.host=0.0.0.0" \
  -e "xpack.security.enabled=true"  # 启用账号密码认证（生产必配）
  -e "xpack.security.transport.ssl.enabled=false"  # 关闭传输层SSL（简化配置）
  -e "xpack.security.http.ssl.enabled=false"  # 关闭HTTP层SSL（简化配置）
  -e "ELASTIC_PASSWORD=Es@123456"  # 初始化elastic超级管理员密码（自定义，需符合复杂度）
  docker.elastic.co/elasticsearch/elasticsearch:8.11.1
```

- 测试场景

```bash
docker run -d \
  --name elasticsearch \
  --hostname es8-node1 \
  --restart=always \
  --privileged \
  -p 9200:9200 \
  -p 9300:9300 \
  -v /home/es8/data:/usr/share/elasticsearch/data \
  -v /home/es8/logs:/usr/share/elasticsearch/logs \
  -e "ES_JAVA_OPTS=-Xms1g -Xmx2g" \
  -e "discovery.type=single-node" \
  -e "cluster.name=es8-cluster" \
  -e "node.name=es8-node1" \
  -e "network.host=0.0.0.0" \
  -e "xpack.security.enabled=true" \
  -e "xpack.security.transport.ssl.enabled=false" \
  -e "xpack.security.http.ssl.enabled=false" \
  -e "ELASTIC_PASSWORD=Es@123456" \
  docker.elastic.co/elasticsearch/elasticsearch:8.15.0
```



##### 3.1.2 部署验证

```bash
# 1. 查看容器状态和日志（确认无报错）
docker ps | grep es8-single
docker logs -f es8-single

# 2. 带账号密码访问ES接口（返回JSON即为正常）
curl -u elastic:Es@123456 http://localhost:9200
# 正常返回示例（截取关键部分）
{
  "name" : "es8-node1",
  "cluster_name" : "es8-cluster",
  "version" : {
    "number" : "8.11.1",
    "build_flavor" : "default",
    "build_type" : "docker"
  },
  "tagline" : "You Know, for Search"
}
```

##### 3.1.3 安装 IK分词器

- 安装ik

```bash
docker exec -it elasticsearch bin/elasticsearch-plugin install \
https://get.infini.cloud/elasticsearch/analysis-ik/8.11.0
```

- 重启容器

```bash
docker restart elasticsearch
```



#### 3.2 集群部署（生产高可用场景，3节点为例）

ES8.x集群需处理安全认证（集群节点间通信、账号密码），推荐使用Docker Compose部署，统一管理节点配置，确保集群通信正常。

##### 3.2.1 创建Docker Compose配置文件

创建 `es8-cluster.yml` 文件，内容如下（简化SSL配置，生产可开启完整加密）：

```yaml
version: '3.8'
services:
  # 主节点（es8-master）
  es8-master:
    image: elasticsearch:8.11.1
    container_name: es8-master
    restart: always
    ports:
      - "9200:9200"
    volumes:
      - /home/es8/master/data:/usr/share/elasticsearch/data
      - /home/es8/master/logs:/usr/share/elasticsearch/logs
      - /home/es8/master/config:/usr/share/elasticsearch/config
    environment:
      - ES_JAVA_OPTS=-Xms2g -Xmx2g
      - cluster.name=es8-cluster
      - node.name=es8-master
      - node.master=true
      - node.data=false
      - discovery.seed_hosts=es8-data1,es8-data2
      - cluster.initial_master_nodes=es8-master
      - network.host=0.0.0.0
      - xpack.security.enabled=true
      - xpack.security.transport.ssl.enabled=false
      - xpack.security.http.ssl.enabled=false
      - ELASTIC_PASSWORD=Es@123456

  # 数据节点1（es8-data1）
  es8-data1:
    image: elasticsearch:8.11.1
    container_name: es8-data1
    restart: always
    ports:
      - "9201:9200"
    volumes:
      - /home/es8/data1/data:/usr/share/elasticsearch/data
      - /home/es8/data1/logs:/usr/share/elasticsearch/logs
    environment:
      - ES_JAVA_OPTS=-Xms2g -Xmx2g
      - cluster.name=es8-cluster
      - node.name=es8-data1
      - node.master=false
      - node.data=true
      - discovery.seed_hosts=es8-master,es8-data2
      - cluster.initial_master_nodes=es8-master
      - network.host=0.0.0.0
      - xpack.security.enabled=true
      - xpack.security.transport.ssl.enabled=false
      - xpack.security.http.ssl.enabled=false
      - ELASTIC_PASSWORD=Es@123456

  # 数据节点2（es8-data2）
  es8-data2:
    image: elasticsearch:8.11.1
    container_name: es8-data2
    restart: always
    ports:
      - "9202:9200"
    volumes:
      - /home/es8/data2/data:/usr/share/elasticsearch/data
      - /home/es8/data2/logs:/usr/share/elasticsearch/logs
    environment:
      - ES_JAVA_OPTS=-Xms2g -Xmx2g
      - cluster.name=es8-cluster
      - node.name=es8-data2
      - node.master=false
      - node.data=true
      - discovery.seed_hosts=es8-master,es8-data1
      - cluster.initial_master_nodes=es8-master
      - network.host=0.0.0.0
      - xpack.security.enabled=true
      - xpack.security.transport.ssl.enabled=false
      - xpack.security.http.ssl.enabled=false
      - ELASTIC_PASSWORD=Es@123456

# 自定义集群网络
networks:
  default:
    name: es8-network
    driver: bridge
```

##### 3.2.2 启动集群与验证

```bash
# 启动集群
docker compose -f es8-cluster.yml up -d

# 查看容器状态
docker compose -f es8-cluster.yml ps

# 验证集群健康状态（带账号密码）
curl -u elastic:Es@123456 http://localhost:9200/_cluster/health
# 正常返回（green状态）
{
  "cluster_name":"es8-cluster",
  "status":"green",
  "timed_out":false,
  "number_of_nodes":3,
  "number_of_data_nodes":2
}

# 查看集群节点列表
curl -u elastic:Es@123456 http://localhost:9200/_cat/nodes?v
```



### 4. 生产环境关键配置与注意事项

#### 4.1 通用注意事项

- 数据持久化：必须挂载宿主机目录，避免容器删除导致数据丢失；定期备份数据目录（推荐每日备份），防止数据损坏。

- JVM内存配置：生产环境建议设置为物理内存的50%，最大不超过31GB（JVM在32GB以上内存时会启用压缩指针，反而影响性能）；避免内存不足导致ES崩溃或GC频繁。

- 安全加固：开启防火墙，仅开放9200（业务访问）、9300（集群内部）端口；ES8.x必须启用账号密码认证，ES7.x建议手动开启xpack.security；生产环境推荐开启SSL加密通信，防止数据泄露。

- 日志管理：挂载日志目录，定期清理日志（避免磁盘占满）；可集成ELK栈自身实现日志监控与分析。

- 资源限制：通过Docker参数限制ES容器的CPU、内存使用，避免占用过多主机资源，影响其他服务；例如添加 `--memory=4g --cpus=2` 限制资源。

#### 4.2 ES7.x与ES8.x部署差异总结

核心差异集中在安全配置和依赖环境，部署时需重点区分，避免配置错误导致启动失败：

- 安全配置：ES7.x默认关闭安全功能，需手动开启；ES8.x默认开启TLS加密和账号密码认证，简化配置需手动关闭不必要的SSL选项。

- Java依赖：ES7.x依赖Java 8+，ES8.x依赖Java 11+（镜像均内置，无需额外安装）。

- 功能差异：ES8.x内置向量支持（无需额外插件）、简化配置文件、支持动态更新部分配置，ES7.x需手动安装向量插件（如需）。

- 集群配置：ES8.x集群节点间通信默认加密，简化部署需关闭transport.ssl；ES7.x无此默认配置。

#### 4.3 故障排查技巧

- 容器启动失败：查看容器日志`docker logs 容器名`，重点排查权限不足、系统参数未优化、端口占用、JVM内存不足等问题。

- 集群无法加入：检查集群名称是否一致、节点间网络是否连通、discovery.seed_hosts配置是否正确、ES8.x安全配置是否统一。

- ES接口访问失败：检查防火墙端口是否开放、账号密码是否正确（ES8.x）、容器是否正常运行。

