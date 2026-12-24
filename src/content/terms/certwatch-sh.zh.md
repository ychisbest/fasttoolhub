---
slug: "certwatch-sh"
term: "CertWatch.sh"
date: "2026-12-24T20:32+08:00"
source: "sitemap"
score: 0.72
url: "https://deeplaunch.io/blog/deeplaunch-2026-12-24-10-41"
locale: "zh"
excerpt: "CertWatch.sh 每小时监控 SSL/TLS 证书，在证书到期前发现续期失败。它面向 SRE，从证书透明度日志和 CA 的续期窗口学习合适的续期时间，而不是靠固定的 30/7 天倒计时。"
intro: "**CertWatch.sh** 是一个 SSL/TLS 证书和域名续期监控服务，官网为 [certwatch.sh](https://certwatch.sh)，标题是 “CertWatch: SSL/TLS Certificate Expiry and Renewal Monitoring”。它在 2026 年 12 月 24 日出现在 DeepLaunch 目录（[deeplaunch.io](https://deeplaunch.io/blog/deeplaunch-2026-12-24-10-41)），目录介绍：“CertWatch.sh monitors SSL/TLS certificates hourly, detecting renewal failures before expiration.”\n\n官网的主张是 “Catch the certificate renewal that didn't happen.”（抓住没有发生的证书续期。）官网说明：“CertWatch reads the certificate your servers present every hour and alerts when a renewal is late, judged against when each endpoint normally renews.”（CertWatch 每小时读取服务器提供的证书，并依据每个端点通常的续期时间，在续期延迟时发出提醒。）"
explain: "## 为什么需要\n\n官网指出，CA/Browser Forum 正在把证书最长有效期从 398 天缩短到 2029 年 3 月的 47 天，每年的续期次数会增加，而每一次续期都可能失败或没有部署到服务器。续期任务（如 certbot、acme.sh 或 cert-manager）可能显示成功，但服务器仍然提供旧证书。CertWatch 从外部直接建立 TLS 连接，读取客户端实际拿到的证书，覆盖网站、API、负载均衡器和邮件服务器（包括通过 STARTTLS）。\n\n## 检测方式与提醒\n\n- 每个端点每小时检查一次，所有套餐（包括免费版）都如此，无需安装代理。\n- 最多读取 8 个地址，因此可以发现只部署到部分后端的续期。\n- 续期时间表可以从证书透明度日志中的历史续期、自身检查中学习，也可以手动设置。\n- 按时自动续期的证书不会被标为 Late；到期点过后服务器上仍没有新证书时，会发出 Late 提醒。\n- 当受支持的 CA 通过提前续期窗口召回证书时，会在数小时内标记为 Urgent 并提醒。\n- 提醒会显示原因、关键日期以及消息是否送达；邮件、Slack 和 Webhook 渠道的送达情况可以检查并重试。\n- 域名注册到期每天检查，分别在剩余 30 天（Late）、7 天（Urgent）和到期当天（Down）提醒一次。\n\n## 价格\n\n官网列出按月计费的套餐：Free 为 $0，包含 10 个证书或域名、30 天历史和邮件提醒；Starter 为每月 $19，50 个；Pro 为每月 $49，150 个，并提供 API 密钥；Fleet 为每月 $149，500 个，每增加 100 个另加每月 $25。DeepLaunch 目录写的免费额度为 “10 endpoints, 2 domains”，与官网当前的 “10 certificates or domains” 表述不同，以官网为准。创始人为 Taylor Turner。"
usage: "## 适合谁\n\n负责网站、API、负载均衡器、邮件服务器或数据库证书的 SRE、运维和开发团队。\n\n## 如何开始\n\n1. 访问 [certwatch.sh](https://certwatch.sh)，免费注册，无需信用卡。\n2. 提供主机名和端口，或域名；无需在服务器上安装任何东西。\n3. 查看每个端点的续期历史和状态（Healthy、Late、Urgent）。\n4. 配置邮件、Slack 或 Webhook 提醒，并检查提醒是否送达。\n5. 内网主机无法从外部连接，因此不在监控范围内。"
---
