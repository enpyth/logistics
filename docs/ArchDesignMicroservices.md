# 一、文档概述

## 1.1 目的

本文档定义电商物流系统的整体技术架构、核心组件、数据流转机制及非功能性设计要求，用于指导系统设计、开发与部署。

## 1.2 范围

系统覆盖以下业务域：

* 订单管理（OMS）
* 库存管理（IMS）
* 仓储管理（WMS）
* 运输管理（TMS）
* 配送管理（LMD）
* 通知与结算
* 数据分析与监控

---

# 二、总体架构

![arch](./imgs/arch_design_zh.png)

## 2.1 架构风格

系统采用以下架构模式：

* 事件驱动架构（Event-Driven Architecture）
* 微服务架构（Microservices Architecture）
* 流式数据处理架构（Stream Processing）

核心特征：

* 服务间通过事件通信（非同步RPC）
* 数据流与业务流解耦
* 支持实时与离线混合计算

---

## 2.2 分层结构

系统分为以下逻辑层：

1. 用户层（User Layer）
2. 接入层（Access Layer）
3. 业务服务层（Business Services Layer）
4. 事件中枢层（Event Backbone）
5. 消费层（Consumer Layer）
6. 流处理层（Stream Processing Layer）
7. 存储层（Storage Layer）
8. 数据集成层（Data Integration Layer）
9. 应用层（Application Layer）
10. 基础设施与治理层（Infrastructure & Governance）

---

# 三、核心组件设计

## 3.1 接入层

### 组件

* Nginx（反向代理与负载均衡）
* API Gateway（如 Apache APISIX）

### 职责

* 请求路由与转发
* 身份认证与授权
* 限流与熔断
* API统一治理

---

## 3.2 业务服务层

### 服务划分

| 服务名称      | 职责        |
| --------- | --------- |
| 订单服务（OMS） | 订单创建、状态管理 |
| 库存服务（IMS） | 库存查询、库存锁定 |
| 仓储服务（WMS） | 入库、拣货、出库  |
| 运输服务（TMS） | 干线运输、调度   |
| 配送服务（LMD） | 末端配送      |
| 售后服务      | 退换货处理     |
| 结算服务      | 成本计算与账单   |

### 设计原则

* 每个服务独立数据库（Database per Service）
* 服务通过事件进行通信
* 避免跨服务同步调用

---

## 3.3 事件中枢（Kafka）

核心组件：

* Kafka Broker
* Topic
* Partition
* Consumer Group

### Topic设计（示例）

| Topic名称            | 描述     |
| ------------------ | ------ |
| order_created      | 订单创建事件 |
| inventory_reserved | 库存锁定事件 |
| warehouse_picked   | 拣货完成事件 |
| shipment_created   | 发货事件   |
| in_transit         | 在途事件   |
| delivery_completed | 签收事件   |
| exception_occurred | 异常事件   |

### 设计要求

* 按业务域划分Topic
* 使用Key保证分区有序性（如 order_id）
* 启用多副本（Replication Factor ≥ 3）

---

## 3.4 消费层（微服务）

### 模型

* 每个服务作为独立Consumer Group
* 支持水平扩展

### 消费策略

* 至少一次（At-least-once）
* 幂等处理（Idempotent Consumer）

---

## 3.5 流处理层

核心技术：

* Apache Flink
* Kafka Streams

### 功能

* 实时轨迹计算
* ETA预测
* 异常检测
* 实时聚合分析

### 特性

* 低延迟（毫秒级）
* 状态管理（Stateful Processing）
* Exactly-once语义（Flink）

---

## 3.6 存储层

### OLTP数据库

* MySQL / PostgreSQL
* 用于事务处理

### OLAP系统

* Apache Hive（离线）
* ClickHouse（实时）

### 搜索系统

* Elasticsearch

---

## 3.7 数据集成层

### CDC组件

* Debezium

职责：

* 捕获数据库变更（Binlog）
* 同步至Kafka

### 数据同步

* Apache NiFi（实时数据流）
* Sqoop / DataX（离线同步）

---

## 3.8 应用层

包括：

* 运营管理系统
* 物流监控系统
* 配送员应用
* 客户查询系统
* BI分析平台

---

## 3.9 基础设施与治理

### 核心组件

* ZooKeeper（集群协调）
* Schema Registry（Schema管理）
* Prometheus + Grafana（监控）
* ELK（日志）
* SkyWalking（链路追踪）

---

# 四、数据流设计

## 4.1 主流程（订单履约）

1. 订单服务生成订单并写入数据库
2. 发布 `order_created` 事件至Kafka
3. 库存服务消费事件并锁定库存
4. 发布 `inventory_reserved`
5. 仓储服务消费并执行拣货
6. 发布 `warehouse_picked`
7. 运输服务创建运单
8. 发布 `shipment_created`
9. 配送服务执行配送
10. 发布 `delivery_completed`

---

## 4.2 数据一致性

采用：

* 最终一致性（Eventual Consistency）
* 补偿机制（Compensation）
* 幂等设计

---

# 五、非功能性设计

## 5.1 可用性

* Kafka多副本机制
* 服务无状态设计
* 自动故障转移

---

## 5.2 可扩展性

* Kafka分区扩展
* 消费者水平扩展
* 微服务独立部署

---

## 5.3 性能

* 高吞吐（Kafka）
* 异步处理
* 流式计算优化

---

## 5.4 安全性

* ACL权限控制
* API鉴权（JWT/OAuth2）
* 数据加密（TLS）

---

## 5.5 可观测性

* Metrics（Prometheus）
* Logs（ELK）
* Tracing（SkyWalking）

---

# 六、关键设计约束

1. 不允许跨服务数据库访问
2. 不允许强依赖同步调用链
3. 所有关键业务必须事件化
4. 事件必须具备版本控制（Schema Evolution）

---

# 七、风险与挑战

| 风险       | 描述       | 应对措施              |
| -------- | -------- | ----------------- |
| 数据不一致    | 异步处理导致延迟 | 补偿机制              |
| 事件风暴     | 高并发事件爆发  | 分区与限流             |
| 调试复杂     | 分布式链路难追踪 | 引入Tracing         |
| Schema演进 | 兼容性问题    | 使用Schema Registry |

---

# 八、结论

该架构以 **Apache Kafka** 为核心，实现了：

* 系统解耦
* 高并发处理能力
* 实时数据驱动能力
* 可扩展与高可用的物流系统基础设施

适用于高复杂度、高吞吐量的电商物流场景。
