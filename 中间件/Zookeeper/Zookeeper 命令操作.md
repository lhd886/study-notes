# Zookeeper 命令操作

## 一、数据模型

- ZooKeeper 是一个树形目录服务,其数据模型和Unix的文件系统目录树很类似，拥有一个层次化结构。

- 这里面的每一个节点都被称为： ZNode，每个节点上都会保存自己的数据和节点信息。

- 节点可以拥有子节点，同时也允许少量（1MB）数据存储在该节点之下。
  - PERSISTENT 持久化节点
  - EPHEMERAL 临时节点 ：-e
  - PERSISTENT_SEQUENTIAL 持久化顺序节点 ：-s
  - EPHEMERAL_SEQUENTIAL 临时顺序节点 ：-es

![image-20231206163144580](https://minio.opentoolbox.cn/md-images/md/Zookeeper%20%E5%91%BD%E4%BB%A4%E6%93%8D%E4%BD%9C/2026_05_05_1rfli8.png)



## 二、服务端命令

- 启动 ZooKeeper 服务

```bash
./zkServer.sh start
```

- 查看 ZooKeeper 服务状态

```bash
./zkServer.sh status
```

- 停止 ZooKeeper 服务

```bash
./zkServer.sh stop
```

- 重启 ZooKeeper 服务

```bash
./zkServer.sh restart 
```



## 三、客户端命令

### 1. 连接相关命令

- 连接Zookeeper服务端

```shell
./zkCli.sh –server ip:port
```

- 断开连接

```
quit
```

- 查看命令帮助

```
help
```



### 2. 节点相关命令

- 显示指定目录下节点

```
ls 目录
```

- 创建节点

```
create /节点path value
```

- 获取节点值

```
get /节点path
```

- 设置节点值

```
set /节点path value
```

- 删除单个节点

```
delete /节点path
```

- 删除带有子节点的节点

```
deleteall /节点path
```





- 创建临时节点

```
create -e /节点path value
```

- 创建顺序姐节点

```
create -s /节点path value
```

- 查看节点详细信息

```
ls –s /节点path 
```

> - czxid：节点被创建的事务ID
>
> - ctime: 创建时间 
>
> - mzxid: 最后一次被更新的事务ID 
>
> - mtime: 修改时间 
>
> - pzxid：子节点列表最后一次被更新的事务ID
>
> - cversion：子节点的版本号
>
> - dataversion：数据版本号
>
> - aclversion：权限版本号
>
> - ephemeralOwner：用于临时节点，代表临时节点的事务ID，如果为持久节点则为0
>
> - dataLength：节点存储的数据的长度
>
> - numChildren：当前节点的子节点个数 