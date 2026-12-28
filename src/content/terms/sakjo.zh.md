---
slug: "sakjo"
term: "Sakjo"
date: "2026-12-28T12:32+08:00"
source: "gh"
score: 0.62
url: "https://github.com/ydnmu/sakjo"
locale: "zh"
excerpt: "Sakjo 是一个用 Rust 编写的轻量 Windows 卸载工具。它以便携可执行文件运行，并让你查看卸载后还剩下什么。"
intro: "**Sakjo** 是一个用 Rust 编写的轻量 Windows 卸载工具，用来查看卸载后留下的内容。仓库为 [github.com/ydnmu/sakjo](https://github.com/ydnmu/sakjo)。雷达记录显示，该仓库创建于 2026 年 12 月 25 日（北京时间）。README 写道：“See what an uninstall leaves behind. Remove it, or put it back.”并介绍：“A small, open-source uninstaller for Windows, written in Rust. One portable file of about 1.2 MB. No installer, no background service, no telemetry.”"
explain: "## 功能\n\n- **查找软件**：在一个可搜索列表中列出桌面程序、Microsoft Store 应用、Steam 和 Epic 游戏，以及选定的便携、WinGet 和 Scoop 文件夹。\n- **运行真正的卸载程序**：可以卸载一个应用，或连续卸载多个。之后 Sakjo 会向 Windows 确认程序是否真的已经移除。\n- **显示残留**：列出文件、注册表项、快捷方式、服务和计划任务，并说明每一项被匹配的原因。\n- **处理损坏的安装**：当原卸载程序缺失或失败时，可以使用强制卸载。\n- **可以反悔**：残留会先进入隔离区，之后可以从历史记录恢复。\n- **统计磁盘空间**：查看哪些应用占用最多空间。\n\n## 先审查再删除\n\nREADME 强调，删除前由用户审查，没有任何项目会被预先勾选。残留分为三组：Confirmed 表示证据较强，例如会运行该产品文件的条目，可以一起勾选；Probable 表示证据较弱，例如名称匹配，需要逐个勾选；Kept 表示保留在电脑上，并说明原因，例如另一个程序正在使用它，或它看起来像密钥或钱包。"
usage: "## 适合谁\n\n希望在 Windows 上卸载软件，并检查残留文件和注册表项的用户。\n\n## 如何开始\n\n1. 从 [GitHub Releases](https://github.com/ydnmu/sakjo/releases) 下载便携版本。\n2. 在列表中选择要卸载的软件，运行其卸载程序。\n3. 查看残留，按证据强弱决定勾选哪些项目。\n4. 如果删错了，从历史记录恢复隔离的项目。"
---
