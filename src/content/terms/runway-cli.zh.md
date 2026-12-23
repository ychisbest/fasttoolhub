---
slug: "runway-cli"
term: "Runway CLI"
date: "2026-12-24T04:32+08:00"
source: "x"
score: 0.72
url: "https://x.com/RunwayMLDevs/status/2135781657693032854"
locale: "zh"
excerpt: "Runway CLI 是 Runway 推出的命令行工具，可在终端调用 Runway API 上的模型生成视频、图像、音频和 3D 内容，适合脚本和编码智能体使用。"
intro: "**Runway CLI** 是 Runway 推出的命令行工具。Runway 开发者账号在 X 上写道：“Introducing Runway CLI. Generate media from your terminal, with every model on Runway's API one command away.”并说明可以在几秒内尝试一个想法，也可以让脚本和智能体生成项目所需的一切。\n\nRunway 开发者页面介绍：终端中的 Runway，用一条命令调用 Runway API 上的每个模型，包括来自 Runway 和其他实验室的视频、图像、音频和 3D。页面称无需 SDK、轮询循环或上传代码，CLI 会处理请求、等待任务完成并下载结果。"
explain: "## 安装方式\n\n页面列出三种安装方式：\n\n- Homebrew：`brew install runwayml/tap/runway`\n- npm：`npm install -g @runwayml/cli`，需要 Node.js 20 或更高版本，包括 Windows\n- 独立二进制：`curl -fsSL https://raw.githubusercontent.com/runwayml/cli/main/install.sh | sh`，适用于 macOS 13+ 和 glibc Linux，并校验校验和\n\n## 主要特点\n\n- 读取 API 项目的实时模型目录及价格，新模型上线后无需升级即可使用\n- 每个模型的参数、限制、默认值和价格根据其实时输入 schema 生成，可用 `--help` 查看\n- 请求会先在本机校验；`--dry-run` 会打印实际请求体\n- 通过管道使用时输出干净的 JSON，进度输出到 stderr，适合脚本和编码智能体\n\n## 示例场景\n\n页面展示了用同一提示词同时比较四个视频模型、把分镜文件夹批量转成短片、先生成图片再转成视频，以及生成语音配音等用法。"
usage: "## 适合谁\n\n希望在终端或脚本中批量生成媒体内容的开发者、创作者，以及需要调用生成模型的编码智能体。\n\n## 如何开始\n\n1. 打开 [Runway CLI 页面](https://dev.runway.com/cli)。\n2. 用 Homebrew、npm 或安装脚本安装 CLI。\n3. 运行 `runway auth login`，粘贴来自 Runway Dev 的 API key；CLI 会检查它、保存到本地配置并显示积分余额。\n4. 运行生成命令，例如 `runway generate text-to-video --model gen4.5 --prompt-text \"...\" --ratio 1280:720 --duration 5 -o lighthouse.mp4`。\n5. 用 `runway models list` 查看可用模型和价格，用 `--dry-run` 在花费积分前检查请求。"
---
