---
slug: "smolswarm"
term: "SmolSwarm"
date: "2026-12-21T16:32+08:00"
source: "hf"
score: 0.87
url: "https://huggingface.co/HuggingFaceSwarms/SmolSwarm-9B"
locale: "zh"
excerpt: "Hugging Face 开源多智能体蜂群模型与套件 SmolSwarm（HuggingFaceSwarms/SmolSwarm-9B，基于 Qwen3.5-9B，Apache-2.0，286 likes），同步公开 smol-swarm、Legion、pi-swarm 代码仓及 FineSwarms-Math 数据集，面向轻量级多 Agent 协作推理。"
intro: "**SmolSwarm** 是 **Hugging Face** 推出的开源**轻量级多智能体蜂群（Multi-Agent Swarm）模型与工具生态**，核心模型为基于 `Qwen3.5-9B` 微调的 `HuggingFaceSwarms/SmolSwarm-9B`（Apache-2.0 协议）。\n\n项目不仅开源了专门针对蜂群协作对话与数学推理训练的 9B 权重，还同步发布了 `smol-swarm`、`Legion`、`pi-swarm` 三个配套代码仓及 `FineSwarms-Math` 训练数据集，旨在让小参数开源模型也能通过多 Agent 分工协同完成复杂问题求解。"
explain: "## 解决什么问题\n\n单靠超大闭源模型硬算成本高昂，而普通小模型在直接编排多 Agent 协作时常出现角色混乱、通信冗余和收敛困难。SmolSwarm 通过在多智能体协作轨迹上专门训练 9B 小模型，让轻量蜂群成为可复现的开源范式。\n\n## 核心特性\n\n- **专精多 Agent 协作的 9B 权重**：基于 `Qwen3.5-9B` 与 `FineSwarms-Math` 数据集进行 SFT 训练，原生擅长多角色拆解与协作推理。\n- **全套开源工具链**：配套发布 `huggingface/smol-swarm`、`huggingface/legion` 与 `huggingface/pi-swarm`，覆盖编排、并行调度与轻量运行。\n- **低门槛复现**：9B 规模可在单张中高端消费级 GPU 上本地部署多个实例进行蜂群实验。"
usage: "## 适合谁\n\n研究多智能体协作（Agent Swarms）、小模型集体推理以及希望自托管低成本多 Agent 系统的开发者与研究者。\n\n## 如何上手\n\n1. 查看模型与技术博客：[HuggingFaceSwarms/SmolSwarm-9B](https://huggingface.co/HuggingFaceSwarms/SmolSwarm-9B) 与 [huggingface.co/blog/smolswarm](https://huggingface.co/blog/smolswarm)。\n2. 克隆配套代码仓 [huggingface/smol-swarm](https://github.com/huggingface/smol-swarm) 或 `Legion` / `pi-swarm` 运行多 Agent 协作示例。\n3. 结合 `FineSwarms-Math` 数据集格式，针对自有业务任务微调专属轻量蜂群模型。"
---
