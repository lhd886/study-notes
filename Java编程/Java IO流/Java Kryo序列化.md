# JAVA Kryo序列化

## 一、基本概述

### 1. 什么是 Kryo

Kryo 是一个快速、高效的 Java 序列化框架，用于将对象转换为字节流以便存储或传输，并能够将字节流反序列化为原始对象。它相比 Java 自带的序列化机制更加高效和灵活。

### 2. 为什么需要 Kryo?

在分布式系统中，数据的序列化和反序列化是非常常见的操作。而 Java 自带的序列化机制存在一些问题，如序列化后的字节数较大、序列化性能较低等。这时候就需要使用更高效的序列化框架来提升性能和减少网络传输开销。

Kryo 具有以下优点：

-   **高性能**：Kryo 采用二进制格式进行序列化，相比 Java 自带的序列化机制，可以显著降低序列化和反序列化的时间开销。     
-   **小尺寸**：Kryo 生成的序列化结果通常比 Java 自带的序列化结果更小，减少了网络传输的负载。     
-   **可扩展性**：Kryo 支持自定义序列化器和注册机制，可以方便地处理复杂对象和不同版本之间的兼容性问题。     
-   **易于使用**：Kryo 提供简单易用的 API，只需几行代码即可完成序列化和反序列化操作。    

### **3. Kryo 的实现原理?**

Kryo 通过使用类似于 Java 自带的 ObjectOutputStream 和 ObjectInputStream 的方式来进行对象的序列化和反序列化。但是，Kryo 采用了一些优化策略来提高性能和减小序列化结果的尺寸。

具体来说，Kryo 在序列化过程中会将对象的结构信息写入输出流，并为每个对象记录一个唯一的 ID。在反序列化时，Kryo 根据这些信息从输入流中读取字节并重建对象。

Kryo 的核心实现包括以下几个方面：

-   **注册机制**：Kryo 可以预先注册需要序列化的类，以避免在序列化过程中写入完整的类名。这样可以减少序列化结果的尺寸。     
-   **缓存机制**：Kryo 使用缓存来存储已经序列化或反序列化过的对象，以便复用对象的状态和减少内存分配开销。     
-   **压缩算法**：Kryo 支持对序列化结果进行压缩，以进一步减小网络传输的负载。     

### **4. Kryo 的使用示例**

下面是一个简单的使用 Kryo 进行序列化和反序列化的示例：

```javascript
// 创建Kryo实例
Kryo kryo = new Kryo();

// 注册需要序列化的类
kryo.register(User.class);

// 序列化对象
User user = new User("Alice", 25);
Output output = new Output(new FileOutputStream("user.bin"));
kryo.writeObject(output, user);
output.close();

// 反序列化对象
Input input = new Input(new FileInputStream("user.bin"));
User deserializedUser = kryo.readObject(input, User.class);
input.close();
```

### **5. Kryo 的优点**

-   **高性能**：Kryo 采用二进制格式进行序列化，相比 Java 自带的序列化机制，可以显著降低序列化和反序列化的时间开销。     
-   **小尺寸**：Kryo 生成的序列化结果通常比 Java 自带的序列化结果更小，减少了网络传输的负载。     
-   **可扩展性**：Kryo 支持自定义序列化器和注册机制，可以方便地处理复杂对象和不同版本之间的兼容性问题。     
-   **易于使用**：Kryo 提供简单易用的 API，只需几行代码即可完成序列化和反序列化操作。     

### **6. Kryo 的缺点**

-   **不跨语言**：Kryo 是一个专门为 Java 设计的序列化框架，不支持与其他编程语言进行互操作。     
-   **版本兼容性**：由于 Kryo 对类结构信息进行了压缩和优化，因此在更新类定义时可能会导致反序列化失败。需要注意保持类的版本兼容性。     

### **7. Kryo 的使用注意事项**

-   **注册类**：在使用 Kryo 进行序列化和反序列化之前，需要先注册需要序列化的类。可以通过      `kryo.register(Class)`方法来实现。     
-   **线程安全**：Kryo 实例本身不是线程安全的，因此在多线程环境下应该避免共享同一个 Kryo 实例。     
-   **缓存大小**：Kryo 使用缓存来存储已经序列化或反序列化过的对象，默认情况下缓存大小为 4096。如果需要处理大量的对象，请适当增加缓存大小以提高性能。     

### **8. 总结**

Kryo 是一个快速、高效的 Java 序列化框架，用于将对象转换为字节流以便存储或传输，并能够将字节流反序列化为原始对象。相比 Java 自带的序列化机制，Kryo 具有更高的性能和更小的尺寸。它支持自定义序列化器和注册机制，易于使用并且具有良好的可扩展性。但需要注意的是，Kryo 不跨语言且对版本兼容性要求较高。在使用时需要注意注册类、线程安全和缓存大小等问题。



## 二、使用教程

### 1. 引入依赖

```xml
<dependency>
    <groupId>com.esotericsoftware</groupId>
    <artifactId>kryo</artifactId>
    <version>5.0.0-RC4</version>
</dependency>
```

需要注意的是，由于kryo使用了较高版本的asm，可能会与业务现有依赖的asm产生冲突，这是一个比较常见的问题。只需将依赖改成：

```xml
<dependency>
    <groupId>com.esotericsoftware</groupId>
    <artifactId>kryo-shaded</artifactId>
    <version>4.0.2</version>
</dependency>
```



### 2. 基本使用

- **序列化**

```java
public static byte[] serialize(UserDto dto) {
    Kryo kryo = new Kryo();
    kryo.register(UserDto.class);
    ByteArrayOutputStream bos = new ByteArrayOutputStream();
    Output output = new Output(bos);
    kryo.writeObject(output,dto);//写入null时会报错
    output.close();
    return bos.toByteArray();
}
```



- **反序列化**

```java
public static UserDto deserialize(byte[] bytes) {
    Kryo kryo = new Kryo();
    kryo.register(UserDto.class);
    ByteArrayInputStream bis = new ByteArrayInputStream(bytes);
    Input input = new Input(bis);
    UserDto userDto = kryo.readObject(input, UserDto.class);//读出null时会报错
    input.close();
    return userDto;
}
```



- **不同的读写方式**

> 知道class且对象不为null

```java
kryo.writeObject(output, someObject);
    // ...
SomeClass someObject = kryo.readObject(input, SomeClass.class);
```

> 知道class且对象可能为null

```java
kryo.writeObjectOrNull(output, someObject);
    // ...
SomeClass someObject = kryo.readObjectOrNull(input, SomeClass.class);
```

> class未知且对象可能为null, 但这种场景, 会多占用空间. 这种方式是我们在RPC中应当使用的方式

```java
kryo.writeClassAndObject(output, object);
// ...
Object object = kryo.readClassAndObject(input);
if (object instanceof SomeClass) {
    // ...
}
```



### 3. 封装模板类

```java
public class KryoSerializer {
    private static final ThreadLocal<Kryo> kryoLocal = ThreadLocal.withInitial(() -> {
        Kryo kryo = new Kryo();
        kryo.setReferences(true);//检测循环依赖，默认值为true,避免版本变化显式设置
        kryo.setRegistrationRequired(false);//默认值为true，避免版本变化显式设置
        ((DefaultInstantiatorStrategy) kryo.getInstantiatorStrategy())
        .setFallbackInstantiatorStrategy(new StdInstantiatorStrategy());//设定默认的实例化器
        return kryo;
    });


    // 序列化
    public byte[] serialize(Object obj) {
        Kryo kryo = getKryo();
        ByteArrayOutputStream byteArrayOutputStream = new ByteArrayOutputStream();
        Output output = new Output(byteArrayOutputStream);
        kryo.writeClassAndObject(output, obj);
        output.close();
        return byteArrayOutputStream.toByteArray();
    }

    // 反序列化
    public <T> T deserialize(byte[] bytes) {
        Kryo kryo = getKryo();
        Input input = new Input(new ByteArrayInputStream(bytes));
        return (T) kryo.readClassAndObject(input);
    }

    // 获得Kryo对象
    private Kryo getKryo() {
        return kryoLocal.get();
    }
}
```





### 4. 相关配置参数

- **类注册**

kryo支持通过类注册, 注册会给每一个class一个int类型的Id相关联，这显然比类名称高效，但同时要求反序列化的时候的Id必须与序列化过程中一致。这意味着注册的顺序非常重要。

```java
kryo.register(SomeClassA.class);
kryo.register(SomeClassB.class);
```

但是由于现实原因，同样的代码，同样的Class在不同的机器上注册编号任然不能保证一致，所以多机器部署时候反序列化可能会出现问题。所以kryo默认会开启类注册(version:5.0.2)，可以通过kryo.setRegistrationRequired(false)关闭, 关闭后Kryo会根据类型去loadClass关联

```
kryo.setRegistrationRequired(false);//一般设置为false
```



- **循环引用检测**

对循环引用的支持，可以有效防止栈内存溢出，kryo默认会打开这个属性。当你确定不会有循环引用发生的时候，可以通过`kryo.setReferences(false);` 关闭循环引用检测，从而提高一些性能。

```java
kryo.setRegistrationRequired(true);//大多数情况下，请保持kryo.setReferences(true)
```



- **实例化器**

```java
kryo.setInstantiatorStrategy(new Kryo.DefaultInstantiatorStrategy(
                    new StdInstantiatorStrategy()));
```



## 三、问题解决

### 1. 解决线程不安全

由于Kryo线程不安全, 意味着每次序列化和反序列化时都需要实例化一次, 或借助ThreadLocal来维护以保证其线程安全。

```java
private static final ThreadLocal<Kryo> kryos = new ThreadLocal<Kryo>() {
    protected Kryo initialValue() {
        Kryo kryo = new Kryo();
        // configure kryo instance, customize settings
        return kryo;
    };
};
// Somewhere else, use Kryo
Kryo k = kryos.get();
...
```



或者使用kryo提供的pool:

```java
public KryoPool newKryoPool() {
    return new KryoPool.Builder(() -> {
        final Kryo kryo = new Kryo();
        kryo.setInstantiatorStrategy(new Kryo.DefaultInstantiatorStrategy(
            new StdInstantiatorStrategy()));
        return kryo;
    }).softReferences().build();
}
```



### 2. 解决增删字段

kryo默认不支持Bean中增删字段

在实际开发中，class增删字段是很常见的事情，但对于kryo来说，确是不支持的，而如果恰好需要(集群)缓存数据，那么这个问题会被放得更大。例如一个对象使用kryo序列化后，数据放入了缓存中，而这时候如果这个对象增删了一个属性，那么缓存中反序列化的时候就会报错。所以频繁使用缓存的场景，可以尽量避免kryo。

不过现在的Kryo提供了兼容性的支持，使用CompatibleFieldSerializer.class，在kryo.writeClassAndObject时候写入的信息如下:

```
class name|field length|field1 name|field2 name|field1 value| filed2 value
```

而在读入kryo.readClassAndObject时，会先读入field names，然后匹配当前反序列化类的field和顺序再构造结果。对两种读写方式均有效. 当然如果在做好缓存隔离的情况下，这一切都不用在意。

```java
kryo.setDefaultSerializer(new SerializerFactory.CompatibleFieldSerializerFactory());
```

也可以换成支持增减字段的其他框架, 如protoBuff.