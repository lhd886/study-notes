# Jackson 序列化整合

> 主要用于处理LocalDateTime、LocalDate、Date 、Long(id字段)、BigDecimal等特殊的字段

## 一、引入依赖

```xml
<!-- Jackson 依赖，Spring Boot 默认已经包含 -->
<dependency>
    <groupId>com.fasterxml.jackson.core</groupId>
    <artifactId>jackson-databind</artifactId>
</dependency>
```



## 二、全局配置

```java
import com.fasterxml.jackson.annotation.JsonInclude;
import com.fasterxml.jackson.databind.DeserializationFeature;
import com.fasterxml.jackson.databind.SerializationFeature;
import com.fasterxml.jackson.datatype.jsr310.ser.LocalDateTimeSerializer;
import org.springframework.boot.autoconfigure.jackson.Jackson2ObjectMapperBuilderCustomizer;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;

@Configuration
public class JacksonConfig {

    // 全局配置 Jackson
    @Bean
    public Jackson2ObjectMapperBuilderCustomizer customizer() {
        return builder -> {
            // 1. 序列化配置
            builder.serializationInclusion(JsonInclude.Include.NON_NULL); // 忽略 null 值字段
            builder.featuresToDisable(SerializationFeature.FAIL_ON_EMPTY_BEANS); // 允许空对象序列化
            builder.featuresToDisable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS); // 日期不转为时间戳

            // 2. 反序列化配置
            builder.featuresToDisable(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES); // 忽略未知属性
            builder.featuresToEnable(DeserializationFeature.ACCEPT_SINGLE_VALUE_AS_ARRAY); // 单值可转为数组

            // 3. 日期时间格式化（JDK8+ 时间类）
            DateTimeFormatter dateTimeFormatter = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss");
            builder.serializerByType(LocalDateTime.class, new LocalDateTimeSerializer(dateTimeFormatter));

            // 4. 注册自定义模块（若模块已用 @Component，Spring 会自动扫描，可省略）
            builder.modules(new CustomJacksonModule());
        };
    }
}
```

## 三、工具类

```java
import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.core.type.TypeReference;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.springframework.stereotype.Component;

import java.io.File;
import java.io.IOException;
import java.io.InputStream;
import java.util.List;
import java.util.Map;

/**
 * Jackson 工具类
 */

@Component
public class JacksonUtil {

    private static ObjectMapper OBJECT_MAPPER;

    public JacksonUtil(ObjectMapper objectMapper) {
        JacksonUtil.OBJECT_MAPPER = objectMapper;
    }

    /**
     * 将对象序列化为 JSON 字符串
     *
     * @param obj 待序列化的对象（可为 null）
     * @return JSON 字符串（若 obj 为 null，返回 "null"）
     * @throws JsonProcessingException 序列化失败时抛出
     */
    public static String toJson(Object obj) throws JsonProcessingException {
        return OBJECT_MAPPER.writeValueAsString(obj);
    }

    /**
     * 将对象序列化为 JSON 字节数组
     *
     * @param obj 待序列化的对象
     * @return JSON 字节数组
     * @throws JsonProcessingException 序列化失败时抛出
     */
    public static byte[] toJsonBytes(Object obj) throws JsonProcessingException {
        return OBJECT_MAPPER.writeValueAsBytes(obj);
    }

    /**
     * 将对象序列化并写入文件
     *
     * @param obj  待序列化的对象
     * @param file 目标文件
     * @throws IOException 写入文件或序列化失败时抛出
     */
    public static void toJsonFile(Object obj, File file) throws IOException {
        OBJECT_MAPPER.writeValue(file, obj);
    }

    /**
     * 将 JSON 字符串反序列化为指定类型的对象
     *
     * @param json  JSON 字符串
     * @param clazz 目标类型的 Class
     * @param <T>   目标类型
     * @return 反序列化后的对象
     * @throws JsonProcessingException 反序列化失败时抛出
     */
    public static <T> T fromJson(String json, Class<T> clazz) throws JsonProcessingException {
        return OBJECT_MAPPER.readValue(json, clazz);
    }

    /**
     * 将 JSON 字节数组反序列化为指定类型的对象
     *
     * @param jsonBytes JSON 字节数组
     * @param clazz     目标类型的 Class
     * @param <T>       目标类型
     * @return 反序列化后的对象
     * @throws IOException 反序列化失败时抛出
     */
    public static <T> T fromJson(byte[] jsonBytes, Class<T> clazz) throws IOException {
        return OBJECT_MAPPER.readValue(jsonBytes, clazz);
    }

    /**
     * 将输入流中的 JSON 反序列化为指定类型的对象
     *
     * @param inputStream 包含 JSON 的输入流
     * @param clazz       目标类型的 Class
     * @param <T>         目标类型
     * @return 反序列化后的对象
     * @throws IOException 读取流或反序列化失败时抛出
     */
    public static <T> T fromJson(InputStream inputStream, Class<T> clazz) throws IOException {
        return OBJECT_MAPPER.readValue(inputStream, clazz);
    }

    /**
     * 将文件中的 JSON 反序列化为指定类型的对象
     *
     * @param file  包含 JSON 的文件
     * @param clazz 目标类型的 Class
     * @param <T>   目标类型
     * @return 反序列化后的对象
     * @throws IOException 读取文件或反序列化失败时抛出
     */
    public static <T> T fromJsonFile(File file, Class<T> clazz) throws IOException {
        return OBJECT_MAPPER.readValue(file, clazz);
    }

    /**
     * 将 JSON 字符串反序列化为 List 集合（支持泛型）
     *
     * @param json          JSON 字符串
     * @param typeReference 泛型类型引用（如 new TypeReference<List<User>>() {}）
     * @param <T>           List 元素类型
     * @return 反序列化后的 List 集合
     * @throws JsonProcessingException 反序列化失败时抛出
     */
    public static <T> List<T> fromJsonList(String json, TypeReference<List<T>> typeReference) throws JsonProcessingException {
        return OBJECT_MAPPER.readValue(json, typeReference);
    }

    /**
     * 将 JSON 字符串反序列化为 Map 集合（支持泛型）
     *
     * @param json          JSON 字符串
     * @param typeReference 泛型类型引用（如 new TypeReference<Map<String, User>>() {}）
     * @param <K>           Map 的 Key 类型
     * @param <V>           Map 的 Value 类型
     * @return 反序列化后的 Map 集合
     * @throws JsonProcessingException 反序列化失败时抛出
     */
    public static <K, V> Map<K, V> fromJsonMap(String json, TypeReference<Map<K, V>> typeReference) throws JsonProcessingException {
        return OBJECT_MAPPER.readValue(json, typeReference);
    }

    /**
     * 将一个对象转换为另一个类型的对象（通过 JSON 中转）
     * 适用于不同类之间的属性拷贝（属性名需一致）
     *
     * @param source      源对象
     * @param targetClazz 目标类型的 Class
     * @param <T>         目标类型
     * @return 转换后的目标对象
     * @throws JsonProcessingException 转换失败时抛出
     */
    public static <T> T convert(Object source, Class<T> targetClazz) throws JsonProcessingException {
        if (source == null) {
            return null;
        }
        return fromJson(toJson(source), targetClazz);
    }
}
```



## 四、注解使用

| 类别                | 注解                                           | 作用                                         |
| ------------------- | ---------------------------------------------- | -------------------------------------------- |
| **属性控制**        | `@JsonProperty`                                | 指定 JSON 字段名                             |
|                     | `@JsonIgnore`                                  | 忽略字段序列化                               |
|                     | `@JsonInclude(JsonInclude.Include.NON_NULL)`   | 控制字段是否参与序列化(如null字段是否序列化) |
| **命名策略**        | `@JsonNaming`                                  | 控制命名风格（如下划线命名）                 |
| **时间日期格式**    | `@JsonFormat(pattern = "yyyy/MM/dd HH:mm:ss")` | 格式化日期时间                               |
| **对象引用控制**    | `@JsonManagedReference` / `@JsonBackReference` | 处理双向关联                                 |
| **反序列化控制**    | `@JsonCreator`                                 | 指定反序列化使用的构造方法                   |
|                     | `@JsonValue`                                   | 指定枚举或对象的 JSON 输出值                 |
| **继承/多态**       | `@JsonTypeInfo` / `@JsonSubTypes`              | 多态反序列化                                 |
| **别名/兼容旧字段** | `@JsonAlias`                                   | 指定多个可能的 JSON 字段名                   |



## 五、核心组件

核心组件关系图

```java
ObjectMapper（核心处理器）
    ↑
Jackson2ObjectMapperBuilderCustomizer（Spring Boot 配置入口）
    ↑
Module（功能模块容器）
    ├─ JsonSerializer（自定义序列化器）
    ├─ JsonDeserializer（自定义反序列化器）
    ├─ BeanSerializerModifier（序列化器修饰器）
    └─ BeanDeserializerModifier（反序列化器修饰器）
```

> 序列化器是实现**默认逻辑**，序列化修饰器是对**默认逻辑**的**增强**



### 1. `ObjectMapper` 核心引擎

> - **作用**：是 Jackson 的核心类，负责执行 JSON 序列化（对象→JSON）和反序列化（JSON→对象）的具体操作，内部维护了所有序列化 / 反序列化的规则、自定义组件等。
> - **地位**：所有配置最终都会作用于 `ObjectMapper`，它是 Jackson 功能的 “执行者”。
> - **如何配置**：通过 `Module` 注册自定义组件，或直接调用其 API（如 `registerModule()`、`configure()`）修改配置。

```java
@Configuration
public class JacksonConfig {

    @Bean
    public ObjectMapper objectMapper() {
        ObjectMapper objectMapper = new ObjectMapper();
        objectMapper = ConfusionModule.registerModule(objectMapper);
        return objectMapper;
    }

}
```

### 2. `Module` 自定义组件容器

> - **作用**：Jackson 提供的扩展接口，用于封装一组自定义组件（序列化器、反序列化器、修饰器等），便于批量注册到 `ObjectMapper`。
> - **关系**：`Module` 是连接自定义组件（`JsonSerializer` 等）和 `ObjectMapper` 的桥梁。通过 `ObjectMapper.registerModule(module)` 可将组件注册到引擎中。
> - **常用实现**：`SimpleModule`（最常用，可直接添加序列化器、反序列化器、修饰器）。

```java
SimpleModule module = new SimpleModule();
module.addSerializer(Long.class, new LongToStringSerializer()); // 注册序列化器
module.addDeserializer(LocalDate.class, new CustomLocalDateDeserializer()); // 注册反序列化器
module.setSerializerModifier(new CustomBeanSerializerModifier()); // 注册序列化修饰器
objectMapper.registerModule(module); // 注册到 ObjectMapper
```



### 3. `JsonSerializer<T>` 序列化器

> 用于自定义特定类型 `T` 的序列化规则（如将 `Long` 转为字符串避免精度丢失）。

```java
import com.fasterxml.jackson.core.JsonGenerator;
import com.fasterxml.jackson.databind.JsonSerializer;
import com.fasterxml.jackson.databind.SerializerProvider;
import java.io.IOException;

/**
 * 自定义 Long 序列化器：将 Long 转为字符串
 */
public class LongToStringSerializer extends JsonSerializer<Long> {

    @Override
    public void serialize(Long value, JsonGenerator gen, SerializerProvider serializers) throws IOException {
        if (value != null) {
            // 核心逻辑：将 Long 转为 String 写入 JSON
            gen.writeString(value.toString());
        }
    }
}
```



### 4. `JsonDeserializer<T> ` 反序列化器

> 用于自定义特定类型 `T` 的反序列化规则（如将字符串按指定格式解析为 `LocalDateTime`）。

```java
import com.fasterxml.jackson.core.JsonParser;
import com.fasterxml.jackson.databind.DeserializationContext;
import com.fasterxml.jackson.databind.JsonDeserializer;
import java.io.IOException;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;

/**
 * 自定义 LocalDateTime 反序列化器：将指定格式的字符串转为 LocalDateTime
 */
public class CustomLocalDateTimeDeserializer extends JsonDeserializer<LocalDateTime> {

    // 定义目标日期格式（与前端约定一致）
    private static final DateTimeFormatter FORMATTER = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss");

    @Override
    public LocalDateTime deserialize(JsonParser p, DeserializationContext ctxt) throws IOException {
        // 读取 JSON 中的字符串值
        String dateStr = p.getValueAsString();
        if (dateStr == null || dateStr.trim().isEmpty()) {
            return null;
        }
        // 按指定格式解析为 LocalDateTime
        return LocalDateTime.parse(dateStr, FORMATTER);
    }
}
```



### 5. `BeanSerializerModifier` 动态修改序列化器

> 用于在 `ObjectMapper` 生成默认序列化器后，动态修改其行为（如添加 / 移除字段、修改序列化顺序等）
>
> 用于增强序列化的逻辑，具有更强的动态性

```java
import com.fasterxml.jackson.core.JsonGenerator;
import com.fasterxml.jackson.databind.BeanDescription;
import com.fasterxml.jackson.databind.JsonSerializer;
import com.fasterxml.jackson.databind.SerializationConfig;
import com.fasterxml.jackson.databind.SerializerProvider;
import com.fasterxml.jackson.databind.ser.BeanPropertyWriter;
import com.fasterxml.jackson.databind.ser.BeanSerializerModifier;

import java.io.IOException;
import java.lang.reflect.Field;
import java.math.BigDecimal;
import java.util.List;

/**
 * 通过注解动态对BigDecimal进行序列化
 */
public class DecimalScaleBeanSerializerModifier extends BeanSerializerModifier {

    @Override
    public List<BeanPropertyWriter> changeProperties(SerializationConfig config, BeanDescription beanDesc, List<BeanPropertyWriter> beanProperties) {

        for (BeanPropertyWriter writer : beanProperties) {
            if (BigDecimal.class.isAssignableFrom(writer.getType().getRawClass())) {
                Field field = null;
                try {
                    field = beanDesc.getBeanClass().getDeclaredField(writer.getName());
                } catch (NoSuchFieldException ignored) {
                }

                DecimalScale annotation = field != null ? field.getAnnotation(DecimalScale.class) : null;

                if (annotation != null) {
                    writer.assignSerializer(new JsonSerializer<Object>() {
                        @Override
                        public void serialize(Object object, JsonGenerator jsonGenerator, SerializerProvider serializerProvider) throws IOException {
                            if (object == null) {
                                jsonGenerator.writeNull();
                                return;
                            }

                            if (object instanceof BigDecimal) {
                                BigDecimal value = (BigDecimal) object;
                                boolean notFixedScale = annotation.notFixedScale();
                                if (notFixedScale) {
                                    int newScale = Math.min(value.stripTrailingZeros().scale(), annotation.scale());
                                    value = value.setScale(newScale, annotation.roundingMode());
                                } else {
                                    value = value.setScale(annotation.scale(), annotation.roundingMode());
                                }
                                jsonGenerator.writeString(value.toPlainString());
                            } else {
                                jsonGenerator.writeObject(object);
                            }
                        }
                    });
                }
            }
        }

        return beanProperties;
    }

}

```



### 6. `BeanDeserializerModifier` 动态修改反序列化器

> 用于在 `ObjectMapper` 生成默认反序列化器后，动态修改其行为（如添加 / 移除字段、修改序列化顺序等）
>
> 用于增强反序列化的逻辑，具有更强的动态性

```java
import com.fasterxml.jackson.databind.BeanDescription;
import com.fasterxml.jackson.databind.DeserializationConfig;
import com.fasterxml.jackson.databind.deser.BeanDeserializerBuilder;
import com.fasterxml.jackson.databind.deser.BeanDeserializerModifier;
import com.fasterxml.jackson.databind.introspect.BeanPropertyDefinition;
import java.util.List;
import java.util.stream.Collectors;

/**
 * 自定义反序列化修饰器：忽略包含 "secret" 的字段
 */
public class IgnoreSecretFieldDeserializerModifier extends BeanDeserializerModifier {

    /**
     * 重写修改属性的方法：过滤掉包含 "secret" 的字段
     */
    @Override
    public List<BeanPropertyDefinition> updateProperties(
            DeserializationConfig config,
            BeanDescription beanDesc,
            List<BeanPropertyDefinition> propDefs) {

        // 过滤掉字段名包含 "secret" 的属性
        return propDefs.stream()
                .filter(prop -> !prop.getName().contains("secret"))
                .collect(Collectors.toList());
    }

    /**
     * 可选：进一步修改反序列化器构建器（如添加额外逻辑）
     */
    @Override
    public BeanDeserializerBuilder updateBuilder(
            DeserializationConfig config,
            BeanDescription beanDesc,
            BeanDeserializerBuilder builder) {
        // 例如：为特定字段设置默认值
        // if (beanDesc.getBeanClass() == User.class) {
        //     builder.setDefaultValue("status", 0);
        // }
        return super.updateBuilder(config, beanDesc, builder);
    }
}
```



### 7. `Jackson2ObjectMapperBuilderCustomizer` Spring Boot 中的配置入口

> - **作用**：Spring Boot 提供的接口，用于在自动配置阶段自定义 `ObjectMapper` 的构建过程（基于 `Jackson2ObjectMapperBuilder`）。
> - **关系**：是 Spring Boot 整合 Jackson 时的 “全局配置入口”，内部可通过 `Jackson2ObjectMapperBuilder` 间接配置 `ObjectMapper`，包括注册 `Module`、设置全局序列化规则等。
> - **优先级**：Spring Boot 会自动收集所有 `Jackson2ObjectMapperBuilderCustomizer` 实例，并按序应用到 `ObjectMapper` 构建中，方便开发者在 Spring 环境下统一配置。

```java
@Bean
public Jackson2ObjectMapperBuilderCustomizer customizer() {
    return builder -> {
        builder.modules(new CustomModule()); // 注册自定义 Module
        builder.failOnUnknownProperties(false); // 全局配置：忽略未知属性
    };
}
```



## 六、常见序列化器实现

### 1.  Long精度丢失

> 主要是针对的Long型的Id，雪花的Long型Id在前端接收时导致精度丢失（原因是前端能够存储的最长长度是小于雪花Id的长度的）。要能够对Long型安全的处理。

```java
public class SafeLongSerializer extends JsonSerializer<Long> {
    // JavaScript 安全整数最大值
    private static final long MAX_SAFE_INTEGER = 9007199254740991L;
    // JavaScript 安全整数最小值
    private static final long MIN_SAFE_INTEGER = -9007199254740991L;

    @Override
    public void serialize(Long value, JsonGenerator gen, SerializerProvider serializers) throws IOException {
        if (value == null) {
            gen.writeNull();
            return;
        }
        // 超过安全范围则转为字符串，否则保留数字类型
        if (value > MAX_SAFE_INTEGER || value < MIN_SAFE_INTEGER) {
            gen.writeString(value.toString());
        } else {
            gen.writeNumber(value);
        }
    }
}
```

