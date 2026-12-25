# Repository Map

日常维护范围见[平台清单](https://github.com/PureSaber/quant-workspace/blob/main/configs/platform.workspace.yaml)。[2026-12-25 快照](https://github.com/PureSaber/quant-workspace/blob/9968d1bed136f699d0e9778472ab702100ccf13f/configs/platform.workspace.yaml)收录 29 个仓库。
M8 发布清单固定为 14 仓。下表另列汇率换算练习、历史工作区和已归档的兼容层。

本批八项研究完整性升级的候选提交、实际入口和独立验收见
[eight-upgrades-20261012](validation/eight-upgrades-20261012/README.md)。新增能力在 PR 中，合成验收与真实市场有效性分别声明。

[能力目录](https://github.com/PureSaber/quant-workspace/blob/main/src/quant_workspace/capabilities.json)列出各仓库的研究标的、功能、接口、数据状态和依赖关系。在 `quant-workspace` 根目录运行 `quant-workspace --config configs/platform.workspace.yaml capabilities --inventory` 核对源码、提交和证据文件。运行环境、候选验收和发布指针由 `platform-status` 核对。历史记录见[四线交付](validation/four-lines-20261011/README.md)。

| Repo | Role | Key CLI |
|------|------|---------|
| quant-workspace | 路径解析、平台能力清单、源码/环境/候选验收状态及不可变发布门禁 | `quant-workspace show/path/capabilities/platform-status/lab-config` |
| [quant-studio](https://github.com/PureSaber/quant-studio) | 本机统一总览、含期权、海外期货与三个公开数据源的研究模板及原生预检入口、显式运行、只读前向账户、原生事件账本及择时分折/发布展示 | `python -m quant_studio serve/check` |
| quant-pipeline | 研究编排；本地持久任务、批次事务、租约和显式失败重试 | `quant-pipe run`、`python -m quant_pipeline.durable_client` |
| quant-factors | 共享因子与完整公开族目录，分别声明输入要求及缓存边界 | `quant-factors compute/list`、`list --all --json` |
| quant-portfolio | Multi-strategy allocator | `quant-portfolio status` |
| quant-agent | 运行后QA、研究证据联邦与显式生命周期复核；不授予执行权限 | `quant-review run`、`quant-research-workflow federate` |
| quant-execution | Deterministic execution, risk gate, matching and exact ledger | library API |
| quant-crypto-basis | 现货与永续双腿的离线撮合、保证金和账本回放 | `qcb-run-fixture` |
| [quant-crypto-research](https://github.com/PureSaber/quant-crypto-research) | 加密资产资金费、基差和换手成本研究 | `study.py`、`dynamic_carry.py`、`findings/` |
| currency-converter | FX utility / warmup | `python -m currency_converter` |
| sklearn-stock-trend | ML trend prediction | `st-train`, `st-walkforward` |
| a-share-multifactor | Multi-factor equity research | `asm-fetch`, `asm-backtest` |
| [quant-hk-equity](https://github.com/PureSaber/quant-hk-equity) | 港股日频现金账户探索；真实行情、滞后信号、整手税费、训练/留出期；价格收益，未获可投资认证 | `quant-hk fetch/preflight/run` |
| [quant-us-equity](https://github.com/PureSaber/quant-us-equity) | 美股研究扩展（private）；不属于既有M8认证范围 | 入口与证据见授权仓库 |
| [quant-fund](https://github.com/PureSaber/quant-fund) | 基金研究、场外申赎模拟和FOF监控；已有真实净值小样本，完整条款、分红和分用途日历仍未闭合 | `python -m quant_fund.cli`、`streamlit run app.py` |
| [quant-stat-arb](https://github.com/PureSaber/quant-stat-arb) | 统计套利研究（private）、原生只读预检和Studio配置文件入口；不属于既有M8认证范围 | `python -m quant_stat_arb preflight/run` |
| [quant-timing](https://github.com/PureSaber/quant-timing) | 指数仓位和风格择时研究；原生只读预检、因果回放、发布门禁、分折及账本归因；Studio已接入。固定仓位/风格反事实已接入Studio，核验完整候选族与原生文件集合，候选禁发仓位 | `python -m quant_timing preflight/run/compare` |
| quant-data-kit | Shared data layer + catalog | `qdk-validate`, `qdk-catalog list` |
| quant-lab | Experiment index + HTML dashboard | `quant-lab scan/export html` |
| quant-report-hub | 图表、账本及反事实归因；独立报价的有符号成交价差和原生重算 | `quant-report run/cash-price-bridge/verify-cash-price-bridge` |
| quant-regime | Market regime detector | `quant-regime detect`, `detect-multi` |
| quant-risk-monitor | Portfolio risk alerts | `quant-risk check` |
| quant-paper-sim | Paper trading simulator | `quant-paper step` |
| [quant-cta](https://github.com/PureSaber/quant-cta) | 期货趋势、跨品种配仓和风险贡献研究 | `study.py`、`risk_study.py`、`findings/` |
| quant-futures-spread | 原认证 fixture 保留；international 子项目提供独立海外期货研究 | `qfs-certified-backtest`、`python -m qfs_global.cli` |
| [quant-options](https://github.com/PureSaber/quant-options) | 私有期权研究：定价、IV/Greeks、期权链、组合情景和账户回放 | `python -m quant_options.cli` |
| [quant-swaps](https://github.com/PureSaber/quant-swaps) | 单币种利率互换、双曲线、抵押/敞口/CVA及离线清算账本 | `python -m quant_swaps.workbench` |
| [quant-strategy-adapters](https://github.com/PureSaber/quant-strategy-adapters) | 复用原生账户的多市场CTA风险预算；年度SEC财报事件研究 | `strategy-adapters portfolio-trend`、`python -m quant_strategy_adapters.cli` |
| quant-infra-workspace | Private cross-repository health and governance workspace | `scripts/health-check.ps1` |
| quant-research-notes | 仓库地图、研究边界、治理及验收证据索引 | Markdown与`contracts/m8` |
| research-workspace | Cross-product arb research (TaskSolver) | `scripts/run_backtest.py` |
| spread-backtest-viz | Deprecated compatibility shim；2026-09-05已归档为只读 | `spread-viz run` |

Local path for futures: `quant-futures-spread` (sibling under workspace root)

## Architecture docs

| Doc | Location |
|-----|----------|
| Stack dependency graph | This file (below) |
| research-workspace data flow | [research-workspace/docs/ARCHITECTURE.md](https://github.com/PureSaber/research-workspace/blob/main/docs/ARCHITECTURE.md) |
| Tech debt register | [TECH_DEBT.md](TECH_DEBT.md) |
| Viz merge plan | [quant-report-hub/docs/MERGE_PLAN.md](https://github.com/PureSaber/quant-report-hub/blob/main/docs/MERGE_PLAN.md) |
| Workspace maintenance log | [quant-infra-workspace/docs/OPTIMIZATION_LOG.md](https://github.com/PureSaber/quant-infra-workspace/blob/main/docs/OPTIMIZATION_LOG.md) |

See also [run-contract.md](run-contract.md).

日常源码目录、固定提交的集成环境、冻结研究账户分别管理，见[工作区维护说明](WORKSPACE_GUIDE.md)。
M8真实市场门禁以[M8状态](validation/m8/M8_STATUS.md)和[M9里程碑](https://github.com/PureSaber/quant-research-notes/milestone/1)为准。

当前功能、研究进度、视觉与操作体验、资产成熟度及后续工作见[2026-10-03平台进展](validation/p0-p2-20261003/README.md)。五个新增应用已完成七份实际产物的跨仓消费与损坏拒绝验收；这种验收不提升市场数据或策略有效性状态。

## Dependency direction

```text
quant-workspace ── resolves paths ──► quant-lab / quant-pipeline / quant-portfolio

quant-studio ── declared templates / CLI ──► a-share-multifactor / quant-hk-equity / quant-paper-sim
             ├─ native preflight / CLI ──► quant-fund / quant-us-equity
             ├─ offline fixture / native ledger views ──► quant-futures-spread / quant-crypto-basis
             ├─ research config file / native preflight ──► quant-stat-arb
             ├─ research config / verified folds and publication ──► quant-timing
             └─ read-only account inspection ──► quant-pipeline

quant-fund ── independent fund research / OTC ledger ──► read-only integration snapshot
quant-timing ── validated position_scale ──► quant-paper-sim / quant-portfolio configuration

quant-data-kit ──► a-share-multifactor / quant-futures-spread / quant-crypto-basis
                 └► quant-hk-equity（同时复用quant-factors与quant-execution）
                 └► sklearn-stock-trend
                 └► qdk-catalog

quant-execution ── deterministic fills/ledger ──► certified research engines

quant-factors ── validation/factors ──► research engines

research engines ── writes standard/v2 ──► quant-lab
                                            └► quant-report-hub attribution

quant-hk-equity ── standard/v1 + exploratory standard/v2 ──► quant-lab
quant-us-equity / quant-fund ── exploratory standard/v2 ──► quant-lab
quant-timing / quant-stat-arb ── standard/v1研究列约定 ──► 需逐链路消费验收

quant-agent ── reads ──► run outputs ── writes ──► review_manifest.json

quant-pipeline ── orchestrates ──► regime → paper → risk → lab → html

quant-regime detect-multi ──► position_scale JSON ──► quant-paper-sim / quant-portfolio

quant-paper-sim ── writes ──► state/holdings.csv, state/nav.csv
quant-risk-monitor ── reads ──► capital_curves.csv, paper sim holdings, spread NAV
quant-portfolio ── reads ──► strategy nav/holdings
                 └─ optimization/capacity ──► target weights

quant-risk-monitor ── VaR/CVaR/stress/liquidity/factor risk ──► alerts + metrics
```

探索性v2导出表示产物接口已适配，不等于执行认证或真实公司行动证据完整。港股现有真实研究仍为价格收益；美股价格链、基金完整业务资料以及独立前向结果仍有缺口。当前推进清单见[P0—P2验收计划](validation/p0-p2-20261003/PLAN.md)。

## GitHub

- https://github.com/PureSaber/quant-workspace
- https://github.com/PureSaber/quant-pipeline
- https://github.com/PureSaber/quant-factors
- https://github.com/PureSaber/quant-portfolio
- https://github.com/PureSaber/quant-agent
- https://github.com/PureSaber/quant-execution
- https://github.com/PureSaber/quant-crypto-basis
- https://github.com/PureSaber/a-share-multifactor
- https://github.com/PureSaber/quant-hk-equity
- https://github.com/PureSaber/quant-us-equity (private)
- https://github.com/PureSaber/quant-fund
- https://github.com/PureSaber/quant-stat-arb (private)
- https://github.com/PureSaber/quant-timing
- https://github.com/PureSaber/quant-studio
- https://github.com/PureSaber/sklearn-stock-trend
- https://github.com/PureSaber/currency-converter
- https://github.com/PureSaber/quant-data-kit
- https://github.com/PureSaber/quant-lab
- https://github.com/PureSaber/quant-report-hub
- https://github.com/PureSaber/quant-research-notes
- https://github.com/PureSaber/quant-regime
- https://github.com/PureSaber/quant-risk-monitor
- https://github.com/PureSaber/quant-paper-sim
- https://github.com/PureSaber/quant-futures-spread
- https://github.com/PureSaber/quant-infra-workspace (private)
- https://github.com/PureSaber/spread-backtest-viz (deprecated shim; archived read-only)
