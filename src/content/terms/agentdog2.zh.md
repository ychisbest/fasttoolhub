---
slug: "agentdog2"
term: "AgentDoG2"
date: "2026-12-23T12:32+08:00"
source: "x"
score: 0.92
url: "https://x.com/sageai_official/status/2135568196501729515"
locale: "zh"
excerpt: "上海人工智能实验室（Shanghai AI Laboratory）开源的长程 AI 智能体安全框架 AgentDoG2，支持在复杂工作流中于危险操作执行前实时拦截，ATBench 安全决策提速最高达 184.9 倍，三大执行前安全基准平均准确率达 94.7%。"
intro: "**AgentDoG2** 是由**上海人工智能实验室（Shanghai AI Laboratory）**开源的新一代**长程 AI 智能体（Long-Horizon AI Agents）安全防护框架**，专注于在复杂多步工作流中提前识别风险并在不安全动作落地前实施干预。\n\n据官方发布说明，AgentDoG 系列在 Hugging Face 上累计下载量已超过 7 万次，并已在企业级部署中服务数千万用户。AgentDoG2 在前代 AgentDoG 1.5 的基础上实现了大幅提速与精度提升，同时引入面向新兴智能体风险的评测基准。"
explain: "## 核心特点\n\n- **执行前风险拦截（Pre-Execution Safety）**：持续监测长周期、多步骤智能体执行链路，在危险调用或越权操作实际执行前做出安全判定并阻断。\n- **显著提速与高准确率**：在 ATBench 基准上的安全决策速度较 AgentDoG 1.5 提升最高达 **184.9 倍**，并在三项执行前安全基准上取得 **94.7%** 的平均准确率。\n- **新增风险基准与安全自进化探索**：同步推出两项针对新兴 Agent 风险的评测基准，并纳入安全递归自我改进（Safe Recursive Self-Improvement）的早期研究进展。"
usage: "## 适合谁\n\n构建企业级自主 AI Agent、工具调用编排平台的安全工程师、对齐研究者，以及需要为生产环境智能体增加实时护栏（Guardrails）的研发团队。\n\n## 如何开始\n\n1. 查看官方发布公告与论文、代码及 Hugging Face 模型入口：[x.com/sageai_official/status/2135568196501729515](https://x.com/sageai_official/status/2135568196501729515)。\n2. 在智能体工具调用与多步规划节点前接入 AgentDoG2 安全判定模块，并结合 ATBench 等基准验证误报与拦截延迟。"
---
