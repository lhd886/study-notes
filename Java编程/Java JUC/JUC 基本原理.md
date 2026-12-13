# JUC 基本原理

## 一、基本概念

### 1. 进程与线程

#### （1）进程线程概念

- 进程

> - 程序由指令和数据组成，但这些指令要运行，数据要读写，就必须将指令加载至 CPU，数据加载至内存。在 指令运行过程中还需要用到磁盘、网络等设备。进程就是用来加载指令、管理内存、管理 IO 的 
> - 当一个程序被运行，从磁盘加载这个程序的代码至内存，这时就开启了一个进程。 
> - 进程就可以视为程序的一个实例。大部分程序可以同时运行多个实例进程（例如记事本、画图、浏览器 等），也有的程序只能启动一个实例进程（例如网易云音乐、360 安全卫士等）



- 线程

> - 一个进程之内可以分为一到多个线程。
> -  一个线程就是一个指令流，将指令流中的一条条指令以一定的顺序交给 CPU 执行
> -  Java 中，线程作为最小调度单位，进程作为资源分配的最小单位。 在 windows 中进程是不活动的，只是作 为线程的容器



- 二者对比

> - 进程基本上相互独立的，而线程存在于进程内，是进程的一个子集 
>
> - 进程拥有共享的资源，如内存空间等，供其内部的线程共享 
>
> - 进程间通信较为复杂 
>
>   - 同一台计算机的进程通信称为 IPC（Inter-process communication） 
>   - 不同计算机之间的进程通信，需要通过网络，并遵守共同的协议，例如 HTTP 
>
> - 线程通信相对简单，因为它们共享进程内的内存，一个例子是多个线程可以访问同一个共享变量 
>
> - 线程更轻量，线程上下文切换成本一般上要比进程上下文切换低

#### （2）查看进程线程的方法

**windows**

> - 任务管理器可以查看进程和线程数，也可以用来杀死进程 
>
> - `tasklist` 查看进程 
>
> - `taskkill` 杀死进程

**linux**

> - ps -fe 查看所有进程
> - ps -fT -p  查看某个进程（PID）的所有线程
> - kill 杀死进程
> - top 按大写 H 切换是否显示线程
> - top -H -p  查看某个进程（PID）的所有线程

**java**

> - jps 命令查看所有 Java 进
> - jstack  查看某个 Java 进程（PID）的所有线程状态
> - jconsole 来查看某个 Java 进程中线程的运行情况（图形界面）

> jconsole 远程监控配置
>
> - 需要以如下方式运行你的 java 类
>
>   ```java
>   java -Djava.rmi.server.hostname=`ip地址` -Dcom.sun.management.jmxremote -
>   Dcom.sun.management.jmxremote.port=`连接端口` -Dcom.sun.management.jmxremote.ssl=是否安全连接 -
>   Dcom.sun.management.jmxremote.authenticate=是否认证 java类
>   ```
>
> - 修改 /etc/hosts 文件将 127.0.0.1 映射至主机名
>
> 如果要认证访问，还需要做如下步骤
>
> - 复制 jmxremote.password 文件
> - 修改 jmxremote.password 和 jmxremote.access 文件的权限为 600 即文件所有者可读写
> - 连接时填入 controlRole（用户名），R&D（密码）





### 2. 并行与并发

单核 cpu 下，线程实际还是 `串行执行` 的。操作系统中有一个组件叫做任务调度器，将 cpu 的时间片（windows 下时间片最小约为 15 毫秒）分给不同的程序使用，只是由于 cpu 在线程间（时间片很短）的切换非常快，人类感 觉是 同时运行的 。总结为一句话就是： `微观串行，宏观并行 `， 一般会将这种

 线程轮流使用 CPU 的做法称为并发(concurrent)

![image-20231004120352366](https://minio.opentoolbox.cn/md-images/md/JUC%20%E5%9F%BA%E6%9C%AC%E5%8E%9F%E7%90%86/2025_12_14_d550ab.png)<img src="https://minio.opentoolbox.cn/md-images/md/JUC%20%E5%9F%BA%E6%9C%AC%E5%8E%9F%E7%90%86/2025_12_29_3a073b.png" alt="image-20231004120440997" style="zoom:50%;" />

多核 cpu下，每个 核（core） 都可以调度运行线程，这时候线程可以是并行的。

![image-20231004120513695](https://minio.opentoolbox.cn/md-images/md/JUC%20%E5%9F%BA%E6%9C%AC%E5%8E%9F%E7%90%86/2025_12_14_a1e6e8.png)

![image-20231004120528396](https://minio.opentoolbox.cn/md-images/md/JUC%20%E5%9F%BA%E6%9C%AC%E5%8E%9F%E7%90%86/2025_12_14_55678a.png)



> - 并发（concurrent）是同一时间应对（dealing with）多件事情的能力 
>
> - 并行（parallel）是同一时间动手做（doing）多件事情的能力



## 二、线程创建

### 1. 继承Tread类

- 继承类创建

```java
// MyThread.java
public class MyThread extends Thread {
    public void run() {
        // ...
    }
}

// Main.java
public static void main(String[] args) {
    MyThread mt = new MyThread();
    mt.start();
}
```

- 匿名类创建

```java
// 创建线程对象
Thread t = new Thread() {
    public void run() {
        // 要执行的任务
    }
};
// 启动线程
t.start();
```

- 

### 2. 实现Runnable接口

- 实现接口

```java
public class MyRunnable implements Runnable {
    public void run() {
        // ...
    }
}

// Main.java
public static void main(String[] args) {
    MyRunnable instance = new MyRunnable();
    Thread thread = new Thread(instance);
    thread.start();
}
```

- 匿名创建

```java
Runnable runnable = new Runnable() {
    public void run(){
        // 要执行的任务
    }
};
// 创建线程对象
Thread t = new Thread( runnable );
// 启动线程
t.start(); 
```

- lambda 精简代码

```java
// 创建任务对象
Runnable task2 = () -> log.debug("hello");

// 参数1 是任务对象; 参数2 是线程名字，推荐
Thread t2 = new Thread(task2, "t2");
t2.start();
```



### 3. 实现Callable接口

> 原理是FutureTask 能够接收 Callable 类型的参数，用来处理有返回结果的情况

- 实现接口

```java
public class MyCallable implements Callable<Integer> {
    public Integer call() {
        return 123;
    }
}

public static void main(String[] args) throws ExecutionException, InterruptedException {
    MyCallable mc = new MyCallable();
    FutureTask<Integer> ft = new FutureTask<>(mc);
    Thread thread = new Thread(ft);
    thread.start();
    System.out.println(ft.get());
}
```

- 直接FutureTask匿名创建

```java
// 创建任务对象
FutureTask<Integer> task3 = new FutureTask<>(() -> {
    log.debug("hello");
    return 100;
});

// 参数1 是任务对象; 参数2 是线程名字，推荐
new Thread(task3, "t3").start();

// 主线程阻塞，同步等待 task 执行完毕的结果
Integer result = task3.get();
log.debug("结果是:{}", result);
```





### 4. 相关原理

#### （1） Thread 与 Runnable 的关系

Thread是Java中用于表示线程的类，通过创建Thread的实例对象，可以启动一个新的线程。Thread类提供了丰富的方法和属性，用于控制线程的执行和监视线程的状态。

Runnable是一个函数式接口，用于描述线程要执行的任务逻辑。它只定义了一个run()方法，该方法需要在一个新线程中执行的代码逻辑。

Thread类实际上是实现了Runnable接口的类，它提供了一个构造函数，可以接受一个Runnable对象作为参数。通过传递Runnable对象给Thread的构造函数，可以将任务逻辑分离出来，使得线程的创建和任务的执行可以分别进行。

使用Runnable接口的好处是可以实现资源的共享和代码的重用。多个线程可以共享同一个Runnable对象，这样就可以避免创建多个Thread对象，在多线程编程中更加灵活。

总而言之，Thread是表示线程的类，而Runnable是描述线程要执行的任务逻辑的接口。通过将Runnable对象传递给Thread类的构造函数，可以实现线程和任务的解耦，更好地组织和管理多线程程序。

> 特点：
>
> 方法1 是把线程和任务合并在了一起，方法2 是把线程和任务分开了 
>
> 用 Runnable 更容易与线程池等高级 API 配合 
>
> 用 Runnable 让任务类脱离了 Thread 继承体系，更灵活





## 三、线程运行

### 1. 基本原理

#### （1）栈与栈帧

Java Virtual Machine Stacks （Java 虚拟机栈）

我们都知道 JVM 中由堆、栈、方法区所组成，其中栈内存是给谁用的呢？其实就是线程，每个线程启动后，虚拟 机就会为其分配一块栈内存。

- 每个栈由多个栈帧（Frame）组成，对应着每次方法调用时所占用的内存
- 每个线程只能有一个活动栈帧，对应着当前正在执行的那个方法

#### （2）线程上下文切换

因为以下一些原因导致 cpu 不再执行当前的线程，转而执行另一个线程的代码

- 线程的 cpu 时间片用完
- 垃圾回收
- 有更高优先级的线程需要运行
- 线程自己调用了 sleep、yield、wait、join、park、synchronized、lock 等方法

当 Context Switch 发生时，需要由操作系统保存当前线程的状态，并恢复另一个线程的状态，Java 中对应的概念 就是程序计数器（Program Counter Register），它的作用是记住下一条 jvm 指令的执行地址，是线程私有的

- 状态包括程序计数器、虚拟机栈中每个栈帧的信息，如局部变量、操作数栈、返回地址等
- Context Switch 频繁发生会影响性能



### 2. 常见方法

#### （1）常见方法表

| 方法名           | static | 功能说明                                                     | 注意                                                         |
| ---------------- | ------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| start()          |        | 启动一个新线 程，在新的线程 运行 run 方法 中的代码           | start 方法只是让线程进入就绪，里面代码不一定立刻 运行（CPU 的时间片还没分给它）。每个线程对象的 start方法只能调用一次，如果调用了多次会出现 IllegalThreadStateExceptio |
| run()            |        | 新线程启动后会 调用的方法                                    | 如果在构造 Thread 对象时传递了 Runnable 参数，则 线程启动后会调用 Runnable 中的 run 方法，否则默 认不执行任何操作。但可以创建 Thread 的子类对象， 来覆盖默认行为 |
| join()           |        | 等待线程运行结 束                                            |                                                              |
| join(long n)     |        | 等待线程运行结 束,最多等待 n  毫秒                           |                                                              |
| getId()          |        | 获取线程长整型 的 id                                         | id 唯一                                                      |
| getName()        |        | 获取线程名                                                   |                                                              |
| setName(String)  |        | 修改线程名                                                   |                                                              |
| getPriority()    |        | 获取线程优先级                                               |                                                              |
| setPriority(int) |        | 修改线程优先级                                               | java中规定线程优先级是1~10 的整数，较大的优先级 能提高该线程被 CPU 调度的机率 |
| getState()       |        | 获取线程状态                                                 | Java 中线程状态是用 6 个 enum 表示，分别为： NEW, RUNNABLE, BLOCKED, WAITING,  TIMED_WAITING, TERMINATED |
| isInterrupted()  |        | 判断是否被打断                                               | 不会清除`打断标记`                                           |
| interrupt()      |        | 打断线程                                                     | 如果被打断线程正在 sleep，wait，join 会导致被打断 的线程抛出 InterruptedException，并清除 打断标 记 ；如果打断的正在运行的线程，则会设置 打断标 记 ；park 的线程被打断，也会设置 打断标记 |
| interrupted()    | static | 判断当前线程是 否被打断                                      | 会清除 打断标记                                              |
| currentThread()  | static | 获取当前正在执 行的线程                                      |                                                              |
| sleep(long n)    | static | 让当前执行的线 程休眠n毫秒， 休眠时让出 cpu  的时间片给其它 线程 |                                                              |
| yield()          | static | 提示线程调度器 让出当前线程对 CPU的使用                      | 主要是为了测试和调试                                         |



#### （2）start 与 run

调用run方法

> 直接调用run函数相当于普通函数调用方式

```java
public static void main(String[] args) {
    Thread t1 = new Thread("t1") {
        @Override
        public void run() {
            log.debug(Thread.currentThread().getName());
        }
    };
    t1.run();
    log.debug("do other things ...");
}

// 结果
14:56:03 [main] c.test1 - main
14:56:03 [main] c.test1 - do other things ...
```



调用start方法

> 使用 start 是启动新的线程，通过新的线程间接执行 run 中的代码
>
> 是异步调用的run方法

![image-20231004150420167](https://minio.opentoolbox.cn/md-images/md/JUC%20%E5%9F%BA%E6%9C%AC%E5%8E%9F%E7%90%86/2025_12_14_46d0ce.png)

```java
t1.start()
// 结果 
15:01:25 [main] c.test1 - do other things ...
15:01:25 [t1] c.test1 - t1
```



#### （3）sleep 与 yield

**sleep**

1. 调用 sleep 会让当前线程**从 Running 进入 Timed Waiting 状态（阻塞）** 

2. 其它线程可以使用 interrupt 方法打断正在睡眠的线程，这时 sleep 方法会抛出 InterruptedException 

   ```java
   public static void main(String[] args) throws InterruptedException {
       Thread t1 =  new Thread(()->{
           try {
               log.debug("enter sleep ");
               Thread.sleep(2000);
           } catch (InterruptedException e) {
               log.debug("wake up");
               e.printStackTrace();
           }
       });
       Thread.sleep(1000);
       System.out.println(t1.getState());
       // 异步的
       t1.interrupt();
   }
   
   // 结果会怕抛出异常
   16:19:57 [t1] c.test1 - wake up
       java.lang.InterruptedException: sleep interrupted
           at java.lang.Thread.sleep(Native Method)
           at juc.Main.lambda$main$0(Main.java:18)
           at java.lang.Thread.run(Thread.java:750)
   ```

   

3. 睡眠结束后的线程未必会立刻得到执行

4. 建议用 TimeUnit 的 sleep 代替 Thread 的 sleep 来获得更好的可读性

小案例：防止CPU使用率100%

```java
while(true){
    try {
        Thread.sleep(50);
    } catch (InterruptedException e) {
        e.printStackTrace();
    }
}
```



**yield**

1. 调用 yield 会让当前线程从 **Running 进入 Runnable 就绪状态**，然后调度执行其它线程 
2. 具体的实现依赖于操作系统的任务调度



#### （4）线程优先级(setPriority)

设置线程的优先级

> - 线程优先级会提示（hint）调度器优先调度该线程，但它仅仅是一个提示，调度器可以忽略它 
> - 如果 cpu 比较忙，那么优先级高的线程会获得更多的时间片，但 cpu 闲时，优先级几乎没作用

```java
 // 设置线程优先级
 t1.setPriority(int value);
```

```java
    /** 最小优先级 1
     * The minimum priority that a thread can have.
     */
    public final static int MIN_PRIORITY = 1;

   /** 默认优先级 5
     * The default priority that is assigned to a thread.
     */
    public final static int NORM_PRIORITY = 5;

    /** 最大优先级 10
     * The maximum priority that a thread can have.
     */
    public final static int MAX_PRIORITY = 10;
```



#### （5）join 方法

> 作用： 等待线程运行结束



- **同步等待多个结果** join()

```java
static int r1 = 0;
static int r2 = 0;
public static void main(String[] args) throws InterruptedException {
    test2();
}
private static void test2() throws InterruptedException {
    Thread t1 = new Thread(() -> {
        sleep(1);
        r1 = 10;
    });
    Thread t2 = new Thread(() -> {
        sleep(2);
        r2 = 20;
    });
    long start = System.currentTimeMillis();
    t1.start();
    t2.start();
    // 等待两个线程执行结束
    t1.join();
    t2.join();
    long end = System.currentTimeMillis();
    log.debug("r1: {} r2: {} cost: {}", r1, r2, end - start);
}
```

> 分析：
>
> - 执行的时间大致等于其中线程执行的最长时间，也就是t2

![image-20231004200005920](https://minio.opentoolbox.cn/md-images/md/JUC%20%E5%9F%BA%E6%9C%AC%E5%8E%9F%E7%90%86/2025_12_14_052595.png)

- 有时效的join(long time)

> 说明：等待线程运行结束,最多等待 n  毫秒
>
> - 如果线程的运行时间小于等待时间，则执行时间为线程的执行时间

```java
public static void test3() throws InterruptedException {
    Thread t1 = new Thread(() -> {
        try {
            Thread.sleep(20);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
        r1 = 10;
    });
    long start = System.currentTimeMillis();
    t1.start();
    // 线程执行结束会导致 join 结束
    t1.join(1500);
    long end = System.currentTimeMillis();
    log.debug("r1: {} r2: {} cost: {}", r1, r2, end - start);
}
```

#### （6）interrupt 方法

> **中断 正常运行RUNNABLE状态的线程**
>
> 如果线程在运行中，interrupt()只是会`设置线程的中断标志位`，没有任何其它作用。线程应该在运行过程中合适的位置检查中断标志位。可以通过判断中断标记进行一些操作
>
> ```java
> private static void test2() throws InterruptedException {
>     Thread t2 = new Thread(()->{
>         while(true) {
>             Thread current = Thread.currentThread(); 
>             boolean interrupted = current.isInterrupted(); 
>             // 判断是否被打断，然后进行操作
>             if(interrupted) {
>                 log.debug(" 打断状态: {}", interrupted); break;
>             }         
>         }
>     }, "t2");
>     t2.start();
>     sleep(0.5);
>     t2.interrupt(); 
> }
> ```
>
> 



> **中断 WAITING/TIMED_WAITING状态的线程**
>
> 执行 sleep   会使线程进入TIMED_WAITING状态
>
> 执行 join, wait 会使线程进入WAITING状态
>
> 说明：
>
> - 在这些状态时，对线程对象调用interrupt()会使得该线程抛出InterruptedException，需要注意的是，抛出异常后，*中断标志位会被清空*(线程的中断标志位会由true重置为false，因为线程为了处理异常已经重新处于就绪状态。)，而不是被设置。
>
>   ```java
>   Thread t = new Thread (){
>       @Override
>       public void run() {
>           try {
>               Thread.sleep(1000);
>           } catch (InterruptedException e) {
>               //exception被捕获，但是为输出为false 因为标志位会被清空
>               System.out.println(isInterrupted());
>           }
>       }        
>   };
>   t.start();
>   try {
>       Thread.sleep(100);
>   } catch (InterruptedException e) {
>   }
>   t.interrupt();//置为true
>   ```
>
>   
>
> - InterruptedException是一个受检异常，线程必须进行处理。
>
>   - 第一种处理方式：抛出异常
>   - 第二种处理方式：有些情况，不能向上传递异常，比如Thread的run方法，它的声明是固定的，不能抛出任何受检异常，这时，应该捕获异常，进行合适的清理操作，清理后，一般应该调用Thread的interrupt方法设置中断标志位，使得其他代码有办法知道它发生了中断
>
>   ```java
>   public class InterruptWaitingDemo extends Thread {
>       @Override
>       public void run() {
>           while (!Thread.currentThread().isInterrupted()) {
>               try {
>                   // 模拟任务代码
>                   Thread.sleep(2000);
>               } catch (InterruptedException e) {
>                   // ... 清理操作
>                   System.out.println(isInterrupted());//false
>                   // 重设中断标志位为true
>                   Thread.currentThread().interrupt();
>               }
>           }
>           System.out.println(isInterrupted());//true
>       }
>                   
>       public static void main(String[] args) {
>           InterruptWaitingDemo thread = new InterruptWaitingDemo();
>           thread.start();
>           try {
>               Thread.sleep(100);
>           } catch (InterruptedException e) {
>           }
>           thread.interrupt();
>       }
>   }
>   ```





> **中断 BLOCKED状态的线程**
>
> 如果线程在等待锁，对线程对象调用interrupt()只是会`设置线程的中断标志位`，线程依然会处于BLOCKED状态，也就是说，interrupt()并不能使一个在等待锁的线程真正”中断”。
>
> 



> **中断 NEW/TERMINATE状态线程**
>
> 如果线程尚未启动(NEW)，或者已经结束(TERMINATED)，则调用interrupt()对它没有任何效果，中断标志位也不会被设置。



### 3. 线程状态

#### （1） 主线程与守护线程

默认情况下，Java 进程需要等待所有线程都运行结束，才会结束。有一种特殊的线程叫做守护线程，只要其它非守护线程运行结束了，即使守护线程的代码没有执行完，也会强制结束。

```java
log.debug("开始运行..."); Thread t1 = new Thread(() -> {
    log.debug("开始运行...");
    sleep(2);
    log.debug("运行结束...");
}, "daemon");
// 设置该线程为守护线程 
t1.setDaemon(true); 
t1.start();

sleep(1);
log.debug("运行结束...");
```

输出

```shell
08:26:38.123 [main] c.TestDaemon - 开始运行... 
08:26:38.213 [daemon] c.TestDaemon - 开始运行... 
08:26:39.215 [main] c.TestDaemon - 运行结束...
```

> 注意：
>
> - 垃圾回收器线程就是一种守护线程
> - Tomcat 中的 Acceptor 和 Poller 线程都是守护线程，所以 Tomcat 接收到 shutdown 命令后，不会等待它们处理完当前请求



#### （2）五种状态

这是从 **操作系统** 层面来描述的

- 【初始状态】仅是在语言层面创建了线程对象，还未与操作系统线程关联
- 【可运行状态】（就绪状态）指该线程已经被创建（与操作系统线程关联），可以由 CPU 调度执行
- 【运行状态】指获取了 CPU 时间片运行中的状态
  - 当 CPU 时间片用完，会从【运行状态】转换至【可运行状态】，会导致线程的上下文切换
- 【阻塞状态】
  - 如果调用了阻塞 API，如 BIO 读写文件，这时该线程实际不会用到 CPU，会导致线程上下文切换，【阻塞状态】
  - 等 BIO 操作完毕，会由操作系统唤醒阻塞的线程，转换至【可运行状态】
  - 与【可运行状态】的区别是，对【阻塞状态】的线程来说只要它们一直不唤醒，调度器就一直不会考虑调度它们
- 【终止状态】表示线程已经执行完毕，生命周期已经结束，不会再转换为其它状态



#### （3）六种状态

这是从 **Java API** 层面来描述的

根据 Thread.State 枚举，分为六种状态

- `NEW` 线程刚被创建，但是还没有调用 start()方法
- `RUNNABLE` 当调用了 start() 方法之后，注意，Java API 层面的` RUNNABLE` 状态涵盖了 **操作系统** 层面的 【可运行状态】、【运行状态】和【阻塞状态】（由于 BIO 导致的线程阻塞，在 Java 里无法区分，仍然认为 是可运行）
- `BLOCKED` ， `WAITING` ， `TIMED_WAITING` 都是 **Java API** 层面对【阻塞状态】的细分，后面会在状态转换一节 详述
- `TERMINATED` 当线程代码运行结束

以下是状态之间的相互转换

![image-20231003221623680](https://minio.opentoolbox.cn/md-images/md/JUC%20%E5%9F%BA%E6%9C%AC%E5%8E%9F%E7%90%86/2025_12_14_f637a0.png)





## 四、共享模型之管程

### 1. 共享问题

#### （1）临界区 Critical Section

- 一个程序运行多个线程本身是没有问题的
- 问题出在多个线程访问**共享资源**
  - 多个线程读**共享资源**其实也没有问题
  - 在多个线程对**共享资源**读写操作时发生指令交错，就会出现问题
- 一段代码块内如果存在对**共享资源**的多线程读写操作，称这段代码块为**临界区**

```java
static int counter = 0;

static void increment()
    // 临界区
{
    counter++;
}

static void decrement()
    // 临界区
{
    counter--;
}
```



#### （2） 竞态条件 Race Condition

多个线程在临界区内执行，由于代码的**执行序列不同**而导致结果无法预测，称之为发生了**竞态条件**

#### （3）基本解决方案

为了避免临界区的竞态条件发生，有多种手段可以达到目的。

- 阻塞式的解决方案：synchronized，Lock
- 非阻塞式的解决方案：原子变量

> 虽然 java 中互斥和同步都可以采用 synchronized 关键字来完成，但它们还是有区别的：
>
> - 互斥是保证临界区的竞态条件发生，同一时刻只能有一个线程执行临界区代码
> - 同步是由于线程执行的先后、顺序不同、需要一个线程等待其它线程运行到某个点



### 2. synchronized使用

#### （1）使用语法

方式一：锁代码块

```java
synchronized(对象) // 线程1， 线程2(blocked)
{
    临界区
}
```

方式二：锁普通方法

```java
public synchronized void method()
{
   // todo
}

// 相当与
public void method()
{
   synchronized(this) {
      // todo
   }
}
```

方式三：锁静态方法

```java
public synchronized static void method()
{
   // todo
}

// 相当与
public static void method()
{
   synchronized(this.getClass()) {
      // todo
   }
}
```



#### （2）测试

实例，计算counter

```java
// 静态变量公共资源
static int counter = 0;
static final Object room = new Object();

public static void main(String[] args) throws InterruptedException { 
    Thread t1 = new Thread(() -> {
        for (int i = 0; i < 5000; i++) { synchronized (room) {
            counter++;
        }
                                       }
    }, "t1");

    Thread t2 = new Thread(() -> {
        for (int i = 0; i < 5000; i++) { 
            synchronized (room) {
                counter--;
            }
        }
    }, "t2");

    t1.start();
    t2.start();
    t1.join();
    t2.join(); 
    log.debug("{}",counter);
}
```

> 思考
>
> - 如果把 synchronized(obj) 放在 for 循环的外面，如何理解？-- 原子性
> - 如果 t1 synchronized(obj1) 而 t2  会怎样运作？-- 锁对象
> - 如果 t1 synchronized(obj1) 而 t2  会怎样运作？-- 锁对象



### 3. 变量的安全分析

#### （1）成员变量和静态变量

- 如果它们没有共享，则线程安全
- 如果它们被共享了，根据它们的状态是否能够改变，又分两种情况
  - 如果只有读操作，则线程安全
  - 如果有读写操作，则这段代码是临界区，需要考虑线程安全

#### （2）局部变量

- 局部变量是线程安全的
- 但局部变量引用的对象则不一定
  - 如果该对象没有逃离方法的作用访问，它是线程安全的
  - 如果该对象逃离方法的作用范围，需要考虑线程安全

#### （3）常见的线程安全类

> String 
>
> Integer 
>
> StringBuffer 
>
> Random
>
> Vector 
>
> Hashtable
>
> java.util.concurrent 包下的类

- 它们的每个方法是原子的
- 但是可能方法组合会不安全

```java
Hashtable table = new Hashtable();
// 线程1，线程2 会出现不安全的情况
if( table.get("key") == null) { 
    table.put("key", value);
}
```



### 4.  wait & notify 使用

**使用方法**

>  obj.wait() : 让进入 object 监视器的线程到 waitSet 等待
>
> obj.notify(): 在 object 上正在 waitSet 等待的线程中挑一个唤醒
>
> obj.notifyAll(): 让 object 上正在 waitSet 等待的线程全部唤醒



**sleep(long n) 和 wait(long n) 的区别**

1) sleep 是 Thread 方法，而 wait 是 Object 的方法
2) sleep 不需要强制和 synchronized 配合使用，但 wait 需要和 synchronized 一起用 
3) sleep 在睡眠的同时，不会释放对象锁的，但 wait 在等待的时候会释放对象锁 
4) 它们状态 TIMED_WAITING



示例

```java
new Thread(() -> { 
    synchronized (room) {
        log.debug("有烟没？[{}]", hasCigarette);
        if (!hasCigarette) { 
            log.debug("没烟，先歇会！"); 
            try {
                room.wait();
            } catch (InterruptedException e) { 
                e.printStackTrace();
            }
        }
        log.debug("有烟没？[{}]", hasCigarette); 
        if (hasCigarette) {
            log.debug("可以开始干活了");
        } else {
            log.debug("没干成活...");
        }
    }
}, "小南").start();

new Thread(() -> { 
    synchronized (room) {
        Thread thread = Thread.currentThread(); 
        log.debug("外卖送到没？[{}]", hasTakeout); 
        if (!hasTakeout) {
            log.debug("没外卖，先歇会！"); try {
                room.wait();
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        }
        log.debug("外卖送到没？[{}]", hasTakeout); 
        if (hasTakeout) {
            log.debug("可以开始干活了");
        } else {
            log.debug("没干成活...");
        }
    }
}, "小女").start();

sleep(1);
new Thread(() -> { 
    synchronized (room) {
        hasTakeout = true; log.debug("外卖到了噢！");
        room.notify();
    }
}, "送外卖的").start();

```



### 5. Park & Unpark 使用

#### （1）基本使用

- 基本语法：它们是 LockSupport 类中的方法

```java
// 暂停当前线程
LockSupport.park();

// 恢复某个线程的运行
LockSupport.unpark(暂停线程对象)
```



- 使用实例

先 park 再 unpark

```java
Thread t1 = new Thread(() -> { 
    log.debug("start...");
    sleep(1); 
    log.debug("park..."); 
    LockSupport.park(); 
    log.debug("resume...");
},"t1");
t1.start();

sleep(2); 
log.debug("unpark..."); 
LockSupport.unpark(t1);
```

结果

```
18:42:52.585 c.TestParkUnpark [t1] - start... 
18:42:53.589 c.TestParkUnpark [t1] - park... 
18:42:54.583 c.TestParkUnpark [main] - unpark... 
18:42:54.583 c.TestParkUnpark [t1] - resume...
```



先 unpark 再 park

```java
Thread t1 = new Thread(() -> { 
    log.debug("start..."); 
    sleep(2); 
    log.debug("park..."); 
    LockSupport.park(); 
    log.debug("resume...");
}, "t1");
t1.start();

sleep(1); 
log.debug("unpark..."); 
LockSupport.unpark(t1);
```

结果：仍然能唤醒线程

```
18:43:50.765 c.TestParkUnpark [t1] - start... 
18:43:51.764 c.TestParkUnpark [main] - unpark... 
18:43:52.769 c.TestParkUnpark [t1] - park...
18:43:52.769 c.TestParkUnpark [t1] - resume...
```



#### （2）特点

与 Object 的 wait & notify 相比

- wait，notify 和 notifyAll 必须配合 Object Monitor 一起使用，而 park，unpark 不必
- park & unpark 是以线程为单位来【阻塞】和【唤醒】线程，而 notify 只能随机唤醒一个等待线程，notifyAll是唤醒所有等待线程，就不那么【精确】

- park & unpark 可以先 unpark，而 wait & notify 不能先 notify



### 6. 线程锁状态

#### （1）死锁

> 产生条件：
>
> -  **互斥条件**：一个资源每次只能被一个进程使用，即在一段时间内某资源仅为一个进程所占有。此时若有其他进程请求该资源，则请求进程只能等待。
> - **请求与保持条件**：进程已经保持了至少一个资源，但又提出了新的资源请求时，该资源已被其他进程占有，此时请求进程被阻塞，但对自己已获得的资源保持不放。
> - **请求与保持条件**：进程已经保持了至少一个资源，但又提出了新的资源请求时，该资源已被其他进程占有，此时请求进程被阻塞，但对自己已获得的资源保持不放。
> - **循环等待条件**: 若干进程间形成首尾相接循环等待资源的关系。、

死锁示例

```java
Object A = new Object(); 
Object B = new Object(); 
Thread t1 = new Thread(() -> {
    synchronized (A) { 
        log.debug("lock A"); 
        sleep(1); synchronized (B) {
            log.debug("lock B"); 
            log.debug("操作...");
        }
    }
}, "t1");

Thread t2 = new Thread(() -> { 
    synchronized (B) {
        log.debug("lock B"); 
        sleep(0.5); 
        synchronized (A) {
            log.debulog.debug("操作...");
        }
    }
}, "t2");

t1.start();
t2.start();
```



#### （2）定位死锁

> 检测死锁可以使用 jconsole工具，或者使用 jps 定位进程 id，再用 jstack 定位死锁：

```
cmd > jps
Picked up JAVA_TOOL_OPTIONS: -Dfile.encoding=UTF-8 12320 Jps
22816 KotlinCompileDaemon
33200 TestDeadLock	// JVM 进程
11508 Main
28468 Launcher
```

输出

```shell
Found one Java-level deadlock:
=============================
"Thread-1":
waiting to lock monitor 0x000000000361d378 (object 0x000000076b5bf1c0, a java.lang.Object), which is held by "Thread-0"
"Thread-0":
waiting to lock monitor 0x000000000361e768 (object 0x000000076b5bf1d0, a java.lang.Object), which is held by "Thread-1"

Java stack information for the threads listed above:
===================================================
"Thread-1":
at thread.TestDeadLock.lambda$main$1(TestDeadLock.java:28)
-	waiting to lock <0x000000076b5bf1c0> (a java.lang.Object)
-	locked <0x000000076b5bf1d0> (a java.lang.Object)
at thread.TestDeadLock$$Lambda$2/883049899.run(Unknown Source) at java.lang.Thread.run(Thread.java:745)
"Thread-0":
at thread.TestDeadLock.lambda$main$0(TestDeadLock.java:15)
-	waiting to lock <0x000000076b5bf1d0> (a java.lang.Object)
-	locked <0x000000076b5bf1c0> (a java.lang.Object)
at thread.TestDeadLock$$Lambda$1/495053715.run(Unknown Source) at java.lang.Thread.run(Thread.java:745)

```



#### （4）活锁

> 活锁出现在两个线程互相改变对方的结束条件，最后谁也无法结束

```java
public class TestLiveLock {

    static volatile int count = 10;
    static final Object lock = new Object();

    public static void main(String[] args) {
        new Thread(() -> {
            // 期望减到 0 退出循环
            while (count > 0) { 
                sleep(0.2);
                count--;
                log.debug("count: {}", count);
            }
        }, "t1").start(); 
        
        new Thread(() -> {
            // 期望超过 20 退出循环
            while (count < 20) { 
                sleep(0.2); count++;

                log.debug("count: {}", count);
            }
        }, "t2").start();
    }
}
```



### 7.  ReentrantLock 使用

相对于 synchronized 它具备如下特点

- 可中断
- 可以设置超时时间
- 可以设置为公平锁
- 支持多个条件变量

基本语法

```java
ReetrantLock reentrantLock = new ReetrantLock();

// 获取锁
reentrantLock.lock(); try {
// 临界区
} finally {
// 释放锁
reentrantLock.unlock();
}
```



#### 1. 可重入

可重入是指同一个线程如果首次获得了这把锁，那么因为它是这把锁的拥有者，因此有权利再次获取这把锁如果是不可重入锁，那么第二次获得锁时，自己也会被锁挡住

```java

static ReentrantLock lock = new ReentrantLock();

public static void main(String[] args) { 
    method1();
}

public static void method1() { 
    lock.lock();
    try {
        log.debug("execute method1"); method2();
    } finally {
        lock.unlock();
    }
}

public static void method2() { 
    lock.lock();
    try {
        log.debug("execute method2"); method3();
    } finally {
        lock.unlock();
    }
}

public static void method3() { 
    lock.lock();
    try {
        log.debug("execute method3");
    } finally {
        lock.unlock();
    }
}
```

输出

```
17:59:11.862 [main] c.TestReentrant - execute method1 
17:59:11.865 [main] c.TestReentrant - execute method2 
17:59:11.865 [main] c.TestReentrant - execute method3
```



#### 2.  可中断

```java
ReentrantLock lock = new ReentrantLock();

Thread t1 = new Thread(() -> {
    log.debug("启动...");
    try {
        lock.lockInterruptibly();
    } catch (InterruptedException e) {
        e.printStackTrace(); 
        log.debug("等锁的过程中被打断"); 
        return;
    }
    try {
        log.debug("获得了锁");
    } finally {
        lock.unlock();
    }
}, "t1");



lock.lock(); 
log.debug("获得了锁");
t1.start();
try {
    sleep(1); 
    t1.interrupt(); 
    log.debug("执行打断");
} finally {
    // 锁释放
    lock.unlock();
}
```

输出

```
18:02:40.520 [main] c.TestInterrupt - 获得了锁
18:02:40.524 [t1] c.TestInterrupt - 启动... 18:02:41.530 [main] c.TestInterrupt - 执行打断
java.lang.InterruptedException at
java.util.concurrent.locks.AbstractQueuedSynchronizer.doAcquireInterruptibly(AbstractQueuedSynchr  onizer.java:898)
at java.util.concurrent.locks.AbstractQueuedSynchronizer.acquireInterruptibly(AbstractQueuedSynchron  izer.java:1222)
at java.util.concurrent.locks.ReentrantLock.lockInterruptibly(ReentrantLock.java:335) at cn.itcast.n4.reentrant.TestInterrupt.lambda$main$0(TestInterrupt.java:17)
at java.lang.Thread.run(Thread.java:748) 18:02:41.532 [t1] c.TestInterrupt - 等锁的过程中被打断

```





#### 3. 锁超时

```java
ReentrantLock lock = new ReentrantLock(); 
Thread t1 = new Thread(() -> {
    log.debug("启动...");
    // 可以设置时间
    // !lock.tryLock(1, TimeUnit.SECONDS)
    if (!lock.tryLock()) {
        log.debug("获取立刻失败，返回"); 
        return;
    }
    try {
        log.debug("获得了锁");
    } finally {
        lock.unlock();
    }
}, "t1");
lock.lock(); 
log.debug("获得了锁");
t1.start(); try {
    sleep(2);
} finally {
    lock.unlock();
}
```



#### 4. 条件变量

使用要点：

- await 前需要获得锁

- await 执行后，会释放锁，进入 conditionObject 等待 

- await 的线程被唤醒（或打断、或超时)取重新竞争 lock 锁

- 竞争 lock 锁成功后，从 await 后继续执行

```java
static ReentrantLock lock = new ReentrantLock();
static Condition waitCigaretteQueue = lock.newCondition(); 
static Condition waitbreakfastQueue = lock.newCondition(); 
static volatile boolean hasCigrette = false;
static volatile boolean hasBreakfast = false;

public static void main(String[] args) {
    new Thread(() -> {
        try {
            lock.lock();

            while (!hasCigrette) {
                try {
                    waitCigaretteQueue.await();
                } catch (InterruptedException e) { 
                    e.printStackTrace();
                }
            }
            log.debug("等到了它的烟");
        } finally {
            lock.unlock();
        }
    }).start();

    new Thread(() -> { 
        try {
            lock.lock();
            while (!hasBreakfast) { 
                try {
                    waitbreakfastQueue.await();
                } catch (InterruptedException e) { 
                    e.printStackTrace();
                }
            }
            log.debug("等到了它的早餐");
        } finally {
            lock.unlock();
        }
    }).start();

    sleep(1); 
    sendBreakfast(); 
    sleep(1); 
    sendCigarette();
}

private static void sendCigarette() { 
    lock.lock();
    try {
        log.debug("送烟来了"); hasCigrette = true; 
        waitCigaretteQueue.signal();
    } finally {
        lock.unlock();
    }
}

private static void sendBreakfast() { 
    lock.lock();
    try {
        log.debug("送早餐来了"); hasBreakfast = true; 
        waitbreakfastQueue.signal();
    } finally {

        lock.unlock();
    }
}
```

