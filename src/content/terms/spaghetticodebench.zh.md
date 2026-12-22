---
slug: "spaghetticodebench"
term: "SpaghettiCodeBench"
date: "2026-12-22T12:33+08:00"
source: "hf"
score: 0.89
url: "https://huggingface.co/papers/2612.25624"
locale: "zh"
excerpt: "Hugging Face 新论文推出 SpaghettiCodeBench：跨越 30 个任务族的两阶段编码 Agent 基准，将“从零建仓”与“后续独立维护”解耦，直接衡量 AI 生成代码的可维护性而不仅是单次测试通过率。"
intro: "**SpaghettiCodeBench** 是一项聚焦 AI 编程 Agent **长期代码可维护性**的评测基准（论文 *Solving Tasks or Building Spaghetti Repositories? SpaghettiCodeBench: Benchmarking Repository Maintainability Beyond Task Completion*）。\n\n它直指当前编码基准只看“单元测试是否通过”的盲区：许多 Agent 虽然能勉强跑通当前任务，却留下冗长、重复、耦合混乱的“意大利面代码”，让后续维护成本飙升。"
explain: "## 解决什么问题\n\n在真实软件工程中，Agent 生成的仓库往往是下一轮迭代的起点。如果只评估单次功能验收，就会鼓励模型写一次性补丁。SpaghettiCodeBench 采用**两阶段解耦评测**，横跨 **30 个任务族**：\n\n1. **第一阶段（构建）**：由构建者 Agent 从零搭建并完成初始仓库。\n2. **第二阶段（独立维护）**：交由独立维护者在第一阶段产出之上理解、修改与扩展功能。\n\n## 核心价值\n\n- **直接量化技术债**：用下游维护成功率与成本反映代码结构质量。\n- **避免“唯通过率论”**：区分真正懂架构设计的模型与只会堆砌补丁的模型。"
usage: "## 适合谁\n\n评估编码大模型与 AI IDE/Agent 工具的工程团队、基准测试研究者以及关注 AI 代码质量的架构师。\n\n## 如何了解\n\n1. 阅读 Hugging Face 论文页：[huggingface.co/papers/2612.25624](https://huggingface.co/papers/2612.25624)。\n2. 结合两阶段评测范式审视自身团队的 AI 编码评测与 Code Review 规范。"
---
