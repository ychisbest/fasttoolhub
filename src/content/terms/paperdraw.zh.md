---
slug: "paperdraw"
term: "PaperDraw"
date: "2026-12-21T20:32+08:00"
source: "gh"
score: 0.88
url: "https://github.com/xzx34/PaperDraw"
locale: "zh"
excerpt: "GitHub 爆火科研绘图代理框架 xzx34/PaperDraw（5 天 1,033 Stars，Apache-2.0）：专为 Claude Code、Codex 等编码 Agent 设计的学术论文图表绘制 Harness，自动化生成发表级科研插图与数据表格。"
intro: "**PaperDraw**（`xzx34/PaperDraw`，Apache-2.0 开源协议）是一套专门为 **Claude Code**、**Codex** 等编码代理设计的学术论文图表绘制框架（Agent Harness），5 天内在 GitHub 获得超过 1,000 颗星。\n\n它把科研论文里繁琐的数据图、架构图和 LaTeX 表格制作流程封装成代理可调用的标准化工作流，大幅提升科研出图效率与美观度。"
explain: "## 解决什么问题\n\n学术论文配图往往既要满足期刊/顶会的排版规范（字体、字号、配色、矢量清晰度），又需要反复微调布局。直接让通用大模型写绘图脚本常常出现标签重叠、风格不统一等问题。PaperDraw 为编码代理提供了专门的科研出图规范与执行闭环。\n\n## 核心特性\n\n- **原生对接主流 Coding Agent**：内置 `Claude Code` 与 `Codex` 接口适配（`interface/claude_code.py`、`interface/codex.py`）。\n- **图与表一体化覆盖**：同时支持论文数据可视化图表与排版规范的实验结果表格。\n- **轻量 Python 生态**：基于 Python 3.10+ 构建，采用 Apache-2.0 开源协议，提供中英文双语文档。"
usage: "## 适合谁\n\n高校硕博研究生、AI/理工科科研人员，以及日常使用 Claude Code 或 Codex 辅助撰写论文的学者。\n\n## 如何上手\n\n1. 确保本地具备 Python 3.10+ 环境，克隆仓库：[github.com/xzx34/PaperDraw](https://github.com/xzx34/PaperDraw) 并安装 `requirements.txt`。\n2. 根据你使用的代理选择对应接口（Claude Code 或 Codex）接入 PaperDraw Harness。\n3. 提供实验数据或图表草图需求，让代理自动迭代生成可插入论文的高清矢量图与表格。"
---
