---
slug: "obuntu-s1"
term: "Obuntu S1"
date: "2026-12-28T12:32+08:00"
source: "huggingface"
score: 0.6
url: "https://huggingface.co/obuntu-os/obuntu-s1-v4"
locale: "zh"
excerpt: "先读取每一条输入或语音请求，并返回路由（act / type / answer / describe / ground / pilot / escalate / stop）。"
intro: "**Obuntu S1** 是 Obuntu 系统中的意图路由模型，会先读取用户输入或说出的请求，再决定后续路由。模型页为 [huggingface.co/obuntu-os/obuntu-s1-v4](https://huggingface.co/obuntu-os/obuntu-s1-v4)。雷达记录显示，该模型创建于 2026 年 12 月 25 日（北京时间）。\n\n模型卡标题为 “Model card: Obuntu S1 v4 (System-1 router + voice intent)”，并说明它正由 Obuntu Voice、Pilot 和 AI router 使用。权重不在 git 中，需要用 `obuntu-model-fetch s1` 安装。页面写道：“Reads every typed or spoken request first and returns route (act / type / answer / describe / ground / pilot / escalate / stop)”。"
explain: "## 输出\n\n除了路由，它还会返回 perception（none / atspi / vision）和 job。对于 act，它会从 761 个 Obuntu 动作中选择一个。槽位以确定性方式填充。只有在有把握（p >= 0.5）、动作安全并且每个细节都被理解时，它才会执行。\n\n## 基础模型\n\n基础模型是 `sentence-transformers/all-MiniLM-L6-v2`，采用 Apache-2.0，参数量 2200 万。结构是均值池化加 4 个线性头。\n\n## v4 的变化\n\n页面称，相对 v3.1，v4 增加了经过严格去污染的意图类型训练数据，以及合成的口语改写、互不重叠的词汇陷阱、应用内对比和多步链条。它还使用三随机种子教师集成的软标签蒸馏，以及第二阶段的精确分析式 RLVR，惩罚错误执行和不安全的错误路由，并使用 KL 锚点。融合后的模型大小仍为 23.1 MB。"
usage: "## 适合谁\n\n研究端侧意图路由、语音助手和安全执行条件的开发者。\n\n## 如何开始\n\n1. 打开 [模型卡](https://huggingface.co/obuntu-os/obuntu-s1-v4)。\n2. 按说明使用 `obuntu-model-fetch s1` 获取权重。\n3. 查看路由、感知和动作输出，以及执行所需的置信度和安全条件。"
---
