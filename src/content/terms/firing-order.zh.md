---
slug: "firing-order"
term: "Firing Order"
date: "2026-12-24T04:32+08:00"
source: "gh"
score: 0.72
url: "https://github.com/Meenic/firing-order"
locale: "zh"
excerpt: "Firing Order 是一个在终端里运行的发动机声音模拟器，可以驾驶十九种发动机，所有声音都由 C++ 实时合成，不使用任何音频采样或第三方库。"
intro: "**Firing Order** 是 GitHub 用户 Meenic 发布的终端程序。README 开头写道：“Nineteen engines you can drive from your terminal. Every sound is simulated live in C++, with no audio samples and no third-party libraries.”\n\nREADME 说明，程序每秒对每台发动机进行 96,000 次模拟，声音由此产生：每个气缸都有体积、压力、温度和气体质量，气门按曲轴角度开闭，燃油燃烧推动活塞，压力波在排气歧管、消音器和尾管中传播，离合器、变速箱、轮胎和车身则构成发动机的负载。"
explain: "## 十九种发动机\n\n- V 型：Muscle V8、Supercharged V8、Flat-plane V8、Exotic V10、Grand Tourer V12、Grand Prix V10\n- 六缸、五缸和四缸：Air-cooled Flat-six、Turbo Straight-six、Rally Five-cylinder、Hot Hatch Four、Boxer Four Turbo\n- 摩托车和特殊类型：Twin-rotor Rotary、Cruiser V-twin、Superbike Four、Two-stroke Dirt Bike、Fart Engine\n- 重型和航空：Semi-truck Diesel、Radial Aircraft、Fighter-plane V12\n\nREADME 指出，V8 的节奏来自其点火顺序，水平对置发动机的隆隆声来自长度不等的排气歧管；物理模型经过简化，目标是声音可信，而不是工程精度。\n\n## 平台支持\n\n- Windows：64 位 Intel 或 AMD\n- macOS：11 或更高版本，Apple Silicon 或 Intel；程序未经 Apple 签名，首次运行前需执行 `xattr -c firing-order`\n- Linux：x86-64，Ubuntu 22.04 或 Debian 12 及更新版本，需要 ALSA\n\n## 公开信息\n\n- 许可证：MIT\n- README 称代码由 Claude Opus 5.6 根据作者的提示和反馈编写和测试"
usage: "## 适合谁\n\n喜欢汽车和发动机声音的人、终端爱好者，以及想了解程序化音频合成的开发者。\n\n## 如何开始\n\n1. 从 [最新发布页](https://github.com/Meenic/firing-order/releases/latest) 下载对应系统的文件并解压，或按 README 从单个源文件自行构建。\n2. 在程序所在文件夹运行 `./firing-order`（Windows 命令提示符中运行 `firing-order`），终端至少需要 80 x 24。\n3. 用 W 或上方向键加油，S 或下方向键刹车，X / Z 升降档，左右方向键切换发动机，R 录制为 WAV 文件。\n4. 在 Linux 和 macOS 上，建议使用能报告按键释放的终端，例如 kitty、Ghostty 或 foot。\n5. 用 `./firing-order --render 6 v10.wav 30` 可以离线生成某台发动机的声音文件。"
---
