---
slug: "opentv"
term: "OpenTV"
date: "2026-12-24T08:32+08:00"
source: "x"
score: 0.6
url: "https://x.com/pixametry/status/2135848785947377897"
locale: "zh"
excerpt: "OpenTV 是 OpenDesign 于 2026 年 12 月 23 日发布的开源、本地优先 AI 视频工作室，采用 Apache-2.0 许可证，提供大量可 remix 的短剧和广告模板，可由 Codex、Claude Code 等编码智能体通过 MCP 驱动。"
intro: "**OpenTV** 是 OpenDesign 推出的开源 AI 视频工作室。[Bad Signal 的报道](https://badsignal.ai/stories/opendesign-launches-opentv-open-source-ai-video-studio)称，OpenDesign 于 2026 年 12 月 23 日（星期三）发布了 OpenTV，这是一个免费的 Apache-2.0 AI 视频和短剧工作室，拥有 200 多个可 remix 的故事模板，在本地运行，并把每个片段和音轨保留在创作者自己的电脑上。\n\n报道称，OpenTV 是面向 Higgsfield、LibTV 等封闭 AI 视频和短剧平台的开源替代品，与 OpenMotion、OpenGame 一起属于 OpenDesign 的 Apache-2.0 产品线。X 上的帖子也提到 OpenTV 提供 200 多个可 remix 的模板，用于短剧和 UGC 品牌广告，并可在本地运行。"
explain: "## 工作方式\n\n根据 Bad Signal 的报道，OpenTV 面向短剧、动画剧集和品牌广告，从 200 多个现成的可 remix 故事模板出发，而不是空白的提示框，并把分镜、关键帧、视频生成、配音和本地 FFmpeg 合成拆分为可编辑的步骤。由于每个阶段都位于可编辑的本地画布上，创作者可以替换一个被否决的图像或镜头，而不必重做整个视频；每个镜头、音轨和成片都以开放的本地文件形式保存。\n\n报道还称，OpenTV 通过 MCP 和命令行连接 Codex、Claude Code 以及 20 多个编码智能体；用户可以自带 API 密钥，或连接 OpenDesign Router，按用量访问 100 多个文本、图像、视频、语音、音频和 3D 模型。\n\n## 仓库说明\n\n[GitHub 仓库 nexu-io/opentv](https://github.com/nexu-io/opentv)的 README 把 OpenTV 描述为 Higgsfield 和 LibTV 的开源、本地优先替代品，并列出：\n\n- 原生 BYOA：可以通过 MCP 工具，用 Codex、Claude Code、DeepSeek 等编码智能体驱动剧本拆解、无限画布 DAG、关键帧、视频、口型同步和 FFmpeg 合成\n- 本地优先：使用普通的本地文件夹和原生 Electron 桌面应用；可以自带密钥、无需登录使用，也可以登录 OpenDesign Go\n- 许可证为 Apache-2.0\n\n需要注意，README 内部对模板数量的说法并不一致：开头称有 210 多个可 remix 的模板，而路线图表格中“已发布”一栏写的是 4 个内置模板，并把更多模板列为路线图内容。外部报道和 X 帖子说的是 200 多个。\n\n## 制作流程\n\nREADME 描述的自动化制作流程包括：\n\n1. 剧本拆解与选角：提取角色、地点、道具并分配声音\n2. 一致性锁定：把锁定的视觉特征和参考帧注入后续的每个图像和视频镜头\n3. A/B 分支与多次生成记录：对同一镜头比较不同模型、切换版本或取消任务\n4. 分镜与多轨时间线：按顺序审看镜头，编辑台词和声音，对齐配音与背景音乐/音效\n5. 本地 FFmpeg 合成：规范化为 9:16 / 16:9 1080p，混音并嵌入 SRT 字幕"
usage: "## 适合谁\n\n制作短剧、动态漫画、品牌广告或 UGC 视频的创作者和小团队，尤其是希望在本地保存素材、自带模型密钥，并用编码智能体驱动制作流程的人。\n\n## 如何开始\n\n1. 阅读 [Bad Signal 的 OpenTV 报道](https://badsignal.ai/stories/opendesign-launches-opentv-open-source-ai-video-studio)和 [GitHub 仓库](https://github.com/nexu-io/opentv)。\n2. 按 README 下载桌面应用，提供 macOS（Apple 芯片）、macOS（Intel）和 Windows（x64）版本。\n3. 从源码运行时，README 要求 Node.js 22.19.0 或更高版本以及 FFmpeg / FFprobe：\n\n   ```sh\n   git clone https://github.com/nexu-io/opentv.git\n   cd opentv && npm install && npm run build\n   cd desktop && npm install && npm run dev\n   ```\n\n4. 如需连接本地编码智能体，README 给出 `npm run setup -- --host codex`（也可选 `claude`、`cursor` 等），然后用 `npm run mcp:check` 检查 MCP 连接。\n5. 在设置中添加自己的模型提供方密钥，或登录 OpenDesign Go，然后从模板或画布开始制作。"
---
