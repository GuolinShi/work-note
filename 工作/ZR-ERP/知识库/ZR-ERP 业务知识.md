---
title: ZR-ERP 业务知识
updated: 2026-12-10
tags: [zr-erp]
---

# ZR-ERP 业务知识

## 范围与读法

本页以 [[ZR-ERP 长期记忆]] 的同名功能分支为主。源码清点覆盖 ERP public 的 1,095 个 Java 等源文件、private 的 1,317 个、同分支 UI 的 793 个 Vue/TS 等源文件，并检查 SRM 的完工与提货协同。以下规则取自关键入口和实现；清点数量不代表逐行审计。高风险差异及验证样例见 [[ZR-ERP 系统问题与建议]]。

| 后端域 | 控制器 / ServiceImpl / Mapper XML 数量 | 前端入口与职责 |
| --- | --- | --- |
| PMS | 60 / 76 / 59 | `pms` 管品牌、品类、SPU、SKU 和销售计划；`scm` 承接供应商、报价、备货、采购、完工质检、退货和结算调整 |
| WMS | 84 / 128 / 91 | `wms` 管货权库存、盘点、调拨、物流计划、提货、发货、收货及差异；`logistics` 管头尾程服务和仓库映射 |
| SMS | 24 / 37 / 30 | `sms` 管平台店铺、客户、Listing、Seller SKU、线上/ToB 订单、发货通知和 RMA |
| FMS | 17 / 17 / 17 | `fms` 管应付、预付、付款申请和付款。页面同时有 `payApply/payBill` 和 `zrPayApply/zrPay`；下文中瑞付款链路以 zr 系列实现为准 |

private 还定义系统、OpenAPI、文件、Amazon、工作台及 WMS2 等 API。系统配置页面维护字典、权限、公司、币种和工作流。第三方同步应先确定调用方、映射、任务和回写单据，再查相应外部服务。BI、工作台及外部平台自身运行状况超出本次静态基线。

## 商品、销售计划与报价

- **身份映射。** SPU 管商品族和版本，采购与库存动作落到 SKU。渠道侧还有店铺、Seller SKU、Listing；仓库侧有第三方 SKU。同一商品可同时出现这些编码。排查匹配失败最好带上平台、店铺、仓库和原始报文字段。鲸汇匹配规则见下文，不能把某个平台的回退规则直接套用到其他来源。
- **SPU 变更。** 变更单维护版本号，经历新建、提交和审核；同意与驳回进入不同状态。追溯某票业务当时的商品版本时，可从变更记录查对应 SPU 和版本状态。[SpuChangeServiceImpl.java 第 136 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-pms/src/main/java/com/xzy/erp/pms/service/impl/SpuChangeServiceImpl.java)
- **销售计划。** 草稿提交进入审核；通过后把平台、店铺、SKU、Seller SKU、月份及计划量写入执行计划，拒绝则更新申请状态。月度查询取未来 12 个月；另有快照任务 `salesPlanSnapshotHandleJob`。核对计划差异要明确看申请明细、已审核执行数据还是历史快照。[SalesPlanServiceImpl.java 第 161 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-pms/src/main/java/com/xzy/erp/pms/service/impl/SalesPlanServiceImpl.java)
- **报价何时生效。** 报价先部门审核，再财务审核。部门通过只推进节点，财务通过才同步供应商商品价格和关联。拒绝需填原因，回新建并保留报价组；撤回仅适用于部门审核中。报价组作废前会查未完结的报价单和采购单并返回阻挡单号。核对采购价时应查已生效版本、报价组、币种和供应商商品关系。[QuotationServiceImpl.java 第 381 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-pms/src/main/java/com/xzy/erp/pms/service/impl/QuotationServiceImpl.java) · [QuotationGroupServiceImpl.java 第 99 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-pms/src/main/java/com/xzy/erp/pms/service/impl/QuotationGroupServiceImpl.java)

## 备货与采购履约

| 阶段 | 落库或校验口径 | 核对入口 |
| --- | --- | --- |
| 备货提交与审核 | 批量最多 100 条。提交要求查到的单均为新建，审核要求待审核。后端逐笔复用单单据逻辑；勾选项完整性另见问题清单 | [StockupController.java 第 159 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-pms/src/main/java/com/xzy/erp/pms/controller/StockupController.java) · [StockupServiceImpl.java](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-pms/src/main/java/com/xzy/erp/pms/service/impl/StockupServiceImpl.java) |
| 采购审批 | 草稿 `0` → 部门审核 `5` → 财务审核 `7` → 已审核 `10`，相应节点驳回回草稿；状态中文由字典展示。枚举的 code 存库，sort 表示顺序 | [PurchaseStatusEnum.java 第 14 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-private/xzy-pms-api/src/main/java/com/xzy/erp/pms/enums/PurchaseStatusEnum.java) · [PurchaseServiceImpl.java 第 1101 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-pms/src/main/java/com/xzy/erp/pms/service/impl/PurchaseServiceImpl.java) |
| 采购执行 | 待完工 `20`、部分/全部完工 `21/22`、部分/全部可入库 `25/26`、部分/全部已入库 `30/40`。已取消 `-2`、作废 `-1` 各有含义。状态要结合完工、质检、入库明细核对 | [PurchaseStatusEnum.java 第 23 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-private/xzy-pms-api/src/main/java/com/xzy/erp/pms/enums/PurchaseStatusEnum.java) |
| 合同导出 | 同分支后端按勾选的采购单限制最多 200 个，输出合同 ZIP。它有独立的数量上限 | [PurchaseController.java 第 434 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-pms/src/main/java/com/xzy/erp/pms/controller/PurchaseController.java) |

**供应商完工和返工。** SRM 以采购明细 ID 核对本次提报日期、已完工量和待返工量。累计完工不能超过采购量，本次返工不能超过待返工量。导入还校验当前账号关联供应商；支持按采购明细和按 SKU 提报。创建完工主从单后同步 ERP，失败会进入异常路径。两端数量不一致时，先核同一采购明细、完工单号及同步结果。[FinishApplyServiceImpl.java 第 114 行](file:///D:/myProgram/workCode/zr/xzy-ai/zr-srm/zr-srm-service/src/main/java/com/zr/srm/service/service/srm/impl/FinishApplyServiceImpl.java)

**质检和入库。** 质检单可按提货 ID 查询。未质检、已质检、部分入库、完全入库分别为 `0/5/10/15`；完成质检与实际入库是两个业务节点。实现分别处理质检报告导入、入库、采购在途、采购明细已入库汇总。免检 SPU、质检计划、超量及质检退货有独立页面。追查采购数量时从采购明细找完工与质检，再查入库记录及采购汇总回写。[QualityServiceImpl.java 第 489 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-pms/src/main/java/com/xzy/erp/pms/service/impl/QualityServiceImpl.java) · [QualityStatusEnum.java](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-private/xzy-pms-api/src/main/java/com/xzy/erp/pms/enums/QualityStatusEnum.java)

**结算调整。** 采购履约修正、质量问题返修使用调整单。提交和审核分别校验库存、采购单与明细。审核通过路径校验按 SKU 汇总的已入库量，处理指定批次出库、可提货库存及采购数量，生成红字应付；驳回释放锁定并退回新建。核对调整结果须同时看调整单号对应的库存操作、原采购明细和财务凭证。[PurchaseSettlementAdjustServiceImpl.java 第 176 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-pms/src/main/java/com/xzy/erp/pms/service/impl/PurchaseSettlementAdjustServiceImpl.java)

## 供应商仓提货、调拨与出库

1. **触发条件。** WMS 的 `PickUp` 从调拨计划生成，和 PMS 的采购侧 `Pickup` 是两类入口。调拨计划需处于新建、始发仓是绑定供应商的供应商仓、有物流信息及明细，并校验有无已建提货单；收货差异来源另走补发流程。[PickUpServiceImpl.java 第 325 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-wms/src/main/java/com/xzy/erp/wms/service/impl/PickUpServiceImpl.java)
2. **计划行与实际行。** 提货计划明细合并键包含 SKU、交付计划号、MSKU、第三方 SKU 和 FBA 标签顺序。确认时按当前计划重新分摊到调拨明细。计划内数量按物流计划、实际发货仓和 SKU 校验；FBA 来源不允许超计划，其他允许超计划的路径需填写备注。实际提货数可为零，各行实际日期必填。[PickUpServiceImpl.java 第 516 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-wms/src/main/java/com/xzy/erp/wms/service/impl/PickUpServiceImpl.java)
3. **全甩与部分提货。** 单内实际数量合计为零时提货单取消，调拨明细实发归零、调拨进入已提货；正数则提货确认。供应商仓实发量在工作区改动里有三种含义：空为尚未确认，零为已确认全甩，正数为已确认实发。历史数据整理按仓型和调拨状态筛选，保留已确认零值。[PickUpServiceImpl.java 第 610 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-wms/src/main/java/com/xzy/erp/wms/service/impl/PickUpServiceImpl.java) · [allocate_gen_qty_null_20261210.sql](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/sql/allocate_gen_qty_null_20261210.sql)
4. **跨系统修改。** 提货单按单号接收 SRM 回传。已确认或已取消会拦截更新；调拨变更另有同步计划行、主单和删除关联单的入口。定位重提、加货、甩货问题时，保留调拨号、提货号及合并键，按计划数、确认数、实发数分别核对。[PickUpServiceImpl.java 第 1003 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-wms/src/main/java/com/xzy/erp/wms/service/impl/PickUpServiceImpl.java)
5. **发货成本。** 领星调拨单类型仅允许按体积重分摊；其费用在待发货阶段维护。其他支持的类型可有待发货或已发货入口，费用校验拒绝负数。排查对外费用差异先查发货单、是否需同步领星、分摊预览与外部单创建时点。[LogisticsFeeServiceImpl.java 第 296 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-wms/src/main/java/com/xzy/erp/wms/service/impl/LogisticsFeeServiceImpl.java)

## 库存与货权

同一 SKU 要分别看仓库总库存、货权层级的私有库存、批次、单据锁定和调拨在途。总量充足时，指定货权层级或批次仍可能不足。前端可从库存、私有库存、批次、库存流水、库存快照和外仓同步总览逐层核对。

| 操作 | 应核对的记录与结果 |
| --- | --- |
| 占用、释放 | 用业务单号查锁定，核对仓、SKU、层级和剩余未出库量。订单取消或需求变化时区分尚可释放的锁定和已消耗的数量。[AbstractOccupyServiceImpl.java 第 113 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-wms/src/main/java/com/xzy/erp/wms/service/impl/AbstractOccupyServiceImpl.java) · [OrderStageServiceImpl.java 第 971 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-sms/src/main/java/com/xzy/erp/sms/service/impl/OrderStageServiceImpl.java) |
| 出库 | 普通出库涉及批次、私有库存和总库存；锁定出库还消耗对应锁定。调拨出库额外记录批次在途。排查差数需将同一业务号的锁定消耗、批次日志、总量流水和在途一起对齐。[AbstractOutboundServiceImpl.java 第 51 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-wms/src/main/java/com/xzy/erp/wms/service/impl/AbstractOutboundServiceImpl.java) |
| 盘点 | 明细校验 SKU、数量、SKU 与货权归属组合唯一。盘点单从新建经提交、审核，根据盘点类型触发库存动作；盘亏场景要核对已占用数量以及驳回时的释放。[InventoryCheckServiceImpl.java 第 103 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-wms/src/main/java/com/xzy/erp/wms/service/impl/InventoryCheckServiceImpl.java) |

## 海外仓收货和差异

**拆单与报收。** 生成新收货单时，在原有条件上按发货单的入库单号、排柜计划号、SO 分组。历史拆单需要搬运原收货明细，发货明细的已收量不能代替收货明细的已收量。仓库反馈按收货单、入库单号及第三方 SKU 归组，第三方 SKU 为空时使用系统 SKU。反馈是仓库累计报收，签收是 ERP 已收；同组多货权须按明细分配。[ReceiptNewServiceImpl.java](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-wms/src/main/java/com/xzy/erp/wms/service/impl/ReceiptNewServiceImpl.java) · [会话交接.md](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/docs/%E6%94%B6%E8%B4%A7%E5%B7%AE%E5%BC%82%E5%A4%84%E7%90%86/%E4%BC%9A%E8%AF%9D%E4%BA%A4%E6%8E%A5.md)

- 有效应收按发货扣除退运及取消计算。超收差额为原始报收减有效应收，再减已按“不接受”结案的数量。非 FBA 的自动识别路径可把新超收关联到有效应收最大的明细；FBA 在该分支有显式排除。已有未结少收按关联明细的有效应收减已收重算，归零自动结案。[ReceiptDiffServiceImpl.java 第 245 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-wms/src/main/java/com/xzy/erp/wms/service/impl/ReceiptDiffServiceImpl.java)
- 定时预警先筛部分收货且首次有效收货满 7 天的单，再在服务层筛海外仓，逐明细检查少收。兜底重算覆盖有未结差异或近两天反馈变化的收货单。首次有效收货时间缺失会影响预警入选。平台仓、手动单及整单结束后到货需按各自路径核对。[ReceiptDiffServiceImpl.java 第 940 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-wms/src/main/java/com/xzy/erp/wms/service/impl/ReceiptDiffServiceImpl.java) · [技术设计.md](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/docs/%E6%94%B6%E8%B4%A7%E5%B7%AE%E5%BC%82%E5%A4%84%E7%90%86/%E6%8A%80%E6%9C%AF%E8%AE%BE%E8%AE%A1.md)
- 处理差异应保留来源收货单、差异明细、处理原因和关联凭证。实物补发、超收补记、差异退运各有库存和单据后果。项目交接记录确认这些差异来源新增量应与普通领星同步隔离；实物补发转手动签收后，应同时核对定时推仓和自动签收的跳过逻辑。历史回填按建表、拆单、主单回填顺序，脚本可先预览。[ReceiptDiffSupplementServiceImpl.java](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-wms/src/main/java/com/xzy/erp/wms/service/impl/ReceiptDiffSupplementServiceImpl.java) · [会话交接.md](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/docs/%E6%94%B6%E8%B4%A7%E5%B7%AE%E5%BC%82%E5%A4%84%E7%90%86/%E4%BC%9A%E8%AF%9D%E4%BA%A4%E6%8E%A5.md)

## 平台销售、鲸汇订单与售后

普通渠道侧有线上订单、ToB、自动审核、自动分仓、订单发货通知等入口。鲸汇另有订单差异页面。业务人员看到“已发货”时，还需确认 WMS 是否已经消耗本单锁定并生成出库。

| 鲸汇时点 | ERP 行为与排查键 |
| --- | --- |
| 拉取与解析 | 项目说明记录按更新时间分页拉取，合并同单多行、保留原始报文、忽略旧版本。Amazon/Wayfair 非自发货有过滤条件。定位用外单号、报文版本、店铺、仓及 `warehouse_sku`；该来源按仓库 SKU 精确匹配。[鲸汇订单处理流程说明.md](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/docs/%E9%B2%B8%E6%B1%87%E8%AE%A2%E5%8D%95%E5%A4%84%E7%90%86%E6%B5%81%E7%A8%8B%E8%AF%B4%E6%98%8E.md) |
| 到达库存节点 | 待发货触发 LOCK；已发货先完成锁定再 OUTBOUND；取消或需求变更检查 RELEASE。平台/店铺/仓映射不全、出库后商品变化可进入问题件。可补货的库存不足在差异页处理。库存状态与平台履约状态分别维护。[OrderStageServiceImpl.java 第 197 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-sms/src/main/java/com/xzy/erp/sms/service/impl/OrderStageServiceImpl.java) |
| 重推与补偿 | 已出库后调用超时，重试先核 WMS 是否已覆盖本单需求，避免再次扣减。释放按锁定量减已出库量计算。失败、待补货按任务分批重试；问题件的映射由人工处理。排查用订单号、任务类型、任务日志和出库单交叉验证。[OrderStageServiceImpl.java 第 596 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-sms/src/main/java/com/xzy/erp/sms/service/impl/OrderStageServiceImpl.java) · [鲸汇订单库存环节-定时任务与拉单配置.md](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/docs/%E9%B2%B8%E6%B1%87%E8%AE%A2%E5%8D%95%E5%BA%93%E5%AD%98%E7%8E%AF%E8%8A%82-%E5%AE%9A%E6%97%B6%E4%BB%BB%E5%8A%A1%E4%B8%8E%E6%8B%89%E5%8D%95%E9%85%8D%E7%BD%AE.md) |

**RMA 与子流程。** 系统关联平台订单、系统订单及 Seller SKU，售后有退款、退货、补发等后续对象。线下草稿提交前校验 SKU 与子流程完整性，再到待审核；API 同步来源限制手工提交、审核、取消。审核拒绝需原因。平台退货退款号有唯一性检查。追售后时需区分 RMA 主单、退货入库、退款或补发的单据与状态。[RmaServiceImpl.java 第 250 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-sms/src/main/java/com/xzy/erp/sms/service/impl/RmaServiceImpl.java)

## 财务与对账

1. **应付来源。** 尾款等业务事件可写入应付来源，保留采购、供应商、SKU、数量、付款比例、含税单价、税额、币种、核算主体、业务日和到期日。来源有独立汇总标记、应付单号和时间，可据此反查一张应付由哪些来源构成。[AccountPayableController.java 第 280 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-fms/src/main/java/com/xzy/erp/fms/controller/AccountPayableController.java) · [account_payable_source.sql](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/sql/account_payable_source.sql)
2. **生成应付。** 一级按供应商 ID、采购 ID、业务日、应付类型分组；组内再按 SKU ID、含税单价和付款比例聚合数量和各项金额。按组落主表、明细，然后回写来源。不同日或不同业务类型会拆单；应付单数不能直接和来源行数对比。[AccountPayableSourceServiceImpl.java 第 87 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-fms/src/main/java/com/xzy/erp/fms/service/impl/AccountPayableSourceServiceImpl.java) · [AccountPayableServiceImpl.java 第 1096 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-fms/src/main/java/com/xzy/erp/fms/service/impl/AccountPayableServiceImpl.java)
3. **申请与付款。** 合并要求同供应商、付款主体、币种，应付先确认生效。生成付款申请前检查既有申请；生成付款前还需下游申请审核通过且没有有效付款。付款申请有部门负责人、供应链 BP 等审核节点，并提供境内/境外打印。生成付款时汇总明细金额、设置已付为零、关联申请明细及应付状态。[AccountPayableServiceImpl.java 第 781 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-fms/src/main/java/com/xzy/erp/fms/service/impl/AccountPayableServiceImpl.java) · [ZrPayApplyServiceImpl.java](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-fms/src/main/java/com/xzy/erp/fms/service/impl/ZrPayApplyServiceImpl.java) · [ZrPayServiceImpl.java 第 109 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-fms/src/main/java/com/xzy/erp/fms/service/impl/ZrPayServiceImpl.java)
4. **反向核对。** 采购结算调整可生成红字应付，付款作废会清理申请明细的付款号并回写应付状态。对账顺序为采购/调整单 → 来源或红字凭证 → 应付 → 付款申请 → 付款。遇到删除、部分付款、重试，逐张核对主单金额、明细合计、已付金额和下游关联。[PurchaseSettlementAdjustServiceImpl.java 第 210 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-pms/src/main/java/com/xzy/erp/pms/service/impl/PurchaseSettlementAdjustServiceImpl.java) · [ZrPayServiceImpl.java 第 179 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-fms/src/main/java/com/xzy/erp/fms/service/impl/ZrPayServiceImpl.java)

## 采购例外、销售订单和外部仓的衔接

| 业务追问 | 代码中的判断 | 页面与实现 |
| --- | --- | --- |
| 一张采购单能否同时做两次变更？ | 创建时检查已有进行中的变更单；新建可改、可提交，待审核才能审核。追溯原单之外，还要查进行中的变更单号 | [index.vue](file:///D:/myProgram/workCode/zr/xzy-erp-ui-2/xzy-erp-ui/src/views/scm/purchaseChange/index.vue) · [PurchaseChangeServiceImpl.java 第 69 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-pms/src/main/java/com/xzy/erp/pms/service/impl/PurchaseChangeServiceImpl.java) |
| 采购退货什么时候真正扣库存？ | 采购退货有独立的审核与出库动作，出库入口要求待出库状态。新建时校验价格、汇率及有效退货数量。业务核对需区分申请已审核和实际已出库 | [index.vue](file:///D:/myProgram/workCode/zr/xzy-erp-ui-2/xzy-erp-ui/src/views/scm/purchaseReturn/index.vue) · [PurchaseReturnServiceImpl.java 第 234 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-pms/src/main/java/com/xzy/erp/pms/service/impl/PurchaseReturnServiceImpl.java) |
| 供应商考评、免检配置各自如何生效？ | 考评按供应商与考评时间提交、审核，已审核才允许相应取消操作。免检 SPU 提供配置导入、错误行、作废及定时更新状态入口；供应商考评通过本身不能证明某 SKU 当日免检 | [SupplierReviewServiceImpl.java 第 92 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-pms/src/main/java/com/xzy/erp/pms/service/impl/SupplierReviewServiceImpl.java) · [QualityFreeSpuServiceImpl.java 第 275 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-pms/src/main/java/com/xzy/erp/pms/service/impl/QualityFreeSpuServiceImpl.java) |
| B 端订单如何进入履约？ | ToB 审核逻辑生成待审核的系统销售单，复制收件地址、商品明细、子明细，并以来源单号关联。整单关闭会检查下游是否还有未取消订单；标记付款另有状态校验 | [index.vue](file:///D:/myProgram/workCode/zr/xzy-erp-ui-2/xzy-erp-ui/src/views/sms/order/toborder/index.vue) · [TobOrderServiceImpl.java 第 266 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-sms/src/main/java/com/xzy/erp/sms/service/impl/TobOrderServiceImpl.java) |
| 客户、联系人、收件地址如何关联？ | 新建客户按 KH 加年份取序列号，保存主客户后给联系人与收件地址补客户 ID，在同一事务批量保存。主客户编辑路径屏蔽客户编码修改。排查地址变更应再看地址子表入口 | [index.vue](file:///D:/myProgram/workCode/zr/xzy-erp-ui-2/xzy-erp-ui/src/views/sms/customer/listing/index.vue) · [CustomerServiceImpl.java 第 63 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-sms/src/main/java/com/xzy/erp/sms/service/impl/CustomerServiceImpl.java) |
| 领星 FBA 发货为什么没有创建？ | 先判断发货单是否需要同步，再校验 FNSKU、关联 Amazon 货件及其发货状态。出运、分批收货、结束收货、退运和费用更新对应不同任务；需要查业务单、外部映射及具体任务类型 | [LxShipmentSyncServiceImpl.java 第 254 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-wms/src/main/java/com/xzy/erp/wms/service/impl/LxShipmentSyncServiceImpl.java) |
| 外仓同步总览为什么与历史快照不同？ | 现量清洗以转换器和授权配置处理，日快照还带本地同步日期。核对外仓数据需对齐来源系统、授权账号、SKU 和快照日，再与 ERP 库存流水对照 | [index.vue](file:///D:/myProgram/workCode/zr/xzy-erp-ui-2/xzy-erp-ui/src/views/wms/syncInventoryOverview/index.vue) · [SyncInventoryWashServiceImpl.java 第 31 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-wms/src/main/java/com/xzy/erp/wms/service/impl/SyncInventoryWashServiceImpl.java) |

## 前端排查入口

从现场截图确认操作者所在页面和权限，再查该页调用的 API；同一“审核”“提货”或“差异”在不同模块对应不同单据。

| 场景 | 页面 |
| --- | --- |
| 采购部门审、财务审、合同导出；供应商报价审批 | [index.vue](file:///D:/myProgram/workCode/zr/xzy-erp-ui-2/xzy-erp-ui/src/views/scm/purchase/index.vue) · [index.vue](file:///D:/myProgram/workCode/zr/xzy-erp-ui-2/xzy-erp-ui/src/views/scm/supply/quotation/index.vue) |
| 供应商仓实际提货与收货差异处理 | [index.vue](file:///D:/myProgram/workCode/zr/xzy-erp-ui-2/xzy-erp-ui/src/views/wms/pickUp/index.vue) · [index.vue](file:///D:/myProgram/workCode/zr/xzy-erp-ui-2/xzy-erp-ui/src/views/wms/receiptDiff/index.vue) |
| 已发货订单仍有库存差异；客户售后申请 | [index.vue](file:///D:/myProgram/workCode/zr/xzy-erp-ui-2/xzy-erp-ui/src/views/sms/order/orderStage/index.vue) · [index.vue](file:///D:/myProgram/workCode/zr/xzy-erp-ui-2/xzy-erp-ui/src/views/sms/order/rmaList/index.vue) |
| 从应付追到付款申请、付款单 | [index.vue](file:///D:/myProgram/workCode/zr/xzy-erp-ui-2/xzy-erp-ui/src/views/fms/accountPayable/index.vue) · [index.vue](file:///D:/myProgram/workCode/zr/xzy-erp-ui-2/xzy-erp-ui/src/views/fms/zrPayApply/index.vue) · [index.vue](file:///D:/myProgram/workCode/zr/xzy-erp-ui-2/xzy-erp-ui/src/views/fms/zrPay/index.vue) |

## 联调时要观测的任务

| 业务现象 | 联查内容 |
| --- | --- |
| 业务订单已更新、库存未变 | `jingHuiOrderStageJob`、`jingHuiOrderStageRetryJob`，任务类型、映射、失败原因、WMS 锁定单 |
| 发货/收货单已建、外仓无回写 | `shipmentCreateOutboundJobHandler`、`shipmentQueryOutboundJobHandler`、`createInboundJobHandler`、`queryInboundJobHandler`；先确认外部单号、手动签收模式和推送状态 |
| 实际到货与差异页不一致 | `receiptDiffShortageWarnJob`、`receiptDiffRecalcJob`，反馈来源、累计报收、首次有效时间、未结差异记录 |
| 采购侧有应付来源、财务看不到汇总单 | `accountPayableSummaryJob`，来源汇总标记、四项分组键、组内错误日志和回写单号 |

任务名来自代码注册。实际触发频率、开关、外部平台连通性和部署版本取决于目标环境。
