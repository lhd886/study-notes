# Linux 安装Docker

## 一、yum 单机安装

### 1. 卸载docker（必要）

> 如果安装了的docker 需要卸载旧的docker

```shell
# 删除目录
yum remove docker \
                  docker-client \
                  docker-client-latest \
                  docker-common \
                  docker-latest \
                  docker-latest-logrotate \
                  docker-logrotate \
                  docker-selinux \
                  docker-engine-selinux \
                  docker-engine \
                  docker-ce
```

> 照以下方法安装后的卸载

```shell
# 1. 卸载依赖
yum remove docker-ce docker-ce-cli containerd.io

# 2. 删除资源
yum remove /var/lib/docker
```



### 2.  安装docker

- 安装依赖工具

```shell
sudo yum install -y yum-utils device-mapper-persistent-data lvm2
```

- 添加 Docker 官方 yum 源

```shell
# CN国内服务器
sudo yum-config-manager \
--add-repo \
https://mirrors.aliyun.com/docker-ce/linux/centos/docker-ce.repo

# 国外服务器
sudo yum-config-manager \
--add-repo \
https://download.docker.com/linux/centos/docker-ce.repo
```



### 3. 安装docker ce

```shell
# 查看可用版本（可选）
yum list docker-ce --showduplicates | sort -r

# 安装最新稳定版（推荐）
sudo yum install -y docker-ce docker-ce-cli containerd.io
```



### 4. 启动并设置开机自启

```shell
sudo systemctl start docker
sudo systemctl enable docker
```

**验证安装**

```shell
docker version
docker info
```



### 5. 配置国内镜像加速

- 编辑配置文件

```shell
sudo mkdir -p /etc/docker
sudo vim /etc/docker/daemon.json
```

- daemon.json

```json
{
    "registry-mirrors": [
        "https://registry.docker-cn.com",
        "https://mirror.ccs.tencentyun.com",
        "https://hub-mirror.c.163.com",
        "https://docker.1ms.run",
        "https://docker-0.unsee.tech"
    ],
    // Docker 重启不影响已经启动的服务
    "live-restore": true,
    // 构建更快、缓存更好
    "features": { "buildkit": true }
}
```

- 重启docker

```shell
sudo systemctl daemon-reload
sudo systemctl restart docker
```



### 6. 安装测试

```bash
# Docker Compose v2 已集成到 Docker
docker compose version

# 安装Docker Compose
sudo yum install -y docker-compose-plugin

# 普通用户免 sudo，重新登录后生效
sudo usermod -aG docker $USER

# 测试运行容器
docker run hello-world
```



