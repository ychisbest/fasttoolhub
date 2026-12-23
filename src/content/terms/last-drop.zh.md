---
slug: "last-drop"
term: "Last Drop"
date: "2026-12-24T04:32+08:00"
source: "gh"
score: 0.62
url: "https://github.com/1kleos1/Last-Drop"
locale: "zh"
excerpt: "Last Drop 是一个恶搞风格的开源项目，把小便后残留最后一滴的问题当作程序 bug，用流体模拟和 1,000 个虚拟男性进行测试，并附带网页小游戏和数据。"
intro: "**Last Drop** 是 GitHub 用户 1kleos1 发布的项目。README 开头写道：“You finish. You shake. You zip up. Then the last drop arrives, in your boxers.”接着说：“We treated it as a production bug: a fluid simulation, 1,000 virtual men, a root cause and a patch.”\n\nREADME 用类似代码 diff 的形式给出“修补”：把 `shake(8)` 换成等待三秒、从阴囊后方三指处向前滑动两次，再轻抖三次。README 称相关短片在 X 上大约一天多的时间获得了 1,400 万次观看。"
explain: "## 根本原因\n\nREADME 解释，这条管道有一个像水槽下方存水弯一样的 U 形弯曲。重力会排空越过弯顶的部分，其余部分需要向上流动，因此会留下。本应由一块肌肉把它挤出，当这块肌肉反应迟缓或无力时，就会残留。抖动作用在错误的一端：弯曲处固定在骨盆上，而末端不是。\n\n## 模拟结果\n\nREADME 用 1,000 个虚拟男性测试了各种方法，残留滴数取中位数：\n\n- 抖动 8 次：23 滴，867 人仍“湿”\n- 滑动 1 次：10 滴，495 人\n- 滑动 2 次：7 滴，347 人\n- 弯腰 30°：7 滴，282 人\n\nREADME 也列出了已知问题：模拟人群中很多人肌肉较弱，管道被设定为坚硬且始终张开，没有真人参与测试。\n\n## 现实依据\n\nREADME 指出，这种滑动方法称为 urethral milking，并非新方法，短片改编自英国 NHS 的资料，NICE 也建议向有此问题的男性教授该方法。README 声明这是一个包含真实物理的物理玩笑，不是医疗建议。代码采用 MIT 许可证。"
usage: "## 适合谁\n\n对流体模拟、趣味科普和开源恶搞项目感兴趣的读者。\n\n## 如何开始\n\n1. 打开仓库 [1kleos1/Last-Drop](https://github.com/1kleos1/Last-Drop) 阅读 README 和图表。\n2. 在浏览器中打开[网页小游戏](https://1kleos1.github.io/Last-Drop/)。\n3. 在终端中运行：克隆仓库后执行 `make`，再用 `./lastdrop --shake 8` 观看抖动失败的过程。\n4. 用 `./study out` 运行全部 20,754 次模拟，README 称大约需要 10 分钟。"
---
