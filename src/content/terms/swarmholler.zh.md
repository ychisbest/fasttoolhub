---
slug: "swarmholler"
term: "Swarmholler"
date: "2026-12-21T20:32+08:00"
source: "gh"
score: 0.91
url: "https://github.com/emberian/swarmholler"
locale: "zh"
excerpt: "GitHub 爆火开源工具 emberian/swarmholler（5 天 2,188 Stars）：面向图书与学术论文的本地离线搜索引擎，基于 Anna's Archive 等目录构建 SQLite FTS5 索引，支持通过 BitTorrent 按需拉取单个文件并校验哈希，也可通过 OpenAlex 按 DOI 获取开放获取 PDF。"
intro: "**Swarmholler** 是开源的本地离线图书与学术论文搜索引擎（`emberian/swarmholler`），发布 5 天在 GitHub 获得超过 2,100 颗星。\n\n它能从 Anna's Archive 数据库转储及其他文献目录构建本地 **SQLite FTS5** 全文索引，让用户在无外网依赖的情况下通过浏览器或命令行高速检索海量书目，并按需获取目标文件。"
explain: "## 解决什么问题\n\n在线文献检索站点常面临域名变动、限流或离线无法查询的问题，而直接下载完整种子包又占用极高存储空间。Swarmholler 将目录检索完全本地化，同时只拉取用户真正需要的单个文件分片。\n\n## 核心特性\n\n- **本地 SQLite FTS5 索引**：首个 starter 目录即可索引超 1,186 万条记录，支持终端与本地 Web 界面极速离线搜索。\n- **BitTorrent 精准单文件拉取**：选定文件后自动定位对应种子，仅下载所需分片并对照目录哈希校验完整性。\n- **OpenAlex DOI 直取**：无需先建索引，可直接通过 `--doi` 查询 OpenAlex 获取开放获取（Open Access）论文 PDF。\n- **轻量依赖**：在 macOS 或 Linux 上仅需 Python 3.11+（含 SQLite FTS5）与 `curl` 即可运行。"
usage: "## 适合谁\n\n需要离线文献检索能力的科研人员、图书档案整理者，以及关注去中心化知识库检索工具的开发者。\n\n## 如何上手\n\n1. 克隆仓库：`git clone https://github.com/emberian/swarmholler.git && cd swarmholler`。\n2. 零索引快速体验 OpenAlex 论文获取：`./swarmholler --doi 10.21105/joss.00024`（PDF 将保存到 `downloads/`）。\n3. 按 [README](https://github.com/emberian/swarmholler) 说明构建本地 starter SQLite 索引，即可在终端或浏览器中离线检索。"
---
