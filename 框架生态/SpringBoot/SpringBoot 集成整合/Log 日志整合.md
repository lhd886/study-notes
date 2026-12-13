# Log 日志整合

## 一、引入依赖

> 说明：Spring Boot 内置了 **SLF4J（接口） + Logback（实现）**，不需要额外引依赖，开箱即用

```xml
<dependencies>
    <!-- 日志门面，统一调用接口 -->
    <dependency>
        <groupId>org.slf4j</groupId>
        <artifactId>slf4j-api</artifactId>
    </dependency>

    <!-- 使用 log4j2 替换 logback -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-log4j2</artifactId>
    </dependency>
</dependencies>
```

 引入依赖后，需要排除依赖

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter</artifactId>
    <exclusions>
        <exclusion>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-logging</artifactId>
        </exclusion>
    </exclusions>
</dependency>
```



## 二、文件配置

### 1. 方式一：yml配置

```yaml
logging:
  level:
    root: INFO
    com.example.demo: DEBUG  # 指定包的日志级别
  file:
    name: logs/demo.log       # 输出到文件
  pattern:
    console: "%d{yyyy-MM-dd HH:mm:ss} [%thread] %-5level %logger{50} - %msg%n"
    file: "%d{yyyy-MM-dd HH:mm:ss} %-5level %logger{50} - %msg%n"
```



### 2. 方式二：logback-spring.xml

> 外部配置文件方式可以**区分不同环境、不同模块**

```xml
<configuration>

    <!-- 控制台输出的日志配置 -->
    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <encoder class="ch.qos.logback.classic.encoder.PatternLayoutEncoder">
            <pattern>%d{yyyy-MM-dd HH:mm:ss} %highlight(%-5level) %logger{36} - %msg%n</pattern>
        </encoder>
    </appender>

    <!-- 所有日志文件输出的配置 -->
    <appender name="ALL_FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>logs/app/app.log</file>
        <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
            <fileNamePattern>logs/app/app-%d{yyyy-MM-dd}.log</fileNamePattern>
            <maxHistory>30</maxHistory>
        </rollingPolicy>
        <triggeringPolicy class="ch.qos.logback.core.rolling.SizeBasedTriggeringPolicy">
            <maxFileSize>10MB</maxFileSize>
        </triggeringPolicy>
        <encoder>
            <pattern>%d{yyyy-MM-dd HH:mm:ss} %-5level %logger{36} - %msg%n</pattern>
        </encoder>
    </appender>

    <!-- 错误日志文件输出的配置 -->
    <appender name="ERROR_FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>logs/error/error.log</file>
        <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
            <fileNamePattern>logs/error/error-%d{yyyy-MM-dd}.log</fileNamePattern>
            <maxHistory>30</maxHistory>
        </rollingPolicy>
        <triggeringPolicy class="ch.qos.logback.core.rolling.SizeBasedTriggeringPolicy">
            <maxFileSize>10MB</maxFileSize>
        </triggeringPolicy>
        <encoder>
            <pattern>%d{yyyy-MM-dd HH:mm:ss} %-5level %logger{36} - %msg%n</pattern>
        </encoder>
        <filter class="ch.qos.logback.classic.filter.ThresholdFilter">
            <level>ERROR</level>
        </filter>
    </appender>

    <!-- 设置根日志级别为INFO，并将日志输出到CONSOLE -->
    <root level="INFO">
        <appender-ref ref="CONSOLE"/>
        <appender-ref ref="ALL_FILE"/>
        <appender-ref ref="ERROR_FILE"/>
    </root>

</configuration>

```



## 三、日志打印

### 1. 创建注解

```java
import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

/**
 * 接口请求日志注解
 *
 * @author lhd
 */
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface ApiLog {

    // 接口描述
    String value() default "";

    // 是否为异步处理接口日志
    boolean async() default false;
}
```





### 2. 创建AOP

```java
import cn.hutool.json.JSONUtil;
import com.app.boot.util.IpUtil;
import org.aspectj.lang.ProceedingJoinPoint;
import org.aspectj.lang.annotation.Around;
import org.aspectj.lang.annotation.Aspect;
import org.aspectj.lang.reflect.MethodSignature;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Component;
import org.springframework.web.context.request.RequestContextHolder;
import org.springframework.web.context.request.ServletRequestAttributes;
import org.springframework.web.multipart.MultipartFile;
import org.springframework.web.util.ContentCachingRequestWrapper;

import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import java.lang.reflect.Method;
import java.util.Arrays;
import java.util.Enumeration;
import java.util.Map;
import java.util.concurrent.*;

/**
 * 接口请求日志
 *
 * @author lhd
 */

@Aspect
@Component
public class ApiLogAspect {
    private static final Logger logger = LoggerFactory.getLogger(ApiLogAspect.class);

    // 线程池用于异步处理日志，避免阻塞
    private static final ExecutorService logExecutor = new ThreadPoolExecutor(
        2,
        5,
        60L, TimeUnit.SECONDS,
        new LinkedBlockingQueue<>(100),
        new ThreadFactory() {
            private int count = 0;
            @Override
            public Thread newThread(Runnable r) {
                Thread thread = new Thread(r, "api-log-thread-" + count++);
                thread.setDaemon(true); // 守护线程，应用退出时自动关闭
                return thread;
            }
        },
        // 当队列满时，让提交任务的线程执行任务，避免日志丢失
        new ThreadPoolExecutor.CallerRunsPolicy()
    );

    @Around("@annotation(com.app.boot.config.log.ApiLog) || " +
            "@annotation(org.springframework.web.bind.annotation.PostMapping) || " +
            "@annotation(org.springframework.web.bind.annotation.GetMapping)")
    public Object logAround(ProceedingJoinPoint joinPoint) throws Throwable {
        ServletRequestAttributes attributes = (ServletRequestAttributes) RequestContextHolder.getRequestAttributes();
        if (attributes == null) {
            return joinPoint.proceed();
        }

        HttpServletRequest request = attributes.getRequest();
        MethodSignature signature = (MethodSignature) joinPoint.getSignature();
        Method method = signature.getMethod();

        // 构建请求日志基础信息
        StringBuilder requestLog = buildRequestLog(request, method, joinPoint);

        // 记录开始时间
        long startTime = System.currentTimeMillis();
        Object result = null;
        Throwable throwable = null;

        try {
            // 执行目标方法
            result = joinPoint.proceed();
        } catch (Throwable t) {
            throwable = t;
            throw t;
        } finally {
            // 计算耗时
            long costTime = System.currentTimeMillis() - startTime;

            // 判断是否为需要异步处理的特殊接口
            if (isAsyncLogRequired(request, method, joinPoint)) {
                // 异步处理日志，避免阻塞
                asyncLog(requestLog, result, throwable, costTime);
            } else {
                // 同步处理普通接口日志
                syncLog(requestLog, result, throwable, costTime);
            }
        }

        return result;
    }


    /**
     * 判断是否需要异步处理日志
     */
    private boolean isAsyncLogRequired(HttpServletRequest request, Method method, ProceedingJoinPoint joinPoint) {
        // 1. 判断是否为文件上传请求
        String contentType = request.getContentType();
        if (contentType != null && contentType.contains("multipart/form-data")) {
            return true;
        }

        // 2. 判断是否为流式响应
        Class<?> returnType = method.getReturnType();
        if (method.getReturnType().equals(void.class)
            || method.getReturnType().getName().contains("Stream")
            || method.getReturnType().getName().contains("Flux")
            || method.getReturnType().getName().contains("Mono")) {
            return true;
        }

        // 3. 判断参数中是否有MultipartFile（文件上传）
        Object[] args = joinPoint.getArgs();
        for (Object arg : args) {
            if (arg instanceof MultipartFile ||
                (arg != null && arg.getClass().isArray() &&
                 MultipartFile.class.isAssignableFrom(arg.getClass().getComponentType()))) {
                return true;
            }
        }

        // 4. 可以注解进行判断
        if (method.isAnnotationPresent(ApiLog.class)) {
            ApiLog apiLog = method.getAnnotation(ApiLog.class);
            return apiLog.async();
        }

        return false;
    }

    /**
     * 构建请求日志信息
     */
    private StringBuilder buildRequestLog(HttpServletRequest request, Method method, ProceedingJoinPoint joinPoint) {
        StringBuilder requestLog = new StringBuilder();
        requestLog.append("\n======================== Request Start ========================\n");

        // 记录请求方法和 URL
        requestLog.append("HTTP Method:\t").append(request.getMethod());
        requestLog.append("\nClass Method:\t").append(method.getDeclaringClass().getSimpleName())
            .append(".").append(method.getName());
        requestLog.append("\nURL:\t").append(request.getRequestURL().toString());
        requestLog.append("\nIP:\t\t").append(IpUtil.getIpAddr(request));

        // 记录请求头
        Enumeration<String> headerNames = request.getHeaderNames();
        while (headerNames.hasMoreElements()) {
            String headerName = headerNames.nextElement();
            // 跳过可能包含敏感信息的头
            if (!"Authorization".equalsIgnoreCase(headerName) &&
                !"Cookie".equalsIgnoreCase(headerName) &&
                !headerName.toLowerCase().contains("token")) {
                requestLog.append("\nHeader:\t").append(headerName).append(" = ").append(request.getHeader(headerName));
            }
        }

        // 记录请求参数（对于文件上传不记录文件内容）
        requestLog.append("\nRequest Args:\t");
        if (isMultipartRequest(request)) {
            requestLog.append("[文件上传请求，省略具体文件内容]");
        } else {
            // 记录请求参数（区分query和body参数）
            requestLog.append("\nRequest Parameters:\t");

            // 1. 记录Query参数
            Map<String, String[]> queryParams = request.getParameterMap();
            if (!queryParams.isEmpty()) {
                requestLog.append("\nQuery Parameters:\t");
                StringBuilder queryLog = new StringBuilder();
                for (Map.Entry<String, String[]> entry : queryParams.entrySet()) {
                    if (queryLog.length() > 0) {
                        queryLog.append(", ");
                    }
                    // 过滤敏感参数
                    String key = entry.getKey();
                    String value = isSensitiveParam(key) ? "***" : String.join(",", entry.getValue());
                    queryLog.append(key).append("=").append(value);
                }
                requestLog.append(queryLog).append("\n");
            }

            // 2. 记录Body参数（需处理不同Content-Type）
            try {
                String contentType = request.getContentType();
                if (contentType != null) {
                    // 对于JSON类型的请求体
                    if (contentType.contains("application/json") && !isMultipartRequest(request)) {
                        // 使用ContentCachingRequestWrapper包装请求以支持重复读取
                        ContentCachingRequestWrapper wrapper =
                            (request instanceof ContentCachingRequestWrapper) ?
                            (ContentCachingRequestWrapper) request :
                        new ContentCachingRequestWrapper(request);

                        byte[] content = wrapper.getContentAsByteArray();
                        if (content.length > 0) {
                            String body = new String(content, wrapper.getCharacterEncoding());
                            // 过滤敏感字段
                            String filteredBody = filterSensitiveData(body);
                            // 限制日志长度，避免过大的请求体
                            if (filteredBody.length() > 2048) {
                                filteredBody = filteredBody.substring(0, 2048) + "... [内容过长，已截断]";
                            }
                            requestLog.append("\nBody (JSON): ").append(filteredBody);
                        }
                    }
                    // 对于表单类型的请求体
                    else if (contentType.contains("application/x-www-form-urlencoded") &&
                             !isMultipartRequest(request) &&
                             "POST".equalsIgnoreCase(request.getMethod())) {
                        // 已经通过getParameterMap获取，这里不再重复记录
                    }
                    // 对于文件上传请求
                    else if (isMultipartRequest(request)) {
                        requestLog.append("\nBody: [文件上传请求，包含 ").append(getMultipartFileCount(joinPoint)).append(" 个文件]");
                    }
                }
            } catch (Exception e) {
                requestLog.append("\nBody: [获取请求体失败: ").append(e.getMessage()).append("]");
            }
        }
        requestLog.append("\n");

        return requestLog;
    }

    /**
     * 同步记录日志
     */
    private void syncLog(StringBuilder requestLog, Object result, Throwable throwable, long costTime) {
        if (throwable != null) {
            logger.error("{}\n======================== Request Error ========================\nException : {}\nCost Time : {} ms\n======================== Request End ========================",
                         requestLog, throwable.getMessage(), costTime);
        } else {
            String responseJson = "";
            try {
                // 对于大对象或流，不打印详细响应
                if (result != null && !(result instanceof HttpServletResponse) &&
                    !result.getClass().getName().contains("Stream") &&
                    !result.getClass().getName().contains("Flux") &&
                    !result.getClass().getName().contains("Mono")) {
                    responseJson = JSONUtil.toJsonPrettyStr(result);
                } else {
                    responseJson = "[流式响应或大对象，省略详细内容]";
                }
            } catch (Exception e) {
                responseJson = "[响应序列化失败]";
            }
            logger.info("{}\n======================== Response ========================\nResponse Args : {}\nCost Time : {} ms\n======================== Request End ========================\n",
                        requestLog.toString(), responseJson, costTime);
        }
    }

    /**
     * 异步记录日志
     */
    private void asyncLog(StringBuilder requestLog, Object result, Throwable throwable, long costTime) {
        // 注意：这里需要捕获可能的异常，避免影响主流程
        try {
            // 复制日志内容，避免线程安全问题
            String logContent = requestLog.toString();
            // 对于结果，如果是流或大对象，不传递原始对象，只记录类型
            String resultType = result != null ? result.getClass().getSimpleName() : "null";

            logExecutor.submit(() -> {
                try {
                    if (throwable != null) {
                        logger.error("{}\n======================== Request Error ========================\nException : {}\nCost Time : {} ms\n======================== Request End ========================",
                                     logContent, throwable.getMessage(), costTime);
                    } else {
                        logger.info("{}\n======================== Response ========================\nResponse Type : {}\nCost Time : {} ms\n======================== Request End ========================\n",
                                    logContent, resultType, costTime);
                    }
                } catch (Exception e) {
                    // 记录日志自身的异常，但不影响主流程
                    logger.error("异步记录日志失败", e);
                }
            });
        } catch (Exception e) {
            // 提交异步任务失败时，降级为同步记录
            logger.warn("提交异步日志任务失败，将使用同步方式记录", e);
            syncLog(requestLog, result, throwable, costTime);
        }
    }

    /**
     * 判断是否为multipart请求（文件上传）
     */
    private boolean isMultipartRequest(HttpServletRequest request) {
        String contentType = request.getContentType();
        return contentType != null && contentType.startsWith("multipart/");
    }

    /**
     * 判断是否为敏感参数
     */
    private boolean isSensitiveParam(String paramName) {
        if (paramName == null) return false;
        String lowerParam = paramName.toLowerCase();
        // 敏感参数列表，可根据实际需求扩展
        return lowerParam.contains("password") ||
            lowerParam.contains("pwd") ||
            lowerParam.contains("secret") ||
            lowerParam.contains("token") ||
            lowerParam.contains("auth") ||
            lowerParam.contains("credit") ||
            lowerParam.contains("card");
    }

    /**
     * 过滤JSON中的敏感数据
     */
    private String filterSensitiveData(String json) {
        if (json == null || json.isEmpty()) return json;

        try {
            // 简单处理：替换敏感字段值为***
            for (String sensitive : Arrays.asList("password", "pwd", "secret", "token", "auth")) {
                json = json.replaceAll("\"" + sensitive + "\":\"[^\"]*\"", "\"" + sensitive + "\":\"***\"");
                json = json.replaceAll("\"" + sensitive + "\":\\w+", "\"" + sensitive + "\":\"***\"");
            }
            return json;
        } catch (Exception e) {
            // 处理失败时返回原始数据，避免日志记录出错
            return json;
        }
    }

    /**
     * 获取上传文件数量
     */
    private int getMultipartFileCount(ProceedingJoinPoint joinPoint) {
        Object[] args = joinPoint.getArgs();
        int count = 0;

        for (Object arg : args) {
            if (arg instanceof MultipartFile) {
                count++;
            } else if (arg != null && arg.getClass().isArray() &&
                       MultipartFile.class.isAssignableFrom(arg.getClass().getComponentType())) {
                count += ((Object[]) arg).length;
            }
        }

        return count;
    }
}

```





