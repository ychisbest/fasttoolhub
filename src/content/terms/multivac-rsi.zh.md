---
slug: "multivac-rsi"
term: "Multivac-RSI"
date: "2026-12-28T12:32+08:00"
source: "huggingface"
score: 0.76
url: "https://huggingface.co/papers/2612.39353"
locale: "zh"
excerpt: "我们提出 Multivac-RSI，一个面向通用递归自我改进的平台。"
intro: "**Multivac-RSI** 是上海人工智能实验室相关作者提出的通用递归自我改进平台，论文题为 “Multivac-RSI: Enabling General Recursive Self-Improvement with a Unified Loop and Gate”。它出现在 Hugging Face 每日论文（[huggingface.co/papers/2612.39353](https://huggingface.co/papers/2612.39353)），页面显示 2026 年 12 月 23 日发布、12 月 25 日提交，机构标注为 Shanghai AI Laboratory。\n\n摘要写道：“We present Multivac-RSI, a platform for general recursive self-improvement aimed at evolving arbitrary objects toward diverse objectives. Acting as a mediated bridge between improvement algorithms and experimental environments, the platform pairs a Unified Loop with a Unified Gate.”（我们提出 Multivac-RSI，一个面向通用递归自我改进的平台，目标是让任意对象朝着多样的目标演化。它作为改进算法与实验环境之间的中介桥梁，将统一循环与统一门控配对。）作者在讨论区说明，名称来自艾萨克·阿西莫夫 1956 年短篇《最后的问题》中的自我演化计算机。"
explain: "## 统一循环与统一门控\n\n摘要说明，统一循环支持灵活组合和动态改写演化算法；它的自相似递归嵌套进一步让智能体能够迭代改进自身的改进方法。统一门控则提供对异构设备和运行环境的受控访问，这一标准化边界用于保证在多样任务中安全执行并可靠评估。\n\n作者在讨论区写道，递归自我改进原则上是通用范式，但多数实现仍局限在单一流程中，例如只做文本大模型的权重后训练，或使用固定评分器的代码搜索。从修改智能体框架切换到训练权重，或进入虚拟桌面和 3D 模拟器，通常意味着重建整套系统。Multivac-RSI 通过这两个抽象，把“如何提出改进”与“在哪里执行改进”分开。\n\n## 验证范围\n\n摘要称，作者在多模态通道（文本、图像、视频和音频）以及异构设备（CPU、GPU、KVM 桌面、容器和 3D 模拟器）上验证了 Multivac-RSI。覆盖科学发现、计算机使用、具身操作和网络优化的实验，展示了演化算法的在线自我调整，以及对不同场景的衔接。作者还给出代码仓库 [github.com/biuboomc/Multivac-RSI](https://github.com/biuboomc/Multivac-RSI) 和项目页 [biuboomc.github.io/multivac-rsi-site](https://biuboomc.github.io/multivac-rsi-site)。"
usage: "## 适合谁\n\n研究递归自我改进、演化算法和智能体训练框架的研究者与工程师。\n\n## 如何了解\n\n1. 阅读 [Hugging Face 论文页](https://huggingface.co/papers/2612.39353) 或对应的 arXiv 论文。\n2. 查看 [GitHub 仓库](https://github.com/biuboomc/Multivac-RSI) 和 [项目页](https://biuboomc.github.io/multivac-rsi-site)。\n3. 关注统一循环如何组合演化算法，以及统一门控如何接入不同设备环境。"
---
