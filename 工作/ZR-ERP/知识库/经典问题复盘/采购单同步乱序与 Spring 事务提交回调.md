---
title: 采购单同步乱序与 Spring 事务提交回调
tags: [zr-erp, 经典问题, RocketMQ, Spring事务]
---

# 采购单同步乱序与 Spring 事务提交回调

> [!abstract] 一分钟回顾
> **现象**　采购单 `PO261210002` 在 ERP 已是 `20`，SRM 仍停在 `10`。
>
> **根因**　`ADD(10)` 虽先到，SRM 的插入尚未提交，另一队列上的 `UPDATE(20)` 已经开始查单。查不到主单后，消费入口吞掉异常，更新没有重试。
>
> **修复**　财审时先登记首次同步。同事务、同采购单的订金更新合入这次同步，提交成功后按 ID 重读数据，只发一条带最终状态的 `ADD`。

## 日志是怎么证明的

| 时间 | 观察到的事件 | 对定位的意义 |
| --- | --- | --- |
| 16:43:36.640 | `group_1` 收到 `ADD`，`queueId=3` | 新建消息先到 |
| 16:43:36.670 | `group_2` 收到 `UPDATE`，`queueId=0` | 更新进入另一队列的消费流程 |
| 16:43:36.793 | `ADD` 处理成功，插入状态 `10` | 插入完成比更新消息开始处理晚 |
| 16:43:37.159 | 更新失败告警发出 | 告警时间晚于插入成功，更新的查库发生在此前 |

> [!tip] 排查异步问题时看三个时间点
> **收到消息 → 执行关键查询 → 数据提交可见。** 告警可能还经过日志和通知调用。单看告警时间，容易误判为「UPDATE 查库时记录已经存在」。

SRM 的 `PurchaseMessageHandler.update` 按 `erpPurchaseId=3626` 找主单，查不到便抛异常。外层 `EventMessageListener` 捕获后正常返回，失败消息没有进入重试。

## 修复前后

```mermaid
flowchart TD
    subgraph Before["修复前"]
        A["财审写入状态 10"] --> B["立即发送 ADD 10"]
        B --> C["零订金回调写入状态 20"]
        C --> D["立即发送 UPDATE 20"]
    end
    subgraph After["修复后"]
        E["财审写入状态 10"] --> F["按采购单 ID 登记首次同步"]
        F --> G["零订金回调写入状态 20"]
        G --> H["同事务已登记，跳过单独的 UPDATE"]
        H --> I["外层事务提交成功"]
        I --> J["按 ID 重读主单、明细和质检数据"]
        J --> K["发送 ADD 20"]
    end
```

## 三处代码，两个判断

### 1. 登记发生在订金逻辑之前

```java
TransactionSynchronizationManager.registerSynchronization(
        new InitialPurchaseSync(purchase.getPurchaseId()));
addPayable(List.of(purchase.getPurchaseId()), true);
```

`InitialPurchaseSync` 实现 Spring 的 `TransactionSynchronization`。注册时只保存采购单 ID。订金处理可能在 `addPayable` 内同步触发回调，所以要先登记，让回调能查到本次首次同步。

### 2. 回调只在「同事务 + 同一张单」时合并

```java
if (!hasPendingInitialPurchaseSync(purchase.getPurchaseId())) {
    purchaseSrmMessageHandler.sendToSrm(
            purchase.getPurchaseId(), MessageOperatorTypeEnum.UPDATE.getCode());
}
```

`hasPendingInitialPurchaseSync` 从 Spring 当前事务的同步列表里，查找类型为 `InitialPurchaseSync` 且采购单 ID 一致的对象。命中时只省掉这次发消息，主单、明细、质检状态的更新及领星任务逻辑照常执行。批量财审按单据 ID 匹配。以后独立的付款审批在自己的事务里运行，查不到原财审的登记，照常发 `UPDATE`。

### 3. 提交后才按 ID 组装消息

Spring 在事务成功提交后调用 `InitialPurchaseSync.afterCommit()`。消息处理器用 ID 重读数据，再组装 SRM 的 `ADD`。如果登记时就组好报文，状态 `10` 会被提前固定下来。批量财审登记的回调随整批提交，整批回滚时这些首次同步都不会执行。

> [!important] 这次修复的边界
> `afterCommit()` 约束的是发送时机。数据库提交后如果进程退出或 MQ 发送失败，内存里的回调不能用来恢复消息。可靠投递、SRM 重试和存量单补同步是独立问题。本次 `xzy-pms` 通过 JDK 21 离线编译，实际 MQ 和 SRM 的联调结果仍待补录。

## 合上答案，自己推一遍

> [!question]- 财审提交时是 10，第二天付款审批才改成 20，会发什么？
> 财审提交后发 `ADD(10)`。第二天的独立事务查不到原财审登记，仍发 `UPDATE(20)`。

> [!question]- 批量财审第一张已登记，第二张失败导致整批回滚，第一张会发吗？
> 不会。登记的回调属于外层批量事务，只有该事务提交成功才触发。

> [!question]- 只把原来的两条发送都移到提交后，能解决这次竞争吗？
> 仍可能乱序。两条消息依旧会分别投递。这里由「合并成一次同步」消除首条 `UPDATE` 对 `ADD` 的依赖，由 `afterCommit()` 确保对外发布已提交的数据。

## 下次遇到类似场景，先问

1. **接收方需要每一步变化，还是一次操作完成后的最终数据？** 采购单首次同步传的是可建单的完整快照，所以可以合并同一事务内的中间更新。审批流水等逐步发生的业务事件应按其语义分别保留。
2. **什么时候可以对外发布？** 发送依赖数据库落库结果时，先找到外层事务的真实提交点。
3. **提交完成但发不出去，靠什么恢复？** 看系统是否已经有持久化待发送记录、重试或补发入口。

## 回到项目

- 迭代记录见 [[2026-12-11 采购与提货优化（上线跟踪需求2）#ERP 采购两级审批 · SRM 首次同步修复]]。
- 代码定位为 ERP public 功能分支提交 `c67c89d4f`，查看 `xzy-pms/src/main/java/com/xzy/erp/pms/service/impl/PurchaseServiceImpl.java` 中的 `financeAudit`、`callBackPurchaseDepositApplyStatusV2` 和 `InitialPurchaseSync`。复习时可在 ERP public 仓库运行 `git show c67c89d4f -- xzy-pms/src/main/java/com/xzy/erp/pms/service/impl/PurchaseServiceImpl.java`。
- API 参考见 [Spring 事务同步回调](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/transaction/support/TransactionSynchronization.html#afterCommit())。
- 返回 [[经典问题复盘索引]]。
