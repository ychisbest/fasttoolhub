---
slug: "jiangnan-laojia"
term: "江南老家"
date: "2026-12-24T20:32+08:00"
source: "gh"
score: 0.72
url: "https://github.com/garycaogan/gary-hometown-3d"
locale: "zh"
excerpt: "《江南老家》是一段 46 秒一镜到底的浙江乡下老屋小院短片，看起来像手机随手拍，实际每一帧都由 Blender 渲染；场景、镜头和声音都是 Claude Opus 5.6 编写的代码，仓库公开了完整工程和云渲染指引。"
intro: "**《江南老家》** 是作者 Gary 曹淦（X 账号 @GaryAIytb）公开的三维短片工程，GitHub 仓库为 [garycaogan/gary-hometown-3d](https://github.com/garycaogan/gary-hometown-3d)，仓库简介为：“江南老家：一条 46 秒一镜到底的老屋小院，看着像手机随手拍，其实全是 Blender 渲的。场景代码、镜头、手机画质后期、声音和云渲染操作指引都在里面”。\n\nREADME 描述了片子的内容：“一条 46 秒的一镜到底：国庆回老家，坐在堂屋桌边，起身走出门，看看院子，抬头看柿子树，再走回灶间。像手机随手拍的，其实每一帧都是 Blender 渲出来的三维场景，场景、镜头、声音全是 Claude Opus 5.6 写的代码，没有用任何生图、生视频模型。”"
explain: "## 工程内容\n\nREADME 说明，仓库包含搭场景的代码、镜头路线、灯光、手机画质的后期、声音，以及把渲染拆到多台云显卡上的脚本和操作指引。同一套场景可以更换机位，物体和位置不变。\n\n## 做了哪些调整\n\n每一处调整的原因和测量数据写在 `docs/我们做的调整.md`，README 概括为：\n\n- **场景从头搭**：浙江乡下的老屋、灶间、小院和柿子树，五千多个物体，中式的东西全部自己建。\n- **对着五十来张真照片量光**：真照片里影子没那么黑，还发青；原来的画面暗了将近两档，还发黄。\n- **手机视角，手机画质**：出门先过曝再压下来，进屋先黑再提起来，加上噪点、降噪涂抹、锐化白边和压缩。\n- **拆到 9 台云显卡上渲**：约 3 个小时渲完 1380 帧，机器被回收时能自动接着渲。\n- **盲测**：混进真照片让 AI 识别，12 张全被认出来，暴露的问题也记录在文档中。\n\n## 许可\n\n代码采用 MIT；场景文件、贴图和文档采用 CC BY 4.0。README 称创作灵感来自 Rez 的 backyard-pov。"
usage: "## 适合谁\n\n对 Blender 程序化建模、写实渲染、AI 编写三维场景代码感兴趣的开发者和创作者。\n\n## 如何运行\n\n1. 准备 Blender 5.2 LTS、Python 3.10 以上和约 3 GB 硬盘空间（README 称在 macOS 和 Linux 上运行过，Windows 建议用 WSL）。\n2. 克隆仓库并创建虚拟环境，安装 `requirements.txt`。\n3. 用 `tools/ph.py need` 下载 Poly Haven 素材，并从 Releases 下载 `scene-tex.zip` 解压。\n4. 先用 `./bl preview` 渲染堂屋小图确认环境，再按 `docs/云渲染.md` 把整片拆到云端渲染。\n5. 只想查看场景的话，可从 Releases 下载 `laojia.blend`（916 MB），用 Blender 打开。"
---
