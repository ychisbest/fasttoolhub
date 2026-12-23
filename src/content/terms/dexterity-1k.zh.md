---
slug: "dexterity-1k"
term: "Dexterity 1K"
date: "2026-12-24T04:32+08:00"
source: "x"
score: 0.85
url: "https://x.com/PalatialSim/status/2135815130386710879"
locale: "zh"
excerpt: "Dexterity 1K 是 Palatial 与 Origami Robotics 联合推出的灵巧操作数据集，包含日常物体及其仿真版本和人们使用这些物体的交互数据。"
intro: "**Dexterity 1K** 是 Palatial 与 Origami Robotics 联合发布的灵巧操作数据集。Palatial 在 X 上写道，机器人数据采集的“圣杯”是一个能够捕捉灵巧任务并在仿真中忠实回放的系统，并称 Dexterity 1K 是“the first sim and real dexterous manipulation dataset”。\n\nPalatial 的博客介绍，在过去几个月里，团队与 Origami Robotics 合作构建了 Dexterity 1K，这是一个由日常物体以及人们使用这些物体的交互数据组成的数据集。Palatial 负责构建每个物体的仿真版本，Origami 则使用其 S1 数据手套采集交互。"
explain: "## 为什么需要它\n\n博客解释，要让这些采集数据可用于训练，手和物体必须对齐：如果仿真中的订书机比实物略窄，记录下来的手指会在接触前就停下；如果略宽，手指会穿过表面。\n\n两家团队进行了多轮迭代：Origami 记录交互后反馈真实与仿真之间的差距，Palatial 据此改进资产。博客称，这一过程形成了他们称为“evaluation grade”（评估级）的新资产类别所依据的标准。\n\n## 评估级资产的标准\n\n- 尺寸：大小和形状与实物测量一致，而不是依据商品页面\n- 关节：每个可动部件的运动方式和范围与实物相同\n- 外观：标签、标志和标记位置正确\n- 物理：重量、摩擦和关节受力基于对实物的测量\n\n博客还介绍了测量流程：用深度视频和结构光获取形状，测量摩擦、力和扭矩。\n\n## 数据集规模\n\n- 包含 105 个日常物体，例如夹子、镊子、USB 集线器和密码锁\n- 可按交互类型筛选，例如卡扣、铰链、对齐插入和工具使用\n- 其中 10 个物体现在可以下载，其余可按需申请\n\n## 已知差距\n\n博客指出，录制数据仍需经过训练步骤才能在物理仿真下使用，接触求解可能会让表面轻微互相穿入，柔性材料和指尖形变也尚未完全捕捉。"
usage: "## 适合谁\n\n研究灵巧操作、仿真到真实迁移和机器人训练数据的研究者与工程师。\n\n## 如何开始\n\n1. 阅读发布帖中链接的[方法说明](https://palatial.cloud/updates/origami-dexterity-1k/)。\n2. 打开发布帖中链接的[样本库](https://library.palatial.cloud/collections/origami)浏览可下载的物体。\n3. 如需其余物体，按博客说明通过申请获取。"
---
