# XHAND1 Pro

XHAND1 Pro is a 21-DoF, fully backdrivable dexterous hand by RobotEra with full-palm tactile sensing — 18 tactile sensors across the fingertips, finger pads and palm, plus proximity sensing. This repository collects its specifications, URDF models, SDK manuals and application guides.

[Project page](https://roboterax.github.io/xhand1pro/) · [SDK manual](https://docs.cloud.robotera.com/en/manuals/XHAND-1-Pro/v1.0/) · **[Downloads](DOWNLOADS.md)** (URDF · datasheet · CAD) · **[Purchase inquiry](https://www.robotera.com/en/#/purchase)**

<p align="center"><img src="media/pro-front.webp" alt="XHAND1 Pro — front view" width="300"> <img src="media/pro-launch-hero.webp" alt="XHAND1 Pro with full-palm tactile sensing" width="240"></p>

## Highlights

- **21 active DoF, all backdrivable.** Every joint can be driven and back-driven, with 1000 Hz communication across all 21 joints.
- **Full-palm tactile sensing.** 5 fingertip, 10 finger-pad and 3 palm sensors; 3-D force at the fingertips, 0.1–25 N range at 0.01 N resolution, and 10 mm non-contact proximity detection.
- **Large workspace.** 160 mm maximum grasp diameter in a 0.884 kg hand.
- **Ready for learning pipelines.** URDF for both hands, open-source [tactile simulation](documents/simulation-en.md) for Isaac Sim / Isaac Lab and pre-integrated MANUS teleoperation.

## Specifications

| Item | Value |
| --- | --- |
| **Hardware** | |
| Weight | 0.884 kg |
| Dimensions (L × W × T) | 210 × 102 × 44 mm |
| Active DoF | 21 (fully backdrivable) |
| Max grasp diameter | 160 mm |
| Fingertip force | 15 N* |
| Open / close repetition | > 5 Hz |
| Repeat positioning accuracy | Pitch joint ±0.1 mm · lateral joint ±0.2 mm |
| Backlash | Single joint < ±0.25 mm · full finger < ±1.5 mm |
| Voltage range | 24–72 V (wide input) |
| Lifetime | > 200,000 cycles with load |
| **Tactile sensors** | |
| Allocation | Fingertip × 5 · finger pad × 10 · palm × 3 |
| Sensing dimensions | Fingertip: 3-D force · others: 1-D |
| Detection range | 0.1–25 N, resolution 0.01 N |
| Proximity sensing | 10 mm |
| **Software** | |
| Control modes | MIT mode · zero-force mode · position control |
| Communication frequency | 1000 Hz × 21 joints |
| GUI | Real-time full-palm tactile display · dynamic URDF |
| Teleoperation | MANUS Pro Haptic / MANUS Pro (pre-integrated, bundle available) |
| Tactile simulation | Isaac Lab |
| Communication protocol | EtherCAT · RS485 · CAN FD (upon request) |

<p class="note">* Measured with a clenched fist. Source: <a href="documents/spec-en.md">XHAND 1 Pro Short SPEC</a> (<a href="documents/spec-cn.md">中文</a>).</p>

## Documentation

| Document | English | 中文 |
| --- | --- | --- |
| **SDK & developer manual** — interfaces, protocols, control modes, firmware | [Web manual](https://docs.cloud.robotera.com/en/manuals/XHAND-1-Pro/v1.0/) | [网页版](https://docs.cloud.robotera.com/manuals/XHAND-1-Pro/v1.0/) |
| **Short SPEC** — key specifications | [Short SPEC](documents/spec-en.md) | [短版 SPEC](documents/spec-cn.md) |
| **FAQ** — tactile data, temperature thresholds, wiring, maintenance | [FAQ](documents/faq-en.md) | [常见问题](documents/faq.md) |
| **Tactile sensor guide** — principle, sensor layout, data fields, 3-D force conversion | [Tactile Sensor Guide](documents/tactile-sensor-en.md) | [触觉传感器说明](documents/tactile-sensor.md) |
| **Tactile sensor firmware update** — low-speed / high-speed compatibility, update steps, troubleshooting | [Firmware Update](documents/tactile-firmware-en.md) | [固件升级](documents/tactile-firmware.md) |
| **Simulation & sim-to-real** — open-source tactile sensor simulation by Tashan (Isaac Sim), in-hand rotation sim-to-real, RL-assisted teleoperation | [Simulation](documents/simulation-en.md) | [仿真与 Sim-to-Real](documents/simulation.md) |
| **RL in-hand rotation** — sim-to-real reinforcement learning case study | [In-Hand Object Rotation](documents/inhand-rotation-en.md) | [手内物体旋转](documents/inhand-rotation.md) |
| **Flange & mounting drawings** — robot-arm adapters (Franka, UR, xArm, Realman, Unitree G1), shared by XHAND1 and XHAND1 Pro | [Drawings](documents/flange-drawings-en.md) · [ZIP](downloads/XHAND_flange_drawings.zip) | [法兰图纸](documents/flange-drawings.md) |

## Research highlights

### In-hand object rotation — sim-to-real reinforcement learning

<p><a href="documents/inhand-rotation-en.md"><img src="media/research/inhand-rotation-real.gif" alt="XHAND1 Pro rotating a cylinder in hand on the real robot" width="168"> <img src="media/research/inhand-rotation-pipeline.webp" alt="Pipeline: domain-randomized teacher (PPO) in Isaac Sim, distilled into a touch-only student policy deployed zero-shot on XHAND1 Pro" width="452"></a></p>

**RobotEra.** A 21-DoF XHAND1 Pro learns to keep a cylinder turning in the palm — trained with PPO across 20,480 domain-randomized environments in NVIDIA Isaac Sim, distilled into a student that uses only joint angles and five fingertip forces, and deployed **zero-shot** on the real hand: no camera, no fine-tuning, CPU-only at 20 Hz, 360° rotation for 2+ minutes and objects of Ø32–48 mm.

[Case study & video](documents/inhand-rotation-en.md) · [中文](documents/inhand-rotation.md)

<p><a href="documents/simulation-en.md#sim-to-real-in-hand-cylinder-rotation"><img src="media/simulation/rotate-objects.webp" alt="The same policy rotating a cylinder, a tapered cup, a large spray bottle, an irregular bottle, a deformable water bottle, and rotating with the palm facing down" width="620"></a></p>

The same policy also turns cups, bottles and deformable objects, and keeps rotating with the palm facing down — [videos](documents/simulation-en.md#sim-to-real-in-hand-cylinder-rotation). **Code coming soon.**

### RL-assisted teleoperation — steering in-hand rotation with a data glove

<p><a href="documents/simulation-en.md#rl-assisted-teleoperation"><img src="media/simulation/rl-assisted-teleop.webp" alt="An operator wearing a data glove steers XHAND1 Pro to rotate a bottle in hand" width="200"></a></p>

**RobotEra.** The operator gives only intent — direction, speed, stop — through a data glove, and a policy learned from the simulation-trained rotation experts generates all 21 finger motions. Commands that would drop the object are not executed. Running on XHAND1 Pro and on the RobotEra M7 humanoid. [Overview & video](documents/simulation-en.md#rl-assisted-teleoperation) · [中文](documents/simulation.md#强化学习辅助遥操作)

XHAND1 Pro has also been used in cross-embodiment grasping research such as T(R,O) Grasp++ ([arXiv 2610.25410](https://arxiv.org/abs/2610.25410)); see the [XHAND research guide](https://roboterax.github.io/xhand1/pages/research-guide-en.html) for published work across the XHAND family.

## Downloads

URDF V1.1, datasheets and CAD files are on the **[Downloads page](DOWNLOADS.md)**. The SDK is provided by support: email [support@robotera.com](mailto:support@robotera.com). XHAND1 Pro uses the same wrist flange as XHAND1 — see [flange & mounting drawings](documents/flange-drawings-en.md).

## Gallery

<p align="center">
<img src="media/pro-front-view.webp" alt="Front view" width="200">
<img src="media/pro-front-back.webp" alt="Palm and back" width="200">
<img src="media/pro-open-180.webp" alt="Thumb opened 180°" width="200">
</p>

<p align="center">
<img src="media/pro-holding-object.webp" alt="Holding an object" width="200">
<img src="media/pro-pointing.webp" alt="Pointing gesture" width="300">
</p>

## License

The URDF models, STL meshes and accompanying ROS package files are distributed under the MIT License — see the `LICENSE` file inside the URDF package; every file carries an SPDX license identifier ([REUSE](https://reuse.software/)-compliant). The SDK is provided by support under its own license terms. Documentation, product images and datasheets © Beijing Xingdongjiyuan Co. Ltd. (RobotEra); all rights reserved.

## Contact

**Sales:** [inquiry form](https://www.robotera.com/en/#/purchase) · **General inquiries:** [MKT@robotera.com](mailto:MKT@robotera.com) · **Technical support:** [support@robotera.com](mailto:support@robotera.com) · **Research collaboration:** [research@robotera.com](mailto:research@robotera.com)

[RobotEra on GitHub](https://github.com/roboterax) · [RobotEra website](https://www.robotera.com/) · Also see [XHAND1](https://github.com/roboterax/xhand1) · [XHAND1 Pro-U](https://github.com/roboterax/xhand1-pro-u)
