# XXL-JOB

# 什么是任务调度

任务调度(Task Scheduling)是指在预定的时间或条件下自动执行特定任务的过程。在Java开发中，任务调度允许开发者安排代码在未来的某个时间点执行，或者按照固定的时间间隔重复执行。

简单来说，就像你设置闹钟一样：

* 单次执行：比如设置早上7点的闹钟
* 重复执行：比如设置工作日每天早上7点的重复闹钟

# Java中任务调度的核心概念

1. **任务(Task)**：需要被执行的代码逻辑
2. **触发器(Trigger)**：决定任务何时执行的规则
3. **调度器(Scheduler)**：负责管理任务和触发器，确保任务按时执行

# Java中实现任务调度的主要方式

## Timer和TimerTask（单线程本质）

```java
import java.util.Timer;
import java.util.TimerTask;

public class BasicScheduler {
    public static void main(String[] args) {
        Timer timer = new Timer();
        
        // 延迟1秒后执行，只执行一次
        timer.schedule(new TimerTask() {
            @Override
            public void run() {
                System.out.println("执行一次任务 - " + new Date());
            }
        }, 1000);
        
        // 延迟2秒后执行，之后每隔3秒重复执行
        timer.scheduleAtFixedRate(new TimerTask() {
            @Override
            public void run() {
                System.out.println("重复执行任务 - " + new Date());
            }
        }, 2000, 3000);
    }
}
```

**缺点**：功能简单，不适合复杂调度需求，并且Timer底层执行任务是单线程的本质。

**Timer的单线程本质：**

1. 内部只有一个线程（名为"Timer-0"的线程）
2. 所有任务放入优先队列，按执行时间排序
3. 执行流程：

```java
while (true) {
    TimerTask task = queue.poll(); // 取最早的任务
    if (task != null) {
        task.run(); // 同步执行（阻塞后续任务）
    }
}
```

可以编写程序测试一下，给排在前面的任务添加阻塞代码，观察执行结果：

```java
// 一个Timer对象
Timer timer = new Timer();
// 任务1
timer.schedule(new TimerTask() {
    @Override
    public void run() {
        System.out.println("阻塞开始" + new Date());
        // 阻塞
        try {
            Thread.sleep(3000);
        } catch (InterruptedException e) {
            throw new RuntimeException(e);
        }
        System.out.println("阻塞结束" + new Date());
    }
}, 1000);
// 任务2
timer.schedule(new TimerTask() {
    @Override
    public void run() {
        System.out.println("普通任务" + new Date());
    }
}, 1000);
```

执行结果说明了Timer本质上是单线程的方式：

![1744637909072-461d28c0-c910-4276-826f-31ba411150b8.png](./img/0-bjO3cCLcTiQ7Td/1744637909072-461d28c0-c910-4276-826f-31ba411150b8-390900.png)

## ScheduledExecutorService（并发方式）

```java
import java.util.concurrent.Executors;
import java.util.concurrent.ScheduledExecutorService;
import java.util.concurrent.TimeUnit;

public class ExecutorScheduler {
    public static void main(String[] args) {
        // ExecutorService 是JUC包提供的线程池
        // ScheduledExecutorService 是JUC包提供的专门负责任务调度的线程池（ScheduledExecutorService 是 ExecutorService的子类。）
        ScheduledExecutorService executor = Executors.newScheduledThreadPool(2);
        
        // 延迟3秒后执行
        executor.schedule(() -> {
            System.out.println("延迟执行任务 - " + new Date());
        }, 3, TimeUnit.SECONDS);
        
        // 延迟5秒后执行，之后每隔2秒重复执行
        executor.scheduleAtFixedRate(() -> {
            System.out.println("定期执行任务 - " + new Date());
        }, 5, 2, TimeUnit.SECONDS);
    }
}
```

**优点**：线程池管理，更灵活，功能更强大。

编写程序测试一下，看看`ScheduleExecutorService`多任务处理时是不是真正的异步：

```java
ScheduledExecutorService executor = Executors.newScheduledThreadPool(2);

// 任务1
executor.schedule(() -> {
    System.out.println("阻塞任务开始：" + new Date());
    try {
        Thread.sleep(3000);
    } catch (InterruptedException e) {
        throw new RuntimeException(e);
    }
    System.out.println("阻塞任务结束：" + new Date());
}, 1, TimeUnit.SECONDS);

// 任务2
executor.schedule(() -> {
    System.out.println("普通任务：" + new Date());
}, 1, TimeUnit.SECONDS);
```

执行结果如下：

![1744638342122-740e935c-6468-495d-b5d5-01e2574c074e.png](./img/0-bjO3cCLcTiQ7Td/1744638342122-740e935c-6468-495d-b5d5-01e2574c074e-767022.png)

<code>**Timer**</code>**和**<code>**ScheduledExecutorService**</code>**的区别：**

![1744638024854-6f57fdaf-1696-42cc-a3a1-47a102a8d067.png](./img/0-bjO3cCLcTiQ7Td/1744638024854-6f57fdaf-1696-42cc-a3a1-47a102a8d067-417109.png)

## Spring框架的@Scheduled注解（Spring项目常用）

```java
import org.springframework.scheduling.annotation.EnableScheduling;
import org.springframework.scheduling.annotation.Scheduled;
import org.springframework.stereotype.Component;

import java.util.Date;

@Component
@EnableScheduling
public class SpringScheduler {
    
    // 每5秒执行一次
    @Scheduled(fixedRate = 5000)
    public void fixedRateTask() {
        System.out.println("固定频率任务 - " + new Date());
    }
    
    // 每天上午10:15执行
    @Scheduled(cron = "0 15 10 * * ?") // cron表达式：定义任务执行时间规则的字符串格式
    public void cronTask() {
        System.out.println("Cron表达式任务 - " + new Date());
    }
}
```

需要在Spring配置类上添加`@EnableScheduling`注解启用调度功能。

`@Scheduled`默认是同步执行，如果要异步执行需要额外添加 `@Async`注解。

## Quartz框架（企业级调度）

Quartz是一个功能强大的开源作业调度库，支持复杂的调度需求。但在近些年的统计数据来看，Quartz框架使用的越来越少了。

**使用量下降的原因：**

![1744639792374-9e4470e7-f384-4d11-bd25-e9bf4d4f777a.png](./img/0-bjO3cCLcTiQ7Td/1744639792374-9e4470e7-f384-4d11-bd25-e9bf4d4f777a-176268.png)

# 实际开发中的任务调度案例

1. **数据备份与清理**
   * 每天凌晨2点自动备份数据库
   * 每月1号清理3个月前的日志文件
2. **报表生成**
   * 每周一早上6点生成上周销售报表
   * 每月最后一天生成月度财务报表
3. **缓存刷新**
   * 每隔30分钟刷新一次系统缓存
   * 每天零点重置每日访问统计
4. **消息通知**
   * 每天上午9点发送每日待办事项提醒
   * 每月25号发送账单提醒
5. **数据同步**
   * 每隔1小时同步一次不同系统间的用户数据
   * 实时性要求不高的数据批量处理
6. **定时任务监控**
   * 每隔5分钟检查一次系统健康状态
   * 每小时发送一次系统运行状态报告
7. **优惠活动**
   * 特定时间段(如双11)开启优惠活动
   * 活动结束后自动恢复原价

# 选择任务调度方式的建议

1. **简单需求**：使用`ScheduledExecutorService`
2. **Spring项目**：使用`@Scheduled`注解
3. **复杂需求**：使用Quartz框架
4. **分布式环境**：考虑使用\*\* ****<font style="color:#DF2A3F;">Elastic-Job</font>**** **或** ****<font style="color:#DF2A3F;">XXL-JOB</font>**** \*\*等分布式任务调度框架

# 使用任务调度的注意事项

1. 任务执行时间不应过长，否则可能影响后续任务
2. 考虑任务失败的重试机制
3. 在分布式环境中要注意任务重复执行的问题
4. 合理设置线程池大小
5. 记录任务执行日志，便于排查问题

# 为什么需要分布式的任务调度

Spring框架提供的`@Scheduled`注解不够用吗？为什么还需要专门的分布式任务调度框架。

## @Scheduled 的局限性

1. **单机运行**：`@Scheduled`任务只在单个应用实例上运行，在集群环境下会导致任务被多个实例重复执行。
   1. 比如：用户的积分重复添加。用户收到重复的短信通知等。
2. **缺乏故障转移**：如果执行任务的节点宕机，任务不会自动转移到其他可用节点。
3. **无分片能力**：无法将大任务拆分为小任务分发给不同节点并行处理。
4. **监控管理薄弱**：缺乏统一的任务执行监控和管理界面。
5. **动态调整困难**：修改调度配置通常需要重启应用。

## 分布式任务调度框架的优势

1. **集群协调**：确保任务在集群中只执行一次（如Elastic-Job、XXL-JOB）
2. **故障转移**：自动检测故障节点并将任务重新分配
3. **弹性扩缩容**：根据负载动态调整任务分配
4. **任务分片**：支持大数据量任务的并行处理
5. **可视化监控**：提供任务执行历史、成功率等统计信息
6. **动态调度**：支持不停机修改调度策略

# XXL-JOB的介绍

XXL-JOB 是由国内开发者\*\* 许雪里（xu\_xueli）\*\*个人开发并开源的任务调度框架，项目托管在 GitHub 和 Gitee 上。

***

XXL-JOB 是一个**轻量级分布式任务调度框架**，通过中心化的调度器（支持集群）统一管理任务，解决 Spring`@Scheduled`在分布式环境下的任务重复执行问题，并提供任务分片、失败重试、可视化监控等功能。

核心点：**分布式协调 + 避免重复执行 + 运维友好**

XXL-JOB 因其轻量、易用和稳定性，被许多互联网公司接入，例如： 大众点评【美团点评】、京东、滴滴、优信二手车、360金融等。

XXL-JOB 开源社区地址：<https://www.xuxueli.com/xxl-job/>

XXL：可以理解为超大号，类似服装尺码中的 “XXL”，暗示其适用于高负载、分布式场景。

XXL-JOB 架构图：

![1744720108450-a7d00772-867e-4ff4-adc4-dd7e7a38e47c.png](./img/0-bjO3cCLcTiQ7Td/1744720108450-a7d00772-867e-4ff4-adc4-dd7e7a38e47c-417989.png)

**XXL-JOB 架构中的核心部分包括：调度中心、执行器、任务。**

**调度中心（指挥官）：\*\*\*\*<font style="color:rgb(15, 17, 21);">调度中心负责“什么时候、让谁、做什么事”，然后盯着他干完并记录结果。（调度中心是大脑，是最高指挥官）</font>**

**执行器（具体干啥活）：\*\*\*\*<font style="color:rgb(15, 17, 21);">执行器是实际执行业务逻辑的代码单元（@XxlJob注解的方法）</font>**

**任务（什么时候干）：\*\*\*\*<font style="color:rgb(15, 17, 21);">任务是调度中心里的一条配置记录，定义了执行时间、目标执行器和执行参数。</font>**

# 调度中心部署

## 源码下载

gitee地址：<https://gitee.com/xuxueli0323/xxl-job>

下载后解压：

![1744722225300-aaa87349-6bb7-4e7b-b1cc-e5d4e14214a2.png](./img/0-bjO3cCLcTiQ7Td/1744722225300-aaa87349-6bb7-4e7b-b1cc-e5d4e14214a2-327548.png)

## 初始化“调度数据库”

sql脚本位置：/xxl-job/doc/db/tables\_xxl\_job.sql

![1744722378887-bea3ead0-9368-4658-bcd4-15c74273f6d8.png](./img/0-bjO3cCLcTiQ7Td/1744722378887-bea3ead0-9368-4658-bcd4-15c74273f6d8-886194.png)

执行该sql脚本：

![1744722454082-d3b3a136-b37a-4c4f-ac9c-a53176a486b7.png](./img/0-bjO3cCLcTiQ7Td/1744722454082-d3b3a136-b37a-4c4f-ac9c-a53176a486b7-805477.png)

![1744722464766-378b4ba6-a16d-48a3-8a7a-242a71416718.png](./img/0-bjO3cCLcTiQ7Td/1744722464766-378b4ba6-a16d-48a3-8a7a-242a71416718-615939.png)

## 编译源码

将前面下载的源码导入到 IDEA 工具中进行编译。具体操作如下：

1. 将![1744722805975-e889477a-c033-47c0-a94a-7c189b0d31f4.png](./img/0-bjO3cCLcTiQ7Td/1744722805975-e889477a-c033-47c0-a94a-7c189b0d31f4-317278.png)项目拷贝到IDEA的工作目录下。
2. 使用IDEA将这个工程打开即可。

![1744723153361-cfc22bb1-9c23-4764-aa5a-a72cc9387a74.png](./img/0-bjO3cCLcTiQ7Td/1744723153361-cfc22bb1-9c23-4764-aa5a-a72cc9387a74-059801.png)

官方解释：

![1744723196974-75cda34b-a842-4dcb-9007-c681dbaf80dc.png](./img/0-bjO3cCLcTiQ7Td/1744723196974-75cda34b-a842-4dcb-9007-c681dbaf80dc-918650.png)

## 配置部署“调度中心”

调度中心项目：xxl-job-admin

### 调度中心配置

调度中心配置文件地址：/xxl-job/xxl-job-admin/src/main/resources/application.properties

该配置文件当下需要重点修改一下`数据源`的配置。主要修改：url、username、password。

![1744723645122-acdd7031-ae33-4905-b40f-73d31551b1d0.png](./img/0-bjO3cCLcTiQ7Td/1744723645122-acdd7031-ae33-4905-b40f-73d31551b1d0-634720.png)

然后再配置 IDEA 的 Maven，下载项目的 Maven 依赖。

### 执行Spring Boot入口程序

![1744723726029-8ef4adcf-296a-41f2-b957-988a26b98c71.png](./img/0-bjO3cCLcTiQ7Td/1744723726029-8ef4adcf-296a-41f2-b957-988a26b98c71-750486.png)

### 访问“调度中心”

调度中心访问地址：<http://localhost:8080/xxl-job-admin> (该地址执行器将会使用到，作为回调地址)

![1744723984658-0d242b09-4393-4ce6-89ca-9ffeef47b23a.png](./img/0-bjO3cCLcTiQ7Td/1744723984658-0d242b09-4393-4ce6-89ca-9ffeef47b23a-084025.png)

默认登录账号 “admin/123456”, 登录后运行界面如下图所示：

![1744724035600-2dc48981-6257-44be-9c2c-ecf110227bed.png](./img/0-bjO3cCLcTiQ7Td/1744724035600-2dc48981-6257-44be-9c2c-ecf110227bed-819687.png)

# 配置部署“执行器项目”

## 创建Spring Boot项目

![1744724547835-f0d78868-0755-4ae4-87da-cbb51e82a030.png](./img/0-bjO3cCLcTiQ7Td/1744724547835-f0d78868-0755-4ae4-87da-cbb51e82a030-320003.png)

添加`Spring Web`依赖：

![1744724579105-92e935b1-1129-48e8-b711-15726bf78cb0.png](./img/0-bjO3cCLcTiQ7Td/1744724579105-92e935b1-1129-48e8-b711-15726bf78cb0-022603.png)

添加`xxl-job-core`公共依赖：

```xml
<dependency>
  <groupId>com.xuxueli</groupId>
  <artifactId>xxl-job-core</artifactId>
  <version>3.0.0</version>
</dependency>
```

## 执行器项目的配置文件

执行器项目的配置文件`application.properties`

```properties
### 调度中心部署根地址 [选填]：执行器通过这个地址通知调度中心任务的执行结果
xxl.job.admin.addresses=http://127.0.0.1:8080/xxl-job-admin
### 调度中心通讯TOKEN [选填]：非空时启用；
xxl.job.admin.accessToken=default_token
### 执行器连接调度中心时的超时时间
xxl.job.admin.timeout=3
### 执行器AppName [选填]
xxl.job.executor.appname=xxl-job-executor-sample
### 告诉调度中心，我执行器所在的地址。
xxl.job.executor.address=
### 执行器IP 
xxl.job.executor.ip=127.0.0.1
### 执行器端口号
xxl.job.executor.port=9999
### 执行器运行日志文件存储磁盘路径 [选填]
xxl.job.executor.logpath=/data/applogs/xxl-job/jobhandler
### 执行器日志文件保存天数 [选填]
xxl.job.executor.logretentiondays=30

server.port=8088
```

注意：最好配置上<code><font style="color:#080808;background-color:#ffffff;">server.port=8088</font></code><font style="color:#080808;background-color:#ffffff;">，因为调度中心已经将8080占用了。</font>

## 执行器组件配置

编写一个配置类，来进行执行器组件的配置：

```java
@Configuration
public class XxlJobConfig {
    @Value("${xxl.job.admin.addresses}")
    private String adminAddresses;

    @Value("${xxl.job.admin.accessToken}")
    private String accessToken;

    @Value("${xxl.job.executor.appname}")
    private String appname;

    @Value("${xxl.job.executor.address}")
    private String address;

    @Value("${xxl.job.executor.ip}")
    private String ip;

    @Value("${xxl.job.executor.port}")
    private int port;

    @Value("${xxl.job.executor.logpath}")
    private String logPath;

    @Value("${xxl.job.executor.logretentiondays}")
    private int logRetentionDays;

    // 将执行器对象纳入IoC容器
    @Bean
    public XxlJobSpringExecutor xxlJobExecutor() {
        XxlJobSpringExecutor xxlJobSpringExecutor = new XxlJobSpringExecutor();
        xxlJobSpringExecutor.setAdminAddresses(adminAddresses);
        xxlJobSpringExecutor.setAccessToken(accessToken);
        xxlJobSpringExecutor.setAppname(appname);
        xxlJobSpringExecutor.setAddress(address);
        xxlJobSpringExecutor.setIp(ip);
        xxlJobSpringExecutor.setPort(port);
        xxlJobSpringExecutor.setLogPath(logPath);
        xxlJobSpringExecutor.setLogRetentionDays(logRetentionDays);
        return xxlJobSpringExecutor;
    }
}

```

## 添加任务处理类

```java
@Component
public class SimpleXxlJob {
    @XxlJob("demoJobHandler")
    public void demoJobHandler() throws Exception{
        System.out.println("执行定时任务，执行时间：" + new Date());
    }
}
```

执行Spring Boot项目入口程序，打开浏览器，访问调度中心，点击执行器管理，可以看到有一个执行器，如下图：

![1744728362448-2d0c279b-179a-4f7d-a4ba-29bcc4c84b78.png](./img/0-bjO3cCLcTiQ7Td/1744728362448-2d0c279b-179a-4f7d-a4ba-29bcc4c84b78-791536.png)

# 运行HelloWorld程序

## 任务配置

![1744728657069-fc3d7a95-e0d7-49b0-9adf-54c092166322.png](./img/0-bjO3cCLcTiQ7Td/1744728657069-fc3d7a95-e0d7-49b0-9adf-54c092166322-011617.png)

![1744728708942-fe6e7bf6-e0f6-407f-9d4a-f1eae673e3df.png](./img/0-bjO3cCLcTiQ7Td/1744728708942-fe6e7bf6-e0f6-407f-9d4a-f1eae673e3df-605626.png)

保存之后：

![1744728768054-0fe4fb86-4111-4031-a007-e02824657407.png](./img/0-bjO3cCLcTiQ7Td/1744728768054-0fe4fb86-4111-4031-a007-e02824657407-086682.png)

这样这个任务就创建完成了。

## 触发执行

通过右侧的`操作`可以进行任务的控制，如下是让任务执行一次：

![1744728819610-84818b5f-2d1c-4516-b4aa-d91b2d3f9c47.png](./img/0-bjO3cCLcTiQ7Td/1744728819610-84818b5f-2d1c-4516-b4aa-d91b2d3f9c47-940566.png)

后台输出：

![1744728896337-b5ad9ce3-53f8-4cba-939c-3302fbe4dac2.png](./img/0-bjO3cCLcTiQ7Td/1744728896337-b5ad9ce3-53f8-4cba-939c-3302fbe4dac2-353776.png)

也可以点击启动，启动任务按照`cron`表达式的时间规则执行：

![1744728913970-d7c1c041-90e4-4b45-a5f3-e76b1e88091e.png](./img/0-bjO3cCLcTiQ7Td/1744728913970-d7c1c041-90e4-4b45-a5f3-e76b1e88091e-563188.png)

后台输出：

![1744728953490-d017e973-631c-4e42-a0c3-1f9fa9b9eb94.png](./img/0-bjO3cCLcTiQ7Td/1744728953490-d017e973-631c-4e42-a0c3-1f9fa9b9eb94-642555.png)

## 查看日志

也可查看任务的执行日志：

![1744728989600-aa76cf2d-f44d-4a82-bfcd-adaf2d6d60e8.png](./img/0-bjO3cCLcTiQ7Td/1744728989600-aa76cf2d-f44d-4a82-bfcd-adaf2d6d60e8-446259.png)

具体日志信息：

![1744729012134-3f9d6c44-08ec-429d-ae15-02849a552180.png](./img/0-bjO3cCLcTiQ7Td/1744729012134-3f9d6c44-08ec-429d-ae15-02849a552180-599448.png)

# GLUE模式运行

GLUE模式可以达到的效果是：采用在线编写代码的方式，在不需要重启服务器的前提下，动态添加/变更执行的任务。

在`执行器项目`中添加如下类和方法：

```java
@Service
public class HelloService {
    public void doSome(){
        System.out.println("do some!");
    }
    public void doOther(){
        System.out.println("do other!");
    }
}
```

**<font style="color:#DF2A3F;">重启服务器，让以上添加的代码生效。这一点岂不是和我们上面所描述的“不需要重启服务器”不一致了？这其实说的并不是一码事！！！！！服务器端的代码添加了/修改了，是一定要重启服务器的，不重新编译、发布，代码怎么可能生效呢。我们上面所说的“不需要重启服务器”指的是，在调度中心修改具体的任务的代码是不需要重启服务器的！！！</font>**

***

在`调度中心`中在线编写代码，动态添加任务，并且不需要重启服务器：

**新增任务：**

![1744729565767-7c98d568-9dd9-4af0-a1fc-ac91aa229fe9.png](./img/0-bjO3cCLcTiQ7Td/1744729565767-7c98d568-9dd9-4af0-a1fc-ac91aa229fe9-907328.png)

**运行模式选择：GLUE(Java)**

![1744729616572-eb356940-6e02-43cb-b76b-847afcaaab17.png](./img/0-bjO3cCLcTiQ7Td/1744729616572-eb356940-6e02-43cb-b76b-847afcaaab17-019184.png)

**使用GLUE IDE编写Java代码：**

![1744729639721-d173b91a-13aa-46e6-88c9-439897e4c680.png](./img/0-bjO3cCLcTiQ7Td/1744729639721-d173b91a-13aa-46e6-88c9-439897e4c680-096356.png)

**编写代码，导入**<code>**Autowired**</code>**和**<code>**HelloService**</code>

![1744730138254-3582dbd3-7c14-4ced-a23c-ae8370168b26.png](./img/0-bjO3cCLcTiQ7Td/1744730138254-3582dbd3-7c14-4ced-a23c-ae8370168b26-463329.png)

**保存/发布：**

![1744729785421-60542a97-b959-4c93-84f2-d172b717a7cc.png](./img/0-bjO3cCLcTiQ7Td/1744729785421-60542a97-b959-4c93-84f2-d172b717a7cc-523241.png)

**开启任务：**

![1744766838592-6f2f84d4-187d-4c3c-bb1e-fdd94ddb8ba8.png](./img/0-bjO3cCLcTiQ7Td/1744766838592-6f2f84d4-187d-4c3c-bb1e-fdd94ddb8ba8-937931.png)

![1744766810943-7dfaca57-4fe9-46ca-bc36-686175dfb1d2.png](./img/0-bjO3cCLcTiQ7Td/1744766810943-7dfaca57-4fe9-46ca-bc36-686175dfb1d2-061531.png)

再次修改代码，不需要停止任务，不需要重启服务器：

![1744766889696-f419ee24-383b-41c9-addc-56cf2ca70dd2.png](./img/0-bjO3cCLcTiQ7Td/1744766889696-f419ee24-383b-41c9-addc-56cf2ca70dd2-343120.png)

![1744766927081-743d5813-d4b7-4422-a9f1-52f0e4c07cd5.png](./img/0-bjO3cCLcTiQ7Td/1744766927081-743d5813-d4b7-4422-a9f1-52f0e4c07cd5-539739.png)

**保存/发布，查看控制台：**

![1744766974576-6bd9012b-9885-459c-9364-229ac4d166ec.png](./img/0-bjO3cCLcTiQ7Td/1744766974576-6bd9012b-9885-459c-9364-229ac4d166ec-686299.png)

通过以上的测试可以看出，当我们使用`XXL-JOB`的时候，任务修改不需要重启服务器。

# 集群环境下任务不会重复执行

## 创建应用副本

创建应用副本是为了搭建一个集群的环境：

![1744767917646-1b82ac34-6ce3-40a1-a774-f63cd0fbd69b.png](./img/0-bjO3cCLcTiQ7Td/1744767917646-1b82ac34-6ce3-40a1-a774-f63cd0fbd69b-409798.png)

![1744768029242-be52bf95-ceb5-433e-9d3a-dd292c58c05e.png](./img/0-bjO3cCLcTiQ7Td/1744768029242-be52bf95-ceb5-433e-9d3a-dd292c58c05e-315855.png)

![1744768042052-96d3d584-2886-4b67-ab53-e6061b58f67f.png](./img/0-bjO3cCLcTiQ7Td/1744768042052-96d3d584-2886-4b67-ab53-e6061b58f67f-617641.png)

## 不同应用配置不同端口

配置第一个应用的服务器端口8088和执行器端口9998：

![1744768252306-db15d7f6-e0eb-464e-88dd-2f721c7a47a2.png](./img/0-bjO3cCLcTiQ7Td/1744768252306-db15d7f6-e0eb-464e-88dd-2f721c7a47a2-565337.png)

![1744768319572-7ea1aa91-5439-44bb-b01c-ec3dd26f5084.png](./img/0-bjO3cCLcTiQ7Td/1744768319572-7ea1aa91-5439-44bb-b01c-ec3dd26f5084-372206.png)

<code>**-Dserver.port=8088 -Dxxl.job.executor.port=9998**</code>

配置第二个应用的服务器端口8089和执行器端口9999：

![1744768409646-fb923c0f-7c7a-40b8-9ef1-6f957f1e55f2.png](./img/0-bjO3cCLcTiQ7Td/1744768409646-fb923c0f-7c7a-40b8-9ef1-6f957f1e55f2-863282.png)

<code>**-Dserver.port=8089 -Dxxl.job.executor.port=9999**</code>

启动两个应用：

![1744768513115-e4fd700e-d4e0-474f-8c78-c5e4ee219ef9.png](./img/0-bjO3cCLcTiQ7Td/1744768513115-e4fd700e-d4e0-474f-8c78-c5e4ee219ef9-432589.png)

## 测试集群环境下是否会重复执行任务

在`调度中心`启动任务，查看这两个应用有没有重复执行任务。

![1744768620531-95959730-cdb1-4828-8393-58f4018b51e9.png](./img/0-bjO3cCLcTiQ7Td/1744768620531-95959730-cdb1-4828-8393-58f4018b51e9-170823.png)

![1744768634657-6df7ae5c-7b80-4a9c-8597-3e67aec9f73e.png](./img/0-bjO3cCLcTiQ7Td/1744768634657-6df7ae5c-7b80-4a9c-8597-3e67aec9f73e-463743.png)

可以看到，任务只在第一个应用中执行，并不会重复执行任务。

## 路由策略

**为什么只会在第一个应用中执行呢？**

这是由`路由策略`所决定的。如下图，在调度中心的任务编辑页面可以看到路由策略的选择，默认选择的是`第一个`:

![1744768739485-ab084ee7-091b-4ea4-a59f-3db8f5df428d.png](./img/0-bjO3cCLcTiQ7Td/1744768739485-ab084ee7-091b-4ea4-a59f-3db8f5df428d-363011.png)

**所有的路由策略包括：**

![1744768767551-414eff64-15c4-40b4-bfac-b51a4529bd79.png](./img/0-bjO3cCLcTiQ7Td/1744768767551-414eff64-15c4-40b4-bfac-b51a4529bd79-374338.png)

**每个路由策略什么含义？**

1. 第一个：直接选任务列表里的第一个机器干活。
2. 最后一个：直接选任务列表里的最后一个机器干活。
3. 轮询：轮流让每台机器干活，大家排队，一人一次。
4. 随机：随便抽一台机器干活，全凭运气。
5. 一致性HASH：同样的任务永远找同一台机器干，避免换来换去。
6. 最不经常使用：挑平时干活最少的机器去干，雨露均沾。
7. 最近最久未使用：挑最闲的机器（好久没干活的）去干。
8. 故障转移：如果一台机器挂了，自动换另一台好的继续干。
9. 忙碌转移：如果一台机器正忙着，就找其他闲着的机器干。
10. 分片广播：让所有机器一起干同一个活，各自分一小块任务。

尝试将路由策略修改为轮询，看看是否两个应用交替执行任务：

停止任务：

![1744769080198-25a8f8bf-46df-4efd-8daa-6576e8f2a7ab.png](./img/0-bjO3cCLcTiQ7Td/1744769080198-25a8f8bf-46df-4efd-8daa-6576e8f2a7ab-206164.png)

编辑任务：

![1744769094127-8cdab30c-ea4f-4ba3-a0fd-ada8f00d28ae.png](./img/0-bjO3cCLcTiQ7Td/1744769094127-8cdab30c-ea4f-4ba3-a0fd-ada8f00d28ae-102248.png)

路由策略选择轮询：

![1744769106866-f4719771-25a1-42ed-a511-7b8bb22732fd.png](./img/0-bjO3cCLcTiQ7Td/1744769106866-f4719771-25a1-42ed-a511-7b8bb22732fd-565972.png)

启动任务：

![1744769120771-a485ce76-41c3-4ab0-b62f-039d9745c049.png](./img/0-bjO3cCLcTiQ7Td/1744769120771-a485ce76-41c3-4ab0-b62f-039d9745c049-984924.png)

查看控制台：

![1744769221653-e1cef3d8-5e85-4241-a44f-766233f5fe60.png](./img/0-bjO3cCLcTiQ7Td/1744769221653-e1cef3d8-5e85-4241-a44f-766233f5fe60-934985.png)

![1744769233742-9fc95a07-88a9-4473-a22e-f3b2a1d7fafe.png](./img/0-bjO3cCLcTiQ7Td/1744769233742-9fc95a07-88a9-4473-a22e-f3b2a1d7fafe-678626.png)

可以看到，确实采用轮询的方式交替执行任务。

# 分片功能实现

需求：在指定的节假日，需要给平台所有用户发送祝福的短信

## 初始化数据

1. 执行`xxl-job-demo.sql`脚本完成数据初始化。
2. 新建数据库`xxl-job-demo`
3. 执行SQL脚本

## 添加依赖

```xml
<!--mybatis依赖-->
<dependency>
  <groupId>org.mybatis.spring.boot</groupId>
  <artifactId>mybatis-spring-boot-starter</artifactId>
  <version>3.0.4</version>
</dependency>
<!--mysql依赖-->
<dependency>
  <groupId>com.mysql</groupId>
  <artifactId>mysql-connector-j</artifactId>
  <scope>runtime</scope>
</dependency>
<!--lombok依赖-->
<dependency>
  <groupId>org.projectlombok</groupId>
  <artifactId>lombok</artifactId>
  <optional>true</optional>
</dependency>
```

## 添加数据源配置

```properties
spring.datasource.type=com.zaxxer.hikari.HikariDataSource
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
spring.datasource.url=jdbc:mysql://localhost:3306/xxl-job-demo
spring.datasource.username=root
spring.datasource.password=123456
```

## 编写po

```java
import lombok.Data;

@Data
public class UserMobilePlan {
    // 主键
    private Long id;
    // 用户名
    private String username;
    // 昵称
    private String nickname;
    // 手机号码
    private String phone;
    // 备注
    private String info;
}
```

## 编写Mapper

```java
package com.laodu.xxljobdemo.mapper;

import com.laodu.xxljobdemo.model.po.UserMobilePlan;
import org.apache.ibatis.annotations.Select;

import java.util.List;

public interface UserMobilePlanMapper {

    @Select("select * from t_user_mobile_plan")
    List<UserMobilePlan> selectAll();
}
```

## 业务功能实现

添加发送短信的任务：

```java
private final UserMobilePlanMapper userMobilePlanMapper;

@XxlJob("sendMsgHandler")
public void sendMsgHandler(){
    List<UserMobilePlan> userMobilePlans = userMobilePlanMapper.selectAll();
    System.out.println("任务开始时间：" + new Date() + "，要处理的任务数量：" + userMobilePlans.size());
    long begin = System.currentTimeMillis();
    userMobilePlans.forEach(item -> {
        try {
            // 模拟发送短信的动作
            TimeUnit.MICROSECONDS.sleep(10);
        } catch (InterruptedException e) {
            throw new RuntimeException(e);
        }
    });
    System.out.println("任务结束时间：" + new Date());
    long end = System.currentTimeMillis();
    System.out.println("任务耗时：" + (end - begin) + "毫秒");
}
```

## 添加Mapper扫描

![1744775526336-4b2bfaae-322f-4eac-b0d1-078491c7a82d.png](./img/0-bjO3cCLcTiQ7Td/1744775526336-4b2bfaae-322f-4eac-b0d1-078491c7a82d-248563.png)

## 在调度中心上添加任务

![1744786949757-daef0862-3ae0-4b62-9628-06902dc50437.png](./img/0-bjO3cCLcTiQ7Td/1744786949757-daef0862-3ae0-4b62-9628-06902dc50437-711033.png)

![1770389971799-a2bc5ef4-7b89-46c4-93f6-4f91f7abe923.png](./img/0-bjO3cCLcTiQ7Td/1770389971799-a2bc5ef4-7b89-46c4-93f6-4f91f7abe923-595938.png)

启动任务，执行效果：

![1744786832724-56ee2ab2-a6cc-4fca-9c5b-4b1b4ab33e8c.png](./img/0-bjO3cCLcTiQ7Td/1744786832724-56ee2ab2-a6cc-4fca-9c5b-4b1b4ab33e8c-589311.png)

## 分片方式执行任务

我们上面说到路由策略，其中有一个路由策略叫做`分片广播`。

分片广播：让所有机器一起干同一个活，各自分一小块任务。

目的是提升效率，我们上面实现的功能是单机方式完成功能，耗时在10s左右。我们可以使用分片广播方式来提升效率。

在分片广播方面涉及到两个概念：

1. 分片总数：一共有多少台
2. 分片索引：当前这台机器的下标（下标从0开始）

并且在Java程序中，是可以通过以下代码来获取分片总数和分片索引的：

![1744787648643-35769431-a314-459b-813f-a8a934a75e61.png](./img/0-bjO3cCLcTiQ7Td/1744787648643-35769431-a314-459b-813f-a8a934a75e61-175309.png)

编写了以上的代码之后，在调度中心将任务的路由策略修改为：分片广播

![1744787713996-f9b60894-8c8a-4ae1-b320-1bf85f6284bc.png](./img/0-bjO3cCLcTiQ7Td/1744787713996-f9b60894-8c8a-4ae1-b320-1bf85f6284bc-931312.png)

然后启动任务，查看后台输出，可以看到分片总数以及分片索引：

![1744787777989-97f3bf25-005b-4c24-ab5f-8bea3e66c2b3.png](./img/0-bjO3cCLcTiQ7Td/1744787777989-97f3bf25-005b-4c24-ab5f-8bea3e66c2b3-748652.png)

![1744787794257-a3b61ed0-d840-4e18-857d-928266cce07e.png](./img/0-bjO3cCLcTiQ7Td/1744787794257-a3b61ed0-d840-4e18-857d-928266cce07e-429360.png)

我们可以通过分片总数和分片索引来完成分片执行，对应的SQL语句如下：

```sql
select * from t_user_mobile_plan where mod(id, 分片总数) = 分片索引;
```

![1744788837328-f8b17d42-1198-4d04-b192-4501c66cf7c2.png](./img/0-bjO3cCLcTiQ7Td/1744788837328-f8b17d42-1198-4d04-b192-4501c66cf7c2-442209.png)

![1744788868442-513c7284-02a7-4387-bca0-73002656c746.png](./img/0-bjO3cCLcTiQ7Td/1744788868442-513c7284-02a7-4387-bca0-73002656c746-665290.png)

这样的话，数据就可以平均分配到不同的机器上执行。

接下来，我们编写代码来实现一下：

首先，要在mapper中添加一个方法，如下：

```java
@Select("select * from t_user_mobile_plan where mod(id, #{shardTotal}) = #{shardIndex}")
List<UserMobilePlan> selectByMod(@Param("shardIndex") int shardIndex, @Param("shardTotal") int shardTotal);
```

然后再重新编写任务代码：

```java
@XxlJob("sendMsgHandler")
public void sendMsgHandler(){
    // 分片总数
    int shardTotal = XxlJobHelper.getShardTotal();
    // 分片索引
    int shardIndex = XxlJobHelper.getShardIndex();

    // 查询数据
    List<UserMobilePlan> userMobilePlans = null;
    if(shardTotal == 1) {
        userMobilePlans = userMobilePlanMapper.selectAll();
    }else{
        userMobilePlans = userMobilePlanMapper.selectByMod(shardIndex, shardTotal);
    }

    // 处理数据
    System.out.println("开始执行任务时间：" + new Date() + "，需要处理的数据总量：" + userMobilePlans.size());
    long begin = System.currentTimeMillis();
    userMobilePlans.forEach(item -> {
        try {
            TimeUnit.MICROSECONDS.sleep(10);
        } catch (InterruptedException e) {
            throw new RuntimeException(e);
        }
    });
    System.out.println("结束执行任务时间：" + new Date());
    long end = System.currentTimeMillis();
    System.out.println("处理任务总耗时" + (end - begin) + "毫秒");
}
```

然后启动任务，查看控制台是否为分片执行：

![1744789640409-21114150-14a8-48aa-8ff7-d4be5a62c563.png](./img/0-bjO3cCLcTiQ7Td/1744789640409-21114150-14a8-48aa-8ff7-d4be5a62c563-756050.png)

![1744789651146-1de06e8c-316a-4d20-8eb8-bf50c434a183.png](./img/0-bjO3cCLcTiQ7Td/1744789651146-1de06e8c-316a-4d20-8eb8-bf50c434a183-914934.png)

经过测试，效率翻倍，处理5000条记录，总耗时5秒左右。


> 更新: 2026-02-06 22:59:55  
> 原文: <https://www.yuque.com/dujubin/java/oh29tqop6ivlr4hq>