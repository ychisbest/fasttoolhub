---
slug: "r2-polgs"
term: "R2-PolGS"
date: "2026-12-24T20:32+08:00"
source: "gh"
score: 0.74
url: "https://github.com/r-h-chen/R2-PolGS"
locale: "zh"
excerpt: "R2-PolGS（R²-PolGS）是 AAAI 2027 论文的官方实现，基于 PolGS，利用多视角偏振图像对反射表面进行高保真重建，方法涉及粗糙度引导的光照建模和残差渐进式加密。"
intro: "**R2-PolGS** 是一个研究代码仓库，GitHub 地址为 [r-h-chen/R2-PolGS](https://github.com/r-h-chen/R2-PolGS)，论文为 [arXiv:2612.31838](https://arxiv.org/abs/2612.31838)。README 给出的完整标题是 “R²-PolGS: High-Fidelity Polarimetric Splatting via Roughness-Guided Illumination and Residual-Progressive Densification”（R²-PolGS：通过粗糙度引导的光照和残差渐进式加密实现高保真偏振泼溅），标注为 AAAI 2027，作者为 Ruihao Chen、Jiahao Luo、Zhou Liu、Xiaoli Liu 和 Zhangji Lu。\n\nREADME 说明：“Official implementation of R²-PolGS for reflective surface reconstruction from multi-view polarimetric images. Built upon PolGS.”（R²-PolGS 的官方实现，用于从多视角偏振图像重建反射表面。基于 PolGS 构建。）"
explain: "## 数据\n\nREADME 称数据格式与 PolGS 相同，在来自 PolGS 和 NeRSP 的 RMVP3D、SMVP3D 子集以及 PANDORA 数据集上验证：\n\n- **SMVP3D**：每个场景 36 个视角（12 × 3）。\n- **RMVP3D**：`shisa` 31 个视角，`frog` 34 个视角。\n- **PANDORA**：每个场景全部 35 个视角。\n\n每个场景目录包含 RGB 图像、Stokes 分量（S0、S1、S2）、物体掩码和相机参数 `cameras.npz`，训练和测试使用全部视角。\n\n## 环境\n\n作者在 Ubuntu 20.04、CUDA 11.8、Python 3.7.13 和 NVIDIA RTX 4090（24 GB）上测试。需要安装带 CUDA 的 PyTorch 1.12.1、`requirements.txt` 中的依赖、三个自定义子模块（diff-gaussian-rasterization、simple-knn、cubemapencoder）以及 PyTorch3D。\n\n## 致谢\n\nREADME 感谢了 PolGS、ResGS（Residual Densification of 3D Gaussian for Efficient Detail Recovery）、2D Gaussian Surfels 以及 3D Gaussian Splatting with Deferred Reflection 等工作的作者。"
usage: "## 适合谁\n\n研究三维重建、高斯泼溅和偏振成像的研究者与学生。\n\n## 如何开始\n\n1. 克隆仓库：`git clone https://github.com/r-h-chen/R2-PolGS.git`。\n2. 创建环境：`conda create -n r2-polgs python=3.7.13 -y` 并激活。\n3. 安装 PyTorch 1.12.1（CUDA）、其余依赖和自定义子模块，再按官方指南安装 PyTorch3D。\n4. 按 README 的目录结构准备数据，修改 `train.bash` 中的数据路径，然后运行 `bash train.bash`。"
---
