# Spring 基础原理

## 一、相关概念

### 1. 初识Spring

> Spring家族

* 官网：https://spring.io，从官网我们可以大概了解到：

  * Spring能做什么:用以开发web、微服务以及分布式系统等,光这三块就已经占了JavaEE开发的九成多。
  * Spring并不是单一的一个技术，而是一个大家族，可以从官网的`Projects`中查看其包含的所有技术。

* Spring发展到今天已经形成了一种开发的生态圈,Spring提供了若干个项目,每个项目用于完成特定的功能。

  * Spring已形成了完整的生态圈，也就是说我们可以完全使用Spring技术完成整个项目的构建、设计与开发。

  * Spring有若干个项目，可以根据需要自行选择，把这些个项目组合起来，起了一个名称叫==全家桶==，如下图所示

![image-20231130110831434](https://minio.opentoolbox.cn/md-images/md/Spring%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_02_262452.png)

**常用技术**



![image-20231130110921127](https://minio.opentoolbox.cn/md-images/md/Spring%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_02_735048.png)

* `Spring Framework`:  Spring框架，是Spring中最早最核心的技术，也是所有其他技术的基础。
* `SpringBoot`: Spring是来简化开发，而SpringBoot是来帮助Spring在简化的基础上能更快速进行开发。
* `SpringCloud`: 这个是用来做分布式之微服务架构的相关开发。





### 2. Spring系统架构

> * Spring Framework是Spring生态圈中最基础的项目，是其他项目的根基。
>
> * Spring Framework的发展也经历了很多版本的变更，每个版本都有相应的调整

![image-20231130111138522](https://minio.opentoolbox.cn/md-images/md/Spring%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_02_297027.png)

> 

![image-20231130111227678](https://minio.opentoolbox.cn/md-images/md/Spring%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_02_922535.png)





## 二、IOC容器管理



### 1.  bean基础配置

#### 1.1 bean 配置id和calss

> xml格式
>
> ```java
> <bean id="" class=""/>
> ```

![image-20231130195558521](https://minio.opentoolbox.cn/md-images/md/Spring%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_02_366577.png)



> 注意事项：
>
> - id必须唯一
> - class属性能不能写接口



#### 1.2 bean 配置name

**配置说明**

![image-20231130212352223](https://minio.opentoolbox.cn/md-images/md/Spring%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_02_031570.png)



> 步骤1：配置别名

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd">

    <!--name:为bean指定别名，别名可以有多个，使用逗号，分号，空格进行分隔-->
    <bean id="bookService" name="service service4 bookEbi" class="com.itheima.service.impl.BookServiceImpl">
        <property name="bookDao" ref="bookDao"/>
    </bean>

    <!--scope：为bean设置作用范围，可选值为单例singloton，非单例prototype-->
    <bean id="bookDao" name="dao" class="com.itheima.dao.impl.BookDaoImpl"/>
</beans>
```

> 步骤2:  根据名称容器中获取bean对象

```java
public class AppForName {
    public static void main(String[] args) {
        ApplicationContext ctx = new ClassPathXmlApplicationContext("applicationContext.xml");
        //此处根据bean标签的id属性和name属性的任意一个值来获取bean对象
        BookService bookService = (BookService) ctx.getBean("service4");
        bookService.save();
    }
}
```







#### 1.3 bean 配置scope

**配置说明**

![image-20231130212631424](https://minio.opentoolbox.cn/md-images/md/Spring%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_02_493248.png)



**配置范围**

> - `singleton`：这是默认Scope，表示在整个bean容器中或者说是整个应用中只会有一个实例。
> - `prototype`：多例类型，表示每次从bean容器中都会获取到一个对应bean定义全新的实例。
> - `request`：仅适用于Web环境下的ApplicationContext，表示每一个HttpRequest生命周期内会有一个单独的实例，即每一个Http请求都会拥有一个单独的实例。
> - `session`：仅适用于Web环境下的ApplicationContext，表示每一个HttpSession生命周期内会有一个单独的实例，即每一个HttpSession下都会拥有一个单独的实例，即每一个用户都将拥有一个单独的实例。
> - `globalSession`：仅适用于Web环境下的ApplicationContext，一般来说是Portlet环境下。表示每一个全局的Http Session下都会拥有一个单独的实例。
> - `application`：仅适用于Web环境下的ApplicationContext，表示在ServletContext生命周期内会拥有一个单独的实例，即在整个ServletContext环境下只会拥有一个实例。



### 2. bean 实例化

#### 2.1 获得bean实例

配置applicationContext.xml文件

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd">

    <bean id="bookDao" class="com.itheima.dao.impl.BookDaoImpl"/>

</beans>
```

获得bean的实例

```java
ApplicationContext ctx = new 
    ClassPathXmlApplicationContext("applicationContext.xml");
BookDao bookDao = (BookDao) ctx.getBean("bookDao");
BookDao bookDao = ctx.getBean("bookDao"，BookDao.class);
BookDao bookDao = ctx.getBean(BookDao.class);
```



#### 2.2 构造方法实例化

无参构造器

```xml
<bean id="personService" class="com.sue.cache.service.test7.PersonService">
</bean>
```

有参构造器

```xml
<bean id="personService" class="com.sue.cache.service.test7.PersonService">
    <constructor-arg index="0" value="susan"></constructor-arg>
    <constructor-arg index="1" ref="baseInfo"></constructor-arg>
</bean>
```

> 参数表示
>
> - index表示下标，从0开始。
> - value表示常量值
> - ref表示引用另一个bean



#### 2.3  Setter方法实例化

先定义实体

```java
@Data
public class Person {
    private String name;
    private int age;
}
```

然后在bean.xml文件中配置bean时，加上<property>标签设置bean所需参数。

```xml
<bean id="person" class="com.sue.cache.service.test7.Person">
    <property name="name" value="susan"></constructor-arg>
    <property name="age" value="18"></constructor-arg>
</bean>
```



#### 2.3 静态工厂实例化

这种方式的关键是需要定义一个工厂类，它里面包含一个创建bean的[静态方法](https://www.zhihu.com/search?q=静态方法&search_source=Entity&hybrid_search_source=Entity&hybrid_search_extra={"sourceType"%3A"answer"%2C"sourceId"%3A2602009794})。例如：

```java
public class BeanFactory {
    public static Person createPerson(String name, int age) {
        return new Person(name, age);
    }
}
```



定义实体类

```java
@AllArgsConstructor
@NoArgsConstructor
@Data
public class Person {
    private String name;
    private int age;
}
```



然后在bean.xml文件中配置bean时，通过factory-method参数指定静态工厂方法，同时通过<constructor-arg>设置相关参数。

```xml
<bean class="com.sue.cache.service.test7.SusanBeanFactory" factory-method="createPerson">
    <constructor-arg index="0" value="susan"></constructor-arg>
    <constructor-arg index="1" value="18"></constructor-arg>
</bean>
```







#### 2.4  实例工厂实例化

##### 方式一

定义实例工厂

```java
public class SusanBeanFactory {
    public Person createPerson(String name, int age) {
        return new Person(name, age);
    }
}
```



定义实体类

```java
@AllArgsConstructor
@NoArgsConstructor
@Data
public class Person {
    private String name;
    private int age;
}
```



然后bean.xml文件中配置bean时，需要先配置工厂bean。然后在配置实例bean时，通过factory-bean参数指定该工厂bean的引用。

```xml
<bean id="susanBeanFactory" class="com.sue.cache.service.test7.SusanBeanFactory">
</bean>
<bean factory-bean="susanBeanFactory" factory-method="createPerson">
    <constructor-arg index="0" value="susan"></constructor-arg>
    <constructor-arg index="1" value="18"></constructor-arg>
</bean>

```



##### 方式二

定义FactoryBean接口类

> 在它的[getObject方法](https://www.zhihu.com/search?q=getObject方法&search_source=Entity&hybrid_search_source=Entity&hybrid_search_extra={"sourceType"%3A"answer"%2C"sourceId"%3A2602009794})中可以实现我们自己的逻辑创建对象，并且在[getObjectType方法](https://www.zhihu.com/search?q=getObjectType方法&search_source=Entity&hybrid_search_source=Entity&hybrid_search_extra={"sourceType"%3A"answer"%2C"sourceId"%3A2602009794})中我们可以定义对象的类型。

```java
public class UserFactoryBean implements FactoryBean<User> {
    @Override
    public User getObject() throws Exception {
        return new User();
    }

    @Override
    public Class<?> getObjectType() {
        return User.class;
    }
}
```



然后在bean.xml文件中配置bean时，只需像普通的bean一样配置即可。

```xml
<bean id="userFactoryBean" class="com.sue.async.service.UserFactoryBean">
</bean>
```

> 注意：getBean("userFactoryBean");获取的是getObject方法中返回的对象。而getBean("&userFactoryBean");获取的才是真正的UserFactoryBean对象。



#### 2.5 注解标记实例化

> 常用的注解：
>
> - Controller 一般用在控制层
> - Service 一般用在业务层
> - Repository 一般用在数据层
> - Component 一般用在公共组件上

```java
@Service
public class PersonService {
    public String get() {
        return "data";
    }
}
```



**配置扫描路径**

- 在applicationContext.xml文件中使用<context:component-scan>标签

```xml

<context:component-scan base-package="com.sue.cache" />
```

- 在springboot的启动类上加上@ComponentScan注解

```java
@ComponentScan(basePackages = "com.sue.cache")
@SpringBootApplication
public class Application {

    public static void main(String[] args) {
        new SpringApplicationBuilder(Application.class).web(WebApplicationType.SERVLET).run(args);
    }
}
```

- 直接在[SpringBootApplication注解](https://www.zhihu.com/search?q=SpringBootApplication注解&search_source=Entity&hybrid_search_source=Entity&hybrid_search_extra={"sourceType"%3A"answer"%2C"sourceId"%3A2602009794})上加，它支持ComponentScan功能

```java
@SpringBootApplication(scanBasePackages = "com.sue.cache")
public class Application {
    
    public static void main(String[] args) {
        new SpringApplicationBuilder(Application.class).web(WebApplicationType.SERVLET).run(args);
    }
}
```

- 如果你需要扫描的类跟springboot的入口类，在同一级或者子级的包下面，无需指定scanBasePackages参数，spring默认会从入口类的同一级或者子级的包去找。

```java
@SpringBootApplication
public class Application {
    
    public static void main(String[] args) {
        new SpringApplicationBuilder(Application.class).web(WebApplicationType.SERVLET).run(args);
    }
}
```



### 3. bean 生命周期

#### 3.1 生命周期

##### 生命周期图

> 简要概括
>
> 1. 实例化（Instantiation）
> 2. 属性赋值（Populate）
> 3. 初始化（Initialization）
> 4. 销毁（Destruction）

![大厂高频面试题Spring Bean生命周期最详解 - 知乎](https://minio.opentoolbox.cn/md-images/md/Spring%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_02_292987.png)

##### 生命周期流程图

![Spring之Bean生命周期源码解析(一)_柚子茶1990的博客-CSDN博客_springbean的生命周期源码](https://minio.opentoolbox.cn/md-images/md/Spring%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_02_889552.png)





##### 生命周期流程步骤

> bean的生命周期
>
> * 初始化容器
>   * 1.创建对象(内存分配)
>   * 2.执行构造方法
>   * 3.执行属性注入(set操作)
>   * ==4.执行bean初始化方法==
> * 使用bean
>   * 1.执行业务操作
> * 关闭/销毁容器
>   * ==1.执行bean销毁方法==
>
> (3)关闭容器的两种方式:
>
> * ConfigurableApplicationContext是ApplicationContext的子类
>   * close()方法
>   * registerShutdownHook()方法





#### 3.2 设置生命周期

##### 基本使用

步骤一：创建相关实体类

```java
public class BookDaoImpl implements BookDao {
    public void save() {
        System.out.println("book dao save ...");
    }
    //表示bean初始化对应的操作
    public void init(){
        System.out.println("init...");
    }
    //表示bean销毁前对应的操作
    public void destory(){
        System.out.println("destory...");
    }
}
```



步骤二：配置生命周期

```xml
<bean id="bookDao" class="com.itheima.dao.impl.BookDaoImpl" init-method="init" destroy-method="destory"/>
```



步骤三：测试

```java
init...
book dao save
```

> 并未执行 destory方法
>
> 原因：
>
> * Spring的IOC容器是运行在JVM中
> * 运行main方法后,JVM启动,Spring加载配置文件生成IOC容器,从容器获取bean对象，然后调方法执行
> * main方法执行完后，JVM退出，这个时候IOC容器中的bean还没有来得及销毁就已经结束了
> * 所以没有调用对应的destroy方法



##### 关闭容器

方法一：**close关闭容器**

```java
ClassPathXmlApplicationContext ctx = new 
    ClassPathXmlApplicationContext("applicationContext.xml");
ctx.close();
```



方法二：**注册钩子关闭容器**

```java
ClassPathXmlApplicationContext ctx = new 
    ClassPathXmlApplicationContext("applicationContext.xml");
ctx.registerShutdownHook();
```



> **相同点:** 这两种都能用来关闭容器
>
> **不同点**: close()是在调用的时候关闭，registerShutdownHook()是在JVM退出前调用关闭。



方法三：**实现接口**

> 修改BookServiceImpl类，添加两个接口`InitializingBean`， `DisposableBean`并实现接口中的两个方法`afterPropertiesSet`和`destroy`

```java
public class BookServiceImpl implements BookService, InitializingBean, DisposableBean {
    private BookDao bookDao;
    public void setBookDao(BookDao bookDao) {
        this.bookDao = bookDao;
    }
    public void save() {
        System.out.println("book service save ...");
        bookDao.save(); 
    }
    // DisposableBean接口
    public void destroy() throws Exception {
        System.out.println("service destroy");
    }
    // InitializingBean接口
    public void afterPropertiesSet() throws Exception {
        System.out.println("service init");
    }
}
```





## 三、DI依赖注入

### 1. setter注入

步骤一：**创建实体类**

```java
public class BookServiceImpl implements BookService {
    private BookDao bookDao;
    public void setBookDao(BookDao bookDao) {
        this.bookDao = bookDao;
    }
}
```



步骤一：**xml文件配置**

```xml
<bean id="bookService" class="com.itheima.service.impl.BookServiceImpl">
	<property name="bookDao" ref="bookDao"/>
</bean>
<!-- 用于上面的bookDao引入 -->
<bean id="bookDao" class="com.itheima.dao.imipl.BookDaoImpl"/>
```



### 2. 构造器注入



**创建实体类**

```java
public class BookServiceImpl implements BookService{
    private BookDao bookDao;

    public BookServiceImpl(BookDao bookDao) {
        this.bookDao = bookDao;
    }

    public void save() {
        System.out.println("book service save ...");
        bookDao.save();
    }
}
```



创建配置xml

```xml
<bean id="bookDao" class="com.itheima.dao.impl.BookDaoImpl"/>
<bean id="bookService" class="com.itheima.service.impl.BookServiceImpl">
    <constructor-arg name="bookDao" ref="bookDao"/>
</bean>
```



### 3. 自动配置

> 自动装配的方式
>
> * 按类型（常用）
> * 按名称
> * 按构造方法
> * 不启用自动装配

**创建实体类**

```java
public interface BookDao {
    public void save();
}

public class BookDaoImpl implements BookDao {
    
    private String databaseName;
    private int connectionNum;
    
    public void save() {
        System.out.println("book dao save ...");
    }
}
public interface BookService {
    public void save();
}

public class BookServiceImpl implements BookService{
    private BookDao bookDao;

    public void setBookDao(BookDao bookDao) {
        this.bookDao = bookDao;
    }

    public void save() {
        System.out.println("book service save ...");
        bookDao.save();
    }
}
```





**xml引入配置**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd">

    <bean class="com.itheima.dao.impl.BookDaoImpl"/>
    <!--autowire属性：开启自动装配，通常使用按类型装配-->
    <bean id="bookService" class="com.itheima.service.impl.BookServiceImpl" autowire="byType"/>
    <!--autowire属性：开启自动装配，通常使用按类型装配-->
    <bean id="bookService" class="com.itheima.service.impl.BookServiceImpl" autowire="byName"/>

</beans>
```



注意：

1. 自动装配用于引用类型依赖注入，不能对简单类型进行操作
2. 使用按类型装配时（byType）必须保障容器中相同类型的bean唯一，推荐使用
3. 使用按名称装配时（byName）必须保障容器中具有指定名称的bean，因变量名与配置耦合，不推荐使用
4. 自动装配优先级低于setter注入与构造器注入，同时出现时自动装配配置失效



### 4. 集合注入



#### 4.1 创建实体类

```java
public interface BookDao {
    public void save();
}
    
public class BookDaoImpl implements BookDao {

    private int[] array;

    private List<String> list;

    private Set<String> set;

    private Map<String,String> map;

    private Properties properties;

     public void save() {
        System.out.println("book dao save ...");

        System.out.println("遍历数组:" + Arrays.toString(array));

        System.out.println("遍历List" + list);

        System.out.println("遍历Set" + set);

        System.out.println("遍历Map" + map);

        System.out.println("遍历Properties" + properties);
    }
	//setter....方法省略，自己使用工具生成
}
```





#### 4.2 注入数组类型数据

```xml
<property name="array">
    <array>
        <value>100</value>
        <value>200</value>
        <value>300</value>
    </array>
</property>
```

#### 4.3 注入List类型数据

```xml
<property name="list">
    <list>
        <value>itcast</value>
        <value>itheima</value>
        <value>boxuegu</value>
        <value>chuanzhihui</value>
    </list>
</property>
```

#### 4.4 注入Set类型数据

```xml
<property name="set">
    <set>
        <value>itcast</value>
        <value>itheima</value>
        <value>boxuegu</value>
        <value>boxuegu</value>
    </set>
</property>
```

#### 4.5 注入Map类型数据

```xml
<property name="map">
    <map>
        <entry key="country" value="china"/>
        <entry key="province" value="henan"/>
        <entry key="city" value="kaifeng"/>
    </map>
</property>
```

#### 4.6 注入Properties类型数据

```xml
<property name="properties">
    <props>
        <prop key="country">china</prop>
        <prop key="province">henan</prop>
        <prop key="city">kaifeng</prop>
    </props>
</property>
```



> * property标签表示setter方式注入，构造方式注入constructor-arg标签内部也可以写`<array>`、`<list>`、`<set>`、`<map>`、`<props>`标签
> * List的底层也是通过数组实现的，所以`<list>`和`<array>`标签是可以混用
> * 集合中要添加引用类型，只需要把`<value>`标签改成`<ref>`标签，这种方式用的比较少





## 四、核心容器



### 1.  配置环境

- 引入依赖

```xml
<!--控制上下文-->
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-context</artifactId>
    <version>5.2.10.RELEASE</version>
</dependency>
```



### 2. 创建容器

- 类路径下的XML配置文件

```java
ApplicationContext ctx = new ClassPathXmlApplicationContext("applicationContext.xml");
```



- 文件系统下的XML配置文件

```java
ApplicationContext ctx = new FileSystemXmlApplicationContext("D:\\workspace\\spring\\spring_10_container\\src\\main\\resources\\applicationContext.xml"); 
```



### 3. 容器类层次结构

![image-20231201165238091](https://minio.opentoolbox.cn/md-images/md/Spring%20%E5%9F%BA%E7%A1%80%E5%8E%9F%E7%90%86/2026_05_02_641023.png)