# Redis 生产问题

## 一、缓存穿透

### 1. 问题描述

> 缓存穿透是指恶意访问者故意访问**缓存中不存在的数据**，导致每次请求都需要查询数据库，从而**绕过缓存直接访问数据库**，导致数据库压力过大。

![image-20231128165036709](https://minio.opentoolbox.cn/md-images/md/Redis%20%E7%94%9F%E4%BA%A7%E9%97%AE%E9%A2%98/2026_05_05_rc587q.png)

### 2. 解决方案

> 1. **使用布隆过滤器**：布隆过滤器是一种数据结构，可以快速判断一个元素是否存在于集合中。通过布隆过滤器可以在缓存层面快速判断请求的数据是否存在于缓存中，从而避免无效的数据库查询。
> 2. **设置缓存空对象或特殊值**：当数据库中不存在某个数据时，可以将空对象或者特定的标记存储在缓存中，从而避免对数据库的无效查询。
> 3. **数据预热**：在系统启动时，可以预先将热门数据加载到缓存中，从而避免冷启动时大量的数据库查询。
> 4. **限流和监控**：对请求进行限流，防止恶意请求对系统造成过大的压力。同时，通过监控系统可以及时发现异常请求并进行处理。



### 3. 实现方案

#### 3.1 布隆过滤器

> 实现布隆过滤器的方式有很多种, Guava,Redisson等



1. 引入依赖

   ```java
   <dependency>
       <groupId>com.google.guava</groupId>
       <artifactId>guava</artifactId>
       <version>22.0</version>
   </dependency>
   ```

2. 创建布隆过滤器

   > 创建布隆过滤器时要传入期望处理的**元素数量**，及**最期望的误报的概率**。如下分别是500和0.01。

   ```java
   BloomFilter<Integer> filter = BloomFilter.create(
     Funnels.integerFunnel(),
     500,
     0.01);
   ```

3. 添加元素到过滤器

   ```java
   filter.put(1);
   filter.put(2);
   filter.put(3);
   ```

4. 判断是否存在

   > 因为布隆过滤器是一种概率型数据结构，因此返回true表示元素有极大的概率存在。当返回false那么表示元素一定不存在。

   ```java
   assertThat(filter.mightContain(1)).isTrue();
   assertThat(filter.mightContain(2)).isTrue();
   assertThat(filter.mightContain(3)).isTrue();
    
   assertThat(filter.mightContain(100)).isFalse();
   ```

5. 使用建议

   > 尽量使用准确的集合元素大小,减少误判



#### 3.2 设置空对象

> 请求通过了第一步的校验，查询数据库得到的数据不存在，此时我们仍然去缓存数据，缓存一个空值或一个特殊值的数据。
>
> 但是要注意：如果缓存了空值或特殊值要设置一个**短暂的过期时间**。

```java
public CoursePublish getCoursePublishCache(Long courseId) {

    //查询缓存
    Object  jsonObj = redisTemplate.opsForValue().get("course:" + courseId);

    if(jsonObj!=null){
        String jsonString = jsonObj.toString();
        if(jsonString.equals("null"))
            return null;
        CoursePublish coursePublish = JSON.parseObject(jsonString, CoursePublish.class);
        return coursePublish;
    } else {
        //从数据库查询
        System.out.println("从数据库查询数据...");
        CoursePublish coursePublish = getCoursePublish(courseId);
        //设置过期时间300秒
        redisTemplate.opsForValue().set("course:" + courseId, JSON.toJSONString(coursePublish),30, TimeUnit.SECONDS);
        return coursePublish;
    }
}
```



## 二、缓存雪崩



### 1. 问题描述

> 缓存雪崩是缓存中**大量key失效后**当高并发到来时导致大量请求到数据库，瞬间耗尽数据库资源，导致数据库无法使用。
>
> 原因有可能是**Key同时过期**,也可能是**服务器宕机**

![image-20231128173321968](https://minio.opentoolbox.cn/md-images/md/Redis%20%E7%94%9F%E4%BA%A7%E9%97%AE%E9%A2%98/2026_05_05_rqzo8e.png)

### 2. 解决方案

- 服务器宕机

> 1. 采用 Redis 集群，避免单机出现问题整个缓存服务都没办法使用。
> 2. 限流，避免同时处理大量的请求。

- 大量Key值同时过期

> 1. 设置不同的失效时间比如随机设置缓存的失效时间。
> 2. 缓存永不失效（不太推荐，实用性太差）。
> 3. 设置二级缓存
> 4. 使用同步锁控制查询数据库的线程



### 3. 解决方案

#### 3.1 设置随机过期时间

```java
redisTemplate.opsForValue()
    .set("course:" + courseId, JSON.toJSONString(coursePublish),300+new Random().nextInt(100), TimeUnit.SECONDS);
```



## 三、缓存击穿

### 1. 问题描述

> 缓存击穿是指**大量并发访问同一个热点数据**，当热点数据失效后同时去请求数据库，瞬间耗尽数据库资源，导致数据库无法使用。

![image-20231128180634983](https://minio.opentoolbox.cn/md-images/md/Redis%20%E7%94%9F%E4%BA%A7%E9%97%AE%E9%A2%98/2026_05_05_rx721m.png)





### 2. 解决方案

> 1. 设置热点数据永不过期或者过期时间比较长。
>
> 2. **提前预热**: 针对热点数据提前预热，将其存入缓存中并设置合理的过期时间比如秒杀场景下的数据在秒杀结束之前不过期。
>
> 3. **设置数据库互斥锁**: 请求数据库写数据到缓存之前，先获取互斥锁，保证只有一个请求会落到数据库上，减少数据库的压力。
