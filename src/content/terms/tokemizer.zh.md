---
slug: "tokemizer"
term: "Tokemizer"
date: "2026-12-28T12:32+08:00"
source: "x"
score: 0.86
url: "https://x.com/Tokemizer/status/2136186648060932302"
locale: "zh"
excerpt: "Tokemizer 是一个面向 AI 基础设施的上下文成本控制平台。"
intro: "**Tokemizer** 是一个提示词优化与提示词缩减 API，用来减少发送给大语言模型的输入 token，从而降低推理成本。官网为 [tokemizer.com](http://www.tokemizer.com)，标题是 “Prompt Optimization & Prompt Reduction API | Tokemizer”。2026 年 12 月 25 日（北京时间），官方账号 @Tokemizer 在 X 上介绍：“Meet Tokemizer, a context cost control platform for AI infrastructure.”（认识 Tokemizer，一个面向 AI 基础设施的上下文成本控制平台。）\n\n官方帖子认为，大多数 AI 账单偏高并不是因为模型本身，而是因为发送给模型的内容：“repeated logs, duplicate chunks, bloated context, sent again on every call.”（重复的日志、重复的片段、臃肿的上下文，每次调用都会再次发送。）帖子的口号是 “Send less. Keep what matters.”（发送更少，保留重要内容。）"
explain: "## 工作方式\n\n官网写道：“Scale AI. Shrink the bill.”（扩展 AI，缩小账单。）它在提示词和 AI 上下文到达模型之前删减其中的冗余部分，也可以对敏感数据进行涂抹或匿名化。流程分为三步：\n\n1. **发送提示词**：使用现有客户端、调用 API，或连接编程智能体。\n2. **更少的 token，相同的意图**：Tokemizer 删减臃肿的上下文，同时保留关键指令和数值。\n3. **模型作答**：继续使用原来的模型和提供商，并查看每次请求节省了多少输入 token。\n\n## 适用场景\n\n官网的示例包括 RAG 检索上下文、智能体系统指令和多轮聊天历史，并称它会删减法律免责声明、重复的页眉和片段填充，同时保留事实依据和引用。官网示例中，一段上下文从 2,840 个 token 缩减到 1,640 个，减少 42.3%；这是官网展示的示例，不代表所有请求的效果。官网列出的兼容对象包括 ChatGPT、Claude、Cursor、VS Code 和 OpenRouter 等。"
usage: "## 适合谁\n\n运行 AI 应用、RAG 系统或编程智能体，并希望减少重复上下文带来的 token 费用的开发者和团队。\n\n## 如何开始\n\n1. 打开 [tokemizer.com](http://www.tokemizer.com)，查看示例对比和定价。\n2. 注册账号，或把编程智能体连接到 Tokemizer。\n3. 通过现有客户端或 API 发送提示词，让 Tokemizer 在请求到达模型前进行缩减。\n4. 对比每次请求节省的输入 token，并检查关键指令和数值是否保留。"
---
