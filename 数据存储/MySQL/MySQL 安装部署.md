# MySQL 安装部署

## 一、Linux 单机安装

### 1. 下载安装包

> Linux的版本为 CentOS7
>
> 安装地址：https://downloads.mysql.com/archives/community/
>
> 将下载的包上传到linux

![image-20230825203205003](https://minio.opentoolbox.cn/md-images/md/MySQL%20%E5%AE%89%E8%A3%85%E9%83%A8%E7%BD%B2/2026_05_05_q9bmyd.png)

### 2.  linux安装

- 创建目录

```shell
# 创建目录
mkdir mysql
# 解压文件到mysql
tar -xvf mysql-8.0.33-1.el7.x86_64.rpm-bundle.tar -C mysql
```

- 安装mysql的安装包

```shell
# 进入创建的目录
cd mysql

rpm -ivh mysql-community-common-8.0.33-1.el7.x86_64.rpm 

rpm -ivh mysql-community-client-plugins-8.0.33-1.el7.x86_64.rpm 

rpm -ivh mysql-community-libs-8.0.33-1.el7.x86_64.rpm 

rpm -ivh mysql-community-libs-compat-8.0.33-1.el7.x86_64.rpm

yum install openssl-devel

rpm -ivh  mysql-community-devel-8.0.33-1.el7.x86_64.rpm

rpm -ivh mysql-community-client-8.0.33-1.el7.x86_64.rpm

rpm -ivh mysql-community-icu-data-files-8.0.33-1.el7.x86_64.rpm

rpm -ivh  mysql-community-server-8.0.33-1.el7.x86_64.rpm

```



### 3. 启动MySQL服务

```shell
# 启动服务
systemctl start mysqld
# 重启服务
systemctl restart mysqld
# 停止服务
systemctl stop mysqld
# 服务状态
systemctl status mysqld
```



### 4. 用户命令操作

#### （1）登录mysql

```shell
mysql -u root -p
```

#### （2）查询自动生成的root用户密码

```shell
# 查询密码
grep 'temporary password' /var/log/mysqld.log
```

```shell
# 登录mysql 后面可直接写密码
mysql -u root -p 123456
```

#### （3）修改root用户密码

> 设置的密码太简单，密码复杂度不够时会报错：
>
> ```shell
> # 降低密码的校验规则之后，再次执行上述修改密码的指令
> set global validate_password.policy = 0;
> set global validate_password.length = 4;
> set global validate_password.check_user_name="OFF";
> ```

```shell
# 修改root用户的密码为123456
ALTER  USER  'root'@'localhost'  IDENTIFIED BY 'ROOTroot123@';
ALTER  USER  'root'@'localhost'  IDENTIFIED BY 'root';
```

#### （4）创建用户

```shell
# 创建root用户
create user 'root'@'%' IDENTIFIED WITH mysql_native_password BY '1234';
```

#### （5）分配权限

```shell
grant all on *.* to 'root'@'%';
```



### 5. 设置远程连接

> 方式一：**改表法**，直接修改数据库

```sql
-- 进入mysql这个数据库
use mysql;

-- 更改
update user set host='%' where user='root';
```



> 方式二：**授权法**，通过GRANT命令可以授予主机远程访问权限

- 给 root 用户授予远程连接权限

```sql
-- 赋予任何主机访问权限：
GRANT ALL PRIVILEGES ON *.* TO 'root'@'%' IDENTIFIED BY 'password' WITH GRANT OPTION;

-- 允许指定主机(IP地址)访问权限：
GRANT ALL PRIVILEGES ON *.* TO 'myuser'@'192.168.1.3' IDENTIFIED BY 'root' WITH GRANT OPTION;

-- 通过GRANT命令赋权后,需要通过FLUSH PRIVILEGES刷新权限表使修改生效：
FLUSH PRIVILEGES;
```



- **查看MySQL远程访问权限配置**

```sql
SELECT user, host FROM mysql.user;
SELECT user, host FROM mysql.user WHERE user = 'your_username' AND host != 'localhost';
```



### 5. 卸载MySQL

```shell
# 1. 查询MySQL的安装文件
rpm -qa | grep -i mysql
```

```shell
# 2. 卸载上述查询出来的所有的MySQL安装包
rpm -e mysql-community-client-plugins-8.0.33-1.el7.x86_64 --nodeps

rpm -e mysql-community-server-8.0.33-1.el7.x86_64 --nodeps

rpm -e mysql-community-common-8.0.33-1.el7.x86_64 --nodeps

rpm -e mysql-community-libs-8.0.33-1.el7.x86_64 --nodeps

rpm -e mysql-community-client-8.0.33-1.el7.x86_64 --nodeps

rpm -e mysql-community-libs-compat-8.0.33-1.el7.x86_64 --nodeps

rpm -e mysql-community-icu-data-files-8.0.33-1.el7.x86_64 --nodeps

rpm -e mysql-community-devel-8.0.33-1.el7.x86_64 --nodeps

rpm -e mysql-community-debuginfo-8.0.33-1.el7.x86_64 --nodeps
```

```shell
# 3. 删除MySQL的数据存放目录
rm -rf /var/lib/mysql/
```

```shell
# 4. 删除MySQL的配置文件备份
rm -rf /etc/my.cnf.rpmsave
```



## 二、docker 安装mysql

### 1. 安装5.7版本

- 拉取镜像

```shell
docker pull mysql:5.7
```

- 创建容器

```shell
docker run -p 3306:3306 --name mysql57 \
-v /opt/mysql/conf:/etc/mysql/conf.d \
-v /opt/mysql/logs:/var/log/mysql \
-v /opt/mysql/data:/var/lib/mysql \
-e MYSQL_ROOT_PASSWORD=root \
-d mysql:5.7
```

- 进入容器终端

```shell
docker exec -it mysql8 bash
```

- 容器中连接mysql服务器

> 系统将提示你输入密码，输入之前设置的密码即可。

```shell
mysql -uroot -p
```



### 2. 安装8.x版本

- 拉取镜像

```shell
docker pull mysql:8.0
```

- 创建容器

> 容器名为mysql8

```shell
docker run --name mysql8 \
-v /opt/mysql/conf:/etc/mysql/conf.d \
-v /opt/mysql/logs:/var/log/mysql \
-v /opt/mysql/data:/var/lib/mysql \
-e MYSQL_ROOT_PASSWORD='123456' \
-d mysql:8.0
```

- 进入容器终端

```shell
docker exec -it mysql8 bash
```

- 容器中连接mysql服务器

> 系统将提示你输入密码，输入之前设置的密码即可。

```shell
mysql -uroot -p
```

