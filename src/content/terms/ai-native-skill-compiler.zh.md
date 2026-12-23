---
slug: "ai-native-skill-compiler"
term: "AI-Native Skill Compiler"
date: "2026-12-23T12:32+08:00"
source: "x"
score: 0.83
url: "https://x.com/Niwatori_2233/status/2135561446906015920"
locale: "zh"
excerpt: "中国电信 TeleAgent 团队开源的 Go 命令行工具 AI-Native Skill Compiler（ASC），可将冗长的自然语言 SKILL.md 编译为高密度、省 Token 的 AI 原生伪代码技能文件。"
intro: "**AI-Native Skill Compiler（简称 ASC）** 是由**中国电信 TeleAgent 团队**开源的一款免费 **Go 语言命令行编译器（CLI）**，专门用于解决 AI Agent 生态中长篇 `SKILL.md` 文件带来的上下文膨胀痛点。\n\n随着各类编码与通用 Agent 大量引入 Markdown 形式的 Skill 说明，冗长的自然语言不仅每轮对话都在持续消耗 Token，还容易淹没关键约束规则。ASC 将自然语言 `SKILL.md` 编译为结构紧凑的“AI 原生伪代码（AI-Native Pseudocode）”技能，大幅提升规则遵循度与 Token 效率。"
explain: "## 核心特点\n\n- **自然语言到 AI 伪代码编译**：把冗长散文式的 `SKILL.md` 提炼为逻辑清晰、无歧义的紧凑伪代码指令，减少每轮上下文开销。\n- **凸显关键规则**：消除冗余修饰语，降低大模型在长提示词中遗漏核心约束条件与边界条件的概率。\n- **轻量 Go CLI 工具**：单二进制跨平台运行，易于集成进现有 Agent 技能仓库构建与发布流程。"
usage: "## 适合谁\n\n维护大量 `SKILL.md` 技能库的 AI Agent 开发者、Claude Code / 通用 Agent 提示词工程师，以及关注上下文成本优化的团队。\n\n## 如何开始\n\n1. 查看 X 介绍串文了解设计思路与编译前后对比：[x.com/Niwatori_2233/status/2135561446906015920](https://x.com/Niwatori_2233/status/2135561446906015920)。\n2. 在本地将现有长篇 `SKILL.md` 经由 ASC 编译为伪代码版本，并在实际 Agent 任务中对比 Token 消耗与规则执行准确率。"
---
