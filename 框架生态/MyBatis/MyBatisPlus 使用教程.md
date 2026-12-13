# MyBatisPlus 使用教程

## 1. 简介

MyBatis-Plus（简称 MP）是一个 MyBatis的增强工具，在 MyBatis 的基础上只做增强不做改变，为 简化开发、提高效率而生。

官方地址: http://mp.baomidou.com

## 2. 配置相关信息

### （1）maven坐标

```xml
<!--mybatis-plus start配置-->
<dependency>
    <groupId>com.baomidou</groupId>
    <artifactId>mybatis-plus-boot-starter</artifactId>
    <version>3.5.1</version>
</dependency> 
```

### （2）yml配置数据源信息

```yaml
spring:
  # 配置数据源信息
  datasource:
    # 配置数据源类型
    type: com.zaxxer.hikari.HikariDataSource
    # 配置连接数据库信息
    driver-class-name: com.mysql.cj.jdbc.Driver
    url: jdbc:mysql://localhost:3306/mybatis_plus?characterEncoding=utf8&useSSL=false
    username: root
    password: 123456
```

> **1、驱动类driver-class-name**
>
>  spring boot 2.0（内置jdbc5驱动），驱动类使用：driver-class-name: com.mysql.jdbc.Driver
>
>  spring boot 2.1及以上（内置jdbc8驱动），驱动类使用： driver-class-name: com.mysql.cj.jdbc.Driver
>
> **2、连接地址url**
>
> **MySQL5.7版本的url**：
> jdbc:mysql://localhost:3306/mybatis_plus?characterEncoding=utf-8&useSSL=false
>
> **MySQL8.0版本的url**：
>
>  jdbc:mysql://localhost:3306/mybatis_plus?serverTimezone=GMT%2B8&characterEncoding=utf-8&useSSL=false 
>
> 否则运行测试用例报告如下错误： java.sql.SQLException: The server time zone value 'ÖÐ¹ú±ê×¼Ê±¼ä' is unrecognized or represents more

### （3）yml全局设置置MyBatisPlus属性

```yaml
mybatis-plus:
  configuration:
    # 配置MyBatis日志
    log-impl: org.apache.ibatis.logging.stdout.StdOutImpl
  global-config:
    db-config:
      # 配置MyBatis-Plus操作表的默认前缀
      table-prefix: t_
      # 配置MyBatis-Plus的主键策略
      id-type: assign_id
```

### （4） 创建mybatisplus配置类

在config包下创建**MybatisPlusConfig**的配置类

```java
@Configuration
@MapperScan("com.mybatisplus.mapper") // 创建实体类的mapper映射类
public class MybatisPlusConfig {
    @Bean
    public MybatisPlusInterceptor mybatisPlusInterceptor(){
        MybatisPlusInterceptor interceptor = new MybatisPlusInterceptor();
        //添加分页插件 DbType.MYSQL指定分页类型
        interceptor.addInnerInterceptor(new
                PaginationInnerInterceptor(DbType.MYSQL));
        //添加乐观锁插件
        interceptor.addInnerInterceptor(new OptimisticLockerInnerInterceptor());
        return interceptor;
    }
}
```



## 3. 整体创建过程

用一个user示例描述

### （1）创建实体类

```java
@Data // 自动生成函数
public class User {
    private int id;
    private int sex;
    private int age;
    private String username;
    private String password;
    private int isDelete;
}
```

### （2）创建实体类的mapper映射接口

- 继承BaseMapper后能够使用很多写好的sql操作函数

```java
@Repository // 持久层
public interface UserMapper extends BaseMapper<User> {
}
```

- 基本使用

```java
@SpringBootTest
public class MapperTest {

    @Autowired
    private UserMapper userMapper;

    @Test
    public void testSelectList(){
        userMapper.selectList(null).forEach(System.out::println);
    }
}
```



### （3）创建Service接口

> UserService继承IService模板提供的基础功能

```java
public interface UserService extends IService<User> {
}
```

### （4）创建ServiceImpl类

> - ServiceImpl实现了IService，提供了IService中基础功能的实现
>
> - 若ServiceImpl无法满足业务需求，则可以使用自定的UserService定义方法，并在实现类中实现

```java
@Service // 业务层
public class UserServiceImpl extends ServiceImpl<UserMapper, User> implements UserService {
}
```

- 使用示例

```java
@Autowired
private UserService userService;

@Test
public void testGetCount(){
long count = userService.count();
System.out.println("总记录数：" + count);
}
```

## 4. 常用注解

### （1）@TableName

- 作用设置该类对应数据库的别名

```java
@TableName("t_user")
public void User{
}
```

### （2）@TableId

- 作用：在实体类中id属性上通过@TableId将其标识为主键，即可成功执行SQL语句

```java
public void User{
    @TableId
    private Long id;
}
```



- value=>**设置id别名**，type=> **设置id生成的策略**

  > - value的值是该属性对应的数据库里面的字段
  > - type 设置id生成的策略
  >   - ASSIGN_ID：雪花算法（默认），与数据库id是否设置自增无关
  >   - ASSIGN_UUID：uuid
  >   - AUTO：自增，该类型请确保数据库设置了id自增，

```java
public void User{
    @TableId(value = "uid",type = IdType.ASSIGN_ID)
    private Long id;
}
```



### （3）@TableField

- 作用：设置属性的别名，与数据库想对应

```java
public void User{
    private Long id;
    @TableField("username") // 该属性对应数据库表里的username的字段
    private String name;
}
```



### （4）@TableLogic

- 作用：用于定义逻辑删除的字段。

```java
public void User{
    private Long id;
   	@TableLogic
    private int isDelete; // 该字段用于逻辑删除
}
```

### （5）@Version

- 作用：设置乐观锁

```java
@Data
public class Goods {
    private int id;
    private String code;
    private int count;
    private double price;
    @Version
    private int version;
}
```



## 5. 条件构造器



### （1）QueryWrapper

- 基本常用的查询示例

```java
// 1.模糊查询  like %a%
queryWrapper.like("username", "a");

// 2. 字段值age大于1
queryWrapper.gt("age", 1);

// 3. 字段值age小于30
queryWrapper.le("age", 30);

// 4. 字段值age位于10到20之间
queryWrapper.between("age", 10, 20);

// 5. email字段的值不为空
queryWrapper.isNotNull("email");

// 6. email字段的为空
queryWrapper.isNull("email");

// 7. 按age降序查询用户，如果age相同则按id升序排列
queryWrapper.orderByDesc("age").orderByAsc("id");

// 8. 链式函数 and函数保证优先级
queryWrapper.like("username", "a").and(i -> i.gt("age", 20).or().isNull("email"));

// 9. 实现子查询
queryWrapper.inSql("id", "select id from t_user where id <= 3");
```

- 使用示例

```java
// 查询信息
QueryWrapper<User> queryWrapper = new QueryWrapper<>();
queryWrapper.like("username", "a")
				.between("age", 20, 30)
				.isNotNull("email");
List<User> list = userMapper.selectList(queryWrapper);
```

```java
// 更新信息
queryWrapper
		.like("username", "a")
		.gt("age", 20)
		.or()
		.isNull("email");
User user = new User();
user.setAge(18);
user.setEmail("user@atguigu.com");
int result = userMapper.update(user, queryWrapper);
```



### （2）UpdateWrapper

- 与QueryWrapper不通的是，UpdateWrapper可以设置值

```java
UpdateWrapper<User> updateWrapper = new UpdateWrapper<>();
updateWrapper
		.set("age", 18)
		.set("email", "user@atguigu.com")
		.like("username", "a")
		.and(i -> i.gt("age", 20).or().isNull("email"));
int result = userMapper.update(null, updateWrapper);
```



### （3）condition

> 此属性用于判断先行条件是否满足，满足以后再进行sql语句的组装

```java
String username = null;
Integer ageBegin = 10;
Integer ageEnd = 24;

QueryWrapper<User> queryWrapper = new QueryWrapper<>();
queryWrapper
	.like(StringUtils.isNotBlank(username), "username", "a")
    .ge(ageBegin != null, "age", ageBegin)
	.le(ageEnd != null, "age", ageEnd);

List<User> users = userMapper.selectList(queryWrapper);
```



### （4）LambdaQueryWrapper

- 作用：通过   类名.get 来防止字段名书写错误

```java
//定义查询条件，有可能为null（用户未输入）
String username = "a";
Integer ageBegin = 10;
Integer ageEnd = 24;
LambdaQueryWrapper<User> queryWrapper = new LambdaQueryWrapper<>();
//避免使用字符串表示字段，防止运行时错误
queryWrapper
	.like(StringUtils.isNotBlank(username), User::getName, username)
	.ge(ageBegin != null, User::getAge, ageBegin)
	.le(ageEnd != null, User::getAge, ageEnd);

List<User> users = userMapper.selectList(queryWrapper);
users.forEach(System.out::println);
```



### （5）LambdaUpdateWrapper

```java
//组装set子句
LambdaUpdateWrapper<User> updateWrapper = new LambdaUpdateWrapper<>();
updateWrapper
		.set(User::getAge, 18)
		.set(User::getEmail, "user@atguigu.com")
		.like(User::getName, "a")
		.and(i -> i.lt(User::getAge, 24).or().isNull(User::getEmail)); //lambda表达式内的逻辑优先运算
User user = new User();
int result = userMapper.update(user, updateWrapper);
System.out.println("受影响的行数：" + result);
```



## 6. 插件

### （1）分页插件

- 在配置类里面设置分页插件，上面创建配置类已经提到
- 基本的使用

```java
Page<User> page = new Page<>(1, 5);
userMapper.selectPage(page, null);
```



### （2）xml自定义分页

- Mapper中定义接口方法

```java
/**
* 根据年龄查询用户列表，分页显示
* @param page 分页对象,xml中可以从里面进行取值,传递参数 Page 即自动分页,必须放在第一位
* @param age 年龄
* @return
*/

Page<User> selectPageVo(@Param("page") Page<User> page, @Param("age") Integer age);
```

- Mapper.xml中编写SQL

```xml
<!--SQL片段，记录基础字段-->
<sql id="BaseColumns">id,username,age,email</sql>

<!--IPage<User> selectPageVo(Page<User> page, Integer age);-->
<select id="selectPageVo" resultType="User">
    
SELECT <include refid="BaseColumns"></include> FROM t_user WHERE age > #{age}
    
</select>
```

- 使用

```java
//设置分页参数
Page<User> page = new Page<>(1, 5);
userMapper.selectPageVo(page, 20);
//获取分页数据
List<User> list = page.getRecords();
list.forEach(System.out::println);
System.out.println("当前页："+page.getCurrent());
System.out.println("每页显示的条数："+page.getSize());
System.out.println("总记录数："+page.getTotal());
System.out.println("总页数："+page.getPages());
System.out.println("是否有上一页："+page.hasPrevious());
System.out.println("是否有下一页："+page.hasNext());z
```

## 7. 代码代码生成器

### （1）导入坐标

```xml
<!--代码生成器-->
<dependency>
    <groupId>com.baomidou</groupId>
    <artifactId>mybatis-plus-generator</artifactId>
    <version>3.5.1</version>
    <scope>test</scope>
</dependency>

<!--io-->
<dependency>
    <groupId>hu.blackbelt.bundles.swagger-parser</groupId>
    <artifactId>io.swagger.parser</artifactId>
    <version>1.0.47_1</version>
    <scope>test</scope>
</dependency>

<!--加载 freemarker-->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-freemarker</artifactId>
    <version>2.7.9</version>
    <scope>test</scope>
</dependency>

```

### （2）生成代码

```java
package com.security;

import com.baomidou.mybatisplus.generator.FastAutoGenerator;
import com.baomidou.mybatisplus.generator.config.OutputFile;
import com.baomidou.mybatisplus.generator.engine.FreemarkerTemplateEngine;

import java.util.Collections;

/**
 * @CreateTime: 2023/5/10
 * @Author: <==lhd==>
 * @Description: 代码生成
 */
public class CodeCreate {

        public static final String MYSQL_URL = "jdbc:mysql://localhost:3306/test";
        public static final String MYSQL_USERNAME = "root";
        public static final String MYSQL_PASSWORD = "19122133835";

        public static final String FILE_PATH = "D:\\Project\\Java_project\\springBootStudy\\springboot_security\\src\\main\\java";
        public static final String FILE_PATH_MAPPER = "D:\\Project\\Java_project\\springBootStudy\\springboot_security\\src\\main\\resources\\mapper";

        public static final String AUTHOR = "lhd";

        // "com.baomidou.mybatisplus.samples.generator"
        public static final String PACKAGE_PARENT = "com.security";

        // "system"
        public static final String PACKAGE_MODULE_NAME = "";

        // 过滤前缀
        public static final String[] TABLE_PREFIX = {"t_","v_"};


    public static void createCode(String tableName){
        FastAutoGenerator.create(MYSQL_URL, MYSQL_USERNAME, MYSQL_PASSWORD)
                .globalConfig(builder -> {
                    builder.author(AUTHOR) // 设置作者
                            .enableSwagger() // 开启 swagger 模式
                            .fileOverride() // 覆盖已生成文件
                            .outputDir(FILE_PATH); // 指定输出目录
                })
                .packageConfig(builder -> {
                    builder.parent(PACKAGE_PARENT) // 设置父包名
                            .moduleName(PACKAGE_MODULE_NAME) // 设置父包模块名
                            .pathInfo(Collections.singletonMap(OutputFile.mapperXml, FILE_PATH_MAPPER)); // 设置mapperXml生成路径
                })
                .strategyConfig(builder -> {
                    builder.addInclude(tableName) // 设置需要生成的表名
                            .addTablePrefix(TABLE_PREFIX[0], TABLE_PREFIX[1]); // 设置过滤表前缀
                })
                .templateEngine(new FreemarkerTemplateEngine()) // 使用Freemarker引擎模板，默认的是Velocity引擎模板
                .execute();
    }


    public static void main(String[] args) {
        createCode("role");
    }
}

```

新的一版

```java
import com.baomidou.mybatisplus.generator.FastAutoGenerator;
import com.baomidou.mybatisplus.generator.config.OutputFile;
import com.baomidou.mybatisplus.generator.engine.FreemarkerTemplateEngine;

import java.util.Collections;

/**
 * @CreateTime: 2023/5/10
 * @Author: <==lhd==>
 * @Description: 代码生成
 */
public class CodeCreate {

    public static final String MYSQL_URL = "jdbc:mysql://localhost:3306/test";
    public static final String MYSQL_USERNAME = "root";
    public static final String MYSQL_PASSWORD = "19122133835";
    public static final String FILE_PATH = "\\src\\main\\java";
    public static final String FILE_PATH_MAPPER = "\\src\\main\\resources\\mapper";
    public static final String AUTHOR = "lhd";
    public static final String[] TABLE_PREFIX = {"t_", "v_"};// 过滤前缀


    /**
     * 生成代码
     *
     * @param projectPath - 项目的绝对路径
     * @param tableName   - 表名
     */
    public static void createCode(String projectPath, String packageName, String tableName) {
        FastAutoGenerator.create(MYSQL_URL, MYSQL_USERNAME, MYSQL_PASSWORD)
                .globalConfig(builder -> {
                    builder.author(AUTHOR) // 设置作者
                            .enableSwagger() // 开启 swagger 模式
                            .fileOverride() // 覆盖已生成文件
                            .outputDir(projectPath + FILE_PATH); // 指定输出目录
                })
                .packageConfig(builder -> {
                    builder.parent(packageName) // 设置父包名
                            .moduleName("") // 设置父包模块名
                            .pathInfo(Collections.singletonMap(OutputFile.mapperXml, projectPath + FILE_PATH_MAPPER)); // 设置mapperXml生成路径
                })
                .strategyConfig(builder -> {
                    builder.addInclude(tableName) // 设置需要生成的表名
                            .addTablePrefix(TABLE_PREFIX[0], TABLE_PREFIX[1]); // 设置过滤表前缀
                })
                .templateEngine(new FreemarkerTemplateEngine()) // 使用Freemarker引擎模板，默认的是Velocity引擎模板
                .execute();
    }


    public static void main(String[] args) {
        String projectPath = "D:\\Project\\Java_project\\springBootStudy\\springboot_security";
        String packageName = "com.security";
        String tableName = "user_role";
        createCode(projectPath, packageName, tableName);
    }
}
```

