# Zookeeper 基本原理

## 一、简介

### 1. 概述

首先zookeeper是一个开源分布式的协调服务项目，主要为集群提供数据一致的协调服务，在整个集群中负责各个节点的数据复制和同步。

如果把集群中每个节点比喻成各种小动物，那么zookeeper就是动物园管理员，这也是zookeeper名字的由来。

zookeeper底层是基于类似文件系统的目录节点树的方式进行数据的存储，同时维护和监控存储数据的状态变化，通过监控这些数据状态变化，从而达到基于数据的集群管理。



下面来看下zookeeper的工作机制：

![img](https://minio.opentoolbox.cn/md-images/md/Zookeeper%20%E5%9F%BA%E6%9C%AC%E5%8E%9F%E7%90%86/2026_05_05_ruo8de.webp)



如上图，从设计模式来看的话，zookeeper是基于**观察者模式设计**的分布式服务管理框架，它负责存储和管理数据，然后可以接受观察者注册，当数据的状态变化后，zookeeper就通知那些在zookeeper上注册的观察者，从而让观察者能及时的做出相应的反应。



### 2. 特点

zookeeper的特点有：

1. 一个领导者(leader)，多个跟随者(follower)。
2. 集群中只要有半数以上的节点存活zookeeper集群就能正常服务。
3. 每个server保存一份相同的数据副本，client无论连接到哪个server，数据都是一致的。
4. 更新的请求是顺序进行的，即来自同一个client的更新请求按发送的顺序依次执行。
5. 数据更新具有原子性，即一次数据更新要么成功要么失败。
6. 具有实时性，在一定时间范围内，client能读到最新的数据。



### 3. 数据结构

zookeeper的数据模型结构与Unix文件系统的类似，整体上可以看作是一棵树，每个节点称作一个ZNode，每一个ZNode默认能存储1MB的数据，每个ZNode都可以通过路径唯一标识。如下图所示：

![img](https://minio.opentoolbox.cn/md-images/md/Zookeeper%20%E5%9F%BA%E6%9C%AC%E5%8E%9F%E7%90%86/2026_05_05_qgeszs.webp)



**注**：节点不是目录，可以类比文件，目录相当于箱子可以存东西，节点相当于文件，通过这个节点（文件）可以找到下一个节点（文件）。



### 4. 应用场景

zookeeper提供的服务包括：命名服务、配置管理、集群管理、服务器节点动态上下线、软负载均衡等。

**命名服务**：在分布式环境下，经常需要对应用或服务进行统一命名便于识别。比如访问百度的域名www.baidu.com时其实是访问的不同的服务器地址，但这些不同的服务器地址的域名都是相同的。

**配置管理**：分布式环境下，要求集群中的配置信息是一致的，配置文件修改后希望能快速同步到各个节点上，配置文件修改后的同步就可以交给zookeeper来管理。

**集群管理**：集群中每个节点都在zookeeper上进行注册，可以实现监控节点的状态。可以把zookeeper想象成班长，把客户端想象成学生，老师可以通过班长知道学生的实时状态。

**服务器动态上下线**：刚开始已经介绍过了，就是客户端能实时洞察到服务器上下线的变化，就是通过zookeeper实现的。

**软负载均衡**：在zookeeper中记录每台服务器的访问量，让访问量少的服务器去处理最新的客户端请求，类似于Nginx的负载均衡功能。



## 二、内部原理

### 1. 节点类型

zookeeper的节点类型常用有四种，分别为：

1. **持久化目录节点** 客户端与zookeeper断开连接后，该类型节点依旧存在。
2. **持久化顺序编号目录节点** 客户端与zookeeper断开连接后，该类型节点依旧存在，只是zookeeper给该类型节点名称进行了顺序编号。
3. **临时目录节点** 客户端与zookeeper断开连接后，该类型节点被删除。
4. **临时顺序编号目录节点** 客户端与zookeeper断开连接后，该类型节点被删除，只是zookeeper给该类型节点名称进行了顺序编号。

**注**：创建带顺序编号的节点时，znode名称后会附加一个顺序号，顺序号是一个单调递增的计数器，由父节点进行维护。在分布式系统中，顺序号可以被用于为所有的事件进行全局排序，这样客户端就可以通过顺序号来推断事件的顺序。



### 2. Stat结构体

每个znode都维护stat的数据结构，里面存储了该节点的全部状态信息。比如上面用get命令获取节点的值时，会返回节点的全部状态信息。

下面解释下stat结构体中每个参数的含义：

- **czxid**：创建节点时的事务id
- **ctime**：创建节点时间(毫秒，从1970年开始)
- **mzxid**：最后一次修改数据节点时的事务id
- **mtime**：最后一次修改节点的时间(毫秒，从1970年开始)
- **pzxid**：子节点列表最后一次修改事务的id
- **cversion**：子节点版本号/修改次数，每次修改加1
- **dataversion**：数据版本号，数据每次修改加1
- **aclversion**：权限版本号，修改加1
- **ephemeralowner**：临时节点的sessionId，持久节点为0
- **datalength**：节点数据长度
- **numchildren**：拥有子节点数量



### 3. 监听器原理

![img](https://minio.opentoolbox.cn/md-images/md/Zookeeper%20%E5%9F%BA%E6%9C%AC%E5%8E%9F%E7%90%86/2026_05_05_4b1qkw.webp)

> 如上图，监听器步骤详解为：
>
> 1. 首先要有一个main线程。
> 2. 在main线程中创建zookeeper客户端，这时就会创建两个线程，一个负责网络连接通信的connect，一个负责监听listener。
> 3. 通过connect线程将注册的监听事件发送给zookeeper。
> 4. 在zookeeper的注册监听器列表中将注册的监听事件添加到列表中。
> 5. zookeeper监听到有数据或路径变化，就会将这个消息发送给listener线程。
> 6. listener线程内部会调用process方法。





### 4. 选举机制

zookeeper的选举机制为半数机制，即集群中半数以上的节点存活则集群就可用，所以zookeeper适合安装奇数台节点。

下面用一个简单的例子来说明选举的过程：

1. 假设有五台服务器组成的zookeeper集群，它们的id从1-5，同时它们都是最新启动的，也就是没有历史数据，在存放数据量这一点上，都是一样的。

2. 这些服务器是依序启动的，服务器1启动投自己一票发起一次选举，此时服务器1票数一票，不够半数以上（3票），选举无法完成，服务器1状态保持为LOOKING。

3. 服务器2启动投自己一票发起一次选举，然后服务器1和服务器2交换选票信息，此时服务器1发现服务器2的ID比自己目前投票推举的（服务器1）大，更改选票为服务器2。此时服务器1票数0票，服务器2票数2票，没有半数以上结果，选举无法完成，服务器1，2状态保持LOOKING。

4. 服务器3启动，发起一次选举。此时服务器1和2都会更改选票为服务器3。此次投票结果：服务器1为0票，服务器2为0票，服务器3为3票。此时服务器3的票数已经超过半数，服务器3当选Leader。服务器1，2更改状态为FOLLOWING，服务器3更改状态为LEADING。

5. 服务器4启动，发起一次选举。此时服务器1，2，3已经不是LOOKING状态，不会更改选票信息。交换选票信息的结果为：服务器3为3票，服务器4为1票。此时服务器4服从多数，更改选票信息为服务器3，并更改状态为FOLLOWING。

6. 服务器5启动，同4一样更改状态为FOLLOWING。

![img](https://minio.opentoolbox.cn/md-images/md/Zookeeper%20%E5%9F%BA%E6%9C%AC%E5%8E%9F%E7%90%86/2026_05_05_n820ih.webp)



### 5. 写数据流程

![img](https://minio.opentoolbox.cn/md-images/md/Zookeeper%20%E5%9F%BA%E6%9C%AC%E5%8E%9F%E7%90%86/2026_05_05_g4lhpn.webp)



> 如上图所示，具体步骤为：
>
> 1. client向zookeeper的server1上写数据，发送一个写数据请求。
> 2. 如果server1不是leader，那么server1会把接收到的请求进一步转发给leader，因为每个zookeeper的server里面有一个是leader。这个leader会将写数据请求广播给各个server，比如server1和server2，各个server会将写数据请求加入待写队列，并向leader发送成功信息。
> 3. 当leader收到半数以上server的成功信息，说明该写操作可以执行。leader会向各个server发送提交信息，各个server收到信息后会落实队列里的写数据请求，此时写数据成功。
> 4. server1会进一步通知client写数据成功，这时认为整个写操作成功。



## 三、集群原理

### 1. Leader选举结构

在分布式计算中，`leader elections`是很重要的一个功能。这个选举过程是这样子的： 指派一个进程作为组织者，将任务分发给各节点。 在任务开始前， 哪个节点都不知道谁是leader(领导者)或者coordinator(协调者). 当选举算法开始执行后， 每个节点最终会得到一个唯一的节点作为任务leader. 除此之外，选举还经常会发生在leader意外宕机的情况下，新的leader要被选举出来。

**在zookeeper集群中，leader负责写操作，然后通过Zab协议实现follower的同步，leader或者follower都可以处理读操作**。 Curator有两种leader选举的recipe,分别是`LeaderSelector`和`LeaderLatch`。

- `LeaderSelector`：所有存活的客户端不间断的轮流做Leader。
- `LeaderLatch`：一旦选举出Leader，除非有客户端挂掉重新触发选举，否则不会交出领导权。



#### 1.1 LeaderLatch

`LeaderLatch`会和其它使用相同latch path的其它`LeaderLatch`交涉，然后其中一个最终会被选举为`leader`，可以通过`hasLeadership()`方法查看`LeaderLatch`实例是否leader。

类似JDK的`CountDownLatch`， `LeaderLatch`在请求成为`leadership`会`block`(阻塞)，一旦不使用`LeaderLatch`了，必须调用`close()`方法。 如果它是leader,会释放leadership， 其它的参与者将会选举一个leader。

异常处理： `LeaderLatch`实例可以增加`ConnectionStateListener`来监听网络连接问题。 当`SUSPENDED`或`LOST`时, leader不再认为自己还是leader。当`LOST`后连接重连后`RECONNECTED`, LeaderLatch会删除先前的ZNode然后重新创建一个。**LeaderLatch用户必须考虑导致leadership丢失的连接问题。 强烈推荐你使用`ConnectionStateListener`**。



```java
/**
 * 参与选举的所有节点，会创建一个顺序节点，其中最小的 节点会设置为 master 节点, 没抢到 Leader 的节点都监听 前一个节点的删除事件，
 * 在前一个节点删除后进行重新抢主，当 master 节点手动调用 close()方法或者 master 节点挂了之后，后续的子节点会抢占 master。
 其中 spark 使用的就是这种方法
 * @author 陈添明
 * @date 2018/12/14
 */
public class LeaderLatchTest {

    protected static String PATH = "/francis/leader";
    private final static String connectionInfo = "127.0.0.1:2181";
    private static final int CLIENT_QTY = 10;

    public static void main(String[] args) {
        List<CuratorFramework> clients = Lists.newArrayList();
        List<LeaderLatch> examples = Lists.newArrayList();

        try {

            /**
             * 创建10个客户端，并且创建对应的LeaderLatch
             */
            for (int i = 0; i < CLIENT_QTY; i++) {
                CuratorFramework client
                    = CuratorFrameworkFactory.newClient(connectionInfo, new ExponentialBackoffRetry(20000, 3));
                clients.add(client);
                LeaderLatch latch = new LeaderLatch(client, PATH, "Client #" + i);

                latch.addListener(new LeaderLatchListener(){
                    @Override
                    public void isLeader() {
                        System.out.println("I am Leader");
                    }

                    @Override
                    public void notLeader() {
                        System.out.println("I am not Leader");
                    }
                });

                examples.add(latch);
                client.start();
                latch.start();
            }

            Thread.sleep(10_000);
            /**
             * 获取当前的leader
             */
            LeaderLatch currentLeader = null;
            for (LeaderLatch latch : examples) {
                if (latch.hasLeadership()) {
                    currentLeader = latch;
                }
            }
            System.out.println("current leader is " + currentLeader.getId());
            System.out.println("release the leader " + currentLeader.getId());
            // 只能通过close释放当前的领导权
            currentLeader.close();

            Thread.sleep(5000);

            /**
             * 再次获取leader
             */
            for (LeaderLatch latch : examples) {
                if (latch.hasLeadership()) {
                    currentLeader = latch;
                }
            }
            System.out.println("current leader is " + currentLeader.getId());
            System.out.println("release the leader " + currentLeader.getId());
        } catch (Exception e) {
            e.printStackTrace();
        } finally {
            for (LeaderLatch latch : examples) {
                if (null != latch.getState())
                    CloseableUtils.closeQuietly(latch);
            }
            for (CuratorFramework client : clients) {
                CloseableUtils.closeQuietly(client);
            }
        }
    }
}

```



#### 1.2 LeaderSelector

LeaderSelector使用的时候主要涉及下面几个类：

- LeaderSelector
- LeaderSelectorListener
- LeaderSelectorListenerAdapter
- CancelLeadershipException

类似`LeaderLatch`,`LeaderSelector`必须start:`leaderSelector.start()`; 一旦启动，当实例取得领导权时你的listener的`takeLeadership()`方法被调用。而`takeLeadership()`方法只有领导权被释放时才返回。 当你不再使用LeaderSelector实例时，应该调用它的`close()`方法。



**异常处理**：`LeaderSelectorListener`类继承`ConnectionStateListener`。LeaderSelector必须小心连接状态的改变。如果实例成为leader, 它应该响应`SUSPENDED`或`LOST`。 当`SUSPENDED`状态出现时，实例必须假定在重新连接成功之前, 它可能不再是leader了。 如果LOST状态出现， 实例不再是leader， `takeLeadership()`方法返回。

**重要**: 推荐处理方式是当收到`SUSPENDED` 或`LOST`时抛出`CancelLeadershipException`异常。这是会导致`LeaderSelector`实例中断并取消执行`takeLeadership`方法的异常。这非常重要， 你必须考虑扩展`LeaderSelectorListenerAdapter`。 `LeaderSelectorListenerAdapter`提供了推荐的处理逻辑。



```java
/**
 * 当实例被选为leader之后，调用takeLeadership方法进行业务逻辑处理，处理完成即释放领导权。
 * autoRequeue()方法的调用确保此实例在释放领导权后还可能获得领导权。
 * 这样保证了每个节点都可以获得领导权。
 *
 * @author 陈添明
 * @date 2019/11/10
 */
public class LeaderSelectorTest {

    public static void main(String[] args) throws InterruptedException {
        List<LeaderSelector> leaderSelectors = new ArrayList<>();
        List<CuratorFramework> clients = new ArrayList<>();
        for (int i = 0; i < 10; i++) {
            CuratorFramework client = CuratorFrameworkFactory.newClient("localhost:2181", new ExponentialBackoffRetry(1000, 3));
            client.start();
            clients.add(client);

            LeaderSelector leaderSelector = new LeaderSelector(client, "/master", new LeaderSelectorListenerAdapter() {
                @Override
                public void takeLeadership(CuratorFramework curatorFramework) throws Exception {
                    System.out.println(Thread.currentThread().getName() + " is a leader");
                    Thread.sleep(Integer.MAX_VALUE);
                }

                @Override
                public void stateChanged(CuratorFramework client, ConnectionState newState) {
                    super.stateChanged(client, newState);
                }
            });
            leaderSelectors.add(leaderSelector);
        }
        leaderSelectors.forEach(leaderSelector -> {
            leaderSelector.autoRequeue();
            leaderSelector.start();
            try {
                Thread.sleep(1000);
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        });

        System.out.println("==================");
        clients.forEach(client -> {
            client.close();
            try {
                Thread.sleep(1000);
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        });
        Thread.sleep(100 * 1000);
    }
}

```



### 2. 集群角色

在ZooKeeper集群服中务中有三个角色：

- Leader 领导者 ：     
  1. 处理事务请求
  2. 集群内部各服务器的调度者

- Follower 跟随者 ：
  1. 处理客户端非事务请求，转发事务请求给Leader服务器
  2. 参与Leader选举投票

- Observer 观察者：
  1. 处理客户端非事务请求，转发事务请求给Leader服务器

![image-20231207225048701](https://minio.opentoolbox.cn/md-images/md/Zookeeper%20%E5%9F%BA%E6%9C%AC%E5%8E%9F%E7%90%86/2026_05_05_2kbk4e.png)





## 四、分布式原理

### 1. 共享 shared

#### 共享计数—SharedCount

这个类使用`int`类型来计数。 主要涉及三个类。`SharedCount`、`SharedCountReader`、`SharedCountListener`。 `SharedCount`代表计数器， 可以为它增加一个`SharedCountListener`，当计数器改变时此`Listener`可以监听到改变的事件，而`SharedCountReader`可以读取到最新的值， 包括字面值和带版本信息的值`VersionedValue`。





### 2. 分布式原子类 atomic

#### DistributedAtomicLong

顾名思义，计数器是用来计数的, 利用ZooKeeper可以实现一个集群共享的计数器。 只要使用相同的`path`就可以得到最新的计数器值， 这是由ZooKeeper的一致性保证的。 除了计数的范围比`SharedCount`大了之外， 它首先尝试使用乐观锁的方式设置计数器， 如果不成功(比如期间计数器已经被其它client更新了)， 它使用`InterProcessMutex`方式来更新计数值。

此计数器有一系列的操作：

- `get()`: 获取当前值
- `increment()`： 加一
- `decrement()`: 减一
- `add()`： 增加特定的值
- `subtract()`: 减去特定的值
- `trySet()`: 尝试设置计数值
- `forceSet()`: 强制设置计数值



### 3. 分布式屏障 Barrier

分布式`Barrier`是这样一个类： 它会阻塞所有节点上的等待进程，直到某一个被满足， 然后所有的节点继续进行。 比如赛马比赛中， 等赛马陆续来到起跑线前。 一声令下，所有的赛马都飞奔而出。

#### DistributedBarrier

`DistributedBarrier`类实现了栅栏的功能。 它的构造函数为`public DistributedBarrier(CuratorFramework client, String barrierPath)`。

1. 首先你需要设置栅栏，它将阻塞在它上面等待的线程:`setBarrier()`。
2. 然后需要阻塞的线程调用方法等待放行条件:` waitOnBarrier()`。
3. 当条件满足时，移除栅栏，所有等待的线程将继续执行：`removeBarrier()`。

异常处理`DistributedBarrier`会监控连接状态，当连接断掉时`waitOnBarrier()`方法会抛出异常。



```java
public class DistributedBarrierDemo {

    private static final int QTY = 5;
    private static final String PATH = "/examples/barrier";


    /**
     * 这个例子创建了controlBarrier来设置栅栏和移除栅栏。 我们创建了5个线程，在此Barrier上等待。
     * 最后移除栅栏后所有的线程才继续执行。
     * @param args
     * @throws Exception
     */

    public static void main(String[] args) throws Exception {
        try (TestingServer server = new TestingServer()) {
            CuratorFramework client = CuratorFrameworkFactory.newClient(server.getConnectString(), new ExponentialBackoffRetry(1000, 3));
            client.start();
            ExecutorService service = Executors.newFixedThreadPool(QTY);

            // 创建barrier
            DistributedBarrier controlBarrier = new DistributedBarrier(client, PATH);
            // 设置barrier
            controlBarrier.setBarrier();

            for (int i = 0; i < QTY; ++i) {
                final DistributedBarrier barrier = new DistributedBarrier(client, PATH);
                final int index = i;
                Callable<Void> task = () -> {
                    Thread.sleep((long) (3 * Math.random()));
                    System.out.println("Client #" + index + " waits on Barrier");
                    barrier.waitOnBarrier();
                    System.out.println("Client #" + index + " begins");
                    return null;
                };
                service.submit(task);
            }
            Thread.sleep(10000);
            System.out.println("all Barrier instances should wait the condition");
            // 放行
            controlBarrier.removeBarrier();
            service.shutdown();
            service.awaitTermination(10, TimeUnit.MINUTES);

            Thread.sleep(20000);
        }
    }
}

```



#### DistributedDoubleBarrier

双栅栏允许客户端在计算的开始和结束时同步。当足够的进程加入到双栅栏时，进程开始计算， 当计算完成时，离开栅栏。 双栅栏类是`DistributedDoubleBarrier`。 构造函数为:

```java
public DistributedDoubleBarrier(CuratorFramework client,
                                String barrierPath,
                                int memberQty)
```



`memberQty`是成员数量，当`enter()`方法被调用时，成员被阻塞，直到所有的成员都调用了`enter()`。 当`leave()`方法被调用时，它也阻塞调用线程，直到所有的成员都调用了`leave()`。 就像百米赛跑比赛， 发令枪响， 所有的运动员开始跑，等所有的运动员跑过终点线，比赛才结束。

```java
public class DistributedDoubleBarrierDemo {

    private static final int QTY = 5;
    private static final String PATH = "/examples/barrier";

    public static void main(String[] args) throws Exception {
        try (TestingServer server = new TestingServer()) {
            CuratorFramework client = CuratorFrameworkFactory.newClient(server.getConnectString(), new ExponentialBackoffRetry(1000, 3));
            client.start();
            ExecutorService service = Executors.newFixedThreadPool(QTY);
            for (int i = 0; i < QTY; ++i) {

                // 创建双栅栏
                final DistributedDoubleBarrier barrier = new DistributedDoubleBarrier(client, PATH, QTY);
                final int index = i;
                Callable<Void> task = () -> {

                    Thread.sleep((long) (3 * Math.random()));
                    System.out.println("Client #" + index + " enters");
                    barrier.enter();
                    System.out.println("Client #" + index + " begins");
                    Thread.sleep((long) (3000 * Math.random()));
                    barrier.leave();
                    System.out.println("Client #" + index + " left");
                    return null;
                };
                service.submit(task);
            }

            service.shutdown();
            service.awaitTermination(10, TimeUnit.MINUTES);
            Thread.sleep(Integer.MAX_VALUE);
        }
    }

}
```

