# 量化投研仓库地图

研究一条策略，从对应的市场或策略仓开始。已有多条策略的收益序列，可以直接进入组合配置。追查一次运行，则从手里的文件找下游工具。

[整体投研架构](#整体投研架构) · [研究工作流](#典型多仓研究工作流) · [仓库与入口](#仓库与入口) · [跨仓结果怎么查](#跨仓结果怎么查) · [当前开发范围与历史发行](#当前开发范围与历史发行)

## 整体投研架构

专题仓定义研究对象、策略规则和比较基准。共享仓提供数据、计算、交易模拟和复核工具。同一个专题可以调用多个共享仓，也可以把研究结果交给组合仓继续研究。

| 研究环节 | 要回答的问题 | 主要仓库 | 看什么结果 |
|---|---|---|---|
| 数据准备 | 在决策时点能看到哪些信息？ | `quant-data-kit` 与各市场专题仓 | 数据快照、股票池或合约清单、可见时间 |
| 信号研究 | 新因子增加了什么信息？信号在哪些市场状态下有效？ | `quant-factors`、`quant-regime` | 因子值、覆盖率、市场状态序列 |
| 策略验证 | 信号怎样改变选股、方向和调仓时点？ | 量选、CTA、统计套利等专题仓 | 候选名单、目标持仓、基准与对照组 |
| 组合与风险 | 多条策略怎样分配资金？哪些约束会改变目标？ | `quant-portfolio`、`quant-risk-monitor` | 目标权重、风险贡献、限额检查 |
| 成交与账户 | 哪些委托成交了？费用和现金怎样影响净值？ | `quant-execution`、`quant-paper-sim` 与各策略仓 | 委托、成交、持仓、现金与净值 |
| 复核与归因 | 差异来自策略、仓位、成本还是汇率？ | `quant-lab`、`quant-report-hub`、`quant-agent` | 运行记录、归因明细、复核报告 |

网页操作从 [Quant Studio 日常指南](https://github.com/PureSaber/quant-studio/blob/main/DAILY_WORKFLOW.md) 进入。`quant-workspace` 定位仓库和环境，`quant-pipeline` 按配置调度任务。研究结论和下一次复核条件记入[实验记录](experiment-log/README.md)。

## 典型多仓研究工作流

[A 股选股](#a-股多因子选股) · [市场状态与择时](#市场状态与择时) · [期货 CTA](#商品期货-cta) · [股票统计套利](#股票统计套利) · [多策略配置](#多策略组合配置) · [模拟账户](#模拟账户跟踪)

### A 股多因子选股

**在动量评分中加入低波动，会换掉哪些股票？扣费后表现如何？**

1. 在 [A 股量选](https://github.com/PureSaber/a-share-multifactor) 固定股票池、调仓日和费用。历史研究通过 `quant-data-kit` 准备行情、交易状态和当时可见的财报。
2. 量选调用 [quant-factors](https://github.com/PureSaber/quant-factors) 计算量价因子。参考[因子配置](https://github.com/PureSaber/a-share-multifactor/blob/main/configs/run_four_factors.yaml)中的方向做两组对照。基线组只用 20 日动量，双因子组将 20 日动量和取负的 20 日波动率分别标准化后等权平均。
3. 量选按分数选股，调用 `quant-execution` 模拟成交。先在两次运行的 `standard/v2/` 中找出持仓首次分歧的日期，沿委托和成交记录追查原因，再对照 `backtest_stats.csv` 中的扣费收益和回撤。

先在因子仓做[动量与低波动增量检验](https://github.com/PureSaber/quant-factors/blob/main/docs/momentum-low-volatility.md)，再在量选做[持仓与成本对照](https://github.com/PureSaber/a-share-multifactor/blob/main/docs/momentum-low-volatility.md)。比较两次 IC 前，统一股票池、预测期和收益起点。量选可用的共享因子以其环境内的 `python -m quant_factors.cli list --json` 为准。

### 对照不同选股规则和跨市场组合

想知道换一套选股规则后，收益差异有多少来自交易成本，可以从 [A 股选股对照](https://github.com/PureSaber/quant-strategy-adapters/tree/main/research/stock_selection) 进入独立回放。固定输入、基准和成交时点，先复核原规则的名单与逐日净值，再改变规则或费用。进一步对照市场状态、仓位和股票池时，使用同一时间窗口。配置好 [Studio 选股研究页](https://github.com/PureSaber/quant-studio#a-股选股研究页) 后，可分别查看历史回放与逐日追加的模拟回执。对照 ETF 轮动和跨市场组合时，分别记录交易日历、缺失行情、币种和风险预算。

代码与本地数据分开维护。已观察的历史区间只能用于回顾，运行回放不会自动更新日常模拟账户或任务。

### 市场状态与择时

**给模型仓位加上市场状态上限，哪些交易日会减仓？**

用 [quant-regime](https://github.com/PureSaber/quant-regime) 的 `history` 生成逐日上限。在 [quant-timing](https://github.com/PureSaber/quant-timing) 的同一组价格上跑两次，第二次把 `regime.combine` 设为 `cap`，用 `regime.history` 读取 `history.csv`。逐日比较 `position_history.csv` 的模型仓位、外部上限和实际采用的系数，再对照换手、费用与回撤。只调整最新目标时，改用含日期的 `regime.snapshot`。

### 商品期货 CTA

**同一批合约上，动量和突破策略对交易成本有多敏感？**

[quant-cta](https://github.com/PureSaber/quant-cta) 的 `study.py` 读取 `quant-data-kit` 行情快照，由 `quant-futures-spread` 选择合约。多市场配置再通过 `quant-strategy-adapters` 分配风险预算。`quant-execution` 回放成交、保证金和逐日结算。

先在 `comparison.csv` 对比同一信号在原成本与双倍成本下的表现，再到对应运行目录按日期核对 `signals.csv`、`fills.csv` 和 `ledger.csv`，定位换月或交易费用的影响。

### 股票统计套利

**一组配对的收益下降，原因是交易成本上升，还是两只股票的关系变了？**

- **检查成本**　在 [quant-stat-arb 的策略比较](https://github.com/PureSaber/quant-stat-arb/blob/main/docs/COMPARISON.md) 中运行 `compare`。从 `comparison.csv` 选出 `complete` 为真的记录，固定模型后比较不同成交时点和成本情景下的净收益与换手，再查 `daily.csv` 的逐日费用。
- **检查配对关系**　用[配对失效实验](https://github.com/PureSaber/quant-stat-arb/blob/main/docs/PAIR_RISK.md)读取行情和当时可见的 SEC 财报。`quant-factors` 计算个股特征，`quant-regime` 提供市场状态。对照 `model_scores.csv` 与 `differences.csv`，分别判断模型能否识别风险，以及按预警调整交易后净收益如何变化。

### 多策略组合配置

**A 股选股、商品趋势和美股配对共用一笔资金。若把配对策略换成现金，回撤会怎样变化？**

[quant-portfolio 的三策略研究](https://github.com/PureSaber/quant-portfolio/blob/main/docs/STRATEGY_REPLAY.md) 从量选、CTA 和统计套利的历史结果中整理各策略的周净收益，统一估值日期和计价货币。以资金等权为基线，分别比较风险平价、目标波动和把一条策略换成现金的结果。

先看 `comparison.csv` 的净收益和回撤，再查 `paths.csv` 的逐周持仓与费用。完整研究用 `attribution.csv` 单列金银和汇率贡献。只想比较配置方法时，可直接用仓内 `scripts/run_strategy_demo.py` 生成三条合成收益序列。

研究加密策略对组合的风险贡献时，另用 [CTA 跨资产组合](https://github.com/PureSaber/quant-cta/blob/main/findings/004-portfolio.md)。`sleeves.py` 读取 A 股、CTA 和[加密策略](https://github.com/PureSaber/quant-crypto-research/blob/main/findings/004.md)的净值，按相邻两周都有记录的周五计算收益。固定 A 股与 CTA 序列，比较净额对冲和四币动量两种配置。

### 模拟账户跟踪

**今天的市场状态怎样影响仓位？调仓后触发了哪些风险告警？**

从 `quant-pipeline` 的 [daily_paper.yaml](https://github.com/PureSaber/quant-pipeline/blob/main/configs/daily_paper.yaml) 查看各步。设置 `QUANT_WORKSPACE_ROOT` 为各仓共同父目录后，在编排仓根目录运行 `quant-pipe run --config configs/daily_paper.yaml --dry-run --json` 预览。正式执行会更新模拟账户。

| 步骤 | 输入与输出 |
|---|---|
| 判断市场状态 | `quant-regime` 写出 `state/regime.json`，其中 `position_scale` 给出仓位缩放比例 |
| 更新模拟账户 | `quant-paper-sim` 读取状态文件和样例信号，更新本仓 `state/holdings.csv` 和 `state/nav.csv` |
| 检查风险 | `quant-risk-monitor` 读取上述持仓和净值，把告警写入本仓 `state/alerts.json` |
| 刷新实验看板 | `quant-lab` 另按[扫描配置](https://github.com/PureSaber/quant-lab/blob/main/configs/default.yaml)读取研究输出目录，生成 `reports/dashboard.html` |

首日只有一条净值时，跨日风险状态为 `unavailable`。示例流程核验首日账户后可以继续生成报告。第二个日期的净值到达后，再查跨日风险指标。设置 `QUANT_STUDIO_RUNS_ROOT` 时，流程改从该目录下的 Studio 研究结果扫描标准 v2 清单。

## 仓库与入口

按任务选择仓库。表中列出常用命令名或文件路径，安装、参数与数据要求见各仓说明。

### 市场与策略研究

| 仓库 | 研究内容或职责 | 常用入口 |
|---|---|---|
| [a-share-multifactor](https://github.com/PureSaber/a-share-multifactor) | A 股量选、因子评价与账户回放 | `asm-fetch`、`asm-backtest` |
| [quant-hk-equity](https://github.com/PureSaber/quant-hk-equity) | 港股观察名单、整手交易、交收与留出期比较 | `quant-hk preflight`、`quant-hk run` |
| [quant-us-equity](https://github.com/PureSaber/quant-us-equity) | 美股与 ETF 选股、SEC 财报与公告事件 | `us-research demo` |
| [quant-fund](https://github.com/PureSaber/quant-fund) | 基金净值、场外申赎与基金组合模拟 | `quant-fund`、`streamlit run app.py` |
| [quant-timing](https://github.com/PureSaber/quant-timing) | 指数仓位与风格择时、滚动验证和归因 | `quant-timing compare` |
| [sklearn-stock-trend](https://github.com/PureSaber/sklearn-stock-trend) | 股票趋势预测与滚动验证 | `st-train`、`st-walkforward` |
| [quant-stat-arb](https://github.com/PureSaber/quant-stat-arb) | 股票配对、统计套利与交易成本比较 | `python -m quant_stat_arb compare` |
| [quant-cta](https://github.com/PureSaber/quant-cta) | 商品期货趋势、跨品种配置与风险贡献 | `study.py`、`risk_study.py`、`findings/` |
| [quant-futures-spread](https://github.com/PureSaber/quant-futures-spread) | 国内期货价差、海外期货与指数基差、宏观资产研究 | `qfs-certified-backtest`、`international/`、`macro/` |
| [quant-options](https://github.com/PureSaber/quant-options) | 期权定价、波动率曲面、组合回放与[可转债分析](https://github.com/PureSaber/quant-options/blob/main/docs/convertibles.md) | `quant-options portfolio`、`quant-options portfolio-replay` |
| [quant-swaps](https://github.com/PureSaber/quant-swaps) | 利率互换、曲线、抵押品与信用估值调整 | `quant-swaps-workbench` |
| [quant-crypto-research](https://github.com/PureSaber/quant-crypto-research) | 资金费、基差、换手成本、连续对冲、四币多空和季度交割 | `study.py`、`dynamic_carry.py`、`relative.py`、`findings/` |
| [quant-crypto-basis](https://github.com/PureSaber/quant-crypto-basis) | 现货与永续合约的双腿离线撮合、保证金和账本回放 | `qcb-run-fixture` |

### 共享研究与账户工具

| 仓库 | 研究内容或职责 | 常用入口 |
|---|---|---|
| [quant-data-kit](https://github.com/PureSaber/quant-data-kit) | 行情与财报接入、校验、快照和版本目录 | `qdk-research-intake`、`qdk-catalog list` |
| [quant-factors](https://github.com/PureSaber/quant-factors) | 共享因子计算、目录和筛选 | `quant-factors list --all --json` |
| [quant-regime](https://github.com/PureSaber/quant-regime) | 识别市场状态、构造历史状态序列与仓位系数 | `quant-regime detect`、`quant-regime history` |
| [quant-strategy-adapters](https://github.com/PureSaber/quant-strategy-adapters) | 多市场 CTA、SEC 年报事件、冻结预测及独立选股与组合回放 | `strategy-adapters portfolio-trend`、`strategy-adapters forecast-replay`、`research/README.md` |
| [quant-portfolio](https://github.com/PureSaber/quant-portfolio) | 多策略资金配置、权重优化与组合回放 | `quant-portfolio status`、`scripts/run_strategy_demo.py` |
| [quant-risk-monitor](https://github.com/PureSaber/quant-risk-monitor) | 目标组合与订单检查、风险预算和账户告警 | `quant-risk check`、`quant-risk check-layered` |
| [quant-execution](https://github.com/PureSaber/quant-execution) | 交易规则、模拟撮合、费用、结算与账本 | `DeterministicRunEngine.replay` |
| [quant-paper-sim](https://github.com/PureSaber/quant-paper-sim) | 按信号更新模拟账户并核对日志和持仓 | `quant-paper preflight`、`quant-paper verify` |

### 工作台、编排与研究复核

| 仓库 | 研究内容或职责 | 常用入口 |
|---|---|---|
| [quant-studio](https://github.com/PureSaber/quant-studio) | 选择数据集和研究模板，运行方案与查看账户 | `python -m quant_studio serve` |
| [quant-workspace](https://github.com/PureSaber/quant-workspace) | 解析项目路径，查询能力、环境与验收状态，管理不可变发布 | `quant-workspace show/path/capabilities/platform-status/lab-config` |
| [quant-pipeline](https://github.com/PureSaber/quant-pipeline) | 编排跨仓任务，管理研究队列与运行记录 | `quant-pipe run` |
| [quant-lab](https://github.com/PureSaber/quant-lab) | 登记实验、扫描研究目录和导出看板 | `quant-lab scan`、`quant-lab export html` |
| [quant-report-hub](https://github.com/PureSaber/quant-report-hub) | 绘制净值与价差图，复算账户损益与归因 | `quant-report`、`python -m quant_report_hub.portfolio_attribution` |
| [quant-agent](https://github.com/PureSaber/quant-agent) | 复盘 A 股量选和期货价差，汇总跨项目研究证据 | `quant-review run`、`quant-research-workflow federate` |
| [quant-research-notes](README.md) | 维护研究方法、实验记录与验收索引 | `experiment-log/`、`validation/` |
| [quant-infra-workspace](https://github.com/PureSaber/quant-infra-workspace) | 跨仓健康检查和维护记录 | `scripts/health-check.ps1` |

## 跨仓结果怎么查

同一项研究可以通过命令调用、共享库和文件三种方式衔接。以量选为例，箭头上标明传递的内容。

```text
quant-studio    ── 研究配置与运行命令 ──► a-share-multifactor
quant-data-kit  ── 行情与交易状态 ──────► a-share-multifactor
quant-factors   ── 量价因子 ────────────► a-share-multifactor
a-share-multifactor ── 委托 ──► quant-execution ── 成交回报 ──► 量选账户
量选运行目录 ─┬─ 标准结果 ──► quant-lab 校验与索引
              ├─ 通过校验的标准结果 ──► quant-report-hub 归因
              └─ 已完成的运行 ──► quant-agent 复盘
```

| 手头有什么 | 下一步 |
|---|---|
| 一次运行的 `standard/v2/` | 在 `quant-lab` 环境运行 `quant-lab validate --run-dir <运行目录>`，传入包含 `standard/v2/` 的那一级目录。`quant-report-hub` 的标准看板读取校验后的数据 |
| 港股、美股或基金的 v2 研究视图 | 在 `quant-lab` 查找对应子运行，回到专题仓核对成交、分红或申赎明细 |
| 择时或统计套利的原生报告 | 按运行类型查看专题仓的对照表和逐日结果。接入实验索引前，核对该次导出的 `standard/v1` 字段与[运行约定](run-contract.md) |
| 择时仓发布的 `position_scale.json` | 核对 `as_of` 和信号日期。模拟盘用 `regime.path` 指向这个文件，组合仓在对应策略条目中填入 `position_scale` 数值 |
| 一次已完成的量选运行 | 用 `quant-review run` 生成 `review_manifest.json` 和复盘笔记，在[实验记录](experiment-log/README.md)保留对照、结论和原始结果链接 |

## 当前开发范围与历史发行

[2026-12-25 开发清单快照](https://github.com/PureSaber/quant-workspace/blob/9968d1bed136f699d0e9778472ab702100ccf13f/configs/platform.workspace.yaml)共 29 仓。与 2026-10-12 的 26 仓相比，新增商品期货 CTA、加密资产研究和股票趋势预测。日常开发查[最新配置](https://github.com/PureSaber/quant-workspace/blob/main/configs/platform.workspace.yaml)和[能力清单](https://github.com/PureSaber/quant-workspace/blob/main/src/quant_workspace/capabilities.json)。

在 `quant-workspace` 根目录运行 `quant-workspace --config configs/platform.workspace.yaml capabilities --inventory`，核对本地源码、提交和证据文件。用 `platform-status` 核对运行环境、候选验收和发布指针。

环境与版本管理见[工作区维护](WORKSPACE_GUIDE.md)，更新仓库说明见[文档规范](DOCUMENTATION.md)。发行与市场数据验收按 [M8 的 14 仓发布记录](validation/m8/M8_STATUS.md)和 [M9 里程碑](https://github.com/PureSaber/quant-research-notes/milestone/1)查阅。

### 历史验收索引

- [2026-10-03 平台进展](validation/p0-p2-20261003/README.md)与[当期验收计划](validation/p0-p2-20261003/PLAN.md)
- [2026-10-11 四线交付](validation/four-lines-20261011/README.md)与[2026-10-12 八项研究完整性升级](validation/eight-upgrades-20261012/README.md)
- [技术债记录](TECH_DEBT.md) · [绘图合并计划](https://github.com/PureSaber/quant-report-hub/blob/main/docs/MERGE_PLAN.md) · [工作区维护日志](https://github.com/PureSaber/quant-infra-workspace/blob/main/docs/OPTIMIZATION_LOG.md)

### 历史项目

[currency-converter](https://github.com/PureSaber/currency-converter) 是汇率换算练习。[research-workspace](https://github.com/PureSaber/research-workspace/blob/main/docs/ARCHITECTURE.md) 记录早期跨品种套利数据流和 `scripts/run_backtest.py` 入口。[spread-backtest-viz](https://github.com/PureSaber/spread-backtest-viz) 已归档，价差绘图由 `quant-report-hub` 维护。
