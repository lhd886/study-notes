# Spring AOP原理

## 一、AOP 简介

AOP是一种**编程范式**，AOP主要用于实现横切关注点（Cross-Cutting Concerns），用于在**不修改原始代码的情况下向现有应用程序添加新功能**。这种编程方式将应用程序分成许多独立的部分，称为切面。这些切面可以在应用程序的不同位置进行编写和维护，从而提高了应用程序的**可重用性和可维护性**。



**使用场景**

> - 统一登录认证
> - 统一日志处理
> - 统一方法执行时间统计
> - 统一的返回格式设置
> - 统一的异常处理
> - 事务的开启和提交等



**AOP 核心概念**

* 目标对象(Target)：原始功能去掉共性功能对应的类产生的对象，这种对象是无法直接完成最终工作的
* 代理(Proxy)：目标对象无法直接完成工作，需要对其进行功能回填，通过原始对象的代理对象实现



## 二、Spring AOP 实现

### 1. AOP的组成

- **切面（Aspect）**：定义 AOP 是针对某个统一的功能的，这个功能就叫做一个切面，比如用户登录功能或方法的统计日志，他们就各是一个切面。切面是由切点和通知组成的

- **连接点（Join Point）**：所有可能触发 AOP（拦截方法的点）就称为连接点

- **切点（Pointcut）**：切点的作用就是提供一组规则来匹配连接点，给满足规则的连接点添加通知，总的来说就是
  - 定义 AOP 拦截的规则的：切点相当于保存了众多连接点的一个集合（如果把切点看成一个表，而连接点就是表中一条一条的数据）

- **通知（Advice）**：切面的工作就是通知，通知规定了 AOP 执行的时机和执行的方法

> 前置通知 `@Before`：通知方法会在目标方法调用之前执行
> 后置通知 `@Afte`r：通知方法会在目标方法返回或者抛出异常后调用
> 返回之后通知 `@AfterReturning`：通知方法会在目标方法返回后调用
> 抛异常后通知：`@AfterThrowing`：通知方法会在目标方法爬出异常之后调用
> 环绕通知：`@Around`：通知包裹了被通知的方法，在被通知的方法通知之前和调用之后执行自定义的行为



### 2. 引入依赖

```xml
<!--Spring Boot AOP 切面编程-->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-aop</artifactId>
</dependency>
```

```xml
<!--Spring AOP-->
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-context</artifactId>
    <version>5.2.10.RELEASE</version>
</dependency>
<dependency>
    <groupId>org.aspectj</groupId>
    <artifactId>aspectjweaver</artifactId>
    <version>1.9.4</version>
</dependency>
```



### 3. 定义切面和切点

#### 3.1 基础实现

```java
@Aspect // 当前类是一个切面
@Component
public class UserAspect {
    // 定义一个切点（设置拦截规则）
    @Pointcut("execution(* com.example.springaop.controller.UserController.*(..))")
    public void pointcut() {
    }
}
```



#### 3.2 切点表达式说明

AspectJ 表达式语法

```java
@Pointcut("execution(* com.example.springaop.controller.UserController.*(..))")
```

常⽤的切点函数

```java
execution(<修饰符><返回类型><包.类.⽅法(参数)><异常>)
```



**AspectJ ⽀持三种通配符**

> `*`：匹配任意字符，只匹配⼀个元素（包，类，或⽅法，⽅法参数）
>
> `… `：匹配任意字符，可以匹配多个元素 ，在表示类时，必须和 * 联合使⽤。
>
> `+ `：表示按照类型匹配指定类的所有类，必须跟在类名后⾯，如 com.cad.Car+ ,表示继承该类的所有⼦类包括本身

**修饰符**

> - public 公共方法
> - *任意

**返回值**

> - void 返回没有值
> - String 返回值字符串
> - *任意

**包，通常不省略**

> com.gyf.crm 固定包
> com.gyf.crm.*.service crm 包下面子包任意（例如：com.gyf.crm.staff.service）
> com.gyf.crm… crm 包下面的所有子包（含自己）
> com.gyf.crm.*service… crm 包下面任意子包，固定目录 service，service 目录任意包

**类，通常不省略，但可以省略**

> UserServiceImpl 指定类
>
> *Impl 以 Impl 结尾
>
> User* 以 User 开头
>
> *任意

**方法名，不能省略**

> addUser 固定方法
>
> add* 以 add 开头
>
> *DO 以 DO 结尾
>
> *任意

**参数**

> () 无参
>
> (int) 一个整形
>
> (int,int)两个整型
>
> (…) 参数任意



#### 3.3 切点示例

execution(* com.cad.demo.User.*(…)) ：匹配 User 类⾥的所有⽅法
execution(* com.cad.demo.User+.*(…)) ：匹配该类的⼦类包括该类的所有⽅法
execution(* com.cad..(…)) ：匹配 com.cad 包下的所有类的所有⽅法
execution(* com.cad….(…)) ：匹配 com.cad 包下、⼦孙包下所有类的所有⽅法
execution(* addUser(String, int)) ：匹配 addUser ⽅法，且第⼀个参数类型是 String，第⼆个参数类型是 int



### 4. 实现通知方法

> 前置通知 `@Before`：通知方法会在目标方法调用之前执行
> 后置通知 `@Afte`r：通知方法会在目标方法返回或者抛出异常后调用
> 返回之后通知 `@AfterReturning`：通知方法会在目标方法返回后调用
> 抛异常后通知：`@AfterThrowing`：通知方法会在目标方法爬出异常之后调用
> 环绕通知：`@Around`：通知包裹了被通知的方法，在被通知的方法通知之前和调用之后执行自定义的行为





- 通过@Before，@After，@AfterReturning实现

```java
@Aspect // 当前类是一个切面
@Component
public class UserAspect {
    // 定义一个切点（设置拦截规则）
    @Pointcut("execution(* com.example.springaop.controller.UserController.*(..))")
    public void pointcut() {
    }

    // 定义 pointcut 切点的前置通知
    @Before("pointcut()")
    public void doBefore() {
        System.out.println("执行前置通知");
    }

    // 后置通知
    @After("pointcut()")
    public void doAfter() {
        System.out.println("执行后置通知");
    }

    // 返回之后通知
    @AfterReturning("pointcut()")
    public void doAfterReturning() {
        System.out.println("执行返回之后通知");
    }

    // 抛出异常之后通知
    @AfterThrowing("pointcut()")
    public void doAfterThrowing() {
        System.out.println("执行抛出异常之后通知");
    }
}

```



- 通过@Around实现

```java
@Aspect // 当前类是一个切面
@Component
public class UserAspect {
    // 定义一个切点（设置拦截规则）
    @Pointcut("execution(* com.example.springaop.controller.UserController.*(..))")
    public void pointcut() {
    }

    // 添加环绕通知
    @Around("pointcut()")
    public Object doAround(ProceedingJoinPoint joinPoint) {
        Object result = null;
        System.out.println("环绕通知：前置方法");
        try {
            // 执行拦截方法
            result = joinPoint.proceed();
        } catch (Throwable e) {
            e.printStackTrace();
        }
        System.out.println("环绕通知：后置方法");
        return result;
    }

    // 抛出异常之后通知
    @AfterThrowing("pointcut()")
    public void doAfterThrowing() {
        System.out.println("执行抛出异常之后通知");
    }
}
```





## 三、Spring AOP 实现原理

Spring AOP 是构建在**动态代理**基础上，因此 **Spring 对 AOP 的支持局限于方法级别的拦截**

默认情况下，实现了接⼝的类，使⽤ AOP 会基于 JDK ⽣成代理类，没有实现接⼝的类，会基于 CGLIB ⽣成代理类





### 1. JDK 动态代理

#### 实现代码

```java
//动态代理：使⽤JDK提供的api（InvocationHandler、Proxy实现），此种⽅式实现，要求被
代理类必须实现接⼝
    public class PayServiceJDKInvocationHandler implements InvocationHandler {

        //⽬标对象即就是被代理对象
        private Object target;

        public PayServiceJDKInvocationHandler( Object target) {
            this.target = target;
        }

        //proxy代理对象
        @Override
        public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
            //1.安全检查
            System.out.println("安全检查");
            //2.记录⽇志
            System.out.println("记录⽇志");
            //3.时间统计开始
            System.out.println("记录开始时间");
            //通过反射调⽤被代理类的⽅法
            Object retVal = method.invoke(target, args);
            //4.时间统计结束
            System.out.println("记录结束时间");
            return retVal;
        }
        
        public static void main(String[] args) {
            PayService target= new AliPayService();
            //⽅法调⽤处理器
            InvocationHandler handler = new PayServiceJDKInvocationHandler(target);
            //创建⼀个代理类：通过被代理类、被代理实现的接⼝、⽅法调⽤处理器来创建
            PayService proxy = (PayService) Proxy.newProxyInstance(
                target.getClass().getClassLoader(),new Class[]{PayService.class},handler);
            proxy.pay();
        }
    }
```



### 2. CGLIB 动态代理

#### 代码实现

```java
public class PayServiceCGLIBInterceptor implements MethodInterceptor {
    //被代理对象
    private Object target;

    public PayServiceCGLIBInterceptor(Object target){
        this.target = target;
    }

    @Override
    public Object intercept(Object o, Method method, Object[] args, MethodProxymethodProxy)throws Throwable {
        //1.安全检查
        System.out.println("安全检查");
        //2.记录⽇志
        System.out.println("记录⽇志");
        //3.时间统计开始
        System.out.println("记录开始时间");
        //通过cglib的代理⽅法调⽤
        Object retVal = methodProxy.invoke(target, args);
        //4.时间统计结束
        System.out.println("记录结束时间");
        return retVal;
    }

    public static void main(String[] args) {
        PayService target= new AliPayService();
        PayService proxy= (PayService) Enhancer.create(target.getClass(),
                                                       new PayServiceCGLIBInterceptor(target));
        proxy.pay();
    }
}
```



### 3. 代理对比

- JDK 实现，要求被代理类必须实现接口，之后是通过 InvocationHander 及 Proxy，在运行时动态的在内存中生成了代理对象，该代理对象是通过实现同样的接口实现（类似静态代理接口实现的方式），只是该代理类是在运行期时，动态的织入统一的业务逻辑字节码来完成的
- CGLIB 实现，被代理类可以不实现接口，是通过继承被代理类，在运行时动态的生成代理类对象，这种方式实现方式效率高

### 4.  生成代理的时机:织入（Weaving）

织入是把切面应用到目标对象并创建新的代理对象的过程，切面在指定的连接点被织入到目标对象中

在目标对象的生命周期中有多个点可以进行织入

> 1. **编译期**：切面在目标类编译时被织入，这种方法需要特殊的编译器，AspectJ 的织入编译器就是以这种方式织入切面的
> 2. **类加载期**：切面在目标类加载到 JVM 时被织入，这种方式需要特殊的类加载器，它可以在目标类被引入应用之前增强该目标类的字节码，AspectJ5 的加载时织入 （load-time weaving. LTW）就支持以这种方式织入切面
> 3. **运行期**：切面在应用运行的某一时刻被织入，一般情况下，在织入切面时，AOP容器会为目标对象动态创建一个代理对象，Spring AOP 就是以这种方式织入切面的



## 四、Spring AOP 工作流程

### 流程1:Spring容器启动

* 容器启动就需要去加载bean,哪些类需要被加载呢?
* 需要被增强的类，如:BookServiceImpl
* 通知类，如:MyAdvice
* 注意此时bean对象还没有创建成功



### 流程2:读取所有切面配置中的切入点

> 下面这个例子中有两个切入点的配置，但是第一个`ptx()`并没有被使用，所以不会被读取。

![image-20231201183906712](https://minio.opentoolbox.cn/md-images/md/Spring%20AOP%E5%8E%9F%E7%90%86/2026_05_02_715010.png)



### 流程3:初始化bean

判定bean对应的类中的方法是否匹配到任意切入点

* 注意第1步在容器启动的时候，bean对象还没有被创建成功。

* 要被实例化bean对象的类中的方法和切入点进行匹配

![image-20231201184015107](https://minio.opentoolbox.cn/md-images/md/Spring%20AOP%E5%8E%9F%E7%90%86/2026_05_02_911835.png)

> * 匹配失败，创建原始对象,如`UserDao`
>   * 匹配失败说明不需要增强，直接调用原始对象的方法即可。
> * 匹配成功，创建原始对象（==目标对象==）的==代理==对象,如:`BookDao`
>   * 匹配成功说明需要对其进行增强
>   * 对哪个类做增强，这个类对应的对象就叫做目标对象
>   * 因为要对目标对象进行功能增强，而采用的技术是动态代理，所以会为其创建一个代理对象
>   * 最终运行的是代理对象的方法，在该方法中会对原始方法进行功能增强



### 流程4:获取bean执行方法

* 获取的bean是原始对象时，调用方法并执行，完成操作
* 获取的bean是代理对象时，根据代理对象的运行模式运行原始方法与增强的内容，完成操作