# 工作区维护说明

当前开发范围和历史发行边界见[仓库地图](repos.md)，维护文档见[统一规范](DOCUMENTATION.md)。下文保留 2026-10-11 的环境与历史验收记录。

当前网页研究台使用 Quant Studio 的独立应用环境：数据集选择、配置保存、原生预检/运行、实验笔记及备份。统一操作说明以 [DAILY_WORKFLOW.md](https://github.com/PureSaber/quant-studio/blob/main/DAILY_WORKFLOW.md) 为准，部署以 [DEPLOYMENT.md](https://github.com/PureSaber/quant-studio/blob/main/DEPLOYMENT.md) 为准；本页只维护跨仓环境与历史保留规则，避免重复参数说明失同步。本机已部署 Tailscale 私有组网，实际客户端访问范围及待办见 [本阶段验收](validation/workbench-20261010.md)；普通上网 VPN 不代表异地可达。

## 三类目录

|目录用途|版本依据|更新方式|
|---|---|---|
|日常源码检出|仓库默认分支或正在审查的PR|确认工作树干净、没有独有未推送提交后，fetch并仅快进默认分支|
|研究集成环境|`quant-workspace/profiles/research-workbench/stack.json`中的精确提交|使用该配置的bootstrap与verify；依赖更新通过新的集成PR验收|
|冻结历史研究和前向账户|登记时的代码身份、依赖锁、输入与账户定义哈希|保持原样；变更必须另建有明确起点和证据的研究版本，不能直接pull覆盖|

工作树clean只说明没有未提交改动，不代表本地HEAD等于远端默认分支，也不代表已安装环境匹配当前源码。
仓库版本号、源码提交和研究登记是不同的身份，不能互相替代。

当前低频维护另使用各应用独立环境，通过本地Studio设置连接已有输入；保留当时 24 仓各自的历史发行锁。保存并重启后的配置与原生预检、A股缓存目录选择及暂缓项目见[本机收尾](validation/p0-p2-20261003/LOCAL_CLOSEOUT.md)。真实数据资料、大规模采集及宿主问题暂缓，ETF自动化保持`PAUSED`；日常源码与冻结账户仍分别维护。

## 日常源码同步

先检查`git status --short --branch`、`git branch -vv`及运行中的研究任务，再执行`git fetch origin --prune`。
只有目标默认分支没有独有本地提交且没有其他任务使用时，才切回默认分支并执行`git merge --ff-only origin/<default-branch>`。
`quant-agent`当前默认分支仍为`master`，其余按实际仓库元数据判断，不批量猜测。

有未提交工作、分叉历史或冻结代码身份时应停止同步并保留证据；不要用reset、强推或批量删除来制造“干净”。
合并了功能PR的历史研究目录也可能仍需保留原提交。日常源码副本与冻结目录可以同时存在。

## 依赖更新验收

- 将`pyproject.toml`、约束输入及其生成的锁文件作为同一个变更审查。Dependabot修改声明不会自动保证自定义`.lock`文件已重建。
- 使用仓库记录的生成器和最低支持Python版本重建锁，保留无关依赖的现有版本偏好；禁止手改传递依赖来绕过解析失败。
- 从锁安装后，再以`--no-deps --no-build-isolation`安装当前项目并检查依赖兼容性，最后运行仓库的完整测试、覆盖率与CI矩阵。
- Pipeline的研究约束还必须与`requirements-research.lock`一致，否则CI可能在旧版依赖上通过；基础锁和研究锁分别说明适用范围。
- 单仓CI通过不等于跨仓集成通过。Workspace需要Windows/Linux上的独立折和连续账户检查；Studio需要上游模板集成检查。
- 取消的检查不算通过，基于旧主线通过的PR也需要满足当前分支保护要求后才能合并。

## 保留研究边界

M8状态保持`M8_SOFTWARE_RELEASE_COMPLETE / MARKET_DATA_GA_BLOCKED`。
独立归档与恢复、Crypto八流连续30日、国内授权L2认证仍分别由Issue[#11](https://github.com/PureSaber/quant-research-notes/issues/11)、[#12](https://github.com/PureSaber/quant-research-notes/issues/12)、[#13](https://github.com/PureSaber/quant-research-notes/issues/13)跟踪。
目录同步、依赖更新和CI成功均不能关闭这些真实市场门禁。

9月26日登记的四ETF前向账户在9月30日仍为零有效观察：重新采集的五条历史分红经济字段未变，但`captured_at`更新与冻结历史前缀契约冲突。
原账户和执行代码保留，来源及失败证据已保存于[不可变阻断记录](https://github.com/PureSaber/quant-research-notes/blob/16726b41e5dbdf11dbfb5af31e8c9c835eb65165/validation/risk-pit-20260926/evidence/forward/20260930T141242Z/README.md)。
2026-10-01已通过QDK#28修复完整行动版本的首次receipt与重复采集回执契约，并通过QDK#29及Workspace#19接入跨仓回归。真实来源修订仍阻断，旧时间戳与旧账户没有改写。
用户选择保留旧账户，验收后新建版本化账户。当前维护验收、r4登记回执及运行手册见[2026-10-01记录](validation/maintenance-20261001/README.md)；本目录9月26日材料及其中的active回执仅代表当时的冻结历史状态。

2026-09-26 的[四只 ETF 历史试验](validation/risk-pit-20260926/VALIDATION.md)仅使用市场统计代理。[滚动验证结果](validation/risk-pit-20260926/RESULTS.md)未显示策略优于买入持有。

研究个股风格和行业风险时，参见 quant-risk-monitor 的[因子风险模型](https://github.com/PureSaber/quant-risk-monitor/blob/main/docs/ADVANCED_FACTOR_RISK.md)，涵盖时点风格暴露、行业约束回归和独立留出期校准。

衍生品扩展使用单独的 [冻结安装配置](https://github.com/PureSaber/quant-workspace/tree/main/profiles/derivatives-research)。新增 quant-options 仓库；海外期货复用 quant-futures-spread 的独立子项目。该阶段日常源码共 24 仓，历史 M8 仍为 14 仓。部署与模型边界见 [本轮验收](validation/derivatives-20261011.md)。

免费来源扩展复用上述冻结安装配置；真实 Cboe、NSE、Deribit 输入与当前验收见 [免费源记录](validation/free-derivatives-20261011.md)。日常操作只维护 Studio 的 FREE_SOURCES.md，具体提交只维护 stack.json，避免多份文档各写一套默认参数。
