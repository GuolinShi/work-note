---
title: ZR-ERP 长期记忆
updated: 2026-12-10
tags: [zr-erp]
---

# ZR-ERP 长期记忆

本页是后续接手 ZR-ERP 的入口。知识库依据 [[工作/ZR-ERP/AGENTS]]、[[个性化开发规范]]、当前工作树和 Git 提交维护。版本迭代目录中的示例仅说明记录格式。业务事实见 [[ZR-ERP 业务知识]]，可追踪的问题见 [[ZR-ERP 系统问题与建议]]。

## 2026-12-10 源码基线

路径相对于 `D:/myProgram/workCode/zr/`。采购与提货功能分支全名为 `gzzr/feature/20261208_采购与提货优化`。当前采用后端、接口、前端同名功能分支作为业务核对基线；线上部署 SHA 尚待环境资料确认。

| 仓库与用途 | 分支 | 本次读取的 HEAD |
| --- | --- | --- |
| `xzy-ai/xzy/xzy-erp-public`，ERP 四域控制器、服务、Mapper、Job、SQL、设计与交接 | 采购与提货功能分支 | `022320fa7121fc37cf834c7cf2a9bd2d4ae53f63` |
| `xzy-ai/xzy/xzy-erp-private`，实体、枚举、跨服务 API | 同上 | `82201b366804b27d2e32ff50aed1e886ac7fe201` |
| `xzy-erp-ui-2/xzy-erp-ui`，同分支 Vue 页面、请求封装与权限判断 | 同上 | `88cf80a40f727e5708cda8e234c3395dde2b83f4` |
| `xzy-ai/zr-srm`，供应商门户后端、ERP 完工和提货协同 | 同上 | `a4976c56ce91b717a233a4e42a9d6d3226118049` |
| `xzy-ai/zr-srm-common`，SRM 公共依赖 | `dev/feature/20260506` | `35f43ba12b808323e5c81eae956e16678d318cd6` |
| `xzy-ai/xzy-erp-ui`，另一个带采购前端改动的工作树，用于辨别版本 | `gzzr-dev` | `c8ccce65f9fd8677775699b6d6ceff9bca721f82` |

**提交号与本地改动要一同记录。** public 有调拨、物流计划、发货明细、Mapper 和未跟踪 SQL；同分支 UI 的调拨页面有本地改动；SRM 有 POM、SQL 与配置改动；另一个 dev UI 有未提交的采购与报价页面。供应商仓实发量默认空是本地改动的观察项。旧目录中的 main、szxs-uat-new、gzzr-dev-new 和 20260923 分支可用于版本追溯。当前分支的 `StockupController` 已含批量提交及审核，早先根据其他目录判断的接口缺口已纠正。

## 更新步骤

1. 分仓核对 `git branch --show-current`、`git rev-parse HEAD`、`git status --short`。记录提交范围和未提交的业务文件；归属不明的改动先读取用户当前版本。
2. 从上表对应 SHA 执行 `git log <旧SHA>..HEAD --oneline` 和 `git diff --name-status <旧SHA> HEAD`，另查工作区差异和未跟踪业务文件。切换分支时先核对共同祖先及功能版本。
3. 接口变更联查 private 枚举/DTO、public 的状态校验/Mapper、前端按钮/请求、SQL 字典和任务；跨 SRM 的改动也核对接收端。把变更落到相应业务段落和问题条目，再推进受影响仓库的基线。工作区变化即使 SHA 相同也需核对。
4. 问题关闭时记录修复 SHA、回归场景和实际结果。历史测试报告注明环境及日期；用户验收结果单独记录。

同一版本迭代内修复问题时，交付前同步更新 `版本迭代` 下现有文档的对应需求条目。记录现象、根因、修复范围、代码位置或提交号、验证结果及待验收项。遵循该约定，无需用户逐次提醒。

## 长期开发约定

- 编辑前重读磁盘版本，缩小变更范围。对疑似用户手改的内容先判断意图，认为需要调整时先请用户确认。要求与 PRD、设计或代码现状存在实质分歧时，带原文和定位确认，再实施并记录决定。
- 个性化规范适用于新增业务逻辑。新增状态用大写英文字符串并写字典，前端从字典取中文。更新操作记录实际字段前后值。修改接口默认用业务单据与 ID 组成的分布式锁，例如 `ORDER:1001`，锁内重读数据再校验。
- 默认导出上限 10 万条，超限提示。导入前确认数量限制。数据量未知时把循环中的数据库查询和更新改为批量处理。
- 数字输入设最小和最大值，文本长度与数据库一致，弹框表格设置最大高度。内部对象随编辑表单统一提交，用户或需求明确指定即时保存时按其执行。默认导出文件名采用对象名加日期时间，格式为 `yyyyMMddHHmmss`。
- 常用字段长度为备注、地址、网址、简介 255，电话或手机号 323，邮编 32，门牌号和名称 64。数据库变更交付带库名的 SQL，新表按查询和业务约束设置索引。
- 前端先读 ESLint 与 Prettier 配置，交付前对改动文件跑 `npx eslint --fix` 并通过项目类型检查。后端优先用 JDK 21 和 `mvn -o -llr compile -pl <模块> -Dmaven.compiler.source=21 -Dmaven.compiler.target=21`，私有 API 改动先安装到本地仓库。JDK 位于 `D:/software/program/jdk/jdk21`，本地 Maven 仓库位于 `D:/software/program/maven/maven-repository`。
