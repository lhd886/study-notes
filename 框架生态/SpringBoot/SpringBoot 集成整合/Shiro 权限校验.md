# Shiro 权限校验

> 讲解文章: [权限管理框架 - Shiro-CSDN博客](https://blog.csdn.net/wts563540/article/details/137539368)
>
> 官方地址：https://shiro.apache.org/



## 一、基本原理

### 1. 功能架构

![image-20250123110319413](https://minio.opentoolbox.cn/md-images/md/Shiro%20%E6%9D%83%E9%99%90%E6%A0%A1%E9%AA%8C/2026_05_02_708520.png)

> **Authentication**: 认证，验证用户是否有相应的身份—登录认证
>
> **Authorization**: 授权，即权限验证；对已经通过认证的用户检查是否具有某个权限或者角色，从而控制是否能够进行某种操作
>
> **Session Management**: 会话管理，用户在认证成功之后创建会话，在没有退出之前，当前用户的所有信息都会保存在这个会话中；可以是普通的[JavaSE](https://so.csdn.net/so/search?q=JavaSE&spm=1001.2101.3001.7020)应用，也可以是web应用
>
> **Cryptography**: 加密，对敏感信息进行加密处理，shiro就提供这种加密机制



### 2. 核心组件

> - **Subject**：任何可以与应用交互的“用户”
> - **SecurityManager** ：相当于 SpringMVC 中的 DispatcherServlet；是 Shiro 的心脏； 所有具体的交互都通过 SecurityManager 进行控制；它管理着所有 Subject、且负责进 行认证、授权、会话及缓存的管理。
> - **Authenticator**：负责 Subject 认证，是一个扩展点，可以自定义实现；可以使用认证 策略（Authentication Strategy），即什么情况下算用户认证通过了；
> - **Authorizer**：授权器、即访问控制器，用来决定主体是否有权限进行相应的操作；即控 制着用户能访问应用中的哪些功能
> - **Realm**：可以有 1 个或多个 Realm，可以认为是安全实体数据源，即用于获取安全实体 的；可以是 JDBC 实现，也可以是内存实现等等；由用户提供；所以一般在应用中都需要 实现自己的 Realm；
> - **SessionManager**：管理 Session 生命周期的组件；而 Shiro 并不仅仅可以用在 Web 环境，也可以用在如普通的 JavaSE 环境
> - **CacheManager**：缓存控制器，来管理如用户、角色、权限等的缓存的；因为这些数据基本上很少改变，放到缓存中后可以提高访问的性能
> - **Cryptography**：密码模块，Shiro 提高了一些常见的加密组件用于如密码加密/解密。



## 二、基本使用

### 1. 登录认证

#### a. 基本信息

> **principals**: 身份，主体的标识属性，比如用户的账号、手机号、身份证、邮箱等，建议具有唯一性
>
> **Credentials** ：凭证，通常指用户的秘密值与身份对应，比如密码、生物指纹、证书等等



#### b. 基本流程

> 登录流程
>
> 1. 收集用户身份/凭证，即如用户名/密码
> 2. 调用 Subject.login 进行登录，如果失败将得到相应 的 AuthenticationException 异常，根据异常提示用户 错误信息；否则登录成功
> 3. 创建自定义的 Realm 类，继承 org.apache.shiro.realm.AuthenticatingRealm类，实现 doGetAuthenticationInfo() 方法

![image-20250123113724248](https://minio.opentoolbox.cn/md-images/md/Shiro%20%E6%9D%83%E9%99%90%E6%A0%A1%E9%AA%8C/2026_05_02_070908.png)

> 身份认证流程
>
> 1. 首先调用 Subject.login(token) 进行登录，其会自动委托给 SecurityManager
> 2. SecurityManager 负责真正的身份验证逻辑；它会委托给 Authenticator 进行身份验证
> 3. Authenticator 才是真正的身份验证者，Shiro API 中核心的身份 认证入口点，此处可以自定义插入自己的实现；
> 4. Authenticator 可能会委托给相应的 AuthenticationStrategy 进 行多 Realm 身份验证，默认 ModularRealmAuthenticator 会调用 AuthenticationStrategy 进行多 Realm 身份验证；
> 5. Authenticator 会把相应的 token 传入 Realm，从 Realm 获取 身份验证信息，如果没有返回/抛出异常表示身份验证失败了。此处 可以配置多个Realm，将按照相应的顺序及策略进行访问



### 2. 权限校验

#### a. 权限概念

> 1. **授权**，也叫`访问控制，即在应用中控制谁访问哪些资源`（如访问页面/编辑数据/页面操作 等）。在授权中需了解的几个关键对象：主体（Subject）、资源（Resource）、权限 （Permission）、角色（Role）。
> 2. **主体(Subject)**：访问应用的用户，在 Shiro 中使用 `Subject` 代表该用户。用户只有授权 后才允许访问相应的资源。
> 3. **资源(Resource)**：`在应用中用户可以访问的 URL`，比如访问 JSP 页面、查看/编辑某些 数据、访问某个业务方法、打印文本等等都是资源。用户只要授权后才能访问。
> 4. 权限(Permission)：安全策略中的原子授权单位，通过权限我们可以表示在应用中用户 有没有操作某个资源的权力。即权限表示在应用中用户能不能访问某个资源，如：访问用 户列表页面查看/新增/修改/删除用户数据（即很多时候都是CRUD（增查改删）式权限控 制）等。权限代表了用户有没有操作某个资源的权利，即反映在某个资源上的操作允不允 许。
> 5. Shiro 支持粗粒度权限（如用户模块的所有权限）和细粒度权限（操作某个用户的权限， 即实例级别的）
> 6. **角色(Role)**：`权限的集合`，一般情况下会赋予用户角色而不是权限，即这样用户可以拥有 一组权限，赋予权限时比较方便。典型的如：项目经理、技术总监、CTO、开发工程师等 都是角色，不同的角色拥有一组不同的权限



#### b. 授权方式

官方地址: [Apache Shiro Authorization | Apache Shiro](https://shiro.apache.org/authorization.html)



- **编程式**：通过写if/else 授权代码块完成

  >  说明：
  >
  >  1. Permission：权限接口，自定义权限校验的方式，实现类有WildcardPermission
  >
  >  2. 使用示例：
  >
  >     ```java
  >     Subject currentUser = SecurityUtils.getSubject();
  >     
  >     //guarantee that the current user is a bank teller and
  >     //therefore allowed to open the account:
  >     currentUser.checkRole("bankTeller");
  >     openBankAccount();
  >     ```
  >
  
  |              对象方法               |                             描述                             |
  | :---------------------------------: | :----------------------------------------------------------: |
  |      hasRole(String roleName)       |       如果Subject拥有`指定角色`返回true，否则返回false       |
  |      hasRoles(List roleNames)       |    如果Subject拥有列表中`部分角色`返回true，否则返回false    |
  |  hasAllRoles(Collection roleNames)  |    如果Subject拥有列表中`所有角色`返回true，否则返回false    |
  |                                     |                                                              |
  |     checkRole(String roleName)      | 如果Subject拥有`指定角色`直接返回，否则抛出AuthorizationException异常 |
  |  checkRoles(Collection roleNames)   | 如果Subject拥有`全部角色`直接返回，否则抛出AuthorizationException异常 |
  | checkRoles(String… roleIdentifiers) |                   与上述checkRoles方法相同                   |
  |                                     |                                                              |
  |      isPermitted(Permission p)      |  Subject通过了指定权限实例的权限校验返回true，否则返回false  |
  |       isPermitted(List perms)       |  Subject通过了部分权限实例的权限校验返回true，否则返回false  |
  |  isPermittedAll(Collection perms)   |  Subject通过了所有权限实例的权限校验返回true，否则返回false  |
  |                                     |                                                              |
  |    checkPermission(Permission p)    | Subject通过了指定权限实例的权限校验直接返回，否则抛出异常AuthorizationException |
  |    checkPermission(String perm)     | Subject通过了指定权限字符串的权限校验直接返回，否则抛出异常AuthorizationException |
  | checkPermissions(Collection perms)  | Subject通过了所有权限实例的权限校验直接返回，否则抛出异常AuthorizationException |
  |   checkPermissions(String… perms)   | Subject通过了所有权限字符串的权限校验直接返回，否则抛出异常AuthorizationException |



- **注解式**：通过在执行的Java方法上放置相应的注解完成，没有权限将抛出相应的异常

  
  
  |                对象方法                |                             描述                             | 代码 |
  | :------------------------------------: | :----------------------------------------------------------: | ---- |
  |        @RequiresAuthentication         | RequiresAuthentication注释要求当前Subject在其当前会话期间进行了身份验证，以便访问或调用注释的类/实例/方法 |      |
  |             @RequiresGuest             | 要求当前的Subject以**游客**的身份(未进行身份认证)进行访问,就是principals没有不为空就会抛出**AuthorizationException**异常 |      |
  | @RequiresPermissions("account:create") |              要求Subject拥有参数指定的相关权限               |      |
  |    @RequiresRoles("administrator")     |              要求Subject拥有参数指定的相关角色               |      |
  |             @RequiresUser              |          要求Subject拥有相关的认证信息(principals)           |      |
  
  

#### c. 授权流程

> 1. 首先调用Subject.isPermitted*/hasRole*接口，其会委托给SecurityManager，而SecurityManager接着会委托给 Authorizer；
> 2. Authorizer是真正的授权者，如果调用如isPermitted(“user:view”)，其首先会通过PermissionResolver把字符串转换成相应的Permission实例；
> 3. 在进行授权之前，其会调用相应的Realm获取Subject相应的角色/权限用于匹配传入的角色/权限；
> 4. Authorizer会判断Realm的角色/权限是否和传入的匹配，如果有多个Realm，会委托给ModularRealmAuthorizer进行循环判断，如果匹配如isPermitted/hasRole* 会返回true，否则返回false表示授权失败

![image-20250123115749080](https://minio.opentoolbox.cn/md-images/md/Shiro%20%E6%9D%83%E9%99%90%E6%A0%A1%E9%AA%8C/2026_05_02_772070.png)

## 三、springboot 整合

### 1. 引入配置

- maven

```xml
<!--Shiro 核心代码依赖-->
<dependency>
    <groupId>org.apache.shiro</groupId>
    <artifactId>shiro-core</artifactId>
    <version>1.9.0</version>
</dependency>
<!--Shiro 整合SpringBoot的依赖-->
<dependency>
    <groupId>org.apache.shiro</groupId>
    <artifactId>shiro-spring-boot-web-starter</artifactId>
    <version>1.9.0</version>
</dependency>
```



- yaml

```yaml
shiro:
  loginUrl: /myController/login
```



### 2. 基本类





#### UserRealm

```java
package com.wts.realm;

import com.wts.entity.User;
import com.wts.service.UserService;
import org.apache.shiro.authc.AuthenticationException;
import org.apache.shiro.authc.AuthenticationInfo;
import org.apache.shiro.authc.AuthenticationToken;
import org.apache.shiro.authc.SimpleAuthenticationInfo;
import org.apache.shiro.authz.AuthorizationInfo;
import org.apache.shiro.realm.AuthorizingRealm;
import org.apache.shiro.subject.PrincipalCollection;
import org.apache.shiro.util.ByteSource;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Component;

@Component
public class UserRealm extends AuthorizingRealm {

    @Autowired
    private UserService userService;

    /**
     * 自定义授权方法
     *
     * @param principals the primary identifying principals of the AuthorizationInfo that should be retrieved.
     * @return
     */
    @Override
    protected AuthorizationInfo doGetAuthorizationInfo(PrincipalCollection principals) {
        System.out.println("进入自定义授权方法");
        //获取当前用户身份信息
        String principal = principalCollection.getPrimaryPrincipal().toString();
        //调用接口方法获取用户的角色信息
        List<String> roles = userService.getUserRoleInfo(principal);
        System.out.println("当前用户角色信息：" + roles);
        //调用接口方法获取用户角色的权限信息
        List<String> permissions = userService.getUserPermissionInfo(roles);
        System.out.println("当前用户权限信息："+permissions);
        //创建对象，存储当前登录的用户的权限和角色
        SimpleAuthorizationInfo info = new SimpleAuthorizationInfo();
        //存储角色
        info.addRoles(roles);
        //存储权限信息
        info.addStringPermissions(permissions);
        //返回
        return info;
    }

    /**
     * 自定义登录认证方法
     *
     * @param token the authentication token containing the user's principal and credentials.
     * @return
     * @throws AuthenticationException
     */
    @Override
    protected AuthenticationInfo doGetAuthenticationInfo(AuthenticationToken token) throws AuthenticationException {
        //1 获取用户身份信息
        String name = token.getPrincipal().toString();

        //2 调用业务层获取用户信息（数据库中）
        User user = userService.getUserInfoByName(name);

        //3 判断并将数据完成封装
        if (user != null) {
            AuthenticationInfo info = new SimpleAuthenticationInfo(
                token.getPrincipal(),
                user.getPwd(),
                ByteSource.Util.bytes("salt"),
                token.getPrincipal().toString()
            );
            return info;
        }
        return null;
    }

}

```



#### ShiroConfig



```java
package com.wts.config;

import com.wts.realm.MyRealm;
import org.apache.shiro.authc.credential.HashedCredentialsMatcher;
import org.apache.shiro.spring.web.config.DefaultShiroFilterChainDefinition;
import org.apache.shiro.web.mgt.DefaultWebSecurityManager;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class ShiroConfig {

    @Autowired
    private UserRealm userRealm;

    /**
     * 配置 SecurityManager
     *
     * @return
     */
    @Bean
    public DefaultWebSecurityManager defaultWebSecurityManager() {
        // 1.创建 defaultWebSecurityManager 对象
        DefaultWebSecurityManager defaultWebSecurityManager = new DefaultWebSecurityManager();

        // 2.创建加密对象，并设置相关属性
        HashedCredentialsMatcher matcher = new HashedCredentialsMatcher();
        // 2.1.采用 md5 加密
        matcher.setHashAlgorithmName("md5");
        // 2.2.迭代加密次数
        matcher.setHashIterations(3);

        // 3.将加密对象存储到 myRealm 中
        myRealm.setCredentialsMatcher(matcher);

        // 4.将 userRealm 存入 defaultWebSecurityManager 对象
        defaultWebSecurityManager.setRealm(userRealm);

        // 5.返回
        return defaultWebSecurityManager;
    }

    /**
     * 配置 Shiro 内置过滤器拦截范围
     * @return
     */
    @Bean
    public DefaultShiroFilterChainDefinition shiroFilterChainDefinition() {
        DefaultShiroFilterChainDefinition definition = new DefaultShiroFilterChainDefinition();
        // 设置不认证可以访问的资源
        definition.addPathDefinition("/myController/userLogin", "anon");
        definition.addPathDefinition("/myController/login", "anon");
        //配置登出过滤器
        definition.addPathDefinition("/logout","logout");
        // 设置需要进行登录认证的拦截范围
        definition.addPathDefinition("/**", "authc");
        //添加存在用户的过滤器（rememberMe）
        definition.addPathDefinition("/**","user");
        return definition;
    }
}

```

#### Controller

```java
package com.wts.controller;

import org.apache.shiro.SecurityUtils;
import org.apache.shiro.authc.AuthenticationException;
import org.apache.shiro.authc.AuthenticationToken;
import org.apache.shiro.authc.UsernamePasswordToken;
import org.apache.shiro.subject.Subject;
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.ResponseBody;

@Controller
@RequestMapping("myController")
public class MyController {

    @GetMapping("userLogin")
    @ResponseBody
    public String userLogin(String name, String pwd) {
        //1 获取 Subject 对象
        Subject subject = SecurityUtils.getSubject();
        //2 封装请求数据到 token 对象中
        AuthenticationToken token = new UsernamePasswordToken(name, pwd);
        //3 调用 login 方法进行登录认证
        try {
            subject.login(token);
            return "登录成功";
        } catch (AuthenticationException e) {
            e.printStackTrace();
            System.out.println("登录失败");
            return "登录失败";
        }
    }
}

```



#### Exception 

> 全局异常处理



```java
package com.wts.exception;

import org.apache.shiro.authz.AuthorizationException;
import org.apache.shiro.authz.UnauthorizedException;
import org.springframework.web.bind.annotation.ControllerAdvice;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.ResponseBody;

@ControllerAdvice
public class PermissionsException {
    
    @ResponseBody
    @ExceptionHandler(UnauthorizedException.class)
    public String unauthorizedException(Exception ex){
        return "无权限";
    }
    
    @ResponseBody
    @ExceptionHandler(AuthorizationException.class)
    public String authorizationException(Exception ex){
        return "权限认证失败";
    }
}

```



### 3. 认证策略

> **ModularRealmAuthenticator 内置的认证策略默认实现是AtLeastOneSuccessfulStrategy 方式。可以通过配置修改策略**

| AuthenticationStrategy class |                             描述                             |
| :--------------------------: | :----------------------------------------------------------: |
| AtLeastOneSuccessfulStrategy |  只要有一个（或更多）的 Realm 验证成功，那么认证将视为成功   |
|   FirstSuccessfulStrategy    | 第一个 Realm 验证成功，整体认证将视为成功，且后续 Realm 将被忽略 |
|    AllSuccessfulStrategy     |               所有 Realm 成功，认证才视为成功                |

- **代码实现** 修改

```java
    /**
     * 配置 SecurityManager-多个realm
     * 
     * @return
     */
    @Bean
    public DefaultWebSecurityManager defaultWebSecurityManager() {
        // 1.创建 defaultWebSecurityManager 对象
        DefaultWebSecurityManager defaultWebSecurityManager = new DefaultWebSecurityManager();
        // 2.创建认证对象，并设置认证策略
        ModularRealmAuthenticator modularRealmAuthenticator = new ModularRealmAuthenticator();
        modularRealmAuthenticator.setAuthenticationStrategy(new AllSuccessfulStrategy());

        defaultWebSecurityManager.setAuthenticator(modularRealmAuthenticator);
        // 3.封装 myRealm 集合
        List<Realm> list = new ArrayList<>();
        list.add(myRealm);
        list.add(myRealm2);

        // 4.将 myRealm 存入 defaultWebSecurityManager 对象
        defaultWebSecurityManager.setRealms(list);
        // 5.返回
        return defaultWebSecurityManager;
    }

```





### 4. rememberMe

> Shiro 提供了记住我（RememberMe）的功能，比如访问一些网站时，关闭了浏览器，下次再打开时还是能记住你是谁， 下次访问时无需再登录即可访问。



#### a. 基本流程



1.  首先在登录页面选中 RememberMe 然后登录成功；如果是浏览器登录，一般会把 RememberMe 的 Cookie 写到客户端并保存下来；
2. 关闭浏览器再重新打开；会发现浏览器还是记住你的
3. 访问一般的网页服务器端，仍然知道你是谁，且能正常访问；
4. 但是，如果我们访问电商平台时，如果要查看我的订单或进行支付时，此时还是需要再进行身份认证的，以确保当前用户还是你。



#### b. 代码实现

- 配置类修改

```java
package com.wts.config;

import com.wts.realm.MyRealm;
import org.apache.shiro.authc.credential.HashedCredentialsMatcher;
import org.apache.shiro.spring.web.config.DefaultShiroFilterChainDefinition;
import org.apache.shiro.web.mgt.CookieRememberMeManager;
import org.apache.shiro.web.mgt.DefaultWebSecurityManager;
import org.apache.shiro.web.servlet.SimpleCookie;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

/**
 * @Description: ShiroConfig
 * @Author: wts
 * @Date: 2024/4/9 15:05
 * @Version 1.0
 */
@Configuration
public class ShiroConfig {

    @Autowired
    private MyRealm myRealm;

    /**
     * 配置 SecurityManager
     *
     * @return
     */
    @Bean
    public DefaultWebSecurityManager defaultWebSecurityManager() {
        // 1.创建 defaultWebSecurityManager 对象
        DefaultWebSecurityManager defaultWebSecurityManager = new DefaultWebSecurityManager();

        // 2.创建加密对象，并设置相关属性
        HashedCredentialsMatcher matcher = new HashedCredentialsMatcher();
        // 2.1.采用 md5 加密
        matcher.setHashAlgorithmName("md5");
        // 2.2.迭代加密次数
        matcher.setHashIterations(3);

        // 3.将加密对象存储到 myRealm 中
        myRealm.setCredentialsMatcher(matcher);

        // 4.将 myRealm 存入 defaultWebSecurityManager 对象
        defaultWebSecurityManager.setRealm(myRealm);
        //4.5 设置 rememberMe
        defaultWebSecurityManager.setRememberMeManager(rememberMeManager());
        // 5.返回
        return defaultWebSecurityManager;
    }

    /**
     * cookie 属性设置
     *
     * @return
     */
    public SimpleCookie rememberMeCookie() {
        SimpleCookie cookie = new SimpleCookie("rememberMe");
        //设置跨域
        //cookie.setDomain(domain);
        cookie.setPath("/");
        cookie.setHttpOnly(true);
        cookie.setMaxAge(30 * 24 * 60 * 60);
        return cookie;
    }

    /**
     * 创建 Shiro 的 cookie 管理对象
     *
     * @return
     */
    public CookieRememberMeManager rememberMeManager() {
        CookieRememberMeManager cookieRememberMeManager = new CookieRememberMeManager();
        cookieRememberMeManager.setCookie(rememberMeCookie());
        cookieRememberMeManager.setCipherKey("1234567890987654".getBytes());
        return cookieRememberMeManager;
    }

    /**
     * 配置 Shiro 内置过滤器拦截范围
     *
     * @return
     */
    @Bean
    public DefaultShiroFilterChainDefinition shiroFilterChainDefinition() {
        DefaultShiroFilterChainDefinition definition = new DefaultShiroFilterChainDefinition();
        // 设置不认证可以访问的资源
        definition.addPathDefinition("/myController/userLogin", "anon");
        definition.addPathDefinition("/myController/login", "anon");
        // 设置需要进行登录认证的拦截范围
        definition.addPathDefinition("/**", "authc");
        //添加存在用户的过滤器（rememberMe）
        definition.addPathDefinition("/**","user");
        return definition;
    }
}

```



- controller修改

```java
    //登录认证验证 rememberMe
    @GetMapping("userLoginRm")
    public String userLogin(HttpSession session) {
        session.setAttribute("user","rememberMe");
        return "main";
    }

    /**
     * 登录认证
     *
     * @param name
     * @param pwd
     * @param session
     * @return
     */
    @GetMapping("userLogin")
    public String userLogin(String name, String pwd, @RequestParam(defaultValue = "false")boolean rememberMe,
                            HttpSession session) {
        // 1.获取 Subject 对象
        Subject subject = SecurityUtils.getSubject();
        // 2.封装请求数据到 token 对象中
        AuthenticationToken token = new UsernamePasswordToken(name, pwd, rememberMe);
        // 3.调用 login 方法进行登录认证
        try {
            subject.login(token);
            session.setAttribute("user", token.getPrincipal().toString());
            return "main";
        } catch (AuthenticationException e) {
            e.printStackTrace();
            System.out.println("登录失败");
            return "登录失败";
        }
    }

```







### 5. 整合缓存



![image-20250123164154029](https://minio.opentoolbox.cn/md-images/md/Shiro%20%E6%9D%83%E9%99%90%E6%A0%A1%E9%AA%8C/2026_05_02_695701.png)







#### 1. CacheManager

```java
public class RedisCacheManager implements CacheManager {
 
    // 每次执行缓存时，都会调用该方法，自动注入s 
    // 参数s为在ShiroConfig中设置的认证缓存或授权缓存的名字
    @Override
    public <K, V> Cache<K, V> getCache(String s) throws CacheException {
        // 自动去RedisCahce中找具体实现
        return new RedisCache<K, V>(s);
    }
    
}
```

> Shiro中提供了一个全局缓存管理器接口CacheManager，如果要实现自定义缓存管理器，必须要让自定义缓存管理器实现CacheManager接口。





#### 2. Cache<K, V>

> CacheManager底层真正实现缓存的是Cache<K，V>，因此还需要创建一个RedisCache才能真正实现自定义缓存，RedisCache同样要实现Cache接口。
>
> RedisCache中所有接口全部使用Redis来实现，从而实现Shiro与Redis的整合，至于什么时候调用RedisCache中的什么接口，由Shiro来决定，我们只需定义即可。
>
> Redis对于Shiro身份和权限的管理使用的数据结构是Hash，Key对应cacheName，field对应k，value对应v。



```java
public class RedisCache<K, V> implements Cache<K, V> {
 
    // 认证缓存或者授权缓存名名字
    private String cacheName;
 
    public RedisCache() {
 
    }
 
    public RedisCache(String cacheName) {
        this.cacheName = cacheName;
    }
 
    // 获取RedisTemplate实例
    private RedisTemplate getRedisTemplate() {
        // 从工厂中取出RedisTemplate实例
        RedisTemplate redisTemplate = (RedisTemplate) ApplicationContextUtils.getBean("redisTemplate");
        // 将Key的序列化规则设置为字符串
        redisTemplate.setKeySerializer(new StringRedisSerializer());
        // 将Hash中field的序列化规则设置为字符串
        redisTemplate.setHashKeySerializer(new StringRedisSerializer());
 
        return redisTemplate;
    }
 
    // 获取缓存
    @Override
    public V get(K k) throws CacheException {
        return (V) getRedisTemplate().opsForHash().get(this.cacheName, k.toString())
    }
 
    // 存入缓存
    @Override
    public V put(K k, V v) throws CacheException {
        getRedisTemplate().opsForHash().put(this.cacheName, k.toString(), v);
 
        return null;
    }
 
    // 删除缓存
    @Override
    public V remove(K k) throws CacheException {
        return (V) getRedisTemplate().opsForHash().delete(this.cacheName, k.toString());;
    }
 
    // 清空所有缓存
    @Override
    public void clear() throws CacheException {
        getRedisTemplate().delete(this.cacheName);
    }
 
    // 缓存数量
    @Override
    public int size() {
        return getRedisTemplate().opsForHash().size(this.cacheName).intValue();
    }
 
    // 获取所有Key
    @Override
    public Set<K> keys() {
        return getRedisTemplate().opsForHash().keys(this.cacheName);
    }
 
    // 获取所有Value
    @Override
    public Collection<V> values() {
        return getRedisTemplate().opsForHash().values(this.cacheName);
    }
 
}
```





#### 3. ShiroConfig配置

```java
@Configuration
public class ShiroConfig {
 
    // 创建ShiroFilter
    @Bean
    public ShiroFilterFactoryBean getShiroFilterFactoryBean(DefaultWebSecurityManager defaultWebSecurityManager) {
        ...
    }
 
    // 创建具有Web特性的SecurityManager
    @Bean
    public DefaultWebSecurityManager getDefaultWebSecurityManager(@Qualifier("getRealm") Realm realm) {
        ...
    }
 
    // 创建自定义Realm
    @Bean
    public Realm getRealm() {
       	...
 
        // 注入缓存管理器
        userRealm.setCacheManager(new RedisCacheManager());
        // 开启全局缓存
        userRealm.setCachingEnabled(true);
        // 开启认证缓存，并命名（真实的认证缓存名为cacheName）
        userRealm.setAuthenticationCachingEnabled(true);
        userRealm.setAuthenticationCacheName("authenticationCache");
        // 开启授权缓存，并命名（真实的授权缓存名为完整包名+cacheName）
        userRealm.setAuthorizationCachingEnabled(true);
        userRealm.setAuthorizationCacheName("authorizationCache");
 
        return userRealm;
    }
 
}
```



#### 4. 序列化

> 按照上文的配置方式，Salt是直接被ByteSource存储，没有被序列化的。





```java
// 获取加密的密码和Salt，Shiro自动进行认证
if (user != null) {
    return new SimpleAuthenticationInfo(username, user.getPassword(), ByteSource.Util.bytes(user.getSalt()), this.getName());
}
```



> 在Shiro认证过程中，Salt也要随着Username和Password一起被存入缓存。Username和Password被String序列化和反序列化，而Salt（ByteSource）也需要进行序列化和反序列化。
>
> 在shiro包中创建salt包，在salt包中创建能够被Redis序列化和反序列化ByteSource



```java
public class MyByteSource implements ByteSource, Serializable {
 
    private byte[] bytes;
    private String cachedHex;
    private String cachedBase64;
 
    public MyByteSource() {
 
 }
 
 public MyByteSource(byte[] bytes) {
        this.bytes = bytes;
    }
 
    public MyByteSource(char[] chars) {
        this.bytes = CodecSupport.toBytes(chars);
    }
 
    public MyByteSource(String string) {
        this.bytes = CodecSupport.toBytes(string);
    }
 
    public MyByteSource(ByteSource source) {
        this.bytes = source.getBytes();
    }
 
    public MyByteSource(File file) {
        this.bytes = (new MyByteSource.BytesHelper()).getBytes(file);
    }
 
    public MyByteSource(InputStream stream) {
        this.bytes = (new MyByteSource.BytesHelper()).getBytes(stream);
    }
 
    public static boolean isCompatible(Object o) {
        return o instanceof byte[] || o instanceof char[] || o instanceof String || o instanceof ByteSource || o instanceof File || o instanceof InputStream;
    }
 
    @Override
    public byte[] getBytes() {
        return this.bytes;
    }
 
    @Override
    public boolean isEmpty() {
        return this.bytes == null || this.bytes.length == 0;
    }
 
    @Override
    public String toHex() {
        if (this.cachedHex == null) {
            this.cachedHex = Hex.encodeToString(this.getBytes());
        }
 
        return this.cachedHex;
    }
 
    @Override
    public String toBase64() {
        if (this.cachedBase64 == null) {
            this.cachedBase64 = Base64.encodeToString(this.getBytes());
        }
 
        return this.cachedBase64;
    }
 
    @Override
    public String toString() {
        return this.toBase64();
    }
 
    @Override
    public int hashCode() {
        return this.bytes != null && this.bytes.length != 0 ? Arrays.hashCode(this.bytes) : 0;
    }
 
    @Override
    public boolean equals(Object o) {
        if (o == this) {
            return true;
        } else if (o instanceof ByteSource) {
            ByteSource bs = (ByteSource)o;
            return Arrays.equals(this.getBytes(), bs.getBytes());
        } else {
            return false;
        }
    }
 
    private static final class BytesHelper extends CodecSupport {
        private BytesHelper() {
        }
 
        public byte[] getBytes(File file) {
            return this.toBytes(file);
        }
 
        public byte[] getBytes(InputStream stream) {
            return this.toBytes(stream);
        }
    }
 
}
```





> 注意，不能将MyByteSource继承SimpleByteSource，因为SimpleByteSource没有无参构造，因此只能实现序列化而不能实现反序列化，因为Salt被Redis反序列化时，需要调用MyByteSource的无参构造，因此MyByteSource只能实现ByteSource。



```java
// 获取加密的密码和Salt，Shiro自动进行认证
if (user != null) {
    return new SimpleAuthenticationInfo(username, user.getPassword(), new MyByteSource(user.getSalt()), this.getName());
}
```