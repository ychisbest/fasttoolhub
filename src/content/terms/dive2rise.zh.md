---
slug: "dive2rise"
term: "Dive2Rise"
date: "2026-12-28T12:32+08:00"
source: "x"
score: 0.88
url: "https://x.com/loopandbuild/status/2136149270906499534"
locale: "zh"
excerpt: "OpenDriveLab 开源了 Dive2Rise：一个 Booster K1 人形机器人守门员，会扑向手抛的球、重新站起来，并交还给行走控制。"
intro: "**Dive2Rise** 是一个面向 Booster K1 人形机器人的守门员项目：机器人扑向手抛的球，重新站起来，然后准备迎接下一次射门。项目由清华大学、香港大学和 Booster Robotics 的研究者完成，代码仓库为 [github.com/OpenDriveLab/Dive2Rise](https://github.com/OpenDriveLab/Dive2Rise)，论文为 [arXiv 2612.35238](https://arxiv.org/abs/2612.35238)。2026 年 12 月 25 日（北京时间），X 用户 @loopandbuild 介绍：“OpenDriveLab open-sourced Dive2Rise: a Booster K1 humanoid goalkeeper that dives for hand-thrown balls, gets back up, and hands over to walking. No motion capture, no camera in the loop.”\n\n仓库标题为 “From Dive to Rise: Motion-Driven Humanoid Goalkeeping with Diving Saves and Whole-Body Recovery”。仓库说明，球由人手抛出，只由球门后方的 LiDAR 追踪，所有策略都在机器人上运行。"
explain: "## 工作原理\n\n- **感知**：球门后方的 JT128 LiDAR 追踪球和机器人身上的三个反光标记，其余计算在 K1 的机载 CPU 上完成。\n- **判断出手**：用弹道卡方检验检测球离开投掷者手的时刻，之后才用卡尔曼滤波预测球穿过扑救平面的位置。帖子称，如果把球在手中的加速阶段也纳入滤波，误差可能达到数米；等待出手大约花费 90 毫秒。\n- **扑救策略**：使用 PPO 训练，并加入来自人类守门员扑救动作的对抗运动先验，允许机器人摔倒。策略只读取 IMU、关节、上一次动作和预测的穿越点。\n- **起身策略**：一个只依赖传感器的 DAgger 学生策略，模仿一个拥有特权信息的跟踪教师；教师用六段人类起身动作片段训练。运动匹配会根据扑救结束时的姿态选择片段和起始帧。\n- **回到门前**：在真机上交还给厂商的行走控制器。\n\n## 结果与限制\n\n帖子称，在真实手抛球测试中扑救率“超过 70%”，投掷距离 3 到 4 米，在一个室内测试场地进行，但没有给出具体次数。真实投掷中，出手检测的中位时间是首次自由飞行点之后 100 毫秒，约在球到达平面前 0.6 秒；穿越点预测的中位误差在到达平面前 0.4 秒时为 8.6 厘米，前 0.2 秒时为 4.5 厘米。\n\n帖子列出的限制包括：球必须是逆反射材料并处于固定 LiDAR 的视野内，因此没有处理被球员遮挡的情况；飞向远端角落的高球大多够不到；侧躺起身是最弱的情况；仿真中的接近完美数字（400 次射门只失 1 球）来自仿真而非真机。帖子还提到，回放四次真实扑救的指令后发现，真实手臂到达目标比仿真晚 40 到 100 毫秒，腿部约晚 20 毫秒；加入随机动作延迟等参数微调后，在按该延迟校准的仿真中，每 200 次射门的失球从 21–25 个降到 0–1 个。\n\n## 开源内容\n\n仓库包含训练代码、训练好的检查点和 ONNX 导出、机载程序、带机器人标记定位的 LiDAR 球追踪链路，以及一个运行相同策略的交互式浏览器演示。"
usage: "## 适合谁\n\n研究人形机器人运动控制、强化学习 sim-to-real 迁移和全身起身动作的研究者与开发者。\n\n## 如何了解\n\n1. 阅读论文 [arXiv 2612.35238](https://arxiv.org/abs/2612.35238)。\n2. 打开 [GitHub 仓库](https://github.com/OpenDriveLab/Dive2Rise)，查看训练代码、检查点和 ONNX 导出。\n3. 试用仓库提供的浏览器演示，观察扑救、起身和回到门前的过程。\n4. 复现时注意帖子列出的限制，例如需要逆反射球和固定 LiDAR。"
---
