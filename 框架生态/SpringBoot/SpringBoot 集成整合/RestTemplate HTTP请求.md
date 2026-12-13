# RestTemplate HTTP请求

> **注意**：从 **Spring 5.0 开始，`RestTemplate` 已经进入维护模式（maintenance mode）**，官方推荐的替代方案是使用 **`WebClient`（来自 Spring WebFlux）**

## 一、引入依赖

```xml
<!-- Spring Web 依赖 RestTemplate 包含在其中-->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
<!--  Apache HttpClient 兼容Spring Boot 3.x-->
<dependency>
    <groupId>org.apache.httpcomponents.client5</groupId>
    <artifactId>httpclient5</artifactId>
</dependency>
<!--  Apache HttpClient 兼容Spring Boot 2.x-->
<dependency>
    <groupId>org.apache.httpcomponents</groupId>
    <artifactId>httpclient</artifactId>
    <version>4.5.14</version>
</dependency>
```



## 二、配置类

### 1. 基础配置

```java
@Configuration
public class RestTemplateConfig {

    @Resource
    private Environment environment;

    /**
     * RestTemplate bean
     */
    @Bean
    public RestTemplate restTemplate() throws KeyStoreException, NoSuchAlgorithmException, KeyManagementException {
        // 创建RestTemplate并设置请求工厂
        RestTemplate restTemplate = new RestTemplate(httpRequestFactory());

        // 设置错误处理器，可以自定义
        restTemplate.setErrorHandler(new ExtractingResponseErrorHandler());

        // 配置消息转换器
        configureMessageConverters(restTemplate);

        // 添加拦截器（如日志、认证等）
        addInterceptors(restTemplate);

        return restTemplate;
    }

    /**
     * 配置HTTP请求工厂，包含连接池和超时设置
     */
    private ClientHttpRequestFactory httpRequestFactory() throws KeyStoreException, NoSuchAlgorithmException, KeyManagementException {
        String[] activeProfiles = environment.getActiveProfiles();
        boolean isProd = false;
        for (String profile : activeProfiles) {
            if ("prod".equals(profile)) {
                isProd = true;
                break;
            }
        }

        // 1. 创建 SSL 上下文，信任所有证书（可根据需要替换为更严格的策略）
        SSLContext sslContext = SSLContexts.custom()
            .loadTrustMaterial(null, isProd ? null : TrustAllStrategy.INSTANCE)
            .build();
        SSLConnectionSocketFactory sslSocketFactory = new SSLConnectionSocketFactory(sslContext);

        // 2. 注册连接协议
        Registry<ConnectionSocketFactory> socketFactoryRegistry = RegistryBuilder.<ConnectionSocketFactory>create()
            .register("http", PlainConnectionSocketFactory.getSocketFactory())
            .register("https", sslSocketFactory)
            .build();

        // 3. 配置连接池
        PoolingHttpClientConnectionManager connectionManager = new PoolingHttpClientConnectionManager(socketFactoryRegistry);
        // 连接池最大连接数
        connectionManager.setMaxTotal(50);
        // 每个路由默认最大连接数
        connectionManager.setDefaultMaxPerRoute(20);

        // 4. 配置HttpClient
        CloseableHttpClient httpClient = HttpClients.custom()
            .setConnectionManager(connectionManager)
            // 定时清理空闲连接 springboot 3.x
            .evictIdleConnections(TimeValue.ofSeconds(30))
            // 定时清理空闲连接 springboot 2.x
            //.evictIdleConnections(30, TimeUnit.SECONDS)
            // 清理过期连接
            .evictExpiredConnections()
            .build();

        // 5. 创建HTTP请求工厂并设置超时
        HttpComponentsClientHttpRequestFactory requestFactory = new HttpComponentsClientHttpRequestFactory(httpClient);
        // 连接超时时间(毫秒)
        requestFactory.setConnectTimeout(10000);
        // 从连接池获取连接的超时时间(毫秒)
        requestFactory.setConnectionRequestTimeout(5000);
        // 数据读取超时时间(毫秒)
        requestFactory.setReadTimeout(30000);
        return requestFactory;
    }
}

```



### 2.   添加拦截器

- 配置类添加方法

```java
/**
 * 添加拦截器，可用于日志记录、添加公共请求头、认证等
 */
private void addInterceptors(RestTemplate restTemplate) {
    List<ClientHttpRequestInterceptor> interceptors = new ArrayList<>();

    // 添加日志拦截器（可自定义实现）
    interceptors.add(new RestTemplateLoggingInterceptor());

    // 可添加认证拦截器、追踪拦截器等
    // interceptors.add(new AuthInterceptor());
    // interceptors.add(new TraceIdInterceptor());

    restTemplate.setInterceptors(interceptors);
}
```



- 实现日志拦截器

```java
/**
 * RestTemplate日志拦截器
 */
@Slf4j
public class RestTemplateLoggingInterceptor implements ClientHttpRequestInterceptor {

    // 最大日志记录长度
    private static final int MAX_BODY_LOG_LENGTH = 4096;

    @Override
    public ClientHttpResponse intercept(HttpRequest request, byte[] body, ClientHttpRequestExecution execution) throws IOException {
        String requestBody = getRequestBody(request, body);
        ClientHttpResponse response = null;
        try {
            response = execution.execute(request, body);
        } catch (IOException e) {
            log.error("=========>[RestTemplate] Request exception! \nURL: {}\n,Request Method: {}\n, Request Headers: {}\n, Request Body: {}\n, Exception Message\n: {}",
                      request.getURI(), request.getMethod(), request.getHeaders(), requestBody, e.getMessage());
            throw e;
        }
        String responseBody = getResponseBody(response);

        // 记录日志
        log.info("=========>[RestTemplate] Request successful! \nURL: {}\n,请求方法: {}\n, 请求Headers: {}\n, 请求Body: {}\n, 响应Headers: {}\n, 响应Body: {}\n",
                 request.getURI(), request.getMethod(), request.getHeaders(), requestBody, response.getHeaders(), responseBody);
        return response;
    }

    private String getRequestBody(HttpRequest request, byte[] body) {
        String bodyStr = "";
        if (body != null && body.length > 0) {
            if (isTextContent(request.getHeaders().getContentType() != null ? request.getHeaders().getContentType().toString() : null)) {
                bodyStr = new String(body, StandardCharsets.UTF_8);
                bodyStr = truncateIfTooLong(bodyStr);
            } else {
                bodyStr = "...(非文本内容)";
            }
        }
        return bodyStr;
    }

    private String getResponseBody(ClientHttpResponse response) throws IOException {
        String bodyStr = "";
        if (isTextContent(response.getHeaders().getContentType() != null ? response.getHeaders().getContentType().toString() : null)) {
            byte[] bodyBytes = StreamUtils.copyToByteArray(response.getBody());
            bodyStr = new String(bodyBytes, StandardCharsets.UTF_8);
            bodyStr = truncateIfTooLong(bodyStr);
        } else {
            bodyStr = "...(非文本内容)";
        }

        return bodyStr;
    }

    private boolean isTextContent(String contentType) {
        if (contentType == null) return false;
        return contentType.startsWith("text")
            || contentType.contains("json")
            || contentType.contains("xml")
            || contentType.contains("html")
            || contentType.contains("x-www-form-urlencoded");
    }

    private String truncateIfTooLong(String text) {
        if (text.length() > MAX_BODY_LOG_LENGTH) {
            return text.substring(0, MAX_BODY_LOG_LENGTH) + "...(内容过长已截断)";
        }
        return text;
    }
}
```



### 3.  配置消息转换器

- 配置类添加方法

```java
/**
 * 配置消息转换器，优化JSON和字符串处理
 */
private void configureMessageConverters(RestTemplate restTemplate) {
    List<HttpMessageConverter<?>> messageConverters = new ArrayList<>();

    // 配置字符串转换器，使用UTF-8编码
    StringHttpMessageConverter stringConverter = new StringHttpMessageConverter(StandardCharsets.UTF_8);
    messageConverters.add(stringConverter);

    // 配置JSON转换器
    MappingJackson2HttpMessageConverter jsonConverter = new MappingJackson2HttpMessageConverter();
    messageConverters.add(jsonConverter);

    restTemplate.setMessageConverters(messageConverters);
}
```



## 三、工具类

```java
import com.fasterxml.jackson.databind.ObjectMapper;
import lombok.extern.slf4j.Slf4j;
import org.springframework.http.HttpEntity;
import org.springframework.http.HttpHeaders;
import org.springframework.http.HttpMethod;
import org.springframework.http.ResponseEntity;
import org.springframework.stereotype.Component;
import org.springframework.web.client.RestClientException;
import org.springframework.web.client.RestTemplate;

import java.util.Map;

/**
 * RestTemplate工具类
 *
 * @author lhd
 */

@Slf4j
@Component
public class RestTemplateUtil {

    private static RestTemplate restTemplate;
    private static ObjectMapper objectMapper;

    public RestTemplateUtil(RestTemplate restTemplate, ObjectMapper objectMapper) {
        RestTemplateUtil.restTemplate = restTemplate;
        RestTemplateUtil.objectMapper = objectMapper;
    }

    public static <T> T doApi(String url, HttpMethod httpMethod, HttpHeaders headers, Map<String, String> params, Object body, Class<T> responseType) {
        if (httpMethod == null) {
            throw new IllegalArgumentException("[RestTemplateUtil] httpMethod cannot be null");
        }

        if (headers == null) {
            headers = new HttpHeaders();
            headers.add("Content-Type", "application/json");
        }

        String fullUrl = splicingUrl(url, params);
        HttpEntity<Object> httpEntity = null;
        if (body == null) {
            httpEntity = new HttpEntity<>(headers);
        } else {
            httpEntity = new HttpEntity<>(body, headers);
        }

        ResponseEntity<String> responseEntity = null;
        try {
            if (params == null || params.isEmpty()) {
                responseEntity = restTemplate.exchange(fullUrl, httpMethod, httpEntity, String.class);
            } else {
                responseEntity = restTemplate.exchange(fullUrl, httpMethod, httpEntity, String.class, params);
            }
        } catch (RestClientException e) {
            log.error("\n=========================【RestTemplateUtil 请求出现异常】=========================\n" +
                      "【Request Url】：{}\n" +
                      "【Request Headers】：{}\n" +
                      "【Request Parameters】：{}\n" +
                      "【Request Body】：{}\n" +
                      "【Exception Message】：{}\n" +
                      "====================================================================================\n",
                      fullUrl, headers, params, body, e.getMessage());
            throw e;
        }

        // 输出日志
        log.debug("\n=========================【RestTemplateUtil 请求成功】=========================\n" +
                  "【Request Url】：{}\n" +
                  "【Request Headers】：{}\n" +
                  "【Request Parameters】：{}\n" +
                  "【Request Body】：{}\n" +
                  "【Response Status】：{}\n" +
                  "【Response Headers】：{}\n" +
                  "【Response Body】：{}\n" +
                  "====================================================================================\n",
                  fullUrl, headers, params, body, responseEntity.getStatusCode(), responseEntity.getHeaders(), responseEntity.getBody());


        if (responseEntity.getStatusCode().is2xxSuccessful()) {
            return objectMapper.convertValue(responseEntity.getBody(), responseType);
        } else {
            throw new RuntimeException("请求失败");
        }
    }

    public static <T> T get(String url, Map<String, String> params, HttpHeaders headers, Class<T> responseType) {
        return doApi(url, HttpMethod.GET, headers, params, null, responseType);
    }

    public static <T> T post(String url, Object body, HttpHeaders headers, Class<T> responseType) {
        return doApi(url, HttpMethod.POST, headers, null, body, responseType);
    }

    /**
     * 拼接参数
     *
     * @param url    url
     * @param params 路径参数
     * @return 拼接后的url
     */
    public static String splicingUrl(String url, Map<String, String> params) {
        if (params == null || params.isEmpty()) {
            return url;
        }

        // 拼接参数，生成url
        StringBuilder stringBuilder = new StringBuilder(url);
        stringBuilder.append("?_t=").append(System.currentTimeMillis());
        for (Map.Entry<String, ?> entry : params.entrySet()) {
            if (entry.getValue() != null) {
                stringBuilder.append("&").append(entry.getKey()).append("={").append(entry.getKey()).append("}");
            }
        }
        return stringBuilder.toString();
    }

}
```

