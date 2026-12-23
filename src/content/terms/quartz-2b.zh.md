---
slug: "quartz-2b"
term: "QUARTZ-2B"
date: "2026-12-24T04:32+08:00"
source: "hf"
score: 0.66
url: "https://huggingface.co/spacetime9/QUARTZ-2B"
locale: "zh"
excerpt: "QUARTZ-2B 是基于 Qwen3.5-2B 构建的约 2B 参数多模态模型，采用完全去除二次注意力层的 QUARTZ 架构，KV 状态内存保持恒定。"
intro: "**QUARTZ-2B** 是 Hugging Face 用户 spacetime9 发布的模型。模型卡介绍：QUARTZ-2B 是一个 100% 无注意力（24 层中 0 层二次注意力）、内存恒定（O(1) KV 状态）的多模态对话与推理语言模型，约 2B 参数，采用基于 Qwen3.5-2B 主干的 QUARTZ 后 Transformer 架构。\n\n模型卡称，在 7 项零样本评测（ARC-Easy、ARC-Challenge、WinoGrande-XL、HellaSwag、TruthfulQA-MC1、GSM8K 和 MMLU-Pro）上，QUARTZ-2B 的平均准确率为 43.3%，高于完整二次注意力的 Qwen3.5-2B 基线（42.3%）。"
explain: "## 架构\n\n- 共 24 层，其中 0 层为二次注意力层\n- 18 层 Linear DeltaNet（`Qwen3_5GatedDeltaNet`）\n- 6 层 QUARTZ（第 3、7、11、15、19、23 层），使用 `ChunkParallelPaletteV3` 全局记忆混合器（K = 8 个带符号记忆槽）\n- 使用 Hamilton 四元数像素池化压缩，全局扫描长度缩短为原来的 1/4\n- 局部精度窗口：因果滑动窗口（`W_LOC = 128`），并保留第 0 个 token 的注意力汇聚\n- 跨层路由：Folded ZigZag Braids\n- 精度为 float16，约 4.0 GB\n\n## 评测细节\n\n- 相比基线：ARC-Easy +3.0%，ARC-Challenge +5.0%，WinoGrande-XL +1.0%；HellaSwag、TruthfulQA-MC1 和 GSM8K 持平\n- MMLU-Pro 从 15.0% 降至 13.0%\n- 困惑度略有上升：保留散文集从 4.71 升至 4.91，WikiText-2 从 19.43 升至 21.42\n- 局部窗口消融：`W_LOC = 32` 时 GSM8K 为 8.0%，`W_LOC = 128` 时为 36.0%\n\n## 公开信息\n\n- 许可证：Apache-2.0\n- 任务类型：image-text-to-text\n- 作者：Shubham Barmase"
usage: "## 适合谁\n\n研究线性注意力、无注意力架构和长上下文内存效率的研究者，以及希望在资源受限环境中尝试多模态小模型的开发者。\n\n## 如何开始\n\n1. 打开模型页面 [spacetime9/QUARTZ-2B](https://huggingface.co/spacetime9/QUARTZ-2B)，阅读架构和评测说明。\n2. 查看模型页面的文件列表和使用说明，确认所需的运行库和加载方式。\n3. 模型卡没有给出示例代码，使用前请以模型页面上的说明为准。"
---
