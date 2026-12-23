---
slug: "perplexity-hydra-1-flash"
term: "Perplexity Hydra 1 Flash"
date: "2026-12-23T12:32+08:00"
source: "hf"
score: 0.9
url: "https://huggingface.co/perplexity-ai/hydra-1-flash"
locale: "zh"
excerpt: "Perplexity AI 在 Hugging Face 开源的 321B 参数 MoE 模型 Perplexity Hydra 1 Flash（MIT 协议），基于 GLM-5.3-Flash 通过大规模异步强化学习后训练，专为单智能体与多智能体深度研究打造。"
intro: "**Perplexity Hydra 1 Flash** 是 **Perplexity AI** 以 **MIT 协议**开源的大规模混合专家（MoE）推理与智能体模型，总参数量达 **321B**（每个 Token 仅激活 288 个专家中的 8 个）。\n\n该模型以 **GLM-5.3-Flash** 为基座，结合大规模异步强化学习（Asynchronous RL）进行后训练，专门针对深度研究（Deep Research）、单智能体与多智能体协同任务优化。"
explain: "## 核心特点\n\n- **稀疏高效 MoE 架构**：总参 321B、单 Token 激活 8/288 专家，并支持 FP8 推理部署，在保持超大知识容量的同时兼顾吞吐速度。\n- **大规模异步强化学习后训练**：面向长链路检索、证据综合与工具调用场景进行 RL 后训练，强化单 Agent 与 Multi-Agent 深度研究能力。\n- **宽松 MIT 开源协议**：允许企业与研究团队自由商用、微调与私有化部署。"
usage: "## 适合谁\n\n需要自建深度研究引擎（Deep Research）、多智能体检索问答系统以及高性能开源 MoE 推理服务的工程团队与研究者。\n\n## 如何开始\n\n1. 前往 Hugging Face 模型主页查看权重、FP8 量化配置与推理示例：[huggingface.co/perplexity-ai/hydra-1-flash](https://huggingface.co/perplexity-ai/hydra-1-flash)。\n2. 使用支持 GLM MoE 架构与 FP8 的主流推理引擎部署测试单/多智能体研究工作流。"
---
