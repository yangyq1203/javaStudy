# RabbitMQ

# 为什么要使用 RabbitMQ

## 现实生活中的例子

想象一下，快递小哥给你送快递来了，你在上课，快递小哥只能一直等你下课，他等待期间什么也干不了。只有等你下课了他才能去送下一单。这是典型的同步，效率低。

现实生活中是怎么提升快递小哥的送货速度的？快递柜。

你和快递小哥商量好了一个公共的地点（丰巢柜），快递小哥不用等你，直接把快递放到快递柜，你下课了去快递柜拿就行。这是典型的异步，效率高。

快递柜就是：消息队列。

## 微服务程序中的例子

微服务 A 调用微服务 B，微服务 A 需要等待微服务 B 执行结束才能继续执行。这就是同步。

怎么办？使用消息队列可以解决这个问题。

微服务 A 不再等微服务 B 的结束了，微服务 A 将自己的回调放到消息队列当中，等微服务 B 结束之后，由微服务 B 主动调用消息队列中的回调（等于变成了微服务 B 通知微服务 A 了）。通过这种方式就变成了异步。

那为什么选择消息队列来存储这个回调呢？因为消息队列可以保证有序。消息队列是 FIFO 结构。先进先出。也就是说消息队列中会存放很多的回调，但是这些回调的顺序不会乱。

# 以下单功能为例理解同步模式下的问题

## 用户等待时间长【同步】

![1763726658488-9d52329b-675f-40c4-9b6e-a14705d0e670.png](./img/ptU2JrWuxXY7z7ZK/1763726658488-9d52329b-675f-40c4-9b6e-a14705d0e670-681495.png)

**<font style="color:rgb(15, 17, 21);">用户等待时间长体现在：</font>**

1. **<font style="color:rgb(15, 17, 21);">串行阻塞</font>**<font style="color:rgb(15, 17, 21);">：每个步骤必须等待前一个步骤完成才能开始</font>
2. **<font style="color:rgb(15, 17, 21);">累积延迟</font>**<font style="color:rgb(15, 17, 21);">：总时间 = 订单服务 + 库存服务 + 支付服务 + 物流服务 的耗时总和</font>
3. **<font style="color:rgb(15, 17, 21);">网络IO等待</font>**<font style="color:rgb(15, 17, 21);">：每个服务间的网络通信都有延迟</font>
4. **<font style="color:rgb(15, 17, 21);">下游依赖</font>**<font style="color:rgb(15, 17, 21);">：任何一个下游服务响应慢，都会直接影响用户等待时间</font>

**<font style="color:rgb(15, 17, 21);">举例说明：</font>**

* <font style="color:rgb(15, 17, 21);">订单服务：100ms</font>
* <font style="color:rgb(15, 17, 21);">库存服务：200ms</font>
* <font style="color:rgb(15, 17, 21);">支付服务：300ms</font>
* <font style="color:rgb(15, 17, 21);">物流服务：150ms</font>
* **<font style="color:rgb(15, 17, 21);">用户总等待时间 ≈ 750ms</font>**

<font style="color:rgb(15, 17, 21);">在同步模式下，用户必须等待所有这些操作</font>**<font style="color:rgb(15, 17, 21);">全部完成</font>**<font style="color:rgb(15, 17, 21);">才能得到响应，即使有些操作（如通知物流）并不需要立即完成。</font>

## <font style="color:rgb(15, 17, 21);">用户等待时间短（异步）</font>

![1763726710111-1df4d3d2-e0c0-4b2e-8e9c-7abe21fc9689.png](./img/ptU2JrWuxXY7z7ZK/1763726710111-1df4d3d2-e0c0-4b2e-8e9c-7abe21fc9689-784124.png)

**<font style="color:rgb(15, 17, 21);">用户等待时间短体现在：</font>**

1. **<font style="color:rgb(15, 17, 21);">只等待核心</font>**<font style="color:rgb(15, 17, 21);">：总时间 = 订单服务 + 消息发送确认，不包含业务处理时间（不影响</font>**<font style="color:rgb(15, 17, 21);">给用户响应的动作</font>**<font style="color:rgb(15, 17, 21);">可以放到后台慢慢做。）</font>
2. **<font style="color:rgb(15, 17, 21);">并行触发</font>**<font style="color:rgb(15, 17, 21);">：所有下游服务通过消息队列并行触发，无需串行等待（用了消息队列多个服务可以并行执行了）</font>

**<font style="color:rgb(15, 17, 21);">举例说明：</font>**

* <font style="color:rgb(15, 17, 21);">订单服务：100ms</font>
* <font style="color:rgb(15, 17, 21);">消息发送确认：50ms（3个消息并行发送）</font>
* <font style="color:rgb(15, 17, 21);">~~</font><font style="color:rgb(15, 17, 21);">库存服务：200ms</font><font style="color:rgb(15, 17, 21);">~~</font><font style="color:rgb(15, 17, 21);">（异步处理）</font>
* <font style="color:rgb(15, 17, 21);">~~</font><font style="color:rgb(15, 17, 21);">支付服务：300ms</font><font style="color:rgb(15, 17, 21);">~~</font><font style="color:rgb(15, 17, 21);">（异步处理）</font>
* <font style="color:rgb(15, 17, 21);">~~</font><font style="color:rgb(15, 17, 21);">物流服务：150ms</font><font style="color:rgb(15, 17, 21);">~~</font><font style="color:rgb(15, 17, 21);">（异步处理）</font>
* **<font style="color:rgb(15, 17, 21);">用户总等待时间 ≈ 150ms</font>**

## <font style="color:rgb(15, 17, 21);">功能耦合度高【同步】</font>

**同步等于是一个串联电路，一个环节出问题，全部失败。**

![1763727530205-2bde3e5f-ed9e-461b-bb87-ac978d0df7bb.png](./img/ptU2JrWuxXY7z7ZK/1763727530205-2bde3e5f-ed9e-461b-bb87-ac978d0df7bb-497399.png)

**故障传播路径：**

**支付服务故障 → 通知服务不被调用 → 订单服务收到错误 → 客户端收到失败响应**

## 功能解耦【异步】

**异步等于是一个并联电路，一个环节出问题，其他服务不受影响。**

![1763727740610-7e2d9d66-d7cc-4c0b-b192-b12cdbc7c882.png](./img/ptU2JrWuxXY7z7ZK/1763727740610-7e2d9d66-d7cc-4c0b-b192-b12cdbc7c882-835929.png)

**支付服务失败了，没有关系，其他功能不受影响，并且支付服务可以采用失败重试机制，如果重试不行，可以选择人工干预。**

## 并发时压力向后传递【同步】

并发时假设 1000QPS，那么服务链上的每个节点都要具备 1000QPS 的处理能力。假设其中库存服务的只能承受住 500QPS，那么系统的整体性能会受限于最慢的这个服务，最终导致请求堆积、响应超时、连接耗尽、服务雪崩。

![1763728274079-1fb6a937-7d72-4d6f-b051-28ffe5564628.png](./img/ptU2JrWuxXY7z7ZK/1763728274079-1fb6a937-7d72-4d6f-b051-28ffe5564628-068145.png)

## 并发时压力吸收，形成削峰填谷【异步】

高并发时，只是将大量的消息**积压在消息队列**中，消息队列来承受压力，等于消息队列是一个缓冲区。它可以保护后面的服务，因为这些服务慢慢处理也是可以的，没必要立即处理完。

![1763728553131-414568ca-8161-4238-bac7-dcb27c9673ec.png](./img/ptU2JrWuxXY7z7ZK/1763728553131-414568ca-8161-4238-bac7-dcb27c9673ec-924806.png)

**怎么理解削峰填谷：**

同步模式下：高峰期来了，超过硬件承受能力，容易造成服务器宕机。低谷期来了，服务器资源大量闲置，造成浪费。

异步模式下：引入消息队列之后，将高峰期的并发积压到消息队列中，消息队列慢慢消费，这样服务器的资源在低谷期也不会闲置。

![1763729202513-aa03270a-4aae-4cb7-989e-5c3cf3af8a0c.png](./img/ptU2JrWuxXY7z7ZK/1763729202513-aa03270a-4aae-4cb7-989e-5c3cf3af8a0c-349599.png)

## 同步模式扩展性差，异步模式扩展性强

**假设我要在同步的模式下，扩展一个发短信的功能：**

```java
class OrderService {
    
    public void processOrder(Order order) {
        // 1. 验证订单
        validateOrder(order);
        
        // 2. 扣减库存
        inventoryService.deduct(order);
        
        // 3. 创建支付记录
        paymentService.create(order);
        
        // 4. ~~~~以同步的方式新增一个发送短信的功能~~~~
        smsService.sendOrderSMS(order);
        
        // 5. 记录日志
        logService.log(order);
    }
}
```

**缺点：**

1. 如果新增的发短信的业务挂了，会影响到主业务。
2. OrderService 需要全景回归测试。

**在异步的模式下，扩展一个发短信的功能：原始代码如下**

```java
// 原始代码如下：
class OrderService {
    
    public void processOrder(Order order) {
        // 1. 验证订单
        validateOrder(order);
        
        // 2. 扣减库存
        inventoryService.deduct(order);
        
        // 3. 创建支付记录
        paymentService.create(order);
        
        // 4. 发送消息到消息队列
        rabbitTemplate.convertAndSend(
            "order.exchange",      // 交换机
            "order.completed",     // 路由键
            order                  // 消息内容
        );
        
        // 5. 记录日志
        logService.log(order);
    }
}
```

**要扩展一个新的功能，只需要额外添加一个类：**

```java
@Component
class SmsConsumer {
    // 消费者从消息队列中消费即可
    @RabbitListener(queues = "sms.queue")
    public void handleOrderMessage(Order order) {
        smsService.sendOrderSMS(order);
    }
}
```

**优势：**

1. <font style="color:rgb(15, 17, 21);"></font>**<font style="color:rgb(15, 17, 21);">不修改核心业务代码</font>**<font style="color:rgb(15, 17, 21);">（OrderService完全不变）</font>
2. **<font style="color:rgb(15, 17, 21);">短信服务挂了不影响订单主流程</font>**<font style="color:rgb(15, 17, 21);">（解耦）</font>
3. **<font style="color:rgb(15, 17, 21);">只需测试新的SmsConsumer</font>**<font style="color:rgb(15, 17, 21);">（隔离测试）</font>

# 消息队列概述

## 什么是消息队列

消息队列就是实现\*\*<font style="color:#DF2A3F;">应用程序</font>**和**<font style="color:#DF2A3F;">应用程序</font>**之间**<font style="color:#DF2A3F;">通信</font>\*\*的中间件产品。

这里的应用程序可以理解为分布式环境下的\*\*<font style="color:#DF2A3F;">微服务</font>\*\*。

<font style="color:rgb(15, 17, 21);">这种通信方式的巨大价值在于实现了应用间的</font>**<font style="color:rgb(15, 17, 21);">解耦</font>**<font style="color:rgb(15, 17, 21);">。具体表现为：</font>**<font style="color:rgb(15, 17, 21);">双方不必同时在线，不必知道对方存在，不必等待对方响应，更不必依赖对方状态</font>**<font style="color:rgb(15, 17, 21);">。它们只需遵守统一的</font>**<font style="color:rgb(15, 17, 21);">通信协议与消息格式</font>**<font style="color:rgb(15, 17, 21);">，提升了系统灵活性。</font>

## <font style="color:rgb(15, 17, 21);">消息队列的通信协议</font>

消息队列的通信协议很多，可以重点关注：**<font style="color:#DF2A3F;">AMQP、JMS。</font>**

1. **<font style="color:#DF2A3F;">AMQP（</font>****<font style="color:rgb(15, 17, 21);">Advanced Message Queuing Protocol 高级消息队列协议</font>****<font style="color:#DF2A3F;">）</font>**<font style="color:#DF2A3F;"> </font><font style="color:rgb(15, 17, 21);">- 一个功能丰富的企业级消息协议，支持复杂的路由、队列和可靠的传输，是RabbitMQ等消息队列的核心。</font>
2. **<font style="color:rgb(15, 17, 21);">MQTT</font>**<font style="color:rgb(15, 17, 21);"> </font><font style="color:rgb(15, 17, 21);">- 一个极其轻量级的发布/订阅协议，专为低功耗、高延迟的物联网设备通信而设计。</font>
3. **<font style="color:rgb(15, 17, 21);">Kafka Protocol</font>**<font style="color:rgb(15, 17, 21);"> </font><font style="color:rgb(15, 17, 21);">- 一个为Kafka设计的二进制协议，核心目标是实现高吞吐量的流数据传输与持久化。</font>
4. **<font style="color:rgb(15, 17, 21);">STOMP</font>**<font style="color:rgb(15, 17, 21);"> </font><font style="color:rgb(15, 17, 21);">- 一个非常简单的、基于文本的协议，它使用类似HTTP的帧格式，使得客户端实现变得容易。</font>
5. **<font style="color:#DF2A3F;">JMS（</font>****<font style="color:rgb(15, 17, 21);">Java Message Service：Java 消息规范，JakartaEE 规范之一</font>****<font style="color:#DF2A3F;">）</font>**<font style="color:#DF2A3F;"> </font><font style="color:rgb(15, 17, 21);">- 一个Java平台的API标准（</font>**<font style="color:rgb(15, 17, 21);">非网络协议</font>**<font style="color:rgb(15, 17, 21);">），它定义了Java应用程序之间使用消息中间件的统一接口。</font>
6. **<font style="color:rgb(15, 17, 21);">OpenWire</font>**<font style="color:rgb(15, 17, 21);"> - 一个高性能的二进制协议，旨在为ActiveMQ提供跨语言的客户端和强大的功能集。</font>

## <font style="color:rgb(15, 17, 21);">主流的 MQ 产品对比</font>

| **<font style="color:rgb(15, 17, 21);"></font>** | **<font style="color:rgb(15, 17, 21);">RabbitMQ</font>** | **<font style="color:rgb(15, 17, 21);">ActiveMQ</font>** | **<font style="color:rgb(15, 17, 21);">RocketMQ</font>** | **<font style="color:rgb(15, 17, 21);">Kafka</font>** |
| --- | --- | --- | --- | --- |
| **<font style="color:rgb(15, 17, 21);">研发团队</font>** | <font style="color:rgb(15, 17, 21);">Rabbit 公司</font> | <font style="color:rgb(15, 17, 21);">Apache</font> | <font style="color:rgb(15, 17, 21);">阿里巴巴 / Apache</font> | <font style="color:rgb(15, 17, 21);">LinkedIn / Apache</font> |
| **<font style="color:rgb(15, 17, 21);">开发语言</font>** | <font style="color:rgb(15, 17, 21);">Erlang</font> | <font style="color:rgb(15, 17, 21);">Java</font> | <font style="color:rgb(15, 17, 21);">Java</font> | <font style="color:rgb(15, 17, 21);">Scala/Java</font> |
| **<font style="color:rgb(15, 17, 21);">单机吞吐量</font>** | **<font style="color:rgb(15, 17, 21);">几万级/秒</font>** | **<font style="color:rgb(15, 17, 21);">万级/秒</font>** | **<font style="color:rgb(15, 17, 21);">十万级/秒（双十一有战绩）</font>** | **<font style="color:rgb(15, 17, 21);">十万至百万级/秒</font>** |
| **<font style="color:rgb(15, 17, 21);">消息延迟</font>** | **<font style="color:rgb(15, 17, 21);">微秒～毫秒级</font>** | <font style="color:rgb(15, 17, 21);">毫秒级</font> | **<font style="color:rgb(15, 17, 21);">毫秒级</font>** | <font style="color:rgb(15, 17, 21);">毫秒级（受批处理影响）</font> |
| **<font style="color:rgb(15, 17, 21);">消息确认机制</font>** | **<font style="color:rgb(15, 17, 21);">最完善</font>** | <font style="color:rgb(15, 17, 21);"></font> |  |  |
| **<font style="color:rgb(15, 17, 21);"></font>** | **<font style="color:rgb(15, 17, 21);">仍然是普通微服务项目最常用</font>** | <font style="color:rgb(15, 17, 21);">比较老了，使用较少</font> | 阿里系的用的多 | 大数据领域专用 |

# RabbitMQ 概述

## RabbitMQ 简介

1. 官网地址：<https://www.rabbitmq.com/>
2. logo：

![1763734245609-f8dcb23b-667a-456e-b58d-e4c54b1c153c.png](./img/ptU2JrWuxXY7z7ZK/1763734245609-f8dcb23b-667a-456e-b58d-e4c54b1c153c-717855.png)

3. RabbitMQ 是一款基于 AMQP、由 Erlang 语言开发的消息队列产品。2007 年由 Rabbit 技术公司发布了 1.0 版本。

## RabbitMQ 的内部体系结构

![1770514323809-f3218018-7787-4c0b-9d01-998cff08e415.png](./img/ptU2JrWuxXY7z7ZK/1770514323809-f3218018-7787-4c0b-9d01-998cff08e415-584809.png)

### 生产者 Producer 与消费者 Consumer

消息的发送端被称为**生产者 Producer**

消息的接收端被称为**消费者 Consumer**

**Producer **和 **Consumer** 都可以是 Spring Cloud 当中的一个**微服务**

### 消息队列中的 Connection 与 Channel

当**生产者发送消息**的时候，或者**消费者接收消息**的时候，都必须与**消息队列服务器**建立连接，这个连接被称为 **Connection**。但是这个 Connection 是基于 TCP 协议的，如果每一次连接都进行三次握手，那效率就会很低，怎么能够提高效率呢？如果让 Connection 复用就可以提升效率了，因此在 Connection 中弄了很多 Channel。

**<font style="color:rgb(15, 17, 21);"></font>**

**<font style="color:rgb(15, 17, 21);">Connection（连接）：重量级的TCP长连接</font>**

* <font style="color:rgb(15, 17, 21);">这是一个建立在TCP协议之上的网络连接。创建和销毁它需要三次握手和四次挥手，开销很大。</font>

**<font style="color:rgb(15, 17, 21);">Channel（信道）：轻量级的逻辑连接</font>**

* <font style="color:rgb(15, 17, 21);">Channel是建立在</font>**<font style="color:rgb(15, 17, 21);">一个Connection内部的虚拟连接</font>**<font style="color:rgb(15, 17, 21);">。它是一个逻辑概念，不存在于TCP层。</font>
* <font style="color:rgb(15, 17, 21);">创建和销毁Channel的开销极低，因为它</font>**<font style="color:rgb(15, 17, 21);">不需要进行网络握手</font>**<font style="color:rgb(15, 17, 21);">。</font>
* <font style="color:rgb(15, 17, 21);">它的主要作用是</font>**<font style="color:rgb(15, 17, 21);">实现多路复用</font>**<font style="color:rgb(15, 17, 21);">，允许在单个Connection上同时进行多个不同的消息流操作。</font>

**现实生活中的例子：**

* **<font style="color:rgb(15, 17, 21);">Connection</font>**<font style="color:rgb(15, 17, 21);"> </font><font style="color:rgb(15, 17, 21);">就像是在两个城市之间修建的一条</font>**<font style="color:rgb(15, 17, 21);">高速公路</font>**<font style="color:rgb(15, 17, 21);">。修路的成本很高（TCP握手），但一旦修好，就可以长期使用。</font>
* **<font style="color:rgb(15, 17, 21);">Channel</font>**<font style="color:rgb(15, 17, 21);"> 就像是这条高速公路上的一条条</font>**<font style="color:rgb(15, 17, 21);">独立车道</font>**<font style="color:rgb(15, 17, 21);">。你可以在一条高速路上轻松地划出多条车道（创建Channel），每条车道都可以同时跑不同的车（传输不同的消息），互不干扰。开辟新车道的成本很低，不需要重新修路。</font>

### <font style="color:rgb(15, 17, 21);">Broker</font>

每个 RabbitMQ 的实例被称为 Broker。就是 RabbitMQ 主体服务器本身，负责接收和分发消息。<font style="color:rgb(15, 17, 21);">在实际生产环境中，为了实现高可用和高性能，我们通常不会只使用一个 Broker。我们会将多个 Broker 实例组成一个</font>**<font style="color:rgb(15, 17, 21);">集群</font>**<font style="color:rgb(15, 17, 21);">。</font>

### <font style="color:rgb(15, 17, 21);">Virtual Host</font>

虚拟分组，在每个 Broker 实例中可以划分多个虚拟分组（**Virtual Host 可以有很多个，但一般一个分布式系统对应一个 Virtual Host**）。

用户在自己的 Virtual Host 中使用 RabbitMQ。

在实际开发中，通过 Virtual Host 区分不同项目。

### Exchange 与 Queue

翻译为交换机，是消息到达之后的第一站。也就是发送消息的时候，先把消息发送到交换机上。再通过交换机这个中转站把消息发到队列（Queue）上。

注意：Exchange 不负责存储消息，只是消息的中转站。真正存储消息的是 Queue。如果被消费端取走的话，也是从队列 Queue 中删除。

Exchange 可以有很多个。Queue 也可以有很多个。

交换机是如何知道将消息发送到哪个队列呢？就看 Exchange 和 Queue 之间的绑定关系（**路由键**）。

Exchange 可以绑定一个队列 Queue，也可以绑定多个队列 Queue。

### 一条消息的发送与接收流程

<font style="color:rgb(15, 17, 21);">想象一下，你是一个</font>**<font style="color:rgb(15, 17, 21);">生产者（Producer）</font>**<font style="color:rgb(15, 17, 21);">，比如一个订单微服务，需要发送一条“订单创建”的消息。你首先需要与远方的</font>**<font style="color:rgb(15, 17, 21);">RabbitMQ Broker</font>**<font style="color:rgb(15, 17, 21);">（消息中转局）建立一条</font>**<font style="color:rgb(15, 17, 21);">Connection</font>**<font style="color:rgb(15, 17, 21);">（好比在两个城市间修建了一条高速公路）。为了高效，你在这条公路上轻松地开辟了一条</font>**<font style="color:rgb(15, 17, 21);">Channel</font>**<font style="color:rgb(15, 17, 21);">（一条专用车道）。你沿着这条车道，把消息寄给了Broker里的一个</font>**<font style="color:rgb(15, 17, 21);">Exchange</font>**<font style="color:rgb(15, 17, 21);">（中央分拣中心）。Exchange根据你提供的地址（路由键）与 </font>**<font style="color:rgb(15, 17, 21);">Queue</font>**<font style="color:rgb(15, 17, 21);">（暂存仓库）的绑定关系，将消息精准地投递到“订单队列”仓库中。此时，作为</font>**<font style="color:rgb(15, 17, 21);">消费者（Consumer）</font>**<font style="color:rgb(15, 17, 21);"> 的库存微服务，也建立了一条到Broker的高速公路和自己的车道，它一直在“订单队列”仓库边守候，消息一来便立刻取走处理。所有这些组件（订单微服务、库存微服务、订单队列）都隔离在同一个</font>**<font style="color:rgb(15, 17, 21);">Virtual Host</font>**<font style="color:rgb(15, 17, 21);">（例如“电商项目组”）内，与其它项目互不干扰。至此，消息成功完成了一次从发送到接收的旅程。</font>

<font style="color:rgb(15, 17, 21);"></font>

**<font style="color:rgb(15, 17, 21);">对于编程来说，如何实现呢？</font>**

* 对于生产者来说
  * **声明**交换机（创建交换机：如果该交换机已存在，则直接使用，不需要重复创建）
  * **声明**队列（创建队列：如果该队列已存在，则直接使用，不需要重复创建）
  * 使用**路由键**将**交换机**和**队列**绑定在一起
  * 发送消息时只需要指定：**交换机** 和 **路由键**
* 对于消费者来说
  * 只需要指定**哪个队列**就行。

## 安装 RabbitMQ

**第一步：拉取镜像**

```bash
docker pull rabbitmq:3.13-management
```

**第二步：创建 RabbitMQ 容器（基于我们之前大健康项目的网络 IP 来创建）**

```bash
docker run -d --name mq \
  --net dajiankang --ip 172.16.0.13 \
  -p 5672:5672 \
  -p 15672:15672 \
  -e RABBITMQ_DEFAULT_USER=admin \
  -e RABBITMQ_DEFAULT_PASS=123456 \
  -e TZ=Asia/Shanghai \
  -m 450m \
  --restart unless-stopped \
  rabbitmq:3.13-management
```

5672 端口是和客户端程序交互使用的。(将来生产者端和消费者端都是通过 5672 访问 RabbitMQ)

15672 是 web 管理的端口。

**第三步：端口转发**

在 `Oracle VirtualBox`软件中配置端口转发。这样在 windows 系统上就可以使用 `localhost`方式访问了。

![1764038935571-39e6268a-509d-4c42-945e-fae5f6012397.png](./img/ptU2JrWuxXY7z7ZK/1764038935571-39e6268a-509d-4c42-945e-fae5f6012397-160106.png)

| **windows 端口** | **虚拟机端口** | **docker 端口** |
| --- | --- | --- |
| 5672 | 5672 | 5672 |
| 15672 | 15672 | 15672 |

**第四步：打开 Web 管理界面：**[**http://localhost:15672/**](http://localhost:15672/)

![1764038774581-d900af0d-21dd-4929-9599-a1d96f9c5359.png](./img/ptU2JrWuxXY7z7ZK/1764038774581-d900af0d-21dd-4929-9599-a1d96f9c5359-289128.png)

# 编写第一个 HelloWorld 程序

刚开始，我们不弄那么复杂，发消息也不经过交换机。直接生产者将消息发送到消息队列，消费者直接消费。先实现第一个程序体验一下。

## 编写第一个 HelloWorld 程序

### 引入 RabbitMQ 客户端程序的依赖

```xml
<dependency>
    <groupId>com.rabbitmq</groupId>
    <artifactId>amqp-client</artifactId>
    <version>5.20.0</version>
</dependency>
```

### 编写生产者端 Producer

这个代码不需要掌握，这是最原生的程序，使用框架的话，都已经封装好了，不需要写这个代码。理解一下就行：

```java
package com.jkweilai.rabbitmq;

import com.rabbitmq.client.Channel;
import com.rabbitmq.client.Connection;
import com.rabbitmq.client.ConnectionFactory;

public class Producer {
    public static void main(String[] args) throws Exception {
        // 创建连接工厂
        ConnectionFactory connectionFactory = new ConnectionFactory();
        // 设置RabbitMQ服务器的IP和PORT
        connectionFactory.setHost("localhost");
        connectionFactory.setPort(5672);
        // 设置虚拟分组，默认就是 /
        connectionFactory.setVirtualHost("/");
        // 设置用户名和密码
        connectionFactory.setUsername("admin");
        connectionFactory.setPassword("123456");
        // 创建连接
        Connection connection = connectionFactory.newConnection();
        // 创建信道
        Channel channel = connection.createChannel();
        // 声明队列
        // 参数1: 队列名称，如果不存在则自动创建
        // 参数2: 是否持久化，true表示队列在RabbitMQ重启后仍然存在
        // 参数3: 是否排他，true表示该队列仅对当前连接可见（连接关闭时队列自动删除）
        // 参数4: 是否自动删除，true表示当最后一个消费者断开后队列自动删除
        // 参数5: 其他可选参数（如消息TTL、队列长度限制等），null表示使用默认值
        channel.queueDeclare("simple_queue", true, false, false, null);
        // 准备消息
        String msg = "hello, rabbitmq";
        // 发送消息
        // 参数1: 交换机名称，空字符串表示使用默认的(匿名)交换机
        // 参数2: 路由键，对于默认交换机，直接填写目标队列的名称
        // 参数3: 消息属性（如优先级、过期时间等），null表示使用默认属性
        // 参数4: 消息体，必须是字节数组格式
        channel.basicPublish("", "simple_queue", null, msg.getBytes());
        System.out.println("已发送消息：" + msg);
        // 关闭信道
        channel.close();
        // 关闭连接
        connection.close();
    }
}

```

运行程序：

![1763810546280-ead9b95d-3844-4963-a7d0-2bb18568950f.png](./img/ptU2JrWuxXY7z7ZK/1763810546280-ead9b95d-3844-4963-a7d0-2bb18568950f-995280.png)

**使用 RabbitMQ Web 管理界面查看**

![1763810897646-3758254a-8d00-44a2-ae74-b1be386f07b1.png](./img/ptU2JrWuxXY7z7ZK/1763810897646-3758254a-8d00-44a2-ae74-b1be386f07b1-656898.png)

**点击队列的名字可以看到更加详细的信息：**

![1770518372337-f7de6a58-a129-43dc-8c58-e4efa31aa399.png](./img/ptU2JrWuxXY7z7ZK/1770518372337-f7de6a58-a129-43dc-8c58-e4efa31aa399-762678.png)

![1770518500458-7788b87e-8ce1-4ff6-9b20-7e913deb3af3.png](./img/ptU2JrWuxXY7z7ZK/1770518500458-7788b87e-8ce1-4ff6-9b20-7e913deb3af3-826549.png)

通过这个管理界面可以看到，虽然生产者端程序已经结束了。但是这个消息并没有消失，消息就一直存放在消息队列中，等待消费。

### 编写消费者端 Consumer

消费者端属于被动接收消息，因此给消费者端注册一个回调函数。

```java
package com.jkweilai.rabbitmq;

import com.rabbitmq.client.*;

import java.io.IOException;

public class Consumer {
    public static void main(String[] args) throws Exception{
        ConnectionFactory connectionFactory = new ConnectionFactory();
        connectionFactory.setHost("localhost");
        connectionFactory.setPort(5672);
        connectionFactory.setVirtualHost("/");
        connectionFactory.setUsername("admin");
        connectionFactory.setPassword("123456");

        Connection connection = connectionFactory.newConnection();
        Channel channel = connection.createChannel();

        // 生产者主动发送消息，是同步调用。
        // 消费者被动接收消息，采用事件驱动模型。
        // 因此需要为消费者指定一个回调方法，当消息到达时自动触发。
        // 以下代码创建消费者
        DefaultConsumer consumer = new DefaultConsumer(channel){
            // 参数1: 消费者标识符，用于区分不同的消费者
            // 参数2: 消息的包装信息，包含元数据
            // 参数3: 消息的属性信息，如头信息、优先级等
            // 参数4: 消息体内容，即生产者发送的实际数据
            @Override
            public void handleDelivery(String consumerTag, Envelope envelope, AMQP.BasicProperties properties, byte[] body) throws IOException {
                System.out.println("consumerTag:" + consumerTag);
                System.out.println("Exchange:" + envelope.getExchange());
                System.out.println("RoutingKey:" + envelope.getRoutingKey());
                System.out.println("properties:" + properties);
                System.out.println("Content:" + new String(body));
            }
        };

        // 声明队列（为什么要在消费端声明队列？因为消费端要从这个队列进行消费，如果启动消费端的时候生产者端一次也没有运行过，需要写下面这一行代码）
        channel.queueDeclare("simple_queue",true, false, false, null);

        // 参数1: 要监听的队列名称
        // 参数2: 是否自动确认消息，true表示消费者收到后RabbitMQ立即从队列删除该消息
        // 参数3: 消费者对象，用于处理接收到的消息（即包含handleDelivery方法的回调对象）
        // 这个代码的作用是：注册回调。
        channel.basicConsume("simple_queue", true, consumer);

    }
}

```

运行效果如下：

![1763812439379-4c387399-23b4-409e-a46f-7f3c85a41f83.png](./img/ptU2JrWuxXY7z7ZK/1763812439379-4c387399-23b4-409e-a46f-7f3c85a41f83-825516.png)

**再次查看 web 端管理界面，可以看到消费者端已经将消息消费了，消息队列中的消息被删除了：**

![1763812525076-4531aa60-2db4-40a2-bb27-5abb1360f013.png](./img/ptU2JrWuxXY7z7ZK/1763812525076-4531aa60-2db4-40a2-bb27-5abb1360f013-211602.png)

## 对第一个 HelloWorld 程序的理解

**<font style="color:rgb(15, 17, 21);">工作流程：</font>**

1. **<font style="color:rgb(15, 17, 21);">建立连接</font>**<font style="color:rgb(15, 17, 21);">：生产者和消费者都需要与</font>**<font style="color:rgb(15, 17, 21);">RabbitMQ服务器</font>**<font style="color:rgb(15, 17, 21);">建立一个TCP连接，并在其上创建一个通道（Channel）。</font>
2. **<font style="color:rgb(15, 17, 21);">发送消息</font>**<font style="color:rgb(15, 17, 21);">：生产者通过 Channel 将消息发送给</font>**<font style="color:rgb(15, 17, 21);"> 默认交换机</font>**<font style="color:rgb(15, 17, 21);">，</font>**<font style="color:rgb(15, 17, 21);">默认交换机</font>**<font style="color:rgb(15, 17, 21);">通过路由键 </font><code><font style="color:rgb(15, 17, 21);">simple_queue</font></code><font style="color:rgb(15, 17, 21);">将消息路由到 </font><code><font style="color:rgb(15, 17, 21);">simple_queue</font></code><font style="color:rgb(15, 17, 21);">队列。</font>
   1. <font style="color:rgb(15, 17, 21);">没有指定交换机，Broker 使用默认交换机。</font>
   2. **<font style="color:rgb(15, 17, 21);">在默认交换机中，路由键就是队列名</font>**
3. **<font style="color:rgb(15, 17, 21);">存储消息</font>**<font style="color:rgb(15, 17, 21);">：Broker 将</font>**<font style="color:rgb(15, 17, 21);">接收到的消息</font>**<font style="color:rgb(15, 17, 21);">存储在</font>**<font style="color:rgb(15, 17, 21);">指定的队列</font>**<font style="color:rgb(15, 17, 21);">中，等待被消费。</font>
4. **<font style="color:rgb(15, 17, 21);">接收消息</font>**<font style="color:rgb(15, 17, 21);">：消费者通过 Channel </font>**<font style="color:rgb(15, 17, 21);">监听</font>**<font style="color:rgb(15, 17, 21);">指定的队列。</font>
5. **<font style="color:rgb(15, 17, 21);">消费消息</font>**<font style="color:rgb(15, 17, 21);">：当队列中有消息时，Broker 会将消息推送给消费者。消费者接收到消息并进行处理。</font>
6. **<font style="color:rgb(15, 17, 21);">确认消息</font>**<font style="color:rgb(15, 17, 21);">：消费者处理完消息后，会向 Broker 发送一个</font>**<font style="color:rgb(15, 17, 21);">确认信号（ack）</font>**<font style="color:rgb(15, 17, 21);">，告知消息已被成功处理。Broker 随后从队列中永久删除该消息。</font>

# <font style="color:rgb(15, 17, 21);">RabbitMQ 的 6 种工作模式</font>

官方文档：<https://www.rabbitmq.com/tutorials>

## Hello World（简单模式）

![1763812743757-bd1a7e6f-76c2-46a2-992a-b3a928d53565.png](./img/ptU2JrWuxXY7z7ZK/1763812743757-bd1a7e6f-76c2-46a2-992a-b3a928d53565-871249.png)

* <font style="color:rgb(15, 17, 21);">一个生产者，一个队列，一个消费者</font>
* **<font style="color:#DF2A3F;">最基本</font>\*\*\*\*<font style="color:rgb(15, 17, 21);">的点对点模式（点对点：一条消息只被一个消费者消费）</font>**

## <font style="color:rgb(15, 17, 21);">Work Queues（竞争消费者模式）</font>

### 模式的理解

![1763812754027-913b04c9-bb65-4e08-aaa6-7971135b159c.png](./img/ptU2JrWuxXY7z7ZK/1763812754027-913b04c9-bb65-4e08-aaa6-7971135b159c-863707.png)

![1763813286164-824f371b-b050-493d-9874-bf9880bc9fe4.png](./img/ptU2JrWuxXY7z7ZK/1763813286164-824f371b-b050-493d-9874-bf9880bc9fe4-739559.png)

* <font style="color:rgb(15, 17, 21);">一个生产者，</font>**<font style="color:rgb(15, 17, 21);">一个队列</font>**<font style="color:rgb(15, 17, 21);">，多个消费者</font>
* **<font style="color:#DF2A3F;">一条消息只被一个消费者处理</font>**<font style="color:rgb(15, 17, 21);">（轮询分发：消费者是竞争状态）</font>
* <font style="color:rgb(15, 17, 21);">用于</font>**<font style="color:rgb(15, 17, 21);">负载均衡</font>**
* **<font style="color:rgb(15, 17, 21);">竞争消费者模式又是</font>****<font style="color:#DF2A3F;">通用的</font>****<font style="color:rgb(15, 17, 21);">点对点模式。</font>**

**<font style="color:rgb(15, 17, 21);"></font>**

**<font style="color:rgb(15, 17, 21);">接下来编写代码演示一下。</font>**

### 编写工具类

每一次获取连接太麻烦，封装一个工具类。

```java
package com.jkweilai.rabbitmq.util;

import com.rabbitmq.client.Connection;
import com.rabbitmq.client.ConnectionFactory;

public class ConnectionUtil {

    public static final String HOST_ADDR = "localhost";

    public static Connection getConnection() throws Exception {
        ConnectionFactory factory = new ConnectionFactory();
        factory.setHost(HOST_ADDR);
        factory.setPort(5672);
        factory.setVirtualHost("/");
        factory.setUsername("admin");
        factory.setPassword("123456");
        Connection connection = factory.newConnection();
        return connection;
    }

    public static void main(String[] args) throws Exception {
        System.out.println(ConnectionUtil.getConnection());
    }
}
```

测试工具类是否能够获取连接：

![1763816864351-3440a83d-8bb2-4300-b21c-c377678012b8.png](./img/ptU2JrWuxXY7z7ZK/1763816864351-3440a83d-8bb2-4300-b21c-c377678012b8-289471.png)

### 编写生产者端

循环 10 次，发送 10 条消息：

```java
package com.jkweilai.rabbitmq.work;

import com.jkweilai.rabbitmq.util.ConnectionUtil;
import com.rabbitmq.client.Channel;
import com.rabbitmq.client.Connection;

public class Producer {
    public static void main(String[] args)throws Exception {
        Connection connection = ConnectionUtil.getConnection();
        Channel channel = connection.createChannel();
        // 声明队列
        channel.queueDeclare("work_queues", true, false, false, null);
        // 发送消息
        for (int i = 1; i <= 10; i++) {
            String msg = "work_queues " + i;
            channel.basicPublish("", "work_queues", null, msg.getBytes());
        }
        // 释放资源
        channel.close();
        connection.close();
    }
}
```

***

**执行后，查看 web 管理界面：**

![1763817187630-94e86371-3b5a-4bd8-8387-a2451799abcf.png](./img/ptU2JrWuxXY7z7ZK/1763817187630-94e86371-3b5a-4bd8-8387-a2451799abcf-507445.png)

### 编写两个消费者端

**消费者 1：**<code>**Consumer1**</code>

```java
package com.jkweilai.rabbitmq.work;

import com.jkweilai.rabbitmq.util.ConnectionUtil;
import com.rabbitmq.client.*;

import java.io.IOException;

public class Consumer1 {
    public static void main(String[] args) throws Exception {
        Connection connection = ConnectionUtil.getConnection();
        Channel channel = connection.createChannel();
        DefaultConsumer consumer = new DefaultConsumer(channel){
            @Override
            public void handleDelivery(String consumerTag, Envelope envelope, AMQP.BasicProperties properties, byte[] body) throws IOException {
                System.out.println("Consumer1:" + new String(body));
                // "Work Queues" 模式要求，收到消息后手动确认
                // 第一个参数：这条消息的"快递单号"（唯一标识）
                // 第二个参数：是否批量确认，false表示只确认这一条
                channel.basicAck(envelope.getDeliveryTag(), false);
            }
        };
        // 声明队列（为什么要在消费端声明队列？因为消费端要从这个队列进行消费，如果启动消费端的时候生产者端一次也没有运行过，需要写下面这一行代码）
        channel.queueDeclare("work_queues",true, false, false, null);
        // "Work Queues" 模式：我一次只能消费1条消息。
        channel.basicQos(1);
        // 注册回调函数，开始消费
        // "Work Queues" 模式要求第二个参数是false。要求是手动确认，不能自动确认。
        channel.basicConsume("work_queues", false, consumer);
    }
}
```

***

**消费者 2：**<code>**Consumer2**</code>

```java
package com.jkweilai.rabbitmq.work;

import com.jkweilai.rabbitmq.util.ConnectionUtil;
import com.rabbitmq.client.*;

import java.io.IOException;

public class Consumer2 {
    public static void main(String[] args) throws Exception {
        Connection connection = ConnectionUtil.getConnection();
        Channel channel = connection.createChannel();
        DefaultConsumer consumer = new DefaultConsumer(channel){
            @Override
            public void handleDelivery(String consumerTag, Envelope envelope, AMQP.BasicProperties properties, byte[] body) throws IOException {
                System.out.println("Consumer2:" + new String(body));
                channel.basicAck(envelope.getDeliveryTag(), false);
            }
        };
        // 声明队列（为什么要在消费端声明队列？因为消费端要从这个队列进行消费，如果启动消费端的时候生产者端一次也没有运行过，需要写下面这一行代码）
        channel.queueDeclare("work_queues",true, false, false, null);
        channel.basicQos(1);
        // 注册回调函数，开始消费
        channel.basicConsume("work_queues", false, consumer);
    }
}
```

### 测试

先启动两个消费者端，然后再启动生产者端。

![1763817465954-f140df76-5724-4ea8-9265-3dd915436dee.png](./img/ptU2JrWuxXY7z7ZK/1763817465954-f140df76-5724-4ea8-9265-3dd915436dee-773326.png)

![1763817483560-05530e6a-dfad-45cf-90ff-ec6326cb6d7e.png](./img/ptU2JrWuxXY7z7ZK/1763817483560-05530e6a-dfad-45cf-90ff-ec6326cb6d7e-820192.png)

通过测试，可以看到，消费者确实是竞争的关系。

查看 web 管理界面，也可以看到所有消息已经全部消费了：

![1763817557160-4df2520a-938e-4285-a382-51a511013524.png](./img/ptU2JrWuxXY7z7ZK/1763817557160-4df2520a-938e-4285-a382-51a511013524-296443.png)

## <font style="color:rgb(15, 17, 21);">Publish/Subscribe（发布与订阅模式）</font>

### 模式的理解

![1763812763977-8b21dbf4-5a5b-4fa0-ac0c-54e3491d3d9f.png](./img/ptU2JrWuxXY7z7ZK/1763812763977-8b21dbf4-5a5b-4fa0-ac0c-54e3491d3d9f-257977.png)

![1763813424160-d1688434-0dd2-4503-9edf-9e7ec0fbc727.png](./img/ptU2JrWuxXY7z7ZK/1763813424160-d1688434-0dd2-4503-9edf-9e7ec0fbc727-805195.png)

* <font style="color:rgb(15, 17, 21);">一个生产者，</font>**<font style="color:rgb(15, 17, 21);">多个队列</font>**<font style="color:rgb(15, 17, 21);">，多个消费者</font>
* **<font style="color:rgb(15, 17, 21);">一条消息被所有消费者处理</font>**<font style="color:rgb(15, 17, 21);">（每个队列都收到消息的副本）</font>
* <font style="color:rgb(15, 17, 21);">用于</font>**<font style="color:rgb(15, 17, 21);">广播，</font>**<font style="color:rgb(15, 17, 21);">让</font>**<font style="color:rgb(15, 17, 21);">所有消费者都收到同一条消息</font>**
* **<font style="color:#DF2A3F;">发布与订阅模式要求交换机的类型必须是：fanout 类型。</font>**

### <font style="color:rgb(15, 17, 21);">交换机(Exchange)</font>

生产者把消息发送到交换机。

交换机接收消息，如何处理消息取决于交换机的类型。

**常见的 3 种交换机类型：**

1. **Fanout 交换机：广播，将消息发送到绑定交换机的队列。**
2. **Direct 交换机：定向，把消息发给符合路由键（routing key）的队列。**
3. **Topic 交换机：通配符，把消息发给符合 routing pattern 的队列。**

**注意：交换机不存储消息，只是一个消息中转站，如果交换机没有找到对应的队列， 消息将**\*\*<font style="color:#DF2A3F;">丢失</font>\*\*\*\*。\*\*

### 编写生产者代码

和之前代码不同之处：创建一个 Fanout 交换机，让交换机绑定两个队列。然后生产者发消息，Fanout 交换机是广播模式，看看两个队列中是否都有消息。

```java
package com.jkweilai.rabbitmq.fanout;

import com.jkweilai.rabbitmq.util.ConnectionUtil;
import com.rabbitmq.client.BuiltinExchangeType;
import com.rabbitmq.client.Channel;
import com.rabbitmq.client.Connection;

public class Producer {
    public static void main(String[] args) throws Exception {
        Connection connection = ConnectionUtil.getConnection();
        Channel channel = connection.createChannel();

        
        // 声明交换机
        String exchangeName = "fanout_exchange";
        /*
            exchangeName - 交换机的名称标识符
            BuiltinExchangeType.FANOUT - 交换机类型为广播模式（消息发送给所有绑定队列）
            true - 交换机持久化（服务器重启后仍然存在）
            false - 不自动删除交换机（没有消费者时不会自动删除）
            false - 不是内部交换机（内部交换机：只能被其他交换机路由消息，不能被客户端直接发布消息）
            null - 无额外参数（用于高级配置）
         */
        channel.exchangeDeclare(exchangeName, BuiltinExchangeType.FANOUT, true, false, false, null);

        
        // 声明队列1、队列2
        String queueName1 = "fanout_queue1";
        String queueName2 = "fanout_queue2";
        channel.queueDeclare(queueName1, true, false, false, null);
        channel.queueDeclare(queueName2, true, false, false, null);
        
        
        // 交换机绑定队列
        // 第三个参数是指定路由键的，但由于是Fanout交换机，不需要指定路由键，因此空字符串就行。
        channel.queueBind(queueName1, exchangeName, "");
        channel.queueBind(queueName2, exchangeName, "");

        
        // 发消息
        String body = "2025-10-11 12:20:32 User.selectById(#id) invoked";
        /*
            exchangeName - 指定要发布消息的交换机名称
            "" - 路由键为空字符串（在FANOUT模式下路由键被忽略）
            null - 不使用消息属性（如优先级、过期时间等高级设置）
            body.getBytes() - 消息内容转换为字节数组进行传输
         */
        channel.basicPublish(exchangeName, "", null, body.getBytes());

        
        // 释放资源
        channel.close();
        connection.close();
    }
}

```

**运行程序，通过 web 管理界面可以看到，创建了一个交换机：**

![1763827018502-25830d59-3ac9-4f71-9e14-2e32534ad6dd.png](./img/ptU2JrWuxXY7z7ZK/1763827018502-25830d59-3ac9-4f71-9e14-2e32534ad6dd-688411.png)

**再查看队列，看看有没有新建的两个队列，并且每个队列中是否各有一条消息：**

![1763827127364-2d84a1e5-b27d-4868-a205-0a87c4e60e0f.png](./img/ptU2JrWuxXY7z7ZK/1763827127364-2d84a1e5-b27d-4868-a205-0a87c4e60e0f-035128.png)

**在 web 管理界面查看具体消息：**

![1763827459580-46edd2d6-97e5-49a0-8106-a001cc1f250a.png](./img/ptU2JrWuxXY7z7ZK/1763827459580-46edd2d6-97e5-49a0-8106-a001cc1f250a-018964.png)

### 编写两个消费者

**消费者 1：去消费队列 1 中的消息。**

```java
package com.jkweilai.rabbitmq.fanout;

import com.jkweilai.rabbitmq.util.ConnectionUtil;
import com.rabbitmq.client.*;

import java.io.IOException;

public class Consumer1 {
    public static void main(String[] args) throws Exception {
        Connection connection = ConnectionUtil.getConnection();
        Channel channel = connection.createChannel();
        DefaultConsumer consumer = new DefaultConsumer(channel){
            @Override
            public void handleDelivery(String consumerTag, Envelope envelope, AMQP.BasicProperties properties, byte[] body) throws IOException {
                System.out.println("Consumer1:" + new String(body));
            }
        };
        // 声明队列（为什么要在消费端声明队列？因为消费端要从这个队列进行消费，如果启动消费端的时候生产者端一次也没有运行过，需要写下面这一行代码）
        channel.queueDeclare("fanout_queue1",true, false, false, null);
        // 注册回调函数，开始消费
        channel.basicConsume("fanout_queue1", true, consumer);
    }
}

```

![1763827875510-ce69dc72-5c37-428b-9d71-bfd7a779d64a.png](./img/ptU2JrWuxXY7z7ZK/1763827875510-ce69dc72-5c37-428b-9d71-bfd7a779d64a-428886.png)

**消费者 2：去消费队列 2 中的消息。**

```java
package com.jkweilai.rabbitmq.fanout;

import com.jkweilai.rabbitmq.util.ConnectionUtil;
import com.rabbitmq.client.*;

import java.io.IOException;

public class Consumer2 {
    public static void main(String[] args) throws Exception {
        Connection connection = ConnectionUtil.getConnection();
        Channel channel = connection.createChannel();
        DefaultConsumer consumer = new DefaultConsumer(channel){
            @Override
            public void handleDelivery(String consumerTag, Envelope envelope, AMQP.BasicProperties properties, byte[] body) throws IOException {
                System.out.println("Consumer2:" + new String(body));
            }
        };
        // 声明队列（为什么要在消费端声明队列？因为消费端要从这个队列进行消费，如果启动消费端的时候生产者端一次也没有运行过，需要写下面这一行代码）
        channel.queueDeclare("fanout_queue2",true, false, false, null);
        // 注册回调函数，开始消费
        channel.basicConsume("fanout_queue2", true, consumer);
    }
}

```

![1763827893870-3f2c6b90-28e1-4d7f-9eae-c4695152a33f.png](./img/ptU2JrWuxXY7z7ZK/1763827893870-3f2c6b90-28e1-4d7f-9eae-c4695152a33f-134772.png)

## <font style="color:rgb(15, 17, 21);">Routing（Direct路由模式）</font>

这种模式是我们最常用的，几乎 99%都是使用它。

### 模式的理解

![1763812783407-98de9cf3-2daa-4a8f-a3ab-8ac67af00136.png](./img/ptU2JrWuxXY7z7ZK/1763812783407-98de9cf3-2daa-4a8f-a3ab-8ac67af00136-028652.png)

![1763813799660-92f2f352-69f4-4e5e-8d82-27e576145ef0.png](./img/ptU2JrWuxXY7z7ZK/1763813799660-92f2f352-69f4-4e5e-8d82-27e576145ef0-722136.png)

**<font style="color:rgb(15, 17, 21);">生产者发送消息时指定一个路由键，交换机根据路由键的精确匹配，将消息只投递到绑定键完全相同的队列。</font>**

**<font style="color:rgb(15, 17, 21);">消费者也可以选择性的只接收自己关心的特定路由键的消息</font>**

**<font style="color:rgb(15, 17, 21);">交换机类型</font>**<font style="color:rgb(15, 17, 21);">：使用 </font>**<font style="color:rgb(15, 17, 21);">Direct Exchange</font>**

**<font style="color:rgb(15, 17, 21);">精确匹配</font>**<font style="color:rgb(15, 17, 21);">：消息的</font>**<font style="color:rgb(15, 17, 21);">路由键</font>**<font style="color:rgb(15, 17, 21);">必须与队列的</font>**<font style="color:rgb(15, 17, 21);">绑定键</font>**<font style="color:rgb(15, 17, 21);">完全一致</font>

### <font style="color:rgb(15, 17, 21);">编写生产者</font>

```java
package com.jkweilai.rabbitmq.routing;

import com.jkweilai.rabbitmq.util.ConnectionUtil;
import com.rabbitmq.client.BuiltinExchangeType;
import com.rabbitmq.client.Channel;
import com.rabbitmq.client.Connection;

// 1.创建交换机（指定交换机类型）
// 2.创建队列
// 3.使用路由键绑定交换机和队列
// 4.发送消息时指定交换机+路由键
public class Producer {
    public static void main(String[] args) throws Exception {
        Connection connection = ConnectionUtil.getConnection();
        Channel channel = connection.createChannel();

        // 创建交换机
        String exchangeName = "direct_exchange";
        channel.exchangeDeclare(exchangeName, BuiltinExchangeType.DIRECT, true, false, false, null);

        // 创建两个队列
        String queueName1 = "direct_queue1";
        String queueName2 = "direct_queue2";
        channel.queueDeclare(queueName1, true, false, false, null);
        channel.queueDeclare(queueName2, true, false, false, null);

        // 给第一个队列绑定1个路由键。(1个bindingKey)
        channel.queueBind(queueName1, exchangeName, "info");

        // 给第二个队列绑定3个路由键。(3个bindingKey)
        channel.queueBind(queueName2, exchangeName, "info");
        channel.queueBind(queueName2, exchangeName, "error");
        channel.queueBind(queueName2, exchangeName, "warning");

        // 发送消息
        String msg = "2025-10-10 20:20:10 [INFO] 账户A向账户B转账10000.0元";
        // 发送消息时指定路由键（routingKey）
        channel.basicPublish(exchangeName, "info", null, msg.getBytes());

        // 释放资源
        channel.close();
        connection.close();
    }
}

```

**运行结果如下：**

![1763865204269-587a18f3-9a06-45c7-bc0c-2e1687f10bf5.png](./img/ptU2JrWuxXY7z7ZK/1763865204269-587a18f3-9a06-45c7-bc0c-2e1687f10bf5-086553.png)

### 编写两个消费者

消费者 1：

```java
package com.jkweilai.rabbitmq.routing;

import com.jkweilai.rabbitmq.util.ConnectionUtil;
import com.rabbitmq.client.*;

import java.io.IOException;

public class Consumer1 {
    public static void main(String[] args) throws Exception {
        Connection connection = ConnectionUtil.getConnection();
        Channel channel = connection.createChannel();
        DefaultConsumer consumer = new DefaultConsumer(channel){
            @Override
            public void handleDelivery(String consumerTag, Envelope envelope, AMQP.BasicProperties properties, byte[] body) throws IOException {
                System.out.println("Consumer1:" + new String(body));
            }
        };
        // 声明队列（为什么要在消费端声明队列？因为消费端要从这个队列进行消费，如果启动消费端的时候生产者端一次也没有运行过，需要写下面这一行代码）
        channel.queueDeclare("direct_queue1",true, false, false, null);
        // 注册回调函数，开始消费
        channel.basicConsume("direct_queue1", true, consumer);
    }
}

```

消费者 2：

```java
package com.jkweilai.rabbitmq.routing;

import com.jkweilai.rabbitmq.util.ConnectionUtil;
import com.rabbitmq.client.*;

import java.io.IOException;

public class Consumer2 {
    public static void main(String[] args) throws Exception {
        Connection connection = ConnectionUtil.getConnection();
        Channel channel = connection.createChannel();
        DefaultConsumer consumer = new DefaultConsumer(channel){
            @Override
            public void handleDelivery(String consumerTag, Envelope envelope, AMQP.BasicProperties properties, byte[] body) throws IOException {
                System.out.println("Consumer2:" + new String(body));
            }
        };
        // 声明队列（为什么要在消费端声明队列？因为消费端要从这个队列进行消费，如果启动消费端的时候生产者端一次也没有运行过，需要写下面这一行代码）
        channel.queueDeclare("direct_queue2",true, false, false, null);
        // 注册回调函数，开始消费
        channel.basicConsume("direct_queue2", true, consumer);
    }
}

```

运行结果：

![1763866053624-7f6859d0-043d-405c-beed-bc0575c35f34.png](./img/ptU2JrWuxXY7z7ZK/1763866053624-7f6859d0-043d-405c-beed-bc0575c35f34-514707.png)

![1763866068204-d6c6d3e3-4a62-40e8-86f1-8cce5bd16967.png](./img/ptU2JrWuxXY7z7ZK/1763866068204-d6c6d3e3-4a62-40e8-86f1-8cce5bd16967-054953.png)

接下来，可以将发送消息时的路由键修改一下，再观察一下发送到哪个队列了。进而理解路由模式。

## Topics（主题模式）

### 模式的理解

![1763812791351-3b855a2e-2805-4e2b-87ba-1d00ffeaa80f.png](./img/ptU2JrWuxXY7z7ZK/1763812791351-3b855a2e-2805-4e2b-87ba-1d00ffeaa80f-987984.png)

![1763813986720-72095c2d-a0ac-465d-bbe7-0f7eb3ffd5e5.png](./img/ptU2JrWuxXY7z7ZK/1763813986720-72095c2d-a0ac-465d-bbe7-0f7eb3ffd5e5-273909.png)

**<font style="color:rgb(15, 17, 21);">在Routing模式的基础上，支持使用通配符进行更灵活的模式匹配，实现基于主题的消息路由。</font>**

**<font style="color:rgb(15, 17, 21);">通配符匹配</font>**<font style="color:rgb(15, 17, 21);">：支持 </font><code><font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">*</font></code><font style="color:rgb(15, 17, 21);">（匹配一个单词）和 </font><code><font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">#</font></code><font style="color:rgb(15, 17, 21);">（匹配零个或多个单词）</font>

**<font style="color:rgb(15, 17, 21);">交换机类型</font>**<font style="color:rgb(15, 17, 21);">：使用 </font>**<font style="color:rgb(15, 17, 21);">Topic Exchange</font>**

**<font style="color:rgb(15, 17, 21);">灵活路由</font>**<font style="color:rgb(15, 17, 21);">：基于主题的发布订阅，比Direct模式更灵活</font>

### <font style="color:rgb(15, 17, 21);">编写生产者端</font>

```java
package com.jkweilai.rabbitmq.topic;

import com.jkweilai.rabbitmq.util.ConnectionUtil;
import com.rabbitmq.client.BuiltinExchangeType;
import com.rabbitmq.client.Channel;
import com.rabbitmq.client.Connection;

// 1.创建交换机（指定交换机类型）
// 2.创建队列
// 3.使用 模糊路由键 绑定交换机和队列
// 4.发消息的时候指定交换机和具体的路由键
public class Producer {
    public static void main(String[] args) throws Exception {
        Connection connection = ConnectionUtil.getConnection();
        Channel channel = connection.createChannel();

        // 创建交换机
        String exchangeName = "topic_exchange";
        channel.exchangeDeclare(exchangeName, BuiltinExchangeType.TOPIC, true, false, false, null);

        // 创建两个队列
        String queueName1 = "topic_queue1";
        String queueName2 = "topic_queue2";
        channel.queueDeclare(queueName1, true, false, false, null);
        channel.queueDeclare(queueName2, true, false, false, null);

        // 交换机 + 队列1 + bindingKey(主题Key/模糊Key)
        // 需求：所有error级别的日志都插入到数据库。order系统的日志都插入到数据库。
        channel.queueBind(queueName1, exchangeName, "#.error");
        channel.queueBind(queueName1, exchangeName, "order.*");
        // 交换机 + 队列2 + bindingKey(主题Key/模糊Key)
        channel.queueBind(queueName2, exchangeName, "*.*");

        // 发送消息时指定路由键（routingKey）
        channel.basicPublish(exchangeName, "order.info", null, "2025-10-10 20:20:10 [INFO] 生成订单".getBytes());
        //channel.basicPublish(exchangeName, "goods.info", null, "2025-10-10 20:20:10 [INFO] 商品入库".getBytes());
        //channel.basicPublish(exchangeName, "goods.error", null, "2025-10-10 20:20:10 [ERROR] 商品保存失败".getBytes());

        // 释放资源
        channel.close();
        connection.close();
    }
}

```

### 编写两个消费者端

消费者 1：

```java
package com.jkweilai.rabbitmq.topic;

import com.jkweilai.rabbitmq.util.ConnectionUtil;
import com.rabbitmq.client.*;

import java.io.IOException;

public class Consumer1 {
    public static void main(String[] args) throws Exception {
        Connection connection = ConnectionUtil.getConnection();
        Channel channel = connection.createChannel();
        DefaultConsumer consumer = new DefaultConsumer(channel){
            @Override
            public void handleDelivery(String consumerTag, Envelope envelope, AMQP.BasicProperties properties, byte[] body) throws IOException {
                System.out.println("Consumer1:" + new String(body));
            }
        };
        // 声明队列（为什么要在消费端声明队列？因为消费端要从这个队列进行消费，如果启动消费端的时候生产者端一次也没有运行过，需要写下面这一行代码）
        channel.queueDeclare("topic_queue1",true, false, false, null);
        // 注册回调函数，开始消费
        channel.basicConsume("topic_queue1", true, consumer);
    }
}

```

消费者 2：

```java
package com.jkweilai.rabbitmq.topic;

import com.jkweilai.rabbitmq.util.ConnectionUtil;
import com.rabbitmq.client.*;

import java.io.IOException;

public class Consumer2 {
    public static void main(String[] args) throws Exception {
        Connection connection = ConnectionUtil.getConnection();
        Channel channel = connection.createChannel();
        DefaultConsumer consumer = new DefaultConsumer(channel){
            @Override
            public void handleDelivery(String consumerTag, Envelope envelope, AMQP.BasicProperties properties, byte[] body) throws IOException {
                System.out.println("Consumer2:" + new String(body));
            }
        };
        // 声明队列（为什么要在消费端声明队列？因为消费端要从这个队列进行消费，如果启动消费端的时候生产者端一次也没有运行过，需要写下面这一行代码）
        channel.queueDeclare("topic_queue2",true, false, false, null);
        // 注册回调函数，开始消费
        channel.basicConsume("topic_queue2", true, consumer);
    }
}

```

**反复测试：**

![1763868305814-4ac2b9c0-c5b5-4298-8b7c-2eb26c8cca06.png](./img/ptU2JrWuxXY7z7ZK/1763868305814-4ac2b9c0-c5b5-4298-8b7c-2eb26c8cca06-295640.png)

## <font style="color:rgb(15, 17, 21);">RPC 模式</font>

![1763812799030-a3ba00c8-1256-4d51-b4dc-900d55874864.png](./img/ptU2JrWuxXY7z7ZK/1763812799030-a3ba00c8-1256-4d51-b4dc-900d55874864-760772.png)

**<font style="color:rgb(15, 17, 21);">通过消息队列实现远程过程调用，生产者发送请求消息并</font>****<font style="color:#DF2A3F;">同步等待</font>****<font style="color:rgb(15, 17, 21);">消费者返回响应结果。</font>**

<font style="color:rgb(15, 17, 21);">这是一种利用消息队列 </font>**<font style="color:rgb(15, 17, 21);">“笨拙地”实现同步调用</font>**<font style="color:rgb(15, 17, 21);"> 的方式，让发送请求的程序像调用本地函数一样，停下来等待远方的处理结果。</font>

<font style="color:rgb(15, 17, 21);">很少用：因为它本质上是在用一个为 </font>**<font style="color:rgb(15, 17, 21);">“异步通信”</font>**<font style="color:rgb(15, 17, 21);"> 设计的工具（消息队列）去实现 </font>**<font style="color:rgb(15, 17, 21);">“同步通信”</font>**<font style="color:rgb(15, 17, 21);"> 的功能，显得很别扭。现在我们有更专业、更高效的替代方案：</font>**<font style="color:rgb(15, 17, 21);">gRPC 、Dubbo、Spring Cloud OpenFeign 等。</font>**

**<font style="color:rgb(15, 17, 21);"></font>**

## <font style="color:rgb(15, 17, 21);">Publisher Confirms（发布者确认机制）</font>

**这个是可靠性机制，不是工作模式。**

![1763812807667-ece845ec-e010-4efd-80b1-05b8cfd064c6.png](./img/ptU2JrWuxXY7z7ZK/1763812807667-ece845ec-e010-4efd-80b1-05b8cfd064c6-766259.png)

这个机制是用来确认\*\*<font style="color:rgb(15, 17, 21);">消息是否成功到达 RabbitMQ（Broker）</font>\*\*

**<font style="color:rgb(15, 17, 21);">生产者发送消息后，Broker会异步返回一个确认信号，确保</font>****<font style="color:#DF2A3F;">消息已收到并持久化到磁盘</font>****<font style="color:rgb(15, 17, 21);">，从而实现可靠的消息投递。</font>**

**<font style="color:rgb(15, 17, 21);">解决了什么问题？</font>**<font style="color:rgb(15, 17, 21);"> 防止消息在传输过程中（Broker接收后、存盘前）因服务器宕机而丢失。</font>

**<font style="color:rgb(15, 17, 21);">典型场景？</font>**<font style="color:rgb(15, 17, 21);"> 用在金融交易、订单处理等不允许消息丢失的业务中。</font>

<font style="color:rgb(15, 17, 21);"></font>

# <font style="color:rgb(15, 17, 21);">SpringBoot 整合 RabbitMQ</font>

开发中最常用的是基于路由模式。因此我们就基于路由模式来编写代码：

## 创建<font style="color:#DF2A3F;">消费端</font> SpringBoot 项目引入依赖

我们使用的 SpringBoot 的版本 `3.5.8`，引入以下依赖：

```xml
<dependencies>
    <!--RabbitMQ的客户端程序-->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-amqp</artifactId>
    </dependency>
    <!--引入它的目的是让消费端启动之后不关闭。这样可以对RabbitMQ的队列进行不停的监听。-->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <!--方便开发-->
    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <optional>true</optional>
    </dependency>
</dependencies>
```

## 编写消费端 yml 配置文件

```yaml
spring:
  rabbitmq:
    host: localhost
    port: 5672
    username: admin
    password: 123456
    virtual-host: /
logging:
  level:
    com.jkweilai.mq.listener.MyMessageListener: info
```

## 编写消费端的监听器

```java
package com.jkweilai.mq.listener;

import com.rabbitmq.client.Channel;
import org.springframework.amqp.core.Message;
import org.springframework.amqp.rabbit.annotation.Exchange;
import org.springframework.amqp.rabbit.annotation.Queue;
import org.springframework.amqp.rabbit.annotation.QueueBinding;
import org.springframework.amqp.rabbit.annotation.RabbitListener;
import org.springframework.stereotype.Component;

@Component
public class MyMessageListener {

    // 交换机名称
    public static final String EXCHANGE_NAME = "exchange.direct.order";
    // 路由键
    public static final String ROUTING_KEY = "order";
    // 队列名称
    public static final String QUEUE_NAME = "queue.order";

    // 该注解中三个属性作用是：如果生产者没有创建队列，没有创建交换机，没有进行路由键绑定，在消费端完成创建与绑定。
    @RabbitListener(bindings = @QueueBinding(
            // 队列 (durable = "true" 表示队列是持久化的，也就是说RabbitMQ服务器重启后，队列以及队列中的消息还在。)
            value = @Queue(value = QUEUE_NAME, durable = "true"),
            // 交换机
            exchange = @Exchange(value = EXCHANGE_NAME),
            // 路由键
            key = {ROUTING_KEY}
    ))
    public void processMessage(String dataString, Message message, Channel channel) {
        // 参数总结：
        // String dataString - 消息体内容（自动反序列化的字符串）
        // Message message   - 完整的原始消息对象（包含头信息、属性等元数据）
        // Channel channel   - RabbitMQ信道（用于手动确认、拒绝等操作）
        System.out.println("消费端接收到了消息：" + dataString);
    }
}

```

**此时启动消费端之后，如果 RabbitMQ 中交换机和队列不存在，交换机、队列、以及交换机和队列的绑定关系会创建出来**。

**如果你在启动消费端之前已经将交换机、队列、以及绑定关系创建出来了，在消费端其实只需要编写监听哪个队列就行了。也就是代码可以修改为：**

```java
package com.jkweilai.mq.listener;

import com.rabbitmq.client.Channel;
import org.springframework.amqp.core.Message;
import org.springframework.amqp.rabbit.annotation.RabbitListener;
import org.springframework.stereotype.Component;

@Component
public class MyMessageListener {

    // 交换机名称
    public static final String EXCHANGE_NAME = "exchange.direct.order";
    // 路由键
    public static final String ROUTING_KEY = "order";
    // 队列名称
    public static final String QUEUE_NAME = "queue.order";
    
    @RabbitListener(queues = QUEUE_NAME)
    public void processMessage(String dataString, Message message, Channel channel) {
        System.out.println("消费端接收到了消息：" + dataString);
    }
}
```

## 在 web 界面上也可以手动创建

### 手动创建交换机

![1763872827296-54b69508-2fbd-435f-be63-27aba0ae23c8.png](./img/ptU2JrWuxXY7z7ZK/1763872827296-54b69508-2fbd-435f-be63-27aba0ae23c8-882706.png)

### 手动创建队列

![1763872880411-d485abb6-1064-4b4f-bdc4-c02521c13464.png](./img/ptU2JrWuxXY7z7ZK/1763872880411-d485abb6-1064-4b4f-bdc4-c02521c13464-578279.png)

### 手动绑定路由键

![1763872936662-e15425a4-d0fe-4621-a421-1bc3e4bd627c.png](./img/ptU2JrWuxXY7z7ZK/1763872936662-e15425a4-d0fe-4621-a421-1bc3e4bd627c-942781.png)

![1763873006551-f58886fc-0cfb-4ec6-b876-d928c94dc18e.png](./img/ptU2JrWuxXY7z7ZK/1763873006551-f58886fc-0cfb-4ec6-b876-d928c94dc18e-917269.png)

![1763873036320-5ec456ff-88ce-449a-b41f-345ea69bd248.png](./img/ptU2JrWuxXY7z7ZK/1763873036320-5ec456ff-88ce-449a-b41f-345ea69bd248-757804.png)

## 创建生产端 SpringBoot 项目引入依赖

```xml
<dependencies>
    <!--RabbitMQ客户端程序-->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-amqp</artifactId>
    </dependency>
    <!--测试程序-->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-test</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>
```

## 编写生产端 yml 配置文件

```yaml
spring:
  rabbitmq:
    host: localhost
    port: 5672
    username: admin
    password: 123456
    virtual-host: /
```

## 编写生产端的测试程序

编写**单元测试**：

```java
package com.jkweilai.mq;

import org.junit.jupiter.api.Test;
import org.springframework.amqp.rabbit.core.RabbitTemplate;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;

@SpringBootTest
class SpringbootRabbitmqProducerApplicationTests {

    @Autowired
    private RabbitTemplate rabbitTemplate;

    // 交换机名称
    public static final String EXCHANGE_NAME = "exchange.direct.order";
    // 路由键
    public static final String ROUTING_KEY = "order";

    @Test
    void test01() {
        // 核心：通过它发送消息。指定走哪个交换机，哪个路由键。
        rabbitTemplate.convertAndSend(EXCHANGE_NAME, ROUTING_KEY, "hello rabbit!");
    }

}
```

运行生产端测试程序，观察消费端是否收到消息：

![1763874137388-bb2ce88f-fa51-4fb3-954c-e684482f0838.png](./img/ptU2JrWuxXY7z7ZK/1763874137388-bb2ce88f-fa51-4fb3-954c-e684482f0838-401987.png)

# 消息的可靠性投递

什么是可靠性投递：生产者发了一条消息，消费者就要消费一条消息。这才是正常的。但实际应用中可能会出现投递失败。

## 故障及解决方案描述

### 故障情况 1

**消息压根没有发到消息队列**，解决方案包括两个：

1. <font style="color:rgb(15, 17, 21);">在生产者端启用</font>**<font style="color:rgb(15, 17, 21);">确认</font>**<font style="color:rgb(15, 17, 21);">机制。当消息发送失败（如交换机或队列不存在）时，生产者立即感知并执行重发。</font>
2. <font style="color:rgb(15, 17, 21);">为</font>**<font style="color:rgb(15, 17, 21);">主交换机</font>**<font style="color:rgb(15, 17, 21);">配置一个</font>**<font style="color:rgb(15, 17, 21);">备份交换机</font>**<font style="color:rgb(15, 17, 21);">。当消息无法路由到任何队列时，自动转发到</font>**<font style="color:rgb(15, 17, 21);">备份交换机</font>**<font style="color:rgb(15, 17, 21);">，保证消息不丢失。</font>

### 故障情况 2

消息发到消息服务器后，服务器宕机了，导致内存中消息丢失，解决方案是：**将消息持久化到硬盘上。**

### 故障情况 3

消息发到消息服务器了，消息服务器也没有宕机，但是消费端在消费的时候出现异常了。导致消息没有成功消费，解决方案是：

1. **<font style="color:rgb(15, 17, 21);">成功则确认</font>**<font style="color:rgb(15, 17, 21);">：处理成功时消费端返回确认(ACK)，消息服务器删除消息。</font>
2. **<font style="color:rgb(15, 17, 21);">失败则拒收</font>**<font style="color:rgb(15, 17, 21);">：处理失败时消费端返回(NACK)，消息可以重新入队等待再次消费。（这属于消费端的重试机制）</font>

## <font style="color:rgb(15, 17, 21);">解决故障情况 1 的具体实践</font>

### 方案 1：生产端确认机制

\*\*第一步：\*\*创建生产端的 SpringBoot 项目 <code>**producer-confirm**</code>，引入依赖。操作和之前相同。

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-amqp</artifactId>
    </dependency>
    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <optional>true</optional>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-test</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>
```

**第二步：**在 `application.yml`中启用生产端确认机制。重点关注以下**<font style="color:#DF2A3F;">两个配置</font>**。

```yaml
spring:
  rabbitmq:
    host: localhost
    port: 5672
    username: admin
    password: 123456
    virtual-host: /
    publisher-confirm-type: correlated # 启用交换机的确认
    publisher-returns: true # 启用队列的确认
```

\*\*第三步：\*\*编写配置类，配置类中编写交换机的回调和队列的回调。（**对方收到还是没有收到，我们生产端是不知道的，只能编写回调，等着别人通知咱。**）

```java
package com.jkweilai.mq.config;

import org.springframework.amqp.core.ReturnedMessage;
import org.springframework.amqp.rabbit.connection.CorrelationData;
import org.springframework.amqp.rabbit.core.RabbitTemplate;
import org.springframework.context.annotation.Configuration;

@Configuration
public class ProducerAckConfig implements RabbitTemplate.ConfirmCallback, RabbitTemplate.ReturnsCallback {

    // 消息是否发送到交换机的回调。发送成功或失败，这个回调都会执行。
    // correlationData：消息的"身份证"，用来匹配哪条消息被确认了（你在发送消息时没有设置关联数据时，它是null）
    // ack：投递结果（true=成功，false=失败）
    // cause: 失败原因（成功时为null）
    @Override
    public void confirm(CorrelationData correlationData, boolean ack, String cause) {
        System.out.println("交换机 correlationData：" + correlationData);
        System.out.println("交换机 ack：" + ack);
        System.out.println("交换机 cause：" + cause);
    }

    // 消息是否发送到队列的回调。发送失败，这个回调才会执行。（发送成功，回调不执行。）
    // ReturnedMessage returned - 消息投递失败的完整返回信息包
    @Override
    public void returnedMessage(ReturnedMessage returned) {
        System.out.println("队列 消息主题：" +  new String(returned.getMessage().getBody()));
        System.out.println("队列 应答码：" + returned.getReplyCode());
        System.out.println("队列 应答描述：" + returned.getReplyText());
        System.out.println("队列 对应的交换机：" + returned.getExchange());
        System.out.println("队列 对应的路由键：" + returned.getRoutingKey());
    }
}

```

\*\*第四步：\*\*将回调函数注册到 `RabbitTemplate`对象中。

```java
package com.jkweilai.mq.config;

import jakarta.annotation.PostConstruct;
import org.springframework.amqp.core.ReturnedMessage;
import org.springframework.amqp.rabbit.connection.CorrelationData;
import org.springframework.amqp.rabbit.core.RabbitTemplate;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.annotation.Configuration;

@Configuration
public class ProducerAckConfig implements RabbitTemplate.ConfirmCallback, RabbitTemplate.ReturnsCallback {

    // =====================这段代码是将回调注册到RabbitTemplate===============================
    @Autowired
    private RabbitTemplate rabbitTemplate;

    // 这个注解的作用是：构造方法执行后立即执行该方法。JDK内置注解。
    @PostConstruct
    public void init() {
        rabbitTemplate.setConfirmCallback(this);
        rabbitTemplate.setReturnsCallback(this);
    }
    // =====================这段代码是将回调注册到RabbitTemplate===============================




    // 消息是否发送到交换机的回调。发送成功或失败，这个回调都会执行。
    // correlationData：消息的"身份证"，用来匹配哪条消息被确认了（你在发送消息时没有设置关联数据时，它是null）
    // ack：投递结果（true=成功，false=失败）
    // cause: 失败原因（成功时为null）
    @Override
    public void confirm(CorrelationData correlationData, boolean ack, String cause) {
        System.out.println("交换机 correlationData：" + correlationData);
        System.out.println("交换机 ack：" + ack);
        System.out.println("交换机 cause：" + cause);
    }

    // 消息是否发送到队列的回调。发送失败，这个回调才会执行。（发送成功，回调不执行。）
    // ReturnedMessage returned - 消息投递失败的完整返回信息包
    @Override
    public void returnedMessage(ReturnedMessage returned) {
        System.out.println("队列 消息主题：" + new String(returned.getMessage().getBody()));
        System.out.println("队列 应答码：" + returned.getReplyCode());
        System.out.println("队列 应答描述：" + returned.getReplyText());
        System.out.println("队列 对应的交换机：" + returned.getExchange());
        System.out.println("队列 对应的路由键：" + returned.getRoutingKey());
    }
}

```

\*\*第五步：\*\*编写测试程序，发送消息。分别演示三种情况：（1）一切正常的情况。（2）交换机名字写错的情况。（3）队列名字写错的情况。观察回调的执行情况。

```java
package com.jkweilai.mq;

import org.junit.jupiter.api.Test;
import org.springframework.amqp.rabbit.core.RabbitTemplate;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;

@SpringBootTest
class ProducerConfirmApplicationTests {

    @Autowired
    private RabbitTemplate rabbitTemplate;

    // 交换机名称
    public static final String EXCHANGE_NAME = "exchange.direct.order";
    // 路由键
    public static final String ROUTING_KEY = "order";

    @Test
    void test01() {
        // 测试到交换机和队列都成功的情况
        //rabbitTemplate.convertAndSend(EXCHANGE_NAME, ROUTING_KEY, "hello rabbit!");
        // 测试发送到交换机失败
        //rabbitTemplate.convertAndSend(EXCHANGE_NAME + "error", ROUTING_KEY, "hello rabbit!");
        // 测试发送到队列失败
        rabbitTemplate.convertAndSend(EXCHANGE_NAME, ROUTING_KEY + "error", "hello rabbit!");
    }
}

```

三种情况的测试结果：

都成功：

![1763880929607-9a4951f8-2724-4ebe-b81a-fbb2fa4bcbc6.png](./img/ptU2JrWuxXY7z7ZK/1763880929607-9a4951f8-2724-4ebe-b81a-fbb2fa4bcbc6-018878.png)

到达交换机失败：

![1763880972864-133eb971-577e-4717-9575-153c66e73e0a.png](./img/ptU2JrWuxXY7z7ZK/1763880972864-133eb971-577e-4717-9575-153c66e73e0a-966578.png)

到达队列失败：

![1763880998739-f9ceee06-4aa8-46af-938e-5bd637bcbb5d.png](./img/ptU2JrWuxXY7z7ZK/1763880998739-f9ceee06-4aa8-46af-938e-5bd637bcbb5d-643770.png)

### 方案 2：启用备用交换机（使用较少）

**注意：测试代码我们使用 SpringBoot 第一次集成 RabbitMQ 的案例。**

![1763882982507-a8195421-f2d2-4760-aa67-6e903afc8505.png](./img/ptU2JrWuxXY7z7ZK/1763882982507-a8195421-f2d2-4760-aa67-6e903afc8505-054447.png)

启用备用交换机原理：消息到达目标交换机，目标交换机绑定队列时失败，启用备用交换机， 备用交换机会将消息绑定到其他队列，消费者端一般的消费方式为：**<font style="color:#DF2A3F;">记录日志/告警</font>**（通知运维人员/开发人员等）。

**实现步骤如下：**

**第一步：**创建备用交换机。（注意：备用交换机的类型必须选择 **Fanout**，因为**主交换机**将消息发到**备用交换机**的时候**没有带路由键**，因此备用交换机只能以广播形式将消息发送到其他队列）

![1763881859296-34de893a-8cce-471c-a1ce-bcf459f9982b.png](./img/ptU2JrWuxXY7z7ZK/1763881859296-34de893a-8cce-471c-a1ce-bcf459f9982b-346219.png)

**第二步：**创建和备用交换机绑定的**队列**。

![1763881969089-81309191-dbf0-422e-8004-d0849ab609db.png](./img/ptU2JrWuxXY7z7ZK/1763881969089-81309191-dbf0-422e-8004-d0849ab609db-742233.png)

\*\*第三步：\*\*备用交换机绑定新建的队列（**不需要指定路由键，因为该交换机类型是 Fanout**）

![1763882192756-28c0527d-5c8c-4bf4-a6a2-6b3eb51ca8ca.png](./img/ptU2JrWuxXY7z7ZK/1763882192756-28c0527d-5c8c-4bf4-a6a2-6b3eb51ca8ca-800968.png)

\*\*第四步：\*\*目标交换机绑定备用交换机

没有提供修改功能，只能删除目标交换机，重新创建新的目标交换机，然后将目标交换机和备用交换机进行绑定。

**删除目标交换机：**

![1763883298691-5fcc36e2-d036-447c-8b07-9b86a34c0c34.png](./img/ptU2JrWuxXY7z7ZK/1763883298691-5fcc36e2-d036-447c-8b07-9b86a34c0c34-915512.png)

**新建目标交换机时绑定备用交换机：**

![1763883450499-f5433ee4-74cd-4f53-9c2c-406c2de19d5b.png](./img/ptU2JrWuxXY7z7ZK/1763883450499-f5433ee4-74cd-4f53-9c2c-406c2de19d5b-406496.png)

\*\*第五步：\*\*目标队列 `queue.order` 重新绑定路由键

![1763884014006-e9c321a9-c52a-4b22-891c-9568d72e2733.png](./img/ptU2JrWuxXY7z7ZK/1763884014006-e9c321a9-c52a-4b22-891c-9568d72e2733-169710.png)

\*\*第六步：\*\*测试

1. 运行我们 SpringBoot 集成 RabbitMQ 的第一个案例的消费端程序。再运行生产端的程序，看看正常情况下，消费端是否能够收到消息。

![1763884414893-24467c3a-e672-4ee6-98cf-9506cb6b3f0b.png](./img/ptU2JrWuxXY7z7ZK/1763884414893-24467c3a-e672-4ee6-98cf-9506cb6b3f0b-411847.png)

2. 接下来将生产端发送消息的代码中路由键修改一下，让路由键不存在，看看备用交换机和备用队列是否能够正常起作用。

![1763884449317-8f601b3a-9274-477e-81d4-889ff08e318b.png](./img/ptU2JrWuxXY7z7ZK/1763884449317-8f601b3a-9274-477e-81d4-889ff08e318b-030432.png)

![1763884522053-9e749943-987e-422e-a3be-3c30e88efba5.png](./img/ptU2JrWuxXY7z7ZK/1763884522053-9e749943-987e-422e-a3be-3c30e88efba5-054185.png)

## 解决故障情况 2 的具体实践

当消息服务器宕机后，保存在内存当中的消息会丢失，可以将消息进行持久化，这样服务器宕机，消息就不会丢失了。

好消息：对于 SpringBoot 项目集成 RabbitMQ，默认消息就是支持持久化的，比如我们编写这样一段生产者发送消息的代码：

```java
@SpringBootTest
class SpringbootRabbitmqProducerApplicationTests {
    @Resource
    private RabbitTemplate rabbitTemplate;
    @Test
    void test01() {
        rabbitTemplate.convertAndSend("exchange.direct.order", "order", "hello rabbit mq!!!");
    }
}
```

执行测试程序，完成消息的发送，接下来，我们从 web 管理界面上可以看到下图效果：

![1770631688431-6990d3c1-7bd4-4add-a80c-fd0769e0ae64.png](./img/ptU2JrWuxXY7z7ZK/1770631688431-6990d3c1-7bd4-4add-a80c-fd0769e0ae64-368020.png)

## 解决故障情况 3 的具体实践

消费端在消费的过程中如果**出现了异常**表示**消费失败**，如果**没有出现异常**表示**消费成功**。

消费成功，返回 ACK，消息队列将消息删除。

消费失败，返回 NACK，消费端可以选择：\*\*将消息重新放回队列再次消费 \*\*或 **发出告警信息**。

**实现步骤如下：**

\*\*第一步：\*\*创建 SpringBoot 项目 `consumer-confirm`，引入依赖：

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-amqp</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
</dependencies>
```

\*\*第二步：\*\*编写 yml 配置文件（**添加一项重要的配置**）

```yaml
spring:
  rabbitmq:
    host: localhost
    port: 5672
    username: admin
    password: 123456
    virtual-host: /
    listener:
      simple:
        acknowledge-mode: manual # 把消息确认默认修改为手动确认
```

**<font style="color:rgb(15, 17, 21);">不设置</font>\*\*\*\*<font style="color:rgb(15, 17, 21);"> </font>**<code>**<font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">acknowledge-mode: manual</font>**</code>**<font style="color:rgb(15, 17, 21);"> </font>\*\*\*\*<font style="color:rgb(15, 17, 21);">的后果就是：</font>**

* <font style="color:rgb(15, 17, 21);">Spring Boot 会自动管理消息确认</font>
* <font style="color:rgb(15, 17, 21);">方法正常完成 →</font><font style="color:rgb(15, 17, 21);"> </font>**<font style="color:rgb(15, 17, 21);">自动ACK</font>**<font style="color:rgb(15, 17, 21);">（消息被删除）</font>
* <font style="color:rgb(15, 17, 21);">方法抛出异常 →</font><font style="color:rgb(15, 17, 21);"> </font>**<font style="color:rgb(15, 17, 21);">自动NACK</font>**<font style="color:rgb(15, 17, 21);">（消息重新入队或进入死信）</font>

<font style="color:rgb(15, 17, 21);">手动模式让你对消息确认有完全的控制权，适合需要精确控制重试逻辑的业务场景。</font>

<font style="color:rgb(15, 17, 21);"></font>

\*\*第三步：\*\*编写消费端的监听程序（**核心代码**）

```java
package com.jkweilai.mq.listener;

import com.rabbitmq.client.Channel;
import org.springframework.amqp.core.Message;
import org.springframework.amqp.rabbit.annotation.RabbitListener;
import org.springframework.stereotype.Component;

import java.io.IOException;

@Component
public class MyMessageListener {

    public static final String QUEUE_NAME = "queue.order";

    @RabbitListener(queues = {QUEUE_NAME})
    public void processMessage(String dataString, Message message, Channel channel) throws IOException {
        // false：表示该消失是首次投递的消息。
        // true：表示该消息不是首次投递的消息，已经重试过了。
        Boolean redelivered = message.getMessageProperties().getRedelivered();
        // 通过 message 获取 deliveryTag（可以看做是消息的唯一标识：身份证号）
        // 队列要用这个身份证号，队列根据身份证号获取该消息，进行后续操作（例如：删除消息）。
        long deliveryTag = message.getMessageProperties().getDeliveryTag();
        try {
            System.out.println("消费端收到消息:" + dataString + "，正在处理消息，处理核心业务.....");
            // 返回ACK的操作
            // 第一个参数是：消息的唯一标识。
            // 第二个参数是multiple：true表示支持多项操作。false表示不支持多项操作。啥意思？
            // 返回ACK后，消息队列会删除消息
            // 如果multiple为true表示将当前消息以及小于deliveryTag的消息都删除。
            // 如果multiple为false表示只将当前消息删除。（多数情况设置为false。）
            channel.basicAck(deliveryTag, false);
        } catch (Exception e) {
            // 出现异常就代表消费失败了。
            // 返回NACK的操作
            if(redelivered){
                // 告警或通知运维等人员
                System.out.println("你已经重试过一次了，还是失败，我给运维人员打电话吧！！！");
                channel.basicNack(deliveryTag, false, false);
            }else{
                // 返回队列重新消费。（由于你是第一次，再给你一次重试的机会）
                System.out.println("看在你是初犯，给你一次重试的机会。");
                channel.basicNack(deliveryTag, false, true);
            }
        }
    }
}

```

\*\*第四步：\*\*启动消费端，然后打开 web 管理界面，手动在管理界面上找到对应的交换机 <code>**<font style="color:black;">exchange.direct.order</font>**</code> 发消息给 <code>**queue.order**</code> <font style="color:#080808;background-color:#ffffff;">队列。</font>

![1763890838372-a73a132c-d76d-4a38-b629-4ef279ae8405.png](./img/ptU2JrWuxXY7z7ZK/1763890838372-a73a132c-d76d-4a38-b629-4ef279ae8405-903534.png)

当 `try`语句块中没有发生异常时，消息能够正常消费：

![1763890858805-5cbedca3-50e0-47e8-9c9a-68aa07cf1f74.png](./img/ptU2JrWuxXY7z7ZK/1763890858805-5cbedca3-50e0-47e8-9c9a-68aa07cf1f74-311507.png)

当 `try`语句块中发生异常时（**在代码中模拟异常**），消息不能正常消费，但如果是第一次发消息，会给一次机会重试，重试之后还是失败，则告警：

模拟异常：

![1763890900797-4d206369-ca3c-41b0-81a7-fca3b0a1c5f5.png](./img/ptU2JrWuxXY7z7ZK/1763890900797-4d206369-ca3c-41b0-81a7-fca3b0a1c5f5-171328.png)

在 web 管理界面发消息，观察控制台：

![1763890997441-550d229b-506c-461b-b5f7-6b30d8135196.png](./img/ptU2JrWuxXY7z7ZK/1763890997441-550d229b-506c-461b-b5f7-6b30d8135196-325143.png)

## 总结

要想达到消息的可靠性传递，通常需要以上三种解决方法同时协作才行。绝非一个解决办法就能保证的。

# 消费端限流

并发量比较大的时候，如果消费端一次性将所有消息从消息队列中取出，消费端处理起来压力必然很大。我们可以启用消费端限流，让消费端慢慢从队列中消费，达到削峰填谷的效果。

## 当不启用限流时

我们找到生产端，让生产端发 100 条消息到队列，用 SpringBoot 集成 RabbitMQ 的第一个案例中的生产端，编写测试代码：

```java
@Test
public void test02(){
    for (int i = 1; i <= 100; i++) {
        rabbitTemplate.convertAndSend(EXCHANGE_NAME, ROUTING_KEY, "hello rabbit" + i);
    } 
}
```

运行测试程序，观察 web 管理界面 `queue.order`队列：

![1763892303223-4730975f-4b86-4ea0-99b1-d16e301a5b40.png](./img/ptU2JrWuxXY7z7ZK/1763892303223-4730975f-4b86-4ea0-99b1-d16e301a5b40-069279.png)

在 `consumer_confirm`项目中再编写一个新的消费端的监听，代码如下：

```java
@RabbitListener(queues = {QUEUE_NAME})
public void processMessagePrefetch(String dataString, Message message, Channel channel) throws IOException {
    try {
        TimeUnit.SECONDS.sleep(1);
    } catch (InterruptedException e) {
        throw new RuntimeException(e);
    }
    System.out.println("消费端接收到消息：" + dataString);
    channel.basicAck(message.getMessageProperties().getDeliveryTag(), false);
}
```

启动消费端，打开 web 管理界面，看看是不是 100 瞬间变成 0：

![1763892565191-caaf4ded-665d-4f19-a27a-ed000512ea8f.png](./img/ptU2JrWuxXY7z7ZK/1763892565191-caaf4ded-665d-4f19-a27a-ed000512ea8f-748889.png)

![1763892577218-0c1e3171-ade4-4a03-945c-f48d1865f2f7.png](./img/ptU2JrWuxXY7z7ZK/1763892577218-0c1e3171-ade4-4a03-945c-f48d1865f2f7-127357.png)

## 当启用限流时

在消费端的 `application.yml`中启用限流，一次少取，配置如下：

```yaml
spring:
  rabbitmq:
    host: localhost
    port: 5672
    username: admin
    password: 123456
    virtual-host: /
    listener:
      simple:
        acknowledge-mode: manual # 把消息确认默认修改为手动确认
        prefetch: 1 # 消费端一次取一条进行消费
```

再重新执行生产端，发送 100 条消息到队列：

![1763893871565-ec0f6230-3217-48a5-b629-9b16e91da6d4.png](./img/ptU2JrWuxXY7z7ZK/1763893871565-ec0f6230-3217-48a5-b629-9b16e91da6d4-782890.png)

5 秒后刷新页面：达到了 1 秒取一条消息进行消费。

![1763893886496-1b425458-c246-41ae-b5ae-d09723deb681.png](./img/ptU2JrWuxXY7z7ZK/1763893886496-1b425458-c246-41ae-b5ae-d09723deb681-049305.png)

## 一次取少量和一次取大量的区别

![1763893247044-24882f77-627c-4732-917b-6d3393b3c2d7.png](./img/ptU2JrWuxXY7z7ZK/1763893247044-24882f77-627c-4732-917b-6d3393b3c2d7-154148.png)

# 消息超时机制

消息在消息队列里放的时间太长，会导致消息队列内存耗尽，消息超时机制就是来解决这个问题的。

消息超时会被自动删除。

**可以从两个层面设置消息的超时机制：**

1. （类似于全局设置）设置消息队列的超时时间，这种方式将作用于消息队列当中的所有消息。（不是队列的超时时间，是队列中**所有消息**的超时时间。）
2. （类似于局部设置）通过代码设置某个消息的超时时间。

如果同时设置，以时间短的为准。

## 设置队列的超时时间

在 web 界面操作：

1. 创建交换机：`exchange.timeout`

![1763896968333-b865fd9d-d7aa-4426-a557-0ba25cef4aa1.png](./img/ptU2JrWuxXY7z7ZK/1763896968333-b865fd9d-d7aa-4426-a557-0ba25cef4aa1-700947.png)

2. 创建队列：`queue.timeout`

![1763897083238-885377f0-be73-47c7-ab23-72609e03639d.png](./img/ptU2JrWuxXY7z7ZK/1763897083238-885377f0-be73-47c7-ab23-72609e03639d-772589.png)

3. 配置路由键，绑定交换机和队列：`routing.key.timeout`

![1763897154516-58ab64b5-6e6c-40f3-87d4-7167889c25da.png](./img/ptU2JrWuxXY7z7ZK/1763897154516-58ab64b5-6e6c-40f3-87d4-7167889c25da-433067.png)

\*\*在 \*\*<code>**producer_confirm**</code>**项目中编写测试代码，生产端发送 100 条消息到队列，看看超时之后，消息是否全部删除：**

```java
public static final String EXCHANGE_TIMEOUT = "exchange.timeout";
public static final String ROUTING_KEY_TIMEOUT = "routing.key.timeout";
@Test
void test02() {
    for (int i = 0; i < 100; i++) {
        rabbitTemplate.convertAndSend(EXCHANGE_TIMEOUT, ROUTING_KEY_TIMEOUT, "hello rabbit " + i);
    }
}
```

运行测试程序，观察 web 管理界面：

![1763897508094-4be978e4-dbe3-4837-8be9-056f1caf4061.png](./img/ptU2JrWuxXY7z7ZK/1763897508094-4be978e4-dbe3-4837-8be9-056f1caf4061-205682.png)

10 秒超时后：

![1763897515548-9783d76a-c5f4-4734-a70a-5319e7a482cc.png](./img/ptU2JrWuxXY7z7ZK/1763897515548-9783d76a-c5f4-4734-a70a-5319e7a482cc-494494.png)

## 通过代码设置某条消息的超时时间

\*\*在 **<code>**producer_confirm**</code>**项目中编写测试代码，生产端发送 1 条****<font style="color:#DF2A3F;">设置了超时时间</font>\*\***的消息到队列，看看超时之后，消息是否全部删除：**

```java
@Test
void test03() {
    // 创建消息后处理器，这也是一个回调
    MessagePostProcessor messagePostProcessor = message -> {
        // 设置当前消息的超时时间为7秒
        message.getMessageProperties().setExpiration("7000");
        return message;
    };
    // 发送消息（记得将上面的消息后处理对象传到下面方法的末尾参数位置上）
    rabbitTemplate.convertAndSend(EXCHANGE_TIMEOUT, ROUTING_KEY_TIMEOUT, "hello rabbit", messagePostProcessor);
}
```

运行测试，看看 7 秒后该消息是否自动删除。

# 死信与死信队列

## 什么是死信

**<font style="color:rgb(15, 17, 21);">死信就是"屡次处理失败"或"无家可归"的消息，被系统打入"冷宫"单独处理。</font>**

## <font style="color:rgb(15, 17, 21);">导致死信的原因</font>

**<font style="color:rgb(15, 17, 21);">导致死信的原因有三个：</font>**

**<font style="color:rgb(15, 17, 21);">第一个：消息被拒绝且不重新入队</font>**

```java
// 返回NACK，并且第三个参数为false，不再重新入队。
channel.basicNack(deliveryTag, false, false); 
```

**<font style="color:rgb(15, 17, 21);">第二个：消息在队列中存活时间超限（TTL到期）</font>**

**<font style="color:rgb(15, 17, 21);">第三个：队列达到最大长度限制：</font>**<font style="color:rgb(15, 17, 21);">当队列已满，新消息进入时会挤掉最早的消息，被挤掉的消息就成为死信</font>

## <font style="color:rgb(15, 17, 21);">死信的处理方式</font>

死信处理方式通常包括以下三种：

1. **丢弃**：不重要的消息直接丢弃，不做处理。
2. **入库**：把死信写到数据库，以后再处理。
3. **监听**：配置死信队列，死信后会自动进入死信队列，设置消费端监听死信队列，做后续处理。（生产环境首选）

## 测试环境准备

### 创建死信交换机和死信队列

和创建正常交换机和正常队列没有区别。

**创建死信交换机**：`exchange.dead.letter.video`

**创建死信队列**：`queue.dead.letter.video`

**绑定路由键**：`routing.key.dead.letter`

### 创建正常交换机和正常队列

**创建正常交换机**：`exchange.normal.video`

**创建正常队列**：`queue.normal.video`

![1763963759632-23436d76-c3a0-4010-8b9f-bc24154b924c.png](./img/ptU2JrWuxXY7z7ZK/1763963759632-23436d76-c3a0-4010-8b9f-bc24154b924c-518812.png)

**绑定路由键**：`routing.key.normal`

## 死信第一种情况：消费端拒收

生产端的代码不用写，直接在 **web 界面中发消息**。

消费者端写两个监听。一个监听正常队列。一个监听死信队列。

\*\*找到 \*\*<code>**consumer_confirm**</code>\*\*项目中的 \*\*<code>**MyMessageListener**</code>**类。编写两个监听**。

**监听正常队列：**

```java
// 常量
public static final String QUEUE_NORMAL = "queue.normal.video";
// 监听正常队列
@RabbitListener(queues = {QUEUE_NORMAL})
public void processMessageNormal(String dataString, Message message, Channel channel) throws IOException {
    // 消费端拒收消息（拒收正常队列发过来的消息。看看消息会不会到死信队列）
    System.out.println("消息接收到了，但是我拒绝了");
    //channel.basicNack(message.getMessageProperties().getDeliveryTag(), false, false);
    // 或者也可以调用 basicReject 方法。可以少写一个参数。
    channel.basicReject(message.getMessageProperties().getDeliveryTag(), false);
}
```

**监听死信队列：**

```java
// 常量
public static final String QUEUE_DEAD_LETTER = "queue.dead.letter.video";
// 监听死信队列
@RabbitListener(queues = {QUEUE_DEAD_LETTER})
public void processMessageDead(String dataString, Message message, Channel channel) throws IOException {
    System.out.println("我是监听死信的，我接收到了死信：" + dataString);
    channel.basicAck(message.getMessageProperties().getDeliveryTag(), false);
}
```

在 Web 管理界面向**正常队列**发送消息（**在交换机页面**，通过交换机 `exchange.normal.video`+ 路由键 `routing.key.normal`发送消息）

![1763976041206-e73fee77-2a66-48b1-9cee-fc30c68ee481.png](./img/ptU2JrWuxXY7z7ZK/1763976041206-e73fee77-2a66-48b1-9cee-fc30c68ee481-904431.png)

**生产端发送消息后，查看控制台：**

![1763976083987-9786fe0e-4468-4a0d-b34b-1316cfa36512.png](./img/ptU2JrWuxXY7z7ZK/1763976083987-9786fe0e-4468-4a0d-b34b-1316cfa36512-041437.png)

**大家要明白**，我们现在编写这个程序的目的是什么？其实主要测试目的有两个：

\*\*第一个：\*\*消息是不是变成死信了。

\*\*第二个：\*\*消息变成死信之后是否进入了死信队列。

## 死信第二种和第三种情况：消息超时/消息超过最大容量

注意：先将消费端的程序停掉。

我们用生产端的代码，发送 20 条消息到队列。队列的最大容量是 10，并且等待 10 秒后，看看会不会有 20 条消息进入死信队列。

为什么死信队列中应该有 20 条呢？这是因为最初发送了 20 条，其中 10 条是溢出的，剩下那 10 条在队列中最终也会超时，所以死信队列中应该有 20 条。

\*\*找到 \*\*<code>**producer_confirm**</code>**项目**，找到测试类，编写测试方法，发送 20 条消息：（**记得把消费端的程序先停掉**）

```java
public static final String EXCHANGE_NORMAL = "exchange.normal.video";
public static final String ROUTING_KEY_NORMAL = "routing.key.normal";

@Test
public void test04(){
    for (int i = 1; i <= 20; i++) {
        rabbitTemplate.convertAndSend(EXCHANGE_NORMAL, ROUTING_KEY_NORMAL, "hello rabbit " + i);
    }
}
```

通过 Web 管理界面可以看到，最初是有 10 条（为什么 10 条，队列最多放 10 条），一会超时之后变成 0 条。最终 20 条都放到了死信队列。

此时启动死信队列的监听，就是我们在验证第一种情况时编写的监听死信队列的代码，结果如下：

![1763977143487-5ae3cf22-3535-4629-be3d-b4167c3f0d6b.png](./img/ptU2JrWuxXY7z7ZK/1763977143487-5ae3cf22-3535-4629-be3d-b4167c3f0d6b-801979.png)

# 延迟队列

**<font style="color:rgb(15, 17, 21);">延迟队列就是让消息在指定的延迟时间之后才被消费的特殊队列。</font>**

**<font style="color:rgb(15, 17, 21);"></font>**

**<font style="color:rgb(15, 17, 21);">在电商平台上，用户下单之后，会显示：请在多长时间内支付。这个机制实现有多种方案，但其中有一种方案就是：采用延迟队列来完成。</font>**

**<font style="color:rgb(15, 17, 21);"></font>**

## <font style="color:rgb(15, 17, 21);">实现延迟队列的第一种方案</font>

设置消息的超时时间，然后监听死信队列。（不监听正常队列，而是监听死信队列。）

等时间一到，消息就会从正常队列发送到死信队列。当死信队列的监听收到消息则表示时间已到。

这种方式就不需要演示了，上面我们刚测试过。

## 实现延迟队列的第二种方案：使用 RabbitMQ 的插件

### 安装插件

```shell
# 进入容器（建立在我们大健康项目的基础之上的哈。）
docker exec -it mq bash

# 容器内安装wget命令
apt-get update && apt-get install -y wget

# 下载延迟插件（在容器内）
wget https://github.com/rabbitmq/rabbitmq-delayed-message-exchange/releases/download/v3.13.0/rabbitmq_delayed_message_exchange-3.13.0.ez

# 复制到插件目录
cp rabbitmq_delayed_message_exchange-3.13.0.ez /opt/rabbitmq/plugins/

# 启用插件
rabbitmq-plugins enable rabbitmq_delayed_message_exchange

# 退出并重启容器
exit
docker restart mq
```

怎么验证插件安装成功了呢？通过 web 管理界面查看，如果创建交换机时，下拉列表有下图的选项，表示安装成功：

![1763993700616-8862f377-0063-4117-bc4f-5ccf47e1d991.png](./img/ptU2JrWuxXY7z7ZK/1763993700616-8862f377-0063-4117-bc4f-5ccf47e1d991-205173.png)

另外，也可以通过以下方式查看：

![1763993772275-f5d9cf02-b359-4c56-96e0-aeeb48a26b3f.png](./img/ptU2JrWuxXY7z7ZK/1763993772275-f5d9cf02-b359-4c56-96e0-aeeb48a26b3f-884945.png)

![1763993793115-875830a9-3bf9-49f8-b4e3-b9774831f7c8.png](./img/ptU2JrWuxXY7z7ZK/1763993793115-875830a9-3bf9-49f8-b4e3-b9774831f7c8-077130.png)

`Advanced`点开之后，往下拉：

![1763993811204-c29d69d5-873a-4196-8347-a2e46d5196a2.png](./img/ptU2JrWuxXY7z7ZK/1763993811204-c29d69d5-873a-4196-8347-a2e46d5196a2-029494.png)

### 创建交换机 队列 绑定路由键

\*\*创建交换机：\*\*和之前不一样，注意看。交换机的名字 `exchange.delay`，参数 `x-delayed-type`，参数值：`direct`。

![1763994138688-69388b15-e73f-40a4-93f0-85b232a73c6f.png](./img/ptU2JrWuxXY7z7ZK/1763994138688-69388b15-e73f-40a4-93f0-85b232a73c6f-479837.png)

\*\*创建队列：\*\*队列名字 `queue.delay`

**队列绑定路由键**：`routing.key.delay`

### 编写测试程序

**编写生产端的测试程序**，写到这个项目中吧：

![1763994801041-5348ae8d-103f-4a47-a163-ddbe622f5b09.png](./img/ptU2JrWuxXY7z7ZK/1763994801041-5348ae8d-103f-4a47-a163-ddbe622f5b09-267288.png)

```java
public static final String EXCHANGE_DELAY = "exchange.delay";
public static final String ROUTING_KEY_DELAY = "routing.key.delay";
@Test
public void test(){
    // 消息后处理器中设置延迟时间
    MessagePostProcessor postProcessor = message -> {
        message.getMessageProperties().setHeader("x-delay", 10000);
        return message;
    };

    rabbitTemplate.convertAndSend(
            EXCHANGE_DELAY,
            ROUTING_KEY_DELAY,
            "一条延迟10秒的消息：" + new SimpleDateFormat("HH:mm:ss").format(new Date()),
            postProcessor);
}
```

**编写消费端监听代码**，写到这个项目中吧：

![1763994811534-5d8fe189-ab29-450e-8580-9f7fd8309bf2.png](./img/ptU2JrWuxXY7z7ZK/1763994811534-5d8fe189-ab29-450e-8580-9f7fd8309bf2-964586.png)

```java
// 常量
public static final String QUEUE_DELAY =  "queue.delay";
// 监听延迟队列
@RabbitListener(queues = {QUEUE_DELAY})
public void processMessageDelay(String dataString, Message message, Channel channel) throws IOException {
    System.out.println(dataString);
    System.out.println("系统当前时间：" + new SimpleDateFormat("HH:mm:ss").format(new Date()));
    channel.basicAck(message.getMessageProperties().getDeliveryTag(), false);
}
```

\*\*测试：\*\*先启动消费端监听程序，再启动生产端发送消息。

![1763995296320-2b866780-b1a6-4a64-a497-68560368afb0.png](./img/ptU2JrWuxXY7z7ZK/1763995296320-2b866780-b1a6-4a64-a497-68560368afb0-877822.png)

使用这种方式比之前的死信队列要好很多。

# 事务消息

在 RabbitMQ 中，使用 Java 客户端发消息的时候，在**同一个业务流程**当中，如何保证消息要么都成功发送，要么都不发送（只要有一条发失败了，就都不发送）。可以使用 RabbitMQ 提供的事务机制。

## RabbitMQ 事务的实现原理

```java
// 实际的事务操作序列
channel.txSelect();    // 开启事务

channel.basicPublish(); // 发送消息1 - 消息立即到达RabbitMQ服务器（但消费者不可见）
channel.basicPublish(); // 发送消息2 - 消息立即到达RabbitMQ服务器（但消费者不可见）

channel.txCommit();    // 提交事务 - 让消息对消费者可见

// 或者
channel.txRollback();  // 回滚事务 - 服务器丢弃已接收的消息
```

## 测试事务消息

创建一个新的 SpringBoot 项目，并引入 `RabbitMQ`的依赖。

### 编写配置类

```java
package com.jkweilai.tx.config;

import org.springframework.amqp.rabbit.connection.CachingConnectionFactory;
import org.springframework.amqp.rabbit.core.RabbitTemplate;
import org.springframework.amqp.rabbit.transaction.RabbitTransactionManager;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class RabbitConfig {

    // Rabbit专用事务管理器，交给Spring IoC容器
    @Bean
    public RabbitTransactionManager transactionManager(CachingConnectionFactory connectionFactory) {
        return new RabbitTransactionManager(connectionFactory);
    }
    
    @Bean
    public RabbitTemplate rabbitTemplate(CachingConnectionFactory connectionFactory) {
        RabbitTemplate rabbitTemplate = new RabbitTemplate(connectionFactory);
        // 重要设置
        rabbitTemplate.setChannelTransacted(true);
        return rabbitTemplate;
    }
}

```

**<font style="color:rgb(15, 17, 21);">这个配置类的作用是：启用 RabbitMQ 的事务支持，让 RabbitTemplate 的操作能够参与到 Spring 的事务管理中。</font>**

<font style="color:rgb(15, 17, 21);">简单说就是：</font>**<font style="color:rgb(15, 17, 21);">让 RabbitMQ 消息发送支持 Spring 的</font>\*\*\*\*<font style="color:rgb(15, 17, 21);"> </font>**<code>**<font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">@Transactional</font>**</code>**<font style="color:rgb(15, 17, 21);"> </font>\*\*\*\*<font style="color:rgb(15, 17, 21);">事务控制。</font>**

<font style="color:rgb(15, 17, 21);">这样配置后，就可以在方法上使用 </font><code><font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">@Transactional</font></code><font style="color:rgb(15, 17, 21);">，其中的 RabbitMQ 消息发送就会在事务提交时一起提交，回滚时一起回滚。</font>

### <font style="color:rgb(15, 17, 21);">创建交换机 队列</font>

在 web 管理界面创建交换机：`exchange.tx`

创建队列：`queue.tx`

队列绑定路由键：`routing.key.tx`

### 编写测试程序发送消息

测试是否能够做到：成功后一起发送，或者失败后都不发送

```java
package com.jkweilai.tx;

import org.junit.jupiter.api.Test;
import org.springframework.amqp.rabbit.core.RabbitTemplate;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.annotation.Rollback;
import org.springframework.transaction.annotation.Transactional;

@SpringBootTest
class ProducerTxApplicationTests {

    @Autowired
    private RabbitTemplate rabbitTemplate;

    // 常量
    public static final String EXCHANGE_TX = "exchange.tx";
    public static final String ROUTING_KEY_TX = "routing.key.tx";

    // 先测试没有事务的情况
    @Test
    void test01() {
        rabbitTemplate.convertAndSend(EXCHANGE_TX, ROUTING_KEY_TX, "hello rabbit 1");
        System.out.println(10/0);
        rabbitTemplate.convertAndSend(EXCHANGE_TX, ROUTING_KEY_TX, "hello rabbit 2");
    }

    // 再测试有事务控制的情况
    @Test
    @Transactional
    @Rollback(true) // 手动回滚
    void test02() {
        rabbitTemplate.convertAndSend(EXCHANGE_TX, ROUTING_KEY_TX, "hello rabbit 1~");
        System.out.println(10/0);
        rabbitTemplate.convertAndSend(EXCHANGE_TX, ROUTING_KEY_TX, "hello rabbit 2~");
    }


    // 最终测试没有异常的情况，看看事务是否能够提交。
    @Test
    @Transactional
    @Rollback(false) // 在单元测试中，单元测试方法有一个特点：就算事务成功后，也不会提交，因此要在这里设置为 @Rollback(false)，表示事务成功后提交。
    void test03() {
        rabbitTemplate.convertAndSend(EXCHANGE_TX, ROUTING_KEY_TX, "hello rabbit 1~~");
        rabbitTemplate.convertAndSend(EXCHANGE_TX, ROUTING_KEY_TX, "hello rabbit 2~~");
    }

}
```

以上三个单元测试方法分别去执行，然后去 web 管理界面看数据是否和预期数据相同。

\*\*注意：对于单元测试类中的单元测试方法来说，使用 \*\*<code>**@Transactional**</code>\*\*注解时需要配合 \*\*<code>**@Rollback(true/false)**</code>\*\*注解使用，如果不是单元测试类，这个 \*\*<code>**@Rollback(true/false)**</code>**可以省略。**

# 惰性队列

## 什么是惰性队列？

<font style="color:rgb(15, 17, 21);">惰性队列会将消息直接存入磁盘，而非内存。只有当消费者来取消息时，才会将其从磁盘加载到内存中。</font>

## 它是如何工作的？

对于普通队列，RabbitMQ 会尽最大努力将消息保留在内存中，以追求极致的性能。只有当发布速度过快、内存告急时，或者触发了某些条件时，才会将消息刷到磁盘。

而**惰性队列的行为则完全相反**：

* **优先写到磁盘**：消息一进入队列，就会被写入磁盘。
* **读取时才加载到内存**：当消费者准备处理消息时，系统才会将消息从磁盘加载到内存，然后发送给消费者。

## 如何创建一个惰性队列？

**在声明队列时指定参数**（以 Java 客户端为例）：

```java
Map<String, Object> args = new HashMap<>();
args.put("queue-mode", "lazy");
channel.queueDeclare("my_lazy_queue", true, false, false, args);
```

SpringBoot 项目中怎么设置？

```java
@Configuration
public class RabbitMQConfig {
    
    // 在监听器中声明惰性队列
    @RabbitListener(bindings = @QueueBinding(
        value = @Queue(
            name = "my_lazy_queue",
            durable = "true",
            arguments = @Argument(name = "x-queue-mode", value = "lazy")
        ),
        exchange = @Exchange(name = "my_exchange", type = ExchangeTypes.DIRECT),
        key = "lazy.routing.key"
    ))
    public void handleLazyQueueMessage(String message) {
        System.out.println("Received from lazy queue: " + message);
    }
}
```

## 惰性队列的核心价值

1. **<font style="color:rgb(15, 17, 21);">防内存崩溃</font>**<font style="color:rgb(15, 17, 21);">\ </font><font style="color:rgb(15, 17, 21);">惰性队列将消息存于磁盘，不耗费内存，当然不存在内存崩溃的情况。</font>
2. **<font style="color:rgb(15, 17, 21);">支持海量堆积</font>**<font style="color:rgb(15, 17, 21);">\ </font><font style="color:rgb(15, 17, 21);">惰性队列可容纳数十亿条消息，适用于日志、报表等允许延迟的场景。</font>
3. **<font style="color:rgb(15, 17, 21);">更强持久化</font>**<font style="color:rgb(15, 17, 21);">\ </font><font style="color:rgb(15, 17, 21);">消息几乎同步写入磁盘，几乎不会丢失消息。</font>

## 惰性队列的缺点

天下没有免费的午餐，惰性队列的优点是以牺牲**性能**为代价的：

1. **更高的磁盘 I/O**：每次发布消息都需要进行磁盘写入操作，这比写入内存要慢得多。
2. **更高的消费延迟**：由于消费者每次获取消息都需要从磁盘读取，而不是直接从内存获取，所以消息的投递速率（吞吐量）会显著降低。

## 何时使用惰性队列？

| **特性** | **普通队列** | **惰性队列** |
| --- | --- | --- |
| **核心目标** | **性能、低延迟** | **稳定性、可靠性** |
| **消息存储** | 优先内存 | 优先磁盘 |
| **内存占用** | 高（消息堆积时危险） | 极低 |
| **吞吐量** | 高 | 较低 |
| **适用场景** | 实时处理、高吞吐、消息不积压 | 消息可能大量堆积、允许延迟、日志处理 |

**决策建议**：

* 如果你的场景是**实时交易、高并发、低延迟**，并且你确信消费者能及时处理消息，不会产生大量堆积，那么请使用**普通队列**。
* 如果你的场景是**日志收集、事件记录、任务队列**，并且可能因为消费者故障或处理速度慢导致消息大量积压，那么请使用**惰性队列**来保护你的 RabbitMQ 服务器免于内存崩溃。

简单来说，**惰性队列是你的“安全网”，它用性能换取了**\*\*<font style="color:#DF2A3F;">在面对不可预测的消息洪峰时</font>\*\***的系统稳定性。**

# 优先级队列

默认情况下，消息队列的特点是：FIFO 结构（先进先出），在某些特定业务场景中，我们可能需要某些消息先被消费，怎么办？消息可以设置优先级，优先级越高的消息，会**优先被消费**。

## 创建交换机 队列 绑定路由键

**创建交换机：**`exchange.priority`

**创建队列：**`queue.priority`

![1763990360324-f0fc0992-b4b8-4e79-9501-0ccb6c33848d.png](./img/ptU2JrWuxXY7z7ZK/1763990360324-f0fc0992-b4b8-4e79-9501-0ccb6c33848d-341314.png)

优先级的最高值必须设置，这个参数如果不设置的话，设置优先级没用。最高值不一定是 10，但一定要设置这个参数。

参数名为：`x-max-priority`，千万别写错！！！

**队列页面绑定路由键：**`routing.key.priority`

## 编写测试代码测试

**在之前项目中随便找一个生产端，编写发送消息的测试程序。在这个项目中写吧：**

![1763990493740-b7c068c0-ed22-4cfd-be8b-447c9038cc51.png](./img/ptU2JrWuxXY7z7ZK/1763990493740-b7c068c0-ed22-4cfd-be8b-447c9038cc51-045045.png)

```java
public static final String EXCHANGE_PRIORITY = "exchange.priority";
public static final String ROUTING_KEY_PRIORITY = "routing.key.priority";
@Test
public void test05(){
    // 最后一个参数是消息后处理器，使用消息后处理器来设置消息的优先级。
    rabbitTemplate.convertAndSend(EXCHANGE_PRIORITY, ROUTING_KEY_PRIORITY, "hello rabbit 1", message -> {
        // x-max-priority:10 最高优先级我设置的是10，因此优先级不要超范围。
        message.getMessageProperties().setPriority(1);
        return message;
    });
}
@Test
public void test06(){
    rabbitTemplate.convertAndSend(EXCHANGE_PRIORITY, ROUTING_KEY_PRIORITY, "hello rabbit 2", message -> {
        message.getMessageProperties().setPriority(2);
        return message;
    });
}
@Test
public void test07(){
    rabbitTemplate.convertAndSend(EXCHANGE_PRIORITY, ROUTING_KEY_PRIORITY, "hello rabbit 3", message -> {
        message.getMessageProperties().setPriority(3);
        return message;
    });
}
```

执行以上测试程序，观察 web 管理界面，队列中是否有三条消息：

![1763990863345-e22adf76-65b5-4f66-8617-672bf9b6bb24.png](./img/ptU2JrWuxXY7z7ZK/1763990863345-e22adf76-65b5-4f66-8617-672bf9b6bb24-989981.png)

**在之前项目中随便找一个消费端，编写监听程序。我们就在这个项目中编写吧：**

![1763990897678-1fc2ee5c-b804-446d-9876-96669fde1d90.png](./img/ptU2JrWuxXY7z7ZK/1763990897678-1fc2ee5c-b804-446d-9876-96669fde1d90-375809.png)

```java
// 常量 
public static final String QUEUE_PRIORITY = "queue.priority";

// 监听优先级队列
@RabbitListener(queues = {QUEUE_PRIORITY})
public void processMessagePriority(String dataString, Message message, Channel channel) throws IOException {
    System.out.println(dataString);
    channel.basicAck(message.getMessageProperties().getDeliveryTag(), false);
}
```

执行这个程序，看看控制台，是不是优先级最高的那条消息最先被消费：

![1763991042509-e1dd799a-5d35-409a-89ad-0f4c1f3d916b.png](./img/ptU2JrWuxXY7z7ZK/1763991042509-e1dd799a-5d35-409a-89ad-0f4c1f3d916b-919879.png)

# docker 环境下搭建 RabbitMQ 集群

**<font style="color:#DF2A3F;">提醒：生产环境下，建议不要在一个物理机上搭建 RabbitMQ，防止物理机宕机，导致数据丢失。</font>**

基于之前的 `dajiankang` 网络和指定的可用IP，以下是完整的RabbitMQ集群搭建方案。

## 删除 mq 容器

我们要搭建集群了。把课程最开始创建的 mq 容器删除：

```shell
docker stop mq
docker rm mq
```

## 创建数据目录

```bash
# 为三个节点创建数据目录
mkdir -p /home/rabbitmq/{node1,node2,node3}/data
mkdir -p /home/rabbitmq/{node1,node2,node3}/conf
```

## 创建RabbitMQ配置文件

**<font style="color:rgb(15, 17, 21);">这些配置文件用于让三个RabbitMQ节点自动发现并组成集群，实现高可用和负载均衡，具体作用：</font>**

* **<font style="color:rgb(15, 17, 21);">允许 guest 用户从</font>****<font style="color:#DF2A3F;">远程</font>****<font style="color:rgb(15, 17, 21);">连接 RabbitMQ</font>**
* **<font style="color:rgb(15, 17, 21);">设置服务端口</font>**
  * **<font style="color:rgb(15, 17, 21);">（不配置端口时，rabbitmq 的默认端口也是 5672 和 15672，因此这两个配置可以省略，另外集群之间的节点通信端口默认是 25672，也不用配置，为什么三个端口一样？不冲突吗？不冲突，因为每个 docker 容器的环境是独立的。）</font>**
* **<font style="color:rgb(15, 17, 21);">配置节点相互发现组成集群。</font>**

为每个节点创建配置文件：

**节点1配置** (`/home/rabbitmq/node1/conf/rabbitmq.conf`)：

```bash
cat > /home/rabbitmq/node1/conf/rabbitmq.conf << EOF
loopback_users.guest = false
listeners.tcp.default = 5672
management.tcp.port = 15672
cluster_formation.peer_discovery_backend = rabbit_peer_discovery_classic_config
cluster_formation.classic_config.nodes.1 = rabbit@rabbitmq-node1
cluster_formation.classic_config.nodes.2 = rabbit@rabbitmq-node2
cluster_formation.classic_config.nodes.3 = rabbit@rabbitmq-node3
EOF
```

**节点2配置** (`/home/rabbitmq/node2/conf/rabbitmq.conf`)：

```bash
cat > /home/rabbitmq/node2/conf/rabbitmq.conf << EOF
loopback_users.guest = false
listeners.tcp.default = 5672
management.tcp.port = 15672
cluster_formation.peer_discovery_backend = rabbit_peer_discovery_classic_config
cluster_formation.classic_config.nodes.1 = rabbit@rabbitmq-node1
cluster_formation.classic_config.nodes.2 = rabbit@rabbitmq-node2
cluster_formation.classic_config.nodes.3 = rabbit@rabbitmq-node3
EOF
```

**节点3配置** (`/home/rabbitmq/node3/conf/rabbitmq.conf`)：

```bash
cat > /home/rabbitmq/node3/conf/rabbitmq.conf << EOF
loopback_users.guest = false
listeners.tcp.default = 5672
management.tcp.port = 15672
cluster_formation.peer_discovery_backend = rabbit_peer_discovery_classic_config
cluster_formation.classic_config.nodes.1 = rabbit@rabbitmq-node1
cluster_formation.classic_config.nodes.2 = rabbit@rabbitmq-node2
cluster_formation.classic_config.nodes.3 = rabbit@rabbitmq-node3
EOF
```

## 创建hosts文件

**<font style="color:rgb(15, 17, 21);">这个配置用于在容器内部建立主机名与IP的映射关系，让三个RabbitMQ节点能够通过主机名相互识别和通信，从而成功组建集群。（RabbitMQ 节点间的通信是依赖主机名的。）</font>**

创建包含所有节点主机名映射的文件：

```bash
cat > /home/rabbitmq/hosts << EOF
172.16.0.13 rabbitmq-node1
172.16.0.15 rabbitmq-node2
172.16.0.16 rabbitmq-node3
EOF
```

## 启动三个RabbitMQ节点

注意：

* RabbitMQ 要求：在同一个集群内的节点 Cookie 值必须相等，我们这里设置的 Cookie 值：`CLUSTER_COOKIE_123456`
* 如果搭建集群，4369 端口必须映射。

**启动节点1 (172.16.0.13)**：

```bash
docker run -d --name rabbitmq-node1 \
  --hostname rabbitmq-node1 \
  --net dajiankang --ip 172.16.0.13 \
  -p 4369:4369 \
  -p 5672:5672 \
  -p 15672:15672 \
  -v /home/rabbitmq/node1/data:/var/lib/rabbitmq \
  -v /home/rabbitmq/node1/conf/rabbitmq.conf:/etc/rabbitmq/rabbitmq.conf \
  -v /home/rabbitmq/hosts:/etc/hosts \
  -e RABBITMQ_DEFAULT_USER=admin \
  -e RABBITMQ_DEFAULT_PASS=123456 \
  -e RABBITMQ_ERLANG_COOKIE="CLUSTER_COOKIE_123456" \
  -e TZ=Asia/Shanghai \
  -m 450m \
  --restart unless-stopped \
  rabbitmq:3.13-management
```

**启动节点2 (172.16.0.15)**：

```bash
docker run -d --name rabbitmq-node2 \
  --hostname rabbitmq-node2 \
  --net dajiankang --ip 172.16.0.15 \
  -p 43690:4369 \
  -p 56720:5672 \
  -p 15673:15672 \
  -v /home/rabbitmq/node2/data:/var/lib/rabbitmq \
  -v /home/rabbitmq/node2/conf/rabbitmq.conf:/etc/rabbitmq/rabbitmq.conf \
  -v /home/rabbitmq/hosts:/etc/hosts \
  -e RABBITMQ_DEFAULT_USER=admin \
  -e RABBITMQ_DEFAULT_PASS=123456 \
  -e RABBITMQ_ERLANG_COOKIE="CLUSTER_COOKIE_123456" \
  -e TZ=Asia/Shanghai \
  -m 450m \
  --restart unless-stopped \
  rabbitmq:3.13-management
```

**启动节点3 (172.16.0.16)**：

```bash
docker run -d --name rabbitmq-node3 \
  --hostname rabbitmq-node3 \
  --net dajiankang --ip 172.16.0.16 \
  -p 43691:4369 \
  -p 56721:5672 \
  -p 15674:15672 \
  -v /home/rabbitmq/node3/data:/var/lib/rabbitmq \
  -v /home/rabbitmq/node3/conf/rabbitmq.conf:/etc/rabbitmq/rabbitmq.conf \
  -v /home/rabbitmq/hosts:/etc/hosts \
  -e RABBITMQ_DEFAULT_USER=admin \
  -e RABBITMQ_DEFAULT_PASS=123456 \
  -e RABBITMQ_ERLANG_COOKIE="CLUSTER_COOKIE_123456" \
  -e TZ=Asia/Shanghai \
  -m 450m \
  --restart unless-stopped \
  rabbitmq:3.13-management
```

## 启用集群插件并加入集群

等待所有节点启动完成（约30秒），然后执行：

**在节点2上执行，加入集群**：

```bash
# 进入节点2容器
docker exec -it rabbitmq-node2 bash

# 在容器内执行以下命令
rabbitmqctl stop_app
rabbitmqctl reset
rabbitmqctl join_cluster rabbit@rabbitmq-node1
rabbitmqctl start_app
exit
```

**在节点3上执行，加入集群**：

```bash
# 进入节点3容器
docker exec -it rabbitmq-node3 bash

# 在容器内执行以下命令
rabbitmqctl stop_app
rabbitmqctl reset
rabbitmqctl join_cluster rabbit@rabbitmq-node1
rabbitmqctl start_app
exit
```

## 验证集群状态

```bash
# 在任何节点上检查集群状态
docker exec -it rabbitmq-node1 rabbitmqctl cluster_status
```

## 设置镜像队列策略（这一步不要做）

为了 **数据** 高可用，设置镜像队列：

```bash
docker exec -it rabbitmq-node1 rabbitmqctl set_policy ha-all "^" '{"ha-mode":"all"}'
```

**<font style="color:rgb(15, 17, 21);">将集群中所有队列设置为全节点镜像，实现数据高可用。</font>**

<font style="color:rgb(15, 17, 21);">这句话的含义是：</font>

* <font style="color:rgb(15, 17, 21);">对所有队列（</font><code><font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">"^"</font></code><font style="color:rgb(15, 17, 21);"> </font><font style="color:rgb(15, 17, 21);">匹配所有队列名）</font>
* <font style="color:rgb(15, 17, 21);">在所有节点上创建镜像副本（</font><code><font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">"ha-mode":"all"</font></code><font style="color:rgb(15, 17, 21);">）</font>
* <font style="color:rgb(15, 17, 21);">确保任一节点宕机时队列数据不丢失，服务自动切换</font>

<font style="color:rgb(15, 17, 21);"></font>

**<font style="color:#DF2A3F;">注意：在 RabbitMQ 3.8.x 版本之后引入了仲裁队列。使用仲裁队列的话，就不需要再配置镜像队列了。通过仲裁队列默认就可以达到高可用。并且使用仲裁队列就不需要指定以上这些复杂的规则了。</font>**

## 配置端口转发

要在 windows 上访问虚拟机中 docker 中的 RabbitMQ 节点。需要在 `Oracle VirtualBox`上配置端口映射：

**节点 1 的端口映射：**

| **windows 端口** | **虚拟机端口** | **docker 端口** | **备注** |
| --- | --- | --- | --- |
| 4369 | 4369 | 4369 |  |
| 5672 | 5672 | 5672 | **这个之前已配置** |
| 15672 | 15672 | 15672 | **这个之前已配置** |

**节点 2 的端口映射：**

| **windows 端口** | **虚拟机端口** | **docker 端口** |
| --- | --- | --- |
| 43690 | 43690 | 4369 |
| 56720 | 56720 | 5672 |
| 15673 | 15673 | 15672 |

**节点 3 的端口映射：**

| **windows 端口** | **虚拟机端口** | **docker 端口** |
| --- | --- | --- |
| 43691 | 43691 | 4369 |
| 56721 | 56721 | 5672 |
| 15674 | 15674 | 15672 |

## 访问信息

* **管理界面**：
  * 节点1: `http://localhost:15672`
  * 节点2: `http://localhost:15673`
  * 节点3: `http://localhost:15674`
* **用户名**: `admin`
* **密码**: `123456`

另外，通过 web 管理界面也可以看到三个节点的集群已经做到了相互感知和发现了：

![1764049992301-111cf21f-dd84-474b-882e-0c8af5faf2f4.png](./img/ptU2JrWuxXY7z7ZK/1764049992301-111cf21f-dd84-474b-882e-0c8af5faf2f4-071368.png)

# 集群下的负载均衡

使用 HAProxy 为 RabbitMQ 集群做负载均衡是一个**非常标准和推荐**的做法。

客户端连接 HAProxy 提供的统一入口。HAProxy 负载均衡的方式访问各节点。

## 客户端的负载均衡方案

![1764061851134-699b045a-93f7-47cc-9608-f4db36dc7943.png](./img/ptU2JrWuxXY7z7ZK/1764061851134-699b045a-93f7-47cc-9608-f4db36dc7943-810527.png)

## Web 管理界面的负载均衡方案

![1764061911033-1a66d151-5cc9-444b-b6f2-86a106fb1444.png](./img/ptU2JrWuxXY7z7ZK/1764061911033-1a66d151-5cc9-444b-b6f2-86a106fb1444-907160.png)

## 什么是 HAProxy？

**HAProxy**（High Availability Proxy）是一个开源、高性能的 **TCP/HTTP 负载均衡器**。

## 为什么 RabbitMQ 集群需要 HAProxy？

虽然已经搭建了 RabbitMQ 集群，数据在节点间是同步的，但**客户端连接**仍然需要处理，HAProxy 提供了：

1. **统一入口点**：客户端不需要在代码里写三个地址。
2. **负载均衡**：成千上万的客户端连接可以被均匀地分散到三个 RabbitMQ 节点上，防止某个节点的连接数过多。
3. **管理界面负载均衡**：同样，对管理界面的访问也可以通过 HAProxy 进行负载。

## 如何为 RabbitMQ 集群部署 HAProxy？

基于已有的 `dajiankang` 网络，以下是一个部署方案。

### 创建 HAProxy 配置文件

创建一个目录存放配置：

```bash
mkdir -p /home/haproxy/conf
```

创建配置文件 `/home/haproxy/conf/haproxy.cfg`：

```plain
cat > /home/haproxy/conf/haproxy.cfg << 'EOF'
global
    daemon
    maxconn 4000
    log stdout format raw local0 info

defaults
    mode tcp
    option tcplog
    option dontlognull
    timeout connect 5000ms
    timeout client 50000ms
    timeout server 50000ms
    log global

# 统计信息页面
listen stats
    bind *:8100
    mode http
    stats enable
    stats uri /
    stats refresh 5s

# RabbitMQ AMQP 负载均衡
listen rabbitmq_amqp
    bind *:5670
    mode tcp
    balance roundrobin
    server rabbitmq1 172.16.0.13:5672 check inter 5s rise 2 fall 3
    server rabbitmq2 172.16.0.15:5672 check inter 5s rise 2 fall 3
    server rabbitmq3 172.16.0.16:5672 check inter 5s rise 2 fall 3

# RabbitMQ 管理界面负载均衡
listen rabbitmq_http
    bind *:15670
    mode tcp
    balance roundrobin
    server rabbitmq1 172.16.0.13:15672 check inter 10s rise 2 fall 3
    server rabbitmq2 172.16.0.15:15672 check inter 10s rise 2 fall 3
    server rabbitmq3 172.16.0.16:15672 check inter 10s rise 2 fall 3
EOF
```

**关键配置说明：**

* `bind *:5670`：使用 `5670` 作为新的 AMQP 端口，避免和之前映射的 `5672` 等端口冲突。客户端程序以后就连接这个端口。
* `balance roundrobin`：轮询算法，依次将新连接分发给后端服务器。
* `option tcp-check`：对 AMQP 端口进行 TCP 层面的健康检查。
* `option httpchk`：对管理界面进行 HTTP API 健康检查。
* `inter 5s`：每 5 秒检查一次。
* `rise 2`：连续 2 次检查成功，标记服务器为健康。
* `fall 3`：连续 3 次检查失败，标记服务器为宕机，并从负载均衡池中移除。

### 启动 HAProxy 容器

拉取 docker 镜像：

```shell
docker pull haproxy:2.8.1
```

使用一个固定的 IP（例如 `172.16.0.20`）启动 HAProxy：

```bash
docker run -d --name haproxy \
  --net dajiankang --ip 172.16.0.20 \
  -p 5670:5670 \
  -p 15670:15670 \
  -p 8100:8100 \
  -v /home/haproxy/conf:/usr/local/etc/haproxy:ro \
  --restart unless-stopped \
  haproxy:2.8.1
```

### 配置 VirtualBox 端口转发

在 VirtualBox 中为 HAProxy 的端口添加转发规则：

| **Windows 端口** | **虚拟机端口** | **Docker 容器端口** | **用途** |
| --- | --- | --- | --- |
| 5670 | 5670 | 5670 | **新的 AMQP 统一入口**，客户端连接此端口 |
| 15670 | 15670 | 15670 | **新的管理界面统一入口** |

## 架构总结

部署 HAProxy 后，整体架构将变为：

```plain
[应用程序]
        |
        | (连接 localhost:5670)
        v
    [HAProxy] (172.16.0.20:5670) - 负载均衡器 & 单一入口
        |
        | (根据策略分发连接)
    +---+-----------+-----------+
    |               |           |
    v               v           v
[Node1]         [Node2]       [Node3]
(172.16.0.13)  (172.16.0.15) (172.16.0.16)
```

**这个架构在生产环境中是非常经典和可靠的。它实现了负载均衡，并且还可以自动将故障节点从集群中删除。**

## 测试 Web 界面是否可用

注意：访问端口是 `15670`，是通过 HAProxy 访问的。

在 windows 环境下，通过这个 url 看看能不能访问：<http://localhost:15670/#/>

如果能够正常访问则表示 Web 界面的负载均衡是有效的。

另外，刷新页面后，浏览器右上角会进行 MQ 节点的切换。

## 测试客户端程序是否可以正常使用

使用 Web 管理界面创建：

* 创建交换机：`exchange.cluster`
* 创建队列：`queue.cluster`
* 队列绑定路由键：`routing.key.cluster`

\*\*编写生产端的代码：\*\*和之前生产端的代码相同，只是配置文件中的端口号变化了。使用 HAProxy 的端口号。

```yaml
spring:
  rabbitmq:
    host: localhost
    port: 5670
    username: admin
    password: 123456
    virtual-host: /
```

**测试程序如下：**

```java
package com.jkweilai.producercluster;

import org.junit.jupiter.api.Test;
import org.springframework.amqp.rabbit.core.RabbitTemplate;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;

@SpringBootTest
class ProducerClusterApplicationTests {

    @Autowired
    private RabbitTemplate rabbitTemplate;

    public static final String EXCHANGE_CLUSTER = "exchange.cluster";
    public static final String ROUTING_KEY_CLUSTER = "routing.key.cluster";

    @Test
    public void test() {
        rabbitTemplate.convertAndSend(EXCHANGE_CLUSTER, ROUTING_KEY_CLUSTER, "hello rabbit!");
    }
}

```

**查看队列上是否有消息：**

![1764066093295-b1bc6921-278b-4a64-ada9-9d9c08bfa8e0.png](./img/ptU2JrWuxXY7z7ZK/1764066093295-b1bc6921-278b-4a64-ada9-9d9c08bfa8e0-267003.png)

# 仲裁队列（`Quorum`）

在 RabbitMQ 3.8.x 版本之后支持的新内容。

镜像队列可以实现高可用，仲裁队列也可以实现高可用（自动选举机制），RabbitMQ 建议使用仲裁队列。

**<font style="color:rgb(15, 17, 21);">使用仲裁队列后，会</font>****<font style="color:#DF2A3F;">自动发生</font>****<font style="color:rgb(15, 17, 21);">以下的事情：</font>**

* <font style="color:rgb(15, 17, 21);">在集群所有节点上创建队列副本</font>
* <font style="color:rgb(15, 17, 21);">所有消息自动复制到所有节点</font>
* <font style="color:rgb(15, 17, 21);">Master 节点处理读写，Slaves 作为备份</font>

## 准备交换机 队列 路由键

**创建交换机：**`exchange.quorum`

**创建队列：**`queue.quorum`

![1764067625080-577d37e0-1a89-4d50-94f4-0a4a94a46a5d.png](./img/ptU2JrWuxXY7z7ZK/1764067625080-577d37e0-1a89-4d50-94f4-0a4a94a46a5d-819527.png)

创建完成之后，从下图位置就可以看出它与普通队列的区别：

![1764067660788-728882fa-0b60-43b7-981b-cc15dcb289be.png](./img/ptU2JrWuxXY7z7ZK/1764067660788-728882fa-0b60-43b7-981b-cc15dcb289be-454282.png)

**绑定路由键：**`routing.key.quorum`

## 编写生产端程序

```java
public static final String EXCHANGE_QUORUM = "exchange.quorum";
public static final String ROUTING_KEY_QUORUM = "routing.key.quorum";

@Test
public void test01() {
    rabbitTemplate.convertAndSend(EXCHANGE_QUORUM, ROUTING_KEY_QUORUM, "hello rabbit!");
}
```

执行后，看看 web 管理界面：

![1764067819276-b0cd40e3-f206-402f-b162-e525940b69e3.png](./img/ptU2JrWuxXY7z7ZK/1764067819276-b0cd40e3-f206-402f-b162-e525940b69e3-841586.png)

队列上有一条消息了。

## 让主节点宕机

```shell
docker stop rabbitmq-node1
```

## 编写消费端监听代码

创建新的项目 `consumer-cluster`，配置文件：

```yaml
spring:
  rabbitmq:
    host: localhost
    port: 5670
    username: admin
    password: 123456
    virtual-host: /
```

当主节点宕机之后，我们编写消费端的监听代码，看看还能否进行消费，如果还能够正常消费，表示我们现在已达到高可用。

```java
package com.jkweilai.consumercluster.listener;

import com.rabbitmq.client.Channel;
import org.springframework.amqp.core.Message;
import org.springframework.amqp.rabbit.annotation.RabbitListener;
import org.springframework.stereotype.Component;

import java.io.IOException;

@Component
public class MyMessageListener {

    // 常量
    public static final String QUEUE_QUORUM =  "queue.quorum";
    // 监听延迟队列
    @RabbitListener(queues = {QUEUE_QUORUM})
    public void processMessageDelay(String dataString, Message message, Channel channel) throws IOException {
        System.out.println(dataString);
        channel.basicAck(message.getMessageProperties().getDeliveryTag(), false);
    }
}

```

可以看到，虽然报错，但是消息还是可以进行消费：

![1764068223817-bbfff8f9-df78-402b-a909-34e349b9b016.png](./img/ptU2JrWuxXY7z7ZK/1764068223817-bbfff8f9-df78-402b-a909-34e349b9b016-950535.png)

**最后记得把主节点再启动起来：**

```shell
docker restart rabbitmq-node1
```

# Federation 插件

这部分内容和之前搭建的集群就没有关系了。

Federation 翻译为联邦。

## 理解 Federation

**RabbitMQ Federation 用于在不同 RabbitMQ 集群之间自动复制消息，实现跨**\*\*<font style="color:#DF2A3F;">网络域</font>\*\***的消息传输。**

**它是 RabbitMQ 的一个插件。**

### 主要场景

1. **跨**\*\*<font style="color:#DF2A3F;">机房/地域</font>\*\*\*\* 复制\*\* - 北京集群 ↔ 上海集群
2. **上下游系统集成** - 生产集群 → 消费集群

### Federation vs 镜像队列/仲裁队列

| **特性** | **镜像/仲裁队列 (Mirroring)** | **Federation** |
| --- | --- | --- |
| **范围** | 同一集群内节点 | **跨集群/跨网络** |
| **网络要求** | 低延迟局域网 | 可容忍较高延迟 |
| **数据一致性** | 强一致性 | **最终一致性** |
| **使用场景** | 高可用 | 地理分布、系统集成 |

### 需要 Federation

* 多地数据中心消息同步
* 云上云下混合架构
* 不同业务域消息互通

### 不需要 Federation

* 单一机房内的集群
* 实时性要求极高的场景
* 网络稳定的局域网环境

### 总结一下

**Federation 是 RabbitMQ 的"广域网消息桥梁"**，解决了镜像队列只能在局域网使用的问题，让你可以构建地理分布的 RabbitMQ 架构。

如果你的系统需要：

* 跨地域部署
* 混合云架构
* 系统间消息集成

那么 Federation **非常重要**！如果只是单个机房内的集群，用镜像队列/仲裁队列就够了。

## 创建两个 RabbitMQ 实例

使用 docker 容器创建两个 RabbitMQ 的实例。

```shell
docker run -d --name rabbitmq-beijing \
  --net dajiankang --ip 172.16.0.21 \
  -p 56722:5672 \
  -p 15675:15672 \
  -e RABBITMQ_DEFAULT_USER=admin \
  -e RABBITMQ_DEFAULT_PASS=123456 \
  -e TZ=Asia/Shanghai \
  -m 450m \
  --restart unless-stopped \
  rabbitmq:3.13-management
```

```java
docker run -d --name rabbitmq-shanghai \
  --net dajiankang --ip 172.16.0.22 \
  -p 56723:5672 \
  -p 15676:15672 \
  -e RABBITMQ_DEFAULT_USER=admin \
  -e RABBITMQ_DEFAULT_PASS=123456 \
  -e TZ=Asia/Shanghai \
  -m 450m \
  --restart unless-stopped \
  rabbitmq:3.13-management
```

## 配置端口转发

| **windows 端口** | **虚拟机端口** | **docker 端口** |
| --- | --- | --- |
| 56722 | 56722 | 5672 |
| 15675 | 15675 | 15672 |

| **windows 端口** | **虚拟机端口** | **docker 端口** |
| --- | --- | --- |
| 56723 | 56723 | 5672 |
| 15676 | 15676 | 15672 |

## 启用 Federation 插件

```shell
# 北京的
docker exec -it rabbitmq-beijing rabbitmq-plugins enable rabbitmq_federation
docker exec -it rabbitmq-beijing rabbitmq-plugins enable rabbitmq_federation_management

# 上海的
docker exec -it rabbitmq-shanghai rabbitmq-plugins enable rabbitmq_federation
docker exec -it rabbitmq-shanghai rabbitmq-plugins enable rabbitmq_federation_management
```

北京的 web 管理界面：<http://localhost:15675/>

上海的 web 管理界面：[http://localhost:15676/](http://localhost:15675/)

如果进入 web 管理界面，看到如下图，表示插件启用成功了。

![1764070775597-38fec8ec-4839-434d-a9a2-316d2ff46db8.png](./img/ptU2JrWuxXY7z7ZK/1764070775597-38fec8ec-4839-434d-a9a2-316d2ff46db8-679003.png)

## 联邦交换机

### 在下游<font style="color:#DF2A3F;">定义</font>上游的地址

假设北京是上游（端口 15675）。上海是下游（端口 15676）。需要在下游中配置：告诉下游，它的上游节点在哪里。

![1764071171721-695b56f0-ddc1-4e9a-ba3d-0ae7882982dc.png](./img/ptU2JrWuxXY7z7ZK/1764071171721-695b56f0-ddc1-4e9a-ba3d-0ae7882982dc-598853.png)

上游的名字就填（**随便起名**）：`beijing.upstream`

上游的 URI：`amqp://admin:123456@rabbitmq-beijing:5672`

**在下游配置联邦交换机，在下游中需要指定上游的地址。**

### 下游配置 Federation 交换机策略

在下游配置交换机策略：

**<font style="color:rgb(15, 17, 21);">这个策略的作用是：自动将匹配 </font>**<code>**<font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">^federation\.</font>**</code>**<font style="color:rgb(15, 17, 21);"> 的交换机设置为联邦交换机（Federation Exchange），并连接到北京的上游集群。</font>**

<code>**<font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">^federation\.</font>**</code>**<font style="color:rgb(15, 17, 21);"> 是正则表达式：表示交换机名字以 </font>**<code>**<font style="color:rgb(15, 17, 21);">federation.</font>**</code>**<font style="color:rgb(15, 17, 21);">开头的都设置为联邦交换机。</font>**

![1764073208259-172ef6d5-90c1-4c97-a977-a5e4e938d00b.png](./img/ptU2JrWuxXY7z7ZK/1764073208259-172ef6d5-90c1-4c97-a977-a5e4e938d00b-793896.png)

策略名字（**随便写**）：`policy.federation.exchange`

正则表达式：`^federation\.`

应用到交换机：`Exchanges`

优先级：`10`

定义：`federation-upstream`=`beijing.upstream`

### 注意事项

![1764073999436-2ec179e8-8b74-4d7c-aa3d-f59f7c8958f3.png](./img/ptU2JrWuxXY7z7ZK/1764073999436-2ec179e8-8b74-4d7c-aa3d-f59f7c8958f3-161692.png)

**注意：**

1. **普通交换机**和**联邦交换机**名称必须一致。
2. **交换机名称**要求和**策略中的正则表达式**匹配上。
3. 发送消息时，两边使用的**路由键要一致**。
4. 队列名称可以不一致。

### 上游创建组件

创建交换机：`federation.exchange.demo`

创建队列：`queue.normal.beijing`

队列绑定路由键：`routing.key.demo.test`

### 下游创建组件

创建交换机：`federation.exchange.demo`

创建队列：`queue.normal.shanghai`

队列绑定路由键：`routing.key.demo.test`

### 在上游<font style="color:#DF2A3F;">交换机上</font>发条消息测试

在上游的 web 管理界面中发送一条消息，进行测试，看看下游的队列中是否也存在这条消息：注意，是在交换机上发送消息。**<font style="color:#DF2A3F;">因为现在配置的是联邦交换机</font>**。

![1764077482490-cbb0a24b-6cf8-4d75-8a05-78ed7c0643a1.png](./img/ptU2JrWuxXY7z7ZK/1764077482490-cbb0a24b-6cf8-4d75-8a05-78ed7c0643a1-839769.png)

**发送之后，去下游看看，队列中也有数据就对了：**

![1764077514501-763141a1-7fd0-42e5-89d2-0cd2f366a7e9.png](./img/ptU2JrWuxXY7z7ZK/1764077514501-763141a1-7fd0-42e5-89d2-0cd2f366a7e9-361313.png)

## 联邦队列

### 下游配置 Federation<font style="color:#DF2A3F;"> 队列</font>策略

![1764078244455-1c415efd-7287-46c1-a0ad-330bfa535bed.png](./img/ptU2JrWuxXY7z7ZK/1764078244455-1c415efd-7287-46c1-a0ad-330bfa535bed-456652.png)

**名字：**`policy.federation.queue`

**正则：**`^fed\.`

**应用到：**`Queues`

**优先级：**`10`

**定义：**`federation-upstream`= `beijing.upstream`

### 注意事项

1. 上游和下游的队列名称相同。
2. 下游不需要创建交换机和路由键。下游只需要创建队列。
3. 上游需要创建交换机、队列、绑定路由键。
4. 队列的名字要以：`fed.`开头。**因为策略中的正则规定了**。

### 上游创建组件

创建交换机：`exchange.normal.beijing`

创建队列：`fed.queue.demo`

绑定路由键：`routing.key.normal.beijing`

### 下游创建组件

创建队列：`fed.queue.demo`

### 在上游的<font style="color:#DF2A3F;">交换机</font>位置发送一条消息

![1764078820564-440dbf05-4b87-467a-aaaa-0f17a30d0e79.png](./img/ptU2JrWuxXY7z7ZK/1764078820564-440dbf05-4b87-467a-aaaa-0f17a30d0e79-693603.png)

**你会看到，上游的队列中是有消息的：**

![1764078857154-e21dd386-da8f-4f48-82b1-659922c055bb.png](./img/ptU2JrWuxXY7z7ZK/1764078857154-e21dd386-da8f-4f48-82b1-659922c055bb-019389.png)

**但是下游队列看不到消息：**

![1764078880939-267d4bab-95b2-4aad-9878-d9390a3dc49e.png](./img/ptU2JrWuxXY7z7ZK/1764078880939-267d4bab-95b2-4aad-9878-d9390a3dc49e-785646.png)

**这是联邦队列特有的特点。和联邦交换机的工作原理不同。对于联邦队列来说，要想从上游的队列中获取消息，需要编写消费端的监听程序。并且消费端的监听程序是优先消费自己队列中的数据，只有当自己队列中的消息消费完了，才会从上游队列中进行消费。接下来编写消费者监听程序，看看能不能消费上游的消息。**

### 编写消费者监听程序

创建一个新的消费者项目，yml 配置如下：

```yaml
spring:
  rabbitmq:
    host: localhost
    port: 56723
    username: admin
    password: 123456
    virtual-host: /
```

编写消费者监听程序，监听队列：

```java
package com.jkweilai.mq.listener;

import com.rabbitmq.client.Channel;
import org.springframework.amqp.core.Message;
import org.springframework.amqp.rabbit.annotation.RabbitListener;
import org.springframework.stereotype.Component;

import java.io.IOException;

@Component
public class MyMessageListener {

    public static final String QUEUE_FED =  "fed.queue.demo";
    @RabbitListener(queues = {QUEUE_FED})
    public void processMessageDelay(String dataString, Message message, Channel channel) throws IOException {
        System.out.println(dataString);
        channel.basicAck(message.getMessageProperties().getDeliveryTag(), false);
    }
}

```

**启动消费者监听，查看控制台，有没有消息：**

![1764079408040-1a02b6b9-4f4a-4876-85fb-ca71e18f1127.png](./img/ptU2JrWuxXY7z7ZK/1764079408040-1a02b6b9-4f4a-4876-85fb-ca71e18f1127-141797.png)

不需要管这个异常，看到消息消费了就表示成功了。

**联邦队列和联邦交换机的区别：**

1. 联邦交换机主要完成上游集群和下游集群数据的复制/同步。下游消费的时候只消费下游的队列中的消息。
2. 联邦队列在下游进行消费的时候，先消费下游队列的消息，如果消费已经消费完了。会继续消费上游队列中的消息。

# Shovel 插件（铲子）

## Shovel 插件是干啥的

**<font style="color:rgb(15, 17, 21);">Shovel插件用于在两个RabbitMQ节点间 可靠地 </font>\*\*\*\*<font style="color:#DF2A3F;">移动消息队列中的消息</font>**<font style="color:rgb(15, 17, 21);">，类似于一个单向的消息搬运工。</font>

**<font style="color:rgb(15, 17, 21);">Federation</font>**<font style="color:rgb(15, 17, 21);"> 是</font>**<font style="color:rgb(15, 17, 21);">交换机级别</font>**<font style="color:rgb(15, 17, 21);">的</font>**<font style="color:rgb(15, 17, 21);">实时消息复制</font>**<font style="color:rgb(15, 17, 21);">，而 </font>**<font style="color:rgb(15, 17, 21);">Shovel</font>**<font style="color:rgb(15, 17, 21);"> 是</font>**<font style="color:rgb(15, 17, 21);">队列级别</font>**<font style="color:rgb(15, 17, 21);">的</font>**<font style="color:rgb(15, 17, 21);">消息搬运和迁移</font>**<font style="color:rgb(15, 17, 21);">。</font>

## 启用 Shovel 插件

```shell
# 北京的
docker exec -it rabbitmq-beijing rabbitmq-plugins enable rabbitmq_shovel
docker exec -it rabbitmq-beijing rabbitmq-plugins enable rabbitmq_shovel_management

# 上海的
docker exec -it rabbitmq-shanghai rabbitmq-plugins enable rabbitmq_shovel
docker exec -it rabbitmq-shanghai rabbitmq-plugins enable rabbitmq_shovel_management
```

![1764079777278-14b206ab-a687-41bf-93af-0a677f622541.png](./img/ptU2JrWuxXY7z7ZK/1764079777278-14b206ab-a687-41bf-93af-0a677f622541-998890.png)

显示以上界面则表示成功。

## 配置 Shovel

在上游可以配置，下游也可以配置。我们这里在下游配置一下吧：

![1764080249380-e92c7a89-4672-445a-a8eb-155715e1845c.png](./img/ptU2JrWuxXY7z7ZK/1764080249380-e92c7a89-4672-445a-a8eb-155715e1845c-283005.png)

名字：`myshovel`

源的地址：`amqp://admin:123456@rabbitmq-beijing:5672`

源队列：`queue.shovel.beijing`

目标地址：`amqp://admin:123456@rabbitmq-shanghai:5672`

目标队列：`queue.shovel.shanghai`

## 上游创建组件

创建交换机：`exchange.shovel.test`

创建队列：`queue.shovel.beijing`

队列绑定路由键：`routing.key.shovel`

## 下游创建组件

创建队列：`queue.shovel.shanghai`

## 测试

在上游的交换机上发消息。可以观察到：上游的队列中看不到消息，下游的队列中可以看到消息。因为消息发到上游队列之后，被 shovel 移动到了下游队列中

![1764080968553-6c09a742-2941-47e1-966f-1b0f984f27ad.png](./img/ptU2JrWuxXY7z7ZK/1764080968553-6c09a742-2941-47e1-966f-1b0f984f27ad-151513.png)

**上游队列：**

![1764080848569-8c666480-1db7-4bb3-8376-0dd421f4940b.png](./img/ptU2JrWuxXY7z7ZK/1764080848569-8c666480-1db7-4bb3-8376-0dd421f4940b-898220.png)

**下游队列：**

![1764080887138-c499f28c-2cb6-4115-af91-758470d4aed2.png](./img/ptU2JrWuxXY7z7ZK/1764080887138-c499f28c-2cb6-4115-af91-758470d4aed2-761465.png)

到此，我们的 RabbitMQ 的课程就结束了。


> 更新: 2026-02-10 15:57:54  
> 原文: <https://www.yuque.com/dujubin/java/ux839hp7gb4kn9fc>