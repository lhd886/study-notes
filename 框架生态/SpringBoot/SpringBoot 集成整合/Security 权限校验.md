# Security 权限校验

## 一、基本概念

> 它是 Spring 生态中用于 ** 提供身份认证（Authentication）和授权（Authorization）** 的安全框架，同时还支持防护跨站请求伪造（CSRF）、会话固定攻击等常见安全威胁，是企业级 Java Web 应用的主流安全解决方案



### 1. 核心功能（认证授权）

- **身份认证（Authentication）** 

> 功能说明：验证用户提供的身份信息（如用户名、密码、手机号验证码等）是否合法有效，确认用户的真实身份
>
> 常见认证方式：用户名密码认证、短信验证码认证、OAuth2.0/OpenID 连接（第三方登录）、JWT 令牌认证等

- **授权（Authorization）**

> 功能说明：在身份认证通过后，判断该用户是否拥有访问某个资源（如接口、页面、数据库数据）的权限，决定是否允许操作
>
> 常见授权维度：基于角色（Role-Based）、基于权限（Permission-Based）、基于资源（Resource-Based）等



### 2. 核心组件（过滤器链 FilterChain）

> Spring Security 的核心工作机制依赖于**过滤器链（FilterChain）**，它本质是一系列有序的安全过滤器（Filter）组成的链式结构。

- 客户端发送的所有请求（如接口访问、页面跳转）都会先经过这个过滤器链，每个过滤器负责处理一项特定的安全职责（如认证校验、权限拦截、CSRF 防护、会话管理等）
- 过滤器链的执行有严格的顺序，只有当请求通过前面所有相关过滤器的校验后，才会最终转发到 Spring MVC 的 DispatcherServlet 进行业务处理；若某一步校验失败（如未认证、无权限），会直接返回对应的错误响应（如 401 未授权、403 禁止访问）。



### 3. 核心上下文（安全上下文 SecurityContext）

> `SecurityContext` 是 Spring Security 存储**当前认证成功用户信息**的核心上下文对象，它是线程绑定的（基于ThreadLocal 实现），确保在当前请求的整个处理线程中，都能便捷地获取到用户身份信息。

- 存储内容：核心是 `Authentication` 对象（包含用户用户名、权限列表、用户详情等核心信息）。
- 获取方式：通常通过 `SecurityContextHolder.getContext()` 获取 `SecurityContext`，再从中提取 `Authentication` 对象，进而获取当前用户信息。
- 生命周期：默认与 HTTP 会话（Session）绑定，会话失效时，对应的 `SecurityContext` 也会被销毁。



### 4. 核心对象（认证对象 Authentication）

> `Authentication` 接口是 Spring Security 中描述**用户认证信息**的核心对象，它有两个核心作用：

1. 认证前：作为「认证请求载体」，存储用户提交的待验证信息（如用户名、密码）。
2. 认证后：作为「认证结果载体」，存储认证成功后的用户核心信息，包括：
   - 用户名（`getPrincipal()`）：通常是用户唯一标识（如用户名、用户 ID）。
   - 权限列表（`getAuthorities()`）：用户拥有的角色 / 权限集合（如 `ROLE_ADMIN`、`user:add`）。
   - 认证状态（`isAuthenticated()`）：标识当前对象是否已通过认证。



### 5. 核心接口

#### a. UserDetails（用户详情）

> `UserDetails` 接口是 Spring Security 定义的**用户信息规范接口**，它用于封装系统中用户的核心业务信息（这些信息来自数据库、缓存、LDAP 等用户数据源），是 `Authentication` 对象的核心数据来源。

- 核心方法（核心信息）：
  - `getUsername()`：获取用户名（唯一标识）。
  - `getPassword()`：获取加密后的用户密码（Spring Security 要求密码必须加密存储）。
  - `getAuthorities()`：获取用户的权限 / 角色列表。
  - `isAccountNonExpired()`：账户是否未过期。
  - `isAccountNonLocked()`：账户是否未被锁定。
  - `isCredentialsNonExpired()`：凭证（密码）是否未过期。
  - `isEnabled()`：账户是否可用（启用）。
- 说明：我们通常需要自定义类实现该接口，来封装项目中特有的用户信息（如用户手机号、邮箱等）。



#### b. UserDetailsService（用户详情服务）

> `UserDetailsService` 是 Spring Security 中用于**加载用户详情**的核心接口，它是框架与用户数据源（数据库、Redis、LDAP 等）之间的桥梁。

- 核心方法：`UserDetails loadUserByUsername(String username) throws UsernameNotFoundException`
  - 功能：根据用户名（username）查询用户信息，并返回封装好的 `UserDetails` 对象。
  - 异常：当查询不到对应用户时，抛出 `UsernameNotFoundException` 异常，框架会自动处理为认证失败。
- 说明：在实际项目中，我们需要自定义类实现该接口，并重写 `loadUserByUsername` 方法，编写从数据源查询用户的业务逻辑（如通过 MyBatis 查询数据库中的用户信息）。



### 6. 密码加密（密码编码器 PasswordEncoder）

> `PasswordEncoder` 是 Spring Security 提供的**密码加密与校验接口**，用于解决密码明文存储的安全问题，框架强烈推荐使用加密方式存储用户密码。

- 核心方法：
  1. `String encode(CharSequence rawPassword)`：对原始明文密码进行加密，返回加密后的字符串（如 BCrypt 加密后的密文）。
  2. `boolean matches(CharSequence rawPassword, String encodedPassword)`：校验原始明文密码与存储的加密密码是否匹配（认证时使用）。
- 常用实现类：`BCryptPasswordEncoder`（基于 BCrypt 哈希算法，自带盐值，是当前最常用的密码编码器）、`NoOpPasswordEncoder`（明文密码编码器，仅用于测试环境，禁止生产环境使用）。



## 二、代码整合

### 1. 引入依赖

```xml
<!-- spring security 权限配置 -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```



### 2. SecurityConfig

```java
import com.simple.boot.modules.system.filter.JwtAuthenticationTokenFilter;
import com.simple.boot.modules.system.properties.SecurityProperties;
import lombok.RequiredArgsConstructor;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.authentication.AuthenticationManager;
import org.springframework.security.config.annotation.authentication.configuration.AuthenticationConfiguration;
import org.springframework.security.config.annotation.method.configuration.EnableMethodSecurity;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.annotation.web.configurers.AbstractHttpConfigurer;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.security.web.authentication.UsernamePasswordAuthenticationFilter;
import org.springframework.web.cors.CorsConfiguration;
import org.springframework.web.cors.CorsConfigurationSource;
import org.springframework.web.cors.UrlBasedCorsConfigurationSource;


/**
 * Spring Boot 3.x + Spring Security 6.x 完整 SecurityConfig
 * 注解说明：
 * 1. @Configuration：标识为配置类
 * 2. @EnableWebSecurity：启用 Spring Security Web 安全支持（默认已启用，显式声明更清晰）
 * 3. @EnableMethodSecurity：启用方法级权限控制（替代低版本的 @EnableGlobalMethodSecurity）
 *      - securedEnabled = true：启用 @Secured 注解
 *      - jsr250Enabled = true：启用 @RolesAllowed 注解
 *      - prePostEnabled = true：启用 @PreAuthorize / @PostAuthorize 注解（最常用）
 *
 * @author lhd
 */

@Configuration
@EnableWebSecurity
@RequiredArgsConstructor
@EnableMethodSecurity(securedEnabled = true, jsr250Enabled = true, prePostEnabled = true)
public class SecurityConfig {

    private final JwtAuthenticationTokenFilter jwtAuthenticationTokenFilter;
    private final SecurityProperties securityProperties;


    // 配置加密方式
    @Bean
    public PasswordEncoder passwordEncoder() {
        // BCryptPasswordEncoder 在调用 encode(rawPassword) 的时候，会自动生成随机盐（salt），并把这个 salt 内嵌到最终的哈希字符串里保存。
        return new BCryptPasswordEncoder();
    }

    // 配置安全过滤器链
    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            // 禁用 HTTP 基本认证（前后端分离无需）
            .httpBasic(AbstractHttpConfigurer::disable)
            // 禁用表单登录（前后端分离通过接口提交登录信息）
            .formLogin(AbstractHttpConfigurer::disable)
            // 配置会话策略：无状态（JWT 认证无需会话）
            .sessionManagement(session -> session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            // 授权规则
            .authorizeHttpRequests(auth -> auth
                                   // 允许匿名访问
                                   .requestMatchers(securityProperties.getWhiteList().toArray(new String[0])).permitAll()
                                   // 其他都需要认证
                                   .anyRequest().authenticated()
                                  )
            // 禁用 CSRF 保护
            .csrf(AbstractHttpConfigurer::disable)
            // 添加 JWT 认证过滤器
            .addFilterBefore(jwtAuthenticationTokenFilter, UsernamePasswordAuthenticationFilter.class);
        return http.build();
    }

    // 配置跨源访问(CORS)
    @Bean
    public CorsConfigurationSource corsConfigurationSource() {
        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/**", new CorsConfiguration().applyPermitDefaultValues());
        return source;
    }


    // 需要 AuthenticationManager 来执行登录认证
    @Bean
    public AuthenticationManager authenticationManager(AuthenticationConfiguration config) throws Exception {
        return config.getAuthenticationManager();
    }

}
```

### 3.  权限校验方法

#### a. 基于配置权限校验

```java
@Configuration
public class SecurityConfig {

    @Autowired
    private UserDetailsServiceImpl userDetailsService;

    // 授权 配置过滤
    @Bean
    SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        //链式编程
        // 请求授权的规则
        return http.csrf().disable()//关闭csrf
            .sessionManagement().sessionCreationPolicy(SessionCreationPolicy.STATELESS)//关闭session
            .and()
            .authorizeRequests(auth ->
                               auth
                               // 拥有p1权限能够访问
                               .antMatchers("/r/r1").hasRole("admin")
                               // 同时拥有p1，p2权限能够访问
                               .antMatchers("/r/r3").access("hasAuthority('p1') and hasAuthority('p2')")
                               .antMatchers("/r/r4").hasIpAddress("127.0.0.0")
                               // 指定了除了r1、r2、r3之外"/r/**"资源，同时通过身份认证就能够访问
                               .antMatchers("/r/**").authenticated() 
                               // 其他的全部需要通过验证
                               .anyRequest().permitAll()
                              )
            // 自定义的userDetailsService
            .build();
    }

}
```

**基本方法**

> **authenticated()** ：保护URL，需要用户登录 
>
> **permitAll()** ：指定URL无需保护，一般应用与静态资源文件 
>
> **hasRole(String role)** ：限制单个角色访问，角色将被增加 “ROLE_” .所以”ADMIN” 将和“ROLE_ADMIN”进行比较. 
>
> **hasAuthority(String authority)** ：限制单个权限访问 
>
> **hasAnyRole(String… roles)**：允许多个角色访问.
>
> **hasAnyAuthority(String… authorities)** ：允许多个权限访问. 
>
> **access(String attribute)** ：该方法使用 SpEL表达式, 所以可以创建复杂的限制.
>
> **hasIpAddress(String ipaddressExpression)** ：限制IP地址或子网



#### b. 基于注解权限校验

> 前提：在任何 `@Configuration `实例上使用` @EnableGlobalMethodSecurity` 注释来启用基于注解的安全性
>
> - jsr250Enabled 允许我们使用 @RolesAllowed 注解
>
> - securedEnabled 开启则可用 @Secured 注解
>
> - prePostEnabled 开启则可以支持 spring-security 的  @PreAuthorize / @PostAuthorize 注解，功能使用更灵活
>
> ```java
> @EnableGlobalMethodSecurity(
>         jsr250Enabled = true,
>         securedEnabled = true,
>         prePostEnabled = true
> )
> public class SecurityConfig {}
> ```

- **@Secured**

```java
public interface BankService {

    // 方法可匿名访问
    @Secured("IS_AUTHENTICATED_ANONYMOUSLY")
    public Account readAccount(Long id);
	
    // 方法需要有TELLER角色才能访问，底层使用RoleVoter投票器
    @Secured("ROLE_TELLER")
    public Account post(Account account, double amount);
}
```
- **@PreAuthorize**

> 注解里面的字符串使用 了SpEL表达式，使用函数名称字符串校验

```java
public interface BankService {
    // 方法法可匿名访问
    @PreAuthorize("isAnonymous()")
    public Account readAccount(Long id);

    // 法需要同时拥有p_transfer和p_read_account权限才能访问
    @PreAuthorize("hasAuthority('p_transfer') and hasAuthority('p_read_account')")
    public Account post(Account account, double amount);
}
```



#### c. 自定义权限校验

> 我们也可以定义自己的权限校验方法，在@PreAuthorize注解中使用我们的方法。

```java
@Component("ex")
public class SGExpressionRoot {

    public boolean hasAuthority(String authority){
        //获取当前用户的权限
        Authentication authentication = SecurityContextHolder.getContext().getAuthentication();
        LoginUser loginUser = (LoginUser) authentication.getPrincipal();
        List<String> permissions = loginUser.getPermissions();
        //判断用户权限集合中是否存在authority
        return permissions.contains(authority);
    }
}
```



### 4. 核心处理类

#### a. UserDetails

```java
/**
 * 登录用户
 *
 * @author lhd
 * @since 2025/9/10
 */
@Data
@EqualsAndHashCode(callSuper = false)
@ToString
@AllArgsConstructor
public class LoginUser implements UserDetails {

    private Long id;
    private String username;
    private String password;
    private Integer status;
    private List<String> permissions;
    private List<String> roles;

    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
        List<GrantedAuthority> authorities = new ArrayList<>();

        // 处理角色，加上 ROLE_ 前缀（Spring Security 默认约定）
        // 单角色注解 @PreAuthorize("hasRole('ADMIN')")
        // 多角色注解 @PreAuthorize("hasAnyRole('ADMIN','MANAGER')")
        if (roles != null) {
            for (String role : roles) {
                authorities.add(new SimpleGrantedAuthority("ROLE_" + role));
            }
        }

        // 处理权限，不需要加 ROLE_ 前缀
        // 单权限注解 @PreAuthorize("hasAuthority('admin:user:list')")
        // 多权限注解 @PreAuthorize("hasAnyAuthority('admin:user:list','admin:user:add')")
        if (permissions != null) {
            for (String permission : permissions) {
                authorities.add(new SimpleGrantedAuthority(permission));
            }
        }

        return authorities;
    }

    @Override
    public String getPassword() {
        return password;
    }

    @Override
    public String getUsername() {
        return username;
    }

    @Override
    public boolean isAccountNonExpired() {
        return false;
    }

    /**
     * 判断账户是否未锁定
     */
    @Override
    public boolean isAccountNonLocked() {
        return Objects.equals(status, UserStatusEnum.DISABLE.getCode());
    }

    @Override
    public boolean isCredentialsNonExpired() {
        return false;
    }

    /**
     * 判断是否可以使用
     */
    @Override
    public boolean isEnabled() {
        return Objects.equals(status, UserStatusEnum.ENABLE.getCode());
    }
}
```



#### b. UserDetailsService

```java
@Slf4j
@Service
@RequiredArgsConstructor
public class LoginUserServiceImpl implements LoginUserService, UserDetailsService {   

    private final SystemUserService systemUserService;
    private final SystemRoleService systemRoleService;
    private final SystemMenuService systemMenuService;

    @Override
    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
        // 查询用户信息
        SystemUser systemUser = systemUserService.getOne(new LambdaQueryWrapper<SystemUser>().eq(SystemUser::getUsername, username));
        if (systemUser == null) {
            throw new UsernameNotFoundException("用户信息不存在");
        }

        // 判断用户是否被禁用
        if (Objects.equals(systemUser.getStatus(), UserStatusEnum.DISABLE.getCode())) {
            throw new DisabledException("用户已被禁用");
        }

        // 查询用户角色信息
        List<String> roles = systemRoleService.getUserRoleCodes(systemUser.getId());
        // 查询用户菜单信息
        List<String> permissions = systemMenuService.getUserMenuCodes(systemUser.getId());

        // 转换为 LoginUser 并返回
        return new LoginUser(systemUser.getId(), systemUser.getUsername(), systemUser.getPassword(), systemUser.getStatus(), permissions, roles);
    }
}

```



#### c. OncePerRequestFilter

> 实现认证过滤

```java
import com.simple.boot.common.base.ErrorCode;
import com.simple.boot.exception.ServiceException;
import com.simple.boot.modules.system.utils.JwtUtil;
import jakarta.annotation.Resource;
import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.context.annotation.Lazy;
import org.springframework.lang.NonNull;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.web.authentication.WebAuthenticationDetailsSource;
import org.springframework.stereotype.Component;
import org.springframework.web.filter.OncePerRequestFilter;

import java.io.IOException;

/**
 * JWT 认证过滤器
 *
 * @author lhd
 * @since 2025/9/13
 */

@Slf4j
@Component
@RequiredArgsConstructor
public class JwtAuthenticationTokenFilter extends OncePerRequestFilter {

    @Resource
    @Lazy
    private UserDetailsService userDetailsService;
    private final JwtUtil jwtUtil;

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    @NonNull HttpServletResponse response,
                                    @NonNull FilterChain filterChain) throws ServletException, IOException {
        //**********************************[token过滤认证]********************************//
        // 从请求头获取 token
        String authHeader = request.getHeader("Authorization");
        String requestUri = request.getRequestURI();
        String token = null;
        String username = null;

        // 获取token数据
        if (authHeader != null && authHeader.startsWith("Bearer")) {
            token = authHeader.replace("Bearer", "").trim();
            username = jwtUtil.extractUsername(token);
        }

        // 校验 token & 设置认证信息
        if (username != null && !username.isEmpty() && SecurityContextHolder.getContext().getAuthentication() == null) {
            UserDetails userDetails = userDetailsService.loadUserByUsername(username);

            if (jwtUtil.validateToken(token, username)) {
                UsernamePasswordAuthenticationToken authentication = new UsernamePasswordAuthenticationToken(userDetails, null, userDetails.getAuthorities());
                authentication.setDetails(new WebAuthenticationDetailsSource().buildDetails(request));
                SecurityContextHolder.getContext().setAuthentication(authentication);
            } else {
                // 处理 token 失效情况
                log.error("JWT 校验失败，请求路径：{}", requestUri);
                throw new ServiceException(ErrorCode.UNAUTHORIZED.getCode(), "Token过期，请重新登录");
            }
        }

        filterChain.doFilter(request, response);
    }

}
```



### 5. 异常处理

> 自定义异常处理：为了处理认证和授权出现失败的异常需要自定义异常
>
> **认证过程**中出现的异常会被封装成AuthenticationException然后调用AuthenticationEntryPoint对象的方法去进行异常处理。
>
> **授权过程**中出现的异常会被封装成AccessDeniedException然后调用AccessDeniedHandler对象的方法去进行异常处理。
>
> Spring Security中的异常主要分为两大类
>
> 认证异常（**AuthenticationException**），这个是所有认证异常的父类
> 权限异常（**AccessDeniedException**），这个是所有权限异常的父类



#### a. 认证异常处理类

![Spring Security自定义认证异常和授权异常_analyzer](https://minio.opentoolbox.cn/md-images/md/Security%20%E6%9D%83%E9%99%90%E6%A0%A1%E9%AA%8C/2026_01_05_3908a9.webp)





#### b. 授权异常处理类

![Spring Security自定义认证异常和授权异常_analyzer_02](https://minio.opentoolbox.cn/md-images/md/Security%20%E6%9D%83%E9%99%90%E6%A0%A1%E9%AA%8C/2026_01_05_271830.webp)



> 注入全局异常处理器

```java
@Slf4j
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(AccessDeniedException.class)
    public RestResponse doAccessDeniedException(AccessDeniedException ex){
        log.error(ex.getMessage(),ex);
        return new RestResponse(SystemCode.ACCESS_DENIED.getCode(),null,ex.getMessage());
    }

    @ExceptionHandler(AuthenticationException.class)
    public RestResponse doAuthenticationException(AuthenticationException ex) {
        log.error(ex.getMessage(), ex);
        return new RestResponse(SystemCode.ACCESS_DENIED.getCode(), null, ex.getMessage());
    }
}
```





#### c. 自定义异常处理类

- 处理认证AuthenticationEntryPoint

```java
@Component
public class AuthenticationEntryPointImpl implements AuthenticationEntryPoint {
    @Override
    public void commence(HttpServletRequest request, HttpServletResponse response, AuthenticationException authException) throws IOException, ServletException {
        RestResult result = new RestResult(HttpStatus.UNAUTHORIZED.value(), "认证失败请重新登录");
        String json = JSON.toJSONString(result);
        WebUtils.renderString(response,json);
    }
}
```



- 处理授权AccessDeniedHandler

```java
@Component
public class AccessDeniedHandlerImpl implements AccessDeniedHandler {
    @Override
    public void d(HttpServletRequest request, HttpServletResponse response, AccessDeniedException accessDeniedException) throws IOException, ServletException {
        ResponseResult result = new ResponseResult(HttpStatus.FORBIDDEN.value(), "权限不足");
        String json = JSON.toJSONString(result);
        WebUtils.renderString(response,json);
    }
}
```

> **注入自定义异常处理**

```java
/**
 * @CreateTime: 2023/5/6
 * @Author: <==lhd==>
 * @Description: SpringSecurity 配置类
 */

@Configuration
@EnableGlobalMethodSecurity(securedEnabled = true)
public class SpringSecurityConfig {

    @Autowired
    private AuthenticationEntryPoint authenticationEntryPoint;
    @Autowired
    private AccessDeniedHandler accessDeniedHandler;


    // 授权 配置过滤
    @Bean
    SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        // 请求授权的规则
        return http
            // 注入自定义的异常处理
            .exceptionHandling()
            // 处理认证异常
            .authenticationEntryPoint(authenticationEntryPoint)
            // 处理授权异常
            .accessDeniedHandler(accessDeniedHandler);
    }
}
```

> 注意：可以看到当发生授权异常AccessDeniedException及子类和认证异常AuthenticationException及子类都会有优先被全局异常*ControllerAdvice*处理，所以如果还是想让security自己处理，我们在全局异常中捕获到上述异常，直接抛出就行

```java
@Slf4j
@RestControllerAdvice
public class GlobalExceptionHandler {
    // 授权异常
    @ExceptionHandler(AccessDeniedException.class)
    public RestResponse doAccessDeniedException(AccessDeniedException ex){
        // 抛出让security自己处理
        throw ex;
    }
    // 认证异常
    @ExceptionHandler(AuthenticationException.class)
    public RestResponse doAuthenticationException(AuthenticationException ex) {
        // 抛出让security自己处理
        throw ex;
    }
}
```

### 6.  结果处理

#### a. 认证成功处理器

> 实际上在UsernamePasswordAuthenticationFilter进行登录认证的时候，如果登录成功了是会调用AuthenticationSuccessHandler的方法进行认证成功后的处理的。
>
> AuthenticationSuccessHandler就是登录成功处理器。

```java
@Component
public class SGSuccessHandler implements AuthenticationSuccessHandler {

    @Override
    public void onAuthenticationSuccess(HttpServletRequest request, HttpServletResponse response, Authentication authentication) throws IOException, ServletException {
        System.out.println("认证成功了");
    }
}
```

```java
@Configuration
@EnableGlobalMethodSecurity(securedEnabled = true)
public class SpringSecurityConfig {

    @Autowired
    private AuthenticationSuccessHandler successHandler;

    // 授权 配置过滤
    @Bean
    SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http.formLogin()
            // 配置成功处理器
            .successHandler(successHandler);
        return http;
    }
}
```



#### b. 认证失败处理器

> 实际上在UsernamePasswordAuthenticationFilter进行登录认证的时候，如果认证失败了是会调用AuthenticationFailureHandler的方法进行认证失败后的处理的。
>
> AuthenticationFailureHandler就是登录失败处理器。

```java
@Component
public class SGFailureHandler implements AuthenticationFailureHandler {
    @Override
    public void onAuthenticationFailure(HttpServletRequest request, HttpServletResponse response, AuthenticationException exception) throws IOException, ServletException {
        System.out.println("认证失败了");
    }
}
```

```java
@Configuration
@EnableGlobalMethodSecurity(securedEnabled = true)
public class SpringSecurityConfig {

    @Autowired
    private AuthenticationSuccessHandler successHandler;

    // 授权 配置过滤
    @Bean
    SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http.formLogin()
            // 配置失败处理器
            .failureHandler(failureHandler);
        return http;
    }
}
```



#### c. 退出成功处理器

```java
@Component
public class SGLogoutSuccessHandler implements LogoutSuccessHandler {
    @Override
    public void onLogoutSuccess(HttpServletRequest request, HttpServletResponse response, Authentication authentication) throws IOException, ServletException {
        System.out.println("注销成功");
    }
}
```

```java
@Configuration
@EnableGlobalMethodSecurity(securedEnabled = true)
public class SpringSecurityConfig {

    @Autowired
    private AuthenticationSuccessHandler successHandler;

    // 授权 配置过滤
    @Bean
    SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http.logout()
            // 配置注销成功处理器
            .logoutSuccessHandler(logoutSuccessHandler);
        return http;
    }
}
```

### 7.  跨域

#### a. 开启SpringBoot跨域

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



#### b. 开启SpringSecurity跨域

方式一

```java
@Configuration
@EnableGlobalMethodSecurity(securedEnabled = true)
public class SpringSecurityConfig {
    // 配置跨源访问(CORS)
    @Bean
    CorsConfigurationSource corsConfigurationSource() {
        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/**", new CorsConfiguration().applyPermitDefaultValues());
        return source;
    }

}
```

方式二

```java
@Configuration
@EnableGlobalMethodSecurity(securedEnabled = true)
public class SpringSecurityConfig {
    // 配置过滤
    @Bean
    SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        
        //允许跨域
        http.cors();
        return http;
    }

}
```



### 8. 获取用户上下文

> **Authentication**对象主要包含三个方面的信息：
>
> - principal：定义认证的用户。如果用户使用用户名、密码的方式登录，principal通常就是一个UserDetails对象。
> - credentials：登录凭证，一般是指密码。当用户登录成功之后，登录凭证就会自动擦数，以防泄漏。
> - authorities：用户被授予的权限信息

> **Authentication**对象的方法
>
> - getAuthorities方法：用来获取用户权限
> - getCredentials方法：用来获取用户凭证，一般来说是密码
> - getDetails方法：用来获取用户详细信息，可能是当前请求之类
> - getPrincipal方法：用来获取当前用户信息，可能是一个用户名，也可能是一个用户对象
> - isAuthenticated方法：当前用户是否认证成功

可以看到在Spring Security中，只要获得Authentication对象就能获取到登录用户的详细信息。

不同的认证方式对应不同的Authentication实例。在Spring Security中的Authentication实例类如下图：

![img](https://minio.opentoolbox.cn/md-images/md/Security%20%E6%9D%83%E9%99%90%E6%A0%A1%E9%AA%8C/2026_01_05_4c22ab.png)

> 从**SecurityContextHolder**中获取登录的信息

```java
Authentication authentication = SecurityContextHolder.getContext().getAuthentication();
```

