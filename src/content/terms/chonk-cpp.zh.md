---
slug: "chonk-cpp"
term: "chonk.cpp"
date: "2026-12-21T16:32+08:00"
source: "gh"
score: 0.86
url: "https://github.com/V3sr/chonk.cpp"
locale: "zh"
excerpt: "GitHub 飙升项目 V3sr/chonk.cpp（3 天 301 Stars）：面向 llama.cpp 的稀疏 MoE 大模型 CUDA 扩展，通过显存热点专家缓存、PCIe 传输与计算重叠以及 MTP-2 投机解码，让单张 24 GB RTX 3090 也能以 108–119 tokens/s 高速解码 95B 级的 NemoChonk-Nano-95B-A7B。"
intro: "**chonk.cpp**（`github.com/V3sr/chonk.cpp`）是一套面向 `llama.cpp` 的高性能 **CUDA 推理扩展**，专门用于解决超大稀疏混合专家（Sparse MoE）模型权重超出单卡显存时的推理瓶颈。\n\n根据项目实测数据，在 Linux 环境下的单张 **24 GB RTX 3090** 上，`chonk.cpp` 运行总参 95B 的 `NemoChonk-Nano-95B-A7B` 可在 4,096 token 长文本场景达到 **108.2 tokens/s**，短代码提示更可达 **119.3 tokens/s**。"
explain: "## 解决什么问题\n\n像 NemoChonk-Nano-95B-A7B 这类大总参、小激活的 MoE 模型虽然计算量不大，但完整权重远超消费级 24 GB 显卡显存；传统 CPU/GPU 混合卸载（offload）常因 PCIe 带宽阻塞导致生成速度断崖式下跌。\n\n## 核心特性\n\n- **VRAM 热点专家缓存**：动态将高频激活的 MoE 专家权重驻留在显存中，大幅降低跨总线搬运次数。\n- **PCIe 传输与计算重叠**：在 GPU 执行当前层计算的同时异步预取/填充后续专家权重，隐藏 PCIe 延迟。\n- **MTP-2 投机解码与状态回滚**：结合多 token 预测（`MTP-2`）和紧凑循环状态回滚，在单卡卸载场景下进一步成倍拉高吞吐。"
usage: "## 适合谁\n\n手握 RTX 3090 / 4090 等 24 GB 消费级显卡、想在本地流畅运行百亿至千亿级稀疏 MoE 开源模型的极客与本地 AI 基础设施工程师。\n\n## 如何上手\n\n1. 前往 [V3sr/chonk.cpp](https://github.com/V3sr/chonk.cpp) 查看硬件要求、CUDA 版本依赖与编译步骤。\n2. 搭配对应 GGUF 量化权重（如 `NemoChonk-Nano-95B-A7B`），在 Linux + NVIDIA GPU 环境中编译并运行基准测试。\n3. 根据主板 PCIe 通道带宽与系统内存容量微调显存专家缓存比例，榨干单卡推理速度。"
---
