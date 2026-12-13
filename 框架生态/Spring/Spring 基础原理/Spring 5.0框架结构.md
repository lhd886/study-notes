# Spring 5.0 框架结构

## 一、简介

### 1.  框架图

![img](https://minio.opentoolbox.cn/md-images/md/Spring%205.0%E6%A1%86%E6%9E%B6%E7%BB%93%E6%9E%84/2026_05_02_542560.png)



### 2. 模块依赖关系图

![img](https://minio.opentoolbox.cn/md-images/md/Spring%205.0%E6%A1%86%E6%9E%B6%E7%BB%93%E6%9E%84/2026_05_02_881398.png)



## 二、核心容器

> **核心容器(Core Containe)** : 提供了Spring框架的基本功能，是其它模块建立的基础，有 spring-core、spring-beans、spring-context、spring-context-support和spring-expression(Expression Language、SpEL)组成。spring-beans和spring-core是spring框架的核心模块。



### 1. spring-core

提供了框架的基本组成部分，包括`控制翻转(Inversion of Control, IOC)`和`依赖注入(Dependency Injection, DI)`功能。



### 2. spring-beans

`提供了BeanFactory`，BeanFactory接口是spring框架中的核心接口，它是工厂模式的经典实现。BeanFactory使用控制翻转对应用程序的配置和依赖性规范与实际的应用程序代码进行了分离。但BeanFactory容器实例化后并不会自动创建实例化Bean，只有当Bean被使用的时候BeanFactory容器才会对该Bean进行实例化与依赖关系的装配。



### 3. spring-context

spring-context模块构架与spring-core和spring-beans模块之上，提供了一个框架式的对象访问方式，是访问定义和配置的任意对象的媒介。它`扩展了BeanFactory`，为其增加了`Bean生命周期控制`、`框架事件体系`以及`资源加载透明化`等功能。

ApplicationContext是该模块的核心接口，它是BeanFactory的子类，与BeanFactory不同的是ApplicationContext容器实例化后会自动对所有的单实例Bean进行实例化与依赖关系的装配，使之处于待用状态



### 4. spring-context-support

用于将常见的第三方库集成到`spring`应用程序上下文中。该模块提供了高速缓存、任务调度、邮件访问等支持。



### 5. spring-expression

该模块是对JSP2.1规范中规定的统一表达式语言EL的扩展模块，它提供了强大的表达式语言去支持运行时查询和操作运行中的对象，该语言支持设置和获取属性值、属性分配、方法调用、访问数组、集合和索引器的内容、逻辑和算术运算、变量命名以及从Spring的IOC容器中以名称检索对象。它还支持列表投影、选择以及常用的列表聚合。

它的语法类似于传统的EL，但提供了额外的功能。最出色的要数函数调用和简单字符串的模板函数。这种语言的特性是基于 spring 产品的需求而设计， 他可以非常方便地同 spring IOC 进行交互。



## 三、切面功能

> **AOP 和设备支持(AOP)**: 由`spring-aop`、`spring-aspects`和 `spring-instrument` 3个模块组成。



### 1. spring-aop

spring-aop 是spring的另一个核心模块，提供了一个符合AOP要求的面相切面的编程实现。作为继OOP之后，对程序员影响最大的编程思想之一，AOP极大的开拓了人们对于编程的思路。

在spring中，以JDK动态代理的技术为基础，设计出了一系列的AOP横切实现，比如：前置通知、返回通知和异常通知等。同时使用 Pointcut 接口匹配切入点，可以使用现有的切入点设计横切面；也可以扩展相关方法根据需求进行切入，将代码按照功能进行分离，以便干净的解耦。



### 2. spring-aspects

提供了与`AspectJ`的集成功能，主要是为`AOP`提供了多种实现方法。



### 3. spring-instrument

该模块是`spring-aop`的一个支援模块，提供了类植入(Instrumentation)支持和类加载器的实现。主要作用于JVM启动时，生成一个代理类，程序员通过代理类在运行时修改类的字节，从而改变一个类的功能，实现`AOP`的功能。





## 四、数据访问与集成

> **数据访问与集成(Data Access/Integration)**: 由`spring-jdbc`、`spring-orm`、`spring-oxm`、`spring-jms`和`spring-tx`组成。



### 1. spring-jdbc

spring-jdbc模块是spring提供的JDBC抽象层，消除了繁琐的编码以及数据库厂商特有的错误代码解析。用于简化JDBC，主要提供JDBC的模板方法、关系数据库对象化方式、事务管理来简化JDBC编程，主要实现类有JdbcTemplate、SimpleJdbcTemplate以及NamedParameterJdbcTemplate。



### 2. spring-orm

`spring-orm`模块是`ORM`的支持模块，主要集成`Hibernate`、`Java Persistence API(JPA)`和`Java Data Object(JDO)`用于资源管理、数据访问对象(DAO)的实现和事务策略。



### 3. spring-oxm

`spring-jms`模块(Java Message Service)为Java消息传递服务，能够发送和接收信息，自Spring Framework 4.1 以后，它还提供了对`spring-messaging`模块的继承。



### 4. spring-jms

`spring-jms`模块(Java Message Service)为Java消息传递服务，能够发送和接收信息，自Spring Framework 4.1 以后，它还提供了对`spring-messaging`模块的继承。



### 5. spring-tx

`spring-tx`模块是`spring-jdbc`事务控制实现模块，支持用于实现所有接口和所有`POJO`(普通Java对象)类的编程和声明式事务的管理。



## 五、Web模块

> 由`spring-websocket`、`spring-webmvc`、`spring-web`和`spring-webflux`组成



### 1. spring-web

spring-web模块为spring提供了最基础的web支持，主要建立在核心容器之上，通过Servlet或者Listeners来初始化IOC容器以及Web应用上下文，自动装载WebApplicationContext，也包含一些与web相关的支持，如：Struts集成类、文件上传支持的类、FIlter类和大量辅助工具类。



### 2. spring-webmvc

也称`web-servlet`模块，包含用于`Web`应用程序的`Spring MVC`和`REST Web Service`实现。Spring MVC框架提供了领域模型代码和`Web`表单之间的清晰分离，并与`Spring Framework`的所有其他功能集成。



### 3. spring-websocket

`Spring4.0`以后新增的模块，实现双工异步通讯协议，实现了`WebSocket`和`SocketJS`，提供`Socket`通信和`Web`端的推送功能



### 4. spring-webflux

是一个新的非堵塞函数式`Reactive Web`框架，可以用来建立异步的，非阻塞，事件驱动的服务，并且扩展性非常好。



## 六、消息(Messaging)

### 1. spring-messaging

`spring-messaging `是从 `Spring4.0` 开始新加入的一个模块，主要职责是为 `Spring` 框架集成一些基础的报文传送应用。



## 七、测试 (Test)

### 1. spring-test

`spring-test`模块主要为测试提供支持的，毕竟在不需要发布(程序)到你的应用服务器或者连接到其他企业设施的情况下能够执行一些集成测试或者其他测试对于任何企业都是非常重要的。

