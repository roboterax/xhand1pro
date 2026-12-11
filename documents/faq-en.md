# XHAND 1 Pro FAQ (EN)

**XHAND 1 Pro Frequently Asked Questions (FAQ)**

## 1. Product Basics

**[Q] What is the sampling rate of the Pro hand's tactile data?**

[A] The tactile communication rate is 100 Hz.

**[Q] What are the units and physical meaning of first_ydds_tf_dir and second_ydds_tf_dir?**

[A] The unit is degrees. Physically, the value is the direction of the resultant tangential force.

**[Q] Does first_ydds_tf_dir = 65535 (0xFFFF) mean invalid / no direction?**

[A] Yes. 65535 (0xFFFF) means invalid / no direction.

**[Q] Where are the First and Second YDDS units physically located on the fingertip? Why are they split into "first" and "second", and how do I tell them apart?**

[A] Each fingertip has two sensing units. Based on the multi-point 3-D force principle, splitting them increases the sensing area while avoiding the consistency and stability problems caused by position coupling. One unit sits in the upper part of the fingertip and the other in the lower part; see the structure diagram in the user manual.

**[Q] What is the complete physical definition of each channel in channel_data[0..10]?**

[A] Each value in channel_data is the ADC reading of one physical measurement point. The raw data is dimensionless.

**[Q] What is the physical unit of sprox_data, and can it be converted to a distance in mm? What is the sensing principle?**

[A] The reading is raw, dimensionless data. The proximity sensor is capacitive, so different objects produce different readings and the value cannot be normalized to a distance.

**[Q] The single-joint maximum speed is specified as ≥ 400°/s. What is the actual maximum speed of each joint?**

[A] It depends on the joint and the operating conditions. Pitch joints reach about 480–500°/s and lateral (abduction) joints about 380°/s. Motion in the direction of gravity is faster.

**[Q] What data type is stored in the registers?**

[A] Register values are float, 4 bytes each.

## 2. Installation and Debugging

**[Q] Can one EtherCAT setup control two Pro hands? How should the hardware be connected?**

[A] Yes. Control both hands from the same computer through an EtherCAT coupler.

**[Q] What temperature threshold does RobotEra recommend for the Pro hand?**

[A] We recommend not exceeding 90 °C.

**[Q] How do I adjust the temperature thresholds?**

[A] The SDK provides a command for setting the temperature thresholds. The thresholds must be set again after every power-up.

`sudo python3 green_hand_test.py -d /dev/ttyUSB0 -f set joint temp -j 0 --low-temp <low_threshold> --high-temp <high_threshold>`

**[Q] There is a low and a high temperature threshold: as temperature rises the low threshold triggers first, then the high one; as it falls, the high one clears first, then the low one. What happens in each case? When I raise the high threshold, do I also need to adjust the low threshold?**

[A]

1. Rising temperature: when the low threshold is reached, output torque starts to be limited; when the high threshold is reached, torque output stops.
2. Falling temperature: the torque limit starts to be relaxed and returns to 100% once the temperature drops below the low threshold. The alarm clears only at 60 °C, giving a 5 °C recovery band.
3. Raising the high threshold does not require changing the low threshold, but the high threshold must not be lower than the low threshold.

**[Q] Which registers hold the temperature thresholds?**

[A] Low threshold: register 0x68. High threshold: register 0x69. Each joint must be set individually, and the values must be written with command 0x16 after every power-up.

## 3. Daily Use and Operation

**[Q] What should be avoided in daily use?**

[A] Do not plug or unplug cables while powered. Do not grasp beyond the rated load. Do not pry objects with the fingertip shells. Avoid holding full force for long periods. Return the hand to zero and power off when finished.

## 4. Troubleshooting

| **No.** | **Symptom** | **Possible cause** | **Checks** | **Solution** |
|-|-|-|-|-|
| 1 | No communication / offline | Loose cable, damaged adapter cable, wrong port configuration | Reconnect the cable → swap in a known-good cable → check port and baud-rate settings | Reconnect or replace the cable; correct the configuration |

## 5. Maintenance

**[Q] What routine maintenance is required?**

[A] Before each use, check the joints for foreign objects and make sure the debug cable connector is in good condition.
