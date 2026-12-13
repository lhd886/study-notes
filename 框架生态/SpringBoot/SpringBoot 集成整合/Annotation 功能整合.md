# Annotation 功能整合

## 一、CheckEnum(集合校验)

> 功能简介：对前端传递的参数进行判断，**是否在符合条件的集合中**

### 1. 创建注解

```java
import com.simple.boot.common.validate.validator.CheckEnumValidator;
import jakarta.validation.Constraint;
import jakarta.validation.Payload;

import java.lang.annotation.Documented;
import java.lang.annotation.Retention;
import java.lang.annotation.Target;

import static java.lang.annotation.ElementType.*;
import static java.lang.annotation.RetentionPolicy.RUNTIME;


@Documented
@Constraint(validatedBy = CheckEnumValidator.class)
@Target({FIELD})
@Retention(RUNTIME)
public @interface CheckEnum {
    String message() default "所传值不在允许的集合中";

    Class<?>[] groups() default {};

    Class<? extends Payload>[] payload() default {};

    String[] values() default {};

    Class<? extends Enum<?>>[] enumClass() default {};

    String enumFiledName() default "code";
}

```



### 2. 创建验证器

```java
import com.simple.boot.common.validate.CheckEnum;
import jakarta.validation.ConstraintValidator;
import jakarta.validation.ConstraintValidatorContext;
import lombok.extern.slf4j.Slf4j;

import java.lang.reflect.Field;
import java.lang.reflect.Method;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

/**
 * 值是否在允许的集合中
 *
 * @author lhd
 */

@Slf4j
public class CheckEnumValidator implements ConstraintValidator<CheckEnum, Object> {

    private volatile Set<String> allowedValues;

    @Override
    public void initialize(CheckEnum constraintAnnotation) {
        // 1. 先收集注解中直接配置的values
        List<String> tempList = new ArrayList<>(Arrays.asList(constraintAnnotation.values()));

        // 2. 解析枚举类中的值
        Class<? extends Enum<?>>[] enumClassList = constraintAnnotation.enumClass();
        if (enumClassList != null) {
            for (Class<? extends Enum<?>> enumClass : enumClassList) {
                try {
                    // 获取枚举类中的所有枚举常量
                    Method method = enumClass.getMethod("values");
                    Enum<?>[] enumConstants = (Enum<?>[]) method.invoke(null);

                    // 获取枚举类中的指定字段
                    Field valueField = enumClass.getDeclaredField(constraintAnnotation.enumFiledName());
                    valueField.setAccessible(true);

                    // 遍历枚举常量，收集字段值
                    for (Enum<?> enumConstant : enumConstants) {
                        Object valueObj = valueField.get(enumConstant);
                        // 避免空值
                        if (valueObj != null) {
                            tempList.add(valueObj.toString());
                        }
                    }
                } catch (Exception e) {
                    log.error("CheckEnumValidator initialize error for enum class: {}", enumClass.getName(), e);
                }
            }
        }

        // 3. 转换为不可变的Set（去重+线程安全），利用引用赋值的原子性
        allowedValues = Set.copyOf(tempList);

    }

    @Override
    public boolean isValid(Object value, ConstraintValidatorContext context) {
        if (value == null) {
            return true;
        }

        if (allowedValues == null || allowedValues.isEmpty()) {
            return true;
        }

        // 校验字符串类型
        String valueStr = value.toString();
        return allowedValues.contains(valueStr);
    }
}
```



## 二、DictCode(字典字段翻译)

### 1. 动态添加字段工具类

#### 1.1 引入依赖

```
<!-- beanutils 必拿 -->
<dependency>
    <groupId>commons-beanutils</groupId>
    <artifactId>commons-beanutils</artifactId>
    <version>1.9.4</version>
</dependency>
<!-- cglib 字节码动态代理 -->
<dependency>
    <groupId>cglib</groupId>
    <artifactId>cglib</artifactId>
    <version>2.2</version>
</dependency>
```

> - commons-lang3包含commons-beanutils  
>
> - springboot的有些版本自带了cglib的

#### 1.2 创建工具类

```java
import lombok.Getter;
import lombok.extern.slf4j.Slf4j;
import org.apache.commons.beanutils.PropertyUtilsBean;
import org.springframework.cglib.beans.BeanGenerator;
import org.springframework.cglib.beans.BeanMap;

import java.beans.PropertyDescriptor;
import java.util.Date;
import java.util.HashMap;
import java.util.Map;

/**
 * 动态添加字段工具类
 *
 * @author lhd
 */

@Slf4j
public class ReflectUtil {

    /**
     * 动态添加字段
     *
     * @param source        源对象
     * @param addProperties 需要添加的字段 key为字段名，value为字段值
     * @return Object
     */
    public static Object getTarget(Object source, Map<String, Object> addProperties) {
        PropertyUtilsBean propertyUtilsBean = new PropertyUtilsBean();
        PropertyDescriptor[] descriptors = propertyUtilsBean.getPropertyDescriptors(source);
        Map<String, Class<?>> propertyMap = new HashMap<>();
        for (PropertyDescriptor d : descriptors) {
            if (!"class".equalsIgnoreCase(d.getName())) {
                propertyMap.put(d.getName(), d.getPropertyType());
            }
        }
        addProperties.forEach((k, v) -> {
            String sclass = v.getClass().toString();
            if (sclass.equals("class java.util.Date")) {//对日期进行处理
                propertyMap.put(k, Long.class);
            } else {
                propertyMap.put(k, v.getClass());
            }

        });
        DynamicBean dynamicBean = new DynamicBean(source.getClass(), propertyMap);
        propertyMap.forEach((k, v) -> {
            try {
                if (!addProperties.containsKey(k)) {
                    dynamicBean.setValue(k, propertyUtilsBean.getNestedProperty(source, k));
                }
            } catch (Exception e) {
                log.error("动态添加字段出错", e);
            }
        });
        addProperties.forEach((k, v) -> {
            try {
                String sclass = v.getClass().toString();
                if (sclass.equals("class java.util.Date")) {//动态添加的字段为date类型需要进行处理
                    Date date = (Date) v;
                    dynamicBean.setValue(k, date.getTime());
                } else {
                    dynamicBean.setValue(k, v);
                }
            } catch (Exception e) {
                log.error("动态添加字段值出错", e);
            }
        });
        return dynamicBean.getTarget();
    }

    @Getter
    public static class DynamicBean {

        private final Object target;
        private final BeanMap beanMap;

        public DynamicBean(Class<?> superclass, Map<String, Class<?>> propertyMap) {
            this.target = generateBean(superclass, propertyMap);
            this.beanMap = BeanMap.create(this.target);
        }

        public void setValue(String property, Object value) {
            beanMap.put(property, value);
        }

        public Object getValue(String property) {
            return beanMap.get(property);
        }

        /**
         * 根据属性生成对象
         */
        private Object generateBean(Class<?> superclass, Map<String, Class<?>> propertyMap) {
            BeanGenerator generator = new BeanGenerator();
            if (null != superclass) {
                generator.setSuperclass(superclass);
            }
            BeanGenerator.addProperties(generator, propertyMap);
            return generator.create();
        }
    }
}
```



### 2. 代码实现

#### 2.1 创建注解

```java
import java.lang.annotation.*;

/**
 * 字典转换注解
 *
 * @author lhd
 */

@Target({ElementType.FIELD})
@Retention(RetentionPolicy.RUNTIME)
@Documented
public @interface Dict {

    // 字典码或者表名
    String value();

    // 字段编码字段
    String codeField() default "";

    // 字典文本字段
    String textField() default "";

    // 字段后缀
    String suffix() default "_dictText";
}

```



#### 2.2 创建切面类

```java
import com.app.boot.common.RestResult;
import com.app.boot.util.ReflectUtil;
import com.baomidou.mybatisplus.core.metadata.IPage;
import org.aspectj.lang.JoinPoint;
import org.aspectj.lang.annotation.AfterReturning;
import org.aspectj.lang.annotation.Aspect;
import org.springframework.stereotype.Component;

import java.lang.reflect.Field;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

/**
 * 字典转换切面
 *
 * @author lhd
 */
@Aspect
@Component
public class DictAspect {

    @AfterReturning(pointcut = "execution(* com.app.boot.modules.*.controller.*.*(..))", returning = "result")
    public void processFileInfo(JoinPoint joinPoint, Object result) throws IllegalAccessException {
        if (result instanceof com.app.boot.common.RestResult) {
            RestResult respBody = (RestResult) result;
            // 判断是否是成功的请求
            int code = respBody.getCode();
            Object data = processData(respBody.getData());
            respBody.setData(data);
        }
    }

    private Object processData(Object data) throws IllegalAccessException {
        if (data == null) {
            return null;
        }
        if (data instanceof List) {
            List<Object> resultList = new ArrayList<>();
            List<?> list = (List<?>) data;
            for (Object item : list) {
                resultList.add(processSingleItem(item));
            }
            return resultList;
        } else if (data instanceof IPage) {
            IPage<Object> page = (IPage<Object>) data;
            List<Object> resultList = new ArrayList<>();
            List<?> records = page.getRecords();
            for (Object item : records) {
                resultList.add(processSingleItem(item));
            }
            page.setRecords(resultList);
            return page;
        } else {
            return processSingleItem(data);
        }
    }

    private Object processSingleItem(Object object) throws IllegalAccessException {
        // 1. 获取对象的所有字段
        if (object == null) {
            return null;
        }
        Class<?> clazz = object.getClass();
        Field[] fields = clazz.getDeclaredFields();
        Map<String, Object> extraInfo = new HashMap<>();

        // 2. 循环处理字段
        for (Field field : fields) {
            if (!field.isAnnotationPresent(Dict.class)) {
                continue;
            }
            field.setAccessible(true);
            Object fieldObject = field.get(object);
            if (fieldObject instanceof String) {
                // TODO 字典转换逻辑
                String fieldValue = (String) fieldObject;
                Dict dictAnnotation = field.getAnnotation(Dict.class);
                String fieldName = field.getName();
                extraInfo.put(fieldName + dictAnnotation.suffix(), fieldValue + "_字典转换");
            }
        }

        // 3. 处理对象
        if (!extraInfo.isEmpty()) {
            return ReflectUtil.getTarget(object, extraInfo);
        }

        // 4. 最终返回对象
        return object;  
    }

}
```

