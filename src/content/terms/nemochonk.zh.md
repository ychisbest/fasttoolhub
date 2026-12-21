---
slug: "nemochonk"
term: "NemoChonk"
date: "2026-12-21T12:32+08:00"
source: "hf+web"
score: 0.94
url: "https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview"
locale: "zh"
excerpt: "Mistral AI 在 Hugging Face 上发布 NemoChonk 家族预览权重，包含 NemoChonk-Nano-95B-A7B-Preview（总参 95.2B、激活 6.7B，单张 H100/H200 可部署）与 NemoChonk-Flash-422B-A24B-Preview（总参 422B、激活 24B），均支持 1M token 上下文与文本+图像多模态输入，登顶 HF 趋势榜前列（Nano 2030 likes、Flash 757 likes）。"
intro: "**NemoChonk** 是 **Mistral AI** 发布的 **Mistral 5 Nano / Flash Preview** 开源权重混合专家（MoE）模型家族，首批在 Hugging Face 公开了 `NemoChonk-Nano-95B-A7B-Preview` 与 `NemoChonk-Flash-422B-A24B-Preview` 两个规格。\n\n该系列主打在极低激活参数下提供前沿级推理与智能体能力：其中 Nano 版本总参数 95.2B、每次推理仅激活 6.7B 参数，可在单张 H100 或 H200 GPU 上直接部署；同时全系提供 **100 万 token 上下文窗口** 与文本+图像多模态输入能力。"
explain: "## 解决什么问题\n\n大模型在长文档处理与长时间 Agent 会话中往往面临显存占用与推理成本飙升的问题。NemoChonk 通过稀疏 MoE 架构把高吞吐、低单次激活成本与 1M 长上下文结合，让团队能在有限算力上自托管前沿级模型。\n\n## 核心特性\n\n- **双规格 MoE 家族**：`NemoChonk-Nano-95B-A7B-Preview`（95.2B 总参 / 6.7B 激活）适合单卡 H100/H200 高并发部署；`NemoChonk-Flash-422B-A24B-Preview`（422B 总参 / 24B 激活）面向更复杂推理与大规模任务。\n- **1M Token 超长上下文**：支持长代码库、长文档和持续多轮的 Agentic 工作流。\n- **原生多模态输入**：支持文本与图像混合输入、文本输出。\n- **社区量化生态迅速跟进**：Unsloth 等团队已同步提供 GGUF 量化版本，进一步降低本地与私有化部署门槛。"
usage: "## 适合谁\n\n需要高性价比自托管长上下文大模型、多模态理解或高并发 Agent 后端的工程团队与研究者。\n\n## 如何上手\n\n1. 前往 Hugging Face 查看官方模型卡：[NemoChonk-Nano-95B-A7B-Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) 与 [NemoChonk-Flash-422B-A24B-Preview](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview)。\n2. 在单张 H100/H200 上使用 vLLM 或 SGLang 部署 Nano 预览版，或在消费级/工作站环境测试社区 GGUF 量化版。\n3. 结合长上下文文档分析、图文理解或工具调用工作流进行基准评估。"
---
