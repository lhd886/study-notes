# Docker 基础教程

## 一、基本命令

### 1. 帮助命令

```shell
docker version #显示版本信息
docker 命令 --help # 显示
docker info  # 显示docker服务器的详细信息
```



### 2. 镜像命令

#### （1）列出镜像列表

- 命令

```shell
docker images
```

```shell
[root@centos-test ~]# docker images
REPOSITORY   TAG       IMAGE ID   CREATED   SIZE
```

> 选项说明
>
> - **REPOSITORY：**表示镜像的仓库源
> - **TAG：**镜像的标签
> - **IMAGE ID：**镜像ID
> - **CREATED：**镜像创建时间
> - **SIZE：**镜像大小
>
> 同一仓库源可以有多个 TAG，代表这个仓库源的不同个版本



```shell
runoob@runoob:~$ docker run -t -i ubuntu:15.10 /bin/bash 
root@d77ccb2e5cca:/#
```

> 参数说明
>
> - **-i**: 交互式操作。
> - **-t**: 终端。
> - **ubuntu:15.10**: 这是指用 ubuntu 15.10 版本镜像为基础来启动容器。
> - **/bin/bash**：放在镜像名后的是命令，这里我们希望有个交互式 Shell，因此用的是 /bin/bash。



#### （2）获得镜像

- 命令

> `tag`: 不写tag默认是latest

```shell
docker pull 镜像名[:tag]
```

```shell
[root@centos-test ~]# docker pull mysql:5.7
5.7: Pulling from library/mysql
72a69066d2fe: Pull complete 
93619dbc5b36: Pull complete 
99da31dd6142: Pull complete 
626033c43d70: Pull complete 
37d5d7efb64e: Pull complete 
ac563158d721: Pull complete 
d2ba16033dad: Pull complete 
0ceb82207cd7: Pull complete 
37f2405cae96: Pull complete 
e2482e017e53: Pull complete 
70deed891d42: Pull complete 
Digest: sha256:f2ad209efe9c67104167fc609cca6973c8422939491c9345270175a300419f94
Status: Downloaded newer image for mysql:5.7
docker.io/library/mysql:5.7
```



#### （3）查找镜像

- 通过网站

> 可以从 Docker Hub 网站来搜索镜像
>
> Docker Hub 网址为： **https://hub.docker.com/**



- 通过命令查看

```shell
docker search 镜像名
```

```shell
[root@centos-test ~]#  docker search httpd
NAME        DESCRIPTION                            STARS     OFFICIAL   AUTOMATED
httpd       The Apache HTTP Server Project          4438      [OK]       

```

> **NAME:** 镜像仓库源的名称
>
> **DESCRIPTION:** 镜像的描述
>
> **OFFICIAL:** 是否 docker 官方发布
>
> **stars:** 类似 Github 里面的 star，表示点赞、喜欢的意思。
>
> **AUTOMATED:** 自动构建。



#### （4）删除镜像

- 命令

```shell
# 按镜像ID删除
docker rmi 镜像名
# 按镜像ID删除
docker rmi -f 镜像ID  镜像ID1 镜像ID2
# 删除所有镜像
docker rmi -f $(docker images -aq)
```

```shell
[root@centos-test ~]# docker images
REPOSITORY   TAG       IMAGE ID       CREATED         SIZE
mysql        5.7       c20987f18b13   17 months ago   448MB
[root@centos-test ~]# docker rmi -f c20987f18b13
```



#### （5）提交镜像

> 当我们从 docker 镜像仓库中下载的镜像不能满足我们的需求时，我们可以通过以下两种方式对镜像进行更改。
>
> - 1、从已经创建的容器中更新镜像，并且提交这个镜像
> - 2、使用 Dockerfile 指令来创建一个新的镜像
>
> 下面将讲解提交镜像的方式

- 提交自己想要的镜像

```shell
docker commit -m="提交的描述信息" -a="作者" 容器名ID  目标镜像名:[自定义TAG]
```

> 将别人的修改以后，创建一个新的容器副本,生成新的镜像
>
> 下面是一个示例关于tomcat ，官方的tomcat 的webapps的文件夹里面是没有任何的项目文件的所以创建一个有初始项目文件的tomcat镜像



```shell
docker commit -m="tomcat new image" -a="lhd" c7b51f3674f3   mytomcat:1.1
```

```shell
[root@centos-test ~]# docker commit -m="tomcat new image" -a="lhd" c7b51f3674f3   mytomcat:1.1
sha256:78e5524b1ec48d2bc25669898e5cd7fd0c2c954f2ef66fcc53ada3062423a380
[root@centos-test ~]# docker images
REPOSITORY      TAG       IMAGE ID       CREATED          SIZE
mytomcat        1.1       78e5524b1ec4   20 seconds ago   684MB
elasticsearch   8.1.0     b9fc6ca9dc52   15 months ago    1.22GB
nginx           latest    605c77e624dd   17 months ago    141MB
tomcat          9.0       b8e65a4d736d   17 months ago    680MB
tomcat          latest    fb5657adc892   17 months ago    680MB
mysql           5.7       c20987f18b13   17 months ago    448MB
centos          latest    5d0da3dc9764   20 months ago    231MB
```



- 使用自己提交的镜像

```shell
docker run -d --name mytomcat1 -p 8080:8080 mytomcat:1.1
```



#### （6）设置镜像标签

- 命令

```shell
docker tag 镜像ID 镜像源名:新tag
```

```shell
runoob@runoob:~$ docker images
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
runoob/centos       6.7                 860c279d2fec        5 hours ago         190.6 MB
runoob/centos       dev                 860c279d2fec        5 hours ago         190.6 MB
runoob/ubuntu       v2                  70bf1840fd7c        22 hours ago        158.5 MB
ubuntu              14.04               90d5884b1ee0        6 days ago          188 MB
php                 5.6                 f40e9e0f10c8        10 days ago         444.8 MB
nginx               latest              6f8d099c3adc        13 days ago         182.7 MB
mysql               5.6                 f2e8d6c772c0        3 weeks ago         324.6 MB
httpd               latest              02ef73cf1bc0        3 weeks ago         194.4 MB
ubuntu              15.10               4e3b13c8a266        5 weeks ago         136.3 MB
hello-world         latest              690ed74de00f        6 months ago        960 B
centos              6.7                 d95b5ca17cc3        6 months ago        190.6 MB
training/webapp     latest              6fae60ef3446        12 months ago       348.8 MB
```



### 3. 容器命令

#### （1）运行启动容器

##### =  **创建容器并启动**

- 命令

```shell
# 启动容器
docker run [参数] 镜像名
# 退出容器
exit
```

```shell
# 常用参数说明
--name="Name"  	# 容器名称 tomcat01 tomcat01区分容器
-d				# 后台方式运行
-it 			# 使用交互方式运行
-p				# （小写）指定容器端口 端口映射
	-p ip:主机端口:容器端口
	-p主机端口:容器端口 (常用)
	-p 容器端口
	容器端口
-P				# （小写）随机指定容器端口
-v 				# 文件映射
```

```shell
# 示例 运行centos容器

# 下载镜像
docker

# 启动并进入容器
docker run -it centos /bin/bash

# 结果
[root@centos-test ~]# docker run -it centos /bin/sh
sh-4.4# uname -r
3.10.0-1160.el7.x86_64
sh-4.4# uname -a
Linux 74abefb41be8 3.10.0-1160.el7.x86_64 #1 SMP Mon Oct 19 16:18:59 UTC 2020 x86_64 x86_64 x86_64 GNU/Linux


# 退出容器
exit
# 退出时后台运行
Ctrl + P + Q
```



##### = **启动已停止运行容器**

- 查看已经停止的容器

```shell
docker ps -a

[root@centos-test ~]# docker ps -a
CONTAINER ID   IMAGE     COMMAND     CREATED          STATUS   PORTS     NAMES    
74abefb41be8   centos    "/bin/sh"   19 minutes ago   Exited   minutes ago      mystifying_ishizaka
```

- 启动容器

```shell
docker start 容器ID
```



##### = **后台启动容器**

```shell
# -d 指定容器的运行模式
docker run -d 镜像名

# 常见问题
# docker后台启动运行，就必须要有一个前台的进程。否则会自动停止 例如nginx
```



##### = **进入运行中的容器**

> 在使用 **-d** 参数时，容器启动后会进入后台。此时想要进入容器，可以通过以下指令进入：
>
> - **docker attach**:  进入正在运行的命令行
> - **docker exec**：推荐大家使用 docker exec 命令，因为此命令会退出容器终端，但不会导致容器的停止。

```shell
docker attach  <容器 ID>
docker exec [参数] <容器 ID> 
```

```shell
# 示例
docker attach 1e560fca3906 
docker exec -it 243c32535da7 /bin/bash
```



#### （2）查看所有容器信息

- 命令

```shell
docker ps
```

```shell
docker ps		# 列出当前正在运行的容器
docker ps -a	# 列出当前正在运行的容器 和历史运行过的容器
docker ps -n=?  # 列出最近创建的容器
docker ps -q	# 只显示容器的编号
```

```shell
# 示例展示
[root@centos-test ~]# docker ps
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
```



#### （3）启动,停止,删除容器

- **启动容器**

```shell
docker start 容器ID
```

- **停止容器**

```shell
docker stop <容器 ID> <容器2 ID>...
docker kiil <容器 ID> # 强制停止
```

- **重启容器**

```shell
docker restart <容器 ID>
```



- **删除容器命令**

```shell
# 删除容器 
docker rm 容器名ID

# 删除全部容器
docker rm -f $(docker ps -aq)

# 清理掉所有处于终止状态的容器
docker container prune
```



#### （4）导入导出容器

- 导出容器

```shell
docker export 1e560fca3906 > ubuntu.tar
```



- 导入容器快照

> 可以使用 docker import 从容器快照文件中再导入为镜像，以下实例将快照文件 ubuntu.tar 导入到镜像 test/ubuntu:v1

```shell
cat docker/ubuntu.tar | docker import - test/ubuntu:v1
```

> 通过指定 URL 或者某个目录来导入

```shell
docker import http://example.com/exampleimage.tgz example/imagerepo
```



#### （5）日志,进程,检查

- 查看容器日志

```
docker logs [ID或者名字] 
```

```shell
--details        	# 展示详细日志
-f   				# 
--since string   	# 显示什么时间后的日志
-n, --tail string   # 显示数量 默认全部
-t, --timestamps   	# 显示
--until string   	# 显示多久之前
```

- 查看容器进程

> 使用 docker top 来查看容器内部运行的进程

```shell
docker top [ID或者名字] 
```



- 获得容器信息

> 使用 **docker inspect** 来查看 Docker 的底层信息。它会返回一个 JSON 文件记录着 Docker 容器的配置和状态信息。

```shell
docker inspect [ID或者名字] 
```



#### （6）拷贝文件

- 容器内拷贝到主机上

```shell
docker cp 容器ID/容器文件目录  主机目录

# 
docker cp centos/hone/test.java  /home
```



#### （7）测试

> 在没有下载镜像的情况下可以直接使用下面的命令进行测试

```shell
docker run -it 镜像名:版本

# 自动用完即删
docker run -it tomcat:9.0
```



## 二、容器数据卷

### （1）基本使用命令

- 文件映射命令

```shell
docker run -it -v 主机目录:容器目录
```

> 说明：
>
> - 文件映射以后，容器与数据的映射文件数据同步产生
>
> - 容器删除以后相应的文件仍然会在映射的主机文件中

```shell
# 使用示例 数据双向绑定
docker run -it -v /home/test:/home --name centos1 centos
```



- 查看所有数据卷的情况

```shell
docker volume ls
```



### （2）MySQL数据同步

#### = 主机与容器同步

> docker MySQL的数据同步

- 初始化

```shell
# 拉取MySql镜像
docker pull mysql:5.7

[root@centos-test home]# docker images
REPOSITORY      TAG       IMAGE ID       CREATED          SIZE
mysql           5.7       c20987f18b13   17 months ago    448MB
```



- 启动容器并运行文件

```shell
docker  run -d -p 3306:3306 -v /home/mysql/conf:/etc/mysql/conf.d -v /home/mysql/data:/var/lib/mysql -e MYSQL_ROOT_PASSWORD=123456 --name mysql-01 mysql:5.7
```



#### = 多个容器同步

- 创建容器

> **--volumes-from**: 
>
> 挂载在一起的容器中的
>
> - 下面的四个容器中容器卷目录得文件是共通的，无论谁在容器卷中创建文件，四个文件都可以得到
> - 删除任何容器，数据都会存在。数据复制机制
> - 继承的关系不会有影响

```shell
# 第一个节点正常配置
docker  run -d -p 3306:3306 -v /home/mysql/conf:/etc/mysql/conf.d -v /home/mysql/data:/var/lib/mysql -e MYSQL_ROOT_PASSWORD=123456 --name mysql-01 mysql:5.7

# 后面继承配置环境
docker  run -d -p 3306:3306  -e MYSQL_ROOT_PASSWORD=123456 --name mysql-02 --volumes-from mysql-01 mysql:5.7

docker  run -d -p 3306:3306  -e MYSQL_ROOT_PASSWORD=123456 --name mysql-03 --volumes-from mysql-01 mysql:5.7
```



```shell
# docker01
docker run -it --name docker01 lhd/centos:2.0 /bin/bash

# docker02 继承 docker01
docker run -it --name docker02  --volumes-from docker01 lhd/centos:2.0

# docker03 继承 docker01
docker run -it --name docker03  --volumes-from docker01 lhd/centos:2.0

# docker04 继承 docker02
docker run -it --name docker04  --volumes-from docker02 lhd/centos:2.0
```

```shell
# volume01	volume02 容器卷
[root@656057f569af /]# ls
bin  dev  etc  home  lib  lib64  lost+found  media  mnt  opt  proc  root  run  sbin  srv  sys  tmp  usr  var  volume01	volume02

[root@656057f569af volume01]# ls
test01.java  test02.java  test03.java  test04.java
```



### （3）具名和匿名挂载

> *注意*：所有docker容器内的卷，没有指定目录的情况下都在`/var/lib/docker/volumes/xxx/_data`
>
> ```shell
> cd /var/lib/docker/volumes
> 
> [root@centos-test docker]# cd volumes/
> [root@centos-test volumes]# ls
> backingFsBlockDev  d8a008504b11df5cf3ef0f166ae95db95e487048509e53c9508e5bd87918dac8  juam-nginx  metadata.db
> ```
>
> 

- 匿名挂载

```shell
docker run -d -P --name 容器名 -v 容器内路径  镜像名:tag
```

```shell
# 匿名挂载 -v 容器内的路径
docker run -d -P --name nginx02 -v /etc/nginx nginx


# 查看数据卷的情况
docker volume ls
[root@centos-test mysql]# docker volume ls
DRIVER    VOLUME NAME
local     d8a008504b11df5cf3ef0f166ae95db95e487048509e53c9508e5bd87918dac8
```



- 具名挂载

```shell
docker run -d -P --name 容器名 -v  卷名:容器内路径 镜像名:tag
```

```shell
# 具名挂载
docker run -d -P --name nginx03 -v juam-nginx:/etc/nginx nginx


# 查看相关的信息
[root@centos-test mysql]# docker run -d -P --name nginx03 -v juam-nginx:/etc/nginx nginx
f8c97c50b47f6d467b7018e3026e4a8d9dde9816d90be2a66333eb8f67c2b5f3
[root@centos-test mysql]# docker volume ls
DRIVER    VOLUME NAME
local     d8a008504b11df5cf3ef0f166ae95db95e487048509e53c9508e5bd87918dac8
local     juam-nginx
```



- 判断挂载的类型

```shell
-v  容器内路径			# 匿名
-v	卷名:容器内路径		# 具名
-v	/主机内路径:容器内地址	# 主机·名
```



### （4）设置权限

```shell
# 通过 -v 容器内路径:ro rw 改变读写权限
# ro 只读 容器内数据只能从外部改变
# rw  可读可写 默认

docker run -d -P --name nginx03 -v juam-nginx:/etc/nginx:ro  nginx
```



### （5）Dockerfile构建数据卷

- 编写Dockerfile文件

```dockerfile
# 镜像
FROM centos
# 数据卷挂载
VOLUME ["volume01","volume02"]
# 输出数据
CMD echo "-----end-----"
CMD /bin/bash
```



- 执行dockerfile   **后面的`.`非常重要**

```shell
docker build -f /home/docker-vlonme-test/dockerfile1 -t lhd/centos:1.0 .
```

![image-20230601210503769](https://minio.opentoolbox.cn/md-images/md/Docker%20%E5%9F%BA%E7%A1%80%E6%95%99%E7%A8%8B/2026_01_05_3390a9.png)

```shell
[root@centos-test home]# docker images
REPOSITORY      TAG       IMAGE ID       CREATED         SIZE
# 自己生成的镜像
lhd/centos      1.0       a81b596fb316   20 months ago   231MB
centos          latest    5d0da3dc9764   20 months ago   231MB
```



- 启动自己创建的镜像

```shell
# 格式
docker run -it --name 容器名 镜像名:tag /bin/bash

docker run -it --name docker01 lhd/centos:1.0 /bin/bash
```

```bash
# 进入容器 有两个数据卷
[root@3f11f3eeed38 /]# ls
bin  dev  etc  home  lib  lib64  lost+found  media  mnt  opt  proc  root  run  sbin  srv  sys  tmp  usr  var  volume01	volume02
```



```
dcoker inspect 容器ID
```

![image-20230601211530773](https://minio.opentoolbox.cn/md-images/md/Docker%20%E5%9F%BA%E7%A1%80%E6%95%99%E7%A8%8B/2026_01_05_323326.png)



## 三、Docker Dockerfile

> Dockerfile 是一个用来构建镜像的文本文件，文本内容包含了一条条构建镜像所需的指令和说明。



### 1. 构建镜像

#### （1）编写dockerfile

> = 每个保留字必须大写
>
> = 命令从上往下执行
>
> = 每个命令都是一层
>
> = 尽量的简化命令层数



> `scratch `: 基础镜像

```dockerfile
# 官方操作
FROM scratch

```



```dockerfile
# 示例实战 自制centos

FROM centos
# 作者信息
MAINTAINER lhd<lhd86@outlook.com>
# 设置工作目录
ENV MYPATH /usr/local
# 切换到工作目录
WORKDIR $MYPATH
# 执行相关的命令
CMD yum -y install vim
CMD yum -y install net-tools
# 暴露端口
EXPOSE 80

# 默认进入的命令行
CMD /bin/bash
```





> *注意*：Dockerfile 的指令每执行一次都会在 docker 上新建一层。所以过多无意义的层，会造成镜像膨胀过大。

```dockerfile
FROM centos
RUN yum -y install wget
RUN wget -O redis.tar.gz "http://download.redis.io/releases/redis-5.0.3.tar.gz"
RUN tar -xvf redis.tar.gz

# 简化后
FROM centos
RUN yum -y install wget \
    && wget -O redis.tar.gz "http://download.redis.io/releases/redis-5.0.3.tar.gz" \
    && tar -xvf redis.tar.gz
```



#### （2）构建镜像命令

```shell
# 不要忘记最后的 . 
docker build -f docker文件名 -t 自定义生成的镜像名 .
```

> *上下文路径*
>
> 构建镜像最后面的 `.`就是上下文路径
>
> 上下文路径，是指 docker 在构建镜像，有时候想要使用到本机的文件（比如复制），docker build 命令得知这个路径后，会将路径下的所有内容打包。
>
> **解析**：由于 docker 的运行模式是 C/S。我们本机是 C，docker 引擎是 S。实际的构建过程是在 docker 引擎下完成的，所以这个时候无法用到我们本机的文件。这就需要把我们本机的指定目录下的文件一起打包提供给 docker 引擎使用。
>
> 如果未说明最后一个参数，那么默认上下文路径就是 Dockerfile 所在的位置。
>
> **注意**：上下文路径下不要放无用的文件，因为会一起打包发送给 docker 引擎，如果文件过多会造成过程缓慢。



#### （3）查看镜像构建过程

```shell
docker history 镜像ID
```

![image-20230601231711003](https://minio.opentoolbox.cn/md-images/md/Docker%20%E5%9F%BA%E7%A1%80%E6%95%99%E7%A8%8B/2026_01_05_625888.png)



### 2. 指令说明

#### （1）命令摘要

> **命令摘要**
>
> - `FROM`- 指定基础镜像
>
> - `MAINTAINER-` 镜像维护者信息（镜像维护者姓名或邮箱地址）
>
> - `RUN`- 构建镜像执行的命令，每一次RUN都会构建一层
>
> - `CMD`- 容器启动的命令，如果有多个则以最后一个为准，也可以为ENTRYPOINT提供参数
>
> - `VOLUME`- 定义数据卷，如果没有定义则使用默认
>
> - `USER`- 指定后续执行的用户组和用户
>
> - `WORKDIR`- 切换当前执行的工作目录，设置当前工作目录
>
> - `HEALTHCHECH`- 健康检测指令
>
> - `ARG`- 变量属性值，但不在容器内部起作用,构建时指定的一些参数
>
> - `EXPOSE`- 暴露端口，声明容器的服务端口（仅仅是声明）
>
> - `ENV`- 变量属性值，容器内部也会起作用，设置容器环境变量
>
> - `ADD`- 添加文件，如果是压缩文件也解压,拷贝文件或目录到容器中，如果是URL或压缩包便会自动下载或自动解压
>
> - `COPY`- 拷贝文件，以复制的形式,拷贝文件或目录到容器中，跟ADD类似，但不具备自动下载或解压的功能
>
> - `ENTRYPOINT`- 容器进入时执行的命令，可以追加命令
>
> - `ONBUILD`- 当构建一个被继承的DockerFile  会触发ONBUILD指令



#### （2）命令详解

##### =  FROM

> **FROM**：定制的镜像都是基于 FROM 的镜像，这里的 nginx 就是定制需要的基础镜像。后续的操作都是基于 nginx。

```dockerfile
FROM centos # 基础镜像
```



##### =  RUN

> **RUN**：用于执行后面跟着的命令行命令。有以下俩种格式：

- shell格式

```shell
RUN <命令行命令>
# <命令行命令> 等同于，在终端操作的 shell 命令。
```

- exec格式

```shell
RUN ["可执行文件", "参数1", "参数2"]
# 例如：
# RUN ["./test.php", "dev", "offline"] 等价于 RUN ./test.php dev offline
```



#####  =  COPY

- 使用格式

```shell
COPY [--chown=<user>:<group>] <源路径1>...  <目标路径>
COPY [--chown=<user>:<group>] ["<源路径1>",...  "<目标路径>"]
```

> **[--chown=<user>:<group>]**：可选参数，用户改变复制到容器内文件的拥有者和属组。
>
> **<源路径>**：源文件或者源目录，这里可以是通配符表达式，其通配符规则要满足 Go 的 filepath.Match 规则

```shell
COPY hom* /mydir/
COPY hom?.txt /mydir/
```



##### =  ADD

> ADD 指令和 COPY 的使用格类似（同样需求下，官方推荐使用 COPY）。功能也类似，不同之处如下：
>
> - ADD 的优点：在执行 <源文件> 为 tar 压缩文件的话，压缩格式为 gzip, bzip2 以及 xz 的情况下，会自动复制并解压到 <目标路径>。
> - ADD 的缺点：在不解压的前提下，无法复制 tar 压缩文件。会令镜像构建缓存失效，从而可能会令镜像构建变得比较缓慢。具体是否使用，可以根据是否需要自动解压来决定。



##### =  CMD

> 类似于 RUN 指令，用于运行程序，但二者运行的时间点不同:
>
> - CMD 在docker run 时运行。
> - RUN 是在 docker build。
>
> **作用**：为启动的容器指定默认要运行的程序，程序运行结束，容器也就结束。CMD 指令指定的程序可被 docker run 命令行参数中指定要运行的程序所覆盖。
>
> **注意**：如果 Dockerfile 中如果存在多个 CMD 指令，**仅最后一个生效**。

```shell
# 使用格式
CMD <shell 命令> 
CMD ["<可执行文件或命令>","<param1>","<param2>",...]  # 推荐
CMD ["<param1>","<param2>",...]  # 该写法是为 ENTRYPOINT 指令指定的程序提供默认参数
```

> 推荐使用第二种格式，执行过程比较明确。第一种格式实际上在运行的过程中也会自动转换成第二种格式运行，并且默认可执行文件是 sh。



##### =  ENTRYPOINT

> 定义容器启动时“必须执行”的主命令，容器一启动就会执行
>
> 一般用于：
>
> - 启动应用
> - 启动脚本
> - 固定行为（不希望被轻易覆盖）

```shell
# exce格式，数组形式，推荐！
ENTRYPOINT ["可执行文件路径", "参数1", "参数2"]

# 实际执行等价于
java -jar app.jar
```



🚀组合使用

```dockerfile
ENTRYPOINT ["java", "-jar", "app.jar"]
CMD ["--spring.profiles.active=prod"]


# 在docker run后实际执行
java -jar app.jar --spring.profiles.active=prod
```

覆盖CMD（不影响 ENTRYPOINT）

```bash
# 后面的条件会覆盖CMD的命令
docker run myapp --spring.profiles.active=test

# 等价于
java -jar app.jar --spring.profiles.active=test
```

覆盖 ENTRYPOINT（不常用）

```bash
docker run --entrypoint bash myapp
```



##### = ENV

> 设置环境变量，定义了环境变量，那么在后续的指令中，就可以使用这个环境变量。

```shell
# 使用格式
ENV <key> <value>
ENV <key1>=<value1> <key2>=<value2>...
```

```dockerfile
# 示例
ENV NODE_VERSION 7.2.0

RUN curl -SLO "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-x64.tar.xz" \
  && curl -SLO "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"
```



##### = ARG

> 构建参数，与 ENV 作用一致。不过作用域不一样。ARG 设置的环境变量仅对 Dockerfile 内有效，也就是说只有 docker build 的过程中有效，构建好的镜像内不存在此环境变量。
>
> 构建命令 docker build 中可以用 --build-arg <参数名>=<值> 来覆盖。

```shell
ARG <参数名>[=<默认值>]
```



##### = VOLUME

> 定义匿名数据卷。在启动容器时忘记挂载数据卷，会自动挂载到匿名卷。
>
> 作用：
>
> - 避免重要的数据，因容器重启而丢失，这是非常致命的。
> - 避免容器不断变大。
>
> 在启动容器 docker run 的时候，我们可以通过 -v 参数修改挂载点。

```dockerfile
VOLUME ["<路径1>", "<路径2>"...]
VOLUME <路径>
```



##### = EXPOSE

> 仅仅只是声明端口。
>
> 作用：
>
> - 帮助镜像使用者理解这个镜像服务的守护端口，以方便配置映射。
> - 在运行时使用随机端口映射时，也就是 docker run -P 时，会自动随机映射 EXPOSE 的端口。

```dockerfile
EXPOSE <端口1> [<端口2>...]
```



##### = WORKDIR

> 指定工作目录。用 WORKDIR 指定的工作目录，会在构建镜像的每一层中都存在。以后各层的当前目录就被改为指定的目录，如该目录不存在，WORKDIR 会帮你建立目录。
>
> docker build 构建镜像过程中的，每一个 RUN 命令都是新建的一层。只有通过 WORKDIR 创建的目录才会一直存在。

```dockerfile
# 格式
WORKDIR <工作目录路径>
```



##### = USER

> 用于指定执行后续命令的用户和用户组，这边只是切换后续命令执行的用户（用户和用户组必须提前已经存在）。

```shell
USER <用户名>[:<用户组>]
```



##### = HEALTHCHECK

> 用于指定某个程序或者指令来监控 docker 容器服务的运行状态。

```dockerfile
HEALTHCHECK [选项] CMD <命令>：设置检查容器健康状况的命令
HEALTHCHECK NONE：如果基础镜像有健康检查指令，使用这行可以屏蔽掉其健康检查指令

HEALTHCHECK [选项] CMD <命令> : 这边 CMD 后面跟随的命令使用，可以参考 CMD 的用法。
```



##### = ONBUILD

> 用于延迟构建命令的执行。简单的说，就是 Dockerfile 里用 ONBUILD 指定的命令，在本次构建镜像的过程中不会执行（假设镜像为 test-build）。当有新的 Dockerfile 使用了之前构建的镜像 FROM test-build ，这时执行新镜像的 Dockerfile 构建时候，会执行 test-build 的 Dockerfile 里的 ONBUILD 指定的命令。

```dockerfile
# 格式
ONBUILD <其它指令>
```



##### = LABEL

> LABEL 指令用来给镜像添加一些元数据（metadata），以键值对的形式.

```dockerfile
LABEL <key>=<value> <key>=<value> <key>=<value> ...
```

```dockerfile
LABEL org.opencontainers.image.authors="runoob"
```



### 3. 发布镜像

#### （1）发布到Docker Hub

> 首先需要注册自己的账号

- **登录和退出**

```shell
# 登录
docker login -u Docker账号用户名
```

```shell
# 退出
docker logout 
```



- 推送镜像

> 登录以后可以进行推送镜像到Docker hub上
>
> 注意：镜像名不能有重复，经常的命名规则：Docker账号用户名/镜像名 
>
> eg：lhd86/mydiyCentos

```shell
docker push Docker  自定义镜像的名称:tag
```

```shell
$ docker tag ubuntu:18.04 lhd86/ubuntu:18.04
$ docker image ls

REPOSITORY      TAG        IMAGE ID            CREATED           ...  
ubuntu          18.04      275d79972a86        6 days ago        ...  
lhd86/ubuntu 18.04      275d79972a86        6 days ago        ...  
$ docker push lhd86/ubuntu:18.04
$ docker search lhd86/ubuntu

NAME             DESCRIPTION       STARS         OFFICIAL    AUTOMATED
lhd86/ubuntu
```



#### （2）发布到阿里容器镜像

> 参考相关文档[容器镜像服务 ACR (aliyun.com)](https://help.aliyun.com/product/60716.html?spm=a2c4g.142247.0.0.1bae2557LsjVwl)



## 四、Docker 网络

### 1. 原理讲解

![mj4ht4ud](https://minio.opentoolbox.cn/md-images/md/Docker%20%E5%9F%BA%E7%A1%80%E6%95%99%E7%A8%8B/2026_01_05_23e533.png)

> 说明
>
> - 每创建一个容器，主机和容器都会产生一个网卡（并不相同），并且是相互对应的
> - 容器之间是通过docker0转发来完成数据传输的
>   - 方式一：容器将数据发送到docker0，docker0通过路由表传输
>   - 方式二：路由表如果查不到，docker0 会广播出去。
>
> doker0使用的是桥接的方式

![image-20230602204623132](https://minio.opentoolbox.cn/md-images/md/Docker%20%E5%9F%BA%E7%A1%80%E6%95%99%E7%A8%8B/2026_01_05_62e135.png)

![image-20230602210959466](https://minio.opentoolbox.cn/md-images/md/Docker%20%E5%9F%BA%E7%A1%80%E6%95%99%E7%A8%8B/2026_01_05_8a7c33.png)

> *注意*：Docker 中所有网络都是虚拟的。转发效率高





### 2. 容器互联

####  （1）link

> 不建议使用，太笨

```shell
[root@centos-test ~]# docker ps
CONTAINER ID   IMAGE        COMMAND             CREATED          STATUS          PORTS      NAMES
ba7caef89bd3   tomcat:9.0   "catalina.sh run"   31 minutes ago   Up 31 minutes   8080/tcp   tomcat02
4a8726a445c7   tomcat       "catalina.sh run"   48 minutes ago   Up 48 minutes   8080/tcp   tomcat01
# tomcat02 正在运行
[root@centos-test ~]# docker run -d -P --name tomcat03 --link tomcat02 tomcat:9.0
f7908373daa8f099852001b47cc7ade77508512b4dbbdcc06103255e22a55fcd

```

```shell
# 查看tomcat03的hosts文件，发现已经绑定
[root@centos-test ~]# docker exec -it tomcat03 cat /etc/hosts
127.0.0.1	localhost
::1	localhost ip6-localhost ip6-loopback
fe00::0	ip6-localnet
ff00::0	ip6-mcastprefix
ff02::1	ip6-allnodes
ff02::2	ip6-allrouters
172.17.0.3	tomcat02 ba7caef89bd3
172.17.0.4	f7908373daa8
```



#### （2）自定义网络

> 网络模式
>
> - bridge ：桥接 docker 默认
> - none：不配置网络
> - host：和主机共享网络
> - container：容器内联通

> **新建网络**

```shell
# bridge网络模式 test-net网络名称
docker network create -d bridge test-net

docker network create -d bridge --subnet 192.168.0.0/16 --getway 192.168.0.1 mynet


-d 			#参数指定 Docker 网络类型，有 bridge、overlay。
--subnet 	# 配置子网
--getway	# 配置网关
```



> **查看网络**

```shell
# 查看所有网络
docker network ls

# 示例
[root@centos-test ~]# docker network ls
NETWORK ID     NAME      DRIVER    SCOPE
0a9d2635b560   bridge    bridge    local
1a5e773c9c32   host      host      local
3997044bca64   none      null      local
```

```shell
# 查看网络信息
docker network inspect host

# 示例
[root@centos-test ~]# docker network inspect host
[
    {
        "Name": "host",
        "Id": "1a5e773c9c32dd630b4f76f870609e91c5761217b5e353b5b5b786d9dc3b07e6",
        "Created": "2023-05-31T14:56:06.751751008+08:00",
        "Scope": "local",
        "Driver": "host",
        "EnableIPv6": false,
        "IPAM": {
            "Driver": "default",
            "Options": null,
            "Config": []
        },
        "Internal": false,
        "Attachable": false,
        "Ingress": false,
        "ConfigFrom": {
            "Network": ""
        },
        "ConfigOnly": false,
        "Containers": {},
        "Options": {},
        "Labels": {}
    }
]
```



> **连接容器**

```shell
# 运行一个容器并连接到新建的 test-net 网络
docker run -itd --name test1 --network test-net ubuntu /bin/bash

# 打开新的终端，再运行一个容器并加入到 test-net 网络
docker run -itd --name test2 --network test-net ubuntu /bin/bash
```



> **网络连通**

```shell
# 一个容器两个IP,容器直接增加IP
docker network connect 【参数列表】 网络名 容器名
```



#### （3）配置DNS

> 在宿主机的 /etc/docker/daemon.json 文件中增加以下内容来设置全部容器的 DNS
>
> 设置后，启动容器的 DNS 会自动配置为 114.114.114.114 和 8.8.8.8。
>
> 配置完，需要重启 docker 才能生效。

```json
{
  "dns" : [
    "114.114.114.114",
    "8.8.8.8"
  ]
}
```

```shell
 docker run -it --rm  ubuntu  cat etc/resolv.conf
```

![img](https://minio.opentoolbox.cn/md-images/md/Docker%20%E5%9F%BA%E7%A1%80%E6%95%99%E7%A8%8B/2026_01_05_446509.png)

- **手动指定容器的配置**

```shell
docker run -it --rm -h host_ubuntu  --dns=114.114.114.114 --dns-search=test.com ubuntu

```

> 参数说明：
>
> **--rm**：容器退出时自动清理容器内部的文件系统。
>
> **-h HOSTNAME 或者 --hostname=HOSTNAME**： 设定容器的主机名，它会被写到容器内的 /etc/hostname 和 /etc/hosts。
>
> **--dns=IP_ADDRESS**： 添加 DNS 服务器到容器的 /etc/resolv.conf 中，让容器用这个服务器来解析所有不在 /etc/hosts 中的主机名。
>
> **--dns-search=DOMAIN**： 设定容器的搜索域，当设定搜索域为 .example.com 时，在搜索一个名为 host 的主机时，DNS 不仅搜索 host，还会搜索 host.example.com。

![img](https://minio.opentoolbox.cn/md-images/md/Docker%20%E5%9F%BA%E7%A1%80%E6%95%99%E7%A8%8B/2026_01_05_5c698b.png)

> 如果在容器启动时没有指定 **--dns** 和 **--dns-search**，Docker 会默认用宿主主机上的 /etc/resolv.conf 来配置容器的 DNS。



## 五、Docker Compose

### 1. 简介

> Compose 是用于定义和运行多容器 Docker 应用程序的工具。通过 Compose，您可以使用 YML 文件来配置应用程序需要的所有服务。然后，使用一个命令，就可以从 YML 文件配置中创建并启动所有服务。

> Compose 使用的三个步骤：
>
> - 使用 Dockerfile 定义应用程序的环境。
> - 使用 docker-compose.yml 定义构成应用程序的服务，这样它们可以在隔离环境中一起运行。
> - 最后，执行 docker-compose up 命令来启动并运行整个应用程序。

```yaml
# docker-compose.yml  配置实例
version: "3"
services:
 
  redis:
    image: redis:alpine
    ports:
      - "6379"
    networks:
      - frontend
    deploy:
      replicas: 2
      update_config:
        parallelism: 2
        delay: 10s
      restart_policy:
        condition: on-failure
 
  db:
    image: postgres:9.4
    volumes:
      - db-data:/var/lib/postgresql/data
    networks:
      - backend
    deploy:
      placement:
        constraints: [node.role == manager]
 
  vote:
    image: dockersamples/examplevotingapp_vote:before
    ports:
      - 5000:80
    networks:
      - frontend
    depends_on:
      - redis
    deploy:
      replicas: 2
      update_config:
        parallelism: 2
      restart_policy:
        condition: on-failure
 
  result:
    image: dockersamples/examplevotingapp_result:before
    ports:
      - 5001:80
    networks:
      - backend
    depends_on:
      - db
    deploy:
      replicas: 1
      update_config:
        parallelism: 2
        delay: 10s
      restart_policy:
        condition: on-failure
 
  worker:
    image: dockersamples/examplevotingapp_worker
    networks:
      - frontend
      - backend
    deploy:
      mode: replicated
      replicas: 1
      labels: [APP=VOTING]
      restart_policy:
        condition: on-failure
        delay: 10s
        max_attempts: 3
        window: 120s
      placement:
        constraints: [node.role == manager]
 
  visualizer:
    image: dockersamples/visualizer:stable
    ports:
      - "8080:8080"
    stop_grace_period: 1m30s
    volumes:
      - "/var/run/docker.sock:/var/run/docker.sock"
    deploy:
      placement:
        constraints: [node.role == manager]
 
networks:
  frontend:
  backend:
 
volumes:
  db-data:
```



### 2. 安装

> **方式一**：从github上下载docker-compose二进制文件安装

- 下载最新版的docker-compose文件 

```shell
sudo curl -L https://github.com/docker/compose/releases/download/1.16.1/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose
```

- 若是github访问太慢，可以用daocloud下载

```shell
sudo curl -L https://get.daocloud.io/docker/compose/releases/download/1.25.1/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose
```



> **方式二**：pip安装

```shell
sudo pip install docker-compose
```



> **方式三**：文件直接安装，将文件复制到 /usr/local/bin

![image-20230619210254886](https://minio.opentoolbox.cn/md-images/md/Docker%20%E5%9F%BA%E7%A1%80%E6%95%99%E7%A8%8B/2026_01_05_31452b.png)



> **下载完成后，就可以进行下述的操作**

- 添加可执行权限

```shell
sudo chmod +x /usr/local/bin/docker-compose
```

- 创建软链接

```shell
sudo ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose
```

- 测试安装结果

```shell
$ docker-compose --version
 
docker-compose version 1.16.1, build 1719ceb
```



### 3. 使用流程

- 第一步：创建工作目录，并放入相应的程序文件

- 第二步：在工作目录下，创建Dockerfile文件，并编写

- 第三步：在工作目录下，创建docker-compose.yml文件，编写配置

- 第四步：在工作目录下，使用 Compose 命令构建和运行您的应用

  ```shell
  docker-compose up
  # 后台执行
  docker-compose up -d
  ```



### 4. 常用命令

```shell
docker-compose 命令
```

| 命令               | 描述                         |
| ------------------ | ---------------------------- |
| build              | 重新构建服务                 |
| ps                 | 列出容器                     |
| up                 | 创建和启动容器               |
| exec               | 在容器里面执行命令           |
| scale              | 指定一个服务容器启动数量     |
| top                | 显示正在运行的容器进程       |
| logs               | 查看服务容器的输出           |
| down               | 删除容器、网络、数据卷和镜像 |
| stop/start/restart | 停止/启动/重启服务           |



### 5. yml 配置指令参考

#### = version

> 指定本 yml 依从的 compose 哪个版本制定的。

#### = build

> 指定为构建镜像上下文路径
>
> 参数说明
>
> - context：上下文路径。
> - dockerfile：指定构建镜像的 Dockerfile 文件名。
> - args：添加构建参数，这是只能在构建过程中访问的环境变量。
> - labels：设置构建镜像的标签。
> - target：多层构建，可以指定构建哪一层。

```yaml
# 例如 webapp 服务，指定为从上下文路径 ./dir/Dockerfile 所构建的镜像
version: "3.7"
services:
  webapp:
    build: ./dir
```

```yaml
# 作为具有在上下文指定的路径的对象，以及可选的 Dockerfile 和 args
version: "3.7"
services:
  webapp:
    build:
      context: ./dir
      dockerfile: Dockerfile-alternate
      args:
        buildno: 1
      labels:
        - "com.example.description=Accounting webapp"
        - "com.example.department=Finance"
        - "com.example.label-with-empty-value"
      target: prod
```

#### = cap_add，cap_drop

```yaml
# 添加或删除容器拥有的宿主机的内核功能
cap_add:
  - ALL # 开启全部权限

cap_drop:
  - SYS_PTRACE # 关闭 ptrace权限
```

#### = cgroup_parent

```yaml
# 为容器指定父 cgroup 组，意味着将继承该组的资源限制
cgroup_parent: m-executor-abcd
```

#### = command

```yaml
# 覆盖容器启动的默认命令
command: ["bundle", "exec", "thin", "-p", "3000"]
```

#### = container_name

```yaml
# 指定自定义容器名称，而不是生成的默认名称。
container_name: my-web-container
```

#### = depends_on

> **设置依赖关系**
>
> - docker-compose up ：以依赖性顺序启动服务。在以下示例中，先启动 db 和 redis ，才会启动 web。
> - docker-compose up SERVICE ：自动包含 SERVICE 的依赖项。在以下示例中，docker-compose up web 还将创建并启动 db 和 redis。
> - docker-compose stop ：按依赖关系顺序停止服务。在以下示例中，web 在 db 和 redis 之前停止。
>
> 注意：web 服务不会等待 redis db 完全启动 之后才启动。

```yaml
version: "3.7"
services:
  web:
    build: .
    depends_on:
      - db
      - redis
  redis:
    image: redis
  db:
    image: postgres
```



#### = deploy

> 指定与服务的部署和运行有关的配置。只在 swarm 模式下才会有用。

```yaml
version: "3.7"
services:
  redis:
    image: redis:alpine
    deploy:
      mode：replicated
      replicas: 6
      endpoint_mode: dnsrr
      labels: 
        description: "This redis service label"
      resources:
        limits:
          cpus: '0.50'
          memory: 50M
        reservations:
          cpus: '0.25'
          memory: 20M
      restart_policy:
        condition: on-failure
        delay: 5s
        max_attempts: 3
        window: 120s
```

可选参数

- **endpoint_mode**：访问集群服务的方式。

```yaml
endpoint_mode: vip 
# Docker 集群服务一个对外的虚拟 ip。所有的请求都会通过这个虚拟 ip 到达集群服务内部的机器。
endpoint_mode: dnsrr
# DNS 轮询（DNSRR）。所有的请求会自动轮询获取到集群 ip 列表中的一个 ip 地址。
```

- **labels**：在服务上设置标签。可以用容器上的 labels（跟 deploy 同级的配置） 覆盖 deploy 下的 labels。

- **mode**：指定服务提供的模式。

  - **replicated**：复制服务，复制指定服务到集群的机器上。

  - **global**：全局服务，服务将部署至集群的每个节点。

  - 图解：下图中黄色的方块是 replicated 模式的运行情况，灰色方块是 global 模式的运行情况。

    ![img](https://minio.opentoolbox.cn/md-images/md/Docker%20%E5%9F%BA%E7%A1%80%E6%95%99%E7%A8%8B/2026_01_05_5a6bf5.png)

- **replicas：mode** 为 replicated 时，需要使用此参数配置具体运行的节点数量。

- **resources**：配置服务器资源使用的限制，例如上例子，配置 redis 集群运行需要的 cpu 的百分比 和 内存的占用。避免占用资源过高出现异常。

- **restart_policy**：配置如何在退出容器时重新启动容器。

  > - condition：可选 none，on-failure 或者 any（默认值：any）。
  > - delay：设置多久之后重启（默认值：0）。
  > - max_attempts：尝试重新启动容器的次数，超出次数，则不再尝试（默认值：一直重试）。
  > - window：设置容器重启超时时间（默认值：0）。

- **rollback_config**：配置在更新失败的情况下应如何回滚服务。

  > - parallelism：一次要回滚的容器数。如果设置为0，则所有容器将同时回滚。
  > - delay：每个容器组回滚之间等待的时间（默认为0s）。
  > - failure_action：如果回滚失败，该怎么办。其中一个 continue 或者 pause（默认pause）。
  > - monitor：每个容器更新后，持续观察是否失败了的时间 (ns|us|ms|s|m|h)（默认为0s）。
  > - max_failure_ratio：在回滚期间可以容忍的故障率（默认为0）。
  > - order：回滚期间的操作顺序。其中一个 stop-first（串行回滚），或者 start-first（并行回滚）（默认 stop-first ）。

- **update_config**：配置应如何更新服务，对于配置滚动更新很有用。

  > - arallelism：一次更新的容器数。
  > - delay：在更新一组容器之间等待的时间。
  > - failure_action：如果更新失败，该怎么办。其中一个 continue，rollback 或者pause （默认：pause）。
  > - monitor：每个容器更新后，持续观察是否失败了的时间 (ns|us|ms|s|m|h)（默认为0s）。
  > - max_failure_ratio：在更新过程中可以容忍的故障率。
  > - order：回滚期间的操作顺序。其中一个 stop-first（串行回滚），或者 start-first（并行回滚）（默认stop-first）。



#### = devices

> 指定设备映射列表

```yaml
devices:
  - "/dev/ttyUSB0:/dev/ttyUSB0"
```

#### = dns

> 自定义 DNS 服务器，可以是单个值或列表的多个值。

```yaml
dns: 8.8.8.8

dns:
  - 8.8.8.8
  - 9.9.9.9
```

#### = dns_search

> 自定义 DNS 搜索域。可以是单个值或列表

```yaml
dns_search: example.com

dns_search:
  - dc1.example.com
  - dc2.example.com
```

#### = entrypoint

> 覆盖容器默认的 entrypoint

```yaml
entrypoint: /code/entrypoint.sh

entrypoint:
    - php
    - -d
    - zend_extension=/usr/local/lib/php/extensions/no-debug-non-zts-20100525/xdebug.so
    - -d
    - memory_limit=-1
    - vendor/bin/phpunit
```

#### = env_file

> 从文件添加环境变量。可以是单个值或列表的多个值

```yaml
env_file: .env


env_file:
  - ./common.env
  - ./apps/web.env
  - /opt/secrets.env
```

#### = environment

> 添加环境变量。您可以使用数组或字典、任何布尔值，布尔值需要用引号引起来，以确保 YML 解析器不会将其转换为 True 或 False

```yaml
environment:
  RACK_ENV: development
  SHOW: 'true'
```

#### = expose

> 暴露端口，但不映射到宿主机，只被连接的服务访问

```yaml
# 仅可以指定内部端口为参数
expose:
 - "3000"
 - "8000"
```

#### = extra_hosts

> 添加主机名映射。类似 docker client --add-host

```yaml
extra_hosts:
 - "somehost:162.242.195.82"
 - "otherhost:50.31.209.229"
 
# 以上会在此服务的内部容器中 /etc/hosts 创建一个具有 ip 地址和主机名的映射关系
162.242.195.82  somehost
50.31.209.229   otherhost
```

#### = healthcheck

> 用于检测 docker 服务是否健康运行

```yaml
healthcheck:
  test: ["CMD", "curl", "-f", "http://localhost"] # 设置检测程序
  interval: 1m30s # 设置检测间隔
  timeout: 10s # 设置检测超时时间
  retries: 3 # 设置重试次数
  start_period: 40s # 启动后，多少秒开始启动检测程序
```

#### = image

> 指定容器运行的镜像

```yaml
image: redis
image: ubuntu:14.04
image: tutum/influxdb
image: example-registry.com:4000/postgresql
image: a4bc65fd # 镜像id
```

#### = logging

> 服务的日志记录配置

- driver：指定服务容器的日志记录驱动程序，默认值为json-file。

```yaml
# 有以下这三个选项
driver: "json-file"
driver: "syslog"
driver: "none"
```

- 仅在 json-file 驱动程序下，可以使用以下参数，限制日志得数量和大小。

```yaml
logging:
  driver: json-file
  options:
    max-size: "200k" # 单个文件大小为200k
    max-file: "10" # 最多10个文件
```

- 当达到文件限制上限，会自动删除旧得文件。syslog 驱动程序下，可以使用 syslog-address 指定日志接收地址。

```yaml
logging:
  driver: syslog
  options:
    syslog-address: "tcp://192.168.0.42:123"
```

#### = network_mode

> 设置网络模式

```yaml
network_mode: "bridge"
network_mode: "host"
network_mode: "none"
network_mode: "service:[service name]"
network_mode: "container:[container name/id]"
```

#### = networks

> 配置容器连接的网络，引用顶级 networks 下的条目
>
> **aliases** ：同一网络上的其他容器可以使用服务名称或此别名来连接到对应容器的服务。

```yaml
services:
  some-service:
    networks:
      some-network:
        aliases:
         - alias1
      other-network:
        aliases:
         - alias2
networks:
  some-network:
    # Use a custom driver
    driver: custom-driver-1
  other-network:
    # Use a custom driver which takes special options
    driver: custom-driver-2
```



#### = restart

> - no：是默认的重启策略，在任何情况下都不会重启容器。
> - always：容器总是重新启动。
> - on-failure：在容器非正常退出时（退出状态非0），才会重启容器。
> - unless-stopped：在容器退出时总是重启容器，但是不考虑在Docker守护进程启动时就已经停止了的容器
>
> 注：swarm 集群模式，请改用 restart_policy。

```yaml
restart: "no"
restart: always
restart: on-failure
restart: unless-stopped
```

#### = secrets

> 存储敏感数据，例如密码

```yaml
version: "3.1"
services:

mysql:
  image: mysql
  environment:
    MYSQL_ROOT_PASSWORD_FILE: /run/secrets/my_secret
  secrets:
    - my_secret

secrets:
  my_secret:
    file: ./my_secret.txt
```

#### = security_opt

> 修改容器默认的 schema 标签

```yaml
security-opt：
  - label:user:USER   # 设置容器的用户标签
  - label:role:ROLE   # 设置容器的角色标签
  - label:type:TYPE   # 设置容器的安全策略标签
  - label:level:LEVEL  # 设置容器的安全等级标签
```

#### = stop_grace_period

> 指定在容器无法处理 SIGTERM (或者任何 stop_signal 的信号)，等待多久后发送 SIGKILL 信号关闭容器

```yaml
# 默认的等待时间是 10 秒
stop_grace_period: 1s # 等待 1 秒
stop_grace_period: 1m30s # 等待 1 分 30 秒 
```

#### = stop_signal

> 设置停止容器的替代信号。默认情况下使用 SIGTERM 。

```yaml
# 使用 SIGUSR1 替代信号 SIGTERM 来停止容器。
stop_signal: SIGUSR1
```

#### = sysctls

> 设置容器中的内核参数，可以使用数组或字典格式

```yaml
sysctls:
  net.core.somaxconn: 1024
  net.ipv4.tcp_syncookies: 0

sysctls:
  - net.core.somaxconn=1024
  - net.ipv4.tcp_syncookies=0
```

#### = tmpfs

> 在容器内安装一个临时文件系统。可以是单个值或列表的多个值

```yaml
tmpfs: /run

tmpfs:
  - /run
  - /tmp
```

#### = ulimits

> 覆盖容器默认的 ulimit。

```
ulimits:
  nproc: 65535
  nofile:
    soft: 20000
    hard: 40000
```

#### = volumes

> 将主机的数据卷或着文件挂载到容器里

```yaml
version: "3.7"
services:
  db:
    image: postgres:latest
    volumes:
      - "/localhost/postgres.sock:/var/run/postgres/postgres.sock"
      - "/localhost/data:/var/lib/postgresql/data"
```



## 六、Docker Machine

### 1. 简介

> Docker Machine 是一种可以让您在虚拟主机上安装 Docker 的工具，并可以使用 docker-machine 命令来管理主机。
>
> Docker Machine 也可以集中管理所有的 docker 主机，比如快速的给 100 台服务器安装上 docker。
>
> Docker Machine 管理的虚拟主机可以是机上的，也可以是云供应商，如阿里云，腾讯云，AWS，或 DigitalOcean。
>
> 使用 docker-machine 命令，您可以启动，检查，停止和重新启动托管主机，也可以升级 Docker 客户端和守护程序，以及配置 Docker 客户端与您的主机进行通信。

![image-20230603101154911](https://minio.opentoolbox.cn/md-images/md/Docker%20%E5%9F%BA%E7%A1%80%E6%95%99%E7%A8%8B/2026_01_05_faf8e9.png)



### 2. 安装

> 安装 Docker Machine 之前你需要先安装 Docker
>
> **注意：**各版本更新日志里面也有安装说明：https://github.com/docker/machine/releases

- Linux安装命令

```shell
$ base=https://github.com/docker/machine/releases/download/v0.16.0 &&
  curl -L $base/docker-machine-$(uname -s)-$(uname -m) >/tmp/docker-machine &&
  sudo mv /tmp/docker-machine /usr/local/bin/docker-machine &&
  chmod +x /usr/local/bin/docker-machine
```

- 查看是否安装成功

```shell
$ docker-machine version
docker-machine version 0.16.0, build 9371605
```



### 3. 使用

- 列出可用的机器

```shell
# 可以看到目前只有这里默认的 default 虚拟机。
docker-machine ls
```



- 创建机器

```shell
# 创建一个名为test的机器
$ docker-machine create --driver virtualbox test

--driver # 指定用来创建机器的驱动类型，这里是 virtualbox。
```



- 查看机器ip

```shell
$ docker-machine ip test
```

- 停止机器

```shell
$ docker-machine stop test
```

- 启动机器

```shell
$ docker-machine start test
```

- 进入机器

```shell
$ docker-machine ssh test
```



### 4. 参数说明

> - **docker-machine active**：查看当前激活状态的 Docker 主机。
>
> ```shell
> $ docker-machine ls
> 
> NAME      ACTIVE   DRIVER         STATE     URL
> dev       -        virtualbox     Running   tcp://192.168.99.103:2376
> staging   *        digitalocean   Running   tcp://203.0.113.81:2376
> 
> $ echo $DOCKER_HOST
> tcp://203.0.113.81:2376
> 
> $ docker-machine active
> staging
> ```
>
> - **config**：查看当前激活状态 Docker 主机的连接信息。
> - **create**：创建 Docker 主机
> - **env**：显示连接到某个主机需要的环境变量
> - **inspect**： 以 json 格式输出指定Docker的详细信息
> - **ip**： 获取指定 Docker 主机的地址
> - **kill**： 直接杀死指定的 Docker 主机
> - **ls**： 列出所有的管理主机
> - **provision**： 重新配置指定主机
> - **regenerate-certs**： 为某个主机重新生成 TLS 信息
> - **restart**： 重启指定的主机
> - **rm**： 删除某台 Docker 主机，对应的虚拟机也会被删除
> - **ssh**： 通过 SSH 连接到主机上，执行命令
> - **scp**： 在 Docker 主机之间以及 Docker 主机和本地主机之间通过 scp 远程复制数据
> - **mount**： 使用 SSHFS 从计算机装载或卸载目录
> - **start**： 启动一个指定的 Docker 主机，如果对象是个虚拟机，该虚拟机将被启动
> - **status**： 获取指定 Docker 主机的状态(包括：Running、Paused、Saved、Stopped、Stopping、Starting、Error)等
> - **stop**： 停止一个指定的 Docker 主机
> - **upgrade**： 将一个指定主机的 Docker 版本更新为最新
> - **url**： 获取指定 Docker 主机的监听 URL
> - **version**： 显示 Docker Machine 的版本或者主机 Docker 版本
> - **help**： 显示帮助信息





## 七、Docker Swarm 

### 1. 简介

> Docker Swarm 是 Docker 的集群管理工具。它将 Docker 主机池转变为单个虚拟 Docker 主机。 Docker Swarm 提供了标准的 Docker API，所有任何已经与 Docker 守护程序通信的工具都可以使用 Swarm 轻松地扩展到多个主机。
>
> 支持的工具包括但不限于以下各项：
>
> - Dokku
> - Docker Compose
> - Docker Machine
> - Jenkins

> 相关原理



### 2. 使用

> 最好：三主三从

- 初始化节点

```shell
docker swarm init --advertise-addr 私网或公网地址

# 示例
docker swarm init --advertise-addr 192.168.56.105
```

```shell
[root@centos-test ~]# docker swarm init --advertise-addr 192.168.56.105
Swarm initialized: current node (r8qvy772y4zpxw9xanej93tcp) is now a manager.

To add a worker to this swarm, run the following command:

    docker swarm join --token SWMTKN-1-1btn5zjsngnsi5t1h8z0qv0ltu5bqkea3vkid3lx2o11wdfozt-b5l88iqykeg55mk2dasowst6z 192.168.56.105:2377

To add a manager to this swarm, run 'docker swarm join-token manager' and follow the instructions.

```



- 加入节点

```shell
docker swarm  join 


# 获得令牌
docker swarm  join-token manager
docker swarm  join-token worker
```

```shell
[root@centos-test ~]# docker swarm  join-token worker
To add a worker to this swarm, run the following command:
	# 在另一台docker运行下面命令添加进入 作为工作节点
    docker swarm join --token SWMTKN-1-1btn5zjsngnsi5t1h8z0qv0ltu5bqkea3vkid3lx2o11wdfozt-b5l88iqykeg55mk2dasowst6z 192.168.56.105:2377
```

```shell
[root@centos-test ~]# docker swarm  join-token manager
To add a manager to this swarm, run the following command:
	# 在另一台docker运行下面命令添加进入 作为管理节点
    docker swarm join --token SWMTKN-1-1btn5zjsngnsi5t1h8z0qv0ltu5bqkea3vkid3lx2o11wdfozt-5rnaiu0baelcc3jc3rym981dd 192.168.56.105:2377
```

- 查看节点

```shell
docker node ls
```



## 八、Docker Registry

> 搭建**镜像仓库**可以基于Docker官方提供的DockerRegistry来实现。
>
> 官网地址：https://hub.docker.com/_/registry

### 1. 简化版镜像创库

> Docker官方的Docker Registry是一个基础版本的Docker镜像仓库，具备仓库管理的完整功能，但是没有图形化界面。



> 命令中挂载了一个数据卷registry-data到容器内的/var/lib/registry 目录，这是私有镜像库存放数据的目录。
>
> 访问http://YourIp:5000/v2/_catalog 可以查看当前私有镜像服务中包含的镜像

```shell
docker run -d \
    --restart=always \
    --name registry	\
    -p 5000:5000 \
    -v registry-data:/var/lib/registry \
    registry
```



### 2. 图形版镜像仓库

> 使用DockerCompose部署带有图象界面的DockerRegistry

```shell
version: '3.0'
services:
  registry:
    image: registry
    volumes:
      - ./registry-data:/var/lib/registry
  ui:
    image: joxit/docker-registry-ui:static
    ports:
      - 8080:80
    environment:
      - REGISTRY_TITLE=传智教育私有仓库
      - REGISTRY_URL=http://registry:5000
    depends_on:
      - registry
```



### 3. 配置Docker信任地址

```shell
# 打开要修改的文件
vi /etc/docker/daemon.json
# 添加内容：
"insecure-registries":["http://192.168.150.101:8080"]
# 重加载
systemctl daemon-reload
# 重启docker
systemctl restart docker
```



## 九、Dokcer 代码部署

### 1. 上传jar包

> 在任何目录下面，根据Dockerfile放置文件(COPY命令)

![image-20251222153538761](https://minio.opentoolbox.cn/md-images/md/Docker%20%E5%9F%BA%E7%A1%80%E6%95%99%E7%A8%8B/2026_01_05_2bef66.png)



### 2. 编写Dockerfile文件

```dockerfile
# 使用轻量 JRE 镜像
FROM eclipse-temurin:17-jre

# 设置工作目录，容器目录
WORKDIR /app

# 拷贝 jar，将jar包放在容器目录下面
COPY target/*.jar app.jar

# 暴露端口（Spring Boot 默认 8080）
EXPOSE 8080

# 启动命令
ENTRYPOINT ["java","-jar","/app/app.jar"]
```



### 3. 创建镜像

> 在有Dockerfile的目录下创建容器，注意不要少了点
>
> ```bash
> docker build  -t  [imageName镜像名]:[tag标签名] .
> ```

![image-20251222154017118](https://minio.opentoolbox.cn/md-images/md/Docker%20%E5%9F%BA%E7%A1%80%E6%95%99%E7%A8%8B/2026_01_05_14ec4e.png)



### 4. 运行容器

``` shell
docker run -itd --name 容器名 -p 8080:8080 -v /data/study-notes:/app/data/study-notes 镜像名 
```

![image-20260306163613096](C:/Users/Administrator/Documents/md_photo/Docker%20%E5%9F%BA%E7%A1%80%E6%95%99%E7%A8%8B/image-20260306163613096.png)