---
slug: "hemopty"
term: "Hemopty"
date: "2026-12-24T20:32+08:00"
source: "sitemap"
score: 0.86
url: "https://findly.tools/hemopty"
locale: "zh"
excerpt: "Hemopty 是一个用 Blood 语言编写的 macOS 和 Linux 原生终端，支持分屏、标签、主题和内联图片，所有功能都可以通过命令行控制，在 Mac 上安装后占用 4.9 MB。"
intro: "**Hemopty** 是一个终端应用，官网为 [hemopty.nathanbensoussan.me](https://hemopty.nathanbensoussan.me/)，标题是 “Hemopty, a fast terminal written in Blood”（Hemopty，一个用 Blood 编写的快速终端）。它在 2026 年 12 月 24 日被收录到 Findly 目录（[findly.tools/hemopty](https://findly.tools/hemopty)），Findly 介绍：“Hemopty is a fast native terminal for macOS and Linux, written in Blood. It has splits, tabs, themes and inline images, and takes 4.9 MB once installed on a Mac”。\n\n官网写道：“Native on macOS and Linux, and you drive all of it from the command line.”（在 macOS 和 Linux 上原生运行，所有功能都可以通过命令行控制。）页面底部还说：“Hemopty is written in Blood, down to the program that built this page.”（Hemopty 是用 Blood 编写的，连构建这个页面的程序也是。）"
explain: "## 功能\n\n官网列出的功能包括：\n\n- **标签和分屏**：支持缩放、误关后撤销，以及重启后恢复会话。\n- **一个设置文件**：颜色、字体、按键都写在纯文本中，保存后所有窗口立即生效。\n- **Shell 中的菜单**：输入 `hemopty` 可以浏览主题，整个屏幕会随之切换。\n- **内置命令行**：Cmd+Shift+P 打开类似 Vim 的 `:` 命令行，可执行所有操作和设置。\n- **Shell 集成**：在提示符之间跳转，长命令结束时收到通知。\n- **快速终端**：一个按键即可把它拉下覆盖在当前内容之上。\n- **图片和链接**：支持 Kitty 图片协议、可点击的链接和彩色 emoji。\n\n## 性能\n\n官网公布了在 Apple M4 Pro、macOS 26 上与 Ghostty、kitty、Alacritty、WezTerm 的对比，称在 10 项指标中的 6 项最佳，例如纯文本吞吐量 Hemopty 为 328 MB/s，打开窗口 179 ms，空闲内存 72 MB。官网也提供 `hemopty +bench` 让用户在自己的 Mac 上运行测试。\n\n## 系统要求与尚未完成的部分\n\nMac 需要 macOS 15 和 Apple 芯片；Linux 支持 Ubuntu 22.04、Debian 12、Fedora 35 或更新版本，x86 或 ARM，并需要 Vulkan 驱动。官网列出尚未完成的部分：Linux 上的快速终端和鼠标中键粘贴、自定义着色器、背景图片、按键表，以及 Apple 签名。Findly 也提到应用尚未获得 Apple 签名，Linux 版本非常新。"
usage: "## 适合谁\n\n使用 macOS 或 Linux、关注终端速度和命令行可控性的开发者。\n\n## 如何安装\n\n1. 运行官网提供的一行安装命令：`curl -fsSL https://hemopty.nathanbensoussan.me/install | sh`，可以先阅读安装脚本。\n2. 安装后会链接 `hemopty` 命令，之后可用 `hemopty +update` 更新。\n3. 例如 `hemopty +set theme Bone` 切换主题，`hemopty +list-keybinds` 列出按键绑定。\n4. 源码见 GitHub 仓库 [nathbns/hemopty](https://github.com/nathbns/hemopty)。"
---
