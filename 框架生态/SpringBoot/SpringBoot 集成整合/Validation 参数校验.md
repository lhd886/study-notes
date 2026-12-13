# Validation 参数校验

## 一、引入依赖

```xml
<!-- validation 参数校验 -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-validation</artifactId>
</dependency>
```



## 二、注解使用

### 1. 声明注解

> 主要用于标记哪些类、哪些对象需要进行参数校验

|  校验注解  |   使用范围   |                             说明                             |
| :--------: | :----------: | :----------------------------------------------------------: |
| @Validated | 任何非原子类 | @Validated：提供了一个分组功能，可以在入参验证时，根据不同的分组采用不同的验证机制; @Validated：可以用在类型、方法和方法参数上。但是不能用在成员属性（字段）上; |
|   @Valid   | 任何非原子类 | @Valid：没有分组的功能; @Valid：可以用在方法、构造函数、方法参数和成员属性（字段）上，可以实现嵌套嵌套 |
|  两者比较  |              | 两者是否能用于成员属性（字段）上直接影响能否提供嵌套验证的功能。 |



#### @Validated

**分组功能**：声明需要检查的参数，并可以进行分组的功能

- 普通使用

```java
@PostMapping("/save/valid")
public RspDTO save(@RequestBody @Validated UserDTO userDTO) {
    userService.save(userDTO);
    return RspDTO.success();
}
```



- 使用分组功能

```java
import javax.validation.groups.Default;

public interface Create extends Default {
}

import javax.validation.groups.Default;

public interface Update extends Default{
}
```

> 声明校验组

```java
@PostMapping("/update/groups")
public RspDTO update(@RequestBody @Validated(Update.class) UserDTO userDTO) {
    userService.updateById(userDTO);
    return RspDTO.success();
}
```

> 在字段上定义好groups={}的分组类型

```java
@Data
public class UserDTO implements Serializable {

    private static final long serialVersionUID = 1L;

    /*** 用户ID*/
    @NotNull(message = "用户id不能为空", groups = Update.class)
    private Long id;

    /*** 用户账号*/
    @Length(max = 20, message = "用户名不能超过20个字符", groups = {Create.class, Update.class})
    private String username;
}
```





#### @Valid

**嵌套功能**：声明需要的检查的参数中含有实体类，可进行注解检查

```java
class UserDTO{

    // 实体类
    @Valid
    UserDetail detail;
    
    // 列表
    @Valid
    List<UserDetail> details;
}
```



### 2. 检查注解

#### 空检查

```java
@Null       验证对象是否为null
@NotNull    验证对象是否不为null, 无法查检长度为0的字符串
@NotEmpty 检查约束元素是否为NULL或者是EMPTY.
```



#### 字符串检查

```java
@NotBlank 检查约束字符串是不是Null还有被Trim的长度是否大于0,只对字符串,且会去掉前后空格.
@Size(min=, max=) 验证对象（Array,Collection,Map,String）长度是否在给定的范围之内
@Length(min=, max=) 验证字符串长度是否在最大、最小之间
@Pattern    验证 String 对象是否符合正则表达式的规则
@CreditCardNumber 信用卡验证
@Email  验证是否是邮件地址，如果为null,不进行验证，算通过验证。
@URL(protocol=,host=, port=,regexp=, flags=)
```



#### 日期检查

```java
@Past       验证 Date 和 Calendar 对象是否在当前时间之前
@Future     验证 Date 和 Calendar 对象是否在当前时间之后
@FutureOrPresent 验证时间必须是现在或将来的时间
```





#### 数值检查

```java
@Min            验证 Number 和 String 对象是否大等于指定的值
@Max            验证 Number 和 String 对象是否小等于指定的值 
@DecimalMax 被标注的值必须不大于约束中指定的最大值. 这个约束的参数是一个通过BigDecimal定义的最大值的字符串表示.小数存在精度
@DecimalMin 被标注的值必须不小于约束中指定的最小值. 这个约束的参数是一个通过BigDecimal定义的最小值的字符串表示.小数存在精度
@Digits     验证 Number 和 String 的构成是否合法
@Digits(integer=,fraction=) 验证字符串是否是符合指定格式的数字，interger指定整数精度，fraction指定小数精度。
@Range(min=, max=) 检查数字是否介于min和max之间
```



#### Boolean检查

```java
@AssertTrue     验证 Boolean 对象是否为 true
@AssertFalse    验证 Boolean 对象是否为 false
```



## 三、异常处理

```java
import com.simple.boot.common.base.BaseResult;
import jakarta.validation.ConstraintViolationException;
import jakarta.validation.ValidationException;
import lombok.extern.slf4j.Slf4j;
import org.springframework.validation.BindException;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;

/**
 * 全局异常处理类
 *
 * @author lhd
 */
@Slf4j
@RestControllerAdvice
public class GlobalExceptionHandler {

    /**
     * 方法参数校验(处理 @RequestBody 参数校验失败)
     */
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public BaseResult<String> handleMethodArgumentNotValidException(MethodArgumentNotValidException ex) {
        // 记录日志
        log.error(ex.getMessage(), ex);
        // 发送消息给运维
        // 发送邮件给开发人员,ex对象发送给开发人员
        String msg = ex.getBindingResult().getAllErrors().get(0).getDefaultMessage();
        return BaseResult.error(500, msg);
    }

    /**
     * 约束违反异常(处理 @RequestParam 参数校验失败)
     */
    @ExceptionHandler(ConstraintViolationException.class)
    public BaseResult<String> handleConstraintViolationException(ConstraintViolationException ex) {
        // 记录日志
        log.error(ex.getMessage(), ex);
        // 发送消息给运维
        // 发送邮件给开发人员,ex对象发送给开发人员
        return BaseResult.error(500, ex.getMessage());
    }

    /**
     * 绑定异常(处理 @ModelAttribute 参数校验失败)
     */
    @ExceptionHandler(BindException.class)
    public BaseResult<String> handleBindException(BindException ex) {
        // 记录日志
        log.error(ex.getMessage(), ex);
        // 发送消息给运维
        // 发送邮件给开发人员,ex对象发送给开发人员
        String msg = ex.getBindingResult().getAllErrors().get(0).getDefaultMessage();
        return BaseResult.error(500, msg);
    }


    /**
     * Validation 的通用父异常
     */
    @ExceptionHandler(ValidationException.class)
    public BaseResult<String> handleValidationException(ValidationException ex) {
        // 记录日志
        log.error(ex.getMessage(), ex);
        // 发送消息给运维
        // 发送邮件给开发人员,ex对象发送给开发人员
        return BaseResult.error(500, ex.getMessage());
    }

}
```

