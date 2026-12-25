# 研究记录维护指南

- 修改 README、仓库地图或研究记录前，参照[文档规范](DOCUMENTATION.md)和[实验记录模板](experiment-log/README.md)。只在本仓维护通用规范，各专题仓保留本地用法。
- 先看 [README](README.md) 最近的业务决定、研究门槛和历史验收日期。区分实际观察、离线示例、复算和未来待验证条件。
- 一项研究保留问题、数据截止日期、固定参数、基准、费用、版本、失败记录与可复查回执。新复核另建日期目录，在索引与原结论之间补链接，保持旧证据可追溯。
- 日常路径用相邻 quant-workspace 的 `configs/platform.workspace.yaml`。修改外部快照引用的文档时，核对下游路径与表头；单独保存 Markdown 不会让 Studio 自动生成研究项目。
- 若修改 M8 合约，使用 `contracts/m8/requirements.lock` 对应环境运行 `python contracts/m8/validate_contracts.py`，检查 `contracts/m8/golden/` 的固定样例与相应测试。普通文档修改先检查相对链接及引用的原始数字。
