---
title: "Agentic安全"
date: "2026-11-29 00:00:00"
description: "记录智能体安全、隐私边界、工具调用与策略护栏相关论文的阅读笔记。"
tags: ["论文阅读", "Agentic安全", "智能体安全", "隐私保护"]
---

围绕智能体访问数据、调用工具和执行任务时的安全边界，整理研究问题、方法与实验依据。

## 论文分类与阅读入口

按论文的主要贡献分类。点击分类名称进入论文目录；点击论文标题阅读原文，点击“笔记入口”进入对应阅读页面。

| 类型 | 主要贡献 | 通常需要证明什么 | 代表论文 |
| --- | --- | --- | --- |
| **[方法论文](/research/agentic-security/methods/)** | 提出新的算法、模型、训练策略或决策机制 | 在公平对照下比现有方法更有效，并通过消融说明哪些设计起了作用 | [LiSA: Lifelong Safety Adaptation via Conservative Policy Induction](https://arxiv.org/abs/2605.14454) · **预印本** · [笔记入口](/research/agentic-security/methods/lisa/) |
| **[实证论文](/research/agentic-security/empirical/)** | 通过系统实验发现、解释或量化一个现象 | 现象何时发生、为什么可能发生、在哪些条件下能复现，排除明显的替代解释 | 暂未收录，后续补充。 |
| **[系统论文](/research/agentic-security/systems/)** | 设计一个端到端系统，解决真实运行中的关键约束 | 系统能在目标环境运行，整体效果优于合理基线，并交代延迟、资源开销、失败和恢复等实际取舍 | 暂未收录，后续补充。 |
| **[数据集与基准论文](/research/agentic-security/benchmarks/)** | 提供新的数据资源，或建立一套可复用的评测任务、标注规范和指标 | 数据或评测填补了什么缺口，标注是否可靠，基准能否揭示旧评测看不到的问题 | [PriMobiBench: Characterizing Visual Privacy Leakage in VLM-Driven Mobile GUI Agents](https://arxiv.org/abs/2609.13873) · **预印本** · [笔记入口](/research/agentic-security/benchmarks/primobibench/) |
| **[理论论文](/research/agentic-security/theory/)** | 提出形式化模型、定理、界限或可证明的条件 | 结论在什么假设下成立，证明是否严格，能解释或指导什么 | 暂未收录，后续补充。 |
| **[综述论文](/research/agentic-security/surveys/)** | 整理和比较已有研究，建立分类、厘清争议或指出研究缺口 | 文献选择有依据，比较有统一维度，能帮助读者理解领域现状和边界 | 暂未收录，后续补充。 |
| **[复现与复核论文](/research/agentic-security/reproduction/)** | 独立复现已有结果，检验结论对数据、实现或实验设置是否敏感 | 复现条件可追溯，差异经过分析，并说明哪些原结论稳健、哪些依赖特定条件 | 暂未收录，后续补充。 |

## 当前阅读

### LiSA：通过保守策略归纳实现终身安全适应

LiSA 从稀疏、带噪的用户失效报告中归纳可复用策略，并通过局部规则与置信度门控适应安全和隐私边界。本文归入“方法论文”。

[阅读全文与中文译文](/research/agentic-security/methods/lisa/) · [论文原文](https://arxiv.org/abs/2605.14454)

笔记包含正文、公式、表格、三张配图、参考文献和附录 A–D。论文版本与作者主张以译文中的说明为准。

### PriMobiBench：移动 GUI 智能体的视觉隐私泄露

PriMobiBench 提供统一评测流程和 MobiLeak 数据集，研究截图中的直接隐私泄露、累积视觉证据带来的用户画像风险，以及任务相关性过滤的隐私与效用权衡。本文归入“数据集与基准论文”。

[阅读全文与中文译文](/research/agentic-security/benchmarks/primobibench/) · [论文原文](https://arxiv.org/abs/2609.13873)

笔记包含正文、图表、12 张原始配图、参考文献和附录 A–F。图 11–13 的提示词沿用译文中的中文文本形式，原文统计口径差异保留译者注。
