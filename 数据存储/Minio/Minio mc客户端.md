# Minio mc客户端

官方文档：https://minio.org.cn/docs/minio/linux/reference/minio-mc.html

## 一、安装

### 1. Linux系统

Linux系统推荐通过二进制包安装，无需编译，直接下载即可使用，步骤如下：

1. 下载mc二进制包：执行以下命令，下载对应Linux架构（amd64）的最新版本mc客户端（官方源，稳定可靠）；       

   ```bash
   wget https://dl.minio.org.cn/client/mc/release/linux-amd64/mc
   ```

2. 配置全局可执行权限：将下载的mc文件移动到系统全局命令目录（/usr/local/bin），确保任意路径可调用mc命令；        

   ```bash
   cp mc /usr/local/bin/
   ```

3. 赋予执行权限：为mc文件添加可执行权限，避免权限不足导致无法运行；        

   ```bash
   chmod +x /usr/local/bin/mc
   ```

4. 验证安装：执行以下命令，若输出mc版本信息及帮助提示，说明安装成功；        

   ```bash
   mc --help
   ```



### 2. Windows系统

Windows系统通过下载二进制压缩包，解压后配置环境变量即可使用，步骤如下：

1. 下载压缩包：访问MinIO官方下载地址（https://dl.minio.org.cn/client/mc/release/windows-amd64/mc.exe），下载mc.exe二进制文件（无需解压，直接下载即可）；
2. 配置环境变量：        
   1. 新建文件夹（建议路径：C:\MinIO\mc），将下载的mc.exe文件放入该文件夹；
   2. 右键“此电脑”→“属性”→“高级系统设置”→“环境变量”，在“系统变量”中找到“Path”，点击“编辑”；
   3. 点击“新建”，输入mc.exe所在文件夹路径（如C:\MinIO\mc），点击“确定”保存配置；
3. 验证安装：打开CMD命令提示符，输入`mc --help`，若输出帮助信息，说明环境变量配置成功，mc客户端可正常使用。



## 二、卸载

### 1. Linux系统

直接删除全局命令目录下的mc文件即可，执行以下命令：

```bash
rm -rf /usr/local/bin/mc
```

卸载后验证：输入`mc --help`，若提示“command not found”，说明卸载成功。

### 2. Windows系统

1. 删除mc安装文件：找到之前存放mc.exe的文件夹（如C:\MinIO\mc），删除该文件夹下的mc.exe文件；
2. 删除环境变量：        
   1. 右键“此电脑”→“属性”→“高级系统设置”→“环境变量”，找到“系统变量”中的“Path”，点击“编辑”；
   2. 找到之前添加的mc路径（如C:\MinIO\mc），点击“删除”，保存配置；
3. 验证卸载：打开CMD，输入`mc --help`，若提示“不是内部或外部命令”，说明卸载成功。



## 三、mc客户端核心使用方法

mc客户端的核心功能是与MinIO服务端（或兼容S3协议的存储服务）交互，使用前需先配置服务端连接，再执行各类管理操作。以下是最常用的操作，命令简洁，可直接复制使用。

### 1. 基础配置：连接MinIO服务端

使用mc前，需先配置MinIO服务端的连接信息，为服务端设置一个别名（方便后续调用），命令格式如下：

```bash
mc alias set 别名 服务端地址 AccessKey SecretKey
```

参数说明：

- 别名：自定义名称（如myminio），后续操作可通过该别名指代服务端；
- 服务端地址：MinIO服务端的访问地址（如http://192.168.1.100:9000）；
- AccessKey、SecretKey：MinIO服务端的访问密钥和秘密密钥（服务端配置时设置）。

示例（配置别名为myminio的MinIO服务端）：

```bash
mc alias set myminio http://192.168.1.100:9000 admin 12345678
```

验证配置：执行以下命令，查看已配置的服务端列表，确认配置成功：

```bash
mc config host list
```



### 2. 常用核心操作命令

以下命令均以“myminio”为服务端别名，实际使用时替换为自己配置的别名即可，所有命令可通过`mc 命令 --help`查看详细参数。

#### （1）存储桶管理（核心功能）

- **创建存储桶**：创建名为“test-bucket”的存储桶；        

  ```bash
  mc mb myminio/test-bucket
  ```

- **查看所有存储桶**：查看服务端所有存储桶列表；      

  ```bash
  mc ls myminio
  ```

- **查看指定存储桶内容**：查看“test-bucket”存储桶内的文件/文件夹；        

  ```bash
  mc ls myminio/test-bucket
  ```

- **删除存储桶**：删除空存储桶（若存储桶有内容，需添加--force参数强制删除）；        

  ```bash
  # 删除空存储桶 
  mc rb myminio/test-bucket 
  # 强制删除有内容的存储桶 
  mc rb myminio/test-bucket --force
  ```

#### （2）文件/文件夹操作

- 上传文件：将本地/opt/test.img文件上传到test-bucket存储桶（支持cp或put命令）；        

```bash
# cp命令上传 
mc cp /opt/test.img myminio/test-bucket 
# put命令上传（效果一致） 
mc put /opt/test.img myminio/test-bucket
```

- 上传文件夹：将本地/opt/test文件夹（含子文件）上传到test-bucket，需添加-r参数（递归上传）；       

  ```bash
  mc cp -r /opt/test myminio/test-bucket
  ```

- 下载文件：将存储桶内的test.img文件下载到本地/opt目录；       

  ```bash
  mc get myminio/test-bucket/test.img /opt
  ```

- 下载文件夹：将存储桶内的test文件夹下载到本地/opt目录，添加-r参数；

  ```bash
  mc cp -r myminio/test-bucket/test /opt
  ```

- 删除文件：删除存储桶内的test.img文件；        

  ```bash
  mc rm myminio/test-bucket/test.img
  ```

- 删除文件夹：删除存储桶内的test文件夹（含子文件），需添加--recursive --force参数；        

  ```bash
  mc rm myminio/test-bucket/test --recursive --force
  ```

- 移动文件/文件夹：将存储桶内的test.img文件移动到test2文件夹；        

  ```bash
  # 移动文件 
  mc mv myminio/test-bucket/test.img myminio/test-bucket/test2 
  # 移动文件夹（递归） 
  mc mv -r myminio/test-bucket/test myminio/test-bucket/test2`
  ```

  

#### （3）其他常用操作

- 查看服务端信息：查看MinIO服务端的运行状态、版本等信息；        

  ```bash
  mc admin info myminio
  ```

- 生成文件分享链接：生成test.img文件的下载链接，设置有效期1小时（--expire参数指定，单位h=小时、m=分钟）；       

  ```bash
  mc share download myminio/test-bucket/test.img --expire 1h
  ```

- 设置存储桶权限：将test-bucket设置为公开访问（所有人可下载文件）；        

  ```bash
  mc policy set public myminio/test-bucket
  ```



## 四、数据迁移与同步

### 1. 全量迁移

下面是一个示例：将阿里的对象存储数据迁移到minio

- 配置数据源

```bash
# 1. 配置阿里云 OSS 别名（假设别名为 aliyun-oss）
# 请将 <region> 替换为你的 OSS 区域（如 hangzhou），并填入你的 AccessKey 和 SecretKey
mc alias set aliyun-oss https://oss-cn-<region>.aliyuncs.com <aliyun-access-key> <aliyun-secret-key>

# 如果你部署的Minio是阿里云服务实例上面，并且都在同一区域，可以使用内网，免流量
mc alias set aliyun-oss https://oss-cn-chengdu-internal.aliyuncs.com <aliyun-access-key> <aliyun-secret-key>


# 2. 配置本地 MinIO 别名（假设别名为 local-minio）
# 请将 localhost:9000 替换为你 MinIO 的实际访问地址
mc alias set local-minio http://localhost:9000 <minio-access-key> <minio-secret-key>
```

- 执行迁移命令

```bash
# 1. （可选）在 MinIO 中提前创建好目标桶
mc mb local-minio/<your-bucket-name>

# 2. 执行全量镜像迁移
# 将 OSS 的源桶数据同步到 MinIO 的目标桶
mc mirror aliyun-oss/<source-bucket> local-minio/<target-bucket>
```



### 2. 增量同步

#### 单次增量同步

```bash
mc mirror --overwrite --remove aliyun-oss/<source-bucket> local-minio/<target-bucket>

mc mirror --overwrite --remove aliyun-oss/lihaodong-public local-minio/md-images
```

- `--overwrite`：如果 OSS 上的文件被修改了，覆盖 MinIO 里的旧文件。
- `--remove`：如果 OSS 上删除了文件，MinIO 里的对应文件也会被删除（保持两边完全一致）。
- *如果不加 `--remove`，则只同步新增和修改的，不处理删除。*



#### 每日自动增量同步

- **编辑定时任务**

```
crontab -e
```

- 设置任务：每天凌晨 2 点执行，日志记录在 `/var/log/minio-sync.log` 中

```bash
# OSS 到 MinIO 增量同步任务
# 格式：分 时 日 月 周 命令
0 2 * * * /usr/local/bin/mc mirror --overwrite --quiet aliyun-oss/<source-bucket> local-minio/<target-bucket> >> /var/log/minio-sync.log 2>&1
```

