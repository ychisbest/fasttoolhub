---
slug: "sharezk"
term: "ShareZK"
date: "2026-12-23T00:32+08:00"
source: "gh"
score: 0.88
url: "https://github.com/lmakuch/sharezk"
locale: "zh"
excerpt: "GitHub 2026-12-22 爆发新仓 ShareZK（lmakuch/sharezk，上线不足 4 小时 34 stars）：基于 Next.js 16 与 Ant Design 6 的免账号、零知识端到端加密文本与文件分享工具，密钥仅存于 URL 片段中永不发往服务端。"
intro: "**ShareZK**（`lmakuch/sharezk`）是 2026 年 12 月 22 日在 GitHub 新发布并迅速走红的**免账号、零知识加密文本与文件分享工具（Zero-Knowledge Pastebin）**，上线不足 4 小时即获 34 stars。\n\n它采用 Next.js 16（App Router）与 Ant Design 6 构建，所有文本片段和文件在离开浏览器前即完成客户端加密，服务端始终无法读取明文。"
explain: "## 核心安全机制\n\n- **浏览器端零知识加密**：内容在本地加密后才上传，服务器端只保存密文。\n- **密钥仅保留在 URL Fragment（`#…`）中**：浏览器在 HTTP 请求中不会把 `#` 后的片段发送给服务器，因此只要持有完整分享链接的人才能解密查看。\n- **无需注册账号**：一条链接即可分享敏感配置、密钥或临时文件。\n\n## 部署灵活性\n\n- 本地开发无需数据库（未设置 `DATABASE_URL` 时默认使用内存存储）。\n- 生产环境提供一键 `docker compose up --build`（内置 `postgres:17-alpine` 持久化卷）。"
usage: "## 适合谁\n\n需要临时安全传递 `.env` 配置、密码、日志或私密文件的开发者、运维团队与自托管爱好者。\n\n## 快速启动\n\n1. 在线演示：[sharezk-demo.makuch.de](https://sharezk-demo.makuch.de)\n2. GitHub 源码：[github.com/lmakuch/sharezk](https://github.com/lmakuch/sharezk)\n3. 本地运行：\n```bash\nnpm install && npm run dev\n```\n或使用 Docker Compose（带 PostgreSQL 17）：\n```bash\ndocker compose up --build\n```"
---
