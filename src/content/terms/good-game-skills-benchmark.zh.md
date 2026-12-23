---
slug: "good-game-skills-benchmark"
term: "Good Game Skills Benchmark"
date: "2026-12-24T04:32+08:00"
source: "x"
score: 0.84
url: "https://x.com/alxai_/status/2135797704177451182"
locale: "zh"
excerpt: "Good Game Skills Benchmark 是 Good Start Labs 推出的基准，让 9 个 AI 模型构建 2800 多款游戏，并用结合模型、度量与模拟的 Good Game Grader 为游戏质量打分。"
intro: "**Good Game Skills Benchmark**（GG-SB）是 Good Start Labs 发布的基准，用来衡量 AI 构建游戏的能力。发布帖写道：“Introducing the Good Game Skills Benchmark: Towards verifying AI's ability to build games!”，并列出 9 个 AI 模型、2800 多款游戏、每款约 1 小时的构建时间，以及 8 种游戏类型：竞速、roguelike、足球、大逃杀、塔防、RTS、工厂模拟和岛屿策略。\n\n基准页面显示，共有 2,860 款游戏被评分，涉及 9 个模型、8 种类型和 19 个技能包。页面称，让 9 个模型构建 2,800 多款游戏演示，每款平均不到一小时，并与行业专家合作构建了第一个自动评分系统 Good Game Grader，它以真实的人类排名进行校准。"
explain: "## 评测方式\n\n页面说明，9 个模型拿到的是普通人可能提出的游戏需求，覆盖 8 类游戏。每次运行使用相同的任务说明，但工具不同，并尝试了 19 个技能包与不同配置。每次运行大约 1 小时，最多 256,000 个输出 token。\n\n页面给出的分数差异来源（2,829 款游戏）：\n\n- 模型：70.6%\n- 技能包：4%\n- 引擎：1.9%\n- 游戏类型 6%，未解释部分 17.4%\n\n页面据此表示，技能包和工具的影响远小于换用更好的模型带来的差异。\n\n## Good Game Grader\n\n发布帖称，评分器是一个集成系统，包括模型（一个 8.57 亿参数的决策模型）、度量（代码大小、音频）和模拟（试玩、运动）。页面称 Good Game Grader v0.1 从图形界面、游戏引擎、操作手感、创意和音频等方面判断游戏构建质量，并使用 600 多款游戏进行开发；在这些游戏上，它有 86% 的时候与人类投票相差不超过一分，但这也是来自一小群评分者的初步结果。\n\n## 结果与观察\n\n- 目前以 5.0/10 作为“合格的游戏 jam 作品”的标准，2,860 款游戏中有 300 款达标\n- 页面指出模型常会重复相同的设计：例如 28% 的竞速游戏标题里有 “Apex”，而任务并没有要求\n- 页面建议在 ChatGPT 订阅下使用 Astra 6.3，否则使用 Claude Opus 5.6；按 API 价格付费时使用 Claude Sonnet 5.6"
usage: "## 适合谁\n\n用 AI 制作游戏的开发者、研究游戏生成能力的评测人员，以及关注模型设计偏好的研究者。\n\n## 如何开始\n\n1. 打开发布帖中链接的基准页面 [Good Game Skills](https://goodstartlabs.com/benchmarks/good-game-skills)。\n2. 在页面上按类型浏览游戏，点击试玩片段，并参与游玩和排名。\n3. 查看“How did we build the benchmark?”和“How we score”部分，了解任务设置与评分方法。\n4. 如果你是使用这些工具的游戏开发者并想参与改进评分器，发布帖邀请你联系 Good Start Labs。"
---
