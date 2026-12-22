---
slug: "worldmirror-3"
term: "WorldMirror 3"
date: "2026-12-22T08:32+08:00"
source: "hf"
score: 0.88
url: "https://huggingface.co/papers/2612.30758"
locale: "zh"
excerpt: "Hugging Face Daily Papers 热门论文 WorldMirror 3（arXiv:2612.30758，21 赞）：通过几何感知稀疏注意力机制，将前馈 3D 重建从中小场景平滑扩展到数千视角的大规模场景。"
intro: "**WorldMirror 3**（论文 *WorldMirror 3: Scalable Feed-Forward 3D Reconstruction with Geometry-Aware Sparse Attention*，`arXiv:2612.30758`）是今日 Hugging Face Daily Papers 热门论文（21 upvotes）。\n\n它针对 VGGT 等前馈 3D 重建模型在大场景中因全局注意力（global attention）带来二次方复杂度激增的痛点，提出**几何感知稀疏注意力**，让单一前馈模型在从少量视角到数千视角的大规模场景下都能保持高精度与高效率。"
explain: "## 解决什么问题\n\n现有前馈式 3D 重建模型在中小规模场景表现出色，但一旦输入视角增加到数百甚至上千张，全局注意力的显存和计算开销呈平方级爆炸，导致精度和速度双双崩塌。\n\n## 核心价值\n\n- **几何感知稀疏注意力**：依据三维空间几何关系动态筛选交互视角，显著降低无效计算。\n- **全尺度泛化**：一套模型同时兼顾小场景精细重建与千视角大场景可扩展性。"
usage: "## 适合谁\n\n3D 计算机视觉研究者、空间计算/数字孪生开发者，以及自动驾驶与机器人建图团队。\n\n## 如何了解\n\n1. 查看 Hugging Face 论文页：[huggingface.co/papers/2612.30758](https://huggingface.co/papers/2612.30758)。\n2. 查阅 arXiv `2612.30758` 了解几何感知稀疏注意力结构及大场景重建评测结果。"
---
