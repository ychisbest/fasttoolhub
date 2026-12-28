---
slug: "prodproof"
term: "ProdProof"
date: "2026-12-28T12:32+08:00"
source: "x"
score: 0.86
url: "https://x.com/radhe721/status/2136191370473947166"
locale: "zh"
excerpt: "ProdProof 发布：一个免费的 Claude Code 插件。"
intro: "**ProdProof** 是一个免费的 Claude Code 插件，用来在文件写入之前拦截泄露的 API 密钥和对外开放的数据库，并按 32 条上线规则检查应用。仓库为 [github.com/radhe721/prodproof](https://github.com/radhe721/prodproof)。2026 年 12 月 25 日（北京时间），X 用户 @radhe721 发帖：“We just launched ProdProof, a free Claude Code plugin 🚀”（我们刚刚发布了 ProdProof，一个免费的 Claude Code 插件。）\n\n帖子指出：“AI can put your secret API key in the browser, or leave your Supabase tables open to anyone.”（AI 可能把你的秘密 API 密钥放进浏览器，或者让你的 Supabase 表对任何人开放。）README 也写道，AI 能很快写出能运行的应用，但也会把秘密密钥写进浏览器代码、创建任何人都能读取的 Supabase 表，并忘记限流；如果你不是开发者，可能根本不会注意到。"
explain: "## 三件事\n\n1. **拦截**：在 Claude 写入文件或运行命令之前，ProdProof 会检查；危险的步骤会被阻止，并告诉 Claude 安全的做法。\n2. **引导**：Claude 会得到 32 条规则，覆盖快速、流畅、安全、可扩展和可靠的应用，并应用适合当前项目的规则。\n3. **评分**：一条命令显示应用距离上线还有多远，结果放在一个可分享的框中。\n\n## 会拦截什么\n\nREADME 列出的例子包括：代码中的秘密密钥（OpenAI、Anthropic、Stripe、Supabase、AWS、GitHub、Gemini、Razorpay、数据库 URL 等）；被发送到浏览器的秘密（如 `NEXT_PUBLIC_OPENAI_API_KEY`）；浏览器代码中的 Supabase 管理密钥；没有启用行级安全（Row Level Security）的 Supabase 表；`allow read, write: if true` 这类开放的 Firebase 规则；把用户输入拼进查询的 SQL 以及用 MD5 或 SHA 哈希的密码；被加入 git 的 `.env` 或密钥。本来就应当公开的密钥不会被拦截，例如 Supabase anon 密钥、Stripe `pk_` 密钥和 Firebase Web 配置。\n\n## 32 条检查\n\n- **快速**：缓存、搜索防抖、图片懒加载、WebP、分页、避免 N+1 查询、Brotli。\n- **流畅**：骨架屏、乐观更新、避免布局偏移、响应式布局、空状态、页面过渡。\n- **安全**：Argon2id、密钥留在服务器、角色权限、防止 SQL 注入、限流、安全 Cookie。\n- **扩展**：多副本、队列、无状态服务器、健康检查、熔断器、幂等键。\n- **可靠**：备份等。"
usage: "## 适合谁\n\n用 Claude Code 构建应用、尤其是不完全熟悉安全配置的开发者和非开发者。\n\n## 如何开始\n\n1. 在 Claude Code 中运行 `/plugin marketplace add radhe721/prodproof`，然后 `/plugin install prodproof@prodproof`。\n2. 重启 Claude Code。检查依赖 Node.js 18 或更新版本，无需其他配置。\n3. 拦截和引导会自动生效。\n4. 运行 `/prodproof:check` 查找泄露并按 32 条检查评分；运行 `/prodproof:fix` 按紧急程度修复，或用 `/prodproof:fix secure` 只处理某一类问题。"
---
