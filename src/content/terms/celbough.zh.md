---
slug: "celbough"
term: "CelBough"
date: "2026-12-24T16:32+08:00"
source: "gh"
score: 0.7
url: "https://github.com/jokerKillers/-CelBough"
locale: "zh"
excerpt: "CelBough（帧枝）是一个开源、可自托管的动画剪辑工作台，可把分镜排上时间线、对比同一镜头的多个版本、调节滤镜与特效，并在浏览器中导出 MP4。"
intro: "**CelBough**（中文名“帧枝”）是 GitHub 用户 jokerKillers 发布的动画制作与剪辑工具，仓库 [jokerKillers/-CelBough](https://github.com/jokerKillers/-CelBough) 创建于 2026 年 12 月 24 日 06:11 UTC（北京时间 14:11），描述为“一个开源、低成本、可私有化部署的 AI 动画制作平台”。README 写道：“CelBough 是一款可自托管的动画剪辑工作台。把分镜排上时间线，对比同一镜头的多个版本，调节滤镜与特效，再在浏览器里导出 MP4。”"
explain: "## 主要功能\n\n- **时间线编排**：把分镜排到时间线上组织成片。\n- **版本对比**：对同一镜头的多个版本进行对比，挑选满意的一版。\n- **滤镜与特效**：调节画面滤镜和特效。\n- **浏览器导出**：在浏览器里导出 MP4。\n- **素材导入**：可导入 MP4 视频和 MP3、PCM WAV 配乐。\n\n## 运行模式\n\nREADME 介绍了两种模式：\n\n1. **本地演示（Mock）**：打开构建后的 HTML 或访问 Mock 模式，项目与素材保存在浏览器 localStorage 与 IndexedDB 中，使用内置动画和模拟计费。演示项目“海上灯塔”长 15 秒。\n2. **Docker 工作台（API 模式）**：由 Java 服务提供后端，文件存储或 MySQL + MinIO；需要登录，按账号隔离项目和素材，默认只监听本机。\n\n前端使用 Vue 3、TypeScript、Vite 和 Pinia，推荐 Node.js 22.16 或更高的 22.x 版本。README 还提到“个人模型配置”，说明可以配置自己的模型服务。"
usage: "## 适合谁\n\n做 AI 动画、短片和分镜剪辑的创作者，以及希望自托管动画工作台的团队。\n\n## 如何开始\n\n1. 克隆仓库 [jokerKillers/-CelBough](https://github.com/jokerKillers/-CelBough)。\n2. 本地演示：进入 `frontend` 目录执行 `npm ci` 和 `npm run dev`，打开本地演示页面即可使用内置场景。\n3. 需要多人或持久化存储时，使用 Docker 工作台（API 模式），并配置登录账号。\n4. 导入分镜和配乐，在时间线上编排、对比版本、加滤镜，最后导出 MP4。"
---
