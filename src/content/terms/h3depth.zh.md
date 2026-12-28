---
slug: "h3depth"
term: "H3Depth"
date: "2026-12-28T12:32+08:00"
source: "huggingface"
score: 0.72
url: "https://huggingface.co/Rowan3D/H3Depth"
locale: "zh"
excerpt: "H3Depth 是一个 LoRA 和小型深度头，把 MiniMax H3 视频模型变成视频深度模型。"
intro: "**H3Depth** 是一个把 MiniMax H3 视频模型变成视频深度估计模型的 LoRA 和小型深度头，发布在 Hugging Face（[Rowan3D/H3Depth](https://huggingface.co/Rowan3D/H3Depth)）。雷达记录显示，该模型创建于 2026 年 12 月 28 日。模型页写道：“H3Depth is a LoRA and a small depth head that turn the MiniMax H3 video model into a video depth model. It needs one sampling step, handles videos of any length, and runs on a 16 GB graphics card. It comes with a ComfyUI app that also makes 3D video.”\n\n页面标题式介绍为：“Steady, detailed depth for any video, made with MiniMax H3.”并给出代码地址 [github.com/Rowan3D/H3Depth](https://github.com/Rowan3D/H3Depth)。页面说明 H3Depth 免费。"
explain: "## 深度效果\n\n页面说明，左侧是视频，右侧是 H3Depth 生成的深度，近处亮、远处暗。对于人物、水、火花、烟雾和动画，头发、水滴和电线等细节会有自己的深度，而不是被抹平。任意长度的视频中，每一段都从上一段继续，因此深度保持一致。输出为 16 位、无损，整段视频使用同一个尺度。\n\n## 训练与 3D 视频\n\n页面称，模型只在合成视频上训练，这些视频的深度是精确的，所有来源列在 TRAINING_DATA.md 中。它还可以自动生成交叉眼或平行观看的 3D 视频，应用会为每个镜头选择 3D 强度和汇聚点。\n\n## ComfyUI 应用\n\n在 ComfyUI 应用中，可以放入视频或整个文件夹，选择需要的部分并按 Run。打开 3D 标签页中的 3D 视频后，应用会逐镜头设置：自动强度根据镜头远近选择 3D 强度，远景较弱、特写较强；自动汇聚找到每个镜头的主体，把它放在屏幕深度上。整个视频会先被测量，再生成 3D，因此数值会在剪辑点处改变，并在一个镜头内平滑变化。"
usage: "## 适合谁\n\n需要为视频生成深度图，或把普通视频转成 3D 视频的创作者和开发者，且有约 16 GB 显存的显卡。\n\n## 如何开始\n\n1. 打开 [Hugging Face 模型页](https://huggingface.co/Rowan3D/H3Depth) 和 [GitHub 代码](https://github.com/Rowan3D/H3Depth)。\n2. 在 ComfyUI 应用中放入视频或文件夹。\n3. 选择要处理的部分并运行，查看深度结果。\n4. 如需 3D 视频，在 3D 标签页中开启，并调整强度和汇聚。"
---
