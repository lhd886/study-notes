# WSL 应用

官网：[适用于 Linux 的 Windows 子系统文档 | Microsoft Learn](https://learn.microsoft.com/zh-cn/windows/wsl/)



## 1. 安装wsl

> 安装wsl命令 操作命令

```shell
wsl --install
```



> 查看可用发行版列表

```shell
wsl --list --online

```

```shell
PS D:\Desktop> wsl --list --online
以下是可安装的有效分发的列表。
请使用“wsl --install -d <分发>”安装。

NAME                                   FRIENDLY NAME
Ubuntu                                 Ubuntu
Debian                                 Debian GNU/Linux
kali-linux                             Kali Linux Rolling
Ubuntu-18.04                           Ubuntu 18.04 LTS
Ubuntu-20.04                           Ubuntu 20.04 LTS
Ubuntu-22.04                           Ubuntu 22.04 LTS
OracleLinux_7_9                        Oracle Linux 7.9
OracleLinux_8_7                        Oracle Linux 8.7
OracleLinux_9_1                        Oracle Linux 9.1
SUSE-Linux-Enterprise-Server-15-SP4    SUSE Linux Enterprise Server 15 SP4
openSUSE-Leap-15.4                     openSUSE Leap 15.4
openSUSE-Tumbleweed                    openSUSE Tumbleweed
```



> 安装发行版

```shell
wsl --install -d <DistroName>
```



## 2. 基本命令

### （1）版本查看

```shell
# 列出已安装的 Linux 发行版
wsl --list --verbose

# 设置默认 WSL 版本
wsl --set-default-version <Version>
wsl --set-default-version 2

# 设置默认 Linux 发行版
wsl --set-default <Distribution Name>

# 更新 WSL
wsl --update

# 检查 WSL 状态
wsl --status

# 检查 WSL 版本
wsl --version

# 关闭
wsl --shutdown

# 注销或卸载 Linux 发行版
wsl --unregister <DistributionName>
```

### （2）导入，导出版本

```shell
# 导入和导出发行版
wsl --export <Distribution Name> <FileName>
wsl --import <Distribution Name> <InstallLocation> <FileName>

# 就地导入发行版
wsl --import-in-place <Distribution Name> <FileName>
```



## 3. wsl2 启用systemctl

- 在Windows Terminal中打开Ubuntu22.04

- 在`/etc`目录新建`wsl.conf`文件

```shell
[boot]
systemd=true
```

- 关闭当前Ubuntu窗口
- 打开PowerShell命令行，重启WSL实例

```shell
wsl --shutdown
```

- 重新在Windows Terminal中打开Ubuntu发行版，输入如下命令检查是否成功

```shell
systemctl list-unit-files --type=service
```

```shell
likeone@LAPTOP-RFLUR0TF:~$ systemctl list-unit-files --type=service
UNIT FILE                                              STATE    VENDOR PRESET
apparmor.service                                       enabled  enabled
apport-autoreport.service                              static   -
apport-forward@.service                                static   -
apt-daily-upgrade.service                              static   -
apt-daily.service                                      static   -
autovt@.service                                        alias    -
console-getty.service                                  disabled disabled
console-setup.service                                  enabled  enabled
container-getty@.service                               static   -
cron.service                                           enabled  enabled
cryptdisks-early.service                               masked   enabled
cryptdisks.service                                     masked   enabled
dbus-org.freedesktop.hostname1.service                 alias    -
dbus-org.freedesktop.locale1.service                   alias    -
dbus-org.freedesktop.login1.service                    alias    -
dbus-org.freedesktop.resolve1.service                  alias    -
dbus-org.freedesktop.timedate1.service                 alias    -
dbus-org.freedesktop.timesync1.service                 alias    -
dbus.service                                           static   -
debug-shell.service                                    disabled disabled
dmesg.service                                          enabled  enabled
dpkg-db-backup.service                                 static   -
e2scrub@.service                                       static   -
e2scrub_all.service                                    static   -
e2scrub_fail@.service                                  static   -
e2scrub_reap.service                                   enabled  enabled
lines 1-27
```



## 4. wsl2 安装CentOS7 

### （1）通过github开源包安装

- 下载 CentOS 镜像包

> Github上的开源项目，，提供适用于 Linux 的 Windows 子系统的 CentOS 的下载。
>
> 网址：[GitHub - mishamosher/CentOS-WSL: A GitHub Actions automated CentOS RootFS to use with WSL](https://github.com/mishamosher/CentOS-WSL)
>
> 选择CentOS7 

![image-20230513164802650](https://minio.opentoolbox.cn/md-images/md/WSL%20%E5%BA%94%E7%94%A8/2026_05_05_cudide.png)

- 下载zip文件![image-20230513164949059](https://minio.opentoolbox.cn/md-images/md/WSL%20%E5%BA%94%E7%94%A8/2026_05_05_qb4pm8.png)



- 解压文件CentOS7.zip文件

> 分别是：`rootfs.tar.gz` , `CentOS.exe`

![image-20230513165153775](https://minio.opentoolbox.cn/md-images/md/WSL%20%E5%BA%94%E7%94%A8/2026_05_05_dviqjj.png)

- 安装运行

> 右键 `CentOS.exe`文件， 以管理员身份运行
>
> 安装完成后，您将在 CentOS 命令屏幕上收到一条消息。现在按 Enter 键退出设置。



- 运行 CentOS 7

> 一种是：在安装目录中找到 `CentOS7.exe` 双击运行，进入到 linux 系统
> 另一种：在cmd 中 输入 `wsl`，进入到 linux 系统



- 更新 yum

```shell
yum -y update
```



- 卸载

> 要卸载它，请将 PowerShell 作为管理员切换到 CentOS 目录， `./CentOS.exe clean`



### （2） 通过导入其他镜像的方式安装

- 下载步骤

> 1. 下载 CentOS.tar.gz 镜像文件
>
> 2. 以管理员身份打开 cmd 命令面板
>    查看导入的镜像文件 wsl --list --all,方便设置系统名称
>
> 3. 运行以下命令：
>
>    wsl.exe --import <DistributionName> <InstallLocation> <FileName>。
>
>    DistributionName: 自定义Linux 发行版系统名称， 如 centos7
>    InstallLocation：镜像安装目录，如 d:\install\CentOS
>    FileName: 要安装的镜像 如 d:\download\CentOS.tar.gz
>
> 4. 查看导入的镜像文件 wsl --list --all
>
> 5. 使用导入的镜像 wsl --distribution <DistributionName>
>    DistributionName: 即上面自定义的系统名称
>
> 6. 更新命令 yum -y update
>    

- 卸载

```shell
wsl.exe --unregister <DistributionName>
```



## 5. wsl 安装docker



- 官网下载Docker Desktop for Windows

> 网址：[Download Docker Desktop | Docker](https://www.docker.com/products/docker-desktop/)



- 启动Docker Desktop for Windows 

> 点击“设置”按钮，启用基于`WSL2`的引擎复选框（`Use the WSL 2 based engine）`

![image-20230513160521498](https://minio.opentoolbox.cn/md-images/md/WSL%20%E5%BA%94%E7%94%A8/2026_05_05_pmy27q.png)



- 在 Resources 的WSL Integration中设置要从哪个 WSL2 发行版中访问 Docker，如下图使用的是 Ubuntu。

> 点击Apply & resatrt

![image-20230513160826376](https://minio.opentoolbox.cn/md-images/md/WSL%20%E5%BA%94%E7%94%A8/2026_05_05_w7ygpl.png)



- 在WSL2里面执行`df -Th`,会发现增加了一些新的与docker有关的挂载点。

![image-20230513161145428](https://minio.opentoolbox.cn/md-images/md/WSL%20%E5%BA%94%E7%94%A8/2026_05_05_kq3if9.png)



## 6. 启动多台同类型虚拟机

```shell
cd C:\Users\MattSlay
wsl --export Ubuntu ubuntu.tar
wsl --import UbuntuRuby .\UbuntuRuby ubuntu.tar --version 2
wsl --import UbuntuPython .\UbuntuPython ubuntu.tar --version 2
wsl --import UbuntuDotNet .\UbuntuDotNet ubuntu.tar --version 2
wsl -d UbuntuRuby
```



## 7. 分配IP给wsl

```shell
wsl -d CentOS7 -u root ip addr add 172.25.161.57/20 broadcast 172.25.175.255 dev eth0 label eth0:1
```



## 8. wsl 开机自启脚本

### （1）wsl中编写脚本

```shell
# 新建文件
vim /etc/init.wsl 
```

- init.wsl 编写脚本

```bash
#! /bin/bash 
#以下根据需要自行更改
sudo service nginx start
sudo service ssh start
sudo service redis start
```

- **设置运行权限**

```shell
sudo chmod +x /etc/init.wsl
```

- **检查是否可以运行**

```shell
sudo /etc/init.wsl [start|stop|restart]
```



### （2）window操作

- 新建vbs脚本文件

> 在下面文件路径下添加 **linux-start.vbs**脚本文件
>
> 文件路径 *X:\ProgramData\Microsoft\Windows\Start Menu\Programs\StartUp*

```vbscript
Msgbox "hello" #弹窗消息，可不加
 
Set ws = CreateObject("Wscript.Shell")
 
ws.run "wsl -d Ubuntu -u root /etc/init.wsl start", vbhide
```

- 测试运行是否成功

```shell
>wsl -d Ubuntu -u root /etc/init.wsl start
#测试命令是否正确，如果正确显示以下内容

< * Starting nginx nginx                                                           [ OK ]

Starting supervisor:

#测试vbs脚本是否能正常运行
>wscript //e:vbscript linux-start.vbs

```



# 问题解决

## 1. Operation not permitted

```shell
-- 解决Failed to get D-Bus connection: Operation not permitted
mkdir -p /opt/distrod
cd /opt/distrod
wget https://github.com/nullpo-head/wsl-distrod/releases/latest/download/opt_distrod.tar.gz
tar xvf opt_distrod.tar.gz
rm -rf opt_distrod.tar.gz
/opt/distrod/bin/distrod enable --start-on-windows-boot
```



