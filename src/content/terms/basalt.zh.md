---
slug: "basalt"
term: "Basalt"
date: "2026-12-21T20:32+08:00"
source: "hf"
score: 0.87
url: "https://github.com/jesdga95/basalt"
locale: "zh"
excerpt: "Hugging Face 热门趋势模型 jesdga/Mistral-5-Nano-Basalt 带火的本地推理引擎 Basalt（basaltllm.com）：专为 NVIDIA Blackwell GPU（sm_120）打造的本地 LLM 推理引擎，提供 OpenAI 与 Anthropic 兼容 API，单文件即可支持 95B-A7B MoE 文本/视觉/工具调用、MTP 草稿解码及 64 路并发。"
intro: "**Basalt**（官网 `basaltllm.com`，仓库 `jesdga95/basalt`）是一款专为 **NVIDIA Blackwell 架构 GPU（`sm_120`）** 深度优化的本地大语言模型推理引擎，近期因在 Hugging Face 趋势榜走红的 `jesdga/Mistral-5-Nano-Basalt` 权重包而备受关注。\n\n它原生提供 **OpenAI 与 Anthropic 双兼容 API**，并能将超大规模 MoE 模型打包为单一自包含文件在本地高速运行。"
explain: "## 解决什么问题\n\n新一代 NVIDIA Blackwell（RTX 50 系列等 `sm_120` 显卡）拥有全新的低精度算力特性，传统通用推理框架往往无法第一时间榨干其硬件性能，且部署多模态 MoE 模型配置繁琐。Basalt 针对 `sm_120` 做了垂直优化。\n\n## 核心特性\n\n- **Blackwell（sm_120）原生优化**：针对 Blackwell 架构设计的高性能本地推理内核（需 Basalt `0.9.0+`）。\n- **单文件自包含部署**：例如 `Mistral-5-Nano-Basalt`（95B 总参 / 7B 激活）仅需一个模型文件即可同时运行文本、图像理解、工具调用与原版 MTP（多 token 预测）草稿加速。\n- **高并发与双协议 API**：单机支持高达 **64 路并发请求**，直接兼容 OpenAI 和 Anthropic API 格式，无缝对接 Claude Code、Cursor 等客户端。"
usage: "## 适合谁\n\n拥有 NVIDIA Blackwell（`sm_120`）GPU、希望在本地以高并发低延迟运行前沿 MoE 与多模态大模型的开发者与极客。\n\n## 如何上手\n\n1. 访问官网 [basaltllm.com](https://basaltllm.com) 与 GitHub 仓库 [jesdga95/basalt](https://github.com/jesdga95/basalt) 安装 Basalt `0.9.0` 或更高版本。\n2. 在 Hugging Face 下载配套单文件模型，例如 [jesdga/Mistral-5-Nano-Basalt](https://huggingface.co/jesdga/Mistral-5-Nano-Basalt)。\n3. 启动本地服务后，将你的应用或编码代理的 Base URL 指向 Basalt 的 OpenAI / Anthropic 兼容端点即可使用。"
---
