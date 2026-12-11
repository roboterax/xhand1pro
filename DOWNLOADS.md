# Downloads — XHAND1 Pro

[SDK](#sdk) · [Firmware](#firmware) · [URDF & simulation](#urdf--simulation) · [Datasheets](#datasheets) · [CAD & mounting](#cad--mounting) · [Software from support](#software-from-support)

## SDK

The XHAND1 Pro SDK is provided by support. It includes a C / C++ / C# library and Python packages for Ubuntu 20.04, 22.04 and 24.04 on x86_64 and ARM64. Email [support@robotera.com](mailto:support@robotera.com) with your Ubuntu version, CPU type and Python version.

- [SDK & developer manual (English)](https://docs.cloud.robotera.com/en/manuals/XHAND-1-Pro/v1.0/)
- [SDK 使用说明（中文）](https://docs.cloud.robotera.com/manuals/XHAND-1-Pro/v1.0/)

## Firmware

**Tactile sensor firmware** is provided by support, not as a public download, because low-speed and high-speed sensors need different packages. Installing low-speed firmware on a high-speed sensor disables it, and it must be returned for recalibration. The update needs XHAND Studio V1.2.53 and SDK 0.1.64 or later; **do not use SDK 0.1.63 or earlier for it**. Read the [tactile sensor firmware update guide](documents/tactile-firmware-en.md) ([中文](documents/tactile-firmware.md)) before updating.

## URDF & simulation

<p><img src="media/sim.webp" alt="XHAND1 Pro URDF in simulation" width="560"></p>

| File | Version | License | Contents |
| --- | --- | --- | --- |
| [XHAND1Pro_URDF.zip](downloads/XHAND1Pro_URDF.zip) | V1.1 (2026-07-07) | MIT | Left and right URDF (21 revolute joints, fingertip tactile links), STL meshes, ROS 1 description packages |

Tactile sensor layout and point coordinates: [tactile sensor guide](documents/tactile-sensor-en.md) ([中文](documents/tactile-sensor.md)).

## Datasheets

- [XHAND1Pro_datasheet_en.pdf](downloads/XHAND1Pro_datasheet_en.pdf) — English (2.9 MB)
- [XHAND1Pro_datasheet_cn.pdf](downloads/XHAND1Pro_datasheet_cn.pdf) — 中文 (2.9 MB)

## CAD & mounting

[Flange & mounting drawings](documents/flange-drawings-en.md) ([中文](documents/flange-drawings.md)) — STEP / PDF / STL adapters for Franka, UR5/UR3, xArm (0° / 90°), Realman and Unitree G1, plus a handheld grip. XHAND1 and XHAND1 Pro share the same wrist flange. One-click download: [XHAND_flange_drawings.zip](downloads/XHAND_flange_drawings.zip).

## Software from support

MANUS Pro / MANUS Pro Haptic teleoperation is pre-integrated; contact [support@robotera.com](mailto:support@robotera.com) for the software and license.
