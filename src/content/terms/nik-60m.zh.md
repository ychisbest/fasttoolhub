---
slug: "nik-60m"
term: "Nik-60M"
date: "2026-12-24T20:32+08:00"
source: "gh"
score: 0.78
url: "https://github.com/Nicholas023/Nik-60M"
locale: "zh"
excerpt: "Nik-60M 是一个约 6000 万参数（59.49M）的稠密中文聊天基座模型，用 1.2B token 完成主预训练，并扩展到 4096 上下文，提供 Embedding 检索、决策分类和对话 SFT 三个分支权重，作为研究预览发布。"
intro: "**Nik-60M** 是一个小型中文语言模型，GitHub 仓库为 [Nicholas023/Nik-60M](https://github.com/Nicholas023/Nik-60M)，权重同时发布在 Hugging Face 的 [NicholasKin/Nik-60M](https://huggingface.co/NicholasKin/Nik-60M)。仓库简介是 “Nik-60M: 59.49M Chinese chat foundation model (24K BPE, 1.2B tokens, 4096 context, embedding/decision/chat SFT branches)”。\n\nREADME 开头写道：“60M 级稠密中文聊天基座（2026-12-24 全流程完成）。d=512 / 15L / 8Q·4KV GQA / FFN1536 / SwiGLU / RMSNorm / RoPE / tied embedding / 24K BPE，参数量 59.49M。”README 称主预训练、1024→4096 长上下文扩展、基座评测以及 Embedding、决策、对话 SFT 三个分支都已完成。"
explain: "## 训练流程\n\n- **主预训练**：1.2B token，上下文 1024；最终基座（step 24415）的 1024 验证损失为 3.48803，困惑度 32.721。\n- **长上下文扩展**：从主训练最终检查点出发继续预训练，RoPE θ 从 10,000 调整到 100,000，序列长度 4096；扩展后 4096 验证损失为 2.82422，困惑度 16.848。\n- **三个分支**：Embedding 记忆检索分支（基座 mean-pooling + InfoNCE）、决策多任务分类分支（9 个线性头，如语气、题材、视角等）、对话 SFT 分支（ChatML 格式）。\n\n## 对话版本\n\nREADME 列出对话 SFT v1（角色扮演风格数据）、通用对话 v2 和 v2.1。v2.1 被标为当前推荐版本，README 称它修复了“你好！简单介绍一下你自己”等自我介绍问法，3 个随机种子下都能稳定答对，但“生日祝福”仍有 2/3 的种子出现拒绝；v2 阶段的说明也提到知识问答仍不可靠。\n\n## 权重与说明\n\n权重以 GitHub Release v1.0.0（pre-release，研究预览）发布，包括基座、4k 上下文、多个对话版本、Embedding 和决策分支，以及 24K SentencePiece 分词器。基座模型只做续写，没有指令微调；对话模型使用 `src/chat.py` 推理。"
usage: "## 适合谁\n\n研究小模型训练全流程、中文基座模型和端侧实验的开发者与学习者。\n\n## 如何使用\n\n1. 从 [GitHub Release v1.0.0](https://github.com/Nicholas023/Nik-60M/releases/tag/v1.0.0) 或 Hugging Face 下载所需权重，并用 `SHA256SUMS.txt` 校验。\n2. 基座续写：`src/infer.py --ckpt <权重> --prompt \"...\"`，可用 `--device cpu` 在 CPU 上运行。\n3. 对话：`src/chat.py --ckpt branches/chat_v2_1/chat_model.pt --max-context 4096 --prompt \"你好\"`，或加 `--interactive` 进行多轮对话。\n4. 结果细节见仓库中的 `REPORT.md`。"
---
