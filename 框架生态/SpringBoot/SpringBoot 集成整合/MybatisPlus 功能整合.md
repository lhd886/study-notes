# MybatisPlus 功能整合

> 官方地址：[MyBatis-Plus 🚀 为简化开发而生](https://baomidou.com/)
>

## 一、引入依赖

- springboot2

```xml
<!-- mybatis-plus -->
<dependency>
    <groupId>com.baomidou</groupId>
    <artifactId>mybatis-plus-boot-starter</artifactId>
    <version>3.5.14</version>
</dependency>
```

- springboot3

> 版本 `3.5.9+` 插件部分开始修改为可选依赖，根据自行项目选取对应插件支持模块。

```xml
<!-- mybatis-plus -->
<dependency>
    <groupId>com.baomidou</groupId>
    <artifactId>mybatis-plus-spring-boot3-starter</artifactId>
    <version>3.5.14</version>
</dependency>

<!-- mybatis-plus sq解析(包含分页插件) -->
<dependency>
    <groupId>com.baomidou</groupId>
    <artifactId>mybatis-plus-jsqlparser</artifactId>
    <version>3.5.14</version>
</dependency>
```



## 二、配置文件

```yaml
# mybatis-plus
mybatis-plus:
  mapper-locations: classpath*:mapper/xml/**/*Mapper.xml
  type-aliases-package: com.simple.boot.modules.*.entity
  global-config:
    db-config:
      id-type: assign_id
  configuration:
    auto-mapping-behavior: full
    map_underscore_to_camel_case: true
    log-impl: org.apache.ibatis.logging.slf4j.Slf4jImpl #开启sql日志
```



## 三、配置类

```java
import com.baomidou.mybatisplus.annotation.DbType;
import com.baomidou.mybatisplus.extension.plugins.MybatisPlusInterceptor;
import com.baomidou.mybatisplus.extension.plugins.inner.OptimisticLockerInnerInterceptor;
import com.baomidou.mybatisplus.extension.plugins.inner.PaginationInnerInterceptor;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class MybatisPlusConfig {

    @Bean
    public MybatisPlusInterceptor mybatisPlusInterceptor(){
        MybatisPlusInterceptor interceptor = new MybatisPlusInterceptor();

        //添加分页插件 DbType.MYSQL指定分页类型
        PaginationInnerInterceptor paginationInnerInterceptor = new PaginationInnerInterceptor();
        paginationInnerInterceptor.setOverflow(true);
        paginationInnerInterceptor.setDbType(DbType.MYSQL);
        paginationInnerInterceptor.setMaxLimit(10000L);
        interceptor.addInnerInterceptor(paginationInnerInterceptor);

        //添加乐观锁插件
        interceptor.addInnerInterceptor(new OptimisticLockerInnerInterceptor());
        return interceptor;
    }
}

```



