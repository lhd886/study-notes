# Nginx 第三方认证

> 使用场景：
>
> 当需要第三方的认证信息（例如 token），来请求系统时，可以通过nainx转接认证，下面时流程
>
> 1. 第三方请求通过nginx
> 2. nginx将第三方的认证信息转发的认证接口 auth_request /nginxAuthToken;
> 3. 认证接口：判断第三方的认证信息是否正确，正确的情况下就会将本系统的认证标识注入header，然后正常请求到本系统。 

```nginx
worker_processes  1;

events {
    worker_connections  1024;
}


http {
    include       mime.types;
    default_type  application/octet-stream;


    sendfile        on;
    keepalive_timeout  65;


    server {
        listen       80;
        server_name  127.0.0.1;

        location /bee-smart-building/ {
            set $systemcode $http_source_system;
            # 认证路径
            auth_request /nginxAuthToken;
            # 将子请求头中的jeecgToken赋予给变量$jeecgtoken
            auth_request_set $jeecgtoken $sent_http_jeecgToken;
            # 将变量$jeecgtoken赋予给主请求
            proxy_set_header 'X-Auth-Token' $jeecgtoken;
            # 主请求的代理路径
            proxy_pass http://127.0.0.1:8881/bee-smart-building/;
            # proxy_pass http://mfsl.com.cn:9012/;
            client_max_body_size 10250m;
            proxy_read_timeout 600;
            keepalive_timeout 600;
        }

        location ~/(nginxAuthToken) {
            internal;
            # proxy_pass http://192.168.2.245:8880/bee-smart-building/$1;
            proxy_pass http://127.0.0.1:8881/bee-smart-building/auth/$1;
            proxy_connect_timeout 30s;
            proxy_read_timeout 60s;
            # 将主请求头的Project-Id放进子请求头中的Project-Id
            proxy_set_header 'Project-Id' $http_project_id;
            # 与上同理
            proxy_set_header 'Authorization' $http_authorization;
        }

        error_page   500 502 503 504  /50x.html;
        location = /50x.html {
            root   html;
        }
    }

}

```

