---
slug: "xinggui"
term: "星轨"
date: "2026-12-24T20:32+08:00"
source: "gh"
score: 0.68
url: "https://github.com/gyi816/xinggui"
locale: "zh"
excerpt: "星轨（xinggui）是一个中文 MCP App 和 agent skill：在 Antigravity 应用中审阅并批准 Gemini 给出的方案，然后跟踪 Codex 的执行步骤和代码改动，最后由 Gemini 检查结果、运行约定的测试并记录结论。"
intro: "**星轨** 是一个开源项目，GitHub 仓库为 [gyi816/xinggui](https://github.com/gyi816/xinggui)，仓库简介是 “星轨 · 在 Antigravity 中审批 Gemini 的方案，跟踪 Codex 的执行步骤和代码改动。”\n\nREADME 的英文说明写道：“Review a plan from Gemini, approve it once, and follow Codex through each change inside the Antigravity App. Gemini then checks the result, runs the agreed tests and records its verdict.”（在 Antigravity 应用中审阅 Gemini 的方案，批准一次，然后跟随 Codex 完成每一处改动。之后 Gemini 检查结果，运行约定的测试并记录结论。）并强调：“You decide when a plan may start.”（由你决定方案何时可以开始。）README 说明星轨是一个中文的 MCP App 和 agent skill，其 Python 服务只使用标准库和本地 Codex CLI，可用于 Git 仓库和普通文件夹。"
explain: "## 可控制的阶段\n\n| 阶段 | 在工作台中可以做什么 |\n|---|---|\n| 方案 | 查看依赖关系、要求修改范围，选择 Codex 模型和推理强度，或保留本地默认值 |\n| 执行 | 查看每一步的命令、日志和改动文件，为后续步骤补充说明或停止任务；一个项目同一时间只运行一个工作进程 |\n| 审查 | 拖动面板、聚焦单个差异、换行显示长行、回看之前的尝试；Gemini 可以把失败的步骤及其依赖步骤退回重做，最多三轮 |\n| 恢复 | 把已取消的提案恢复到待审批状态；检查部分改动后，从第一个未完成步骤继续已批准的任务 |\n\nREADME 提醒，停止任务后已经写入的文件会保留；方案中的文件列表描述的是约定范围，而 workspace-write 沙箱可能写入该工作区中的任何位置。\n\n## 平台与致谢\n\n星轨支持 macOS、Windows 和 Linux。README 称 Gemini 与 Codex 的分工受到 JAY201368 的 Codex Castor 启发，星轨在此基础上增加了中文审批流程、依赖图和逐步差异审查，是一个独立的社区项目。许可证为 MIT。"
usage: "## 适合谁\n\n同时使用 Antigravity（Gemini）和 Codex、希望在执行前人工审批方案并逐步审查改动的开发者。\n\n## 如何开始\n\n1. 先试用面板：在本地副本的浏览器中打开 `src/panel.html`，选择“演示审批”，演示使用合成数据，不会调用模型或修改项目。\n2. 安装 Antigravity App、Python 3.10 以上和已登录的 Codex CLI。\n3. 解压安装包，在 macOS 或 Linux 上运行 `python3 -I -B -X utf8 install.py`，在 Windows 上双击 `install-windows.cmd`。\n4. 在 Antigravity 中重启安装程序显示的 MCP 服务器，打开 Plugins → 星轨。\n5. 打开一个可信项目并开始新的 Gemini 对话，先尝试 README 中的只读任务；批准前检查项目绝对路径、访问模式和验收标准。"
---
