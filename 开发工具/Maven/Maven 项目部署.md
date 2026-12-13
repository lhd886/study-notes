# Maven 项目部署



## 一、人工部署

### 1. 项目打包



#### 1.1 在父工程聚合各模块

```xml
<modules>
    <module>../xuecheng-plus-base</module>
    <module>../xuecheng-plus-checkcode</module>
    <module>../xuecheng-plus-gateway</module>
    <module>../xuecheng-plus-auth</module>
    <module>../xuecheng-plus-content</module>
    <module>../xuecheng-plus-learning</module>
    <module>../xuecheng-plus-media</module>
    <module>../xuecheng-plus-orders</module>
    <module>../xuecheng-plus-message-sdk</module>
    <module>../xuecheng-plus-search</module>
    <module>../xuecheng-plus-system</module>
</modules>
```



#### 1.2 配置打包插件

> 使用springboot打包插件进行打包，在需要打可执行包的工程中配置spring-boot-maven-plugin插件否则报 “jar中没有主清单属性” 。

```xml
<build>
    <finalName>${project.artifactId}-${project.version}</finalName>
    <plugins>
        <plugin>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>
            <version>${spring-boot.version}</version>
            <executions>
                <execution>
                    <goals>
                        <goal>repackage</goal>
                    </goals>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>

```

>  配置了springboot打包插件即可在maven窗口显示如下：

![image-20231203162506181](https://minio.opentoolbox.cn/md-images/md/Maven%20%E9%A1%B9%E7%9B%AE%E9%83%A8%E7%BD%B2/2026_05_05_c6yqrg.png)

> 功能说明：
>
> `build-info`：生成项目的构建信息文件 build-info.properties
>
> `repackage`：这个是默认 goal，在 mvn package 执行之后，这个命令再次打包生成可执行的 jar，同时将 mvn package 生成的 jar 重命名为 *.origin
>
> `run`：这个可以用来运行 Spring Boot 应用
>
> `start`：这个在 mvn integration-test 阶段，进行 Spring Boot 应用生命周期的管理
>
> `stop`：这个在 mvn integration-test 阶段，进行 Spring Boot 应用生命周期的管理



#### 1.3 打包测试

生成的jar包在target目录下，进入target目录运行以下的命令行进行验证

```sh
java -Dfile.encoding=utf-8  -jar xuecheng-plus-checkcode-0.0.1-SNAPSHOT.jar
```

![image-20231203162830713](https://minio.opentoolbox.cn/md-images/md/Maven%20%E9%A1%B9%E7%9B%AE%E9%83%A8%E7%BD%B2/2026_05_05_4w1nw7.png)





### 2. 部署到 Linux

#### 2.1 编写Dockerfile文件

```dockerfile
FROM java:8u20
MAINTAINER docker_maven docker_maven@email.com
WORKDIR /ROOT
ADD xuecheng-plus-checkcode-0.0.1-SNAPSHOT.jar xuecheng-plus-checkcode.jar
CMD ["java", "-version"]
ENTRYPOINT ["java", "-Dfile.encoding=utf-8","-jar", "xuecheng-plus-checkcode.jar"]
EXPOSE 63075
```



#### 2.2 创建镜像

- 镜像命令: 注意有点符号

```
docker build -t checkcode:1.0 .
```

创建成功可以查询到镜像

![image-20231203163229968](https://minio.opentoolbox.cn/md-images/md/Maven%20%E9%A1%B9%E7%9B%AE%E9%83%A8%E7%BD%B2/2026_05_05_71a4ro.png)



#### 2.3 创建容器

- 创建容器命令

```sh
docker run --name xuecheng-plus-checkcode -p 63075:63075 -idt checkcode:1.0
```



- 测试

```
### 申请验证码
POST 192.168.101.65:63075/checkcode/pic
```





## 二、自动部署

### 1.  引入插件依赖

```xml
<dependency>
    <groupId>com.spotify</groupId>
    <artifactId>docker-maven-plugin</artifactId>
    <version>1.2.2</version>
</dependency>
```

修改pom.xml文件，在需要打包的服务中引入

```xml
<build>
    <finalName>${project.artifactId}-${project.version}</finalName>
    <plugins>
        <plugin>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>
            <version>${spring-boot.version}</version>
            <executions>
                <execution>
                    <goals>
                        <goal>repackage</goal>
                    </goals>
                </execution>
            </executions>
        </plugin>
        <plugin>
            <groupId>com.spotify</groupId>
            <artifactId>docker-maven-plugin</artifactId>
            <version>1.2.2</version>
            <configuration>
                <!--修改imageName节点的内容，改为私有仓库地址和端口，再加上镜像id和 TAG,我们要直接传到私服-->
                <!--配置最后生成的镜像名，docker images里的，我们这边取项目名:版本-->
                <!--<imageName>${project.artifactId}:${project.version}</imageName>-->
                <imageName>192.168.101.65:5000/${project.artifactId}:${project.version}</imageName>
                <!--也可以通过以下方式定义image的tag信息。 -->
                <!-- <imageTags>
                     <imageTag>${project.version}</imageTag>
                     &lt;!&ndash;build 时强制覆盖 tag，配合 imageTags 使用&ndash;&gt;
                     <forceTags>true</forceTags>
                     &lt;!&ndash;build 完成后，push 指定 tag 的镜像，配合 imageTags 使用&ndash;&gt;
                     <pushImageTag>true</pushImageTag>
                 </imageTags>-->
                <baseImage>java:8u20</baseImage>
                <maintainer>docker_maven docker_maven@email.com</maintainer>
                <workdir>/root</workdir>
                <cmd>["java", "-version"]</cmd>
                <!--来指明Dockerfile文件的所在目录，如果配置了dockerDirectory则忽略baseImage，maintainer等配置-->
                <!--<dockerDirectory>./</dockerDirectory>-->
                <!--2375是docker的远程端口，插件生成镜像时连接docker，这里需要指定docker远程端口-->
                <dockerHost>http://192.168.101.65:2375</dockerHost>
                <!--入口点，project.build.finalName就是project标签下的build标签下 的filename标签内容，testDocker-->
                <!--相当于启动容器后，会自动执行java -jar ...-->
                <entryPoint>["java", "-Dfile.encoding=utf-8","-jar", "/root/${project.build.finalName}.jar"]</entryPoint>
                <!--是否推送到docker私有仓库，旧版本插件要配置maven的settings文件。 -->
                <pushImage>true</pushImage>
                <registryUrl>192.168.101.65:5000</registryUrl>  <!-- 这里是复制 jar 包到 docker 容器指定目录配置 -->
                <resources>
                    <resource>
                        <targetPath>/root</targetPath>
                        <directory>${project.build.directory}</directory>
                        <!--把哪个文件上传到docker，相当于Dockerfile里的add app.jar /-->
                        <include>${project.build.finalName}.jar</include>
                    </resource>
                </resources>
            </configuration>
        </plugin>
    </plugins>
</build>
```



### 2. 自动构建



- 配置源码管理

![image-20231203175507762](https://minio.opentoolbox.cn/md-images/md/Maven%20%E9%A1%B9%E7%9B%AE%E9%83%A8%E7%BD%B2/2026_05_05_3btkk7.png)



- 开始构建

![image-20231203175525473](https://minio.opentoolbox.cn/md-images/md/Maven%20%E9%A1%B9%E7%9B%AE%E9%83%A8%E7%BD%B2/2026_05_05_j3h4an.png)



- 通过控制台输出日志观察构建情况 

![image-20231203175539845](https://minio.opentoolbox.cn/md-images/md/Maven%20%E9%A1%B9%E7%9B%AE%E9%83%A8%E7%BD%B2/2026_05_05_igvvun.png)

> 如果控制台有报错，根据错误信息进行调试。

- 部署成功后，进入服务器查看docker容器是否启动成功

![image-20231203175608613](https://minio.opentoolbox.cn/md-images/md/Maven%20%E9%A1%B9%E7%9B%AE%E9%83%A8%E7%BD%B2/2026_05_05_u2ul7k.png)



### 3. 配置触发器

当向gogs提交代码时进行自动构建

![image-20231203175945948](https://minio.opentoolbox.cn/md-images/md/Maven%20%E9%A1%B9%E7%9B%AE%E9%83%A8%E7%BD%B2/2026_05_05_4vw5yd.png)

在gogs配置钩子

![image-20231203175954452](https://minio.opentoolbox.cn/md-images/md/Maven%20%E9%A1%B9%E7%9B%AE%E9%83%A8%E7%BD%B2/2026_05_05_fwqp3z.png)

推送地址设置jenkins的接口：

http://192.168.101.65:8888/gogs-webhook/?job=jenkins_02

配置好可以测试一下：