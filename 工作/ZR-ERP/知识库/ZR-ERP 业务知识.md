---
title: ZR-ERP 业务知识
updated: 2026-12-10
tags:
  - zr-erp
---

# ZR-ERP 业务知识

本页按 2026-12-10 可读源码整理。前端页面从 `src/views` 查找，请求封装从 `src/api/modules` 查找。下表 Java 类名可在对应目录用文件名检索。部署版本待核实，现场状态和审批配置需按环境验证。

## 模块地图

| 业务域 | 页面和业务对象 | 后端定位 |
| --- | --- | --- |
| 商品与计划 | `pms` 下有品牌、分类、SPU、SKU、SPU 变更和销售计划 | `ProductController`、`SpuChangeController`、`SalesPlanController` |
| 采购与供应 | `scm` 下有供应商、备货、采购、采购变更、提货、质检和采购退货。备货的接口路径属于 PMS | `StockupController`、`PurchaseController`、`PickupController`、`QualityController`、`PurchaseReturnController` |
| 销售与售后 | `sms` 下的平台、店铺、Seller SKU、Listing、客户和订单维护销售侧主数据。后端还有订单发货、ToB 订单、RMA 和退款 | `ShopController`、`OrderController`、`OrderShipController`、`TobOrderController`、`RmaController`、`RmaRefundController` |
| 仓储与物流 | `wms` 与 `logistics` 覆盖仓库、库存、批次、盘点、调拨、入出库、装箱、发货及头尾程配置 | `InventoryController`、`InventoryBatchController`、`InventoryLockController`、`AllocateController`、`InboundController`、`OutboundController`、`ShipmentController` |
| 财务 | `fms` 下有付款申请、付款单、预付款、中瑞付款申请及付款 | `src/api/modules/fms/zrPayApply/index.ts` 有提交和多级审核入口，`xzy-2` 有 `ZrPayApplyService` |
| 系统配置 | `system` 下有公司、部门、用户角色、菜单、数据权限、字典、币种汇率及工作流 | 排查业务可见范围或状态展示时，先对照页面权限、后端权限与环境字典 |

## 采购、提货与质检

1. **备货**。常规目录的 `StockupServiceImpl.add` 生成备货单号，以 `NEW` 建单并保存数量大于零的明细。`submit` 重新读取单据，要求状态为 `NEW`。编辑、删除、审核均有单独入口。
2. **采购**。`PurchaseServiceImpl` 有提交、审核、反审核和下单操作。采购变更、采购退货分别有单据入口。排查时用采购单号及明细 ID 关联上下游，数量核对落到明细。
3. **提货**。`xzy-2` 的 `PickupServiceImpl` 通过采购明细 ID 读取采购数量、已提货量和不良数量，新增路径调用 `updatePurchasePickupQty`。采购变更与提货的联动应一起核对。
4. **质检与入库**。常规目录的 `QualityServiceImpl` 支持按提货 ID 查询质检，包含 `inbound`、`addPurchaseInbound`、`updatePurchaseOnroad` 和 `updatePurchaseItemInbound`。排查入库差异时核对提货、质检、采购明细、入库记录及在途数量。

## 代码定位顺序

- 先从页面按钮定位 API 和权限码，再找 Controller、Service、Mapper、实体与状态枚举。常规后端的 `xzy-erp-public` 有 PMS、SMS、WMS、FMS 的 API/service 子模块，`xzy-erp-private` 有对应的 base API/service。 `xzy-2` 则有 public 业务模块和 private API 模块，路径结构不同。
- 状态核对以当前模块的枚举和实际状态校验为依据。备货看 `StockupStatusEnum`，采购看 `PurchaseStatusEnum`，提货看 `PickupStatusEnum`，质检看 `QualityStatusEnum`，发货看 `ShipmentStatusEnum`。
- 工作规则见 [[ZR-ERP 长期记忆]]，跨版本差异与优先验证项见 [[ZR-ERP 系统问题与建议]]。
