# Minio 基础原理

# 一、基础概念

### 1. 简介

Minio 是个基于 Golang 编写的开源对象存储套件，虽然轻量，却拥有着不错的性能。

官网地址：[MinIO | High Performance, Kubernetes Native Object Storageopen in new window](https://min.io/)

#### 1.1 何为对象存储？

对象存储服务（Object Storage Service，OSS）是一种海量、安全、低成本、高可靠的云存储服务，适合存放任意类型的文件。容量和处理能力弹性扩展，多种存储类型供选择，全面优化存储成本。

#### 1.2 特点

- MinIO 是一个基于Apache License v2.0开源协议的对象存储服务。
- 它兼容亚马逊S3云存储服务接口，非常适合于存储大容量非结构化的数据，例如图片、视频、日志文件、备份数据和容器/虚拟机镜像等，而一个对象文件可以是任意大小，从几kb到最大5T不等。
- MinIO是一个非常轻量的服务,可以很简单的和其他应用的结合，类似 NodeJS, Redis 或者 MySQL。
- 对于中小型企业，如果不选择存储上云，那么 Minio 是个不错的选择，麻雀虽小，五脏俱全。
- 当然 Minio 除了直接作为对象存储使用，还可以作为云上对象存储服务的网关层，无缝对接到 Amazon S3、MicroSoft Azure。

> 亚马逊云的 S3 API（接口协议） 是在全球范围内达到共识的对象存储的协议，是全世界内大家都认可的标准。MinIO 在很早的时候就采用了 S3 兼容协议，并且MinIO 是第一个支持 S3 Select 的产品.

### 2. MINIO 基础概念

MINIO 有几个概念比较重要:

- Object：存储到 Minio 的基本对象，如文件、字节流，Anything…

- Bucket：用来存储 Object 的逻辑空间。每个 Bucket 之间的数据是相互隔离的。对于客户端而言，就相当于一个存放文件的顶层文件夹。

- Drive：即存储数据的磁盘，在 MinIO 启动时，以参数的方式传入。Minio 中所有的对象数据都会存储在 Drive 里。

- Set

  即一组 Drive 的集合，分布式部署根据集群规模自动划分一个或多个 Set ，每个 Set 中的 Drive 分布在不同位置。一个对象存储在一个 Set 上。（For example: {1…64} is divided into 4 sets each of size 16.）

  - 一个对象存储在一个Set上
  - 一个集群划分为多个Set
  - 一个Set包含的Drive数量是固定的，默认由系统根据集群规模自动计算得出
  - 一个SET中的Drive尽可能分布在不同的节点上

  > 一个对象存储在一个 Set 上。
  >
  > **如果有3个set，那么我们存入一个对象。可能在某些drive 磁盘上没有存**



#### 2.1 Set /Drive 的关系

Set /Drive 这两个概念是 MINIO 里面最重要的两个概念，一个对象最终是存储在 Set 上面的。

我们来看下边 MINIO 集群存储示意图，每一行是一个节点机器，这有 32 个节点，每个节点里有一个小方块我们称之 Drive，Drive 可以简单地理解为一个硬盘。

图中，一个节点有 32 个 Drive，相当于 32 块硬盘。

Set 是另外一个概念，Set 是一组 Drive 的集合，图中，所有蓝色、橙色背景的Drive（硬盘）的就组成了一个 Set.

![image-20220721211109769](https://minio.opentoolbox.cn/md-images/md/Minio%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_05_2wfw60.png)



#### 2.2 MIINO如何写入对象？

MINIO 是通过数据编码，将原来的数据编码成 N 份，N 就是一个 Set 上面 Drive 的数量，后面多次提到的 N 都是指这个意思。

> 上图中，一个 Set 上面 Drive 的数量，是3.

对象被编码成N份之后，把每一份，写到对应的 Drive 上面，这就是把一个对象存储在整个 Set 上。

![image-20220721211712213](https://minio.opentoolbox.cn/md-images/md/Minio%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_05_olt4eu.png)

一个集群包含多个 Set，每个对象最终存储在哪个 Set 上是根据对象的名称进行哈希，然后影射到唯一的 Set 上面，这个方式从理论上保证数据可以均匀的分布到所有的 Set 上。

根据的观测，数据分布的也非常均匀，一个 Set 上包含多少个 Drive 是由系统自动根据集群规模算出来的，当然，也可以自己去配置。

一个 Set 的 Drive 系统会考虑尽可能把它放在多的节点上面，保证它的可靠性。

### 3. Minio存储架构

Minio针对不同应用场景也设置了对应的存储架构：

#### 3.1 单主机，单硬盘模式

![image-20220721212134078](https://minio.opentoolbox.cn/md-images/md/Minio%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_05_yook0v.png)

该模式下，Minio只在一台服务器上搭建服务，且数据都存在单块磁盘上，该模式存在单点风险，主要用作开发、测试等使用



##### 3.1.1 启动的命令为：

```bash
minio --config-dir ~/tenant1 server --address :9001 /disk1/data/tenant1
```



#### 3.2 单主机，多硬盘模式

![image-20220721212316800](https://minio.opentoolbox.cn/md-images/md/Minio%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_05_9rlgmw.png)

该模式下，Minio在一台服务器上搭建服务，但数据分散在多块（大于4块）磁盘上，提供了数据上的安全保障

```bash
minio --config-dir ~/tenant1 server --address :9001 /disk1/data/tenant1 /disk2/data/tenant1 /disk3/data/tenant1 /disk4/data/enant1
```



#### 3.3 多主机、多硬盘模式（分布式）

![image-20220721212406208](https://minio.opentoolbox.cn/md-images/md/Minio%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_05_ittbwc.png)image-20220721212406208

该模式是Minio服务最常用的架构，通过共享一个access_key和secret_key,在多台（2-32）服务器上搭建服务，且数据分散在多块（大于4块，无上限）磁盘上，提供了较为强大的数据冗余机制（Reed-Solomon纠删码）。

```bash
export MINIO_ACCESS_KEY=<TENANT1_ACCESS_KEY>
export MINIO_SECRET_KEY=<TENANT1_SECRET_KEY>
minio --config-dir ~/tenant1 server --address :9001 http://192.168.10.11/data/tenant1 http://192.168.10.12/data/tenant1 http://192.168.10.13/data/tenant1 http://192.168.10.14/data/tenant1
```



### 4. 分布式Minio有什么好处?

在大数据领域，通常的设计理念都是无中心和分布式。Minio分布式模式可以帮助你搭建一个高可用的对象存储服务，你可以使用这些存储设备，而不用考虑其真实物理位置。



#### 4.1 数据保护

分布式Minio采用 纠删码来防范多个节点宕机和位衰减bit rot。

分布式Minio至少需要4个硬盘，使用分布式Minio自动引入了纠删码功能。



#### 4.2 高可用

单机Minio服务存在单点故障，相反，如果是一个有N块硬盘的分布式Minio, 只要有N/2硬盘在线，你的数据就是安全的。

不过你需要至少有N/2+1个硬盘来创建新的对象。

例如，一个16节点的Minio集群，每个节点16块硬盘，就算8台服務器宕机，这个集群仍然是可读的，不过你需要9台服務器才能写数据。

注意，只要遵守分布式Minio的限制，你可以组合不同的节点和每个节点几块硬盘。

比如，你可以使用2个节点，每个节点4块硬盘，也可以使用4个节点，每个节点两块硬盘，诸如此类。



#### 4.3 一致性

Minio在分布式和单机模式下，所有读写操作都严格遵守**read-after-write**一致性模型。



### 5. MinIO的数据高可靠

Minio使用了**Erasure Code 纠删码**和 **Bit Rot Protection 数据腐化保护**这两个特性，所以MinIO的数据可靠性做的高。



#### 5.1 Erasure Code纠删码

**纠删码（Erasure Code）简称EC，是一种数据保护方法，它将数据分割成片段，把冗余数据块扩展、编码，并将其存储在不同的位置，比如磁盘、存储节点或者其它地理位置**。

从数据函数角度来说，纠删码提供的保护可以用下面这个简单的公式来表示：n = k + m。

- 变量“k”代表原始数据或符号的值
- 变量“m”代表故障后添加的提供保护的额外或冗余符号的值。
- 变量“n”代表纠删码过程后创建的符号的总值。

举个例子，假设n=16，代表有16块磁盘，另外，有10份原始文件一模一样，称为k，16 = 10 +m，这个m就是可以恢复的校验块个数，所以m是6，任意6个不可用，原始文件都可以恢复，极端情况，10个原始文件坏掉6个，靠4个原始的加上6个校验块，可以把坏掉的6个原始文件恢复，这个用到数学行列式矩阵知识，不做展开。

> MinIO的编码方式，将一个对象编码成若干个数据块和校验块，我们简称为Erasure Code码，这个是编码的类型，这种编码的类型，还需要算法来实现，minio 采用的是 Reed-Solomon算法。

MinIO使用Reed-Solomon算法，该算法把对象编码成若干个数据块和校验块。

Reed-Solomon算法的特点：

- 低冗余
- 高可靠

为了表述方便，把数据块和校验块统称为编码块，之后我们可以通过编码块的一部分就能还原出整个对象。

#### 5.2 Reed-Solomon code

Reed-Solomon 是纠删码的实现算法的一种，当然，也是一种恢复丢失和损坏数据的数学算法，

**Minio默认采用Reed-Solomon code将数据拆分成N/2个数据块和N/2个奇偶校验块。**

这就意味着如果是16块盘，一个对象会被分成8个数据块、8个奇偶校验块，你可以丢失任意8块盘（不管其是存放的数据块还是校验块），你仍可以从剩下的盘中的数据进行恢复。

![image-20220721213946979](https://minio.opentoolbox.cn/md-images/md/Minio%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_05_s97mat.png)image-20220721213946979

如上图，如我们所知，一个对象存储在一个Set上面，这个Set包含16个Drive，其中灰色的一半是数据块，橙色的一半是校验块，这种方式最多能忍受一半的编码丢失或损坏。

**所有编码块的大小是原对象的2倍，跟传统多副本存储方案相比，他只冗余存了一份，但可靠性更高。**

##### 5.2.1 可靠性体现

- 纠删码的工作原理和RAID或者副本不同，像RAID6只能在损失两块盘，或者以下的情况下不丢数据，而**Minio纠删码可以在丢失一半的盘的情况下，仍可以保证数据安全**。
- 而且**Minio纠删码是作用在对象级别，可以一次恢复一个对象**，而RAID是作用在卷级别，数据恢复时间很长。
- Minio对每个对象单独编码，存储服务一经部署，通常情况下是不需要更换硬盘或者修复。
- 此外，针对不同应用所需的数据安全级别不同，Minio还提供了存储级别（Storage Class）的配置，调整数据块和校验块的比例，做到对空间的最佳使用。

##### 5.2.2 存储空间计算

> 校验块的数量决定可损坏的磁盘数，可以损坏更多的磁盘，那么意味着要更多的存储空间。
>
> 最多一半的校验码，用2倍存储

![image-20220721214657092](https://minio.opentoolbox.cn/md-images/md/Minio%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_05_ehccqv.png)image-20220721214657092

比如在将比例调整为14:2后，存储100M的数据占用的空间仅为114M。



#### 5.3 Bit Rot Protection：

接下来讲Bit Rot Protection，直译就是腐烂。

它只是物理设备上的一些文件细微的损坏，还没有被操作系统所硬件所察觉，但是他已经损坏了。

Bit Rot 位衰减又被称为**数据腐化Data Rot**、**无声数据损坏Silent Data Corruption**,

> 位衰减可以理解为无形中的数据丢失——或者称为“Bit rot”, 是指物理存储介质的衰减所带来的隐患将凸显出来。

位衰减是目前硬盘数据的一种严重数据丢失问题。

硬盘上的数据可能会神不知鬼不觉就损坏了，也没有什么错误日志。

一项对150万块硬盘的研究表明，每90块硬盘就有1块有这种“软错误”，这个错误不但会导致数据丢失，还会导致RAID错误。

针对这一问题，最新的Minio采用了HighwayHash算法计算校验和来防范位衰减，根据测试结果，其可以实现10GB/s的处理速度。

**大致的做法是：**

> MinIO把之前的编码块进行 HighwayHash 编码，最后要校验这个编码，以确保每个编码是正确的。



#### 5.4 文件的修复

另外，MinIO提供了一个管理工具，可以对所有编码块进行校验，如果发现编码块有问题，再去修复它。

得益于Reed-Solomon纠删码，Minio可以更加灵活的对文件进行修复。

目前，Minio提供了全量、bucket、文件夹、文件等各个粒度的修复操作：

递归修复

```bash
$ mc admin heal -r myminio
```

指定桶修复

```bash
$ mc admin heal -r myminio/dev
```

下面是几个例子：

![image-20220721215704818](https://minio.opentoolbox.cn/md-images/md/Minio%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_05_zzhpmg.png)image-20220721215704818

![image-20220721215724700](https://minio.opentoolbox.cn/md-images/md/Minio%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_05_0cw88q.png)image-20220721215724700

![image-20220721215753800](https://minio.opentoolbox.cn/md-images/md/Minio%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_05_50lbf6.png)image-20220721215753800

相比一般的RAID方式，Minio可以在非常小的粒度下对文件进行修复操作，灵活性有了很大提高。

修复后，可以JSON格式列出指定路径（文件、大小）

```bash
$ mc ls -r --json myminio/dev

{
 "status": "success",
 "type": "file",
 "lastModified": "2019-05-30T09:43:07.763-04:00",
 "size": 44996289,
 "key": "myFile",
 "etag": "bae58dc18zzzzz54c14e233b520e0a"
}
```





# 二、对象存储概述

### 1. 对象存储OSS

对象存储服务（Object Storage Service，OSS）是一种海量、安全、低成本、高可靠的云存储服务，适合存放任意类型的文件。容量和处理能力弹性扩展，多种存储类型供选择，全面优化存储成本。

阿里云对象存储OSS（Object Storage Service）是阿里云提供的海量、安全、低成本、高持久的云存储服务。其数据设计持久性不低于99.9999999999%（12个9），服务可用性（或业务连续性）不低于99.995%。





### 2. 基本概念

#### 2.1 存储空间（Bucket）

存储空间是用户用于存储对象（Object）的容器，所有的对象都必须隶属于某个存储空间。存储空间具有各种配置属性，包括地域、访问权限、存储类型等。用户可以根据实际需求，创建不同类型的存储空间来存储不同的数据。

- **同一个存储空间的内部是扁平的，没有文件系统的目录等概念，所有的对象都直接隶属于其对应的存储空间**。
- 每个用户可以拥有多个存储空间。
- 存储空间的名称在OSS范围内必须是全局唯一的，一旦创建之后无法修改名称。
- 存储空间内部的对象数目没有限制。

存储空间的命名规范如下：

- 只能包括小写字母、数字和短划线（-）。
- 必须以小写字母或者数字开头和结尾。
- 长度必须在3~63字符之间。



#### 2.2 对象（Object）

对象是OSS存储数据的基本单元，也被称为OSS的文件。**和传统的文件系统不同，对象没有文件目录层级结构的关系**。**对象由元信息（Object Meta），用户数据（Data）和文件名（Key）组成**，并且由存储空间内部唯一的Key来标识。对象元信息是一组键值对，表示了对象的一些属性，比如最后修改时间、大小等信息，同时用户也可以在元信息中存储一些自定义的信息。

对象的生命周期是从上传成功到被删除为止。在整个生命周期内，除通过追加方式上传的Object可以通过继续追加上传写入数据外，其他方式上传的Object内容无法编辑，您可以通过重复上传同名的对象来覆盖之前的对象。

对象的命名规范如下：

- 使用UTF-8编码。
- 长度必须在1~1023字符之间。
- 不能以正斜线（/）或者反斜线（\）开头。
- 对象名称需要区分大小写。如无特殊说明，本文档中的对象、文件称谓等同于Object。



#### 2.3 ObjectKey

在各语言SDK中，ObjectKey、Key以及ObjectName是同一概念，均表示对Object执行相关操作时需要填写的Object名称。例如向某一存储空间上传Object时，ObjectKey表示上传的Object所在存储空间的完整名称，即包含文件后缀在内的完整路径，如填写为abc/efg/123.jpg。



#### 2.4 Region（地域）

Region表示OSS的数据中心所在物理位置。用户可以根据费用、请求来源等选择合适的地域创建Bucket。一般来说，距离用户更近的Region访问速度更快。详情请参见OSS已经开通的Region。

Region是在创建Bucket的时候指定的，一旦指定之后就不允许更改。该Bucket下所有的Object都存储在对应的数据中心，目前不支持Object级别的Region设置。



#### 2.5 Endpoint（访问域名）

Endpoint表示OSS对外服务的访问域名。OSS以HTTP RESTful API的形式对外提供服务，当访问不同的Region的时候，需要不同的域名。通过内网和外网访问同一个Region所需要的Endpoint也是不同的。[例如杭州Region的外网Endpoint是oss-cn-hangzhou.aliyuncs.comopen in new window](http://xn--regionendpointoss-cn-hangzhou-kt90c896mt2ci65cvd3dscju30l1b0c.aliyuncs.com/)，[内网Endpoint是oss-cn-hangzhou-internal.aliyuncs.comopen in new window](http://xn--endpointoss-cn-hangzhou-internal-2z27cdy55a02wh.aliyuncs.com/)。具体的内容请参见各个Region对应的Endpoint。



#### 2.6 AccessKey（访问密钥）

AccessKey简称AK，指的是访问身份验证中用到的AccessKeyId和AccessKeySecret。OSS通过使用AccessKeyId和AccessKeySecret对称加密的方法来验证某个请求的发送者身份。AccessKeyId用于标识用户；AccessKeySecret是用户用于加密签名字符串和OSS用来验证签名字符串的密钥，必须保密。对于OSS来说，AccessKey的来源有：

- Bucket的拥有者申请的AccessKey。
- 被Bucket的拥有者通过RAM授权给第三方请求者的AccessKey。
- 被Bucket的拥有者通过STS授权给第三方请求者的AccessKey。



#### 2.7 强一致性

Object操作在OSS上具有原子性，操作要么成功要么失败，不会存在有中间状态的Object。OSS保证用户一旦上传完成之后读到的Object是完整的，OSS不会返回给用户一个部分上传成功的Object。

Object操作在OSS同样具有强一致性，用户一旦收到了一个上传（PUT）成功的响应，该上传的Object就已经立即可读，并且Object的冗余数据已经写成功。不存在一种上传的中间状态，即read-after-write却无法读取到数据。对于删除操作也是一样的，用户删除指定的Object成功之后，该Object立即变为不存在。



#### 2.8 数据冗余机制

OSS使用基于纠删码、多副本的数据冗余存储机制，将每个对象的不同冗余存储在同一个区域内多个设施的多个设备上，确保硬件失效时的数据持久性和可用性。

OSS Object操作具有强一致性，用户一旦收到了上传或复制成功的响应，则该上传的Object就已经立即可读，且数据已经冗余写入到多个设备中。

OSS会通过计算网络流量包的校验和，验证数据包在客户端和服务端之间传输中是否出错，保证数据完整传输。

OSS的冗余存储机制，可支持两个存储设施并发损坏时，仍维持数据不丢失。

当数据存入OSS后，OSS会检测和修复丢失的冗余，确保数据持久性和可用性。

OSS会周期性地通过校验等方式验证数据的完整性，及时发现因硬件失效等原因造成的数据损坏。当检测到数据有部分损坏或丢失时，OSS会利用冗余的数据，进行重建并修复损坏数据。





### 3. OSS与文件系统的对比

#### 3.1 OSS与文件系统的对比

| 对比项   | OSS                                                          | 文件系统                                                     |
| -------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| 数据模型 | OSS是一个分布式的对象存储服务，提供的是一个Key-Value对形式的对象存储服务。 | 文件系统是一种典型的树状索引结构。                           |
| 数据获取 | 根据Object的名称（Key）唯一的获取该Object的内容。虽然用户可以使用类似test1/test.jpg的名字，但是这并不表示用户的Object是保存在test1目录下面的。对于OSS来说，test1/test.jpg仅仅只是一个字符串，与example.jpg并没有本质的区别。因此不同名称的Object之间的访问消耗的资源是类似的。 | 一个名为test1/test.jpg的文件，访问过程需要先访问到test1这个目录，然后再在该目录下查找名为test.jpg的文件。 |
| 优势     | 支持海量的用户并发访问。                                     | 支持文件的修改，比如修改指定偏移位置的内容、截断文件尾部等。也支持文件夹的操作，比如重命名目录、删除目录、移动目录等非常容易。 |
| 劣势     | OSS保存的Object不支持修改（追加写Object需要调用特定的接口，生成的Object也和正常上传的Object类型上有差别）。用户哪怕是仅仅需要修改一个字节也需要重新上传整个Object。OSS可以通过一些操作来模拟类似文件夹的功能，但是代价非常昂贵。比如重命名目录，希望将test1目录重命名成test2，那么OSS的实际操作是将所有以test1/开头的Object都重新复制成以test2/开头的Object，这是一个非常消耗资源的操作。因此在使用OSS的时候要尽量避免类似的操作。 | 受限于单个设备的性能。访问越深的目录消耗的资源也越大，操作拥有很多文件的目录也会非常慢。 |

因此，将OSS映射为文件系统是非常低效的，也是不建议的做法。如果一定要挂载成文件系统的话，建议尽量只做写新文件、删除文件、读取文件这几种操作。使用OSS应该充分发挥其优点，即海量数据处理能力，优先用来存储海量的非结构化数据，比如图片、视频、文档等。



#### 3.2 OSS与文件系统的概念对比：

| 对象存储 OSS | 文件系统                              |
| ------------ | ------------------------------------- |
| Object       | 文件                                  |
| Bucket       | 主目录                                |
| Region       | 无                                    |
| Endpoint     | 无                                    |
| AccessKey    | 无                                    |
| 无           | 多级目录                              |
| GetService   | 获取主目录列表                        |
| GetBucket    | 获取文件列表                          |
| PutObject    | 写文件                                |
| AppendObject | 追加写文件                            |
| GetObject    | 读文件                                |
| DeleteObject | 删除文件                              |
| 无           | 修改文件内容                          |
| CopyObject   | （目标文件和源文件相同） 修改文件属性 |
| CopyObject   | （目标文件和源文件不同） 复制文件     |
| 无           | 重命名文件                            |



#### 3.3 OSS术语表

| 英文             | 中文                                           |
| ---------------- | ---------------------------------------------- |
| Bucket           | 存储空间                                       |
| Object           | 对象或者文件                                   |
| Endpoint         | OSS 访问域名                                   |
| Region           | 地域或者数据中心                               |
| AccessKey        | AccessKeyId和AccessKeySecret的统称，访问密钥   |
| Put Object       | 简单上传                                       |
| Post Object      | 表单上传                                       |
| Multipart Upload | 分片上传                                       |
| Append Object    | 追加上传                                       |
| Get Object       | 简单下载                                       |
| Callback         | 回调                                           |
| Object Meta      | 文件元信息。用来描述文件信息，例如长度，类型等 |
| Data             | 文件数据                                       |
| Key              | 文件名                                         |
| ACL              | (Access Control List) 存储空间或者文件的权限   |





### 4. 应用场景

#### 4.1 图片和音视频等应用的海量存储

OSS可用于图片、音视频、日志等海量文件的存储。各种终端设备、Web网站程序、移动应用可以直接向OSS写入或读取数据。OSS支持流式写入和文件写入两种方式。

![image-20220722223504937](https://minio.opentoolbox.cn/md-images/md/Minio%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_05_cus9wg.png)



#### 4.2 网页或者移动应用的静态和动态资源分离

利用海量互联网带宽，OSS可以实现海量数据的互联网并发下载。OSS提供原生的传输加速功能，支持上传加速、下载加速，提升跨国、跨洋数据上传、下载的体验。同时，OSS也可以结合CDN产品，提供静态内容存储、分发到边缘节点的解决方案，利用CDN边缘节点缓存的数据，提升同一个文件被同一地区客户大量重复并发下载的体验。

![image-20220722223627660](https://minio.opentoolbox.cn/md-images/md/Minio%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_05_vre0ox.png)



#### 4.3 云端数据处理

上传文件到OSS后，可以配合媒体处理服务和图片处理服务进行云端的数据处理。

![image-20220722223702103](https://minio.opentoolbox.cn/md-images/md/Minio%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_05_1c86yk.png)



# 三、对象存储的元数据



## 1. 文件存储VS块存储VS对象存储

**文件、块和对象是三种以不同的方式来保存、整理和呈现数据的存储格式**。这些格式各有各的功能和限制。

- 文件存储：

  会以**文件和文件夹**的层次结构来整理和呈现数据；

- 块存储会：

  **将数据拆分到任意划分且大小相同**的卷中；

- 对象存储：

  会管理数据并将其链接至**关联的元数据**。

  元数据包括 account（用户）， bucket， bucket index， Object 的 tag等信息

## 2. 对象存储的元数据

在对象存储里，元数据包括 account（用户）， bucket， bucket index等信息。Minio没有独立的元数据服务器，这个和GlusterFs的架构设计很类似，在minio里都保存在底层的本地文件系统里。

在本地文件系统里，一个bucket对应本地文件系统中的一个目录。一个对象对应bucket目录下的一个目录（在EC的情况下对应多个part文件）。目录下保存者对象相关的数据和元数据。

![image-20220721225001273](https://minio.opentoolbox.cn/md-images/md/Minio%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_05_k25gd3.png)

如上图所示：在Erasure Set中有4个磁盘：Disk1，Disk2，Disk3，Disk4，四个磁盘组成一个Erasure Set。每个bucket对应一个相应桶名称的目录，每个对象对应bucket的一个目录：目录里保存着对应的数据和元数据文件。

创建bucket的元数据操作：对于Erasure Set(2+2)为例：创建一个bucket，对应底层文件系统的4次目录创建。创建一个文件，需要对应底层4次目录创建，8次文件创建操作。对于小文件，数据和元数据都保存在meta文件中，也需要4次文件创建操作。**由此可知，minio对应大量小文件的性能非常差。**

## 3. 实例

对于小文件，**数据和元数据都同时保存在对应的xl.meta的文件中**。对应大文件的写入，会创建相应的目录，该目录下是对应的part的数据文件和元数据。

![image-20220721225520501](https://minio.opentoolbox.cn/md-images/md/Minio%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_05_s631do.png)image-20220721225520501

![image-20220721225531228](https://minio.opentoolbox.cn/md-images/md/Minio%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_05_uxuxsu.png)

由图3可知：当前集群中有2个bucket：test1和test2。 test1中有3个对象：分别是x，y，wget-log三个对象。x是30M的大文件，通过multipart上传到集群中，有2个part，分别为part.1和part.2文件。wget-log文件是一个小文件，大小为357.9KB.

通过图4：可以清晰的看到，每个bucket对应一个同名本地目录，每个对象也对应一个同名的目录，下面存数据和元数据。对应小文件，数据和元数据都保存在 xl.meta的元数据文件中。



# 四、Minio纠删码

> Minio使用纠删码`erasure code`和校验和`checksum`来保护数据免受硬件故障和无声数据损坏。 即便您丢失一半数量（N/2）的硬盘，您仍然可以恢复数据。



## 1. 什么是纠删码`erasure code`？

**纠删码是一种恢复丢失和损坏数据的数学算法， Minio采用Reed-Solomon code将对象拆分成N/2数据和N/2 奇偶校验块**。 这就意味着如果是12块盘，一个对象会被分成6个数据块、6个奇偶校验块，你可以丢失任意6块盘（不管其是存放的数据块还是奇偶校验块），你仍可以从剩下的盘中的数据进行恢复

## 2. 为什么纠删码有用?

纠删码的工作原理和RAID或者复制不同，像RAID6可以在损失两块盘的情况下不丢数据

- 而Minio纠删码可以在丢失一半的盘的情况下，仍可以保证数据安全。

- 而且Minio纠删码是作用在对象级别，可以一次恢复一个对象，而RAID是作用在卷级别，数据恢复时间很长。

  Minio对每个对象单独编码，存储服务一经部署，通常情况下是不需要更换硬盘或者修复。Minio纠删码的设计目标是为了性能和尽可能的使用硬件加速。

![image-20220715111328603](https://minio.opentoolbox.cn/md-images/md/Minio%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_05_xn2ifm.png)image-20220715111328603

## 3. 什么是位衰减bit rot保护?

位衰减又被称为数据腐化`Data Rot`、无声数据损坏`Silent Data Corruption`,是目前硬盘数据的一种严重数据丢失问题。硬盘上的数据可能会神不知鬼不觉就损坏了，也没有什么错误日志。正所谓明枪易躲，暗箭难防，这种背地里犯的错比硬盘直接咔咔宕了还危险。 不过不用怕，Minio纠删码采用了高速 [HighwayHashopen in new window](https://github.com/minio/highwayhash) 基于哈希的校验和来防范位衰减。

## 4. 更深入的理解

### 4.1 数据冗余技术

**副本策略**和**纠删码**是存储领域常见的两种数据冗余技术。相比于副本策略，纠删码具有更高的磁盘利用率。 Reed-Solomon码是一种常见的纠删码。

#### 4.1.1 纠删码 Erasure Code

Erasure Code是一种编码技术，它可以将n份原始数据，增加m份数据，并能通过n+m份中的任意n份数据，还原为原始数据。即如果有任意小于等于m份的数据失效，仍然能通过剩下的数据还原出来。

纠删码技术在分布式存储 系统中的应用主要有三类，

- 阵列纠删码（Array Code: RAID5、RAID6等）
- **RS(Reed-Solomon)里德-所罗门类纠删码**
- LDPC(LowDensity Parity Check Code)低密度奇偶校验纠删码。 LDPC码目前主要用于通信、视频和音频编码等领域。

纠删码技术主要是通过纠删码算法将原始的数据进行编码得到冗余，并将数据和冗余一并存储起来，以达到容错的目的。**其基本思想是将n块原始的数据元素通过一定的计算，得到m块冗余元素（校验块）。对于这n+m块的元素，当其中任意的m块元素出错（包括原始数据和冗余数据）时，均可以通过对应的重构算法恢复出原来的n块数据**。

- 生成校验的过程被成为编码（encoding）
- 恢复丢失数据块的过程被称为解码（decoding）。磁盘利用率为n/(n+m)。

基于纠删码的方法与多副本方法相比具有冗余度低、磁盘利用率高等优点。

#### 4.1.2 多副本策略

多副本策略即将数据存储多个副本（一般是三副本，比如HDFS），当某个副本丢失时，可以通过其他副本复制回来。三副本的磁盘利用率为1/3。

#### 4.1.3 两种冗余技术对比

| 两种技术      | 磁盘利用率 | 计算开销 | 网络消耗 | 恢复效率 |
| ------------- | ---------- | -------- | -------- | -------- |
| 多副本(3副本) | 1/3        | 几乎没有 | 较低     | 较高     |
| 纠删码(n+m)   | n/(n+m)    | 高       | 较高     | 较低     |

> 工程实践中，**一般对于热数据还是会使用多副本策略来冗余，冷数据使用纠删码**。

### 4.2 Reed-Solomon(RS)码

Reed-Solomon（RS）码是存储系统较为常用的一种纠删码，它有两个参数n和m，记为RS(n,m)。n代表原始数据块个数。m代表校验块个数。接下来介绍RS码的原理。

#### 4.2.1 RS码原理

以n=5，m=3为例。即5个原始数据块，乘上一个(n+m)*n的矩阵，然后得出一个(n+m)*1的矩阵。根据矩阵特点可以得知结果矩阵中前面5个值与原来的5个数据块的值相等，而最后3个则是计算出来的校验块。

![image-20220715143632700](https://minio.opentoolbox.cn/md-images/md/Minio%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_05_9w8igw.png)image-20220715143632700

以上过程为编码过程。D是原始数据块，得到的C为校验块。

#### 4.2.2 丢失了m块数据

假设丢失了m块数据。如下：

![image-20220715143811177](https://minio.opentoolbox.cn/md-images/md/Minio%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_05_r3gh4h.png)image-20220715143811177

那我们如何从剩余的n个数据块（注意，这里剩余的n块可能包含几个原始数据块+几个校验块）恢复出来原始的n个数据块呢，就需要通过下面的decoding（解码）过程来实现。

##### 4.2.2.1 第一步：删除丢失的行

第一步：从编码矩阵中删去丢失数据块和丢失编码块对应行。 将删掉m个块的(n+m)*1个矩阵变形为n*1矩阵，同时B矩阵也需要删掉对应的m个行得出一个B'的变形矩阵，这个B'就是n*n矩阵。如下：假设D1、D4、C2丢失，我们得到如下B’矩阵及等式。

##### 4.2.2.2 第二步：求出B’的逆矩阵。

![image-20220715144222171](https://minio.opentoolbox.cn/md-images/md/Minio%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_05_03cyzf.png)image-20220715144222171

##### 4.2.2.3 第三步：等式两边分别乘上B’的逆矩阵。

![image-20220715144253191](https://minio.opentoolbox.cn/md-images/md/Minio%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_05_z08dan.png)image-20220715144253191

B’和它的逆矩阵相乘得到单位矩阵I，如下：

![image-20220715144311947](https://minio.opentoolbox.cn/md-images/md/Minio%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_05_xa3do9.png)image-20220715144311947

左边只剩下原始数据矩阵D：

![image-20220715144327852](https://minio.opentoolbox.cn/md-images/md/Minio%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_05_gj3rfz.png)image-20220715144327852

至此完成解码过程。

注：图中黄色部分为范德蒙矩阵。至于如何生成B矩阵，以及如何求B’的逆矩阵，请查看其他相关文献，这里不再赘述。

#### 4.2.3 RS的特点

- 低冗余度，高磁盘利用率。
- 数据恢复代价高。 丢失数据块或者编码块时， RS需要读取n个数据块和校验块才能恢复数据， 数据恢复效率也在一定程度上制约了RS的可靠性。
- 数据更新代价高。 数据更新相当于重新编码， 代价很高， 因此常常针对只读数据，或者冷数据。

### 4.3 纠删码优/劣势

#### 4.3.1 优势

纠删码技术作为一门数据保护技术，自然有许多的优势，首先可以解决的就是目前分布式系统，云计算中采用副本来防止数据的丢失。副本机制确实可以解决数据丢失的问题，但是翻倍的数据存储空间也必然要被消耗，这一点却是非常致命的。EC技术的运用就可以直接解决这个问题。

#### 4.3.2 劣势

EC技术的优势确实明显，但是他的使用也是需要一些代价的，一旦数据需要恢复，他会造成2大资源的消耗:

1. 网络带宽的消耗，因为数据恢复需要去读其他的数据块和校验块
2. 进行编码，解码计算需要消耗CPU资源

就是既耗网络又耗CPU

### 4.3.3 总结

最好的选择是用于冷数据集群，有下面2点原因可以支持这种选择

1. 冷数据集群往往有大量的长期没有被访问的数据，体量确实很大，采用EC技术，可以大大减少副本数
2. 冷数据集群基本稳定，耗资源量少，所以一旦进行数据恢复，将不会对集群造成大的影响



# 五、Minio之权限控制策略

## 1. 前言

> 华为云OBS 和其他产商的OSS 都是一个东西，对象存储

> ACL(Access Control List ): 访问控制列表（ACL）

本段文章来源于华为云OBS，因为都是S3标准的对象存储，所以很多概念和Minio是相通的。

### 1.1 为什么要进行访问权限控制（华为OBS）

为保证存储在SSO中数据的安全性，SSO资源（桶和对象）默认为私有，只有资源拥有者可以访问。

![image-20220723215329125](https://minio.opentoolbox.cn/md-images/md/Minio%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_05_687jke.png)image-20220723215329125

如果要允许他人访问和使用自己的SSO资源，可以设置访问权限控制策略，向他人授予指定资源的特定权限。

### 1.2 访问权限控制的典型场景（华为OBS）

![image-20220723215427075](https://minio.opentoolbox.cn/md-images/md/Minio%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_05_ufyrks.png)image-20220723215427075

![image-20220723215435149](https://minio.opentoolbox.cn/md-images/md/Minio%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_05_qjvlh3.png)image-20220723215435149

![image-20220723215448794](https://minio.opentoolbox.cn/md-images/md/Minio%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_05_uq7p3d.png)image-20220723215448794

### 1.3 OBS如何进行访问权限控制（华为OBS）

OBS提供丰富灵活的访问权限控制手段，满足不同场景下的授权需求。

![image-20220723215518369](https://minio.opentoolbox.cn/md-images/md/Minio%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_05_zlypjq.png)image-20220723215518369

## 2. IAM用户权限控制

> IAM是 Identity and Access Management 的缩写，即身份与访问管理，或称为身份管理与访问控制。

相对比阿里云SSO、华为云OBS，Minio权限及安全管理，没有提供特别多的功能，毕竟是开源的，但是对于一般应用程序，也够用了。

### 2.1 用户管理

#### 2.1.1 添加用户及权限

用户是权限最直接的体现，Minio提供了用户管理功能，可以在控制台直接添加用户密码（密码最少八位），及相关权限。

![image-20220723215838647](https://minio.opentoolbox.cn/md-images/md/Minio%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_05_mr5h37.png)image-20220723215838647

#### 2.1.2 用户分组管理

如果每个用户都去绑定一个权限比较麻烦，minio提供了分组管理，也可以理解为角色，分组添加多个权限，然后用户添加到分组中，都可以具有多个权限了。

直接在下面菜单创建分组：

![image-20220723215919268](https://minio.opentoolbox.cn/md-images/md/Minio%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_05_4n75m6.png)image-20220723215919268

添加分组时，可以绑定用户：

![image-20220723215939690](https://minio.opentoolbox.cn/md-images/md/Minio%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_05_gogv7m.png)image-20220723215939690

点击操作，可以对当前分组添加多个角色：

![image-20220723220008424](https://minio.opentoolbox.cn/md-images/md/Minio%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_05_k8ppzh.png)image-20220723220008424

![image-20220723220020227](https://minio.opentoolbox.cn/md-images/md/Minio%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_05_47b2ey.png)image-20220723220020227

### 2.2 IAM权限

默认情况下，管理员创建的IAM用户没有任何权限，需要将其加入用户组，并给用户组授予策略和角色，才能使得用户组中的用户获得策略定义的权限，这一过程称为授权。授权后，用户就可以基于被授予的权限对服务进行操作。

IAM权限作用于SSO所有的桶和对象。如果要授予IAM用户操作SSO资源的权限，则需要向IAM用户所属的用户组授予一个或多个SSO权限。

一般SSO根据授权精细程度分为角色和策略。

- 角色（Minio中貌似没有角色）：IAM最初提供的一种根据用户的工作职能定义权限的粗粒度授权机制。该机制以服务为粒度，提供有限的服务相关角色用于授权。由于华为云各服务之间存在业务依赖关系，因此给用户授予角色时，可能需要一并授予依赖的其他角色，才能正确完成业务。角色并不能满足用户对精细化授权的要求，无法完全达到企业对权限最小化的安全管控要求。
- 策略（minio中有）：IAM最新提供的一种细粒度授权的能力，可以精确到具体服务的操作、资源以及请求条件等。基于策略的授权是一种更加灵活的授权方式，能够满足企业对权限最小化的安全管控要求。例如：针对SSO服务，管理员能够控制IAM用户仅能对某一个桶资源进行指定的管理操作。多数细粒度策略以API接口为粒度进行权限拆分。

#### 2.2.1 策略结构&语法

策略结构包括：Version（策略版本号）和Statement（策略权限语句），其中Statement可以有多个，表示不同的授权项。

![image-20220723220938897](https://minio.opentoolbox.cn/md-images/md/Minio%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_05_sl5utb.png)image-20220723220938897

S3标准策略语法（阿里华为SSO有点小改动，结构类似），示例：

```java
{
    "Sid": "DenyPublicReadACL",
    "Effect": "Deny",
    "Principal": {
        "AWS": "*"
    },
    "Action": [
        "s3:PutObject",
        "s3:PutObjectAcl"
    ],
    "Resource": "arn:aws:s3:::examplebucket/*",
    "Condition": {
        "StringEquals": {
            "s3:x-amz-acl": [
                "public-read",
                "public-read-write",
                "authenticated-read"
            ]
        }
    }
}
```

以上表示，当所述请求包括以下访问控制列表（ACL）中的一个：public-read，public-read-write或authenticated-read，拒绝任何亚马逊S3在桶examplebucket中PutObject或PutObjectAcl请求。

策略语法参数：

| 参数      | 说明                                                         |
| --------- | ------------------------------------------------------------ |
| Version   | 标识策略的版本号，Minio中一般为"2012-10-17"                  |
| Statement | 策略授权语句，描述策略的详细信息，包含Effect（效果）、Action（动作）、Principal（用户）、Resource（资源）和Condition（条件）。其中Condition为可选 |
| Effect    | Effect（效果）作用包含两种：Allow（允许）和Deny（拒绝），系统预置策略仅包含允许的授权语句，自定义策略中可以同时包含允许和拒绝的授权语句，当策略中既有允许又有拒绝的授权语句时，遵循Deny优先的原则。 |
| Action    | Action（动作）对资源的具体操作权限，格式为：服务名:资源类型:操作，支持单个或多个操作权限，支持通配符号*，通配符号表示所有。例如 s3:GetObject ，表示获取对象 |
| Resource  | Resource（资源）策略所作用的资源，支持通配符号*，通配符号表示所有。在JSON视图中，不带Resource表示对所有资源生效。Resource支持以下字符：-_0-9a-zA-Z*./\，如果Resource中包含不支持的字符，请采用通配符号*。例如：arn:aws:s3:::my-bucketname/myobject*\，表示minio中my-bucketname/myobject目录下所有对象文件。 |
| Condition | Condition（条件）您可以在创建自定义策略时，通过Condition元素来控制策略何时生效。Condition包括条件键和运算符，条件键表示策略语句的Condition元素，分为全局级条件键和服务级条件键。全局级条件键（前缀为g:）适用于所有操作，服务级条件键（前缀为服务缩写，如obs:）仅适用于对应服务的操作。运算符与条件键一起使用，构成完整的条件判断语句。 |

#### 2.2.2 系统默认策略

AWS Identity and Access Management (IAM) 是一种 Web 服务，可以帮助您安全地控制对 AWS 资源的访问。您可以使用 IAM 控制对哪个用户进行身份验证 (登录) 和授权 (具有权限) 以使用资源。

默认存在5种IAM策略：

| 权限         | 解释         |
| ------------ | ------------ |
| consoleAdmin | 控制台管理员 |
| diagnostics  | 诊断         |
| readonly     | 只读         |
| readwrite    | 读写         |
| writeonly    | 只写         |

#### 2.2.3 自定义策略

我们可以通过控制台或者mc客户端添加策略，实际就是一个Json文件。

首先在控制台点击IAM策略，然后点击创建策略。

![image-20220723221412178](https://minio.opentoolbox.cn/md-images/md/Minio%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_05_ds5vax.png)image-20220723221412178

填写策略名称，输入策略Json。

![image-20220723221434656](https://minio.opentoolbox.cn/md-images/md/Minio%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_05_4xe86i.png)image-20220723221434656

策略Json文件内容如下：

- Allow表示允许操作
- Action表示对资源的具体操作权限，对对象操作，首先要操作存储桶，所以首先这里给了存储桶查询权限，然后给了上传和下载对象的权限
- Resource表示对test存储桶下的所有资源有限

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:GetObject",
                "s3:ListAllMyBuckets",
                "s3:ListBucket",
                "s3:PutObject",
                "s3:DeleteObject",
                "s3:GetBucketLocation"
            ],
            "Resource": [
                "arn:aws:s3:::test/*"
            ]
        }
    ]
}
```

添加之后，可以查看到当前决策的内容信息，也可以修改Json文件。

![image-20220723221535166](https://minio.opentoolbox.cn/md-images/md/Minio%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_05_xm3uf6.png)image-20220723221535166

然后进入用户管理，选择用户后，再添加我们自定义的权限策略。

![image-20220723221901440](https://minio.opentoolbox.cn/md-images/md/Minio%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_05_pyz01h.png)image-20220723221901440

**测试**： 使用当前用户账号创建客户端，然后直接读写操作，发现是正常具有权限的。

![image-20220723221920534](https://minio.opentoolbox.cn/md-images/md/Minio%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_05_a3b4la.png)image-20220723221920534

然后去掉s3:PutObject，也就是上传文件的权限。

![image-20220723221941094](https://minio.opentoolbox.cn/md-images/md/Minio%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_05_mr44vz.png)image-20220723221941094

在执行putObject时，返回403访问被拒绝，而getObject时则正常执行

![image-20220723221959046](https://minio.opentoolbox.cn/md-images/md/Minio%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_05_a7y418.png)image-20220723221959046

## 3. 桶策略

桶策略是作用于所配置的桶及桶内对象的。桶拥有者通过桶策略可为IAM用户或其他帐号授权桶及桶内对象的操作权限。

### 3.1 页面管理桶策略

#### 3.1.1 访问策略管理

存储桶的访问策略管理，是最大粒度的权限，可以设置私有或者公开。

点击存储桶的管理按钮，进入管理页面。

![image-20220723222415091](https://minio.opentoolbox.cn/md-images/md/Minio%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_05_829qqe.png)image-20220723222415091

然后可以在Summary中，看到当前桶的访问策略为私有Private。

![image-20220723222505048](https://minio.opentoolbox.cn/md-images/md/Minio%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_05_946rat.png)image-20220723222505048

可以点击Private，弹出设置权限，可选的只有Private和Public。

![image-20220723222524252](https://minio.opentoolbox.cn/md-images/md/Minio%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_05_lej6rw.png)image-20220723222524252

当选择私有时，未登录或者未授权访问文件，会出现以下未授权页面：

![image-20220723222551161](https://minio.opentoolbox.cn/md-images/md/Minio%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_05_en7wuc.png)image-20220723222551161

当选择公开时，无需登录和授权可以直接访问文件：

![image-20220723222613339](https://minio.opentoolbox.cn/md-images/md/Minio%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_05_2nhfjy.png)image-20220723222613339

#### 3.1.2 访问规则管理

除了对存储桶大粒度的进行访问控制，页面上还支持对前缀粒度的访问控制。

比如我们主要只公开当前桶一部分共有访问，需要对另一部分进行访问控制，我们可以设置桶的策略为Plubic，然后设置某一目录下的文件只读或者只写。

首先点击添加访问规则按钮。

![image-20220723222714145](https://minio.opentoolbox.cn/md-images/md/Minio%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_05_bstye7.png)image-20220723222714145

然后添加访问前缀，访问规则。

![image-20220723222802171](https://minio.opentoolbox.cn/md-images/md/Minio%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_05_jrlocy.png)image-20220723222802171

访问规则支持一下三种：

![image-20220723222822997](https://minio.opentoolbox.cn/md-images/md/Minio%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_05_ch8ywq.png)image-20220723222822997

### 3.2 后台管理桶策略

Minio也提供了API来管理桶策略，也是需要定义策略Json，然后调用API。

#### 3.2.1. 设置桶策略

API如下：

```java
public void setBucketPolicy(SetBucketPolicyArgs args)
```

示例：

```java
StringBuilder builder = new StringBuilder();
      builder.append("{\n");
      builder.append("    \"Statement\": [\n");
      builder.append("        {\n");
      builder.append("            \"Action\": [\n");
      builder.append("                \"s3:GetBucketLocation\",\n");
      builder.append("                \"s3:ListBucket\"\n");
      builder.append("            ],\n");
      builder.append("            \"Effect\": \"Allow\",\n");
      builder.append("            \"Principal\": \"*\",\n");
      builder.append("            \"Resource\": \"arn:aws:s3:::my-bucketname\"\n");
      builder.append("        },\n");
      builder.append("        {\n");
      builder.append("            \"Action\": \"s3:GetObject\",\n");
      builder.append("            \"Effect\": \"Allow\",\n");
      builder.append("            \"Principal\": \"*\",\n");
      builder.append("            \"Resource\": \"arn:aws:s3:::my-bucketname/myobject*\"\n");
      builder.append("        }\n");
      builder.append("    ],\n");
      builder.append("    \"Version\": \"2012-10-17\"\n");
      builder.append("}\n");
      minioClient.setBucketPolicy(
          SetBucketPolicyArgs.builder().bucket("my-bucketname").config(builder.toString()).build());
```

#### 3.2.2 查询桶策略

API如下：

```java
public String getBucketPolicy(GetBucketPolicyArgs args)
```

示例：

```java
String policy =
          minioClient.getBucketPolicy(
              GetBucketPolicyArgs.builder().bucket("aaaaa").build());
      System.out.println("Current policy: " + policy);
```

查询结果如下所示：

```java
{
    "Version":"2012-10-17",
    "Statement":[
        {
            "Effect":"Allow",
            "Principal":{
                "AWS":[
                    "*"
                ]
            },
            "Action":[
                "s3:GetBucketLocation",
                "s3:ListBucketMultipartUploads"
            ],
            "Resource":[
                "arn:aws:s3:::aaaaa"
            ]
        },
        {
            "Effect":"Allow",
            "Principal":{
                "AWS":[
                    "*"
                ]
            },
            "Action":[
                "s3:DeleteObject",
                "s3:ListMultipartUploadParts",
                "s3:PutObject",
                "s3:AbortMultipartUpload"
            ],
            "Resource":[
                "arn:aws:s3:::aaaaa/bb*"
            ]
        }
    ]
}
```

### 3.3 对象策略

Minio貌似没有具体对象文件的访问策略管理。那么在WEB端，需要加载图片，下载视频，如何去访问文件呢？

1. SDK直接访问

   如果是JS集成，可以使用使用客户端直连Minio，此方式简单效率高，但是安全性不高。

   如果是后台应用JAVA集成，Web请求访问，文件服务再去访问Minio获取资源，然后再响应给Web端，此方式安全性高，但是链路较长，效率低了一半。。。

2. 公开访问权限 可以设置桶的访问策略为Public，这样就能直接访问到文件，但是各种针对于用户不需要登录就能访问的照片，文件等，因为安全性最低。

3. **临时访问URL**

WEB端可以请求后台服务，后台服务调用getPresignedObjectUrl方法，返回一个临时访问路径，WEB端使用此链接直接去访问对象，此方式安全可靠，效率也高，但是多了一步请求临时URL的访问。



