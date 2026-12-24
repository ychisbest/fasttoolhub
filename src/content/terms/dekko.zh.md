---
slug: "dekko"
term: "Dekko"
date: "2026-12-24T20:32+08:00"
source: "gh"
score: 0.7
url: "https://github.com/Aryan-Techie/phonebox-dekko"
locale: "zh"
excerpt: "Dekko 是 PhoneBox 的开源附加组件：把闲置的旧 Android 手机变成 Mac 或 Linux 电脑的触控面板，用来一眼查看和操作应用、任务、音乐和常用控制，免费、无需账号和服务器。"
intro: "**Dekko** 是一个开源项目，GitHub 仓库为 [Aryan-Techie/phonebox-dekko](https://github.com/Aryan-Techie/phonebox-dekko)，主页为 [dekko.aroice.in](https://dekko.aroice.in/)。仓库简介是 “Turn the old Android phone in your drawer into a calm touch panel for your Mac or Linux PC. An add-on for PhoneBox.”（把抽屉里的旧 Android 手机变成 Mac 或 Linux 电脑的安静触控面板。PhoneBox 的附加组件。）\n\nREADME 标题为 “Dekko — Your computer at a glance.”（Dekko——一眼看遍你的电脑。）并解释名字来源：“Dekko is British slang for a quick look, from the Hindi dekho.”（Dekko 是英国俚语，意为“看一眼”，源自印地语 dekho。）它是开源桌面面板 [PhoneBox](https://github.com/ersinkoc/phonebox) 的附加组件：PhoneBox 负责连接手机和电脑，Dekko 提供自己的页面、一个小型电脑端辅助程序和安装器。"
explain: "## 界面\n\n中间是快捷方式页，左右分别是任务和音乐，上方下滑是控制页，下方上滑是待机页：\n\n- **快捷方式**：显示电脑上的应用和网站及其图标，点按打开或置前，长按退出应用或关闭网站；图块也可以运行自定义命令、Apple 快捷指令或打开文件夹。\n- **控制**：音量、声音输出、电池、处理器、内存、存储和网络，以及勿扰、截图、录屏、锁定、关闭屏幕和睡眠。\n- **待机**：锁定电脑或上滑时显示时钟、天气、接下来的会议（带加入按钮）、正在播放的音乐和语录。\n- **任务**：可选显示 Todoist 的 Today 和 Inbox。\n- **音乐**：封面、同色系背景和同步歌词，音乐开始时自动打开（视频除外）。\n- **弹窗**：AI 编码会话结束或会议即将开始时显示小提示。\n\n## 平台与限制\n\n- Mac 需要 macOS 14 或更高版本（录屏需要 15）以及 Apple 命令行工具。\n- Linux 需要 systemd、Python 3.9 以上和 `pactl`；完整支持 Hyprland（包括 Omarchy）和 Sway。\n- 仅支持横屏；只支持 PhoneBox 0.13；Windows 暂不支持。\n\n## 隐私\n\nREADME 称默认情况下只有打开歌词时会向 lrclib.net 请求歌词；其他联网功能默认关闭，没有账号、服务器和统计。许可证为 MIT。"
usage: "## 适合谁\n\n有闲置 Android 手机，想把它当作 Mac 或 Linux 桌面辅助屏的用户。\n\n## 如何安装\n\n1. 在电脑和手机上安装 PhoneBox 并把两者连接起来。\n2. 获取 Dekko：`curl -fsSL https://raw.githubusercontent.com/Aryan-Techie/phonebox-dekko/main/install.sh | bash`。\n3. 在自动打开的浏览器页面中选择应用和网站，点击 Apply。\n4. 没有手机也可以在浏览器或用 `dekko demo` 试用演示。\n5. 卸载用 `dekko uninstall`，会把 PhoneBox 恢复原样。"
---
