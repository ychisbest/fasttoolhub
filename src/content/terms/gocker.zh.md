---
slug: "gocker"
term: "Gocker"
date: "2026-12-28T12:32+08:00"
source: "x"
score: 0.9
url: "https://x.com/ataturkoglubora/status/2136165968980168913"
locale: "zh"
excerpt: "Gocker 发布：把你的应用放到自己的服务器上线，无需 Docker 知识。"
intro: "**Gocker** 是一个开源免费的自托管部署面板，用来把代码放到自己的服务器上线，官网为 [gocker.org](https://gocker.org)，源码在 [github.com/boracomet/gocker](https://github.com/boracomet/gocker)。2026 年 12 月 25 日（北京时间），作者 Bora Ata Türkoğlu 在 X 上发布介绍：“Introducing Gocker 🐳 Put your apps online on your own server. No Docker knowledge needed.”（介绍 Gocker：把你的应用放到自己的服务器上线，无需 Docker 知识。）\n\n官网把它描述为一个任何人都能看懂的网页面板，装在一个小程序里：“Gocker takes your code and puts it online on your own server.”（Gocker 接收你的代码，并把它放到你自己的服务器上线。）它支持 Linux、macOS、Windows 和 FreeBSD，并能转换 Coolify 和 Dokploy 服务器。"
explain: "## 部署方式\n\n- **连接代码仓库**：连接 GitHub 并选择仓库后，每次 `git push` 都会生成一个新版本。GitLab、Gitea 或其他 Git 服务器也可以；完全不用 Git 时，可以把文件夹拖进浏览器。\n- **无需 Dockerfile**：Gocker 能识别 Go、Node、Python、PHP、Ruby、Rust、Java、.NET、Deno 和纯 HTML；如果你有自己的 Dockerfile，它会使用那一份。\n- **失败的版本不会上线**：只有新版本能正常响应后，访客才会被切换过去；如果新版本启动失败，原来能用的版本会继续运行。旧版本仍然保留，一键即可回退。\n\n## 资源占用\n\n发布帖列出的空闲内存为 Gocker 42 MB、Dokploy 354 MB、Coolify 649 MB。官网说明 Gocker 空闲时占用 45 MB 内存，其中包含 Web 服务器和数据库；安装 WordPress、n8n 和 Uptime Kuma 后，面板、Docker 和应用合计需要 1.0 GB（Gocker）、1.4 GB（Dokploy）和 1.7 GB（Coolify）。官网称这些数据是 2026 年 12 月在空的 Linux 机器上测得的。\n\n## 其他功能\n\n官网列出 38 个现成应用和数据库，例如 PostgreSQL、MySQL、Redis、WordPress 和 n8n，也支持自己的 Docker Compose 文件。面板安装后默认只在本机响应，可通过引导式 WireGuard 隧道从手机和电脑访问。此外还有域名与免费证书、每日备份、告警通知、浏览器内终端、多台服务器统一管理，以及从 Coolify、Dokploy 或 Kamal 迁移。面板提供包括中文在内的九种语言。"
usage: "## 适合谁\n\n想把自己的应用部署到自有服务器、但不熟悉 Docker 的开发者和小团队，以及正在使用 Coolify 或 Dokploy 的用户。\n\n## 如何开始\n\n1. 打开 [gocker.org](https://gocker.org)，按页面说明安装 Gocker。\n2. 连接 GitHub 并选择仓库，或把项目文件夹拖进浏览器。\n3. 在面板中查看构建过程；新版本响应正常后才会接管访问。\n4. 如果新版本有问题，用一键回退回到旧版本。\n5. 需要时再添加域名、备份和告警等功能。"
---
