---
slug: "intellect-4"
term: "Intellect-4"
date: "2026-12-23T04:32+08:00"
source: "hf"
score: 0.94
url: "https://huggingface.co/papers/2612.35428"
locale: "zh"
excerpt: "Hugging Face Daily Papers 热门论文 Intellect-4（PrimeIntellect，22 upvotes）：基于 DeepSeek-V4-Flash-Base 后训练的 284B 参数开源 MoE 智能体模型，配套开源 prime-rl、verifiers 与 prime-agent 完整强化学习栈。"
intro: "**Intellect-4** 是 **PrimeIntellect** 发布的 284B 参数开源权重混合专家（MoE）大模型，专为长周期、多步骤的智能体（Agentic）任务设计。\n\n该模型基于 **DeepSeek-V4-Flash-Base** 进行后训练，将合成数据生成、监督微调（SFT）、异步强化学习（在 456 块 B200 GPU 上历时 9.5 天完成 1,130 步异步 RL）与评测统一在同一套开源技术栈中，并同步开放模型权重与核心框架 **prime-rl**、**verifiers** 及 **prime-agent**。"
explain: "## 核心技术亮点\n\n- **284B MoE 架构**：以 DeepSeek-V4-Flash-Base 为底座，兼顾大规模模型能力与推理效率。\n- **端到端协同设计**：把后训练数据、交互环境、Agent Harness（`prime-agent`）与异步 RL 基础设施（`prime-rl`、`verifiers`）联合优化，使模型在真实长程智能体工作流中直接受益。\n- **全栈开源**：不仅在 Hugging Face 公开模型权重，也开放训练与评测工具链，便于研究社区复现和二次微调。"
usage: "## 适合谁\n\n从事大模型后训练、异步强化学习（Async RL）与长程 AI Agent 系统研发的算法工程师与研究团队。\n\n## 如何开始\n\n1. 阅读论文与技术细节：[huggingface.co/papers/2612.35428](https://huggingface.co/papers/2612.35428)。\n2. 查看 PrimeIntellect 官方博客获取权重与 `prime-rl` / `prime-agent` 仓库链接：[primeintellect.ai/blog/intellect-4](https://www.primeintellect.ai/blog/intellect-4)。"
---
