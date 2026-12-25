# Quant Research Notes

这里收录量化仓库群的研究方法、实验记录和跨仓验收证据。

| 想做什么 | 从哪里开始 |
|---|---|
| 查找研究标的、方法和对应仓库 | [仓库地图](repos.md) · [工作区维护](WORKSPACE_GUIDE.md) |
| 编写或更新项目说明 | [文档规范与 README 提纲](DOCUMENTATION.md) |
| 记录一次研究或复核 | [实验记录模板](experiment-log/README.md) · [研究门槛](BUSINESS_DIRECTION_20261022.md) |

阶段记录：[2026-10-22 业务决定与研究门槛](BUSINESS_DIRECTION_20261022.md)、
[故障分级契约](FAILURE_HANDLING_20261022.md)、
[Timing 与四 ETF 数据核验](validation/business-direction-20261022/README.md)。

当前日常入口：[Quant Studio 工作台](https://github.com/PureSaber/quant-studio)、[操作指南](https://github.com/PureSaber/quant-studio/blob/main/DAILY_WORKFLOW.md)、[部署与备份](https://github.com/PureSaber/quant-studio/blob/main/DEPLOYMENT.md)。工程及跨设备实测见 [2026-10-10 工作台正式验收记录](validation/workbench-acceptance-20261010.md)，后续真实重启的自动启动结果见 [2026-10-11 重启验收](validation/windows-reboot-20261011.md)；前阶段能力说明保留于 [工作台阶段记录](validation/workbench-20261010.md)。

新增：[免费海外衍生品来源](validation/free-derivatives-20261011.md)。

新增：[11–20 研究可信度使用指南](research-integrity-11-20.md) 与 [事前投资目标示例](examples/investment-objective.json)。

Knowledge base and roadmap for the PureSaber quant research multi-repository workspace.

## Contents

| Doc | Description |
|-----|-------------|
| [四条并行开发线交付](validation/four-lines-20261011/README.md) | 能力与运行状态、研究证据复核、批次与共享输入、FOF费用及多市场CTA；实际验收和人工依赖 |
| [Windows 真实重启验收](validation/windows-reboot-20261011.md) | 自动启动、历史研究保留、新研究、备份恢复及远端登录后报告回看均通过 |
| [免费衍生品来源验收](validation/free-derivatives-20261011.md) | Cboe VX、NSE 指数 F&O、Deribit 数据接入、网页流程与分析边界 |
| [衍生品研究工程验收](validation/derivatives-20261011.md) | 期权、海外期货、共享数据/账户、工作台接入与真实数据边界 |
| [roadmap.md](roadmap.md) | Learning path and project phases |
| [repos.md](repos.md) | Repository map and dependencies |
| [WORKSPACE_GUIDE.md](WORKSPACE_GUIDE.md) | 日常源码同步、固定提交集成与冻结研究环境的维护边界 |
| [2026-10-08 P0—P1开发验收](validation/p0-p1-development-20261008/README.md) | 数据证据、任务中心、基金对账、前向流程、成本风险、组合穿透与独立环境管理 |
| [2026-10-08仓库群维护](validation/maintenance-20261008/README.md) | 分支保护、纳秒消费者修复、外围仓PR验收、归档部署准备及真实业务资源评估 |
| [2026-10-01维护与r4登记](validation/maintenance-20261001/README.md) | 行动观察契约修复、新环境验收、旧账户保留与新前向起点 |
| [2026-10-03轻量市场数据验收](validation/maintenance-20261001/RESOURCES.md#当前阶段轻量真实行情验收) | 四ETF真实日线采集、重复一致性和下游输入检查通过；全量数据建设延期 |
| [轻量真实数据全栈验收规范](validation/light-market-data-20261003/STACK_POLICY.md) | 各市场小样本预算、异常注入、续跑与存储验收，以及尚未覆盖的业务范围 |
| [当前P0—P2进展](validation/p0-p2-20261003/README.md) | 23仓能力、统一入口及历史验收；Studio十一模板工作台，真实业务缺口保留，当前工作范围见低频平台维护 |
| [2026-10-06—07低频平台维护](validation/p0-p2-20261003/LOW_FREQUENCY_MAINTENANCE.md) | 当前以界面、低频时间及账本一致性、跨仓兼容和代码运维为重点；包含正式验收和逐步合并证据，完整纳秒链路列为可选兼容工作 |
| [2026-10-07低频后续验收](validation/p0-p2-20261003/LOW_FREQUENCY_FOLLOW_THROUGH.md) | 依赖与文档维护、报告独立入口、四只真实公募13386条净值及分红修复；A股PIT和基金真实业务继续 |
| [2026-10-07浏览器界面与报告验收](validation/p0-p2-20261003/BROWSER_UI_ACCEPTANCE.md) | 桌面及390像素流程通过，修复持仓展示和基金报告溢出；无脚本iframe仍复现宿主异常，兼容性缺口保留 |
| [TECH_DEBT.md](TECH_DEBT.md) | Security / maintainability debt register |
| [pitfalls.md](pitfalls.md) | Common backtest / ML mistakes |
| [research-integrity-v1.md](research-integrity-v1.md) | PIT data, validation, run contract, risk and attribution standard |
| [cross-asset-multifrequency-v2-rfc.md](cross-asset-multifrequency-v2-rfc.md) | Cross-asset data, time and standard/v2 contract RFC |
| [validation/m7/](validation/m7/) | M7状态、验收规范、历史FAIL、修复PASS和PR合并就绪审计 |
| [validation/m8/](validation/m8/) | M8全栈软件发布、14仓不可变清单、tag、CI和独立验证证据 |
| [validation/risk-pit-20260926/](validation/risk-pit-20260926/) | 联合约束、真实PIT证据、风险模型与前向观察 |
| [validation/governance/](validation/governance/) | P0-P2治理结项、独立只读验收与公开证据清单 |
| [P0_GITHUB_GOVERNANCE_CONTROLS.md](P0_GITHUB_GOVERNANCE_CONTROLS.md) | 14仓分支/tag平台保护与break-glass审计控制 |
| [P2_GITHUB_METADATA_AND_LIFECYCLE.md](P2_GITHUB_METADATA_AND_LIFECYCLE.md) | 18仓GitHub元数据与deprecated shim归档证据 |
| [experiment-log/](experiment-log/) | 研究摘要、复核结论和记录模板 |

## 历史仓库示例（2026-10）

以下保留当时的项目说明。当前开发范围见[仓库地图](repos.md)。

```text
currency-converter        → Python CLI warmup
sklearn-stock-trend       → supervised learning + walk-forward
a-share-multifactor       → factor IC + quantile + retail backtest
quant-hk-equity           → 港股日频探索性价格收益研究；真实数据与现金账本，未获可投资认证
quant-us-equity           → 美股研究扩展（private），不属于既有M8认证范围
quant-fund                → 基金研究、场外申赎与FOF监控；软件及轻量真实净值验收，真实申赎继续
quant-stat-arb            → 统计套利研究扩展（private），不属于既有M8认证范围
quant-timing              → 指数仓位与风格择时；因果回放及样本外门禁
quant-studio              → 本机研究模板页面；预览配置并显式执行上游CLI
quant-data-kit            → shared AKShare + Parquet + validation
quant-execution           → deterministic execution and exact ledger
quant-lab                 → cross-project experiment index
quant-report-hub          → unified charts (spread + equity adapters)
quant-crypto-basis        → fixture-certified crypto basis research
quant-futures-spread      → 原认证 fixture；独立海外期货研究
quant-options             → 私有期权定价、风险分析和账户回放
quant-infra-workspace     → private cross-repository health and governance tooling
spread-backtest-viz       → deprecated compatibility shim; archived read-only
```

港股首版说明与复现证据见[quant-hk-equity研究记录](https://github.com/PureSaber/quant-hk-equity/blob/main/docs/RESEARCH.md)。当前仅覆盖固定观察名单，不包含完整公司行动与历史PIT证券主表；该仓采用standard/v1研究产物，不属于已有standard/v2认证范围。

## Local workspace

Clone sibling repositories under a workspace root and set:

```powershell
$env:QUANT_WORKSPACE_ROOT = "<workspace-root>"
```

日常按 [平台开发清单](https://github.com/PureSaber/quant-workspace/blob/main/configs/platform.workspace.yaml) 定位仓库。安装 quant-workspace 后从共同父目录执行，根路径请换为实际位置：

```powershell
quant-workspace --config quant-workspace/configs/platform.workspace.yaml show
```

`desktop.workspace.yaml` 保留旧桌面布局，覆盖根目录也不会改变它的项目范围。下方命令仅适用于已配置的私有基础设施仓，检查 14 仓历史 M8 范围；阅读研究记录或打开 Studio 无需先执行。

```powershell
cd quant-infra-workspace
powershell -File scripts/health-check.ps1
```

## 怎样保存一项可复查的研究

1. 在专题仓或本库按[实验记录模板](experiment-log/README.md)写一份研究记录。需要跨仓验收时，在 `validation/` 下另建日期目录并链接可共享的回执。
2. 同时写明通过和失败的候选、复核方法、结论边界及下一步。已有记录保留原日期，新证据另加链接。
3. 在本页目录或对应主题页加入口。Studio 中按项目保存实验与笔记；若使用外部成果快照，还需在快照来源列表中登记文档并刷新，新增 Markdown 文件不会自动出现在网页上。

M8 合约维护另见 [验证脚本](contracts/m8/validate_contracts.py)。从本仓根目录使用已安装 [锁定依赖](contracts/m8/requirements.lock) 的 Python 3.12 运行 `python contracts/m8/validate_contracts.py`，通过时输出 `M8 contracts: PASS`。检查对象是合约和固定样例。

## 文档与工程约定

跨仓文档维护见[文档规范](DOCUMENTATION.md)。安装、测试、配置路径和输出目录以各仓 README 和维护指引为准。

## 机构研究扩展（2026-10-11）

新增三类机构常见研究能力，交付记录见 [institutional-research-20261011](validation/institutional-research-20261011.md)。

统一入口与合成输入用法见相邻仓库 [quant-workspace/profiles/institutional-research](https://github.com/PureSaber/quant-workspace/blob/main/profiles/institutional-research/README.md)。此增量提供离线合成验收、账户回放和独立 Studio 入口；真实市场数据与权限仍须明确提供。验收命令及边界见上述入口。

## 研究证据升级（2026-10-12）

经济可比性、独立金融基准、冻结预测到执行、连续共享资金、数据修订影响、模型诊断、
Linux 执行隔离与助手语义评测见 [八项交付与独立验收](validation/eight-upgrades-20261012/README.md)。
该记录提供候选提交、PR、实际跨仓复验和 CI 原始证据，并单独列出私有读取凭据依赖。
