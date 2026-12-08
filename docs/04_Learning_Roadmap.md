# StardewAgent 学习与开发同步路线

> V0.1 · 2026-12-08 · 初步讨论稿
> 配套：[产品功能](01_PRD.md) · [技术架构](02_Architecture.md) · [开发路线](03_Roadmap.md)

以正式开发路线为主，不另建复杂实验项目。结合源码阅读、最小验证和阶段交付学习 Agent 工程。可使用 Codex 辅助实现，但需理解核心执行机制及实际测试结果。

| 阶段 | 学习重点 |
| --- | --- |
| M0 | 星露谷环境、Mod/Wrapper 接口、Observation/Action/Reset、评测任务定义 |
| M1 | 工具契约、结构化状态、高层动作封装、状态验证 |
| M2 | Function Calling、ReAct、Agent Loop、Runtime、State |
| M3 | Agent Benchmark、可复现测试、Trace、成功条件与基线 |
| M4 | Tool Governance、前置条件、执行预算、失败恢复、幂等与副作用 |
| M5 | Planning、Replanning、Context Engineering、上下文压缩与按需读取 |
| M6 | Checkpoint/Resume、长期任务、Memory、Skills（按需） |
| M7 | 消融实验、性能统计、项目交付与技术复盘 |

每个阶段先理解业务问题及失败模式，再阅读相关资料与源码，完成最小实验后落实正式代码。记录关键设计选择、测试与失败原因，不要求为每个技术名词单独开发模块。

参考阅读：游戏环境交互与评测项目、成熟 Agent Runtime（如 Pi Agent）的执行循环和工具管理实现。具体源码阅读清单随开发阶段逐步确定。
