# XHAND1 Pro Tactile Sensor Firmware Update

How to find out which tactile sensor firmware your XHAND1 Pro needs, get the right package and check the result. Read the compatibility section before you flash anything.

This page covers the tactile sensors only. For the communication board and joint boards, see the [SDK & developer manual](https://docs.cloud.robotera.com/en/manuals/XHAND-1-Pro/v1.0/).

## Low-speed and high-speed firmware are not interchangeable

XHAND1 Pro tactile sensors exist in two hardware types, and each type has its own firmware.

<blockquote class="callout">⚠️ <strong>Never install low-speed firmware on a high-speed sensor.</strong> The sensor stops working immediately and cannot be recovered by flashing again. The hand must be returned to RobotEra for recalibration.</blockquote>

| Sensor type | Data update rate | Firmware versions | Install only | Roll back? |
| --- | --- | --- | --- | --- |
| **Low-speed** | Below 80 Hz | V1.x.x, except V1.4.42 | Low-speed V1.x.x packages (current: V1.4.43) | Yes, to another low-speed V1.x.x package |
| **High-speed** | 80 Hz or above | V2.x.x, or factory version V1.4.42 | High-speed V2.x.x packages (current: V2.0.1) | Never to a V1.x.x package |

- **The type is fixed by the hardware.** Flashing cannot turn a low-speed sensor into a high-speed one.
- **A version starting with V1 does not always mean low-speed.** Some high-speed sensors shipped with V1.4.42. Their next version is V2.x.x, not a later V1.4.x.
- **The part number (PN) does not tell you the type.** High-speed sensors already shipped carry the same PN as low-speed ones.

## Update steps

### 1. Update XHAND Studio and the SDK first

| Software | Minimum version |
| --- | --- |
| XHAND Studio (host software for Ubuntu) | V1.2.53 |
| XHAND1 Pro SDK / driver | 0.1.64 |

When both meet these versions, the software refuses a package that does not match the sensor type. **Do not rely on this protection with older versions**: the wrong firmware may be written anyway.

<blockquote class="callout">⚠️ <strong>Do not use SDK 0.1.63 or earlier to update tactile sensor firmware.</strong> When you request the firmware package, also ask support for XHAND Studio V1.2.53 and SDK 0.1.64, or later.</blockquote>

If an older XHAND Studio offers a tactile sensor update, cancel it and update the software first.

### 2. Identify every sensor

In XHAND Studio, read the firmware version and the data update rate of **each** tactile sensor, then use this table:

| Firmware version | Update rate | Result |
| --- | --- | --- |
| V2.x.x | 80 Hz or above | High-speed |
| V1.4.42 | 80 Hz or above | High-speed |
| Other V1.x.x | Clearly below 80 Hz | Low-speed |
| Any other combination, or a rate close to 80 Hz | — | **Stop** and contact support |

Also stop if the sensors on one hand report different versions. Do not update a single sensor to make them match.

### 3. Request the matching package

Sensor firmware is not available for public download. Email [support@robotera.com](mailto:support@robotera.com) with:

- the serial number (SN) of the hand;
- the firmware version and update rate of every tactile sensor;
- your XHAND Studio and SDK versions.

Support will confirm the sensor type and send you the matching package with its installation instructions. Do not use a package passed on by someone else or meant for another hand.

### 4. Check the package, then install

Before you start, compare the version in the file name with your sensor type:

- **Low-speed sensor:** the file name must contain `v1.`
- **High-speed sensor:** the file name must contain `v2.`

If they do not match, do not install the package. Otherwise follow the instructions supplied with it to update through XHAND Studio or the SDK. Keep the hand powered and connected until the update has finished.

**Never rename a firmware file.** The software identifies the firmware type from the file name only and does not check the contents. Renaming a file defeats the protection, and you cannot recover from the wrong firmware yourself.

### 5. Verify the result

- Every sensor reports the target version.
- The fingertip, finger-pad and palm sensors all return data, with no channel stuck at zero.
- There are no sensor disconnection errors.

## Troubleshooting

| Symptom | Likely cause | What to do |
| --- | --- | --- |
| Readings stay at zero after the update, or the SDK reports sensor error 220 | The sensor is disconnected: wrong firmware type, or a loose sensor cable | Stop flashing and contact support. Say that the problem started after an update |
| A message says the PN or the version does not match | The package is for a different sensor. The software blocked it and wrote nothing | Do not keep retrying or rename the file. Use the matching package, or contact support if you are unsure |
| The update was interrupted and the version looks wrong | Connection lost during the update | Restart the hand and retry **once** with the same package. If it fails again, contact support |
| A high-speed sensor now shows a low-speed version | Low-speed firmware was installed | Do not try to flash it back. Contact support to arrange a return |

When you report a problem, include the SN of the hand, the current version of every sensor and screenshots of the error.

## Related

- [Tactile Sensor Guide](tactile-sensor-en.md)
- [中文版](tactile-firmware.md)
