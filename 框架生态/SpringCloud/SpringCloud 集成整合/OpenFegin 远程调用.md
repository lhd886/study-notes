# OpenFegin 远程调用

## 一、基本原理

### 1. 整体架构

```scss
@FeignClient
    ↓
JDK 动态代理
    ↓
InvocationHandler
    ↓
RequestTemplate（请求模板）
    ↓
Encoder（对象 → HTTP 请求）
    ↓
HTTP Client（OkHttp / Apache HttpClient）
    ↓
远程服务
    ↓
Decoder（HTTP 响应 → 对象）
```



### 2. 调用链

```scss
invoke()
 ↓
SynchronousMethodHandler.invoke()
 ↓
RequestTemplate（解析注解）
 ↓
Encoder（参数序列化）
 ↓
Client.execute()   ← 真正发 HTTP
 ↓
Decoder（反序列化）
 ↓
返回结果
```



## 二、基本使用

### 1. 引入依赖

```xml
<!--openfeign 远程调用-->
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-openfeign</artifactId>
</dependency>
```

### 2. 启动类添加注解

```java
@EnableFeignClients(basePackages={"com.train.content.feignclient"})
public class ContentApplication {
    public static void main(String[] args) {
        SpringApplication.run(ContentApplication.class, args);
    }
}
```

### 3. 编写Feign的客户端

- feignClient

```java
@FeignClient(value = "media-service",
             configuration = {MultipartSupportConfig.class},
             // 使用fallback定义降级类是无法拿到熔断异常,使用FallbackFactory可以拿到熔断的异常信息
             fallbackFactory = MediaServiceClientFallbackFactory.class)
public interface MediaServiceClient {

    @PostMapping(value = "/media/upload/coursefile",consumes = MediaType.MULTIPART_FORM_DATA_VALUE)
    public String upload(@RequestPart("filedata") MultipartFile filedata,
                         @RequestParam(value= "objectName",required=false) String objectName) throws IOException;

}
```

- 熔断处理

```java
@Slf4j
@Component
public class MediaServiceClientFallbackFactory implements FallbackFactory<MediaServiceClient> {
    // 拿到了熔断的异常信息throwable
    @Override
    public MediaServiceClient create(Throwable throwable) {

        return new MediaServiceClient() {
            //发生熔断上传服务调用此方法执行降级逻辑
            @Override
            public String upload(MultipartFile filedata, String objectName) throws IOException {
                log.debug("远程调用上传文件的接口发生熔断:{}",throwable.toString(),throwable);
                return null;
            }
        };
    }
}
```

### 4. 测试使用

```java
@AutoWired
UserClient userClient

public Order queryOrderById(Long orderId) {
    // 查询订单
    Order order = orderMapper.findById(orderId);
    // 用OpenFegin远程调用
    User user = userClient.findById(order.getUserId());
    order.setUser(user);
    return order;
}
```



## 三、功能配置

> 优先级：细粒度属性配置 > 细粒度代码配置 > 全局属性配置 > 全局代码配置

### 1. 允许传输文件

- 在调用远程接口的服务中添加下列的配置类

```java
@Configuration
public class MultipartSupportConfig {

    @Autowired
    private ObjectFactory<HttpMessageConverters> messageConverters;

    @Bean
    @Primary//注入相同类型的bean时优先使用
    @Scope("prototype")
    public Encoder feignEncoder() {
        return new SpringFormEncoder(new SpringEncoder(messageConverters));
    }

    //将file转为Multipart
    public static MultipartFile getMultipartFile(File file) {
        FileItem item = new DiskFileItemFactory().createItem("file", MediaType.MULTIPART_FORM_DATA_VALUE, true, file.getName());
        try (FileInputStream inputStream = new FileInputStream(file);
             OutputStream outputStream = item.getOutputStream();) {
            IOUtils.copy(inputStream, outputStream);

        } catch (Exception e) {
            e.printStackTrace();
        }
        return new CommonsMultipartFile(item);
    }
}
```



### 2. 连接池 HttpClient

> Feign底层发起http请求，依赖于其它的框架。其底层客户端实现包括：
>
> •URLConnection：默认实现，不支持连接池
>
> •Apache HttpClient ：支持连接池
>
> •OKHttp：支持连接池
>
> 因此提高Feign的性能主要手段就是使用**连接池**代替默认的URLConnection。

- 引入依赖，在使用远程调用服务上

```xml
<!--httpClient的依赖 -->
<dependency>
    <groupId>io.github.openfeign</groupId>
    <artifactId>feign-httpclient</artifactId>
</dependency>
```



- 配置连接池

```yaml
feign:
  client:
    config:
      default: # default全局的配置
        loggerLevel: BASIC # 日志级别，BASIC就是基本的请求和响应信息
  httpclient:
    enabled: true # 开启feign对HttpClient的支持
    max-connections: 200 # 最大的连接数
    max-connections-per-route: 50 # 每个路径的最大连接数
```



### 3. 自定义配置文件

> **自身有的配置**：Feign可以支持很多的自定义配置

| 类型                   | 作用             | 说明                                                   |
| ---------------------- | ---------------- | ------------------------------------------------------ |
| **feign.Logger.Level** | 修改日志级别     | 包含四种不同的级别：NONE、BASIC、HEADERS、FULL         |
| feign.codec.Decoder    | 响应结果的解析器 | http远程调用的结果做解析，例如解析json字符串为java对象 |
| feign.codec.Encoder    | 请求参数编码     | 将请求参数编码，便于通过http请求发送                   |
| feign. Contract        | 支持的注解格式   | 默认是SpringMVC的注解                                  |
| feign. Retryer         | 失败重试机制     | 请求失败的重试机制，默认是没有，不过会使用Ribbon的重试 |



> **配置文件方式**

基于配置文件修改feign的日志级别可以针对单个服务：

```yaml
feign:  
  client:
    config: 
      userservice: # 针对某个微服务的配置
        loggerLevel: FULL #  日志级别 
```

也可以针对所有服务：

```yaml
feign:  
  client:
    config: 
      default: # 这里用default就是全局配置，如果是写服务名称，则是针对某个微服务的配置
        loggerLevel: FULL #  日志级别 
```





> **Java代码方式**

也可以基于Java代码来修改日志级别，先声明一个类，然后声明一个Logger.Level的对象：

```java
public class DefaultFeignConfiguration  {
    @Bean
    public Logger.Level feignLogLevel(){
        return Logger.Level.BASIC; // 日志级别为BASIC
    }
}
```



如果要**全局生效**，将其放到启动类的@EnableFeignClients这个注解中：

```java
@EnableFeignClients(defaultConfiguration = DefaultFeignConfiguration .class) 
```



如果是**局部生效**，则把它放到对应的@FeignClient这个注解中：

```java
@FeignClient(value = "userservice", configuration = DefaultFeignConfiguration .class) 
```



### 4. GZIP压缩配置

```properties
# 配置请求GZIP压缩
feign.compression.request.enabled=true
# 配置响应GZIP压缩
feign.compression.response.enabled=true
# 配置压缩支持的MIME TYPE
feign.compression.request.mime-types=text/xml,application/xml,application/json
# 配置压缩数据大小的下限
feign.compression.request.min-request-size=2048
```



### 5. 自定义拦截器实现认证逻辑

- 创建拦截器

```java
public class FeignAuthRequestInterceptor implements RequestInterceptor {
    @Override
    public void apply(RequestTemplate template) {
        // 业务逻辑
        String access_token = UUID.randomUUID().toString();
        template.header("Authorization",access_token);
    }
}
```

- 配置方式一：java代码配置

```java
@Configuration  // 全局配置
public class FeignConfig {
    @Bean
    public Logger.Level feignLoggerLevel() {
        return Logger.Level.FULL;
    }
    /**
     * 自定义拦截器
     * @return
     */
    @Bean
    public FeignAuthRequestInterceptor feignAuthRequestInterceptor(){
        return new FeignAuthRequestInterceptor();
    }
}
```

- 配置方式二：yml配置

```yaml
feign:
  client:
    config:
      stock-service:  #对应微服务
        requestInterceptors[0]:  #配置拦截器
          com.jony.order.feigndemo.interceptor.FeignAuthRequestInterceptor
```

### 6. 超时时间配置

- **java代码配置**

```
@Configuration
public class FeignConfig {
    @Bean
    public Request.Options options() {
        return new Request.Options(5000, 10000);
    }
}
```

- **yml配置**

```yaml
feign:
  client:
    config:
      mall-order:  #对应微服务
        # 连接超时时间，默认2s
        connectTimeout: 5000
        # 请求处理超时时间，默认5s
        readTimeout: 10000
```

> **补充说明： Feign的底层用的是Ribbon，但超时时间以Feign配置为准**



### 7. 日志的配置

```yaml
feign:  
  client:
    config: 
      default: # 这里用default就是全局配置，如果是写服务名称，则是针对某个微服务的配置
        loggerLevel: FULL #  日志级别 
```

```
- NONE：不记录任何日志信息，这是默认值。
- BASIC：仅记录请求的方法，URL以及响应状态码和执行时间
- HEADERS：在BASIC的基础上，额外记录了请求和响应的头信息
- FULL：记录所有请求和响应的明细，包括头信息、请求体、元数据。
```



## 四、最佳实践

### 1.  简单方式

- 服务调用远程接口

```java
@FeignClient(value = "media-service",
        configuration = {MultipartSupportConfig.class},
        // 使用fallback定义降级类是无法拿到熔断异常,使用FallbackFactory可以拿到熔断的异常信息
        fallbackFactory = MediaServiceClientFallbackFactory.class)
public interface MediaServiceClient {

    @PostMapping(value = "/media/upload/coursefile",consumes = MediaType.MULTIPART_FORM_DATA_VALUE)
    public String upload(@RequestPart("filedata") MultipartFile filedata,
                         @RequestParam(value= "objectName",required=false) String objectName) throws IOException;

}
```

- 远程接口的实现

```java
@RestController
public class MediaFilesController {
    @Autowired
    MediaFilesService mediaFilesService;

    @ApiOperation("上传图片")
    @PostMapping(value = "/upload/coursefile",consumes = MediaType.MULTIPART_FORM_DATA_VALUE)
    public UploadFileResultVo uploadImage(@RequestPart("filedata") MultipartFile filedata,
                                          @RequestParam(value= "objectName",required=false) String objectName) throws IOException {
      	// ...代码实现省略
        return uploadFileResultVo;
    }
}
```



### 2. 继承方式

1）定义一个API接口，利用定义方法，并基于SpringMVC注解做声明。

2）Feign客户端 和 Controller  都实现该接口

![image-20210714190640857](https://minio.opentoolbox.cn/md-images/md/OpenFegin%20%E8%BF%9C%E7%A8%8B%E8%B0%83%E7%94%A8/2026_01_05_a16693.png)



### 3. 抽取方式

- 创建模块

![image-20231124210502872](https://minio.opentoolbox.cn/md-images/md/OpenFegin%20%E8%BF%9C%E7%A8%8B%E8%B0%83%E7%94%A8/2026_01_05_1d7993.png)

- 创建接口

```java
@FeignClient(value = "leadnews-article",fallback = IArticleClientFallback.class)
public interface IArticleClient {

    @PostMapping("/api/v1/article/save")
    public ResponseResult saveArticle(@RequestBody ArticleDto dto) ;

    @GetMapping("/api/v1/article/queryLikesAndConllections")
    ResponseResult queryLikesAndConllections(@RequestParam("wmUserId") Integer wmUserId, @RequestParam("beginDate") Date beginDate, @RequestParam("endDate") Date endDate);

    @PostMapping("/api/v1/article/newPage")
    PageResponseResult newPage(@RequestBody StatisticsDto dto);

    @GetMapping("/api/v1/article/findArticleConfigByArticleId/{articleId}")
    ResponseResult findArticleConfigByArticleId(@PathVariable("articleId") Long articleId);

    @PostMapping("/api/v1/article/findNewsComments")
    public PageResponseResult findNewsComments(@RequestBody ArticleCommentDto dto);

    @PostMapping("/api/v1/article/updateCommentStatus")
    public ResponseResult updateCommentStatus(@RequestBody CommentConfigDto dto);
}
```

- 实现接口

![image-20231124210730281](https://minio.opentoolbox.cn/md-images/md/OpenFegin%20%E8%BF%9C%E7%A8%8B%E8%B0%83%E7%94%A8/2026_01_05_fc0277.png)





- 引入依赖

```xml
<dependency>
    <groupId>com.lhd</groupId>
    <artifactId>omniscient-leadnews-feign-api</artifactId>
</dependency>
```

-  设置扫描包



```java
// 指定Feign应该扫描的包
@EnableFeignClients(basePackages = "cn.lhd.apis")
```

```java
// 指定需要加载的Client接口
@EnableFeignClients(clients = {UserClient.class})
```



## 五、配置熔断降级

### 1. 初始化创建



1. 定义FeignClient远程调用接口

```java
import com.contentcenter.domain.dto.user.UserDTO;
import org.springframework.cloud.openfeign.FeignClient;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
@FeignClient(name = "user-center")  // name为调用的服务模块名称
public interface UserCenterFeignClient {
    /**
     * http://user-center/users/{id}
     *
     * @param id
     * @return
     */
    @GetMapping("/users/{id}")
    UserDTO findById(@PathVariable Integer id);
}
```

2. 基本调用

```java
@Autowire
private UserCenterFeignClient userFeignClient;

@Test
public void test(){
    UserDTO userDto = userFeignClient.findById(11);
    system.out.println(JSON.toJsonString(userDto));
}
```

### 2. Feign定义熔断降级方法

#### 2.1 自定义实现 FeignClient 的接口返回

```java
@Component
public class UserCenterFeignClientFallback implements UserCenterFeignClient {
    @Override
    public UserDTO findById(Integer id) {
        UserDTO userDTO = new UserDTO();
        userDTO.setWxNickname("流控/降级返回的用户");
        return userDTO;
    }
}
```



#### 2.2 在定义Feign client 时指定 fallback 方法

```java
import com.contentcenter.domain.dto.user.UserDTO;
import org.springframework.cloud.openfeign.FeignClient;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;

@FeignClient(name = "user-center",fallback = UserCenterFeignClientFallback.class)
public interface UserCenterFeignClient {
    /**
     * http://user-center/users/{id}
     *
     * @param id
     * @return
     */
    @GetMapping("/users/{id}")
    UserDTO findById(@PathVariable Integer id);
}
```



#### 2.3 通过 FallbackFactory 工厂 实现降级

> **通过 FallbackFactory 实现的降级可以捕获 熔断的异常信息，而通过方法实现的熔断，则不能获取熔断的异常信息。所以推荐使用 FallbackFactory 进行降级实现。**

```java
import com.contentcenter.domain.dto.user.UserDTO;
import com.contentcenter.feignclient.UserCenterFeignClient;
import feign.hystrix.FallbackFactory;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Component;

@Component
@Slf4j
public class UserCenterFeignClientFallbackFactory implements FallbackFactory<UserCenterFeignClient> {
    @Override
    public UserCenterFeignClient create(Throwable cause) {
        return new UserCenterFeignClient() {　　　　     // 当 UserCenterFeignClient 有多个方法时，在这里逐个重写实现即可
            @Override
            public UserDTO findById(Integer id) {
                log.warn("远程调用被限流/降级了", cause);
                UserDTO userDTO = new UserDTO();
                userDTO.setWxNickname("流控/降级返回的用户");
                return userDTO;
            }
        };
    }
}
```

调用方式

```java
@FeignClient(name = "user-center",fallbackFactory = UserCenterFeignClientFallbackFactory.class)
```

### 3.  Feign 配合 hystrix 超时熔断配置

```yaml
feign：
  hystrix:
    enabled: true
  # 开启熔断配置
  circuitbreaker:
    enabled: true
hystrix:
  command:
    default:
      execution:
        isolation:
          thread:
            #熔断超时时间
            timeoutInMilliseconds: 1000
```