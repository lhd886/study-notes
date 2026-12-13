# Zookeeper java整合

## 一、Curator java客户端

### 1. Curator 简介

#### 1.1 介绍

Curator 是 Apache ZooKeeper 的Java客户端库。

> 常见的ZooKeeper Java API ：
>
> - 原生Java API
>
> - ZkClient
>
> - Curator

Curator 项目的目标是简化 ZooKeeper 客户端的使用。

Curator 最初是 Netfix 研发的,后来捐献了 Apache 基金会,目前是 Apache 的顶级项目。

官网：http://curator.apache.org/



#### 1.2 相关依赖

```xml
<dependency>
    <groupId>org.apache.curator</groupId>
    <artifactId>curator-framework</artifactId>
    <version>2.12.0</version>
</dependency>
<dependency>
    <groupId>org.apache.curator</groupId>
    <artifactId>curator-recipes</artifactId>
    <version>2.12.0</version>
</dependency>
```



### 2. Curator  节点操作



#### 2.1 连接服务器

方式一：

```java
@Test
public void testConnect(){

    /**
     * 创建重试策略
     */
    RetryPolicy policy = new ExponentialBackoffRetry(3000,10);


    /**
         * connectString: 服务端地址
         * sessionTimeoutMs：session会话超时时间（毫秒）
         * connectionTimeoutMs：connect连接超时时间（毫秒）
         * retryPolicy：重试的策略
         */
    CuratorFramework client = CuratorFrameworkFactory
        .newClient("192.168.56.3:2184", 60*1000, 15*1000,policy);

    // 开始连接服务器
    client.start();
}
```



方式二：

```java
@Test
public void testConnect(){

    /**
     * 创建重试策略
     */
    RetryPolicy policy = new ExponentialBackoffRetry(3000,10);

    /**
     * 使用builder创建
     */
    CuratorFramework client = CuratorFrameworkFactory.builder()
        .connectString("192.168.56.3:2184")
        .sessionTimeoutMs(60 * 1000)
        .connectionTimeoutMs(15 * 1000)
        .retryPolicy(policy)
        .namespace("test")
        .build();


    client.start();
}
```



> **参数说明**
>
> - `onnectString`: 服务端地址列表,多个服务端地址用逗号隔开，例如 192.168.56.3:2184,192.168.56.2:2184
> - `retryPolicy`:重试策略,内建有四种重试策略,也可以自行实现RetryPolicy接口
> - `sessionTimeoutMs`：会话超时时间，单位毫秒，默认60000ms
> - `connectionTimeoutMs`：连接创建超时时间，单位毫秒，默认60000ms

> namespace: 命名空间隔绝，默认添加前缀地址
>
> 例如：命名空间：lhd  添加节点 /add  ====>  添加了节点 lhd/add



#### 2.2 建立节点



- 初始内容为空，默认存储客户端IP地址

```java
client.create().forPath("/path");
```



- 附带初始化数据

```java
client.create().forPath("/path2", "test1".getBytes());
```



- 设置节点类型

```java
// 临时节点
client.create().withMode(CreateMode.EPHEMERAL).forPath("/path3");
```

> Zookeeper的节点创建模式：
>
> - `PERSISTENT`：持久化节点
> - `PERSISTENT_SEQUENTIAL`：持久化顺序节点
> - `EPHEMERAL`：临时节点
> - `EPHEMERAL_SEQUENTIAL`：临时顺序节点



- 创建多级节点，自动创建父节点

```java
client.create()
	// 如果父节点不存在，则创建父节点
    .creatingParentContainersIfNeeded()
    .withMode(CreateMode.EPHEMERAL)
    .forPath("/abc/path", "init".getBytes());
```





#### 2.3 删除节点

- 删除单个节点

```java
 client.delete().forPath("/path");
```



- 删除带有子节点的节点

```java
client.delete()
    .deletingChildrenIfNeeded()
    .forPath("/path");
```



- 强制保证删除

```java
client.delete()
    .guaranteed()
    .forPath("/path");
```



- 强制指定版本进行删除

```java
client.delete()
      .withVersion(100)
      .forPath("/path");
```



- 删除后回调函数

```java
client.delete().guaranteed().inBackground(new BackgroundCallback() {
    /**
     *
     * @param curatorFramework 客户端对象
     * @param curatorEvent 事件对象，获得节点信息，事件信息
     * @throws Exception
     */
    @Override
    public void processResult(CuratorFramework curatorFramework, CuratorEvent curatorEvent) throws Exception {

    }
}).forPath("/path");
```





#### 2.4 修改节点

- 修改节点数据内容

```java
client.setData().forPath("/path","data".getBytes());
```



- 指定版本修改数据内容（主要使用）

```java
// 查询节点的版本号
Stat stat = new Stat();
byte[] data = client.getData()
    .storingStatIn(stat)
    .forPath("/path");
int version = stat.getVersion();

// 指定版本号修改信息，版本号不一致，修改失败
client.setData().withVersion(version).forPath("/path","data".getBytes());
```



#### 2.5 查询节点

- 查询节点数据

```java
byte[] data = client.getData().forPath("/path2");
```



- 查询节点的子节点数据

```java
List<String> strings = client.getChildren().forPath("/path");
```



- 查询节点状态信息

```java
// 相关拥有的信息
private long czxid;
private long mzxid;
private long ctime;
private long mtime;
private int version; // 节点的版本
private int cversion;
private int aversion;
private long ephemeralOwner;
private int dataLength;
private int numChildren;
private long pzxid;
```

```java
Stat stat = new Stat();
byte[] data = client.getData()
    .storingStatIn(stat)
    .forPath("/path2");
```



- 查询节点是否存在

```java
Stat stat = client.checkExists().forPath("/path");
```



#### 2.6 **操作事务**

- **同步操作**

> CuratorFramework的实例包含`inTransaction()`接口方法，调用此方法开启一个ZooKeeper事务. 可以复合`create`, `setData`, `check`, `and/or delete` 等操作然后调用`commit()`作为一个**原子操作提交**。一个例子如下：

```java
client.inTransaction()
    .check().forPath("/path")
    .and()
    .create().withMode(CreateMode.EPHEMERAL).forPath("/path", "data".getBytes())
    .and()
    .setData().withVersion(1000).forPath("/path", "data2".getBytes())
    .and()
    .commit();
```



- **异步操作**

> `Curator`提供异步接口，引入了`BackgroundCallback`接口用于处理异步接口调用之后服务端返回的结果信息。`BackgroundCallback`接口中一个重要的回调值为`CuratorEvent`，里面包含事件类型、响应吗和节点的详细信息。
>
> **注意**：如果`inBackground()`方法不指定executor，那么会默认使用Curator的EventThread去进行异步处理。

```java
ExecutorService executor = Executors.newFixedThreadPool(2);
client.create()
    .creatingParentsIfNeeded()
    .withMode(CreateMode.EPHEMERAL)
    // 异步
    // .inBackground()
    .inBackground((client1, event) -> {
        // 事件类型
        CuratorEventType type = event.getType();
        // 结果编码
        int resultCode = event.getResultCode();
        System.out.println("事件类型: " + type + ", 结果编码: " + resultCode);
    }, executor)
    .forPath("/path");
```



#### 2.7 相关参数

**CuratorEventType**

| 事件类型 | 对应CuratorFramework实例的方法 |
| -------- | ------------------------------ |
| CREATE   | create()                       |
| DELETE   | delete()                       |
| EXISTS   | checkExists()                  |
| GET_DATA | getData()                      |
| SET_DATA | setData()                      |
| CHILDREN | getChildren()                  |
| SYNC     | sync(String,Object)            |
| GET_ACL  | getACL()                       |
| SET_ACL  | setACL()                       |
| WATCHED  | Watcher(Watcher)               |
| CLOSING  | close()                        |





**响应码(getResultCode())**

| 响应码 | 意义                                     |
| ------ | ---------------------------------------- |
| 0      | OK，即调用成功                           |
| -4     | ConnectionLoss，即客户端与服务端断开连接 |
| -110   | NodeExists，即节点已经存在               |
| -112   | SessionExpired，即会话过期               |



### 3.  Curator 监听事件

**强烈推荐使用`ConnectionStateListener`监控连接的状态，当连接状态为LOST，curator-recipes下的所有Api将会失效或者过期**。

zookeeper原生支持通过注册`Watcher`来进行事件监听，但是开发者需要反复注册(Watcher只能单次注册单次使用)。**Cache是Curator中对事件监听的包装，可以看作是对事件监听的本地缓存视图，能够自动为开发者处理反复注册监听**。Curator提供了三种Watcher(Cache)来监听结点的变化。

> - NodeCache : 只是监听某一个特定的节点
>
> - PathChildrenCache : 监控一个ZNode的子节点. 
>
> - TreeCache : 可以监控整个树上的所有节点，类似于PathChildrenCache和NodeCache的组合



#### 3.1 Path Cache

**Path Cache用来监控一个Znode的子节点**. 当一个子节点增加， 更新，删除时， Path Cache会改变它的状态，会包含最新的子节点，子节点的数据和状态，而状态的变更将通过`PathChildrenCacheListener`通知。

实际使用时会涉及到四个类：

- PathChildrenCache
- PathChildrenCacheEvent
- PathChildrenCacheListener
- ChildData

通过下面的构造函数创建Path Cache:

```java
public PathChildrenCache(CuratorFramework client, String path, boolean cacheData);
```



想使用cache，必须调用它的start方法，使用完后调用close方法。 可以设置StartMode来实现启动的模式。

NORMAL：正常初始化。

BUILD_INITIAL_CACHE：在调用start()之前会调用rebuild()。

POST_INITIALIZED_EVENT： 当Cache初始化数据后发送一个`PathChildrenCacheEvent.Type#INITIALIZED`事件

`addListener(PathChildrenCacheListener listener)`可以增加listener监听缓存的变化。

`getCurrentData()`方法返回一个List对象，可以遍历所有的子节点。



*设置/更新、移除其实是使用client (CuratorFramework)来操作, 不通过PathChildrenCache操作*。

```java
// 创建path cache
/**
 * 注意：如果new PathChildrenCache(client, PATH, cacheData)中的参数cacheData值设置为false，
 * 则示例中的event.getData() 将返回null，cache将不会缓存节点数据。
 */
PathChildrenCache cache = new PathChildrenCache(client, PATH, true);
cache.start(PathChildrenCache.StartMode.NORMAL);

// 添加一个监听器
cache.getListenable()
    .addListener((client, event) -> {
        // 事件类型
        PathChildrenCacheEvent.Type type = event.getType();
        System.out.println("事件类型：" + type);
        // 子节点数据
        ChildData data = event.getData();
        System.out.println("子节点数据：" + data);
    });

```

注意：如果`new PathChildrenCache(client, PATH, cacheData)`中的参数`cacheData`值设置为`false`，则示例中的`event.getData()`将返回null，cache将不会缓存节点数据。





#### 3.2 Node Cache

`Node Cache`与`Path Cache`类似，**`Node Cache`只是监听某一个特定的节点**。它涉及到下面的三个类：

- `NodeCache`：Node Cache实现类
- `NodeCacheListener`：节点监听器
- `ChildData`： 节点数据

`getCurrentData()`将得到节点当前的状态，通过它的状态可以得到当前的值。

```java
// 创建NodeCache
NodeCache nodeCache = new NodeCache(client, PATH);
// 必须要先start
nodeCache.start();

NodeCacheListener listener = () -> {
    System.out.println("节点变化");
    ChildData currentData = nodeCache.getCurrentData();
    if (currentData != null) {
        System.out.println("节点数据：" + currentData);
    }else {
        System.out.println("节点无数据");
    }
};
nodeCache.getListenable().addListener(listener);

```



#### 3.3 Tree Cache
Tree Cache可以监控整个树上的所有节点，主要涉及到下面四个类：

- `TreeCache`：Tree Cache实现类
- `TreeCacheListener`：监听器类
- `TreeCacheEvent`：触发的事件类
- `ChildData`：节点数据

```java
TreeCache treeCache = new TreeCache(client, PATH);
treeCache.start();

treeCache.getListenable().addListener((client1, event) -> {
    TreeCacheEvent.Type type = event.getType();
    ChildData data = event.getData();
    System.out.println("事件类型：" + type + ", 节点数据：" + data);
});
```





## 二、分布式锁



### 1. 分布式锁原理

![image-20231207202922630](https://minio.opentoolbox.cn/md-images/md/ZooKeeper%20Java%E6%95%B4%E5%90%88/2026_05_05_jm0dc4.png)

> **核心思想**：当客户端要获取锁，则创建节点，使用完锁，则删除该节点。
>
> 分布式锁原理流程
>
> 1. 客户端获取锁时，在lock节点下创建临时顺序节点。
>
> 2. 为该客户端获取到了锁。使用完锁后，将该节点删除。
>
> 3. 如果发现自己创建的节点并非lock所有子节点中最小的，说明自己还没有获取到锁，此时客户端需要找到比自己小的那个节点，同时对其注册事件监听器，监听删除事件。
>
> 4. 如果发现比自己小的那个节点被删除，则客户端的Watcher会收到相应通知，此时再次判断自己创建的节点是否是lock子节点中序号最小的，如果是则获取到了锁，如果不是则重复以上步骤继续获取到比自己小的一个节点并注册监听。





### 2. 分布式锁实现



#### 2.1 Curator实现分布式锁API

> - 在Curator中有五种锁方案：
>
>   - `InterProcessSemaphoreMutex`：分布式不可重入排它锁
>
>   - `InterProcessMutex`：分布式可重入排它锁
>
>   - `InterProcessReadWriteLock`：分布式读写锁
>   - `lnterProcessMultiLock`：将多个锁作为单个实体管理的容器
>   - `InterProcessSemaphoreV2`：共享信号量



#### 2.2 分布式锁的使用



zookeeper还提供了可协商的撤销机制，通过为`mutex`设置*撤销监听器*来支持撤销`mutex`, 通过调用`makeRevocable(RevocationListener<T> listener)`来实现。

如果你请求撤销当前的锁，可以调用`Revoker.attemptRevoke(CuratorFramework client, String path)`方法,此时`RevocationListener`将会回调。

```java
this.lock = new InterProcessMutex(client, lockPath);
// 将锁设为可撤销的. 当别的进程或线程想让你释放锁时Listener会被调用。
lock.makeRevocable((forLock -> {

}));

```





##### 2.2.1 可重入共享锁

**Shared Reentrant Lock**：`Shared`意味着锁是全局可见的，客户端都可以请求锁。`Reentrant`和JDK的`ReentrantLock`类似，即可重入。意味着**同一个客户端在拥有锁的同时，可以多次获取，不会被阻塞**。 它是由类`InterProcessMutex`来实现。 

- 构造函数如下：

```java
public InterProcessMutex(CuratorFramework client, String path);
```

- 锁的操作
  - 通过`acquire()`获得锁，并提供超时机制。
  - 通过`release()`方法释放锁。



###### **代码示例**

> *模拟的共享资源*， 这个资源期望只能单客户端的访问，否则会有并发问题。

```java
/**
 * 共享资源
 */
public class FakeLimitedResource {
    private final AtomicBoolean inUse = new AtomicBoolean(false);
    private final Random random = new Random(System.currentTimeMillis());

    /**
     * use方法最多只能有一个客户端调用
     * 否则，抛出异常
     * @throws InterruptedException
     */
    public void use() throws InterruptedException {
        // 真实环境中我们会在这里访问/维护一个共享的资源
        //这个例子在使用锁的情况下不会非法并发异常IllegalStateException
        //但是在无锁的情况由于sleep了一段时间，很容易抛出异常
        if (!inUse.compareAndSet(false, true)) {
            throw new IllegalStateException("同一时间，只能被一个客户端访问！！！");
        }
        try {
            Thread.sleep(random.nextInt(2_000));
        } finally {
            inUse.set(false);
        }
    }
}
```

> 然后创建一个`InterProcessMutexDemo`类， 它负责请求锁， 使用资源，释放锁这样一个完整的访问过程。

```java
/**
 *
 * 然后创建一个InterProcessMutexDemo类， 它负责请求锁， 使用资源，释放锁这样一个完整的访问过程。
 */

public class InterProcessMutexDemo {


    /**
     * 代码也很简单，生成10个client， 每个client重复执行10次 请求锁–访问资源–释放锁的过程。
     * 每个client都在独立的线程中。 结果可以看到，锁是随机的被每个实例排他性的使用。
     */

    private InterProcessMutex lock;
    private final FakeLimitedResource resource;
    private final String clientName;

    public InterProcessMutexDemo(CuratorFramework client, String lockPath, FakeLimitedResource resource, String clientName) {
        this.resource = resource;
        this.clientName = clientName;
        this.lock = new InterProcessMutex(client, lockPath);
        // 将锁设为可撤销的. 当别的进程或线程想让你释放锁时Listener会被调用。
        lock.makeRevocable((forLock -> {

        }));
    }


    /**
     * 同一线程再次 acquire，首先判断当前的 映射表内(threadData)是否有该线程的锁信息，如果有 则原子+1，然后返回
     * 可重入互斥锁
     * 加锁执行
     * @param time
     * @param unit
     * @throws Exception
     */
    public void doWork(long time, TimeUnit unit) throws Exception {
        if (!lock.acquire(time, unit)) {
            throw new IllegalStateException(clientName + "获取互斥锁锁失败");
        }
        try {
            System.out.println(clientName + " 获取到互斥锁");
            resource.use(); //access resource exclusively
        } finally {
            System.out.println(clientName + " 释放互斥锁");
            lock.release(); // always release the lock in a finally block
        }
    }

    private static final int QTY = 5;
    private static final int REPETITIONS = QTY * 10;
    private static final String PATH = "/examples/locks";

    public static void main(String[] args) throws Exception {
        final FakeLimitedResource resource = new FakeLimitedResource();
        ExecutorService service = Executors.newFixedThreadPool(QTY);
        final TestingServer server = new TestingServer();
        try {
            for (int i = 0; i < QTY; ++i) {
                final int index = i;
                Callable<Void> task = () -> {
                    // 创建客户端
                    CuratorFramework client = CuratorFrameworkFactory.newClient(server.getConnectString(), new ExponentialBackoffRetry(1000, 3));
                    try {
                        // 启动
                        client.start();
                        final InterProcessMutexDemo example = new InterProcessMutexDemo(client, PATH, resource, "Client " + index);
                        // 执行
                        for (int j = 0; j < REPETITIONS; ++j) {
                            example.doWork(10, TimeUnit.SECONDS);
                        }
                    } catch (Throwable e) {
                        e.printStackTrace();
                    } finally {
                        CloseableUtils.closeQuietly(client);
                    }
                    return null;
                };
                service.submit(task);
            }
            service.shutdown();
            service.awaitTermination(10, TimeUnit.MINUTES);
        } finally {
            CloseableUtils.closeQuietly(server);
        }
    }

}
```



##### 2.2.2 不可重入共享锁

**Shared Lock**：与上面`InterProcessMutex`相比，少了`Reentrant`的功能。

不可在同一客户端重入，使用上与`InterProcessMutex`使用相同



> 运行后发现，有且只有一个client成功获取第一个锁(第一个`acquire()`方法返回true)，然后它自己阻塞在第二个`acquire()`方法，获取第二个锁超时；其他所有的客户端都阻塞在第一个`acquire()`方法超时并且抛出异常。 这样也就验证了`InterProcessSemaphoreMutex`实现的锁是不可重入的。



##### 2.2.3 可重入读写锁

**Shared Reentrant Read Write Lock**：

类似JDK的`ReentrantReadWriteLock`，读写锁一个负责读操作，另外一个负责写操作。读操作在写锁没被使用时可同时由多个进程使用，而写锁在使用时不允许读(阻塞)。 此锁是可重入的。一个拥有写锁的线程可重入读锁，但是读锁却不能进入写锁。这也意味着写锁可以降级成读锁， 比如`请求写锁 --->请求读锁--->释放读锁 ---->释放写锁`。从读锁升级成写锁是不行的。 可重入读写锁主要由两个类实现：`InterProcessReadWriteLock`、`InterProcessMutex`。使用时首先创建一个`InterProcessReadWriteLock`实例，然后再根据你的需求得到读锁或者写锁，读写锁的类型是`InterProcessMutex`。



##### 2.2.4 信号量

一个计数的信号量类似JDK的`Semaphore`。 JDK中`Semaphore`维护的一组许可(permits)，而`Curator`中称之为租约(Lease)。 有两种方式可以决定`semaphore`的最大租约数。第一种方式是用户给定`path`并且指定最大`LeaseSize`。第二种方式用户给定path并且使用`SharedCountReader`类。如果不使用`SharedCountReader`, 必须保证所有实例在多进程中使用相同的(最大)租约数量,否则有可能出现A进程中的实例持有最大租约数量为10，但是在B进程中持有的最大租约数量为20，此时租约的意义就失效了。

**调用`acquire()`会返回一个租约对象。 客户端必须在`finally`中`close`这些租约对象，否则这些租约会丢失掉**。 但是，如果客户端`sessio`n由于某种原因比如`crash`丢掉， 那么这些客户端持有的租约会自动`close`， 这样其它客户端可以继续使用这些租约。 租约还可以通过下面的方式返还：

```java
public void returnAll(Collection<Lease> leases)
public void returnLease(Lease lease)
```



**注意你可以一次性请求多个租约，如果`Semaphore`当前的租约不够，则请求线程会被阻塞**。 同时还提供了超时的重载方法。

```java
public Lease acquire()
public Collection<Lease> acquire(int qty)
public Lease acquire(long time, TimeUnit unit)
public Collection<Lease> acquire(int qty, long time, TimeUnit unit)
```



`hared Semaphore`使用的主要类包括下面几个： `InterProcessSemaphoreV2`、`Lease`、`SharedCountReader`。 使用示例代码如下：

```java
public class InterProcessSemaphoreDemo {


    private static final int MAX_LEASE = 10;
    private static final String PATH = "/examples/locks";

    /**
     * 首先我们先获得了5个租约， 最后我们把它还给了semaphore。 接着请求了一个租约，
     * 因为semaphore还有5个租约，所以请求可以满足，返回一个租约，还剩4个租约。
     * 然后再请求5个租约，因为租约不够，阻塞到超时，还是没能满足，返回结果为null(租约不足会阻塞到超时，然后返回null，不会主动抛出异常；如果不设置超时时间，会一致阻塞)。
     *
     上面说讲的锁都是公平锁(fair)。 总ZooKeeper的角度看， 每个客户端都按照请求的顺序获得锁，不存在非公平的抢占的情况。
     * @param args
     * @throws Exception
     */

    public static void main(String[] args) throws Exception {
        FakeLimitedResource resource = new FakeLimitedResource();
        try (TestingServer server = new TestingServer()) {

            // 创建客户端并启动
            CuratorFramework client = CuratorFrameworkFactory.newClient(server.getConnectString(), new ExponentialBackoffRetry(1000, 3));
            client.start();

            // 信号量
            InterProcessSemaphoreV2 semaphore = new InterProcessSemaphoreV2(client, PATH, MAX_LEASE);

            // 获取5个租约
            Collection<Lease> leases = semaphore.acquire(5);
            System.out.println("get " + leases.size() + " leases");

            // 获取1个租约
            Lease lease = semaphore.acquire();
            System.out.println("get another lease");

            // 处理资源
            resource.use();

            // 在获取5个租约，由于最多只有10个，前面已经使用了6个，租约不足。
            // 如果在获得所有租赁之前时间到期，则获得的租赁子集将自动关闭
            Collection<Lease> leases2 = semaphore.acquire(5, 10, TimeUnit.SECONDS);
            System.out.println("Should timeout and acquire return " + leases2);

            // 返还一个租约
            System.out.println("return one lease");
            semaphore.returnLease(lease);

            // 返还多个租约
            System.out.println("return another 5 leases");
            semaphore.returnAll(leases);
        }
    }
}

```



##### 2.2.5 多共享锁对象

**`Multi Shared Lock`是一个锁的容器。 当调用`acquire()`， 所有的锁都会被`acquire()`，如果请求失败，所有的锁都会被`release`。 同样调用`release`时所有的锁都被`release`(失败被忽略)**。 基本上，它就是组锁的代表，在它上面的请求释放操作都会传递给它包含的所有的锁。 主要涉及两个类：`InterProcessMultiLock`、`InterProcessLock`。 它的构造函数需要包含的锁的集合，或者一组ZooKeeper的path。

```java
public InterProcessMultiLock(List<InterProcessLock> locks);
public InterProcessMultiLock(CuratorFramework client, List<String> paths);
```

