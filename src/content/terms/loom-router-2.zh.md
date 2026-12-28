---
slug: "loom-router-2"
term: "Loom Router 2"
date: "2026-12-28T12:32+08:00"
source: "huggingface"
score: 0.74
url: "https://huggingface.co/textilelabs/Loom-Router-2"
locale: "zh"
excerpt: "1.4M 参数 · 2.8 MB · 60 秒训练完成 · Textile Labs"
intro: "**Loom Router 2** 是 Textile Labs 发布的轻量路由模型，用来判断一条用户消息应该交给哪个工具处理。模型页为 [huggingface.co/textilelabs/Loom-Router-2](https://huggingface.co/textilelabs/Loom-Router-2)。页面标题写着：“1.4M parameters · 2.8 MB · trained in 60 seconds · Textile Labs”，并说明：“Give it a user message. It names the tool that should handle it, in one token.”（给它一条用户消息，它用一个 token 指出应该由哪个工具处理。）\n\n雷达记录显示，该仓库创建于 2026 年 12 月 25 日（北京时间）。页面称它与 Loom Router 1 大小相同，从随机权重开始，在单张 T4 GPU 上用一分钟训练完成；整体更好，但在提醒类请求上更差。"
explain: "## 路由类别\n\n页面列出 13 个工具路由：search、calc、time、weather、calendar、reminder、email、notes、maps、translate、convert、define、music。另有 4 个控制路由：answer（不需要工具）、clarify（询问用户是什么意思）、unknowable（只有用户知道）和 refuse。\n\n## 评测\n\n两个版本由同一套代码、在相同消息上逐条评分。在 2,969 条留出的真实请求（MASSIVE、CLINC150）上，Router 1 为 86.5%，Router 2 为 88.2%。在双方都未训练过的 500 条 SNIPS 请求上，分别为 73.6% 和 76.8%。被错误送到某个工具的对照消息比例（越低越好）从 20.2% 降到 12.7%。在 121 条新写的、多为较难路由的消息上，从 26.4% 升到 59.5%；页面提醒，这些消息由同一批作者编写，应比其他行更谨慎地看待。\n\n## 使用限制\n\n页面提醒：提醒类请求比 Router 1 差，例如 “remind me to call mum at 6” 会被送到 calendar；有些事实问题会送到错误工具；clarify 和 unknowable 仍然较弱；refuse 只是路由提示，不是安全系统。它仅支持英语，一次处理一条消息，不能聊天，也不读取工具结果。如果最看重提醒，页面建议使用 Router 1。"
usage: "## 适合谁\n\n需要在本地或 CPU 上，把英文用户请求分派给不同工具的开发者。\n\n## 如何开始\n\n1. 运行 `ollama pull hf.co/textilelabs/Loom-Router-2`。\n2. 用页面提供的 `harness.py`（仅标准库）询问路由器，再把用户原话交给对应工具，或按提示回答、追问或拒绝。\n3. 也可以用 `ollama run hf.co/textilelabs/Loom-Router-2` 直接测试，或通过 transformers 加载。\n4. 如果提醒类请求很重要，对比 Router 1 的表现。"
---
