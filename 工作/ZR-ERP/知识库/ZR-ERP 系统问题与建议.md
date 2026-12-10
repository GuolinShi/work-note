---
title: ZR-ERP 系统问题与建议
updated: 2026-12-10
tags: [zr-erp]
---

# ZR-ERP 系统问题与建议

## 核查口径

核查日期为 2026-12-10，仓库、工作树和 SHA 见 [[ZR-ERP 长期记忆]]。以下按业务影响排序。**代码已核实**指同一基线中能直接对出的判断或写入行为；**条件风险**指后果依赖并发、数据或环境；**回归缺口**来自项目交接记录。本次未连接运行环境。优先级为本次建议，验收用例尚待执行。

### 1. 高 · 采购单批量财审筛掉全部正常候选单【已修复，待页面验收】

修复记录（2026-12-10）：采购批量按钮和提交前筛选已统一比较字符串 7。原问题：采购后端部门审核通过写入字符串 `7`。同分支采购列表单笔按钮也认 `7`，但批量按钮可用性判断和提交前过滤均用 `FINANCE_APPROVAL`。拥有权限的财务人员可能逐笔可审，勾选同一批单据却无法操作。建议两个判断共用同一状态常量，按既有存储值修正。验收包含单张、多张全为 7、混入 5、无财审权限四种组合；核对按钮和实际提交 ID。[PurchaseStatusEnum.java 第 19 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-private/xzy-pms-api/src/main/java/com/xzy/erp/pms/enums/PurchaseStatusEnum.java) · [index.vue 第 246 行](file:///D:/myProgram/workCode/zr/xzy-erp-ui-2/xzy-erp-ui/src/views/scm/purchase/index.vue)；批量逻辑在同文件第 724、874 行。

### 2. 高 · 供应商报价进入财审后页面入口不显示【已修复，待页面验收】

修复记录（2026-12-10）：报价财审入口已统一比较字符串 7。原问题：后端部门通过写 `QuotationStatusEnum.FINANCE_AUDITING.getStatusValue()`，值为 `7`。前端行操作比较字面量 `FINANCE_AUDITING`。报价生效及价格同步都要等财审通过，这个入口会直接影响供应商报价更新。建议以持久化状态码统一判断。用有财审权限的账号从新建走完整两级审批，检验财审按钮、拒绝原因、重提及最终价格生效时间。[QuotationStatusEnum.java 第 14 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-private/xzy-pms-api/src/main/java/com/xzy/erp/pms/enums/QuotationStatusEnum.java) · [QuotationServiceImpl.java 第 398 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-pms/src/main/java/com/xzy/erp/pms/service/impl/QuotationServiceImpl.java) · [index.vue 第 77 行](file:///D:/myProgram/workCode/zr/xzy-erp-ui-2/xzy-erp-ui/src/views/scm/supply/quotation/index.vue)

### 3. 高 · 采购财审字典脚本的重复执行条件错误【代码已核实】

脚本以字典值 `FINANCE_APPROVAL` 判断是否已建，再插入 `7`。若环境已有 7 且没有英文值，每次执行仍进入排序顺延与插入分支。有无唯一约束决定表现为重复行还是插入失败；前置排序更新也要一起检查。建议将判断和写入统一为已核实的状态码，并先清点目标环境已有值、行数、排序和约束。验收在空字典、已有 7 两种起点各连续执行两次，第二次应保持值、行数和排序一致。[purchase_pickup_req2_20261209.sql](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/sql/purchase_pickup_req2_20261209.sql) · [PurchaseStatusEnum.java 第 19 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-private/xzy-pms-api/src/main/java/com/xzy/erp/pms/enums/PurchaseStatusEnum.java)

### 4. 高 · 应付自动汇总和手工汇总重叠时可能重复生成应付【条件风险】

Job 持有最多 600 秒的锁，手工入口直接调用汇总。两个执行者可能各自读到同一批未汇总来源；组内先保存应付主从表，然后仅对仍未汇总的来源做条件更新，调用方没有比较回写行数。第二次更新零行仍可能留下另一张应付。建议两入口共用互斥，同时在组事务里把来源认领数与期望数做强校验，让未完整认领的主从单回滚。验收同一来源组被两个执行者同时读到、锁超时和失败后重跑，检查每行来源只归属一张有效应付且总额守恒。[AccountPayableSummaryJob.java](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-fms/src/main/java/com/xzy/erp/fms/job/AccountPayableSummaryJob.java) · [AccountPayableController.java 第 294 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-fms/src/main/java/com/xzy/erp/fms/controller/AccountPayableController.java) · [AccountPayableServiceImpl.java 第 1192 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-fms/src/main/java/com/xzy/erp/fms/service/impl/AccountPayableServiceImpl.java) · [AccountPayableSourceMapper.xml](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-fms/src/main/resources/mapper/AccountPayableSourceMapper.xml)

### 5. 高 · 删除未付款单与作废走不同的申请明细回写路径【代码已核实，数据影响待验证】

新增付款会把付款号和已关联标记写入申请明细。作废先清理该关联，再回写应付状态；删除未付款单只见删除主单、回写应付状态。删除又按 ID 逐笔校验和写入，方法未声明整批事务。风险为申请行仍显示旧付款号，或一批中前单已删、后单因已付款报错。建议业务确认删除和作废的历史保留规则，抽取共同的解除关联处理并明确整批语义。验收删除后按原付款号反查申请行和付款明细，再验证能否重新付款。[ZrPayController.java 第 92 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-fms/src/main/java/com/xzy/erp/fms/controller/ZrPayController.java) · [ZrPayServiceImpl.java 第 160 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-fms/src/main/java/com/xzy/erp/fms/service/impl/ZrPayServiceImpl.java)

### 6. 高 · 新增付款对空金额明细使用了两套集合【代码已核实】

新增时过滤金额为 null 的行，用过滤后的集合算总额并保存明细，却用原集合给付款申请明细回写付款号。全空时明细服务会抛错，因此重点是**一行有金额、一行为空**的混合输入：被过滤行可能仍标记已关联。建议入口逐行校验并给出错误行，或在业务允许跳过时只回写实际落库的明细。验收混合输入后核对付款明细、申请明细标记和主单总额逐行一致。[ZrPayServiceImpl.java 第 109 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-fms/src/main/java/com/xzy/erp/fms/service/impl/ZrPayServiceImpl.java) · [ZrPayItemServiceImpl.java 第 33 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-fms/src/main/java/com/xzy/erp/fms/service/impl/ZrPayItemServiceImpl.java)

### 7. 中 · 备货批量提交与审核可能静默漏单【代码已核实】

两个批量接口均存在。实现按请求 ID 查库，仅判断结果非空，再对查到的记录做状态校验和逐笔处理。若请求有两张单，其中一张已删除，只要另一张有效就可返回成功。建议先对去重请求 ID 和实得 ID 做集合差，按产品选择整批拒绝或逐笔返回缺失原因。验收有效、缺失、重复、状态变化、超过 100 条五类输入。[StockupServiceImpl.java 第 242 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-pms/src/main/java/com/xzy/erp/pms/service/impl/StockupServiceImpl.java) · [StockupController.java 第 159 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-pms/src/main/java/com/xzy/erp/pms/controller/StockupController.java)

### 8. 中 · 提货确认把两个时间字段写成同一批的首行时间【代码已核实，业务口径待确认】

接口逐行要求实际提货日期，却在分单处理前从全部计划行取首个日期，随后用它更新每张提货单的实际提货日期及 `labelingDate`；详情页把后者展示为“实际可提货时间”。跨单实际日期不一致时会丢失差异，已采集的可提货时间也可能被覆盖。建议先确认“实际可提货”与“实际提货”的取值来源、批量是否允许不同日期。验收用两张异日提货单，先录入可提货时间，再确认、刷新、导出并与 SRM 回传核对。[PickUpServiceImpl.java 第 610 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-wms/src/main/java/com/xzy/erp/wms/service/impl/PickUpServiceImpl.java) · [index.vue 第 415 行](file:///D:/myProgram/workCode/zr/xzy-erp-ui-2/xzy-erp-ui/src/views/wms/pickUp/index.vue)

### 9. 中 · 财务汇总的部分失败在操作结果中不可见【代码已核实】

按组汇总捕获异常并累计失败组数，但仅返回成功数。手工入口据此返回“汇总完成”；自动任务也只记录成功张数。失败组与本轮没有可处理来源，对操作人可能都表现为生成零张。建议返回成功数、失败数和可追溯的失败组键，让调度按部分失败产生提示。验收制造一组成功、一组因数据缺失失败，检查页面、调度日志及修复后仅重试失败来源。[AccountPayableSourceServiceImpl.java 第 55 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-fms/src/main/java/com/xzy/erp/fms/service/impl/AccountPayableSourceServiceImpl.java) · [AccountPayableController.java 第 294 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-fms/src/main/java/com/xzy/erp/fms/controller/AccountPayableController.java)

### 10. 中 · 报收反馈保存失败后，差异重算可能找不到原始数量【条件风险】

海外仓和 Wayfair 的反馈写入异常只记日志。兜底任务从未结差异和近期**已经写入**的反馈里收集收货单；首次反馈未落库且无未结差异时，重算自身没有原始报收可恢复。后续仓库轮询或事件重放能否补回取决于来源。建议保留带来源、外单号和收货单号的可重试失败记录。验收“首次反馈写失败、后续无新反馈”与“相同累计反馈重放”，检查最终差异恢复且不重复建单。[ReceiptFeedbackServiceImpl.java 第 95 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-wms/src/main/java/com/xzy/erp/wms/service/impl/ReceiptFeedbackServiceImpl.java) · [ReceiptDiffServiceImpl.java 第 245 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-wms/src/main/java/com/xzy/erp/wms/service/impl/ReceiptDiffServiceImpl.java) · [技术设计.md](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/docs/%E6%94%B6%E8%B4%A7%E5%B7%AE%E5%BC%82%E5%A4%84%E7%90%86/%E6%8A%80%E6%9C%AF%E8%AE%BE%E8%AE%A1.md)

### 11. 中 · RMA 单笔审核遇到非法审核值可返回成功【代码已核实】

服务校验来源和待审核状态后，仅对同意或拒绝两个值执行处理，缺少兜底分支。控制器在方法返回后直接返回成功。建议在调用处理前校验枚举；验收空值、未知值、拒绝未填原因、合法通过及重复提交，失败时应保持原状态并明确返回原因。[RmaServiceImpl.java 第 275 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-sms/src/main/java/com/xzy/erp/sms/service/impl/RmaServiceImpl.java) · [RmaController.java 第 101 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-sms/src/main/java/com/xzy/erp/sms/controller/RmaController.java)

### 12. 中 · 收货补发后的真实异步回写缺少完整回归记录【回归缺口】

项目交接记载已有测试环境单据和后台模拟回归，也列出未完成的真实任务验证。重点是转手动后的 Amazon/Wayfair 自动签收、海外仓回写、已有处理中差异再补发、多箱及重复提交、普通和补发单混合时的领星实际消费。建议记录每个样本的原单、补发、外仓回写、任务日志及最终数量，区分普通单正常同步与差异来源单跳过。验收要求同一原单无二次签收、补发无额外外推，正常业务同步量准确。[会话交接.md](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/docs/%E6%94%B6%E8%B4%A7%E5%B7%AE%E5%BC%82%E5%A4%84%E7%90%86/%E4%BC%9A%E8%AF%9D%E4%BA%A4%E6%8E%A5.md) · [LxShipmentSyncServiceImpl.java 第 802 行](file:///D:/myProgram/workCode/zr/xzy-ai/xzy/xzy-erp-public/xzy-wms/src/main/java/com/xzy/erp/wms/service/impl/LxShipmentSyncServiceImpl.java)

## 建议处理顺序

先联调采购和报价财审并验证字典脚本（1–3），同时用隔离测试数据核对应付幂等和付款关联（4–6）。供应链、销售与仓库可分别按 7–8、11、10/12 回归。每条关闭时补目标分支、修复 SHA、测试环境、输入、预期和实际结果。属于业务选择的口径先由产品确认。
