---
slug: "microsoft-freehand"
term: "Microsoft FreeHand"
date: "2026-12-22T16:32+08:00"
source: "x+gh"
score: 0.95
url: "https://github.com/microsoft/FreeHand"
locale: "zh"
excerpt: "微软开源极简 Bash-only Agent 框架 Microsoft FreeHand：将“苦涩的教训”应用于 Agent Harness，移除预设工作流，仅保留单一 Bash 工具、约 200 词提示词、模型自管理上下文以及上下文/成本/时间计量器。"
intro: "**Microsoft FreeHand**（`microsoft/FreeHand`）是微软开源的极简 **AI Agent Harness**，将“苦涩的教训（The Bitter Lesson）”直接贯彻到智能体编排层。\n\n项目认为预设工作流虽能帮助弱模型，却会束缚前沿大模型。FreeHand 因此仅保留**单一 Bash 工具、约 200 词提示词、由模型自行管理的上下文，以及上下文/成本/时间计量器**，其余决策全部交由模型自主完成。"
explain: "## 解决什么问题\n\n主流编码与通用 Agent 框架往往堆叠了数十个专用工具、刚性状态机与繁杂提示词。随着前沿模型自身规划与命令行能力大幅跃升，过度工程化的 Harness 反而限制了模型上限并增加维护负担。\n\n## 核心设计原则\n\n- **单工具极简主义**：只提供一个 Bash 工具，让模型自由调用系统 CLI、脚本与现有生态。\n- **约 200 词精简 Prompt**：大幅减少人工规则干扰，最大化发挥前沿模型的泛化推理。\n- **自管理上下文 + 资源仪表盘**：模型自主决定上下文取舍，同时通过透明的上下文、费用与耗时计量器保持可控性。"
usage: "## 适合谁\n\n正在构建或评测 Coding Agent、自动化运维 Agent 的 AI 工程师与研究者，尤其是希望对比“重型编排 vs 极简 Harness”效果的团队。\n\n## 如何开始\n\n1. 查看开源仓库：[github.com/microsoft/FreeHand](https://github.com/microsoft/FreeHand) 及项目主页 [microsoft.github.io/FreeHand](https://microsoft.github.io/FreeHand/)。\n2. 克隆仓库并接入前沿大模型 API，在隔离沙盒环境中运行基准测试。"
---
