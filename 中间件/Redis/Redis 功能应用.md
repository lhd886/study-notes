# Redis 功能应用

## 1. Stream消息队列

### （1）使用

- **XADD** - 添加消息到末尾

> - XADD key ID field value [field value ...]
> - eg: XADD mystream ***** name Sara surname OConnor
> - **key** ：队列名称，如果不存在就创建
>
> * **ID** ：消息 id，我们使用 * 表示由 redis 生成，可以自定义，但是要自己保证递增性。
> * **field value** ： 记录。



- **XREADGROUP GROUP** - 读取消费者组中的消息

> - XREADGROUP GROUP group consumer [COUNT count] [BLOCK milliseconds] [NOACK] STREAMS key [key ...] ID [ID ...]
>
> - XREADGROUP GROUP consumer-group-name consumer-name COUNT 1 STREAMS mystream >
> - **group** ：消费组名
> - **consumer** ：消费者名。
> - **count** ： 读取数量。
> - **milliseconds** ： 阻塞毫秒数。
> - **key** ： 队列名。
> - **ID** ： 消息 ID。





### （2）java代码实现

- **处理队列中未消费的信息**

```java
    /**
     * 处理消息队列中未消费的信息
     * @param groupName
     * @param consumerName
     * @param seconds
     * @param streamKey
     * @param clazz
     * @param createRecordFallback
     * @param <T>
     */
    public <T> void handleConsumeList(String groupName, String consumerName, Integer seconds, String streamKey
            ,Class<T> clazz, Function<T,Object> createRecordFallback){
        while (true) {
            try {
                // 1.获取消息队列中的订单信息 XREADGROUP GROUP g1 c1 COUNT 1 BLOCK 2000 STREAMS s1 >
                List<MapRecord<String, Object, Object>> list = stringRedisTemplate.opsForStream().read(
                        Consumer.from(groupName, consumerName),
                        StreamReadOptions.empty().count(1).block(Duration.ofSeconds(seconds)),
                        StreamOffset.create(streamKey, ReadOffset.lastConsumed())
                );
                // 2.判断订单信息是否为空
                if (list == null || list.isEmpty()) {
                    // 如果为null，说明没有消息，继续下一次循环
                    continue;
                }

                // 解析数据
                MapRecord<String, Object, Object> record = list.get(0);
                Map<Object, Object> value = record.getValue();

                T t = BeanUtil.fillBeanWithMap(value, clazz.newInstance(), true);

                // 3.创建订单记录
                createRecordFallback.apply(t);

                // 4.确认消息 XACK
                stringRedisTemplate.opsForStream().acknowledge(streamKey, groupName, record.getId());
            } catch (Exception e) {
                System.out.println("处理订单异常"+ e.getMessage());

                //处理异常消息
                handlePendingList(groupName,consumerName,seconds,streamKey,clazz,createRecordFallback);
            }
        }
    }
```

- **处理消费错误未确认的消息**

```java
    /**
     * 处理消费但未确认的消息队列
     * @param groupName
     * @param consumerName
     * @param seconds
     * @param streamKey
     * @param clazz
     * @param createRecordFallback
     * @param <T>
     */
    public <T> void handlePendingList(String groupName, String consumerName, Integer seconds, String streamKey
            ,Class<T> clazz, Function<T,Object> createRecordFallback){
        while (true) {
            try {
                // 1.获取pending-list中的订单信息 XREADGROUP GROUP g1 c1 COUNT 1 BLOCK 2000 STREAMS s1 0
                List<MapRecord<String, Object, Object>> list = stringRedisTemplate.opsForStream().read(
                        Consumer.from(groupName, consumerName),
                        StreamReadOptions.empty().count(1).block(Duration.ofSeconds(seconds)),
                        StreamOffset.create(streamKey, ReadOffset.from("0"))
                );
                // 2.判断订单信息是否为空
                if (list == null || list.isEmpty()) {
                    // 如果为null，说明没有异常消息，结束循环
                    break;
                }
                // 解析数据
                MapRecord<String, Object, Object> record = list.get(0);
                Map<Object, Object> value = record.getValue();

                T t = BeanUtil.fillBeanWithMap(value, clazz.newInstance(), true);

                // 3.创建订单记录
                createRecordFallback.apply(t);

                // 4.确认消息 XACK
                stringRedisTemplate.opsForStream().acknowledge(streamKey, groupName, record.getId());

            } catch (Exception e) {
                System.out.println("处理订单异常"+ e.getMessage());
                try{
                    Thread.sleep(20);
                }catch(Exception e1){
                    e1.printStackTrace();
                }
            }
        }
    }
```

- 执行

```java
public void doRedisStream(){
            (new Thread(){
            @Override
            public void run() {
                handleConsumeList();
            }
        }).start();
}
```



## 2. GEO地理位置

| 方法名            | 作用                                                         |
| ----------------- | ------------------------------------------------------------ |
| geoadd            | 添加地理位置的坐标。                                         |
| geopos            | 获取地理位置的坐标                                           |
| geodist           | 计算两个位置之间的距离                                       |
| georadius         | 根据用户给定的经纬度坐标来获取指定范围内的地理位置集合。     |
| georadiusbymember | 根据储存在位置集合里面的某个地点获取指定范围内的地理位置集合 |
| geohash           | 返回一个或多个位置对象的 geohash 值。                        |

### （1）添加坐标

> **语法：**GEOADD key  经度  纬度 成员名  [经度  纬度 成员名 ...]



> **EG：**GEOADD Sicily 13.361389 38.115556 "Palermo" 15.087269 37.502669 "Catania"

### （2）获取坐标

> **语法：**GEOPOS key 成员名 [ 成员名...]

> **EG:**  GEOPOS KeyName  member1 member2

### （3）获取两个位置之间的距离

> **语法：**GEODIST key 成员名1  成员名2 [m|km|ft|mi]
>
> **单位：**
>
> ​	**m** ：米，默认单位。
>
> ​	**km** ：千米。
>
> ​	**mi** ：英里。
>
> ​	**ft** ：英尺。



### （4）获取指定范围内的地理位置集合

- **指定经纬度**的范围内的位置集合

> **语法：**GEORADIUS key  经度 纬度  距离值  距离单位(m|km|ft|mi)  [后面可附加其他参数]

- **指定成员**的范围内的位置集合

> **语法：**GEORADIUS key 成员名  距离值  距离单位(m|km|ft|mi)  [后面可附加其他参数]

> **可附加的其他参数**
>
> [WITHCOORD] [WITHDIST]  [WITHHASH]    [COUNT count]          [ASC|DESC] 
>
> ​    返回距离          返回经纬度   有序集合分值    限定返回的记录数    ASC: 距离从近到远。DESC:距离从远到近。

### （5）获得位置geohash 值

> **语法：**GEOHASH key 成员名1  成员名2



## 3. BitMap 签到





## 4. HyperLogLog 访问流量统计



## 5. lua脚本使用

### （1）编写lua脚本

- 编写使用redis的命令

```lua
-- 调用脚本
redis.call('set', 'name', 'lhd')
```

- 解析

> **redis.call(命令, KEY值, VALUE值)；**

### （2）运行脚本

> 在java环境中运行脚本

- **创建lua工具类**

```java
import cn.hutool.extra.spring.SpringUtil;
import org.springframework.core.io.ClassPathResource;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.data.redis.core.script.DefaultRedisScript;

import java.util.ArrayList;
import java.util.List;

/**
 * 创建时间：2023/4/2
 * 开发工具：IntelliJ IDEA 2021.3
 * JDK版本：1.8
 * 项目名称：springBootStudy
 * 创建人: lhd
 * 说明：lua脚本的工具类
 */
public class LuaUtils {

    // 处理redis
    private  static StringRedisTemplate stringRedisTemplate;

    // 泛型为返回值
    private static final DefaultRedisScript<Object> REDIS_SCRIPT;

    static {
        REDIS_SCRIPT = new DefaultRedisScript<Object>();
        // 设置返回类型
        REDIS_SCRIPT.setResultType(Object.class);
        // 装配静态的bean
        stringRedisTemplate = SpringUtil.getBean(StringRedisTemplate.class);

    }

    // 初始化数据
    public static void init(String luaPath){
        // 设置脚本位置 ClassPathResource 指的Resource下的资源
        REDIS_SCRIPT.setLocation(new ClassPathResource(luaPath));
    }

    /**
     * 执行lua脚本
     * @param keys
     * @param args
     */
    public static Object executeLua(String luaPath,List<String> keys, Object...args){
        init(luaPath);
        return  stringRedisTemplate.execute(REDIS_SCRIPT,keys,args);
    }

    public static Object executeLua(String luaPath,String key, Object...args){
        init(luaPath);
        List<String> keys = new ArrayList<>();
        keys.add(key);
        return stringRedisTemplate.execute(REDIS_SCRIPT,keys,args);
    }

}
```

- **执行脚本**

> - tringRedisTemplate.execute(REDIS_SCRIPT, **keys**, **args**);
> - keys => KEYS    args => ARGV

```java
    @Test
    public void test(){
        
        System.out.println((String)LuaUtils.executeLua("test.lua","key", "OKOKOK"));
        
    }
```

```lua
-- test.lua
--  key
local key = KEYS[1]

-- 参数
local args = ARGV[1]

return "key="..key.." args="..args
```



## 6. 登录验证

#### （1）验证码登录

##### a. 创建dto

```java
@Data
public class LoginFormDTO {
    /**
     * 用户名
     */
    private String username;

    /**
     * 电话号
     */
    private String phone;
    
    /**
     * 验证码
     */
    private String varCode;
    /**
     * 密码
     */
    private String password;
}

```

##### b. 创建线程用户

每一个登录的用户都有一个独立的线程维护相应的数据，创建一个UserHolder类保存登录用户的数据

```java
public class UserHolder {
    // UserThreadLocal
    private static final ThreadLocal<UserVo> tl = new ThreadLocal<>();

    public static void saveUser(UserVo user){
        tl.set(user);
    }

    public static UserVo getUser(){
        return tl.get();
    }

    public static void removeUser(){
        tl.remove();
    }
}
```



##### c. 发送验证码

```java
    /**
     * 获得验证码
     * @param phone
     */
    @PostMapping("/code")
    public BaseResponse sendCode(@RequestParam("phone") String phone){
        // 1. 校验手机的格式是否正确
        if(!RegexUtils.isPhoneInvalid(phone)){
            return ResultUtils.error(Code.PARAMS_ERROR,"电话格式错误");
        }

        // 2. 生成验证码
        String varCode = RandomUtil.randomNumbers(6);

        // 3. 将验证码放入redis中
        redisUtils.set(LOGIN_CODE_KEY+phone,varCode,LOGIN_CODE_TTL,LOGIN_CODE_TIMEUNIT);

        // 4. 响应验证码，返回到前端
        return ResultUtils.success(varCode);

    }
```

##### d. 登录

```java
    /**
     * 登录/注册一体
     * @param loginForm
     */
    @PostMapping("/login")
    public BaseResponse login(LoginFormDTO loginForm){

        String phone = loginForm.getPhone();
        // 1. 校验手机的格式是否正确
        if(!RegexUtils.isPhoneInvalid(phone)){
            return ResultUtils.error(Code.PARAMS_ERROR,"电话格式错误");
        }
        
        // 2. 获得验证码
        String redisVarCode = redisUtils.get(LOGIN_CODE_KEY+phone);
        String varCode =loginForm.getVarCode();
        System.out.println(varCode);
        System.out.println(redisVarCode);

        // 3. 查询验证码是否过期
        if(redisVarCode==null|| !redisVarCode.equals(varCode)){
            return ResultUtils.error(Code.OPERATION_ERROR,"验证码错误或过期，请重试");
        }


        // 4. 查询是否存在用户
        LambdaQueryWrapper<User> queryWrapper = new LambdaQueryWrapper<>();
        queryWrapper.eq(User::getPhone,phone);
        User user =  userService.getOne(queryWrapper);
        System.out.println("user = " + user);

        // 5，判断用户是否存在
        if(user==null){
            // 创建用户并添加到数据库
            user = userService.createUserWithPhone(phone);
        }

        // 6. 生成token
        String token = UUID.randomUUID().toString().replace("-","");
        // 7. 存储token到redis
        String tokenKey = LOGIN_TOKEN_KEY + token;
        redisUtils.set(tokenKey,user,LOGIN_TOKEN_TTL,LOGIN_TOKEN_TIMEUNIT);


        // 返回token
        return ResultUtils.success(token);
    }
```

##### e. 访问拦截

- 创建登录拦截器

```java
public class LoginInterceptor implements HandlerInterceptor {

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception {
        // 1.判断是否需要拦截（ThreadLocal中是否有用户）
        if (UserHolder.getUser() == null) {
            // 没有，需要拦截，设置状态码
            response.setStatus(401);
           
            // 拦截
            return false;
        }
        // 有用户，则放行
        return true;
    }
}
```

- 创建token拦截器：刷新token的过期时间，

```java
public class RefreshTokenInterceptor implements HandlerInterceptor {

    private StringRedisTemplate stringRedisTemplate;

    public RefreshTokenInterceptor(StringRedisTemplate stringRedisTemplate) {
        this.stringRedisTemplate = stringRedisTemplate;
    }

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception {
        // 1.获取请求头中的token
        String token = request.getHeader("authorization");

        if (StrUtil.isBlank(token)) {
            System.out.println("token为空");
            return true;
        }

        // 2.基于TOKEN获取redis中的用户
        String key  = LOGIN_TOKEN_KEY + token;

        String json = stringRedisTemplate.opsForValue().get(key);
        // 3.判断用户是否存在
        if (json==null) {
            return true;
        }

        // 5.将查询到的hash数据转为UserVO
        UserVo userVo = JSONUtil.toBean(json,UserVo.class);

        // 6.存在，保存用户信息到 ThreadLocal
        UserHolder.saveUser(userVo);

        // 7.刷新token有效期
        stringRedisTemplate.expire(key, LOGIN_TOKEN_TTL, LOGIN_TOKEN_TIMEUNIT);

        // 8.放行
        return true;
    }

    @Override
    public void afterCompletion(HttpServletRequest request, HttpServletResponse response, Object handler, Exception ex) throws Exception {
        // 移除用户
        UserHolder.removeUser();
    }
}
```



## 7. 业务缓存

### （1）业务逻辑

> **更新策略**：更新数据库--->删除redis缓存的数据
>
> **查询策略**：查询Redis缓存--->命中返回信息，未命中查询数据库 ---> 返回数据库信息 
>
> ​				  ---> 同时将数据库信息写入Redis缓存



### （2）更新业务信息

> 业务的逻辑图

<img src="https://lhd88.oss-cn-chengdu.aliyuncs.com/imgs_md/202308162145547.png" alt="image-20230401135259491" style="zoom: 67%;" />



```java
// BusObj为业务对象
public Result update(BusObj obj){
    Long id = obj.getId();
    
    if(id == null){
        return Result.error();
    }
    
    // 1. 更新数据库
    updateById(obj);
    
    // 2. 删除缓存 Key是对应得缓存
    RedisUnit.delete(Key);
    
    return Result.ok();
}
```

> **更新信息的模板**

```java
    /**
     * 更新信息通用版
     * @param t
     * @param KeyPrefix
     * @param updateFallback 更新的函数，参数为object
     * @param <T>
     * @return
     */
    public <T,ID> BaseResponse update(T t, ID id, String KeyPrefix , Function<T,Boolean> updateFallback){

        String idStr = String.valueOf(id);
        // 1. 更新数据库信息
        if(!updateFallback.apply(t)){
            return ResultUtils.error(Code.OPERATION_ERROR,"更新数据失败");
        }

        // 2. 删除缓存 Key是对应得缓存
        if(get(KeyPrefix+idStr)!=null)
            stringRedisTemplate.delete(KeyPrefix+idStr);

        return ResultUtils.success("更新成功");
    }

    /**
     * 更新信息通过id
     * 保证必须有id字段和getId函数
     * @param t
     * @param KeyPrefix
     * @param updateFallback
     * @param <T>
     * @return
     */
    public <T> BaseResponse update(T t, String KeyPrefix,Function<T,Boolean> updateFallback){
        Class<T> clazz = (Class<T>) t.getClass();
        try {
            // 获得函数
            Method method = clazz.getMethod("getId");

            // 获得Id
            Long id = (Long) method.invoke(t);
            if(id == null){
                return ResultUtils.error(Code.NOT_FOUND_ERROR,"更新id不存在");
            }

            // 更新数据库信息
            if(!updateFallback.apply(t)){
                ResultUtils.error(Code.OPERATION_ERROR);
            }

            // 2. 删除缓存 Key是对应得缓存
            if(get(KeyPrefix+id)!=null)
                stringRedisTemplate.delete(KeyPrefix+id);

        } catch (NoSuchMethodException e) {
            System.out.println("未找到名为 getId 的相关函数");
            e.printStackTrace();
        } catch (InvocationTargetException | IllegalAccessException e) {
            e.printStackTrace();
        }

        return ResultUtils.success("更新成功");
    }
```



### （3）查询业务信息

#### a. 查询信息

```java
/**
 * 缓存查询信息
 * @param keyPrefix
 * @param id
 * @param type
 * @param dbFallback
 * @param time
 * @param unit
 * @param <R>
 * @param <ID>
 * @return
 */
public <R,ID> R queryWithPassThrough(
        String keyPrefix, ID id, Class<R> type, Function<ID, R> dbFallback, Long time, TimeUnit unit){

    String key = keyPrefix + id;

    // 1.从redis查询相关缓存
    String json = stringRedisTemplate.opsForValue().get(key);

    // 2.判断是否存在
    if (StrUtil.isNotBlank(json)) {
        // 3.存在，直接返回信息对象
        return JSONUtil.toBean(json, type);
    }

    // 判断命中的是否是空值
    if (json != null) {
        // 返回一个错误信息
        return null;
    }

    // 4.不存在，根据id查询数据库
    R r = dbFallback.apply(id);

    // 5.不存在，返回错误
    if (r == null) {
        // 将空值写入redis
        stringRedisTemplate.opsForValue().set(key, "", CACHE_NULL_TTL, TimeUnit.MINUTES);
        // 返回错误信息
        return null;
    }

    // 6.存在，写入redis
    this.set(key, r, time, unit);
    return r;
}
```



#### b. 更新业务信息

> 业务逻辑图

![image-20230402114946556](https://minio.opentoolbox.cn/md-images/md/Redis%20%E5%8A%9F%E8%83%BD%E5%BA%94%E7%94%A8/2026_05_05_bz73lf.png)

```java
    /**
     * 通过互斥锁来解决缓存击穿问题
     * @param keyPrefix
     * @param id
     * @param type
     * @param dbFallback
     * @param time
     * @param unit
     * @param <R>
     * @param <ID>
     * @return
     */
    public <R, ID> R queryWithMutex(
            String keyPrefix, String LockKeyPrefix, ID id, Class<R> type, Function<ID, R> dbFallback, Long time, TimeUnit unit) {

        // 业务信息的key
        String key = keyPrefix + id;

        // 1.从redis查询对应的业务的缓存
        String busJson = stringRedisTemplate.opsForValue().get(key);

        // 2.判断是否存在
        if (StrUtil.isNotBlank(busJson)) {
            // 3.存在，直接返回
            return JSONUtil.toBean(busJson, type);
        }
        // 判断命中的是否是空值
        if (busJson != null) {
            // 返回一个错误信息
            return null;
        }

        // 4.实现缓存重建
        // 4.1.获取互斥锁
        String lockKey = LockKeyPrefix + id;
        R r = null;
        try {
            boolean isLock = tryLock(lockKey);
            // 4.2.判断是否获取成功
            if (!isLock) {
                // 4.3.获取锁失败，休眠并重试
                Thread.sleep(50);
                return queryWithMutex(keyPrefix, LockKeyPrefix, id, type, dbFallback, time, unit);
            }

            // 4.4.获取锁成功，根据id查询数据库
            r = dbFallback.apply(id);
            // 5.不存在，返回错误
            if (r == null) {
                // 将空值写入redis
                stringRedisTemplate.opsForValue().set(key, "", CACHE_NULL_TTL, TimeUnit.MINUTES);
                // 返回错误信息
                return null;
            }

            // 6.存在，写入redis
            this.set(key, r, time, unit);
        } catch (InterruptedException e) {
            throw new RuntimeException(e);
        }finally {
            // 7.释放锁
            unlock(lockKey);
        }

        // 8.返回
        return r;
    }
```

#### c. 查询业务信息

![image-20230402115351033](https://minio.opentoolbox.cn/md-images/md/Redis%20%E5%8A%9F%E8%83%BD%E5%BA%94%E7%94%A8/2026_05_05_hqr70r.png)

```java

/**
     * 设置带有逻辑过期的缓存
     * @param key
     * @param value
     * @param time
     * @param unit
     */
public void setWithLogicalExpire(String key, Object value, Long time, TimeUnit unit) {
    // 设置逻辑过期
    RedisData redisData = new RedisData();
    redisData.setData(value);
    redisData.setExpireTime(LocalDateTime.now().plusSeconds(unit.toSeconds(time)));
    // 写入Redis
    stringRedisTemplate.opsForValue().set(key, JSONUtil.toJsonStr(redisData));
}

/**
     * 基于逻辑过期方式来解决缓存击穿问题
     * @param keyPrefix
     * @param id
     * @param type
     * @param dbFallback
     * @param time
     * @param unit
     * @param <R>
     * @param <ID>
     * @return
     */
public <R, ID> R queryWithLogicalExpire(
    String keyPrefix, String lockKeyPrefix,ID id, Class<R> type, Function<ID, R> dbFallback, Long time, TimeUnit unit) {

    String key = keyPrefix + id;

    // 1.从redis查询table的缓存
    String json = stringRedisTemplate.opsForValue().get(key);

    // 2.判断是否存在
    if (StrUtil.isBlank(json)) {
        // 3.存在，直接返回
        return null;
    }

    // 4.命中，需要先把json反序列化为对象
    RedisData redisData = JSONUtil.toBean(json, RedisData.class);
    R r = JSONUtil.toBean((JSONObject) redisData.getData(), type);
    LocalDateTime expireTime = redisData.getExpireTime();

    // 5.判断是否过期
    if(expireTime.isAfter(LocalDateTime.now())) {
        // 5.1.未过期，直接返回店铺信息
        return r;
    }

    // 5.2.已过期，需要缓存重建
    // 6.缓存重建
    // 6.1.获取互斥锁
    String lockKey = lockKeyPrefix + id;
    boolean isLock = tryLock(lockKey);

    // 6.2.判断是否获取锁成功
    if (isLock){

        // 6.3.成功，开启独立线程，实现缓存重建
        CACHE_REBUILD_EXECUTOR.submit(() -> {
            try {
                // 查询数据库
                R newR = dbFallback.apply(id);
                // 重建缓存
                this.setWithLogicalExpire(key, newR, time, unit);
            } catch (Exception e) {
                throw new RuntimeException(e);
            }finally {

                // 释放锁
                unlock(lockKey);
            }
        });
    }

    // 6.4.返回过期的业务信息
    return r;
}
```





## 8. 秒杀业务

#### （1）生成唯一ID

![1653363172079](https://minio.opentoolbox.cn/md-images/md/Redis%20%E5%8A%9F%E8%83%BD%E5%BA%94%E7%94%A8/2026_05_05_pu2kk2.png)

```java
@Component
public class RedisIdWorker {
    /**
     * 开始时间戳
     */
    private static final long BEGIN_TIMESTAMP = 1640995200L;
    
    /**
     * 序列号的位数
     */
    private static final int COUNT_BITS = 32;

    private StringRedisTemplate stringRedisTemplate;

    public RedisIdWorker(StringRedisTemplate stringRedisTemplate) {
        this.stringRedisTemplate = stringRedisTemplate;
    }

    public long nextId(String keyPrefix) {
        // 1.生成时间戳
        LocalDateTime now = LocalDateTime.now();
        long nowSecond = now.toEpochSecond(ZoneOffset.UTC);
        long timestamp = nowSecond - BEGIN_TIMESTAMP;

        // 2.生成序列号
        // 2.1.获取当前日期，精确到天
        String date = now.format(DateTimeFormatter.ofPattern("yyyy:MM:dd"));
        // 2.2.自增长
        long count = stringRedisTemplate.opsForValue().increment("icr:" + keyPrefix + ":" + date);

        // 3.拼接并返回
        return timestamp << COUNT_BITS | count;
    }
}
```

#### （2）编写秒杀业务

- 业务逻辑图

![image-20230402093623683](https://minio.opentoolbox.cn/md-images/md/Redis%20%E5%8A%9F%E8%83%BD%E5%BA%94%E7%94%A8/2026_05_05_w7o1uu.png)



- 解决的问题

> **超卖问题**
>
> ​	多线程并发的情况下可能在订单数为1的时候多个未买过的用户线程判断库存充足，同时下单就会出现超卖，所以使用**乐观锁**解决超卖问题



> **一人一单问题**

```java
// 完成查询的功能

@PostMapping("/buy/{id}")
public BaseResponse buyGoods(@PathVariable("id") Integer id){

    // 1. 查询秒杀业务
    Good good = iGoodService.getById(id);

    // 2. 查询时间是否正确
    Long nowTime =  new Date().getTime();
    if(good.getEndTime().getTime()<nowTime||good.getStartTime().getTime()>nowTime){
        return ResultUtils.error(Code.OPERATION_ERROR,"时间未到或过期,请检查时间");
    }

    // 3. 判断库存是否充足
    if(good.getNumber()<0){
        return ResultUtils.error(Code.OPERATION_ERROR,"库存不足");
    }

    // 4. 创建订单
    Long userId = UserHolder.getUser().getId();
    synchronized (userId.toString().intern()){
        // 获取代理对象
        IGoodService proxy = (IGoodService) AopContext.currentProxy();
        return proxy.createOrder(good.getId());
    }

}
```

```java
@Resource
private IOrderService iOrderService;

@Override
@Transactional
public BaseResponse createOrder(Long goodId) {

    // 1. 判断一人一单
    Long userId = UserHolder.getUser().getId();
    Long count =  iOrderService.query().eq("user_id",userId).eq("good_id",goodId).count();
    if(count>0){
        return ResultUtils.error(Code.OPERATION_ERROR,"该用户已经购买");
    }

    // 2. 乐观锁解决超卖问题 扣减数量
    boolean success = update().setSql("number = number -1")
        .eq("good_id",goodId)
        // 以库存数量作为乐观锁版本
        .gt("number",0)
        .update();
    if(!success){
        return ResultUtils.error(Code.OPERATION_ERROR,"库存不足");
    }

    // 3. 生成订单
    Order order = new Order();
    // 这里可以替换为唯一id
    //order.setId();
    order.setGoodId(goodId);
    order.setNumber(1);
    order.setUserId(userId);
    order.setCreateTime(new Date());
    order.setUpdateTime(new Date());
    if(!iOrderService.save(order)){
        return ResultUtils.error(Code.OPERATION_ERROR);
    }
    return ResultUtils.success(true);
}
```

