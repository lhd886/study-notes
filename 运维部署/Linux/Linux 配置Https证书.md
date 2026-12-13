# Linux 配置HTTPS证书

## 1. 前置条件

- 域名已解析到阿里云服务器的公网 IP（解析生效，`ping 你的域名` 能返回服务器 IP）
- 服务器防火墙 / 阿里云安全组已开放 **443 端口**（HTTPS 默认端口）
- 域名已经备案（不然Certbot的请求会被拦截，导致失败）



## 2. 证书安装

### 步骤 1：安装 Certbot 工具

Certbot 是 Let's Encrypt 官方推荐的证书申请工具，能自动申请证书并配置 Nginx。

```bash
# 安装 Certbot 及 Nginx 插件（CentOS 系统）
yum install certbot python3-certbot-nginx -y
```

### 步骤 2：一键申请证书并配置 HTTPS

执行以下命令，按提示操作即可：

```bash
# 替换为你的域名（根域名 + www 域名）
certbot --nginx -d 你的域名 -d www.你的域名
```

执行后会出现交互提示：

1. 输入你的邮箱（用于接收证书到期提醒）；
2. 同意服务条款（输入 `A` 回车）；
3. 是否共享邮箱（选 `N` 回车）；
4. 是否自动将 HTTP 重定向到 HTTPS（选 `2` 回车，推荐强制 HTTPS）。

✅ 出现 `Congratulations!` 字样，说明证书申请和配置成功！

```bash
[root@iZ2vc8p28ku78p8vjbg2tsZ ~]# certbot --nginx -d opentoolbox.cn -d www.opentoolbox.cn
Saving debug log to /var/log/letsencrypt/letsencrypt.log
Requesting a certificate for opentoolbox.cn and www.opentoolbox.cn

Successfully received certificate.
Certificate is saved at: /etc/letsencrypt/live/opentoolbox.cn/fullchain.pem
Key is saved at:         /etc/letsencrypt/live/opentoolbox.cn/privkey.pem
This certificate expires on 2026-04-21.
These files will be updated when the certificate renews.
Certbot has set up a scheduled task to automatically renew this certificate in the background.

Deploying certificate
Successfully deployed certificate for opentoolbox.cn to /etc/nginx/conf.d/open-tool-box.conf
Successfully deployed certificate for www.opentoolbox.cn to /etc/nginx/conf.d/open-tool-box.conf
Congratulations! You have successfully enabled HTTPS on https://opentoolbox.cn and https://www.opentoolbox.cn
```

### 步骤 3：设置证书自动续期

Let's Encrypt 证书有效期是 **90 天**，需要配置自动续期，避免证书过期网站无法访问：

```bash
# 编辑定时任务
crontab -e
```

在文件末尾添加以下内容（每月 1 号凌晨自动检查续期）：

```bash
0 0 1 * * certbot renew --quiet
```

保存退出（按 `Esc` → 输入 `:wq` → 回车）。

### 步骤 4：验证 HTTPS 是否生效

1. 浏览器输入你的域名，地址栏会显示 **小锁图标**，表示 HTTPS 已生效；
2. 可以用 [SSL Labs](https://www.ssllabs.com/ssltest/) 测试证书等级（一般能达到 A 级）。



## 3. 常见问题

**申请失败：域名未解析 / 端口未开放**

- 检查域名解析是否正确，安全组是否开放 80/443 端口；
- Certbot 申请证书需要通过 80 端口验证域名所有权，确保 Nginx 正在运行。

**配置后网站无法访问**

- 查看 Nginx 配置是否正确：`nginx -t`；
- 重载 Nginx 配置：`nginx -s reload`；
- 查看 Nginx 错误日志：`tail -f /var/log/nginx/error.log`。