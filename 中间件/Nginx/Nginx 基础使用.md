# Nginx 基本使用

## 1. nginx 目录结构

- 目录结构查询

```shell
# 运行时目录结构
[root@LAPTOP-RFLUR0TF nginx]# ls
client_body_temp  conf  fastcgi_temp  html  logs  proxy_temp  sbin  scgi_temp  uwsgi_temp

# 运行时多出来的文件
client_body_temp fastcgi_temp proxy_temp scgi_temp

# 主要的文件
conf  html  logs  sbin
```

> **conf**:   用来存放配置文件相关
>
> **html**:  用来存放静态文件的默认目录 html、css等
>
> **sbin**:  nginx的主程序
>
> **logs**：日志信息

- 基本的运行原理

> 主进程：读取校验配置文件
>
> 子进程：处理相应请求

![image-20230514142827455](https://minio.opentoolbox.cn/md-images/md/Nginx%20%E5%9F%BA%E7%A1%80%E4%BD%BF%E7%94%A8/2026_05_05_ghyp51.png)





## 2. nginx 配置文件

### （1）核心配置

> `worker_processes 1 `:  默认为1，表示开启一个业务进程
>
> `worker_connections 1024`:  单个业务进程可接受连接数
>
> `include mime.types`:  引入http mime类型
>
> `default_type application/octet-stream`:   如果mime类型没匹配上，默认使用二进制流的方式传输。
>
> `sendfile on`:  使用linux的 sendfile(socket, file, len) 高效网络传输，也就是数据0拷贝。
>
> `pid`：该配置项指定 Nginx 进程 ID 文件的位置。当 Nginx 启动时，它会将进程 ID 写入该文件，方便后续的管理操作。默认值为 /var/run/nginx.pid。
>
> `error_log`：该配置项指定错误日志文件的位置。Nginx 会将所有的错误信息写入该文件，便于排查问题。默认值为 logs/error.log。
>
> `access_log`：该配置项指定访问日志文件的位置。Nginx 会将所有的访问信息写入该文件，便于分析访问情况。默认值为 logs/access.log。
>
> `server`：该配置项用于定义一个虚拟主机，可以配置多个 server 块以支持多个网站。
>
> `listen`：该配置项指定监听的端口和 IP 地址，可以同时监听多个端口和 IP 地址。
>
> `location`：该配置项用于定义请求的处理规则，可以匹配 URI 或正则表达式，指定对应的处理方式，比如返回静态文件或反向代理到其他服务器等。
>
> `proxy_pass`：该配置项用于反向代理请求到其他服务器，可以指定代理服务器的 IP 和端口号。
>
> `root`：该配置项用于指定静态文件的根目录，用于处理静态文件请求。
>
> `index`：该配置项用于指定默认访问的文件名，如果 URI 中不包含文件名，则会尝试使用 index 指定的文件名。



- 简单配置

```apl
# 工作进程数
worker_processes  1;

events {
    # 链接数
    worker_connections  1024;
}


# 虚拟主机 vhost
http {
    # 引入额外文件 服务器端
    include       mime.types;
    default_type  application/octet-stream;
    # 通过信号接口直接读取数据传输到客户端
    sendfile        on;
    # 保持链超时事件
    keepalive_timeout  65;



    # 一个虚拟主机
    server {
        # 监听端口
        listen       80;
        # 域名 主机名
        server_name  localhost;
		# 资源目录
        location / {
            # 相对路径 相对主目录 eg：/webfile/index.html
            
            root   html;
            index  index.html index.htm;
        }

        # 服务器端错误配置
        error_page   500 502 503 504  /50x.html;
        location = /50x.html {
            root   html;
        }
    }
}
```







### （2）完整配置

```apl
# 启动用户角色
#user  nobody;

# 工作进程数
worker_processes  1;

# 错误日志
#error_log  logs/error.log;
#error_log  logs/error.log  notice;
#error_log  logs/error.log  info;

#pid        logs/nginx.pid;


events {
    # 链接数
    worker_connections  1024;
}


http {
    # 引入额外文件 服务器端
    include       mime.types;
    default_type  application/octet-stream;

    #log_format  main  '$remote_addr - $remote_user [$time_local] "$request" ' 
    #                  '$status $body_bytes_sent "$http_referer" '
    #                  '"$http_user_agent" "$http_x_forwarded_for"';

    #access_log  logs/access.log  main;

    # 通过信号接口直接读取数据传输到客户端
    sendfile        on;
    #tcp_nopush     on;

    # 保持链超时事件
    keepalive_timeout  65;

	
    #gzip  on;

    # 一个虚拟主机
    server {
        # 监听端口
        listen       80;
        # 域名 主机名
        server_name  localhost;

        #charset koi8-r;

        #access_log  logs/host.access.log  main;

        # URL：https://www.baidu.com/s?tn=68018901_36_oem_dg&ie=utf-8&wd=%E5%9B%BE%E7%89%87
        # location 匹配URI：/s?tn=68018901_36_oem_dg&ie=utf-8&wd=%E5%9B%BE%E7%89%87
        location / {
            # 相对路径 相对主目录
            root   html;
            index  index.html index.htm;
        }

        # 服务器端错误配置
        #error_page  404              /404.html;

        # redirect server error pages to the static page /50x.html
        #
        error_page   500 502 503 504  /50x.html;
        location = /50x.html {
            root   html;
        }

        # proxy the PHP scripts to Apache listening on 127.0.0.1:80
        #
        #location ~ \.php$ {
        #    proxy_pass   http://127.0.0.1;
        #}

        # pass the PHP scripts to FastCGI server listening on 127.0.0.1:9000
        #
        #location ~ \.php$ {
        #    root           html;
        #    fastcgi_pass   127.0.0.1:9000;
        #    fastcgi_index  index.php;
        #    fastcgi_param  SCRIPT_FILENAME  /scripts$fastcgi_script_name;
        #    include        fastcgi_params;
        #}

        # deny access to .htaccess files, if Apache's document root
        # concurs with nginx's one
        #
        #location ~ /\.ht {
        #    deny  all;
        #}
    }


    # another virtual host using mix of IP-, name-, and port-based configuration
    #
    #server {
    #    listen       8000;
    #    listen       somename:8080;
    #    server_name  somename  alias  another.alias;

    #    location / {
    #        root   html;
    #        index  index.html index.htm;
    #    }
    #}


    # HTTPS server
    #
    #server {
    #    listen       443 ssl;
    #    server_name  localhost;

    #    ssl_certificate      cert.pem;
    #    ssl_certificate_key  cert.key;

    #    ssl_session_cache    shared:SSL:1m;
    #    ssl_session_timeout  5m;

    #    ssl_ciphers  HIGH:!aNULL:!MD5;
    #    ssl_prefer_server_ciphers  on;

    #    location / {
    #        root   html;
    #        index  index.html index.htm;
    #    }
    #}

}
```



### （3）相关配置规则

#### +server_name

```apl
# 完整匹配
server_name vod.mmban.com www1.mmban.com;

# 通配符匹配
server_name *.mmban.com;

# 通配符结束匹配
server_name vod.*;

# 正则匹配
server_name ~^[0-9]+\.mmban\.com$;
```



#### +location

```apl

location / {
    # 相对路径 相对主目录 / 目录下的资源
    # root /webfile
    root   html;
    index  index.html index.htm;
}
```



## 3. nginx 反向代理

### （1）启用代理

```apl
location / {
    proxy_pass http://atguigu.com/;
}
```





## 4. nignx 负载均衡 

### （1）基本使用

```json
upstream httpd {
    server 192.168.44.102:80;
    server 192.168.43.103:80;
}
```



### （2）负载均衡策略

#### a. 轮询

> 默认情况下使用轮询方式，逐一转发，这种方式适用于无状态请求。
>
> **weight(权重)**：指定轮询几率，weight和访问比率成正比，用于后端服务器性能不均的情况。
>
> - **down**：表示当前的server暂时不参与负载 weight：默认为1.
> - **weight**:  越大，负载的权重就越大。 
> - **backup**： 其它所有的非backup机器down或者忙的时候，请求backup机器。

```json
upstream httpd {
    server 127.0.0.1:8050 weight=10 down;
    server 127.0.0.1:8060 weight=1;
    server 127.0.0.1:8060 weight=1 backup;
}
```



> 其他方式负载均衡
>
> **ip_hash**: 根据客户端的ip地址转发同一台服务器，可以保持回话。
>
> **least_conn**:  最少连接访问
>
> **url_hash**： 根据用户访问的url定向转发请求
>
> **fair**： 根据后端服务器响应时间转发请求



#### b. 动静分离

- 配置反向代理

```json
location / {
    proxy_pass http://127.0.0.1:8080;
    root html;
    index index.html index.htm;
}
```

- 增加每一个location

```json
location /css {
    root /usr/local/nginx/static;
    index index.html index.htm;
}
location /images {
    root /usr/local/nginx/static;
    index index.html index.htm;
}
location /js {
    root /usr/local/nginx/static;
    index index.html index.htm;
}
```



- Location前缀匹配

> `/ `  	通用匹配，任何请求都会匹配到。
>
> `=  ` 	精准匹配，不是以指定模式开头
>
> `~` 	正则匹配，区分大小写
>
> `~* `	正则匹配，不区分大小写
>
> `^~` 	非正则匹配，匹配以指定模式开头的location



- location匹配顺序

> - 多个正则location直接按书写顺序匹配，成功后就不会继续往后面匹配 
> - 普通（非正则）location会一直往下，直到找到匹配度最高的（最大前缀匹配） 
> - 当普通location与正则location同时存在，如果正则匹配成功,则不会再执行普通匹配
> - 所有类型location存在时，“=”匹配 > “^~”匹配 > 正则匹配 > 普通（最大前缀匹配）







# Nginx Rewrite


## 1 地址重写，地址转发，重定向

> **地址重写**：为了标准化网址，比如输入baidu.com和www.baidu.com，都会被重写到www.baidu.com，而且我们在浏览器看到的也会是 www.baidu.com
>
> **地址转发**：指在网络数据传输过程中数据分组到达路由器或桥接器后，该设备通过检查分组地址并将数据转发到最近的局域网的过程。
>
> 不同点：
>
> -  地址重写会改变浏览器中的地址，使之变成重写成浏览器最新的地址。而地址转发他是不会改变浏览器的地址的。
> - 地址重写会产生两次请求，而地址转发只会有一次请求。
> - 地址转发一般发生在同一站点项目内部，而地址重写且不受限制。
> - 地址转发的速度比地址重定向快。



## 2 URL 重写

> **语法**

```shell
rewrite regex replacement [flag];
```

> - rewrite：该指令是实现URL重写的指令
> - regex：用于匹配URI的正则表达式
> - replacement：将regex正则匹配到的内容替换成 replacement。
> - flag:标记
>   - last: 本条规则匹配完成后，继续向下匹配新的location URI 规则。(不常用)
>   - break: 本条规则匹配完成即终止，不再匹配后面的任何规则(不常用)。
>   - redirect: 返回302临时重定向，浏览器地址会显示跳转新的URL地址。
>   - permanent: 返回301永久重定向。浏览器地址会显示跳转新的URL地址。



```shell
# 示例
rewrite ^/(.*) http://www.baidu.com/$1 permanent;
```



## 3. if 指令使用

### （1）基本语法

```shell
if (condition) {
  // ....
}
```

**Rewrite 可以使用的全局变量**

> $**args**: 该变量中存放了请求URL中的请求指令。比如 http://127.0.0.1:3001?arg1=value1&arg2=value2 中的 arg1=value1&arg2=value2
> $**content_length**: 该变量中存放了请求头中的Content-length字段
> $**content_type**: 该变量中存放了请求头中的 Content-type字段
> $**document_root**: 该变量中存放了针对当前请求的根路径
> $**document_uri**: 该变量中存放了请求的当前URI, 但是不包括请求指令。比如 http://xxx.abc.com/home/1?arg1=value1& arg2=value2; 中的 /home/1
>
> $**host**: 变量中存放了请求的URL中的主机部分字段，比如*http://xxx.abc.com:8080/home*中的 *xxx.abc.com*
>
> $**http_host**:该变量与host唯一区别带有端口号：比如上面的是 xxx.abc.com:8080
>
> $**http_user_agent**: 变量中存放客户端的代理信息
> $**http_cookie**, 该变量中存放客户端的cookie信息
> $**remote_addr** 该变量中存放客户端的地址
> $**remote_port** 该变量中存放了客户端与服务器建立连接的端口号
> $**remote_user** 变量中存放客户端的用户名
> $**request_body_file** 变量中存放了发给后端服务器的本地文件资源的名称
> $**request_method** 变量中存放了客户端的请求方式，比如 ‘GET’、'POST’等
> $**request_filename** 变量中存放了当前请求的资源文件的路径名
> $**request_uri** 变量中存放了当前请求的URI，并且带请求指令
>
> $**query_string** 和 变 量 $args含义一样
>
> $**scheme** 变量中存放了客户端请求使用的协议，比如 ‘http’, 'https’等
> $**server_protocol** 变量中存放了客户端请求协议的版本, 比如 ‘HTTP/1.0’、‘HTTP/1.1’ 等



### （2）变量匹配

> - `~`：表示匹配过程中对大小写敏感
> - `~*`：表示匹配过程中对大小写不敏感
> - `!~` ：如果`~`匹配失败时，那么该条件就为true
> - `!~*'`：如果 `~*` 匹配失败时，那么该条件就为true

```apl
# $http_user_agent值中是否含有 MSIE 字符串，如果包含为true，否则为false
if ($http_user_agent ~ MSIE) {
	...
}
```



### （3）条件判断

- 判断请求的文件是否存在

```apl
if (-f $request_filename) {
  # 判断请求的文件是否存在
}

if (!-f $request_filename) {
  # 判断请求的文件是否不存在
}
```



> 其他指令
>
> - **-f和!-f**   用来判断请求文件是否存在
> - **-d和!-d**  用来判断请求目录是否存在
> - **-e和!-e**  用来判断是请求的文件或者目录否存在
> - **-x和!-x**  用来判断请求的文件是否可执行



- 判断手机访问

```apl
if ( $http_user_agent ~* "(Android)|(iPhone)|(Mobile)|(WAP)|(UCWEB)" ){
  rewrite ^/$  http://www.cnblogs.com  permanent；
}
```

- 示例

```apl
server {
  listen 8088;
  server_name xxx.abc.com;
  location / {
    proxy_pass http://127.0.0.1:3001;
    if ($host = 'xxx.abc.com') {
      rewrite ^/(.*) http://www.cnblogs.com redirect;
    }
  }
}
```



## 4. 防盗链

### （1）概述

- 实现原理

​		客户端向服务器端请求资源时，为了减少网络带宽，提高响应时间，服务器一般不会一次将所有资源完整地传回客户端。比如请求一个网页时，首先会传回该网页的文本内容，当客户端浏览器在解析文本的过程中发现有图片存在时，会再次向服务器发起对该图片资源的请求，服务器将存储的图片资源再发送给客户端。但是如果这个图片是链接到其他站点的服务器上去了呢，比如在我项目中，我引用了的是淘宝中的一张图片的话，那么当我们网站重新加载的时候，就会请求淘宝的服务器，那么这就很有可能造成淘宝服务器负担。因此这个就是盗链行为。因此我们要实现防盗链。

- 实现防盗链

​		使用http协议中请求头部的Referer头域来判断当前访问的网页或文件的源地址。通过该头域的值，我们可以检测访问目标资源的源地址。如果目标源地址不是我们自己站内的URL的话，那么这种情况下，我们采取阻止措施，实现防盗链。但是注意的是：Referer头域中的值是可以被更改的。因此该方法也不能完全安全阻止防盗链。



### （2）语法

> **使用Nginx服务器的Rewrite功能实现防盗链。**
>
> - `指令 valid_referers`：该指令可以用来获取 Referer 头域中的值，并且根据该值的情况给 Nginx全局变量 invalidreferer赋值
> - `$invalid_referer变量`: 是否符合valid_referers的校验

```apl
valid_referers none | blocked | server_names | string
```

> **none**: 检测Referer头域不存在的情况。
>
> **blocked**： 检测Referer头域的值被防火墙或者代理服务器删除或伪装的情况。那么在这种情况下，该头域的值不以"http://" 或 “https://” 开头。
>
> **server_names**: 设置一个或多个URL，检测Referer头域的值是否是URL中的某个。



### （3）方案实现

- 方案一：根据请求资源的类型

```apl
server {
    listen 8080;
    server_name xxx.abc.com
    # 设置防盗链的文件类型
    location ~* ^.+\.(gif|jpg|png|swf|flv|rar|zip)$ {
        # 允许文件链出的域名白名单
        # 如果请求的资源文件不是以这些域名开头的话，就说明请求的资源文件不是该域下的请求，因此可以判断它是盗链
        valid_referers none blocked www.xxx.com www.yyy.com *.baidu.com  *.tabobao.com;
        if ($invalid_referer) {
        	# 当请求为盗链请求，返回该错误资源。停止返回正确的图片资源
            rewrite ^/ http://www.xxx.com/images/forbidden.png;
        }
	}
}
```

> 如上基本配置，当有网络连接对以 gif、jpg、png为后缀的图片资源时候、当有以swf、flv为后缀的媒体资源时、或以 rar、zip为后缀的压缩资源发起请求时，如果检测到Referer头域中没有符合 valid_referers指令的话，那么说明不是本站的资源请求。



- 方案二：根据请求目录

```apl
server {
  listen 8080;
  server_name xxx.abc.com
  location /file/ {
    root /server/file/;
    valid_referers none blocked www.xxx.com www.yyy.com *.baidu.com  *.tabobao.com;
    if ($invalid_referer) {
      rewrite ^/ http://www.xxx.com/images/forbidden.png;
    }
  }
}
```



- 其他例子

```shell
例子一（域名跳转）:
    server {
            listen 80;
            server_name   abc.com;
            rewrite   ^/(.*)     http://www.ab c.com/$1 permanent;  # 跳转到www.abc.com网址上
        }
例子二：
  server {
            listen 80;
            server_name   www.myweb.com www.web.info
            if($host ~ myweb\.info){                        #"."需要使用“\”转义，这里是匹配到www.web.info时
                     rewrite ^(.*)  http://www.myweb.com/&1 permanent;   #永久重定向到http://www.myweb.com网址上&1是匹配的uri
            }
        }
例子三(防盗链)：
location ~* \.(gif|jpg|png|swf|flv)$ {
    valid_referers none blocked www.vison.com www.wsvison.com;  #这里表示Referer头域中的值是none或者blocked或者后面这些网址才会返回去正常的gif|jpg|png|swf|flv文件，否则执行下面if块代码
    if ($invalid_referer) {  #上面没有匹配成功，$invalid_referer值为1，否则为0
        return 404;
    } //防盗链
}       
其他例子：    
if ($http_user_agent ~ MSIE) {
    rewrite ^(.*)$ /msie/$1 break;
} //如果UA包含"MSIE"，rewrite请求到/msid/目录下

if ($http_cookie ~* "id=([^;]+)(?:;|$)") {
    set $id $1;
 } //如果cookie匹配正则，设置变量$id等于正则引用部分

if ($request_method = POST) {
    return 405;
} //如果提交方法为POST，则返回状态405（Method not allowed）。return不能返回301,302

if ($slow) {
    limit_rate 10k;
} //限速，$slow可以通过 set 指令设置

if (!-f $request_filename){
    break;
    proxy_pass  http://127.0.0.1; 
} //如果请求的文件名不存在，则反向代理到localhost 。这里的break也是停止rewrite检查

if ($args ~ post=140){
    rewrite ^ http://example.com/ permanent;
} //如果query string中包含"post=140"，永久重定向到example.com

```





# Nginx 详细配置

## 1. 配置结构

- `全局块`：配置影响全局，包括运行 nginx 的用户组，进程存放，日志，配置文件等
- `events`：配置影响 nginx 服务器与客户端的网络连接，包括进程最大连接数，数据驱动模型，序列化等
- `http`：配置代理，缓存，日志，第三方模块等，可嵌套多个 server
  - `server`：配置虚拟主机的参数
    - `location`：配置请求路由，页面处理



## 2. 全局配置

```shell
#全局配置-------------------------------------------------------------
#指定nginx运行的用户及用户组,默认为nobody
#user  nobody nobody;

#开启线程数，最大值可设逻辑CPU核数
#worker_processes  1; 

#定位全局错误日志文件，级别以notice显示，还有debug,info,warn,error,crit模式，debug输出最多，crir输出最少，根据实际环境而定
#error_log  logs/error.log;
#error_log  logs/error.log  notice;
#error_log  logs/error.log  info;

#指定进程id的存储文件位置
#pid        logs/nginx.pid;

#指定一个nginx进程打开的最多文件描述符数目，受系统进程的最大打开文件数量限制
#worker_rlimit_nofile 65535

#envents 配置----------------------------------------------------------
events {
    ...
}

#http 配置-------------------------------------------------------------
http {
    ...
}

```



## 3. events 配置

```shell
events {
    #设置工作模式为epoll,除此之外还有select,poll,kqueue,rtsig和/dev/poll模式
    use epoll;
    #定义每个进程的最大连接数,受系统进程的最大打开文件数量限制
    worker_connections  1024;
}
```



## 4. http配置

```apl
http {
    #主模块指令，实现对配置文件所包含的文件的设定，可以减少主配置文件的复杂度
    include       mime.types;
    
    #核心模块指令，默认设置为二进制流，也就是当文件类型未定义时使用这种方式
    default_type  application/octet-stream;
    
    #下面代码为日志格式的设定，main为日志格式的名称，可自行设置，后面引用
	log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
	                  '$status $body_bytes_sent "$http_referer" '
	                  '"$http_user_agent" "$http_x_forwarded_for"';
	#引用日志main格式
	access_log  logs/access.log  main;

    #设置允许客户端请求的最大的单个文件字节数
    client_max_body_size 20M;
    #指定来自客户端请求头的headebuffer大小
    client_header_buffer_size  32k;
    #指定连接请求试图写入缓存文件的目录路径
    client_body_temp_path /dev/shm/client_body_temp;
    #指定客户端请求中较大的消息头的缓存最大数量和大小，目前设置为4个32KB
    large client_header_buffers 4 32k;

    #开启高效文件传输模式
    sendfile        on;
    #开启防止网络阻塞
    tcp_nopush     on;
    #开启防止网络阻塞
    tcp_nodelay    on;

    #设置客户端连接保存活动的超时时间
    #keepalive_timeout  0; # 无限时间
    keepalive_timeout  65;

    #设置客户端请求读取header超时时间
    client_header_timeout 10;
    #设置客户端请求body读取超时时间
    client_body_timeout 10;

    #HttpGZip模块配置
    #开启gzip压缩
    gzip  on;
    #设置允许压缩的页面最小字节数
    gzip_min_length 1k;
    #申请4个单位为16K的内存作为压缩结果流缓存
    gzip_buffers 4 16k;
    #设置识别http协议的版本，默认为1.1
    gzip_http_version 1.1;
    #指定gzip压缩比，1-9数字越小，压缩比越小，速度越快
    gzip_comp_level 2;
    #指定压缩的类型
    gzip_types text/plain application/x-javascript text/css application/xml;
    #让前端的缓存服务器进过gzip压缩的页面
    gzip_vary on; 
    
    # server配置
    server {
        
    }    
}

```



## 5. server 配置

```shell
server {
    #单连接请求上限次数
    keepalive_requests 120; 
    #监听端口
    listen       88;
    #监听地址，可以是ip，最好是域名
    server_name  111.222.333.123;
    #server_name  www.123.com;
    #设置访问的语言编码
    charset utf-8;
    #设置虚拟主机访问日志的存放路径及日志的格式为main
    access_log  /www/wwwlogs/111.222.333.123.log main; #响应日志
    error_log  /www/wwwlogs/111.222.333.123.log main; #错误日志
    
    #PHP-INFO-START  PHP引用配置，可以注释或修改
    include enable-php-74.conf;
    #PHP-INFO-END
    
    #REWRITE-START URL重写规则引用
    include /www/server/panel/vhost/rewrite/111.222.333.123.conf;
    #REWRITE-END
    
    #设置主机基本信息
    #请求的url过滤，正则匹配，~为区分大小写，~*为不区分大小写。
    location  ~*^.+$ {
    	#根目录
        root html;  
        #设置默认页
        index  index.html index.htm;
        #拒绝的ip,黑名单
        deny 127.0.0.1;  
        #允许的ip，白名单
        allow 172.18.5.54; 
    } 
    
    #禁止访问的文件或目录
    location ~ ^/(\.user.ini|\.htaccess|\.git|\.svn|\.project|LICENSE|README.md)
    {
        return 404;
    }
    
    #SSL证书验证目录相关设置
    location ~ \.well-known{
        allow all;
    }
    
	#图片资源配置
    location ~ .*\.(gif|jpg|jpeg|png|bmp|swf)$
    {
        expires      30d;
        error_log /dev/null;
        access_log off;
    }
    
    #网站js与css资源配置
    location ~ .*\.(js|css)?$
    {
        expires      12h;
        error_log /dev/null;
        access_log off; 
    }
    
    #访问异常页面配置
    error_page  404              /404.html;
    error_page  500 502 503 504  /50x.html;
    location = /50x.html {
		root   html;
	}
}
```

# Nginx 配置说明

## 1. alias和root的区别

> alias是一个目录别名的定义（仅能用于location上下文），root则是最上层目录的定义。

- **root**

```nginx
location ^~ /123/abc/ {
	root /data/www;
}
```

> 当请求`http://blog.xxx.com/123/abc/logo.png`时，将会返回服务器上的`/data/www/123/abc/logo.png`文件，即`/data/www+/123/abc/`



- alias

```
location ^~ /123/abc/ {
	alias /data/www;
}
```

> 当请求`http://blog.xxx.com/123/abc/logo.png`时，将会返回服务器上的`/data/www/logo.png`文件，即`/data/www`