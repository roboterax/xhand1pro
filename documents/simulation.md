# XHAND1 Pro 仿真与 Sim-to-Real

XHAND1 Pro 目前有 Tashan 开发的开源触觉传感器仿真库，以及 RobotEra 自己完成的两项 sim-to-real 工作：强化学习手内旋转，以及在它基础上实现的强化学习辅助遥操作。信息核对日期：2026-12-19。

| 内容 | 位置 | 状态 |
| --- | --- | --- |
| URDF（左右手） | [下载页](../DOWNLOADS.md) | 可下载 |
| 触觉传感器仿真（指尖与指腹），Isaac Sim / Isaac Lab | [xhand1pro-tactile-sim](https://github.com/roboterax/xhand1pro-tactile-sim)，Tashan 开发，Apache-2.0 | **已开源** |
| 手内圆柱体旋转：Isaac Sim 训练，零样本部署到真机 | [本页下文](#sim-to-real手内圆柱体旋转)与[案例介绍](inhand-rotation.md) | sim-to-real 已完成，**代码即将开源** |
| 强化学习辅助遥操作：用数据手套指挥手内旋转 | [本页下文](#强化学习辅助遥操作) | 已在真机运行，只公开概述 |

## 触觉传感器仿真（Tashan）

[xhand1pro-tactile-sim](https://github.com/roboterax/xhand1pro-tactile-sim) 在 NVIDIA Isaac Sim 中仿真 XHAND1 Pro 的触觉传感器。传感器模型和仿真库由触觉传感器供应商 **Tashan** 开发并提供，XHAND1 Pro 集成由 RobotEra 维护。

![XHAND1 Pro 触觉仿真（Isaac Sim）](images/simulation/xdtactisim-preview.jpg)

| 模组 | 位置 | 仿真输出 |
| --- | --- | --- |
| 指尖传感器 TS-F-B | 5 个指尖 | 12 通道：接近觉；二维力；三维力（法向力、切向力、切向力方向 0–359°）；6 路原始电容值 |
| 指腹传感器 TS-M-XD | 手指与手掌触觉垫 | 20 通道：10 路法向力；10 路原始电容值 |

- 左右手模型均已装好传感器，基于官方 XHAND1 Pro URDF V1.1，在 Isaac Lab 中直接从 URDF 加载。
- 环境要求：Isaac Sim 4.5.0 和 Isaac Lab。
- 示例脚本可读取双手、单手或指定手指的触觉数据。

```bash
git clone https://github.com/roboterax/xhand1pro-tactile-sim.git XdTactiSim
conda activate env_isaaclab
python XdTactiSim/tactile_demo_xhand1pro.py                # 双手
python XdTactiSim/tactile_demo_xhand1pro.py --hand left    # 只加载左手
```

关节控制、触觉垫命名和读取方法见仓库里的[集成说明](https://github.com/roboterax/xhand1pro-tactile-sim/blob/main/docs/XHAND1Pro_Integration_CN.md)。

## Sim-to-Real：手内圆柱体旋转

RobotEra 已在仿真中训练 XHAND1 Pro 让圆柱体在掌中持续旋转，并把策略**零样本**迁移到真机：

![XHAND1 Pro 真机手内旋转圆柱体](../media/research/inhand-rotation-real.gif)

- 训练：在 NVIDIA Isaac Sim / Isaac Lab 中用 20,480 个域随机化环境训练 PPO 教师策略，再蒸馏成学生策略。
- 真机输入：只用 21 个关节角、21 个目标角和 5 个指尖接触力，不用相机和动捕。
- 效果：360° 连续旋转 2 分钟以上不掉落；一个策略覆盖 Ø32–48 mm 的圆柱体；普通 CPU 20 Hz 运行，无需微调。

同一个策略在真机上转不同物体（视频无声）：

| 圆柱体 | 锥形杯 | 大号喷雾瓶 |
| --- | --- | --- |
| 🎬 [圆柱体，38 秒](../media/simulation/rotate-cylinder.mp4) | 🎬 [锥形杯，6 秒](../media/simulation/rotate-tapered-cup.mp4) | 🎬 [大号喷雾瓶，8 秒](../media/simulation/rotate-large-bottle.mp4) |
| **不规则瓶子** | **可形变矿泉水瓶** | **手心朝下** |
| 🎬 [不规则瓶子，12 秒](../media/simulation/rotate-irregular-bottle.mp4) | 🎬 [可形变矿泉水瓶，20 秒](../media/simulation/rotate-deformable-bottle.mp4) | 🎬 [手心朝下，30 秒](../media/simulation/rotate-palm-down.mp4) |

**训练和部署代码即将开源。**在此之前，可以看[案例介绍](inhand-rotation.md)（[English](inhand-rotation-en.md)），里面详细介绍了方法、域随机化、奖励设计和部署。

## 强化学习辅助遥操作

手内操作一直很难直接遥操作。把操作者的手指关节映射到机器手上，一接触物体就容易出问题，因为人手和机器手的运动学结构不同。强化学习策略能稳定地转动物体，但只会按自己固定的方式转：操作者不能指定方向、快慢，也不能让它停下。

强化学习辅助遥操作把两者结合起来。操作者戴数据手套，只给出**意图**：往哪个方向转、转多快、什么时候停。21 个手指关节的具体动作由一个策略生成，这个策略学自仿真中训练的手内旋转专家，所以机器手在听从操作者的同时，保留了专家策略稳定的倒手动作。

🎬 [XHAND1 Pro 强化学习辅助遥操作，81 秒](../media/simulation/rl-assisted-teleop.mp4)

- **可指挥。**操作者用自然的手指动作控制方向（顺时针或逆时针）、快慢和启停；转向识别正确率 96%，操作者手指停下后，机器手 1 秒内停住。
- **安全优先。**手套从不直接控制任何一个手指关节。会让物体掉落的指令（例如张开手）不会被执行；任何退出方式都保持当前抓握，松开物体永远由操作者明确决定。
- **真机运行。**已在单手支架上的 XHAND1 Pro 和 RobotEra M7 半身机器人上运行，物体包括螺丝刀和饮料瓶；推理在 CPU 上实时运行。
- **方法来源。**思路参考 [DexterityGen](https://zhaohengyin.github.io/dexteritygen/)（UC Berkeley，2025）：用强化学习训练出的技能先验，在运行时由人的意图引导。

本节只做概述。这项工作的训练数据、模型、参数和代码不公开；如需科研或商业合作，请通过[项目主页](https://roboterax.github.io/xhand1pro/)联系 RobotEra。

## 相关资源

- XHAND1 的仿真资源（DexScrew 环境、执行器与指尖材料参数）：[XHAND1 仿真与 Sim-to-Real](https://roboterax.github.io/xhand1/pages/simulation.html)
- [触觉传感器说明](tactile-sensor.md)
