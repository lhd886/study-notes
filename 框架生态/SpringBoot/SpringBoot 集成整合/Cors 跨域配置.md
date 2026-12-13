#  Cors 跨域配置

## 1.  CorsFilter实现全局跨域配置

```java
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.cors.CorsConfiguration;
import org.springframework.web.cors.UrlBasedCorsConfigurationSource;
import org.springframework.web.filter.CorsFilter;

@Configuration
public class CustomCorsConfiguration {

    // 导入Cors的过滤器,在配置文件中进行配置
    @Bean
    public CorsFilter corsFilter(){

        // 初始化cors配置对象
        CorsConfiguration configuration = new CorsConfiguration();

        // 设置允许跨域的域名,如果允许携带cookie的话,路径就不能写*号, *表示所有的域名都可以跨域访问
        configuration.addAllowedOrigin("http://127.0.0.1:5500");
        // 设置跨域访问可以携带cookie
        configuration.setAllowCredentials(true);
        // 允许所有的请求方法 ==> GET POST PUT Delete
        configuration.addAllowedMethod("*");
        // 允许携带任何头信息
        configuration.addAllowedHeader("*");

        // 初始化cors配置源对象
        UrlBasedCorsConfigurationSource configurationSource = new UrlBasedCorsConfigurationSource();

        // 给配置源对象设置过滤的参数
        // 参数一: 过滤的路径 == > 所有的路径都要求校验是否跨域
        // 参数二: 配置类
        configurationSource.registerCorsConfiguration("/**", configuration);

        // 返回配置好的过滤器
        return new CorsFilter(configurationSource);
    }
}

```



## 2. 重写WebMvcConfigurer实现全局跨域配置

> `allowedOrigins("*")` 在 SpringBoot 3.x 里不允许和 `allowCredentials(true)` 一起用

```java
@Configuration
public class CorsConfig implements WebMvcConfigurer {

    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/**")
            // 设置允许跨域请求的域名
            .allowedOriginPatterns("*")
            // 是否发送Cookie
            .allowCredentials(true)
            // 放行哪些原始域
            .allowedOrigins("*")
            // 放行哪些请求方式
            .allowedMethods("GET", "POST", "PUT", "DELETE")
            // 设置允许的header属性
            .allowedHeaders("*")
            // 暴露哪些头部信息
            .exposedHeaders("*")
            // 跨域允许时间
            .maxAge(3600);
    }
}

```



## 3. @CrossOrigin 局部方法跨域

- 在**控制器(类上)**上使用注解`@CrossOrigin`,**表示该类的所有方法允许跨域**。

```java
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.*;

import java.util.HashMap;
import java.util.Map;

@Controller
@RequestMapping("/test8")
@CrossOrigin(origins = "http://127.0.0.1:5500")
public class TestController {
    
    @PostMapping("/CORS_Test")
    @ResponseBody
    public Map<String, String> groupSequenceProvider(@RequestBody Test8Form form) {

        HashMap<String, String> map = new HashMap<>();
        map.put("idFromWeb", form.getId());
        map.put("nameFromWeb", form.getName());

        return map;
    }
}	

```

- 在**方法上**使用注解`@CrossOrigin`,**仅允许该方法跨域**。

```java
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.*;

import java.util.HashMap;
import java.util.Map;

@Controller
@RequestMapping("/test8")
public class Test8Controller {

    @CrossOrigin(origins = "http://127.0.0.1:5500")
    @PostMapping("/CORS_Test")
    @ResponseBody
    public Map<String, String> groupSequenceProvider(@RequestBody Test8Form form) {

        HashMap<String, String> map = new HashMap<>();
        map.put("idFromWeb", form.getId());
        map.put("nameFromWeb", form.getName());

        return map;
    }
}

```

