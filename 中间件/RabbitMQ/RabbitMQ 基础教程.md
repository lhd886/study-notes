# RabbitMQ 基础教程

## 一、基本概念

### 1. 相关概念

> ⚫ **Broker**：接收和分发消息的应用，RabbitMQ Server就是 Message Broke
>
> **⚫ Virtual host(虚拟用户)**：出于多租户和安全因素设计的，把 AMQP 的基本组件划分到一个虚拟的分组中，类似于网 络中的 namespace 概念。当多个不同的用户使用同一个 RabbitMQ server 提供的服务时，可以划分出多 个vhost，每个用户在自己的 vhost 创建 exchange／queue 等
>
> ⚫ **Connection(连接)**：publisher／consumer 和 broker 之间的 TCP 连接
>
> ⚫ **Channel(通道)**：如果每一次访问 RabbitMQ 都建立一个 Connection，在消息量大的时候建立 TCP Connection 的开销将是巨大的，效率也较低。Channel 是在 connection 内部建立的逻辑连接，如果应用程序支持多线 程，通常每个thread创建单独的 channel 进行通讯，AMQP method 包含了channel id 帮助客户端和 message broker 识别 channel，所以 channel 之间是完全隔离的。Channel 作为轻量级的 Connection  极大减少了操作系统建立 TCP connection 的开
>
> ⚫ **Exchange(交换机)**：message 到达 broker 的第一站，根据分发规则，匹配查询表中的 routing key，分发消息到 queue 中去。常用的类型有：direct (point-to-point), topic (publish-subscribe) and fanout (multicast)
>
> ⚫ **Queue(队列)**：消息最终被送到这里等待 consumer 取走 
>
> ⚫ **Binding(虚拟连接)**：exchange 和 queue 之间的虚拟连接，binding 中可以包含 routing key。Binding 信息被保存 到 exchange 中的查询表中，用于 message 的分发依据

- RabbitMQ的框架结构

![image-20230408162454322](https://minio.opentoolbox.cn/md-images/md/RabbitMQ%20%E5%9F%BA%E7%A1%80%E6%95%99%E7%A8%8B/2026_05_05_91mcwf.png)

### 2. 建立连接，创建工具类

> 创建一个简单的工具类

```java
public class RabbitMQUtils {
    // IP 默认值 localhost
    private static final String host = "192.168.83.115";
    // 端口 默认值 5672
    private static final int port = 5672;
    // 虚拟机 默认值 /
    private static final String virtualHost = "/test";
    //用户名 默认 guest
    private static final String userName = "lhd";
    //密码 默认值 guest
    private static final String password = "123456";
    // rabbitmq的连接工厂
    private static final ConnectionFactory  factory;
    // rabbitmq连接
    private static  Connection connection = null;

    static {
        // 1.创建连接工厂
        factory = new ConnectionFactory();
        // 2. 设置参数
        factory.setHost(host);  //ip  默认值 localhost
        factory.setPort(port);  //端口  默认值 5672
        factory.setVirtualHost(virtualHost);    //虚拟机 默认值/
        factory.setUsername(userName);  //用户名 默认 guest
        factory.setPassword(password);  //密码 默认值 guest
    }

    /**
     * 创建连接 Connection
     * @return
     */
    public static Connection getConnection(){
        try {
            if(connection==null)
                connection = factory.newConnection();
            return connection;
        } catch (IOException | TimeoutException e) {
            e.printStackTrace();
        }
        return null;
    }

    /**
     * 获得Channel
     * @return
     */
    public static Channel getChannel(){
        try {
            return Objects.requireNonNull(getConnection()).createChannel();
        } catch (IOException e) {
            e.printStackTrace();
        }
        return null;
    }

    /**
     * 关闭资源
     * @param channel
     */
    public static void closeResources(Channel channel){
        if(channel!=null) {
            try {
                channel.close();
            } catch (IOException | TimeoutException e) {
                e.printStackTrace();
            }
        }
        if(connection!=null) {
            try {
                connection.close();
            } catch (IOException e) {
                e.printStackTrace();
            }
        }
    }
}
```

### 3. 相关函数的介绍

#### （1）queueDeclare（创建队列）

>  queueDeclare(String **queue**, boolean **durable**, boolean **exclusive**, boolean **autoDelete**, Map<String, Object> **arguments**)
>     参数：
>
> **queue**：队列名称
>
> **durable**: 是否持久化，当mq重启之后，还在
>
> **exclusive**：
>
> * 是否独占。只能有一个消费者监听这队列
> * 当Connection关闭时，是否删除队列
>
> **autoDelete**: 是否自动删除。当没有Consumer时，自动删除掉
>
> **arguments**：参数。



#### （2）basicPublish（发送消息）

> basicPublish(String **exchange**, String **routingKey**, BasicProperties **props**, byte[] **body**)
> 参数：
> 	**exchange**：交换机名称。简单模式下交换机会使用默认的 ""
> 	**routingKey**：路由名称
> 	**props**：配置信息
> 	**body**：发送消息数据



#### （3）exchangeDeclare(创建交换机)

> exchangeDeclare(String **exchange**, BuiltinExchangeType **type**, boolean **durable**, boolean **autoDelete**, boolean **internal**, Map<String, Object> **arguments**)
>
> 参数：
> **exchange**:交换机名称
>
> **type**:交换机类型
> 	DIRECT("direct"),：定向
> 	FANOUT("fanout"),：扇形（广播），发送消息到每一个与之绑定队列。
>     TOPIC("topic"),通配符的方式
>     HEADERS("headers");参数匹配
>
> **durable**: 是否持久化
>
> **autoDelete**: 自动删除
>
> **internal**：内部使用。 一般false
>
> **arguments**：参数



#### （4）queueBind(绑定队列和交换机)

> queueBind(String **queue**, String **exchange**, String **routingKey**)
> 	参数：
> 	**queue**：队列名称
> 	**exchange**：交换机名称
> 	**routingKey**：路由键，绑定规则
> 		如果交换机的类型为fanout ，routingKey设置为""



#### （5）basicConsume(接收消息)

> basicConsume(String **queue**, boolean **autoAck**, Consumer **callback**)
> 	参数：
> 	**queue**：队列名称
> 	**autoAck**：是否自动确认
> 	**callback**：回调对象

```java
// 创建回调对象
Consumer consumer = new DefaultConsumer(channel){
            /*
                回调方法，当收到消息后，会自动执行该方法

                1. consumerTag：标识
                2. envelope：获取一些信息，交换机，路由key...
                3. properties:配置信息
                4. body：数据

             */
            @Override
            public void handleDelivery(String consumerTag, Envelope envelope, AMQP.BasicProperties properties, byte[] body) throws IOException {
                System.out.println("consumerTag："+consumerTag);
                System.out.println("Exchange："+envelope.getExchange());
                System.out.println("RoutingKey："+envelope.getRoutingKey());
                System.out.println("properties："+properties);
                System.out.println("body："+new String(body));
            }
        };

channel.basicConsume("hello_world",true,consumer);
```



## 二、工作模式

> RabbitMQ 提供了 6 种工作模式：**简单模式**、**work queues**、**Publish/Subscribe 发布与订阅模式**、**Routing 路由模式**、**Topics 主题模式**、**RPC 远程调用模式**

创建RabbitMQUtils工具类

### 1. Simple模式

![image-20230408155237528](https://minio.opentoolbox.cn/md-images/md/RabbitMQ%20%E5%9F%BA%E7%A1%80%E6%95%99%E7%A8%8B/2026_05_05_cvngmj.png)

> P：生产者，也就是要发送消息的程序
>
> C：消费者：消息的接收者，会一直等待消息到来

- 生产者

```java
    /**
     * 简单模式的生产者
     * @throws IOException
     */    
public static void  producer_simple() throws IOException {
        // 1. 创建通道
        Channel channel = RabbitMQUtils.getChannel();
        // 2. 创建队列 不存在就创建，存在跳过
        assert channel != null;
        channel.queueDeclare("hello_world",true,false,false,null);

        String body = "hello rabbitmq~~~";
        // 3. 发送消息 默认交换机=”“，队列名，配置信息，数据
        channel.basicPublish("","hello_world",null,body.getBytes());

        // 4. 释放资源
        RabbitMQUtils.closeResources(channel);
    }
```

- 消费者

```java
    /**
     * 简单模式消费者
     * @throws IOException
     */
    public static void consumer_simple() throws IOException {
        // 1.创建通道
        Channel channel = RabbitMQUtils.getChannel();
        // 2. 创建队列Queue
        //如果没有一个名字叫hello_world的队列，则会创建该队列，如果有则不会创建
        channel.queueDeclare("hello_world",true,false,false,null);

        // 3.接收消息
        Consumer consumer = new DefaultConsumer(channel){
            /*
                回调方法，当收到消息后，会自动执行该方法

                1. consumerTag：标识
                2. envelope：获取一些信息，交换机，路由key...
                3. properties:配置信息
                4. body：数据

             */
            @Override
            public void handleDelivery(String consumerTag, Envelope envelope, AMQP.BasicProperties properties, byte[] body) throws IOException {
                System.out.println("consumerTag："+consumerTag);
                System.out.println("Exchange："+envelope.getExchange());
                System.out.println("RoutingKey："+envelope.getRoutingKey());
                System.out.println("properties："+properties);
                System.out.println("body："+new String(body));
            }
        };
        channel.basicConsume("hello_world",true,consumer);
    }
```



### 2. WorkQueues模式

![image-20230409130714045](https://minio.opentoolbox.cn/md-images/md/RabbitMQ%20%E5%9F%BA%E7%A1%80%E6%95%99%E7%A8%8B/2026_05_05_upg7yz.png)

> 总体的逻辑和简单模式区别不大，就是多了消费者（轮流消费）

- 生产者

```java
    /**
     * WorkQueues模式的生产者
     * @throws IOException
     */
    public static void producer_WorkQueues() throws IOException {
        // 1. 创建通道
        Channel channel = RabbitMQUtils.getChannel();

        //2. 创建队列Queue
        //如果没有一个名字叫hello_world的队列，则会创建该队列，如果有则不会创建
        channel.queueDeclare("work_queues",true,false,false,null);

        for (int i = 1; i <= 10; i++) {
            String body = i+"hello rabbitmq~~~";

            //3. 发送消息
            channel.basicPublish("","work_queues",null,body.getBytes());
        }
        // 4. 释放资源
        RabbitMQUtils.closeResources(channel);
    }
```

- 消费者1

```java
    /**
     * WorkQueues模式的消费者1
     * @throws IOException
     */
    public static void consumer_WorkQueues1() throws IOException {
        // 1.创建通道
        Channel channel = RabbitMQUtils.getChannel();
        // 2. 创建队列Queue
        //如果没有一个名字叫hello_world的队列，则会创建该队列，如果有则不会创建
        channel.queueDeclare("work_queues",true,false,false,null);

        // 3.接收消息
        Consumer consumer = new DefaultConsumer(channel){
            /*
                回调方法，当收到消息后，会自动执行该方法

                1. consumerTag：标识
                2. envelope：获取一些信息，交换机，路由key...
                3. properties:配置信息
                4. body：数据

             */
            @Override
            public void handleDelivery(String consumerTag, Envelope envelope,
                                       AMQP.BasicProperties properties, byte[] body) throws IOException {
                System.out.println("body："+new String(body));
            }
        };
        channel.basicConsume("work_queues",true,consumer);
    }
```



- 消费者2

```java
    /**
     * WorkQueues模式的消费者2
     * @throws IOException
     */
    public static void consumer_WorkQueues2() throws IOException {
        // 1.创建通道
        Channel channel = RabbitMQUtils.getChannel();
        // 2. 创建队列Queue
        //如果没有一个名字叫hello_world的队列，则会创建该队列，如果有则不会创建
        channel.queueDeclare("work_queues",true,false,false,null);

        // 3.接收消息
        Consumer consumer = new DefaultConsumer(channel){
            /*
                回调方法，当收到消息后，会自动执行该方法

                1. consumerTag：标识
                2. envelope：获取一些信息，交换机，路由key...
                3. properties:配置信息
                4. body：数据

             */
            @Override
            public void handleDelivery(String consumerTag, Envelope envelope,
                                       AMQP.BasicProperties properties, byte[] body) throws IOException {
                System.out.println("body："+new String(body));
            }
        };
        channel.basicConsume("work_queues",true,consumer);
    }
```



### 3. PubSub订阅模式(fanout)

![image-20230409132409390](https://minio.opentoolbox.cn/md-images/md/RabbitMQ%20%E5%9F%BA%E7%A1%80%E6%95%99%E7%A8%8B/2026_05_05_h4ebk2.png)

> ⚫ **P 生产者**：也就是要发送消息的程序，但是不再发送到队列中，而是发给X（交换机）
>
> ⚫ **C 消费者**：消息的接收者，会一直等待消息到来
>
> ⚫ **Queue 消息队列**：接收消息、缓存消息
>
> ⚫ **Exchange 交换机（X）**: 一方面，接收生产者发送的消息。另一方面，知道如何处理消息，例如递交给某个特别队列、 递交给所有队列、或是将消息丢弃。到底如何操作，取决于Exchange的类型。Exchange有常见以下3种类型：
>
> ​		➢ Fanout：广播，将消息交给所有绑定到交换机的队列 
>
> ​		➢ Direct：定向，把消息交给符合指定routing key 的队列 
>
> ​		➢ Topic：通配符，把消息交给符合routing pattern（路由模式） 的队列

> **Exchange（交换机）**只负责转发消息，不具备存储消息的能力，因此如果没有任何队列与 Exchange 绑定，或者没有符合 路由规则的队列，那么消息会丢失！

- 生产者

```java
    /**
     * Pubsub模式的生产者
     * @throws IOException
     */
    public static void producer_PubSub() throws IOException {
        // 1. 创建通道
        Channel channel = RabbitMQUtils.getChannel();

        String exchangeName = "test_fanout";
        //2. 创建交换机
        channel.exchangeDeclare(exchangeName, BuiltinExchangeType.FANOUT,true,false,false,null);
        //3. 创建队列
        String queue1Name = "test_fanout_queue1";
        String queue2Name = "test_fanout_queue2";
        channel.queueDeclare(queue1Name,true,false,false,null);
        channel.queueDeclare(queue2Name,true,false,false,null);

        // 4. 绑定队列与交换机
        channel.queueBind(queue1Name,exchangeName,"");
        channel.queueBind(queue2Name,exchangeName,"");

        String body = "日志信息：张三调用了findAll方法...日志级别：info...";
        // 5. 发送消息
        channel.basicPublish(exchangeName,"",null,body.getBytes());
        
        // 6. 释放资源
        RabbitMQUtils.closeResources(channel);
    }
```

- 消费者1

```java
    /**
     * pubsub模式的消费者1
     * @throws IOException
     */
    public static void consumer_PubSub1() throws IOException {
        // 1.创建通道
        Channel channel = RabbitMQUtils.getChannel();

        // 2.接收消息
        Consumer consumer = new DefaultConsumer(channel){
            /*
                回调方法，当收到消息后，会自动执行该方法

                1. consumerTag：标识
                2. envelope：获取一些信息，交换机，路由key...
                3. properties:配置信息
                4. body：数据

             */
            @Override
            public void handleDelivery(String consumerTag, Envelope envelope,
                                       AMQP.BasicProperties properties, byte[] body) throws IOException {
                System.out.println("body："+new String(body));
            }
        };
        String queue1Name = "test_fanout_queue1";
        channel.basicConsume(queue1Name,true,consumer);
    }
```



- 消费者2

```java
    /**
     *  pubsub模式的消费者2
     * @throws IOException
     */
    public static void consumer_PubSub2() throws IOException {
        // 1.创建通道
        Channel channel = RabbitMQUtils.getChannel();

        // 2.接收消息
        Consumer consumer = new DefaultConsumer(channel){
            /*
                回调方法，当收到消息后，会自动执行该方法

                1. consumerTag：标识
                2. envelope：获取一些信息，交换机，路由key...
                3. properties:配置信息
                4. body：数据

             */
            @Override
            public void handleDelivery(String consumerTag, Envelope envelope,
                                       AMQP.BasicProperties properties, byte[] body) throws IOException {
                System.out.println("body："+new String(body));
            }
        };
        String queue2Name = "test_fanout_queue2";
        channel.basicConsume(queue2Name,true,consumer);
    }
```



### 4. Routing模式(direct)

![image-20230409134835095](https://minio.opentoolbox.cn/md-images/md/RabbitMQ%20%E5%9F%BA%E7%A1%80%E6%95%99%E7%A8%8B/2026_05_05_w0zqnv.png)

> **模式说明**
>
> ⚫ 队列与交换机的绑定，不能是任意绑定了，而是要指定一个 RoutingKey（路由key） 
>
> ⚫ 消息的发送方在向 Exchange 发送消息时，也必须指定消息的 RoutingKey
>
> ⚫ Exchange 不再把消息交给每一个绑定的队列，而是根据消息的 Routing Key 进行判断，只有队列的 Routingkey 与消息的 Routing key 完全一致，才会接收到消息

> 图解
>
> ⚫ P：生产者，向 Exchange 发送消息，发送消息时，会指定一个routing key 
>
> ⚫ X：Exchange（交换机），接收生产者的消息，然后把消息递交给与 routing key 完全匹配的队列 
>
> ⚫ C1：消费者，其所在队列指定了需要 routing key 为 error 的消息 
>
> ⚫ C2：消费者，其所在队列指定了需要 routing key 为 info、error、warning 的消息

- 生产者

```java
    /**
     * Routing模式的生产者
     * @throws IOException
     */
    public static void producer_Routing() throws IOException {
        // 1. 创建通道
        Channel channel = RabbitMQUtils.getChannel();

        String exchangeName = "test_direct";
        //2. 创建交换机
        channel.exchangeDeclare(exchangeName, BuiltinExchangeType.DIRECT,true,false,false,null);
        //3. 创建队列
        String queue1Name = "test_direct_queue1";
        String queue2Name = "test_direct_queue2";
        channel.queueDeclare(queue1Name,true,false,false,null);
        channel.queueDeclare(queue2Name,true,false,false,null);

        // 4. 绑定队列与交换机

        //队列1绑定 error
        channel.queueBind(queue1Name,exchangeName,"error");
        //队列2绑定 info  error  warning
        channel.queueBind(queue2Name,exchangeName,"info");
        channel.queueBind(queue2Name,exchangeName,"error");
        channel.queueBind(queue2Name,exchangeName,"warning");

        String body = "日志信息：张三调用了delete方法...出错误了。。。日志级别：error...";
        // 5. 发送消息
        channel.basicPublish(exchangeName,"warning",null,body.getBytes());

        // 6. 释放资源
        RabbitMQUtils.closeResources(channel);
    }
```



- 消费者1

```java
    /**
     * Routing模式的消费者1
     * @throws IOException
     */
    public static void consumer_Routing1() throws IOException {
        // 1.创建通道
        Channel channel = RabbitMQUtils.getChannel();

        // 2.接收消息
        Consumer consumer = new DefaultConsumer(channel){
            /*
                回调方法，当收到消息后，会自动执行该方法

                1. consumerTag：标识
                2. envelope：获取一些信息，交换机，路由key...
                3. properties:配置信息
                4. body：数据

             */
            @Override
            public void handleDelivery(String consumerTag, Envelope envelope,
                                       AMQP.BasicProperties properties, byte[] body) throws IOException {
                System.out.println("body："+new String(body));
                System.out.println("将日志信息打印到控制台.....");
            }
        };
        String queue2Name = "test_direct_queue1";
        channel.basicConsume(queue2Name,true,consumer);
    }
```



- 消费者2

```java
    /**
     * Routing模式的消费者2
     * @throws IOException
     */
    public static void consumer_Routing2() throws IOException {
        // 1.创建通道
        Channel channel = RabbitMQUtils.getChannel();

        // 2.接收消息
        Consumer consumer = new DefaultConsumer(channel){
            /*
                回调方法，当收到消息后，会自动执行该方法

                1. consumerTag：标识
                2. envelope：获取一些信息，交换机，路由key...
                3. properties:配置信息
                4. body：数据

             */
            @Override
            public void handleDelivery(String consumerTag, Envelope envelope,
                                       AMQP.BasicProperties properties, byte[] body) throws IOException {
                System.out.println("body："+new String(body));
                System.out.println("将日志信息打印到控制台.....");
            }
        };
        String queue2Name = "test_direct_queue2";
        channel.basicConsume(queue2Name,true,consumer);
    }
```



### 5. Topics模式(topic)

![image-20230409140612210](https://minio.opentoolbox.cn/md-images/md/RabbitMQ%20%E5%9F%BA%E7%A1%80%E6%95%99%E7%A8%8B/2026_05_05_73f54o.png)

> 模式说明
>
> ​	红色 Queue：绑定的是 usa.# ，因此凡是以 usa. 开头的 routing key 都会被匹配到
>
> ​	黄色 Queue：绑定的是 #.news ，因此凡是以 .news 结尾的 routing key 都会被匹配
>
> 符号说明
>
> ​	**#**：匹配多个字符
>
> ​	*****： 匹配单个字符

- 生产者

```java
    /**
     * Topics模式的生产者
     * @throws IOException
     */
    public static void producer_Topics() throws IOException {
        // 1. 创建通道
        Channel channel = RabbitMQUtils.getChannel();

        String exchangeName = "test_topic";
        //2. 创建交换机
        channel.exchangeDeclare(exchangeName, BuiltinExchangeType.TOPIC,true,false,false,null);
        //3. 创建队列
        String queue1Name = "test_topic_queue1";
        String queue2Name = "test_topic_queue2";
        channel.queueDeclare(queue1Name,true,false,false,null);
        channel.queueDeclare(queue2Name,true,false,false,null);

        // 4. 绑定队列与交换机
        //=需求： 所有error级别的日志存入数据库，所有order系统的日志存入数据库
        channel.queueBind(queue1Name,exchangeName,"#.error");
        channel.queueBind(queue1Name,exchangeName,"order.*");
        channel.queueBind(queue2Name,exchangeName,"*.*");

        String body = "日志信息：张三调用了findAll方法...日志级别：info...";
        // 5. 发送消息
        channel.basicPublish(exchangeName,"goods.error",null,body.getBytes());

        // 6. 释放资源
        RabbitMQUtils.closeResources(channel);
    }
```



- 消费者1

```java
    /**
     * Topics模式的消费者1
     * @throws IOException
     */
    public static void consumer_Topics1() throws IOException {
        // 1.创建通道
        Channel channel = RabbitMQUtils.getChannel();

        // 2.接收消息
        Consumer consumer = new DefaultConsumer(channel){
            /*
                回调方法，当收到消息后，会自动执行该方法

                1. consumerTag：标识
                2. envelope：获取一些信息，交换机，路由key...
                3. properties:配置信息
                4. body：数据

             */
            @Override
            public void handleDelivery(String consumerTag, Envelope envelope,
                                       AMQP.BasicProperties properties, byte[] body) throws IOException {
                System.out.println("body："+new String(body));
                System.out.println("将日志信息打印到控制台.....");
            }
        };
        String queue2Name = "test_topic_queue1";
        channel.basicConsume(queue2Name,true,consumer);
    }
```



- 消费者2

```java
   /**
     * Topics模式的消费者2
     * @throws IOException
     */
    public static void consumer_Topics2() throws IOException {
        // 1.创建通道
        Channel channel = RabbitMQUtils.getChannel();

        // 2.接收消息
        Consumer consumer = new DefaultConsumer(channel) {
            /*
                回调方法，当收到消息后，会自动执行该方法

                1. consumerTag：标识
                2. envelope：获取一些信息，交换机，路由key...
                3. properties:配置信息
                4. body：数据

             */
            @Override
            public void handleDelivery(String consumerTag, Envelope envelope,
                                       AMQP.BasicProperties properties, byte[] body) throws IOException {
                System.out.println("body：" + new String(body));
                System.out.println("将日志信息打印到控制台.....");
            }
        };
        String queue2Name = "test_topic_queue2";
        channel.basicConsume(queue2Name, true, consumer);

    }
```



## 三、Spring整合RabbitMQ



### 1. 添加依赖

```xml
<dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-context</artifactId>
            <version>5.1.7.RELEASE</version>
        </dependency>

        <dependency>
            <groupId>org.springframework.amqp</groupId>
            <artifactId>spring-rabbit</artifactId>
            <version>2.1.8.RELEASE</version>
        </dependency>

        <dependency>
            <groupId>junit</groupId>
            <artifactId>junit</artifactId>
            <version>4.12</version>
        </dependency>

        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-test</artifactId>
            <version>5.1.7.RELEASE</version>
        </dependency>
```



### 2. 创建rabbitmq.properties文件

```properties
rabbitmq.host=127.0.0.1
rabbitmq.port=5672
rabbitmq.username=lhd
rabbitmq.password=123456
rabbitmq.virtual-host=/test
```

### 3. 消费者配置

#### （1）创建spring-rabbitmq-consumer.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:context="http://www.springframework.org/schema/context"
       xmlns:rabbit="http://www.springframework.org/schema/rabbit"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
       http://www.springframework.org/schema/beans/spring-beans.xsd
       http://www.springframework.org/schema/context
       https://www.springframework.org/schema/context/spring-context.xsd
       http://www.springframework.org/schema/rabbit
       http://www.springframework.org/schema/rabbit/spring-rabbit.xsd">
    <!--加载配置文件-->
    <context:property-placeholder location="classpath:rabbitmq.properties"/>

    <!-- 定义rabbitmq connectionFactory -->
    <rabbit:connection-factory id="connectionFactory" host="${rabbitmq.host}"
                               port="${rabbitmq.port}"
                               username="${rabbitmq.username}"
                               password="${rabbitmq.password}"
                               virtual-host="${rabbitmq.virtual-host}"/>

    <bean id="springQueueListener" class="com.itheima.rabbitmq.listener.SpringQueueListener"/>
    <!--<bean id="fanoutListener1" class="com.itheima.rabbitmq.listener.FanoutListener1"/>
    <bean id="fanoutListener2" class="com.itheima.rabbitmq.listener.FanoutListener2"/>
    <bean id="topicListenerStar" class="com.itheima.rabbitmq.listener.TopicListenerStar"/>
    <bean id="topicListenerWell" class="com.itheima.rabbitmq.listener.TopicListenerWell"/>
    <bean id="topicListenerWell2" class="com.itheima.rabbitmq.listener.TopicListenerWell2"/>
-->
    <rabbit:listener-container connection-factory="connectionFactory" auto-declare="true">
        <rabbit:listener ref="springQueueListener" queue-names="spring_queue"/>
       <!-- <rabbit:listener ref="fanoutListener1" queue-names="spring_fanout_queue_1"/>
        <rabbit:listener ref="fanoutListener2" queue-names="spring_fanout_queue_2"/>
        <rabbit:listener ref="topicListenerStar" queue-names="spring_topic_queue_star"/>
        <rabbit:listener ref="topicListenerWell" queue-names="spring_topic_queue_well"/>
        <rabbit:listener ref="topicListenerWell2" queue-names="spring_topic_queue_well2"/>-->
    </rabbit:listener-container>
</beans>
```

#### （2）创建springQueueListener配置类

```java
import org.springframework.amqp.core.Message;
import org.springframework.amqp.core.MessageListener;

public class SpringQueueListener implements MessageListener {
    @Override
    public void onMessage(Message message) {
        //打印消息
        System.out.println(new String(message.getBody()));
    }
}
```



### 4. 生产者配置

#### （1）创建spring-rabbitmq-producer.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:context="http://www.springframework.org/schema/context"
       xmlns:rabbit="http://www.springframework.org/schema/rabbit"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
       http://www.springframework.org/schema/beans/spring-beans.xsd
       http://www.springframework.org/schema/context
       https://www.springframework.org/schema/context/spring-context.xsd
       http://www.springframework.org/schema/rabbit
       http://www.springframework.org/schema/rabbit/spring-rabbit.xsd">
    <!--加载配置文件-->
    <context:property-placeholder location="classpath:rabbitmq.properties"/>

    <!-- 定义rabbitmq connectionFactory -->
    <rabbit:connection-factory id="connectionFactory" host="${rabbitmq.host}"
                               port="${rabbitmq.port}"
                               username="${rabbitmq.username}"
                               password="${rabbitmq.password}"
                               virtual-host="${rabbitmq.virtual-host}"/>
    <!--定义管理交换机、队列-->
    <rabbit:admin connection-factory="connectionFactory"/>

    <!--定义持久化队列，不存在则自动创建；不绑定到交换机则绑定到默认交换机
    默认交换机类型为direct，名字为：""，路由键为队列的名称
    -->
    <!--
        id：bean的名称
        name：queue的名称
        auto-declare:自动创建
        auto-delete:自动删除。 最后一个消费者和该队列断开连接后，自动删除队列
        exclusive:是否独占
        durable：是否持久化
    -->

    <rabbit:queue id="spring_queue" name="spring_queue"    auto-declare="true"/>

    <!-- ~~~~~~~~~~~~~~~~~~~~~~~~~~~~广播；所有队列都能收到消息~~~~~~~~~~~~~~~~~~~~~~~~~~~~ -->
    <!--定义广播交换机中的持久化队列，不存在则自动创建-->
    <rabbit:queue id="spring_fanout_queue_1" name="spring_fanout_queue_1" auto-declare="true"/>

    <!--定义广播交换机中的持久化队列，不存在则自动创建-->
    <rabbit:queue id="spring_fanout_queue_2" name="spring_fanout_queue_2" auto-declare="true"/>

    <!--定义广播类型交换机；并绑定上述两个队列-->
    <rabbit:fanout-exchange id="spring_fanout_exchange" name="spring_fanout_exchange"  auto-declare="true">
        <rabbit:bindings>
            <rabbit:binding  queue="spring_fanout_queue_1"  />
            <rabbit:binding queue="spring_fanout_queue_2"/>
        </rabbit:bindings>
    </rabbit:fanout-exchange>

    <!--<rabbit:direct-exchange name="aa" >
        <rabbit:bindings>
            &lt;!&ndash;direct 类型的交换机绑定队列  key ：路由key  queue：队列名称&ndash;&gt;
            <rabbit:binding queue="spring_queue" key="xxx"></rabbit:binding>
        </rabbit:bindings>

    </rabbit:direct-exchange>-->

    <!-- ~~~~~~~~~~~~~~~~~~~~~~~~~~~~通配符；*匹配一个单词，#匹配多个单词 ~~~~~~~~~~~~~~~~~~~~~~~~~~~~ -->
    <!--定义广播交换机中的持久化队列，不存在则自动创建-->
    <rabbit:queue id="spring_topic_queue_star" name="spring_topic_queue_star"  auto-declare="true"/>
    <!--定义广播交换机中的持久化队列，不存在则自动创建-->
    <rabbit:queue id="spring_topic_queue_well" name="spring_topic_queue_well" auto-declare="true"/>
    <!--定义广播交换机中的持久化队列，不存在则自动创建-->
    <rabbit:queue id="spring_topic_queue_well2" name="spring_topic_queue_well2" auto-declare="true"/>

    <rabbit:topic-exchange id="spring_topic_exchange"  name="spring_topic_exchange" auto-declare="true">
        <rabbit:bindings>
            <rabbit:binding pattern="heima.*"  queue="spring_topic_queue_star"/>
            <rabbit:binding pattern="heima.#" queue="spring_topic_queue_well"/>
            <rabbit:binding pattern="itcast.#" queue="spring_topic_queue_well2"/>
        </rabbit:bindings>
    </rabbit:topic-exchange>

    <!--定义rabbitTemplate对象操作可以在代码中方便发送消息-->
    <rabbit:template id="rabbitTemplate" connection-factory="connectionFactory"/>
</beans>
```

## 四、SpringBoot整合RabbitMQ

### 1. 引入依赖

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-amqp</artifactId>
</dependency>
```

### 2. 生产者工程

- **配置yml**

```
server:
  port: 8081
spring:
  application:
    name: test-rabbitmq-producer
  rabbitmq:
    host: 127.0.0.1
    port: 5672
    username: guest
    password: guest
    virtualHost: /
```

- **创建一个rabbitMQ配置类 ，配置Exchange、Queue、及绑定交换机。**

```java
package com.example.config;

import org.springframework.amqp.core.*;
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class RabbitmqConfig {
	// 两个队列
    public static final String QUEUE_INFORM_EMAIL = "queue_inform_email";
    public static final String QUEUE_INFORM_SMS = "queue_inform_sms";
    // 交换机
    public static final String EXCHANGE_TOPICS_INFORM="exchange_topics_inform";
    // 两个路由key
    public static final String ROUTINGKEY_EMAIL="inform.#.email.#";
    public static final String ROUTINGKEY_SMS="inform.#.sms.#";

    //声明交换机
    @Bean(EXCHANGE_TOPICS_INFORM)
    public Exchange EXCHANGE_TOPICS_INFORM(){
        //durable(true) 持久化，mq重启之后交换机还在
        return ExchangeBuilder.topicExchange(EXCHANGE_TOPICS_INFORM).durable(true).build();
    }

    //声明QUEUE_INFORM_EMAIL队列
    @Bean(QUEUE_INFORM_EMAIL)
    public Queue QUEUE_INFORM_EMAIL(){
        return new Queue(QUEUE_INFORM_EMAIL);
    }
    //声明QUEUE_INFORM_SMS队列
    @Bean(QUEUE_INFORM_SMS)
    public Queue QUEUE_INFORM_SMS(){
        return new Queue(QUEUE_INFORM_SMS);
    }

    //ROUTINGKEY_EMAIL队列绑定交换机，指定routingKey
    @Bean
    public Binding BINDING_QUEUE_INFORM_EMAIL(@Qualifier(QUEUE_INFORM_EMAIL) Queue queue,
                                              @Qualifier(EXCHANGE_TOPICS_INFORM) Exchange exchange){
        return BindingBuilder.bind(queue).to(exchange).with(ROUTINGKEY_EMAIL).noargs();
    }
    //ROUTINGKEY_SMS队列绑定交换机，指定routingKey
    @Bean
    public Binding BINDING_ROUTINGKEY_SMS(@Qualifier(QUEUE_INFORM_SMS) Queue queue,
                                          @Qualifier(EXCHANGE_TOPICS_INFORM) Exchange exchange){
        return BindingBuilder.bind(queue).to(exchange).with(ROUTINGKEY_SMS).noargs();
    }

}
```

- **测试创建生产者**

```java
package com.example;

import com.example.config.RabbitmqConfig;
import org.junit.jupiter.api.Test;
import org.junit.runner.RunWith;
import org.springframework.amqp.rabbit.core.RabbitTemplate;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.context.junit4.SpringRunner;

@SpringBootTest
@RunWith(SpringRunner.class)
class ProdcerTopicsSpringbootApplicationTests {
    @Autowired
    RabbitTemplate rabbitTemplate;

    @Test
    public void Producer_topics_springbootTest() {

        //使用rabbitTemplate发送消息
        String message = "send email message to user";
        /**
         * 参数：
         * 1、交换机名称
         * 2、routingKey
         * 3、消息内容
         */
        rabbitTemplate.convertAndSend(RabbitmqConfig.EXCHANGE_TOPICS_INFORM, "inform.email", message);

    }
}
```



### 3. 消费者工程

- **配置消费者**

```yml
server:
  port: 8082
spring:
  application:
    name: test-rabbitmq-consumer
  rabbitmq:
    host: 127.0.0.1
    port: 5672
    username: guest
    password: guest
    virtualHost: /
```

- **创建一个rabbitMQ配置类**

```java
package com.example.config;

import org.springframework.amqp.core.*;
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

/**
 * @ClassName RabbitmqConfig
 * @Description TODO
 * @Author 胡泽
 * @Date 2019/12/17 12:35
 * @Version 1.0
 */
@Configuration
public class RabbitmqConfig {

    // 两个队列
    public static final String QUEUE_INFORM_EMAIL = "queue_inform_email";
    public static final String QUEUE_INFORM_SMS = "queue_inform_sms";
    // 交换机
    public static final String EXCHANGE_TOPICS_INFORM="exchange_topics_inform";
    // 两个路由key
    public static final String ROUTINGKEY_EMAIL="inform.#.email.#";
    public static final String ROUTINGKEY_SMS="inform.#.sms.#";

    //声明交换机
    @Bean(EXCHANGE_TOPICS_INFORM)
    public Exchange EXCHANGE_TOPICS_INFORM(){
        //durable(true) 持久化，mq重启之后交换机还在
        return ExchangeBuilder.topicExchange(EXCHANGE_TOPICS_INFORM).durable(true).build();
    }

    //声明QUEUE_INFORM_EMAIL队列
    @Bean(QUEUE_INFORM_EMAIL)
    public Queue QUEUE_INFORM_EMAIL(){
        return new Queue(QUEUE_INFORM_EMAIL);
    }
    //声明QUEUE_INFORM_SMS队列
    @Bean(QUEUE_INFORM_SMS)
    public Queue QUEUE_INFORM_SMS(){
        return new Queue(QUEUE_INFORM_SMS);
    }

    //ROUTINGKEY_EMAIL队列绑定交换机，指定routingKey
    @Bean
    public Binding BINDING_QUEUE_INFORM_EMAIL(@Qualifier(QUEUE_INFORM_EMAIL) Queue queue,
                                              @Qualifier(EXCHANGE_TOPICS_INFORM) Exchange exchange){
        return BindingBuilder.bind(queue).to(exchange).with(ROUTINGKEY_EMAIL).noargs();
    }
    //ROUTINGKEY_SMS队列绑定交换机，指定routingKey
    @Bean
    public Binding BINDING_ROUTINGKEY_SMS(@Qualifier(QUEUE_INFORM_SMS) Queue queue,
                                          @Qualifier(EXCHANGE_TOPICS_INFORM) Exchange exchange){
        return BindingBuilder.bind(queue).to(exchange).with(ROUTINGKEY_SMS).noargs();
    }

}
```

- **监听队列，接收消息**

```java
package com.example.controller;

import com.example.config.RabbitmqConfig;
import com.rabbitmq.client.Channel;
import com.rabbitmq.client.impl.AMQImpl;
import org.springframework.amqp.core.Message;
import org.springframework.amqp.rabbit.annotation.RabbitListener;

import org.springframework.boot.autoconfigure.amqp.RabbitProperties;
import org.springframework.stereotype.Component;

/**
 * @ClassName ReceiveHandler
 * @Description TODO
 * @Author 胡泽
 * @Date 2019/12/17 13:02
 * @Version 1.0
 */
@Component
public class ReceiveHandler {
    //监听email队列
    @RabbitListener(queues = {RabbitmqConfig.QUEUE_INFORM_EMAIL})
    public void receive_email(Object msg, Message message, Channel channel){
        System.out.println("QUEUE_INFORM_EMAIL msg"+msg);
    }
    
    //监听sms队列
    @RabbitListener(queues = {RabbitmqConfig.QUEUE_INFORM_SMS})
    public void receive_sms(Object msg, Message message, Channel channel){
        System.out.println("QUEUE_INFORM_SMS msg"+msg);
    }
}
```



### 4. 自由工程

-  **配置文件yml**

```yaml
spring:
  rabbitmq:
    host: 116.114.211.15
    port: 5672
    username: guest
    password: guest
    dynamic: true
    virtual-host: /
```

- **RabbitMQConfig**

```java
import lombok.Data;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Configuration;

@Configuration
@Data
public class RabbitConfig {
    @Value("${spring.rabbitmq.host}")
    private String host;
    @Value("${spring.rabbitmq.port}")
    private int port;
    @Value("${spring.rabbitmq.username}")
    private String username;
    @Value("${spring.rabbitmq.password}")
    private String password;
    @Value("${spring.rabbitmq.virtual-host}")
    private String virtualHost;

}
```

- **RabbitUtil**

```java
import com.rabbitmq.client.Connection;
import com.rabbitmq.client.ConnectionFactory;
import org.springframework.stereotype.Component;

import javax.annotation.PostConstruct;
import javax.annotation.Resource;
import java.io.IOException;
import java.util.concurrent.TimeoutException;

@Component
public final class RabbitUtil {

    @Resource
    private RabbitConfig rabbitConfig;

    private ConnectionFactory factory;

    @PostConstruct
    public void init() {
        factory = new ConnectionFactory();
        factory.setHost(rabbitConfig.getHost());
        factory.setPort(rabbitConfig.getPort());
        factory.setUsername(rabbitConfig.getUsername());
        factory.setPassword(rabbitConfig.getPassword());
        factory.setVirtualHost(rabbitConfig.getVirtualHost());
        factory.setAutomaticRecoveryEnabled(true);
        factory.setNetworkRecoveryInterval(60000L);
    }

    public ConnectionFactory newConnectionFactory() {
        return factory;
    }

    public Connection newConnection() throws IOException, TimeoutException {
        return factory.newConnection();
    }
}
```

- **生产者使用**

> 下面创建的生产方式使用了事务机制

```java
import com.panda.rabbitmq.config.RabbitUtil;
import com.rabbitmq.client.Channel;
import com.rabbitmq.client.Connection;
import org.springframework.stereotype.Component;

import javax.annotation.Resource;
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.util.concurrent.TimeoutException;

@Component
public class TransactionProducer {

    @Resource
    private RabbitUtil rabbitUtil;


    public void send() throws IOException, TimeoutException {
        Channel channel = null;
        try {
            Connection connection = rabbitUtil.newConnection();
            channel = connection.createChannel();
            // 开启事务
            channel.txSelect();
            channel.basicPublish("directExchange", "rk.transaction.001", null,
                                 "这是一条事务消息".getBytes(StandardCharsets.UTF_8));
            // 提交事务
            channel.txCommit();
        } catch (Exception e) {
            // 回滚事务
            if (channel != null) {
                channel.txRollback();
            }
        } finally {
            if (channel != null) {
                channel.close();
            }
        }
    }
}
```



- **消费者使用**

```java
import lombok.extern.slf4j.Slf4j;
import org.springframework.amqp.rabbit.annotation.Exchange;
import org.springframework.amqp.rabbit.annotation.Queue;
import org.springframework.amqp.rabbit.annotation.QueueBinding;
import org.springframework.amqp.rabbit.annotation.RabbitListener;
import org.springframework.stereotype.Component;

@Component
@Slf4j
public class TransactionConsumer {
    @RabbitListener(bindings = {@QueueBinding(value = @Queue("queue.transaction.001"),
            exchange = @Exchange(value = "directExchange"), key = {"rk.transaction.001"})})
    public void receive(String str) {
        log.info("接到消息: {}", str);
    }
}
```

