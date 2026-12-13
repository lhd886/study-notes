# Jenkins 安装配置

## 1. Jenkins 介绍

Jenkins  是一款流行的开源持续集成（Continuous Integration）工具，广泛用于项目开发，具有自动化构建、测试和部署等功能。官网：  http://jenkins-ci.org/。

Jenkins的特征：

- 开源的 Java语言开发持续集成工具，支持持续集成，持续部署。
- *易于安装部署配置*：可通过 yum安装,或下载war包以及通过docker容器等快速实现安装部署，可方便web界面配置管理。
- *消息通知及测试报告*：集成 RSS/E-mail通过RSS发布构建结果或当构建完成时通过e-mail通知，生成JUnit/TestNG测试报告。
- *分布式构建*：支持 Jenkins能够让多台计算机一起构建/测试。
- *文件识别*： Jenkins能够跟踪哪次构建生成哪些jar，哪次构建使用哪个版本的jar等。
- *丰富的插件支持*：支持扩展插件，你可以开发适合自己团队使用的工具，如 git，svn，maven，docker等。





Jenkins安装和持续集成环境配置

![image-20231203165605058](https://minio.opentoolbox.cn/md-images/md/Jenkins%20%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE/2026_05_05_5r65rt.png)

1 ）首先，开发人员每天进行代码提交，提交到Git仓库

2）然后，Jenkins作为持续集成工具，使用Git工具到Git仓库拉取代码到集成服务器，再配合JDK，Maven等软件完成代码编译，代码测试与审查，测试，打包等工作，在这个过程中每一步出错，都重新再执行一次整个流程。

3）最后，Jenkins把生成的jar或war包分发到测试服务器或者生产服务器，测试人员或用户就可以访问应用。





## 2. Jenkins 环境搭建

### 2.1  Jenkins安装配置

1. 采用YUM方式安装

   加入jenkins安装源：

   ```sh
   sudo wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/redhat-stable/jenkins.repo --no-check-certificate
   
   sudo rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io.key
   ```

   执行yum命令安装：

   ```sh
   yum -y install jenkins
   ```

2. 采用RPM安装包方式

   [Jenkins安装包下载地址](https://pkg.jenkins.io/redhat-stable/)

   ```sh
   wget https://pkg.jenkins.io/redhat-stable/jenkins-2.190.1-1.1.noarch.rpm
   ```

   执行安装：

   ```sh
   rpm -ivh jenkins-2.190.1-1.1.noarch.rpm
   ```

3. 配置：

   修改配置文件：

   ```sh
   vi /etc/sysconfig/jenkins
   ```

   修改内容：

   ```sh
   # 修改为对应的目标用户， 这里使用的是root
   $JENKINS_USER="root"
   # 服务监听端口
   JENKINS_PORT="16060"
   ```

   目录权限：

   ```sh
   chown -R root:root /var/lib/jenkins
   chown -R root:root /var/cache/jenkins
   chown -R root:root /var/log/jenkins
   ```

   重启：

   ```sh
   systemctl restart jenkins
   ```

   如果启动失败， 出现错误信息：

   ```sh
   Starting Jenkins bash: /usr/bin/java: No such file or directory
   ```

   创建JAVA环境的软链接：

   ```sh
   ln -s /usr/local/jdk/bin/java /usr/bin/java
   ```

4. 管理后台初始化设置

   http://192.168.200.100:16060/

   需要输入管理密码， 在以下位置查看：

   ```sh
   cat /var/lib/jenkins/secrets/initialAdminPassword
   ```

   ![image-20231203165715881](https://minio.opentoolbox.cn/md-images/md/Jenkins%20%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE/2026_05_05_5bd7bw.png)

   按默认设置，把建议的插件都安装上

   ![image-20231203165804636](https://minio.opentoolbox.cn/md-images/md/Jenkins%20%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE/2026_05_05_komgho.png)

   这一步等待时间较长， 安装完成之后， 创建管理员用户：

   ![image-20231203165822528](https://minio.opentoolbox.cn/md-images/md/Jenkins%20%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE/2026_05_05_gegvgn.png)



配置访问地址：

![image-20231203165845456](https://minio.opentoolbox.cn/md-images/md/Jenkins%20%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE/2026_05_05_qey0x2.png)



配置完成之后， 会进行重启， 之后可以看到管理后台：

![image-20231203165859490](https://minio.opentoolbox.cn/md-images/md/Jenkins%20%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE/2026_05_05_2phewa.png)



### 2.2  Jenkins插件安装

在实现持续集成之前， 需要确保以下插件安装成功。

- Maven Integration plugin： Maven 集成管理插件。
- Docker plugin： Docker集成插件。
- GitLab Plugin： GitLab集成插件。
- Publish Over SSH：远程文件发布插件。
- SSH: 远程脚本执行插件。

安装方法：

1. 进入【系统管理】-【插件管理】

2. 点击标签页的【可选插件】

   在过滤框中搜索插件名称

   ![image-20231203165953503](https://minio.opentoolbox.cn/md-images/md/Jenkins%20%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE/2026_05_05_v45ibm.png)

3. 勾选插件， 点击直接安装即可。


>注意，如果没有安装按钮，需要更改配置
>
>在安装插件的高级配置中，修改升级站点的连接为：http://updates.jenkins.io/update-center.json   保存
>
>![image-20231203170049541](https://minio.opentoolbox.cn/md-images/md/Jenkins%20%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE/2026_05_05_uoachj.png)
>
>



### 2.3  Git安装配置

1. yum 安装方式

   ```sh
   yum -y install git
   ```

2. 采用源码包方式安装

   - 安装依赖包

     ```sh
     yum -y install curl-devel expat-devel gettext-devel openssl-devel zlib-devel
     yum -y install gcc perl-ExtUtils-MakeMaker
     ```

   - 如果之前有安装旧版本， 先做卸载， 没有安装则忽略

     ```sh
     yum remove git
     ```

   - 下载源码包

     ```sh
     cd /usr/local
     wget https://mirrors.edge.kernel.org/pub/software/scm/git/git-1.8.3.1.tar.gz
     tar -xvf git-1.8.3.1.tar.gz
     ```

     也可以安装其他版本， 地址：https://mirrors.edge.kernel.org/pub/software/scm/git/

   - 编译安装

     ```sh
     cd git-1.8.3.1
     make prefix=/usr/local/git all
     make prefix=/usr/local/git install
     echo "export PATH=$PATH:/usr/local/git/bin" >> /etc/bashrc
     source /etc/bashrc
     ```

3. 检查git版本

   ```sh
   [root@localhost jenkins]# git version
   git version 1.8.3.1
   ```



### 2.4  Maven安装配置

1. 下载安装包

   下载地址： https://maven.apache.org/download.cgi

2. 解压安装包

   ```sh
   cd /usr/local
   unzip -o apache-maven-3.6.1.zip 
   ```

   上传本地仓库并解压

   ![image-20231203170125436](https://minio.opentoolbox.cn/md-images/md/Jenkins%20%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE/2026_05_05_eof5dz.png)

3. 配置

   环境变量配置

   ```sh
   vi /etc/profile
   ```

   增加：

   ```sh
   export MAVEN_HOME=/usr/local/maven/apache-maven-3.6.1
   export PATH=$PATH:$MAVEN_HOME/bin
   ```

   如果权限不够，则需要增加当前目录的权限

   ```shell
   chmod 777 /usr/local/maven/apache-maven-3.6.1/bin/mvn
   ```

   

   修改镜像仓库配置：

   ```sh
   vi /usr/local/maven/apache-maven-3.6.1/conf/settings.xml
   ```

   需要把本机的仓库打包上传到服务器上（不上传会自动下载）

   然后指定上传后的仓库配置

   ![image-20231203170137506](https://minio.opentoolbox.cn/md-images/md/Jenkins%20%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE/2026_05_05_jdkp45.png)



### 2.5  Docker安装配置

1. 更新软件包版本

   ```sh
   yum -y update
   ```

2. 卸载旧版本

   ```sh
   yum -y remove docker  docker-common docker-selinux docker-engine
   ```

3. 安装软件依赖包

   ```sh
   yum install -y yum-utils device-mapper-persistent-data lvm2
   ```

4. 设置yum源为阿里云

   ```sh
   sudo yum-config-manager --add-repo http://mirrors.aliyun.com/docker-ce/linux/centos/docker-ce.repo
   ```

5. 安装后查看docker版本

   ```sh
   docker -v
   ```

6. 启动

   设置开机启动：

   ```sh
   systemctl enable docker
   ```

   启动docker

   ```sh
   systemctl start docker
   ```





## 3. Jenkins 工具配置

1. 进入【系统管理】--> 【全局工具配置】

   ![image-20231203170946032](https://minio.opentoolbox.cn/md-images/md/Jenkins%20%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE/2026_05_05_v4v1im.png)

2. MAVEN配置全局设置

   ![image-20231203170954543](https://minio.opentoolbox.cn/md-images/md/Jenkins%20%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE/2026_05_05_5y3x1v.png)

3. 指定JDK配置

   ![image-20231203171002574](https://minio.opentoolbox.cn/md-images/md/Jenkins%20%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE/2026_05_05_4uj58l.png)

4. 指定MAVEN 目录

   ![image-20231203171012766](https://minio.opentoolbox.cn/md-images/md/Jenkins%20%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE/2026_05_05_44wxyg.png)

5. 指定DOCKER目录

   > 如果不清楚docker的安装的目录，可以使用`whereis docker` 命令查看docker的安装的目录

   ![image-20231203171024246](https://minio.opentoolbox.cn/md-images/md/Jenkins%20%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE/2026_05_05_b4t5vv.png)

## 4. Jenkins 触发器配置

### 4.1 URL触发远程构建

触发远程构建，修改jenkins的配置，如下

![image-20231203180154878](https://minio.opentoolbox.cn/md-images/md/Jenkins%20%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE/2026_05_05_m46xko.png)

> 触发构建url： http://192.168.200.100:16060/job/leadnews-admin/build?token=88888888





### 4.2 其他工程构建后触发

配置需要触发的工程

![image-20231203180256554](https://minio.opentoolbox.cn/md-images/md/Jenkins%20%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE/2026_05_05_y2iggi.png)





### 4.3 定时构建

定时构建（ Build periodically）

> 定时字符串从左往右分别为： 分 时 日 月 周

![image-20231203180354001](https://minio.opentoolbox.cn/md-images/md/Jenkins%20%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE/2026_05_05_xs6sez.png)



**定时构建-定时表达式**

定时字符串从左往右分别为： 分 时 日 月 周

| 组成部分 | 含义        | 取值范围                   |
| -------- | ----------- | -------------------------- |
| 第一部分 | minute (分) | 0~59                       |
| 第二部分 | hour(小时)  | 0~23                       |
| 第三部分 | day(天)     | 1~31                       |
| 第四部分 | month(月)   | 1~12                       |
| 第五部分 | week(周)    | 0~7，0 和 7 都是表示星期天 |

- 符号H 表示一个随机数

- 符号*  取值范围的任意值



*相关示例*

- 每30分钟构建一次：H/30 * * * * 10:02 10:32

- 每2个小时构建一次: H H/2 * * *

- 每天的8点，12点，22点，一天构建3次： (多个时间点中间用逗号隔开) 0 8,12,22 * * *

- 每天中午12点定时构建一次 H 12 * * *

- 每天下午18点定时构建一次 H 18 * * *



### 4.4  轮询

> 轮询 SCM（Poll SCM）：是指定时扫描本地代码仓库的代码是否有变更，如果代码有变更就触发项目构建。
>
> Jenkins会定时扫描本地整个项目的代码，增大系统的开销，不建议使用。

![image-20231203180533854](https://minio.opentoolbox.cn/md-images/md/Jenkins%20%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE/2026_05_05_onyd83.png)



## 5. Jenkins 项目部署

### 5.1 部署流程

![image-20231203181506875](https://minio.opentoolbox.cn/md-images/md/Jenkins%20%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE/2026_05_05_esubjb.png)



> 1、将代码 使用Git托管
>
> 2、在jenkins创建任务，从Git拉取代码。
>
> 3、拉取代码后进行自动构建：测试、打包、部署。
>
> 首先将代码打成镜像包上传到docker私服。
>
> 自动创建容器、启动容器。
>
> 4、当有代码push到git实现自动构建。



### 5.2 服务集成Docker配置

目标：部署的每一个微服务都是先创建docker镜像后创建对应容器启动

方式一：本地微服务打包以后上传到服务器，编写Dockerfile文件完成。

方式二：使用dockerfile-maven-plugin插件，可以直接把微服务创建为镜像使用（更省事）



**服务集成Docker配置**

![image-20231203181712041](https://minio.opentoolbox.cn/md-images/md/Jenkins%20%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE/2026_05_05_wemrts.png)

将需要打包的微服务都引入下面的依赖

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">

    <!--今天的配置-->
    <build>
        <finalName>heima-leadnews-user</finalName>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
                <executions>
                    <execution>
                        <goals>
                            <goal>repackage</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.7.0</version>
                <configuration>
                    <source>${java.version}</source>
                    <target>${java.version}</target>
                </configuration>
            </plugin>
            <plugin>
                <groupId>com.spotify</groupId>
                <artifactId>dockerfile-maven-plugin</artifactId>
                <version>1.3.6</version>
                <configuration>
                    <repository>${docker.image}/${project.artifactId}</repository>
                    <buildArgs>
                        <JAR_FILE>target/${project.build.finalName}.jar</JAR_FILE>
                    </buildArgs>
                </configuration>
            </plugin>
        </plugins>
    </build>

</project>
```





**服务集成Dockerfile文件**

```dockerfile
# 设置JAVA版本
FROM java:8
# 指定存储卷, 任何向/tmp写入的信息都不会记录到容器存储层
VOLUME /tmp
# 拷贝运行JAR包
ARG JAR_FILE
COPY ${JAR_FILE} app.jar
# 设置JVM运行参数， 这里限定下内存大小，减少开销
ENV JAVA_OPTS="\
-server \
-Xms256m \
-Xmx512m \
-XX:MetaspaceSize=256m \
-XX:MaxMetaspaceSize=512m"
#空参数，方便创建容器时传参
ENV PARAMS=""
# 入口点， 执行JAVA运行命令
ENTRYPOINT ["sh","-c","java -jar $JAVA_OPTS /app.jar $PARAMS"]
```



### 5.3 基础依赖打包配置

在微服务运行之前需要在本地仓库中先去install所依赖的jar包，所以第一步应该是从git中拉取代码，并且把基础的依赖部分安装到仓库中



1、父工程heima-leadnews

![image-20231203182015966](https://minio.opentoolbox.cn/md-images/md/Jenkins%20%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE/2026_05_05_u1g1qo.png)



2、 找到自己指定的git仓库，设置用户名和密码

![image-20231203182036080](https://minio.opentoolbox.cn/md-images/md/Jenkins%20%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE/2026_05_05_r1v4xq.png)



3、把基础依赖信息安装到服务器上的本地仓库

![image-20231203182053424](https://minio.opentoolbox.cn/md-images/md/Jenkins%20%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE/2026_05_05_85zwjw.png)



4、执行

执行日志，部分截图，下面是从git中拉取代码

![image-20231203182111818](https://minio.opentoolbox.cn/md-images/md/Jenkins%20%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE/2026_05_05_7hsp8i.png)

执行日志，部分截图，编译打包

![image-20231203182121948](https://minio.opentoolbox.cn/md-images/md/Jenkins%20%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE/2026_05_05_nrwh60.png)

执行日志，部分截图，执行成功

![image-20231203182133043](https://minio.opentoolbox.cn/md-images/md/Jenkins%20%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE/2026_05_05_2ik1sz.png)



### 5.4 微服务打包配置

所有微服务打包的方式类似，以heima-leadnews-user微服务为例



1、**新建任务**

![image-20231203182220107](https://minio.opentoolbox.cn/md-images/md/Jenkins%20%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE/2026_05_05_gmq9ce.png)



2、**找到自己指定的git仓库，设置用户名和密码**

![image-20231203182235858](https://minio.opentoolbox.cn/md-images/md/Jenkins%20%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE/2026_05_05_60dnzc.png)



3、**执行maven命令**

![image-20231203182250176](https://minio.opentoolbox.cn/md-images/md/Jenkins%20%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE/2026_05_05_bmiofy.png)

![image-20231203182258081](https://minio.opentoolbox.cn/md-images/md/Jenkins%20%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE/2026_05_05_h0qii3.png)

```sh
clean install -Dmaven.test.skip=true  dockerfile:build -f heima-leadnews/heima-leadnews-service/heima-leadnews-user/pom.xml
```

>  注意：根据自己的实际代码路径配置
>
> -Dmaven.test.skip=true  跳过测试
>
> dockerfile:build 启动dockerfile插件构建容器
>
> -f heima-leadnews-user/pom.xml 指定需要构建的文件（必须是pom）



4、**并执行shell脚本**

![image-20231203182434693](https://minio.opentoolbox.cn/md-images/md/Jenkins%20%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE/2026_05_05_zrtj5o.png)

![image-20231203182439994](https://minio.opentoolbox.cn/md-images/md/Jenkins%20%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE/2026_05_05_15lvy6.png)

```java
if [ -n  "$(docker ps -a -f  name=$JOB_NAME  --format '{{.ID}}' )" ]
 then
 #删除之前的容器
 docker rm -f $(docker ps -a -f  name=$JOB_NAME  --format '{{.ID}}' )
fi
 # 清理镜像
docker image prune -f 
 # 启动docker服务
docker run -d --net=host -e PARAMS="--spring.profiles.active=prod"  --name $JOB_NAME docker_storage/$JOB_NAME
```





5、**执行日志**

拉取代码

![image-20231203182528088](https://minio.opentoolbox.cn/md-images/md/Jenkins%20%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE/2026_05_05_8yqhac.png)

编译打包

![image-20231203182540857](https://minio.opentoolbox.cn/md-images/md/Jenkins%20%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE/2026_05_05_czk4zc.png)

构建镜像

![image-20231203182549388](https://minio.opentoolbox.cn/md-images/md/Jenkins%20%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE/2026_05_05_7u04xo.png)

清理容器，创建新的容器

![image-20231203182559217](https://minio.opentoolbox.cn/md-images/md/Jenkins%20%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE/2026_05_05_4e86eu.png)





### 5.5 部署服务到远程服务器上

目标：使用jenkins（192.168.200.100）把微服务打包部署到192.168.200.130服务器上

![image-20231203182707506](https://minio.opentoolbox.cn/md-images/md/Jenkins%20%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE/2026_05_05_2iqgh5.png)



#### 5.5.1 安装配置私有仓库

对于持续集成环境的配置，Jenkins会发布大量的微服务， 要与多台机器进行交互， 可以采用docker镜像的保存与导出功能结合SSH实现， 但这样交互繁琐，稳定性差， 而且不便管理， 这里我们通过搭建Docker的私有仓库来实现， 这个有点类似GIT仓库， 集中统一管理资源， 由客户端拉取或更新。



1. 下载最新Registry镜像

   ```sh
   docker pull registry:latest
   ```

2. 启动Registry镜像服务

   ```sh
   docker run -d -p 5000:5000 --name registry -v /usr/local/docker/registry:/var/lib/registry registry:latest
   ```

   映射5000端口； -v是将Registry内的镜像数据卷与本地文件关联， 便于管理和维护Registry内的数据。

3. 查看仓库资源

   访问地址：http://192.168.200.100:5000/v2/_catalog

   启动正常， 可以看到返回：

   ```json
   {"repositories":[]}
   ```

   目前并没有上传镜像， 显示空数据。

   如果上传成功， 可以看到数据:

![image-20231203183402759](https://minio.opentoolbox.cn/md-images/md/Jenkins%20%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE/2026_05_05_8t8hd7.png)

4. 配置Docker客户端

正常生产环境中使用， 要配置HTTPS服务， 确保安全，内部开发或测试集成的局域网环境，可以采用简便的方式， 不做安全控制。

先确保持续集成环境的机器已安装好Docker客户端， 然后做以下修改：

```sh
vi /lib/systemd/system/docker.service
```

修改内容：

```sh
ExecStart=/usr/bin/dockerd --insecure-registry 192.168.200.100:5000
```

指向安装Registry的服务IP与端口。

重启生效：

```sh
systemctl daemon-reolad
systemctl restart docker.service
```





#### 5.5.2 jenkins中安装插件

![image-20231203183505922](https://minio.opentoolbox.cn/md-images/md/Jenkins%20%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE/2026_05_05_h3kv0e.png)



#### 5.5.3 jenkins系统配置远程服务器链接

位置：Manage Jenkins-->Configure System

![image-20231203183531698](https://minio.opentoolbox.cn/md-images/md/Jenkins%20%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE/2026_05_05_ctlwhx.png)



需要添加凭证

位置：Manage Jenkins-->Manage CreDentials

![image-20231203183546765](https://minio.opentoolbox.cn/md-images/md/Jenkins%20%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE/2026_05_05_sroeeo.png)





添加链接到130服务器的用户名和密码

![image-20231203183559953](https://minio.opentoolbox.cn/md-images/md/Jenkins%20%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE/2026_05_05_jhkzbx.png)

![image-20231203183605818](https://minio.opentoolbox.cn/md-images/md/Jenkins%20%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE/2026_05_05_dyyy1k.png)

![image-20231203183611106](https://minio.opentoolbox.cn/md-images/md/Jenkins%20%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE/2026_05_05_n49kvf.png)



#### 5.5.4 jenkins项目创建与其他微服务相同

创建项目参考之前创建过的用户微服务



#### 5.5.5 设置参数

![image-20231203183833838](https://minio.opentoolbox.cn/md-images/md/Jenkins%20%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE/2026_05_05_tgb2rw.png)





#### 5.5.6 构建执行Execute shell

![image-20231203183850634](https://minio.opentoolbox.cn/md-images/md/Jenkins%20%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE/2026_05_05_ll0ov4.png)

maven命令

```java
clean install -Dmaven.test.skip=true dockerfile:build -f heima-leadnews/heima-leadnews-service/heima-leadnews-article/pom.xml
```

shell脚本

```shell
image_tag=$docker_registry/docker_storage/$JOB_NAME
echo '================docker镜像清理================'
if [ -n  "$(docker ps -a -f  name=$JOB_NAME  --format '{{.ID}}' )" ]
 then
 #删除之前的容器
 docker rm -f $(docker ps -a -f  name=$JOB_NAME  --format '{{.ID}}' )
fi
 # 清理镜像
docker image prune -f 

# 创建TAG
docker tag docker_storage/$JOB_NAME $image_tag
echo '================docker镜像推送================'
# 推送镜像
docker push $image_tag
# 删除TAG
docker rmi $image_tag
echo '================docker tag 清理 ================'
```



#### 5.5.7 在远程服务器上执行脚本

![image-20231203183931907](https://minio.opentoolbox.cn/md-images/md/Jenkins%20%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE/2026_05_05_5vi884.png)

远程服务器执行的shell脚本

```shell
echo '================拉取最新镜像================'
docker pull $docker_registry/docker_storage/$JOB_NAME

echo '================删除清理容器镜像================'
if [ -n  "$(docker ps -a -f  name=$JOB_NAME  --format '{{.ID}}' )" ]
 then
 #删除之前的容器
 docker rm -f $(docker ps -a -f  name=$JOB_NAME  --format '{{.ID}}' )
fi
 # 清理镜像
docker image prune -f 

echo '===============启动容器================'
docker run -d   --net=host -e PARAMS="--spring.profiles.active=prod" --name $JOB_NAME $docker_registry/docker_storage/$JOB_NAME
```



#### 5.5.8 查看信息

镜像

![image-20231203184105365](https://minio.opentoolbox.cn/md-images/md/Jenkins%20%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE/2026_05_05_5xcj51.png)

容器

![image-20231203203755180](https://minio.opentoolbox.cn/md-images/md/Jenkins%20%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE/2026_05_05_6h8fl4.png)