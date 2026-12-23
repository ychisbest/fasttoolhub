---
slug: "neutrino-2"
term: "Neutrino-2"
date: "2026-12-24T00:32+08:00"
source: "hf"
score: 0.84
url: "https://huggingface.co/FermionResearch/Neutrino-2"
locale: "zh"
excerpt: "Neutrino-2 是 Fermion Research 发布的 264 亿参数循环架构推理模型，压缩到 4.80 GB，模型卡称在九项基准上保留官方版本 98.8% 的准确率。"
intro: "**Neutrino-2** 是 Fermion Research 在 Hugging Face 发布的推理模型，仓库创建于北京时间 2026 年 12 月 23 日 21:48，同时上传了配套的投机解码草稿模型 Neutrino-2-Draft。\n\n模型卡写道：「Neutrino-2 is a 26.4-billion-parameter reasoning model with a looped architecture, compressed 10.87× by Fermion Research to 4.80 GB. It keeps 98.8% of the official release's accuracy across nine benchmarks (86.97% vs 88.01%).」"
explain: "## 它是什么\n\nNeutrino-2 是一个采用循环（looped）架构的推理模型，重点是把大模型压缩到可以在本地和小显存设备上运行。\n\n## 模型卡数据\n\n- 参数量：264 亿\n- 体积：4.80 GB，比 52.14 GB 的 16 位权重小 10.87 倍，比官方 19.53 GB 版本小 4.07 倍\n- 无风扇 16 GB MacBook Air（M5）：超过 100 tok/s，搭配 131 MB 投机解码头可持续 102.1 tok/s，仅用 CPU 为 17.3 tok/s\n- 单张 NVIDIA H100 在 batch 128 时为 1,640 tok/s\n- 使用 Fermion-KV 时，在 16 GB MacBook Air 上以 6.3 GB 内存支持 131,072 token 上下文\n- 九项基准平均 86.97%，官方版本 88.01%，保留 98.8%\n- 许可证：Fermion Community License 1.1\n- 标签包含 reasoning、looped、apple-silicon、edge-ai、local-agents"
usage: "## 适合谁\n\n想在 Mac 或本地设备上运行推理模型的开发者，以及关注极低比特压缩的人。\n\n## 如何开始\n\n1. 打开模型页 [FermionResearch/Neutrino-2](https://huggingface.co/FermionResearch/Neutrino-2)。\n2. 按模型卡执行 `pip install -U fermion-research`。\n3. 运行 `fermion chat neutrino-2` 开始对话；首次运行会下载权重并校验 SHA-256。\n4. 需要编程智能体时，可以在其上使用开源的 Fermion Collider。使用前请阅读 Fermion Community License 1.1。"
---
