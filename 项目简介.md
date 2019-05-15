# Spring Cloud SofaStack Samples

spring-cloud-sofastack-samples 是基于 SOFA 和 SpringCloud 构建的一套微服务系统，希望通过此案例工程，能够用于提供一个完整的基于 SOFA 和 SpringCloud 体系构建的基础的工程模型，帮助用于更好的理解和使用 SOFA 开源生态提供的一系列基础框架和组件。

本案例工程主要包括以下几个核心应用：

* sofastack-cloud-api-gateway：服务网关系统，所有的业务请求都会经过此系统，主要包括限流、鉴权功能
* sofastack-cloud-biz-web：核心业务系统，用于处理经过网关路由过来的请求，然后再由此系统进行业务功能处理
* sofastack-cloud-sys-auth：注册、登录、权限认证系统
* sofastack-cloud-sys-user：用户中心系统，用于提供用户相关服务
* sofastack-cloud-sys-accounting：用户账户系统，用于提供账户相关服务和定时生成账单
* sofastack-cloud-sys-trading：交易系统，用于处理用户交易逻辑、订单处理等
* sofastack-cloud-sys-mq-server：kafka 消息消费端应用，用于消费消息并且发送邮件
* sofastack-cloud-sys-static：静态资源系统

## 应用架构图

![image](https://gw.alipayobjects.com/mdn/rms_5597ae/afts/img/A*4amCQq0FOY4AAAAAAAAAAABjARQnAQ)

## 服务模块技术栈

工程环境及各个中间件一览表

| 中间件               | 版本信息              |
| ------------------- | -------------------- |
| SOFABoot/SpringBoot | 3.0.0/2.0.3          |
| SpringCloud         | Finchley.RC2         |
| Zookeeper           | zookeeper-3.5.4-beta |
| Kafka               | kafka_2.12-1.1.1     |
| Mysql               | 5.7.24               |
| Apollo              | 1.2.0                |
| Zipkin              | latest               |
| sentinel            | 1.6.0                |
|                     |                      |

### sofastack-cloud-api-gateway

服务鉴权中心、限流等

### sofastack-cloud-biz-web

业务处理中心，作为网关服务的下游应用；

* sofastack-cloud-biz-web 与 sofastack-cloud-sys-user 之间通过 SpringCloud Feign 进行请求交互，使用的服务发现组件是 spring-cloud-zookeeper。另外在 sofastack-cloud-biz-web 中也集成了 hystrix ，当前获取用户信息失败时执行相应的 fallback 逻辑。
* sofastack-cloud-biz-web 与 sofastack-cloud-sys-accounting 之间通过 SOFARPC 进行交互，使用的协议是 rest。
* sofastack-cloud-biz-web 与 sofastack-cloud-sys-trading 之间通过 SOFARPC 进行交互，使用的协议是 bolt。

### sofastack-cloud-sys-trading

交易中心，作为交易处理相关服务的服务提供方；为了使用调用方能够更加简单的引入交易相关的服务，sofastack-cloud-sys-trading 中将对外暴露的服务接口单独拆开，放在 sofastack-cloud-sys-facade 模块中；

* 集成 Quartz Scheduler ，用于在每天指定时间生成每日账单并且推送给用户
* 集成 Kafka ，用于推送账单信息

### sofastack-cloud-sys-accounting

账户中心，作为账户处理相关服务提供方，为了使用调用方能够更加简单的引入交易相关的服务，sofastack-cloud-sys-accounting 中将对外暴露的服务接口单独拆开，放在 sofastack-cloud-sys-rest-facade 模块中（这里为了和trading中的做区分，基于 rest 的服务接口定义和基于 bolt 的服务接口定义在形式上有些差异）

### sofastack-cloud-sys-user

用户中心，以 MVC 的方式对外提供服务；集成了 spring data jpa 。

### sofastack-cloud-sys-common

公共基础模块，包括业务对象模型、常量、自定义异常、工具类、枚举等等

### sofastack-cloud-core-kafka

基础工具模块，封装了 Kafka 发送消息的组件类

### sofastack-cloud-core-compatible-zk

基础工具模块，用于兼容 SOFARPC 和 SpringCloud 的 ZK 版本差异，具体 Issue 见：[使用zk时，curator-recipes版本只支持2.9.1吗？改为4.0.1时service注册不上去](https://github.com/alipay/sofa-rpc/issues/331)。

基于 SOFARPC 优秀的扩展机制，重写了一个 Curator4ZookeeperRegistry 类，并且覆盖掉其本身提供的基于低版本 curator 实现的 ZookeeperRegistry 类，从而使得在 SpringCloud 环境中可以正常使用 rpc 6.x 版本以下的 SOFARPC 组件。

### sofastack-cloud-sys-auth

注册、登录、服务认证中心