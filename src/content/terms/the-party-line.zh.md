---
slug: "the-party-line"
term: "The Party Line"
date: "2026-12-24T04:32+08:00"
source: "gh"
score: 0.68
url: "https://github.com/zachurban/The-Party-Line"
locale: "zh"
excerpt: "The Party Line 是一个复古转盘电话硬件项目：藏在电话底座里的 Raspberry Pi Zero 2 W 读取拨号，接通虚构的 1950 年代小镇 Bellweather，镇上的居民是有各自声音、会记住来电的 AI 角色。"
intro: "**The Party Line** 是 GitHub 用户 zachurban 发布的硬件项目。README 介绍：“A vintage rotary phone that calls Bellweather, a small 1950s American town that doesn't exist.”拨 2，餐馆的 Mabel 会接听；拨 4 找酒馆的 Frank；拨 0 找接线员 Dorothy。镇上的居民是有各自声音和观点的 AI 角色，它们会记住你的来电，并在来电之间互相八卦。\n\n藏在底座里的 Raspberry Pi Zero 2 W 读取原来的叉簧和转盘拨号器，播放拨号音，并接通电话。拨号盘下方的电池为其供电，所有部件都装在电话内部。"
explain: "## 工作方式\n\n- Pi 充当接线总机：解码拨号、生成电话音效，并为每次通话打开一个新的会话\n- 当前版本在通话时通过 Wi-Fi 把你的声音发送到 OpenAI Realtime API，由它听取并说话\n- 记忆保存在 Pi 上：通话结束后保存一段简短的加密笔记，而不是录音或文字记录；再次来电时，相关笔记会随角色设定一起发送给 OpenAI\n- 通话中可以打断对方，对方会停下来听\n\n## 拨号对应的角色\n\n- 1：住在电话里的 Cellmate\n- 2：餐馆服务员 Mabel\n- 3：Briggs 警官\n- 4：酒保 Frank\n- 5：深夜电台主持人 Artie\n- 6：管家 Reginald\n- 8：正在吵架的两个角色\n- 9：神秘来电者\n- 0：接线员 Dorothy 朗读号码簿\n\n## 离线方案与声明\n\nREADME 介绍了一个完全离线的 Intel NUC 备用方案，在电话旁的小电脑上运行 Whisper、本地语言模型和 Piper，不需要云服务、账户或网络。README 声明该项目不能替代专业治疗或危机服务，也不是医疗设备；电话无法拨打 911 或 988。许可证为 Apache 2.0。"
usage: "## 适合谁\n\n喜欢复古硬件改造、树莓派项目和 AI 角色互动的创客。\n\n## 如何开始\n\n1. 打开仓库 [zachurban/The-Party-Line](https://github.com/zachurban/The-Party-Line)，阅读 README 中的零件清单，包括转盘电话、Raspberry Pi Zero 2 W、USB 听筒和 OpenAI API key。\n2. 按接线表用 WAGO 连接器连接叉簧和拨号器，接线时断电。\n3. 用 Raspberry Pi Imager 写入 Raspberry Pi OS Lite 并配置 Wi-Fi；Pi Zero 2 W 只支持 2.4 GHz Wi-Fi。\n4. 通过 SSH 连接 Pi，克隆仓库并运行 `./scripts/pi_install.sh`，再用 `sudo systemctl enable --now cellmate-pi` 启动服务。\n5. 完整说明和故障排查见仓库中的 docs/PI.md。"
---
