---
slug: "wedex"
term: "WEDex"
date: "2026-12-28T12:32+08:00"
source: "huggingface"
score: 0.66
url: "https://huggingface.co/papers/2612.40532"
locale: "zh"
excerpt: "WEDex：前沿模型能否在真实世界中控制两只灵巧手？"
intro: "**WEDex** 是一个真实世界基准，用来检验前沿模型能否控制一台带两只五指手的双臂机器人。论文题为 “WEDex: Can Frontier Models Control Two Dexterous Hands in the Real World?”，出现在 Hugging Face 每日论文（[huggingface.co/papers/2612.40532](https://huggingface.co/papers/2612.40532)），页面显示 2026 年 12 月 24 日发布、12 月 25 日提交，机构标注为 WorldEngineAI。\n\n摘要写道：“We present WEDex, a real-world benchmark in which frontier models control a bimanual robot with two five-fingered hands.”（我们提出 WEDex，一个真实世界基准，其中前沿模型控制一台带两只五指手的双臂机器人。）"
explain: "## 评测设置\n\n每个模型使用相同的框架：每次决策时看到三张相机图像和一份文本状态报告，并用工具调用回答，这些调用用于定位点、移动手臂和调整手型。作者在 33 个任务、4,305 次试验中评估了七个模型，每个模型都使用其提供商的高推理设置，并由人工评审按步骤评分标准为每次试验打分。\n\n## 结果\n\n在完整框架下，表现最好的模型 GPT-6.3 Astra 在 45.2% 的试验中成功，最弱的模型为 4.8%。成功并不能在重复试验中保持：最好的模型至少成功过一次的任务有 22 个，但十次全部成功的只有 5 个。超过 40% 的完整框架试验没有完成任何评分步骤；走得更远的试验最常停在需要用已握住的物体作用于另一个物体的地方，例如把钥匙插入锁中。当模型宣布任务完成时，Claude Opus 5.5 在 33 个案例中有 14 个判断错误，Gemini 4 Neon 和 GPT-6.3 Astra 的错误比例分别为 3% 和 5%。\n\n在 19 个核心任务上，去掉深度感知并没有降低成功率；再去掉校准后，成功率下降 10.8 个百分点；去掉手部姿态库后，平均下降 6.8 个百分点，但最好的模型并非如此。"
usage: "## 适合谁\n\n研究机器人操作、灵巧手和多模态模型控制的研究者。\n\n## 如何了解\n\n1. 阅读 [Hugging Face 论文页](https://huggingface.co/papers/2612.40532)。\n2. 查看项目博客中的任务卡、试验视频和图表数据。\n3. 区分单次成功和重复试验中的稳定成功。"
---
