# Spring Cloud Gateway

# 什么是网关

网关：Gateway，分布式系统中，网络请求的统一入口就叫做网关。

![1753925922252-8365a4c5-b8d8-49d7-98c6-f426d617c235.png](./img/C5A73RUtEIWmeSk5/1753925922252-8365a4c5-b8d8-49d7-98c6-f426d617c235-555184.png)

1. <font style="color:rgb(64, 64, 64);">在分布式系统中，多个微服务（如商品服务、订单服务、支付服务）部署在不同的实例上，前端直接调用各服务需要维护多个端点地址。</font>
2. <font style="color:rgb(64, 64, 64);">API网关作为统一入口，对外暴露单一地址。前端只需访问网关，由网关</font>**<font style="color:rgb(64, 64, 64);">根据配置的路由规则</font>**<font style="color:rgb(64, 64, 64);">决定</font>**<font style="color:rgb(64, 64, 64);">请求的路由目标</font>**<font style="color:rgb(64, 64, 64);">。</font>
3. <font style="color:rgb(64, 64, 64);">微服务启动时向Nacos注册中心注册服务实例（包含IP/端口等元数据）。网关接收到请求后：\ </font><font style="color:rgb(64, 64, 64);">a) 根据请求路径匹配预配置的路由规则获取目标服务名（如Path=/order/\*\* → 订单服务）\ </font><font style="color:rgb(64, 64, 64);">b) 通过Nacos客户端查询该服务的可用实例列表（首次查询后会缓存并监听变更）</font>
4. <font style="color:rgb(64, 64, 64);">网关从实例列表中使用负载均衡策略（如轮询、随机、权重等）选择实例，转发请求并返回响应。</font>

# 网关的作用

网关作用众多，这里重点描述以下 8 个：

1. **<font style="color:rgb(64, 64, 64);">统一入口</font>**<font style="color:rgb(64, 64, 64);">：所有客户端请求都通过网关访问后端服务，例如前端只需访问</font><font style="color:rgb(64, 64, 64);"> </font><code>**<font style="color:rgb(64, 64, 64);background-color:rgb(236, 236, 236);">api.yourdomain.com</font>**</code><font style="color:rgb(64, 64, 64);"> </font><font style="color:rgb(64, 64, 64);">而非每个微服务的独立地址。</font>
2. **<font style="color:rgb(64, 64, 64);">请求路由</font>**<font style="color:rgb(64, 64, 64);">：网关根据请求路径（如</font><font style="color:rgb(64, 64, 64);"> </font><code>**<font style="color:rgb(64, 64, 64);background-color:rgb(236, 236, 236);">/order/**</font>**</code><font style="color:rgb(64, 64, 64);">）将流量转发到订单服务，而</font><font style="color:rgb(64, 64, 64);"> </font><code>**<font style="color:rgb(64, 64, 64);background-color:rgb(236, 236, 236);">/payment/**</font>**</code><font style="color:rgb(64, 64, 64);"> </font><font style="color:rgb(64, 64, 64);">则路由到支付服务。</font>
3. **<font style="color:rgb(64, 64, 64);">负载均衡</font>**<font style="color:rgb(64, 64, 64);">：当订单服务有多个实例时，网关按策略（如轮询）选择一台服务器处理请求，避免单节点过载。</font>
4. **<font style="color:rgb(64, 64, 64);">流量控制</font>**<font style="color:rgb(64, 64, 64);">：网关可限制每秒最多 1000 次登录请求，超出则拒绝，防止系统被刷爆。</font>
5. **<font style="color:rgb(64, 64, 64);">身份认证</font>**<font style="color:rgb(64, 64, 64);">：网关统一校验 JWT 或 API Key，无效的请求直接拦截，避免每个服务重复实现鉴权逻辑。</font>
6. **<font style="color:rgb(64, 64, 64);">协议转换</font>**<font style="color:rgb(64, 64, 64);">：前端使用 HTTP/1.1 请求，网关可将其转换为 gRPC 或 WebSocket 与后端服务通信。</font>
7. **<font style="color:rgb(64, 64, 64);">系统监控</font>**<font style="color:rgb(64, 64, 64);">：网关记录所有请求的耗时、状态码等数据，供 Prometheus 或 Grafana 生成实时流量报表。</font>
8. **<font style="color:rgb(64, 64, 64);">安全防护</font>**<font style="color:rgb(64, 64, 64);">：网关拦截 SQL 注入、XSS 等恶意请求，或通过 IP 黑名单封禁攻击者。</font>

# <font style="color:rgb(64, 64, 64);">网关产品</font>

**网关的产品众多，有开源的，有云厂商提供的，例如：**

1. **开源的**：
   1. Nginx
   2. Spring Cloud Gateway
2. **云厂商提供的**：
   1. AWS API Gateway（亚马逊的）
   2. Azure API Management（微软的）
   3. Google Cloud API Gateway（谷歌的）
   4. 阿里云 API 网关（阿里的）

Spring Cloud Gateway 官方文档地址：<https://docs.spring.io/spring-cloud-gateway/docs/current/reference/html/>

<code>**Spring Cloud Gateway**</code>**是响应式的。它由三层技术栈实现：**

* **<font style="color:rgb(15, 17, 21);">Spring WebFlux（响应式Web框架层）</font>**
* **<font style="color:rgb(15, 17, 21);">Project Reactor（响应式编程库层）</font>**
* **<font style="color:rgb(15, 17, 21);">Netty（网络通信层）</font>**

**<font style="color:rgb(15, 17, 21);"></font>**

**<font style="color:rgb(15, 17, 21);">响应式怎么理解？</font>**

1. **<font style="color:rgb(15, 17, 21);">收到客户端请求</font>**
2. **<font style="color:rgb(15, 17, 21);">转发请求到后端服务</font>**
3. **<font style="color:#DF2A3F;">关键：不等待！线程立即去处理其他请求</font>**
4. **<font style="color:rgb(15, 17, 21);">后端响应到达时，系统自动回调</font>**
5. **<font style="color:rgb(15, 17, 21);">系统回调 gateway 时，会将响应结果传递给 gateway，gateway 再将结果响应给前端</font>**

# 创建网关

\*\*第一步：由于 gateway 网关不属于业务，因此建议在根工程 \*\*<code>**jike-cloud**</code>\*\*下创建子模块 \*\*<code>**gateway**</code>

![1753928067243-4b9fd5d0-d4be-455d-b0e6-899843f7d845.png](./img/C5A73RUtEIWmeSk5/1753928067243-4b9fd5d0-d4be-455d-b0e6-899843f7d845-114375.png)

**第二步：引入 gateway、nacos、loadbalancer 的依赖**

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-starter-loadbalancer</artifactId>
    </dependency>
    <dependency>
        <groupId>com.alibaba.cloud</groupId>
        <artifactId>spring-cloud-starter-alibaba-nacos-discovery</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-starter-gateway</artifactId>
    </dependency>
</dependencies>
```

\*\*第三步：编写 \*\*<code>**application.yml**</code>**配置文件，指定 nacos 的地址**

```yaml
spring:
  application:
    name: gateway
  cloud:
    nacos:
      server-addr: 127.0.0.1:8848 # nacos地址
server:
  port: 80 # 网关默认端口8080，这里修改为80，因为访问时80端口默认是可以省略的。
```

***

**第四步：编写主程序，启动主程序，相当于网关启动了**

```java
package com.jkweilai.gateway;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class GatewayMainApplication {
    public static void main(String[] args) {
        SpringApplication.run(GatewayMainApplication.class, args);
    }
}

```

**第五步：打开 nacos 控制台，看看 gateway 有没有在服务列表中，在服务列表中则表示 gateway 服务注册成功了。**

![1753928825495-4dfa643f-392d-46c2-9fc9-9e3552c10491.png](./img/C5A73RUtEIWmeSk5/1753928825495-4dfa643f-392d-46c2-9fc9-9e3552c10491-132565.png)

**第六步：因为网关 gateway 也是要进行服务发现的，因此需要在入口程序上添加以下注解（****<font style="color:#DF2A3F;">这一步可以省略</font>****）**

```java
package com.jkweilai.gateway;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.client.discovery.EnableDiscoveryClient;

@EnableDiscoveryClient // 服务发现
@SpringBootApplication
public class GatewayMainApplication {
    public static void main(String[] args) {
        SpringApplication.run(GatewayMainApplication.class, args);
    }
}

```

到此，网关就创建完成了。

注意：响应式网关采用的不是普通 Servlet 编程，底层采用的是 Netty，看启动日志：

![1753929017255-90585e19-593e-449f-ba6a-238abe3f1c4b.png](./img/C5A73RUtEIWmeSk5/1753929017255-90585e19-593e-449f-ba6a-238abe3f1c4b-444124.png)

打开浏览器，访问网关，如果出现以下错误页表示成功了：

![1753929061211-c53671f2-f124-4486-bfbc-0d390798cc1d.png](./img/C5A73RUtEIWmeSk5/1753929061211-c53671f2-f124-4486-bfbc-0d390798cc1d-421614.png)

# 路由

学习 Spring Cloud Gateway 主要学以下 3 方面的内容：

1. 路由
2. 断言
3. 过滤器

这 3 方面的内容在官方文档中的术语表中有相关的描述：

![1753942562809-a86ec60e-847f-4487-b6bf-fe37cd45b978.png](./img/C5A73RUtEIWmeSk5/1753942562809-a86ec60e-847f-4487-b6bf-fe37cd45b978-543307.png)

接下来我们先来学习 **路由** 。

**什么是路由：路由（Route）是网关的核心构建单元，由**\*\*<font style="color:rgb(15, 17, 21);">ID（标识）、目标URI（去哪）、断言集合（什么条件下匹配）、过滤器集合（匹配后做什么处理）</font>****共同定义。当断言的条件满足时（****<font style="color:#DF2A3F;">所有断言的条件都满足时</font>\*\*\*\*），该路由将被匹配。\*\*

## 路由规则配置

需求：

1. 前端发送 `/api/order/**`请求转到 `service-order`服务。
2. 前端发送 `/api/product/**`请求转到 `service-product`服务。
3. 并且以上的请求均为负载均衡方式。

建议创建单独的路由配置文件：`application-route.yml`，然后在 `application.yml`中包含一下

`application.yml`配置如下：

```yaml
spring:
  profiles:
    include: route # 包含application-route.yml配置
  application:
    name: gateway
  cloud:
    nacos:
      server-addr: 127.0.0.1:8848 # nacos地址
server:
  port: 80 # 网关默认端口8080，这里修改为80，因为访问时80端口默认是可以省略的。

```

`application-route.yml`配置如下：

```yaml
spring:
  cloud:
    gateway:
      routes: # 路由规则表配置
        - id: order-route # 路由标识
          uri: lb://service-order # lb表示采用负载均衡的方式转到 service-order 服务
          predicates: # 断言
            - Path=/api/order/** # 只要是 /api/order开头的请求路径都会走 service-order 服务
        - id: product-route
          uri: lb://service-product
          predicates:
            - Path=/api/product/**
```

这些配置底层对应的是 Java 程序，可以参考 Java 程序来进行相关的配置：

按住 `ctrl`键，点击上面配置文件中的 `routes`，查看 `routes`配置项对应的类：

![1753930665647-e0e2886f-3105-45d1-84b2-0e7bfb7dc302.png](./img/C5A73RUtEIWmeSk5/1753930665647-e0e2886f-3105-45d1-84b2-0e7bfb7dc302-185728.png)

它是一个 List 集合，说明可以配置多个路由，每一个路由对应的类型是：`RouteDefinition`，代码如下：

![1753930718729-13df4291-cead-46ae-9b0a-825258c0cd44.png](./img/C5A73RUtEIWmeSk5/1753930718729-13df4291-cead-46ae-9b0a-825258c0cd44-000109.png)

通过代码可以看到，路由规则中可以配置：`id`、`predicates`、`filters`、`uri`、`metadata`、`order`。

* `id`：路由标识
* `uri`：指定路由要走的服务。
* `predicates`：断言，是一个 List 集合，可以配置多个断言，断言哪些路径走路由对应的服务。
* `filters`：过滤器，是一个 List 集合，可以配置多个。
* `metadata`：额外的元数据配置
* `order`：优先级，值越小优先级越高。

将 `OrderController`中的 `read`和 `write`方法上 web 接口路径添加上：`/api/order`，代码如下：

```java
@GetMapping("/api/order/read")
public String read(){
    System.out.println("read db");
    return "read database!!!";
}

@GetMapping("/api/order/write")
public String write(){
    System.out.println("write db");
    return "write database!!!";
}
```

启动所有的订单服务，然后访问，看看能不能找到服务，并且观察后端控制台，看看是否支持负载均衡：

![1753931429913-61a820a4-f3d3-4848-9dbd-bfe8bb9f4e1b.png](./img/C5A73RUtEIWmeSk5/1753931429913-61a820a4-f3d3-4848-9dbd-bfe8bb9f4e1b-857117.png)

通过查看后端控制台输出，也可以看到确实进行了负载均衡。

## 路由优先级

默认情况下，配置文件中，越靠上的优先级越高。当然，你可以通过 `order`配置来决定优先级，`order`的值越小优先级越高。

\*\*启用 gateway 的详细日志，看的更清楚，在 \*\*<code>**application-route.yml**</code>**中添加以下配置：**

```yaml
logging:
  level:
    org.springframework.cloud.gateway: DEBUG  # 启用 Gateway 详细日志
    org.springframework.http.server.reactive: DEBUG  # 查看请求处理细节
    reactor.netty: DEBUG  # 查看网络层日志
```

\*\*测试一下：不使用 \*\*<code>**order**</code>**的情况下，优先级是不是越靠上越高。**

```yaml
spring:
  cloud:
    gateway:
      routes:
        # 这个路由的优先级最高
        - id: baidu-route
          uri: https://www.baidu.com
          predicates:
            - Path=/**
        - id: order-route
          uri: lb://service-order
          predicates:
            - Path=/api/order/**
        - id: product-route
          uri: lb://service-product
          predicates:
            - Path=/api/product/**
```

发送<http://localhost/api/order/read>请求，报错了，结果如下：

![1753938447746-1bd149ed-e6d5-41b8-9b88-9f9fa8b840a4.png](./img/C5A73RUtEIWmeSk5/1753938447746-1bd149ed-e6d5-41b8-9b88-9f9fa8b840a4-849446.png)

看后台日志信息：

![1770118788923-8b2f8872-8129-4d7c-86b7-dc3e2f77fd1c.png](./img/C5A73RUtEIWmeSk5/1770118788923-8b2f8872-8129-4d7c-86b7-dc3e2f77fd1c-232035.png)

可以看出越靠上的优先级越高。

\*\*解决以上问题的第一种方案：将 \*\*<code>**baidu-route**</code>**路由放到最后，如下**

```yaml
spring:
  cloud:
    gateway:
      routes:
        
        - id: order-route
          uri: lb://service-order
          predicates:
            - Path=/api/order/**
        - id: product-route
          uri: lb://service-product
          predicates:
            - Path=/api/product/**
        - id: baidu-route # 放到最后，优先级最低
          uri: https://www.baidu.com
          predicates:
            - Path=/**
```

访问：<http://localhost/> 和 <http://localhost/api/order/read>

![1753938941646-18c4301f-1ce6-4da5-8fac-155fe8a3588a.png](./img/C5A73RUtEIWmeSk5/1753938941646-18c4301f-1ce6-4da5-8fac-155fe8a3588a-685025.png)

![1753938927180-cc29190f-bda3-4b59-9afa-b21c3812401a.png](./img/C5A73RUtEIWmeSk5/1753938927180-cc29190f-bda3-4b59-9afa-b21c3812401a-872255.png)

一切正常。

\*\*解决以上问题的第二种方案：使用 **<code>**order**</code>**，值越小优先级越高。将 \*\*<code>**baidu-route**</code>\*\*的 \*\*<code>**order**</code>**设置的最大，如下：**

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: baidu-route
          uri: https://www.baidu.com
          predicates:
            - Path=/**
          order: 3   # 这是为最低优先级。因为它的order最大
        - id: order-route
          uri: lb://service-order
          predicates:
            - Path=/api/order/**
          order: 1
        - id: product-route
          uri: lb://service-product
          predicates:
            - Path=/api/product/**
          order: 2
```

再次访问：<http://localhost/> 和 <http://localhost/api/order/read>

![1753938941646-18c4301f-1ce6-4da5-8fac-155fe8a3588a.png](./img/C5A73RUtEIWmeSk5/1753938941646-18c4301f-1ce6-4da5-8fac-155fe8a3588a-685025.png)

![1753938927180-cc29190f-bda3-4b59-9afa-b21c3812401a.png](./img/C5A73RUtEIWmeSk5/1753938927180-cc29190f-bda3-4b59-9afa-b21c3812401a-872255.png)

一切正常。

## 路由工作原理

![1753940225660-0c44a57a-f1ae-4e74-ad98-aa14be8e2594.png](./img/C5A73RUtEIWmeSk5/1753940225660-0c44a57a-f1ae-4e74-ad98-aa14be8e2594-231429.png)

<font style="color:rgb(15, 17, 21);">Spring Cloud Gateway 工作原理：</font>

1. **<font style="color:rgb(15, 17, 21);">路由加载</font>**<font style="color:rgb(15, 17, 21);">：启动时，RouteLocator加载所有路由规则，每个路由包含Predicates（断言）和Filters（过滤器）</font>
2. **<font style="color:rgb(15, 17, 21);">路由匹配</font>**<font style="color:rgb(15, 17, 21);">：请求到达时，HandlerMapping遍历所有路由，</font>**<font style="color:rgb(15, 17, 21);">通过执行每个路由的断言来测试是否匹配</font>**<font style="color:rgb(15, 17, 21);">，选择</font>**<font style="color:rgb(15, 17, 21);">第一个</font>**<font style="color:rgb(15, 17, 21);">完全匹配的路由</font>
3. **<font style="color:rgb(15, 17, 21);">过滤器链准备</font>**<font style="color:rgb(15, 17, 21);">：匹配到的路由及其过滤器链传递给 WebHandler</font>
4. **<font style="color:rgb(15, 17, 21);">Pre过滤器执行（前置过滤器）</font>**<font style="color:rgb(15, 17, 21);">：按Order顺序执行路由和全局的Pre过滤器</font>
5. **<font style="color:rgb(15, 17, 21);">请求转发</font>**<font style="color:rgb(15, 17, 21);">：将处理后的请求代理到目标URI</font>
6. **<font style="color:rgb(15, 17, 21);">Post过滤器执行（后置过滤器）</font>**<font style="color:rgb(15, 17, 21);">：收到响应后，按Order顺序执行Post过滤器</font>
7. **<font style="color:rgb(15, 17, 21);">响应返回</font>**<font style="color:rgb(15, 17, 21);">：最终响应返回客户端</font>

**<font style="color:rgb(15, 17, 21);">特殊处理</font>**<font style="color:rgb(15, 17, 21);">：如果没有任何路由匹配，网关直接返回404</font>

# <font style="color:rgb(64, 64, 64);">断言</font>

## 断言的理解

1. **断言**是用来决定**某路由**是否生效的。
2. 一个路由可以配置多个断言。一个断言中可以有多个判断条件。

```yaml
spring:
  cloud:
    gateway:
      routes:
        # 路由：商品服务路由（多个断言，每个断言包含多个子条件）
        - id: product-service-route
          uri: lb://service-product
          predicates:
            # 断言1：路径匹配 + 请求时间限制（After）
            - Path=/api/product/**
            
            # 断言2
            - After=2024-01-01T00:00:00+08:00  # 时间条件：2024年后生效
            
            # 断言3：Header检查（存在性 + 值匹配）
            - Header=X-Request-Id, \d{10,20}  # 必须存在且是10-20位数字
            
            # 断言4：查询参数检查（参数名 + 多值匹配）
            - Query=category, electronics|clothing|books  # category参数值必须是三者之一
```

3. 对于以上的配置来说 `product-service-route`路由什么时候生效？
   1. 第一：当前断言中的所有子条件成立。（断言中的每一个子条件是 and 的关系）
   2. 第二：所有的断言都成立。（断言和断言之间也是 and 的关系）
   3. 总结：只有当每个断言中的子条件成立，并且所有的断言都成立时，该路由才会生效。
4. **<font style="color:rgb(15, 17, 21);">任何一个断言对象都实现了 </font>**<code>**<font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">Predicate<ServerWebExchange></font>**</code>**<font style="color:rgb(15, 17, 21);"> 接口。可见是基于 Java8 的 Predicate<T>函数式接口实现的。断言对象中封装了配置文件中的子条件。</font>**
5. **<font style="color:rgb(15, 17, 21);">所有的断言对象都有 </font>**<code>**<font style="color:rgb(15, 17, 21);">test()</font>**</code>**<font style="color:rgb(15, 17, 21);"> 方法，方法返回 true 表示断言通过，false 表示断言失败。</font>**
6. **<font style="color:rgb(15, 17, 21);">断言对象是由断言工厂创建的，Gateway 内置了 12 个断言工厂，每个工厂都可以生产断言对象</font>**

![1753943265093-b958c273-5e33-46e1-a8d0-10c2dbaef889.png](./img/C5A73RUtEIWmeSk5/1753943265093-b958c273-5e33-46e1-a8d0-10c2dbaef889-365725.png)

```plain
After：检查当前时间是否晚于指定时间，不是就不匹配。
Before：检查当前时间是否早于指定时间，不是就不匹配。
Between：检查当前时间是否在两个时间点之间，不在就不匹配。
Cookie：检查请求是否带了指定Cookie，没带就不匹配。
Header：检查请求头是否有指定头且值匹配，没有就不匹配。
Host：检查请求域名是不是指定的域名，不是就不匹配。
Method：检查HTTP方法是不是指定的方法，不是就不匹配。
Path：检查请求路径是不是指定模式，不是就不匹配。
Query：检查URL参数有没有指定键值对，没有就不匹配。
RemoteAddr：检查客户端IP在不在指定网段，不在就不匹配。
Weight：按配置的权重概率决定是否匹配（用于流量分发）。
XForwardedRemoteAddr：检查代理转发的原始IP在不在指定网段，不在就不匹配。
```

7. 断言的实现原理：**<font style="color:rgb(15, 17, 21);">启动时断言工厂根据 application.yml 的配置创建断言对象，</font>****<font style="color:#DF2A3F;">请求到达时</font>****<font style="color:rgb(15, 17, 21);">执行这些断言对象的 test() 方法，该路由对应的所有断言对象的 test()方法 全部返回 true 则路由匹配成功。</font>**

## 断言的写法

**断言的编写方式有两种：**

1. **短写法**
2. **全写法**

### 官方文档的描述

![1753944123023-91c508aa-2375-4660-9c3a-20d2a32d971c.png](./img/C5A73RUtEIWmeSk5/1753944123023-91c508aa-2375-4660-9c3a-20d2a32d971c-230408.png)

### 全写法

以 `Path`断言为例，来学习它的全写法。

![1753944460790-75686389-dc55-4cee-87a2-e4f132061a2a.png](./img/C5A73RUtEIWmeSk5/1753944460790-75686389-dc55-4cee-87a2-e4f132061a2a-700054.png)

![1753944510971-05404dcc-c721-4cbd-8757-a75e91abef3a.png](./img/C5A73RUtEIWmeSk5/1753944510971-05404dcc-c721-4cbd-8757-a75e91abef3a-250981.png)

![1753944562842-fdb53cac-9efc-4342-aa9b-53ae002ac0c7.png](./img/C5A73RUtEIWmeSk5/1753944562842-fdb53cac-9efc-4342-aa9b-53ae002ac0c7-935796.png)

我们之前编写的就是短写法，现在我们将 `order-route`路由中的断言 Path 的短写法修改为全写法：

![1753945651950-e9c0375c-98f2-49c1-a479-c55bc5319c51.png](./img/C5A73RUtEIWmeSk5/1753945651950-e9c0375c-98f2-49c1-a479-c55bc5319c51-611861.png)

现在的问题是：name 怎么写？args 怎么写？

以 Path 断言为例，找到 Path 对应断言工厂类，如下：

![1753944905011-d3b0b821-b24c-40b6-acda-965ae1c33733.png](./img/C5A73RUtEIWmeSk5/1753944905011-d3b0b821-b24c-40b6-acda-965ae1c33733-643142.png)

name 的写法：将 `PathRoutePredicateFactory`的 `RoutePredicateFactory`去掉，剩下的 `Path`就是 name 的写法。

args 的写法：args 的写法取决于 `PathRoutePredicateFactory`类中提供的内部类：Config，Config 中都有哪些数据，args 就可以写啥：

![1753945005571-62841aca-64ca-47f6-a051-a1119c2b49cc.png](./img/C5A73RUtEIWmeSk5/1753945005571-62841aca-64ca-47f6-a051-a1119c2b49cc-760557.png)

表示 args 中可以编写 `patterns`和 `matchTrailingSlash`两个属性。

具体配置如下：

![1753945615949-a912de86-3f59-4b99-b6d4-35ec91b55c44.png](./img/C5A73RUtEIWmeSk5/1753945615949-a912de86-3f59-4b99-b6d4-35ec91b55c44-446935.png)

测试，看看 `/api/order/read`是否仍然可用：

![1753945690793-5ca50f87-62cc-4b8d-a425-48aff08b45f6.png](./img/C5A73RUtEIWmeSk5/1753945690793-5ca50f87-62cc-4b8d-a425-48aff08b45f6-199302.png)

最后再给大家说一个小技巧，以后断言的 `name`怎么写？可以找到 `RoutePredicateFactory`类，然后找到这个类下的所有子类，如下图：

![1753945763889-3d453973-5800-4087-b2f8-258f22886f37.png](./img/C5A73RUtEIWmeSk5/1753945763889-3d453973-5800-4087-b2f8-258f22886f37-435412.png)

以上这些类名的第一个单词就是 `name`。

## Query 断言

先来看看 `Query`断言的 `args`怎么配置？

先找到 `QueryRoutePredicateFactory`类，代码如下：

![1770346240284-e061801a-468e-4db1-9571-5b99d60f32d5.png](./img/C5A73RUtEIWmeSk5/1770346240284-e061801a-468e-4db1-9571-5b99d60f32d5-753585.png)

通过代码可以看出 `Query`断言的 `args`需要两个参数：一个是 `param`用来指定查询参数名，另一个是 `regexp`用来指定查询参数的值。

\*\*需求：\*\*当请求路径是 `/s`，并且提交的查询参数为 `wd=springcloud`时，走百度

Query 全写法如下：

![1753946519501-47c89a91-9dd9-4874-a48b-d7b84c3dbe18.png](./img/C5A73RUtEIWmeSk5/1753946519501-47c89a91-9dd9-4874-a48b-d7b84c3dbe18-624985.png)

测试：

1. 当发送的请求是：<http://localhost/s>

![1753946840727-9640c1c9-cd50-4779-8395-2aca72a09b2f.png](./img/C5A73RUtEIWmeSk5/1753946840727-9640c1c9-cd50-4779-8395-2aca72a09b2f-010451.png)

2. 当发送的请求是：<http://localhost/s?wd=java>

![1753946858463-3bf9c886-a8f8-42a3-a7b2-659c5a19446b.png](./img/C5A73RUtEIWmeSk5/1753946858463-3bf9c886-a8f8-42a3-a7b2-659c5a19446b-633206.png)

3. 当发送的请求是：<http://localhost/s?wd=springcloud>

![1753946877414-26ba624a-c971-4c73-8fc3-32c6447fbd3c.png](./img/C5A73RUtEIWmeSk5/1753946877414-26ba624a-c971-4c73-8fc3-32c6447fbd3c-344199.png)

配置了以上的 `Path`和 `Query`断言之后，只有当请求路径是：<http://localhost/s?wd=springcloud> 的时候，才能匹配到该路由。

\*\*以上 \*\*<code>**Path**</code>\*\*和 \*\*<code>**Query**</code>**断言的短写法是：**

![1753947009154-d4fda9ac-16d9-49c2-a733-7ba5b79b0df1.png](./img/C5A73RUtEIWmeSk5/1753947009154-d4fda9ac-16d9-49c2-a733-7ba5b79b0df1-156202.png)

## 自定义断言工厂

如果 Gateway 默认提供的断言无法满足业务需求，可以自行编写断言工厂。不过要遵循下面的编写规范。

我要实现这样一个断言，如下代码：

![1753947270171-da40e9f1-aae5-4a1c-803c-765626aca3c4.png](./img/C5A73RUtEIWmeSk5/1753947270171-da40e9f1-aae5-4a1c-803c-765626aca3c4-892516.png)

添加一个自定义的 `Vip`断言。

以上配置表示，当同时满足以上的 3 个断言后才会走百度搜索路由。

其中 `Path`断言和 `Query`断言都是 Spring Cloud Gateway 内置的。

`Vip`断言则需要我们自己写一个。

照葫芦画瓢就行，看看 `QueryRoutePredicateFactory`是怎么写的，我们 `VipRoutePredicateFactory`就怎么写：在 `gateway`项目中创建包 `com.jkweilai.gateway.predicate`，创建类 `VipRoutePredicateFactory`，编写代码如下：

```java
package com.jkweilai.gateway.predicate;

import jakarta.validation.constraints.NotEmpty;
import org.springframework.cloud.gateway.handler.predicate.AbstractRoutePredicateFactory;
import org.springframework.cloud.gateway.handler.predicate.GatewayPredicate;
import org.springframework.http.server.reactive.ServerHttpRequest;
import org.springframework.stereotype.Component;
import org.springframework.util.StringUtils;
import org.springframework.validation.annotation.Validated;
import org.springframework.web.server.ServerWebExchange;

import java.util.Arrays;
import java.util.List;
import java.util.function.Predicate;

@Component
public class VipRoutePredicateFactory extends AbstractRoutePredicateFactory<VipRoutePredicateFactory.Config> {

    // 无参数构造方法必须提供，让断言工厂使用Config配置。
    public VipRoutePredicateFactory() {
        super(Config.class);
    }

    // 短格式的参数顺序
    @Override
    public List<String> shortcutFieldOrder() {
        return Arrays.asList("name", "value");
    }

    // 具体的判断规则
    @Override
    public Predicate<ServerWebExchange> apply(Config config) {
        return new GatewayPredicate() {
            // 返回true表示断言通过，false表示不通过。
            @Override
            public boolean test(ServerWebExchange serverWebExchange) {
                // 断言的核心判断规则
                ServerHttpRequest request = serverWebExchange.getRequest();
                String value = request.getQueryParams().getFirst(config.name);
                return StringUtils.hasText(value) && value.equals(config.value);
            }
        };
    }

    // 具体的断言配置
    @Validated
    public static class Config {

        @NotEmpty
        private String name;

        private String value;

        public String getName() {
            return name;
        }

        public void setName(String name) {
            this.name = name;
        }

        public String getValue() {
            return value;
        }

        public void setValue(String value) {
            this.value = value;
        }
    }
}

```

在 `application-route.yml`中进行断言的配置，代码如下：

![1753948258242-19641023-0bfa-4113-bddd-871d74bcdd2f.png](./img/C5A73RUtEIWmeSk5/1753948258242-19641023-0bfa-4113-bddd-871d74bcdd2f-208350.png)

测试：

1. 发送请求：<http://localhost/s>

![1753948305820-5070f9f7-a89e-41f5-a01a-054413b3e23b.png](./img/C5A73RUtEIWmeSk5/1753948305820-5070f9f7-a89e-41f5-a01a-054413b3e23b-535044.png)

2. 发送请求：<http://localhost/s?wd=springcloud>

![1753948324899-b3ce6cf8-3705-4e22-921d-14c2b7c54dd2.png](./img/C5A73RUtEIWmeSk5/1753948324899-b3ce6cf8-3705-4e22-921d-14c2b7c54dd2-741944.png)

3. 发送请求：<http://localhost/s?wd=springcloud&user=laodu>

![1753948351681-08f9b212-6e4f-45b4-bace-d88ad0538b73.png](./img/C5A73RUtEIWmeSk5/1753948351681-08f9b212-6e4f-45b4-bace-d88ad0538b73-009016.png)

4. 发送请求：<http://localhost/s?wd=springcloud&user=jkweilai>

![1753948368148-8267f159-5edd-4331-9e3b-951368fbc12b.png](./img/C5A73RUtEIWmeSk5/1753948368148-8267f159-5edd-4331-9e3b-951368fbc12b-839154.png)

# 过滤器

## 过滤器概述

Gateway 过滤器的实现原理和 JavaWeb 中过滤器的原理相同。都可以在到达目标之前以及之后添加过滤规则：

![1753958289524-bcc59084-5866-4999-aa9b-404a1f21e9aa.png](./img/C5A73RUtEIWmeSk5/1753958289524-bcc59084-5866-4999-aa9b-404a1f21e9aa-194576.png)

Gateway 过滤器的配置方式和断言类似，在配置路由规则时可以指定该路由的多个过滤器：

![1753958547016-686f5d3b-ce19-4793-b747-37425284cbd3.png](./img/C5A73RUtEIWmeSk5/1753958547016-686f5d3b-ce19-4793-b747-37425284cbd3-848939.png)

Gateway 内置了很多过滤器（38 个），官方文档的例子也非常详细：

![1753958648180-af13632d-97d5-47b5-9745-6b7030265152.png](./img/C5A73RUtEIWmeSk5/1753958648180-af13632d-97d5-47b5-9745-6b7030265152-415871.png)

和断言一样，过滤器底层也是基于  **过滤器工厂**  实现的。

**38 个过滤器：**

1. **<font style="color:rgb(64, 64, 64);">AddRequestHeader</font>**<font style="color:rgb(64, 64, 64);">：为请求添加指定的头信息。</font>
2. **<font style="color:rgb(64, 64, 64);">AddRequestHeadersIfNotPresent</font>**<font style="color:rgb(64, 64, 64);">：仅在请求头不存在时添加指定的头信息。</font>
3. **<font style="color:rgb(64, 64, 64);">AddRequestParameter</font>**<font style="color:rgb(64, 64, 64);">：为请求添加指定的查询参数。</font>
4. **<font style="color:#DF2A3F;">AddResponseHeader</font>**<font style="color:rgb(64, 64, 64);">：为响应添加指定的头信息。</font>
5. **<font style="color:rgb(64, 64, 64);">CircuitBreaker</font>**<font style="color:rgb(64, 64, 64);">：提供熔断机制，防止服务雪崩。</font>
6. **<font style="color:rgb(64, 64, 64);">CacheRequestBody</font>**<font style="color:rgb(64, 64, 64);">：缓存请求体，供后续过滤器或服务使用。</font>
7. **<font style="color:rgb(64, 64, 64);">DedupeResponseHeader</font>**<font style="color:rgb(64, 64, 64);">：去除响应头中的重复值。</font>
8. **<font style="color:rgb(64, 64, 64);">FallbackHeaders</font>**<font style="color:rgb(64, 64, 64);">：在熔断时添加自定义的异常头信息。</font>
9. **<font style="color:rgb(64, 64, 64);">JsonToGrpc</font>**<font style="color:rgb(64, 64, 64);">：将JSON请求转换为gRPC格式的请求。</font>
10. **<font style="color:rgb(64, 64, 64);">LocalResponseCache</font>**<font style="color:rgb(64, 64, 64);">：在网关本地缓存响应数据。</font>
11. **<font style="color:rgb(64, 64, 64);">MapRequestHeader</font>**<font style="color:rgb(64, 64, 64);">：将请求头的值映射到另一个请求头。</font>
12. **<font style="color:rgb(64, 64, 64);">ModifyRequestBody</font>**<font style="color:rgb(64, 64, 64);">：修改请求体的内容。</font>
13. **<font style="color:rgb(64, 64, 64);">ModifyResponseBody</font>**<font style="color:rgb(64, 64, 64);">：修改响应体的内容。</font>
14. **<font style="color:rgb(64, 64, 64);">PrefixPath</font>**<font style="color:rgb(64, 64, 64);">：为请求路径添加前缀。</font>
15. **<font style="color:rgb(64, 64, 64);">PreserveHostHeader</font>**<font style="color:rgb(64, 64, 64);">：保留原始请求的Host头信息。</font>
16. **<font style="color:rgb(64, 64, 64);">RedirectTo</font>**<font style="color:rgb(64, 64, 64);">：将请求重定向到指定URL。</font>
17. **<font style="color:rgb(64, 64, 64);">RemoveJsonAttributesResponseBody</font>**<font style="color:rgb(64, 64, 64);">：移除响应体中的指定JSON属性。</font>
18. **<font style="color:rgb(64, 64, 64);">RemoveRequestHeader</font>**<font style="color:rgb(64, 64, 64);">：移除请求中的指定头信息。</font>
19. **<font style="color:rgb(64, 64, 64);">RemoveRequestParameter</font>**<font style="color:rgb(64, 64, 64);">：移除请求中的指定查询参数。</font>
20. **<font style="color:rgb(64, 64, 64);">RemoveResponseHeader</font>**<font style="color:rgb(64, 64, 64);">：移除响应中的指定头信息。</font>
21. **<font style="color:rgb(64, 64, 64);">RequestHeaderSize</font>**<font style="color:rgb(64, 64, 64);">：限制请求头的大小。</font>
22. **<font style="color:rgb(64, 64, 64);">RequestRateLimiter</font>**<font style="color:rgb(64, 64, 64);">：限制请求速率（基于令牌桶或漏桶算法）。</font>
23. **<font style="color:rgb(64, 64, 64);">RewriteLocationResponseHeader</font>**<font style="color:rgb(64, 64, 64);">：重写响应中的Location头信息（如重定向URL）。</font>
24. **<font style="color:#DF2A3F;">RewritePath</font>**<font style="color:rgb(64, 64, 64);">：重写请求路径（支持正则替换）。</font>
25. **<font style="color:rgb(64, 64, 64);">RewriteRequestParameter</font>**<font style="color:rgb(64, 64, 64);">：重写请求中的查询参数。</font>
26. **<font style="color:rgb(64, 64, 64);">RewriteResponseHeader</font>**<font style="color:rgb(64, 64, 64);">：重写响应头中的值（支持正则替换）。</font>
27. **<font style="color:rgb(64, 64, 64);">SaveSession</font>**<font style="color:rgb(64, 64, 64);">：确保会话状态在转发请求前保存（如Spring Session）。</font>
28. **<font style="color:rgb(64, 64, 64);">SecureHeaders</font>**<font style="color:rgb(64, 64, 64);">：自动添加安全相关的响应头（如CSP、XSS保护）。</font>
29. **<font style="color:rgb(64, 64, 64);">SetPath</font>**<font style="color:rgb(64, 64, 64);">：直接设置请求路径（覆盖原路径）。</font>
30. **<font style="color:rgb(64, 64, 64);">SetRequestHeader</font>**<font style="color:rgb(64, 64, 64);">：设置（覆盖）请求头的值。</font>
31. **<font style="color:rgb(64, 64, 64);">SetResponseHeader</font>**<font style="color:rgb(64, 64, 64);">：设置（覆盖）响应头的值。</font>
32. **<font style="color:rgb(64, 64, 64);">SetStatus</font>**<font style="color:rgb(64, 64, 64);">：设置响应的HTTP状态码。</font>
33. **<font style="color:rgb(64, 64, 64);">StripPrefix</font>**<font style="color:rgb(64, 64, 64);">：移除请求路径的前缀部分。</font>
34. **<font style="color:rgb(64, 64, 64);">Retry</font>**<font style="color:rgb(64, 64, 64);">：对失败请求进行重试（可配置条件）。</font>
35. **<font style="color:rgb(64, 64, 64);">RequestSize</font>**<font style="color:rgb(64, 64, 64);">：限制请求体的大小。</font>
36. **<font style="color:rgb(64, 64, 64);">SetRequestHostHeader</font>**<font style="color:rgb(64, 64, 64);">：设置（覆盖）请求的Host头信息。</font>
37. **<font style="color:rgb(64, 64, 64);">TokenRelay</font>**<font style="color:rgb(64, 64, 64);">：将OAuth2令牌中继到下游服务。</font>
38. **<font style="color:rgb(64, 64, 64);">Default Filters</font>**<font style="color:rgb(64, 64, 64);">：全局默认过滤器，自动应用于所有路由。</font>

## 过滤器的基本使用

我们用 `RewritePath`和 `AddResponseHeader`来演示过滤器的基本用法。

### RewritePath

`RewritePath`过滤器可以对请求路径进行重写。

现在 `OrderController`中，每一个 Web 接口的请求路径都以 `/api/order`开头。

使用 `RewritePath`过滤器可以实现路径重写，这样 `OrderController`中所有的路径就不需要添加 `/api/order`前缀了。

包括在 `OrderController`类上也不需要添加 `@RequestMapping("/api/order")`注解了。

配置如下：

![1753959677970-5ff65354-62bf-4051-a952-703dc5fcbc43.png](./img/C5A73RUtEIWmeSk5/1753959677970-5ff65354-62bf-4051-a952-703dc5fcbc43-947727.png)

```yaml
          filters:
            - RewritePath=/api/order/?(?<segment>.*), /$\{segment}
```

第一个参数 `/api/order/?(?<segment>.*)` 是原始 Path，第二个参数 `/$\{segment}` 是重写之后的 Path。

例如：`/api/order/create` 重写之后是 `/create`

\*\*将 \*\*<code>**OrderController**</code>\*\*中所有 Web 接口的请求路径的前缀 \*\*<code>**/api/order**</code>**删除掉，进行测试，看看是否可以正常访问：**

![1753959869018-2142ea89-d83e-4097-b850-79fcc1000b8c.png](./img/C5A73RUtEIWmeSk5/1753959869018-2142ea89-d83e-4097-b850-79fcc1000b8c-810787.png)

![1753959883845-c64f0611-e524-4169-b76a-ee603528d138.png](./img/C5A73RUtEIWmeSk5/1753959883845-c64f0611-e524-4169-b76a-ee603528d138-271920.png)

没问题，一切正常。

### AddResponseHeader

这个过滤器可以添加响应头信息，发送请求：<http://localhost/api/order/read>，我们来看当前的响应头信息有哪些：

![1753960028840-91dbc044-f1e9-4937-9806-d1ca021f5506.png](./img/C5A73RUtEIWmeSk5/1753960028840-91dbc044-f1e9-4937-9806-d1ca021f5506-364057.png)

针对这个路由，我希望响应头中添加这样的信息：<code><font style="color:rgb(3, 47, 98);">X-Response-Red: Blue</font></code>

配置过滤器：

![1753960160699-9493bb5a-f4d6-4b51-8c9f-662cebee53d0.png](./img/C5A73RUtEIWmeSk5/1753960160699-9493bb5a-f4d6-4b51-8c9f-662cebee53d0-718725.png)

```yaml
            - AddResponseHeader=X-Response-Red, Blue
```

测试结果如下：

![1753960204930-3c936e4e-2e16-4407-9460-b1baa254872e.png](./img/C5A73RUtEIWmeSk5/1753960204930-3c936e4e-2e16-4407-9460-b1baa254872e-919107.png)

## Default Filters

如果你希望一个过滤器能够应用于所有的路由，可以使用 `spring.cloud.gateway.default-filters`。

```yaml
spring:
  cloud:
    gateway:
      default-filters:
        - AddResponseHeader=X-Response-Red, Blue
```

## Global Filters

### 实现记录请求耗时的全局过滤器

在 `gateway`项目中引入 `lombok`，因为要在程序中使用 `@Slf4j`记录日志。

编写全局过滤器，用来记录每一个请求的耗时：

```java
package com.jkweilai.gateway.filter;

import lombok.extern.slf4j.Slf4j;
import org.springframework.cloud.gateway.filter.GatewayFilterChain;
import org.springframework.cloud.gateway.filter.GlobalFilter;
import org.springframework.core.Ordered;
import org.springframework.http.server.reactive.ServerHttpRequest;
import org.springframework.http.server.reactive.ServerHttpResponse;
import org.springframework.stereotype.Component;
import org.springframework.web.server.ServerWebExchange;
import reactor.core.publisher.Mono;

@Component
@Slf4j
public class RtGlobalFilter implements GlobalFilter, Ordered {
    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        // 前置过滤
        ServerHttpRequest request = exchange.getRequest();
        ServerHttpResponse response = exchange.getResponse();

        String uri = request.getURI().toString();
        long begin = System.currentTimeMillis();
        log.info("uri:{}开始，时间{}", uri, begin);
        // =====================以上是前置过滤========================

        // 放行
        Mono<Void> execution = chain.filter(exchange).doFinally((result) -> {
            // 注意：响应式编程的后置过滤需要编写到 doFinally 方法中。
            // doFinally 是响应式编程的"最终回调"，无论请求成功、失败还是取消，它都会在响应式流结束时执行
            long end = System.currentTimeMillis();
            log.info("uri:{}结束，耗时:{}", uri, end - begin);
        });

        return execution;
    }

    // 返回值决定了优先级，值越小优先级越高。
    @Override
    public int getOrder() {
        return 0;
    }
}

```

需要注意的是：响应式编程的后置过滤规则写法和 JavaWeb 是不一样的。

测试结果，在 gateway 的控制台查看日志输出：

![1753961804186-c55b3ec4-b111-4977-8798-7d48ea32d511.png](./img/C5A73RUtEIWmeSk5/1753961804186-c55b3ec4-b111-4977-8798-7d48ea32d511-360401.png)

![1753961817034-342c0af8-3928-4561-87ae-147dbe0576ec.png](./img/C5A73RUtEIWmeSk5/1753961817034-342c0af8-3928-4561-87ae-147dbe0576ec-394290.png)

### 全局过滤器、默认过滤器、路由过滤器区别

1. **<font style="color:rgb(6, 10, 38);">全局过滤器</font>**<font style="color:rgb(6, 10, 38);">：通过 Java 代码实现，作用于所有路由。</font>
2. **<font style="color:rgb(6, 10, 38);">默认过滤器</font>**<font style="color:rgb(6, 10, 38);">：通过配置文件定义，作用于所有路由。</font>
3. **<font style="color:rgb(6, 10, 38);">路由过滤器</font>**<font style="color:rgb(6, 10, 38);">：仅作用于</font>**<font style="color:rgb(6, 10, 38);">单个指定路由</font>**<font style="color:rgb(6, 10, 38);">，在该路由下显式配置。</font>
4. **<font style="color:rgb(6, 10, 38);">执行顺序</font>**<font style="color:rgb(6, 10, 38);">：路由匹配成功后，三类过滤器被合并为一个链，</font>**<font style="color:rgb(6, 10, 38);">统一按 </font>**<code>**<font style="color:rgb(6, 10, 38);">order</font>**</code>**<font style="color:rgb(6, 10, 38);"> 值排序执行（值越小，优先级越高）</font>**<font style="color:rgb(6, 10, 38);">。</font>

## 自定义过滤器工厂

Gateway 中提供了很多过滤器工厂，但实际开发中可能还是无法满足所有的需求。此时可以采用自定义过滤器工厂的方式来满足特定需求。

和自定义断言工厂类似，照葫芦画瓢即可。以 `AddResponseHeaderGatewayFilterFactory`为例。

**需求：编写一个过滤器工厂，过滤器工厂生产的过滤器可以给响应头添加一个一次性的 Token，这个 Token 可以是 uuid 生成，也可以是 jwt 生成，通过配置可以指定配置方式。**

创建软件包：com.jkweilai.gateway.filter。创建类：OnceTokenGatewayFilterFactory。编写代码如下：

```java
package com.jkweilai.gateway.filter;

import org.springframework.cloud.gateway.filter.GatewayFilter;
import org.springframework.cloud.gateway.filter.GatewayFilterChain;
import org.springframework.cloud.gateway.filter.factory.AbstractNameValueGatewayFilterFactory;
import org.springframework.http.HttpHeaders;
import org.springframework.http.server.reactive.ServerHttpResponse;
import org.springframework.stereotype.Component;
import org.springframework.web.server.ServerWebExchange;
import reactor.core.publisher.Mono;

import java.util.UUID;

@Component
public class OnceTokenGatewayFilterFactory extends AbstractNameValueGatewayFilterFactory {
    @Override
    public GatewayFilter apply(NameValueConfig config) {
        // 生产一个过滤器对象
        return new GatewayFilter() {
            @Override
            public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
                // 因为是对响应进行过滤，因此一上来就应该放行
                Mono<Void> execution = chain.filter(exchange);
                // 放行后，then表示然后，在then中启动一个异步线程来完成向响应头中添加数据
                return execution.then(Mono.fromRunnable(() -> {
                    ServerHttpResponse response = exchange.getResponse();
                    HttpHeaders headers = response.getHeaders();
                    String value = config.getValue();
                    if("uuid".equalsIgnoreCase(value)){
                        value = UUID.randomUUID().toString();
                    }
                    if("jwt".equalsIgnoreCase(value)){
                        value = "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNzE5ODQ2MDAwLCJleHAiOjE3MTk4NDk2MDB9.7fXy5XZvZ3Kj9lQyWw8Xo6dT7rR1gH2qY4bN7cP0uM";
                    }
                    headers.add(config.getName(), value);
                }));
            }
        };
    }
}

```

在 `application-route.yml`中编写以下的配置，使用这个 `OnceToken`过滤器：

![1753969676992-04b33616-1679-49be-b65d-99e387cde939.png](./img/C5A73RUtEIWmeSk5/1753969676992-04b33616-1679-49be-b65d-99e387cde939-108981.png)

测试看看，对于 `/api/order/**`的响应，在响应头中有没有一次性 Token：

![1753969754345-8751ffde-2218-4633-80ca-a179ba42269b.png](./img/C5A73RUtEIWmeSk5/1753969754345-8751ffde-2218-4633-80ca-a179ba42269b-402323.png)

到此，我们就自定义了一个简单的过滤器工厂。

# 全局跨域

对于分布式系统来说，项目前后端分离，对于前端系统来说发送 ajax 请求访问后端的微服务，一定存在跨域的问题。

## 单体项目的跨域问题

**第一种方式：SpringMVC 提供的配置类方式。**

```java
@Configuration
public class CorsConfig implements WebMvcConfigurer {

    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/**")
                .allowedOriginPatterns("*")
                .allowCredentials(true)
                .allowedMethods("GET", "POST", "DELETE", "PUT", "PATCH")
                .allowedHeaders("*")
                .maxAge(3600);
    }
}
```

**第二种方式：配置文件方式也可以**

```yaml
spring:
  mvc:
    cors:
      allowed-origins: "http://localhost:3000,https://your-domain.com"
      allowed-methods: "GET,POST,PUT,DELETE,PATCH,OPTIONS"
      allowed-headers: "*"
      allow-credentials: true
      max-age: 3600
```

\*\*第三种方式：使用 SpringMVC 中的 \*\*<code>**CorsFilter**</code>**也可以**

```java
@Bean
public CorsFilter corsFilter() {
    CorsConfiguration config = new CorsConfiguration();
    config.setAllowCredentials(true);
    config.addAllowedOrigin("http://localhost:3000");
    config.addAllowedHeader("*");
    config.addAllowedMethod("*");
    
    UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
    source.registerCorsConfiguration("/**", config);
    
    return new CorsFilter(source);
}
```

但以上无论哪种方式，都是**针对单体项目**的。

## 分布式项目的全局跨域

对于分布式项目来说，服务众多，可以通过 Gateway 进行全局跨域设置。比较方便。

Gateway 官方文档中有关于全局跨域的描述：

![1753970764568-cc330fe7-8bd4-4206-ac89-40f9574c1428.png](./img/C5A73RUtEIWmeSk5/1753970764568-cc330fe7-8bd4-4206-ac89-40f9574c1428-934214.png)

如果允许所有资源跨域，可以这样配置：

```yaml
spring:
  cloud:
    gateway:
      globalcors:
        cors-configurations:
          '[/**]':                             # 匹配所有路径
            allowed-origin-patterns: '*'       # 允许所有来源
            allowed-headers: '*'               # 允许所有请求头
            allowed-methods: '*'               # 允许所有HTTP方法
```

测试一下，看看响应头中是否有允许跨域的信息：

![1753971121694-ec9d3b38-2b86-4168-b7e4-0d6e9196a0a9.png](./img/C5A73RUtEIWmeSk5/1753971121694-ec9d3b38-2b86-4168-b7e4-0d6e9196a0a9-713174.png)

# 微服务之间的调用

1. 在分布式系统当中，微服务之间的远程调用默认是不会经过网关的，是直接调用。
2. 如果要让微服务之间远程调用也经过网关，可以做以下设置：

![1753971569351-02caccca-ad18-488c-b67c-9cc1e375b9bf.png](./img/C5A73RUtEIWmeSk5/1753971569351-02caccca-ad18-488c-b67c-9cc1e375b9bf-492976.png)

3. 但在实际开发中，微服务之间的远程调用尽量不要走网关，因为网关主要是为了方便前端系统的。


> 更新: 2026-02-06 10:51:00  
> 原文: <https://www.yuque.com/dujubin/java/icm16un205x8g1os>