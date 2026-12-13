#  Swagger 功能整合

## 一、整合配置

### 1. 引入依赖

```xml
<!-- Springdoc OpenAPI3 (Swagger UI) -->
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>2.7.0</version> <!-- 建议用最新稳定版本 -->
</dependency>

<!-- Knife4j UI 增强 -->
<dependency>
    <groupId>com.github.xiaoymin</groupId>
    <artifactId>knife4j-openapi3-spring-boot-starter</artifactId>
    <version>4.5.0</version> <!-- 对应 springdoc 3.x 适配 -->
</dependency>
```

> Spring Boot 2.7.x → 用 springdoc `1.7.x` + knife4j `4.x`
>
> Spring Boot 3.x → 用 springdoc `2.x` + knife4j `4.x`

### 2. 配置文件

```yml
springdoc:
  api-docs:
    enabled: true  # 是否启用接口文档
    path: /v3/api-docs
  swagger-ui:
    enabled: true
    path: /swagger-ui.html   # Swagger UI 访问路径
  group-configs:
    - group: default
      paths-to-match: /api/**
      packages-to-scan: com.example.demo.controller

knife4j:
  enable: true
  setting:
    language: zh_cn  # Knife4j 中文支持
```





## 二、常用注解

### 1. swagger2

- **Controller类**

> - `@Api(tags = "用户管理", description = "用户相关接口")`
>    用在 **Controller 类上**，给接口分组和添加描述。
>
> - `@ApiOperation(value = "获取用户详情", notes = "根据ID获取用户详细信息")`描述接口的功能和备注
>
> - `@ApiImplicitParams({...})` + `@ApiImplicitParam(...)`
>    描述参数（适合非 `@RequestParam`、`@PathVariable` 的情况，或复杂参数说明
>
>   ```java
>   @ApiImplicitParams({
>       @ApiImplicitParam(name = "id", value = "用户ID", required = true, dataType = "Long", paramType = "query")
>   })
>   ```
>
> - `@ApiParam(value = "用户名", required = true)`
>    用在方法参数上，描述单个参数。

```java
@Api(tags = "用户管理", description = "用户相关接口")
public class UserController {

    @Resource
    private UserService userService;

    @ApiOperation(value = "获取用户详情", notes = "获取用户详细信息")
    @GetMapping("/detail")
    public String detail(@ApiParam(value = "用户ID", required = true) String id) {
        return BaseResult.success(userService.detail());
    }
    
}
```

- 实体类

> `@ApiModel(description = "用户实体")`
>  用在 **实体类** 上。
>
> `@ApiModelProperty(value = "用户姓名", example = "张三")`
>  用在 **实体类字段** 上。



### 2. swagger3

> - `@Tag(name = "用户管理", description = "用户相关接口")`
>    替代了 `@Api`
>
> - `@Operation(summary = "获取用户详情", description = "根据ID获取用户详细信息")`
>    替代了 `@ApiOperation`。
>
> - `@Parameters({...})` + `@Parameter(...)`
>    描述方法参数。
>
>   ```
>   @Parameters({
>       @Parameter(name = "id", description = "用户ID", required = true)
>   })
>   ```
>
> - `@ApiResponses({...})` + `@ApiResponse(...)`
>    描述响应（比 Swagger2 更强大，可以绑定 schema）。
>
>   ```java
>   @ApiResponses({
>       @ApiResponse(responseCode = "200", description = "成功",
>           content = @Content(schema = @Schema(implementation = User.class))),
>       @ApiResponse(responseCode = "404", description = "用户不存在")
>   })
>   ```
>
> - `@Parameter(description = "用户名")`
>    用在 **方法参数** 上。
>
> - `@Schema(description = "用户实体")`
>    用在 **实体类** 上，替代 `@ApiModel`。
>
> - `@Schema(description = "用户姓名", example = "张三")`
>    用在 **实体类字段** 上，替代 `@ApiModelProperty`。
>
>   
>
>   
