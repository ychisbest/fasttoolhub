---
slug: "human-venus"
term: "Human-Venus"
date: "2026-12-24T20:32+08:00"
source: "hf"
score: 0.86
url: "https://huggingface.co/AntResearch/Human-Venus"
locale: "zh"
excerpt: "Human-Venus 是蚂蚁集团发布的 27B 视觉语言模型，基于 Qwen3.5-27B，采用“身份感知的人类理解”框架，在单图、多图和视频输入中把同一个人的持续身份与其瞬时状态、时序行为、交互和意图联系起来。"
intro: "**Human-Venus** 是蚂蚁集团（Ant Group）发布的视觉语言模型，模型页为 [AntResearch/Human-Venus](https://huggingface.co/AntResearch/Human-Venus)，副标题是 “A Vision-Language Model for Human-Centric Image and Video Understanding”（面向以人为中心的图像与视频理解的视觉语言模型）。模型卡写道：“**Human-Venus** is a 27B vision-language model built on Qwen3.5-27B under the **Identity-Aware Human Understanding** framework.”（Human-Venus 是一个基于 Qwen3.5-27B 的 27B 视觉语言模型，采用“身份感知的人类理解”框架。）\n\n代码、Individua 基准和 12 个基准的评测套件托管在 GitHub 仓库 [ant-research/Human-Venus](https://github.com/ant-research/Human-Venus)，论文为 [arXiv:2612.32047](https://arxiv.org/abs/2612.32047)。此前收录的 Agent-Venus 是另一个模型，与 Human-Venus 不同。"
explain: "## 五个维度\n\nGitHub README 说明，Human-Venus 以“个体”为分析单位，把一个人在多次观察中持续的身份，与其瞬时状态、时序行为、人与物/人际交互以及情境中的意图联系起来，覆盖单图、多图和视频输入。框架包含五个相互关联的维度：\n\n- **持续身份绑定（PIB）**：跨视角、跨帧、跨镜头跟踪并重新识别同一个人。\n- **瞬时状态感知（ISP）**：捕捉某一时刻的外观、姿态、目光、表情和空间位置等细节。\n- **时序行为建模（TBM）**：跟随动作阶段、先后顺序和时间边界。\n- **人类交互建模（HIM）**：区分发起者与接受者角色，以及有方向的人与人、人与物交互。\n- **意图与情境推理（ICR）**：从周围的社会和物理情境推断目标、条件和后果。\n\n## 架构与训练\n\nREADME 称，团队把来自不同来源的标注连接成针对具体个人的证据链（超过 62 万条不同细节层级的训练样本），在 Qwen3.5-27B 上做多任务监督微调，并使用：\n\n- **合并的共享低秩适配**：在五个维度上学到统一的以人为中心的表示。\n- **多模态条件的稀疏专家路由**：覆盖第 10–63 层共 54 个路由前馈层，每层 4 个 rank-8 专家，按 token 动态选择 Top-2。\n\n## 评测结果\n\n模型卡称，Human-Venus 在 **Individua** 上总体排名第一，在 8 个公开的以人为中心基准中的 7 个上排名第一，并在 3 个通用视频基准上超过其 Qwen3.5-27B 基座。BF16 版本在 12 个基准上的宏平均为 **71.37**（共 80,591 道题）。\n\n| 版本 | 精度 | 大小 | 12 基准平均 |\n|---|---|---:|---:|\n| Human-Venus | BF16 | 约 51.4 GiB | 71.37 |\n| Human-Venus-FP8 | FineGrainedFP8 | 约 28.7 GiB | 71.35 |\n\nIndividua 基准包含 5,000 道题，五个维度各 1,000 道，共 18 个子任务。由于上游数据集许可，仓库只分发标注、来源映射、重建配方和评测脚本，不分发原始图像或视频。\n\n## 许可\n\n代码、模型权重和 Individua 原创标注采用 Apache License 2.0。"
usage: "## 适合谁\n\n研究以人为中心的图像与视频理解、人物重识别、行为与意图分析的研究者和开发者。\n\n## 如何开始\n\n1. 克隆仓库并安装依赖：`git clone https://github.com/ant-research/Human-Venus.git`，然后 `pip install -r requirements.txt`（需要 Python 3.10+ 和支持 Qwen3.5 的 transformers）。\n2. 下载权重：`huggingface-cli download AntResearch/Human-Venus --local-dir ./checkpoints/Human-Venus`，或使用 ModelScope。\n3. 用命令行推理：单图用 `--image`，多图可传入多张图片，视频用 `--video`（README 示例为 2 FPS、最多 32 帧）；FP8 版本加 `--dtype auto`。\n4. 在 Python 中加载时，因为权重仓库包含自定义建模文件，需要传入 `trust_remote_code=True`。\n5. 复现评测可参考仓库中的 `Individua/` 和 `evaluation/` 目录。"
---
