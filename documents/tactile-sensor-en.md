# XHAND 1 Pro Tactile Sensor Guide

## Module Overview

The XHAND 1 Pro tactile sensor module is a highly integrated tactile sensing unit designed to emulate the touch perception of human fingertips. It uses high-sensitivity sensing technology and, notably, provides proximity sensing. The fingertips combine 3-D force and proximity sensing to give the dexterous hand fine-grained, comprehensive touch information. With this module, a robot or dexterous hand can detect the presence of an object before touching it, and accurately capture contact-force information on contact, enabling more advanced manipulation and adaptive grasping.

### Main Functions

The core function of the sensor is real-time sampling and readout of tactile signals. During contact and manipulation tasks, the hand obtains key information such as object surface features and contact-force distribution. With this data the hand can better understand its working environment and adopt more precise, more adaptive interaction strategies.

From fine assembly to human–robot collaboration, the XHAND 1 Pro tactile module significantly improves the dexterity and intelligence of the hand. It can detect nearby objects without contact, and on contact it supports adaptive grasping.


### Working Principle

The XHAND 1 Pro tactile sensor uses a semi-flexible structure and the capacitive field-effect principle for precise force-distribution measurement and multi-dimensional force acquisition. Its skin is flexible silicone; inside are a rigid circuit board and an insulating plastic base. The inner surface of the silicone is carbon-based conductive silicone with raised dots that touch metal electrodes on the circuit board, separated by insulating ink, forming the two plates of a capacitor.

Under external pressure the silicone deforms, changing the contact area with the electrodes and therefore the capacitance. Using the mechanical curve of the silicone and the relationship between area and capacitance, the built-in hardware and algorithms compute the applied force, providing accurate 1-D to 3-D force sensing.

**Important: the sensor can perform non-contact capacitive detection, but the external proximity capacitance is easily affected by the surrounding electric field, temperature and humidity, so keep the sensor in a relatively stable environment. In addition, the silicone may not fully recover after prolonged over-pressure; avoid sustained use beyond the measurement range to prevent permanent damage.**


## Module Specifications

XHAND 1 Pro uses five tactile sensor modules to suit the sensing needs of different areas of the hand.

![](images/tactile-sensor-en/I0FkbaV6fo216zxbsNAcCGD4nsh.png)

| Parameter | Fingertip sensor | Joint-2 finger-pad sensor | Joint-3 finger-pad sensor | Main palm sensor | Side palm sensor |
|-|-|-|-|-|-|
| **Sensor ID** | 3, 7, 11, 15, 19 | 2, 6, 10, 14, 18 | 1, 5, 9, 13, 17 | 30 (main palm), 31 (secondary palm) | 32 |
| **Points / dimensions** | One 3-D force point (4 channels) + one 2-D force point (2 channels) | 10 points (3×3+1) | 10 points (3×3+1) | 20 points (D4) | 5 points (D4) |
| **Interface** | IIC | IIC | IIC | IIC | IIC |
| **Output cable** | 4P IDC | 4P FPC | 4P IDC | 4P IDC | 4P IDC |
| **Force range** | 0–20 N (max. 25 N) | 20 N | 20 N | 30 N | 30 N |
| **Force sensitivity** | 3-D force zone 0.1 N; 2-D force zone 0.2 N | 0.1 N | 0.1 N | 0.5 N | 0.5 N |
| **Overload limit** | 100 N | 100 N | 100 N | 100 N | 100 N |
| **Non-contact detection** | ≥ 1 cm (metal, human body) | 1 cm | 1 cm | 1 cm | 1 cm |
| **Accuracy** | 5% FS | 5% FS | 5% FS | - | - |
| **Press lifetime** | 300,000 cycles | 300,000 cycles | 300,000 cycles | 300,000 cycles | 300,000 cycles |
| **Operating temperature** | 0 \~ 60 °C | 0 \~ 60 °C | 0 \~ 60 °C | 0 \~ 60 °C | 0 \~ 60 °C |


## Structure, Electrical Interface and Measurement Points

### Dimensions

#### Fingertip Sensor

![](images/tactile-sensor-en/KwTGbTtPDoAovax401Ac0pVDnof.png)

#### Joint-2 Finger-Pad Sensor

![](images/tactile-sensor-en/Ldv7bJ8lropGR5xqmFpcwYkPnKf.png)

#### Joint-3 Finger-Pad Sensor

![](images/tactile-sensor-en/AqKfbWmTPoijnVxP2w7cC3n7nvh.png)

#### Main Palm Sensor

![](images/tactile-sensor-en/ATJGbJPY6or0vnxhkJScVtSNnRc.png)

#### Side Palm Sensor

![](images/tactile-sensor-en/KtDNbNOGioY8dJxYIdHcPtNXn2d.png)

### Electrical Connection

The sensors connect through a 0.8 mm pitch 4-pin socket. The pin definition is below.

| **Pin** | **Signal** | **Description** |
|-|-|-|
| **1** | VDDA | Supply + (3.3 V) |
| **2** | I2C_SCK | IIC clock |
| **3** | I2C_SDA | IIC data |
| **4** | GND | Ground |

![](images/tactile-sensor-en/ZTkvbOvB8oMksZxosQzcR9zOnDc.png)

## Physical and Simulation Properties

### Spatial Resolution of Distributed Force

Spatial resolution measures how well the sensor can distinguish two adjacent contact points. It is determined by the mean nearest-neighbour distance between measurement points.

| Metric | Fingertip | Finger pad | Palm |
|-|-|-|-|
| Mean nearest-neighbour distance | 3\~4 mm | 2 mm | 5 mm |

### Tactile Array Point Coordinates

#### Left-Hand Coordinates

![](images/tactile-sensor-en/A9W9bTRyzoJgRXxGA3Vcc5uLnyb.png)

<table><colgroup><col/><col/><col/><col/><col/><col/><col/><col/></colgroup><tbody><tr><td rowspan="2" vertical-align="top"></td><td rowspan="2" vertical-align="top"><b>Part</b></td><td rowspan="2" vertical-align="top"><b>Reference</b></td><td rowspan="2" vertical-align="top"><b>Point</b></td><td colspan="3" vertical-align="top"><b>Coordinates (mm)</b></td><td rowspan="2" vertical-align="top"><b>Point diagram</b></td></tr><tr><td vertical-align="top"><b>X</b></td><td vertical-align="top"><b>Y</b></td><td vertical-align="top"><b>Z</b></td></tr><tr><td rowspan="47" vertical-align="middle"><h1><b>Left hand</b></h1></td><td rowspan="2" vertical-align="top"><b>Fingertip sensor</b></td><td rowspan="2" vertical-align="top">DIP origin</td><td vertical-align="top">0</td><td vertical-align="top">5.97</td><td vertical-align="top">0</td><td vertical-align="top">24.2</td><td rowspan="2" vertical-align="top"><img src="images/tactile-sensor-en/SxXEbh1XmoqrSexupQycghrsneb.png" alt=""></td></tr><tr><td vertical-align="top">1</td><td vertical-align="top">8.27</td><td vertical-align="top">0</td><td vertical-align="top">16.57</td></tr><tr><td rowspan="10" vertical-align="top"><b>Joint-2 finger-pad sensor</b></td><td rowspan="10" vertical-align="top">PIP origin</td><td vertical-align="top">0</td><td vertical-align="top">7.43</td><td vertical-align="top">-4</td><td vertical-align="top">24.99</td><td rowspan="10" vertical-align="top"><img src="images/tactile-sensor-en/HcPYbPqQLojm81xpk03c0rqlnWe.png" alt=""></td></tr><tr><td vertical-align="top">1</td><td vertical-align="top">7.83</td><td vertical-align="top">0</td><td vertical-align="top">24.99</td></tr><tr><td vertical-align="top">2</td><td vertical-align="top">7.44</td><td vertical-align="top">4</td><td vertical-align="top">24.99</td></tr><tr><td vertical-align="top">3</td><td vertical-align="top">7.27</td><td vertical-align="top">-4</td><td vertical-align="top">20.99</td></tr><tr><td vertical-align="top">4</td><td vertical-align="top">7.59</td><td vertical-align="top">0</td><td vertical-align="top">20.99</td></tr><tr><td vertical-align="top">5</td><td vertical-align="top">7.22</td><td vertical-align="top">4</td><td vertical-align="top">20.99</td></tr><tr><td vertical-align="top">6</td><td vertical-align="top">7.21</td><td vertical-align="top">-4</td><td vertical-align="top">16.99</td></tr><tr><td vertical-align="top">7</td><td vertical-align="top">7.59</td><td vertical-align="top">0</td><td vertical-align="top">16.99</td></tr><tr><td vertical-align="top">8</td><td vertical-align="top">7.27</td><td vertical-align="top">4</td><td vertical-align="top">16.99</td></tr><tr><td vertical-align="top">9</td><td vertical-align="top">7.83</td><td vertical-align="top">0</td><td vertical-align="top">12.99</td></tr><tr><td rowspan="10" vertical-align="top"><b>Joint-3 finger-pad sensor</b></td><td rowspan="10" vertical-align="top">MCP1 origin</td><td vertical-align="top">0</td><td vertical-align="top">11.51</td><td vertical-align="top">-4</td><td vertical-align="top">21</td><td rowspan="10" vertical-align="top"><img src="images/tactile-sensor-en/EzM8bFKI0o7F76x2cmscU4DQnCg.png" alt=""></td></tr><tr><td vertical-align="top">1</td><td vertical-align="top">11.79</td><td vertical-align="top">0</td><td vertical-align="top">21</td></tr><tr><td vertical-align="top">2</td><td vertical-align="top">11.52</td><td vertical-align="top">4</td><td vertical-align="top">21</td></tr><tr><td vertical-align="top">3</td><td vertical-align="top">11.45</td><td vertical-align="top">-4</td><td vertical-align="top">17</td></tr><tr><td vertical-align="top">4</td><td vertical-align="top">11.6</td><td vertical-align="top">0</td><td vertical-align="top">17</td></tr><tr><td vertical-align="top">5</td><td vertical-align="top">11.36</td><td vertical-align="top">4</td><td vertical-align="top">17</td></tr><tr><td vertical-align="top">6</td><td vertical-align="top">11.36</td><td vertical-align="top">-4</td><td vertical-align="top">13</td></tr><tr><td vertical-align="top">7</td><td vertical-align="top">11.6</td><td vertical-align="top">0</td><td vertical-align="top">13</td></tr><tr><td vertical-align="top">8</td><td vertical-align="top">11.45</td><td vertical-align="top">4</td><td vertical-align="top">13</td></tr><tr><td vertical-align="top">9</td><td vertical-align="top">11.79</td><td vertical-align="top">0</td><td vertical-align="top">9</td></tr><tr><td rowspan="10" vertical-align="top"><b>Main palm sensor</b></td><td rowspan="10" vertical-align="top">Hand origin</td><td vertical-align="top">0</td><td vertical-align="top">22.09</td><td vertical-align="top">11.38</td><td vertical-align="top">77.79</td><td rowspan="10" vertical-align="top"><img src="images/tactile-sensor-en/XmuIbiJeBoZV9fxIDIscPgfpnid.png" alt=""></td></tr><tr><td vertical-align="top">1</td><td vertical-align="top">22.5</td><td vertical-align="top">0.38</td><td vertical-align="top">80.19</td></tr><tr><td vertical-align="top">2</td><td vertical-align="top">22.76</td><td vertical-align="top">-11.12</td><td vertical-align="top">81.02</td></tr><tr><td vertical-align="top">3</td><td vertical-align="top">23.52</td><td vertical-align="top">-22.62</td><td vertical-align="top">80.19</td></tr><tr><td vertical-align="top">4</td><td vertical-align="top">23.28</td><td vertical-align="top">-33.62</td><td vertical-align="top">77.79</td></tr><tr><td vertical-align="top">5</td><td vertical-align="top">21.39</td><td vertical-align="top">11.38</td><td vertical-align="top">86.38</td></tr><tr><td vertical-align="top">6</td><td vertical-align="top">22.16</td><td vertical-align="top">0.38</td><td vertical-align="top">91.08</td></tr><tr><td vertical-align="top">7</td><td vertical-align="top">22.14</td><td vertical-align="top">-11.12</td><td vertical-align="top">92.62</td></tr><tr><td vertical-align="top">8</td><td vertical-align="top">22.12</td><td vertical-align="top">-22.62</td><td vertical-align="top">91.08</td></tr><tr><td vertical-align="top">9</td><td vertical-align="top">22.77</td><td vertical-align="top">-33.62</td><td vertical-align="top">86.38</td></tr><tr><td rowspan="10" vertical-align="top"><b>Secondary palm sensor</b></td><td rowspan="10" vertical-align="top">Hand origin</td><td vertical-align="top">0</td><td vertical-align="top">27.17</td><td vertical-align="top">-10.53</td><td vertical-align="top">46</td><td rowspan="10" vertical-align="top"><img src="images/tactile-sensor-en/P28lbdsYwoM0fkx7hq5cuH9znYd.png" alt=""></td></tr><tr><td vertical-align="top">1</td><td vertical-align="top">26.98</td><td vertical-align="top">-3.75</td><td vertical-align="top">46.37</td></tr><tr><td vertical-align="top">2</td><td vertical-align="top">26.73</td><td vertical-align="top">3.03</td><td vertical-align="top">45.59</td></tr><tr><td vertical-align="top">3</td><td vertical-align="top">26.59</td><td vertical-align="top">9.31</td><td vertical-align="top">42.91</td></tr><tr><td vertical-align="top">4</td><td vertical-align="top">28.48</td><td vertical-align="top">-9.49</td><td vertical-align="top">38.31</td></tr><tr><td vertical-align="top">5</td><td vertical-align="top">28.25</td><td vertical-align="top">-0.64</td><td vertical-align="top">38.28</td></tr><tr><td vertical-align="top">6</td><td vertical-align="top">27.71</td><td vertical-align="top">7.61</td><td vertical-align="top">36.37</td></tr><tr><td vertical-align="top">7</td><td vertical-align="top">28.67</td><td vertical-align="top">-8.44</td><td vertical-align="top">30.63</td></tr><tr><td vertical-align="top">8</td><td vertical-align="top">28.57</td><td vertical-align="top">-1.23</td><td vertical-align="top">30.55</td></tr><tr><td vertical-align="top">9</td><td vertical-align="top">28.02</td><td vertical-align="top">5.91</td><td vertical-align="top">29.83</td></tr><tr><td rowspan="5" vertical-align="top"><b>Side palm sensor</b></td><td rowspan="5" vertical-align="top">Hand origin</td><td vertical-align="top">0</td><td vertical-align="top">22.14</td><td vertical-align="top">39.06</td><td vertical-align="top">44.7</td><td rowspan="5" vertical-align="top"><img src="images/tactile-sensor-en/Zbp5b9lzEoNuNwxk3eKcpqhrnre.png" alt=""></td></tr><tr><td vertical-align="top">1</td><td vertical-align="top">20.99</td><td vertical-align="top">41.08</td><td vertical-align="top">54.4</td></tr><tr><td vertical-align="top">2</td><td vertical-align="top">19.77</td><td vertical-align="top">42.06</td><td vertical-align="top">62.9</td></tr><tr><td vertical-align="top">3</td><td vertical-align="top">19.02</td><td vertical-align="top">41.74</td><td vertical-align="top">71.4</td></tr><tr><td vertical-align="top">4</td><td vertical-align="top">18.91</td><td vertical-align="top">40.06</td><td vertical-align="top">80.9</td></tr></tbody></table>

#### Right handCoordinates (mm)

![](images/tactile-sensor-en/SMf2bBmPJo9QtsxQQbRcm2CqnEC.png)

<table><colgroup><col/><col/><col/><col/><col/><col/><col/><col/></colgroup><tbody><tr><td rowspan="2" vertical-align="top"></td><td rowspan="2" vertical-align="top"><b>Part</b></td><td rowspan="2" vertical-align="top"><b>Reference</b></td><td rowspan="2" vertical-align="top"><b>Point</b></td><td colspan="3" vertical-align="top"><b>Coordinates (mm)</b></td><td rowspan="2" vertical-align="top"><b>Point diagram</b></td></tr><tr><td vertical-align="top"><b>X</b></td><td vertical-align="top"><b>Y</b></td><td vertical-align="top"><b>Z</b></td></tr><tr><td rowspan="47" vertical-align="middle"><h1><b>Right hand</b></h1></td><td rowspan="2" vertical-align="top"><b>Fingertip sensor</b></td><td rowspan="2" vertical-align="top">DIP origin</td><td vertical-align="top">0</td><td vertical-align="top">5.97</td><td vertical-align="top">0</td><td vertical-align="top">24.2</td><td rowspan="2" vertical-align="top"><img src="images/tactile-sensor-en/QdASbnaWOo7rPAxbN7xcka5Dnvg.png" alt=""></td></tr><tr><td vertical-align="top">1</td><td vertical-align="top">8.27</td><td vertical-align="top">0</td><td vertical-align="top">16.57</td></tr><tr><td rowspan="10" vertical-align="top"><b>Joint-2 finger-pad sensor</b></td><td rowspan="10" vertical-align="top">PIP origin</td><td vertical-align="top">0</td><td vertical-align="top">7.43</td><td vertical-align="top">-4</td><td vertical-align="top">24.99</td><td rowspan="10" vertical-align="top"><img src="images/tactile-sensor-en/XBXfbO3bAo29aUxAYRWcx3Run9g.png" alt=""></td></tr><tr><td vertical-align="top">1</td><td vertical-align="top">7.83</td><td vertical-align="top">0</td><td vertical-align="top">24.99</td></tr><tr><td vertical-align="top">2</td><td vertical-align="top">7.44</td><td vertical-align="top">4</td><td vertical-align="top">24.99</td></tr><tr><td vertical-align="top">3</td><td vertical-align="top">7.27</td><td vertical-align="top">-4</td><td vertical-align="top">20.99</td></tr><tr><td vertical-align="top">4</td><td vertical-align="top">7.59</td><td vertical-align="top">0</td><td vertical-align="top">20.99</td></tr><tr><td vertical-align="top">5</td><td vertical-align="top">7.22</td><td vertical-align="top">4</td><td vertical-align="top">20.99</td></tr><tr><td vertical-align="top">6</td><td vertical-align="top">7.21</td><td vertical-align="top">-4</td><td vertical-align="top">16.99</td></tr><tr><td vertical-align="top">7</td><td vertical-align="top">7.59</td><td vertical-align="top">0</td><td vertical-align="top">16.99</td></tr><tr><td vertical-align="top">8</td><td vertical-align="top">7.27</td><td vertical-align="top">4</td><td vertical-align="top">16.99</td></tr><tr><td vertical-align="top">9</td><td vertical-align="top">7.83</td><td vertical-align="top">0</td><td vertical-align="top">12.99</td></tr><tr><td rowspan="10" vertical-align="top"><b>Joint-3 finger-pad sensor</b></td><td rowspan="10" vertical-align="top">MCP1 origin</td><td vertical-align="top">0</td><td vertical-align="top">11.51</td><td vertical-align="top">-4</td><td vertical-align="top">21</td><td rowspan="10" vertical-align="top"><img src="images/tactile-sensor-en/BimBbV0kFo9RH1x3PtHc7tHZnee.png" alt=""></td></tr><tr><td vertical-align="top">1</td><td vertical-align="top">11.79</td><td vertical-align="top">0</td><td vertical-align="top">21</td></tr><tr><td vertical-align="top">2</td><td vertical-align="top">11.52</td><td vertical-align="top">4</td><td vertical-align="top">21</td></tr><tr><td vertical-align="top">3</td><td vertical-align="top">11.45</td><td vertical-align="top">-4</td><td vertical-align="top">17</td></tr><tr><td vertical-align="top">4</td><td vertical-align="top">11.6</td><td vertical-align="top">0</td><td vertical-align="top">17</td></tr><tr><td vertical-align="top">5</td><td vertical-align="top">11.36</td><td vertical-align="top">4</td><td vertical-align="top">17</td></tr><tr><td vertical-align="top">6</td><td vertical-align="top">11.36</td><td vertical-align="top">-4</td><td vertical-align="top">13</td></tr><tr><td vertical-align="top">7</td><td vertical-align="top">11.6</td><td vertical-align="top">0</td><td vertical-align="top">13</td></tr><tr><td vertical-align="top">8</td><td vertical-align="top">11.45</td><td vertical-align="top">4</td><td vertical-align="top">13</td></tr><tr><td vertical-align="top">9</td><td vertical-align="top">11.79</td><td vertical-align="top">0</td><td vertical-align="top">9</td></tr><tr><td rowspan="10" vertical-align="top"><b>Main palm sensor</b></td><td rowspan="10" vertical-align="top">Hand origin</td><td vertical-align="top">0</td><td vertical-align="top">23.38</td><td vertical-align="top">33.62</td><td vertical-align="top">77.79</td><td rowspan="10" vertical-align="top"><img src="images/tactile-sensor-en/OfvcbzEKQobbGOxgAwVck5KYnKd.png" alt=""></td></tr><tr><td vertical-align="top">1</td><td vertical-align="top">23.31</td><td vertical-align="top">22.62</td><td vertical-align="top">80.19</td></tr><tr><td vertical-align="top">2</td><td vertical-align="top">22.85</td><td vertical-align="top">11.12</td><td vertical-align="top">81.02</td></tr><tr><td vertical-align="top">3</td><td vertical-align="top">22.7</td><td vertical-align="top">-0.38</td><td vertical-align="top">80.19</td></tr><tr><td vertical-align="top">4</td><td vertical-align="top">21.83</td><td vertical-align="top">-11.38</td><td vertical-align="top">77.79</td></tr><tr><td vertical-align="top">5</td><td vertical-align="top">22.79</td><td vertical-align="top">33.62</td><td vertical-align="top">86.38</td></tr><tr><td vertical-align="top">6</td><td vertical-align="top">22.14</td><td vertical-align="top">22.62</td><td vertical-align="top">91.08</td></tr><tr><td vertical-align="top">7</td><td vertical-align="top">22.21</td><td vertical-align="top">11.12</td><td vertical-align="top">92.62</td></tr><tr><td vertical-align="top">8</td><td vertical-align="top">22.17 </td><td vertical-align="top">-0.38</td><td vertical-align="top">91.08</td></tr><tr><td vertical-align="top">9</td><td vertical-align="top">21.45</td><td vertical-align="top">-11.38</td><td vertical-align="top">86.38</td></tr><tr><td rowspan="10" vertical-align="top"><b>Secondary palm sensor</b></td><td rowspan="10" vertical-align="top">Hand origin</td><td vertical-align="top">0</td><td vertical-align="top">27.17</td><td vertical-align="top">10.53</td><td vertical-align="top">46</td><td rowspan="10" vertical-align="top"><img src="images/tactile-sensor-en/DdE4buyC9onQHVxAeuAcd0R7nOc.png" alt=""></td></tr><tr><td vertical-align="top">1</td><td vertical-align="top">26.98</td><td vertical-align="top">3.75</td><td vertical-align="top">46.37</td></tr><tr><td vertical-align="top">2</td><td vertical-align="top">26.73</td><td vertical-align="top">-3.03</td><td vertical-align="top">45.59</td></tr><tr><td vertical-align="top">3</td><td vertical-align="top">26.59</td><td vertical-align="top">-9.31</td><td vertical-align="top">42.91</td></tr><tr><td vertical-align="top">4</td><td vertical-align="top">28.48</td><td vertical-align="top">9.49</td><td vertical-align="top">38.31</td></tr><tr><td vertical-align="top">5</td><td vertical-align="top">28.25</td><td vertical-align="top">0.64</td><td vertical-align="top">38.28</td></tr><tr><td vertical-align="top">6</td><td vertical-align="top">27.71</td><td vertical-align="top">-7.61</td><td vertical-align="top">36.37</td></tr><tr><td vertical-align="top">7</td><td vertical-align="top">28.67</td><td vertical-align="top">8.44</td><td vertical-align="top">30.63</td></tr><tr><td vertical-align="top">8</td><td vertical-align="top">28.57</td><td vertical-align="top">1.23</td><td vertical-align="top">30.55</td></tr><tr><td vertical-align="top">9</td><td vertical-align="top">28.02 </td><td vertical-align="top">-5.91</td><td vertical-align="top">29.83</td></tr><tr><td rowspan="5" vertical-align="top"><b>Side palm sensor</b></td><td rowspan="5" vertical-align="top">Hand origin</td><td vertical-align="top">0</td><td vertical-align="top">22.14</td><td vertical-align="top">-39.07</td><td vertical-align="top">44.73</td><td rowspan="5" vertical-align="top"><img src="images/tactile-sensor-en/Bvj9bq8dAoGWE5xIze7c2UinnQh.png" alt=""></td></tr><tr><td vertical-align="top">1</td><td vertical-align="top">20.99</td><td vertical-align="top">-41.21</td><td vertical-align="top">54.41</td></tr><tr><td vertical-align="top">2</td><td vertical-align="top">19.78</td><td vertical-align="top">-42.29</td><td vertical-align="top">62.89</td></tr><tr><td vertical-align="top">3</td><td vertical-align="top">19.03</td><td vertical-align="top">-42.07</td><td vertical-align="top">71.4</td></tr><tr><td vertical-align="top">4</td><td vertical-align="top">18.91</td><td vertical-align="top">-40.51</td><td vertical-align="top">80.92</td></tr></tbody></table>

### Tactile Simulation Support

A tactile simulation library for XHAND 1 Pro is available (supports NVIDIA Isaac Sim). To obtain it, contact [support@robotera.com](mailto:support@robotera.com).

![](images/tactile-sensor-en/OjBXb8YnXoWtRgxGZ8fc7F1nn1c.jpg)

## Tactile Feedback Parameters

### Parameters Returned by the SDK

<table><colgroup><col/><col/><col/><col/></colgroup><tbody><tr><td vertical-align="top"><b>Parameter</b></td><td vertical-align="top"><b>Meaning</b></td><td vertical-align="top"><b>Unit conversion</b></td><td vertical-align="top"><b>Notes</b></td></tr><tr><td vertical-align="top">sProxData</td><td vertical-align="top">Proximity</td><td vertical-align="top">Unitless ADC sample</td><td vertical-align="top"></td></tr><tr><td vertical-align="top">channelData</td><td vertical-align="top">Channel values, one per physical point; the last one is proximity</td><td vertical-align="top">Unitless ADC sample</td><td vertical-align="top">1. Data length: the output array has 13 elements for sensor ID 30 and 11 for all other sensors (sProxData: 2 for ID 30, 1 for the others). Only the readings for the sensor's actual physical channels are meaningful.<br/>2. Data type: see the table below.</td></tr><tr><td vertical-align="top">First_ydds_nf</td><td vertical-align="top">Normal force of sensing unit 1</td><td vertical-align="top">Divide by 1000 for N</td><td vertical-align="top"></td></tr><tr><td vertical-align="top">First_ydds_tf</td><td vertical-align="top">Tangential force of sensing unit 1</td><td vertical-align="top">Divide by 1000 for N</td><td vertical-align="top"></td></tr><tr><td vertical-align="top">First_ydds_tfDir</td><td vertical-align="top">Tangential force direction of sensing unit 1</td><td vertical-align="top">Degrees (1° per unit)</td><td vertical-align="top"></td></tr><tr><td vertical-align="top">Second_ydds_nf</td><td vertical-align="top">Normal force of sensing unit 2</td><td vertical-align="top">Divide by 1000 for N</td><td vertical-align="top"></td></tr><tr><td vertical-align="top">Second_ydds_tf</td><td vertical-align="top">Tangential force of sensing unit 2</td><td vertical-align="top">Divide by 1000 for N</td><td vertical-align="top"></td></tr><tr><td vertical-align="top">Second_ydds_tfDir</td><td vertical-align="top">Tangential force direction of sensing unit 2</td><td vertical-align="top">Degrees (1° per unit)</td><td vertical-align="top"></td></tr><tr><td colspan="3" vertical-align="top">Note: only the fingertip sensor has a second sensing unit.</td><td vertical-align="top"></td></tr></tbody></table>

For more details, see the [XHAND 1 Pro SDK documentation](https://docs.cloud.robotera.com/en/manuals/XHAND-1-Pro/v1.0/).

**channelData data types:**

|  | **Raw** | **Filtered** | **Baseline** | **Difference** |
|-|-|-|-|-|
| **Description** | Output sampled by the chip peripheral; equivalent to the channel's capacitance | Slightly smoother than the raw value | For sensor development and debugging; not recommended for customers | Filtered − baseline, unsigned |
| **How to select** | Set the register as described in the [XHAND 1 Pro product manual](https://docs.cloud.robotera.com/en/manuals/XHAND-1-Pro/v1.0/) | Set the register as described in the [XHAND 1 Pro product manual](https://docs.cloud.robotera.com/en/manuals/XHAND-1-Pro/v1.0/) | Set the register as described in the [XHAND 1 Pro product manual](https://docs.cloud.robotera.com/en/manuals/XHAND-1-Pro/v1.0/) | Set the register as described in the [XHAND 1 Pro product manual](https://docs.cloud.robotera.com/en/manuals/XHAND-1-Pro/v1.0/) |

### Fingertip Points and 3-D Force Direction

The point layout and 3-D force directions of the five fingertip sensors (IDs 3, 7, 11, 15, 19) are shown below. Channels 0–5 correspond to CH0–CH5 of the channelData output.

![](images/tactile-sensor-en/DI2nbdgCXoeZYuxRmufchp6NnYD.png)

### Finger-Pad and Palm Points and Channels

There are two finger-pad sensors: the joint-2 finger-pad sensor (IDs 2, 6, 10, 14, 18) and the joint-3 finger-pad sensor (IDs 1, 5, 9, 13, 17). Their point layout is shown below. Each point maps to one channel: points 0–9 = channels 0–9, i.e. CH0–CH9 of the channelData output.

![](images/tactile-sensor-en/Y1A7bDo99omLH0x4yrbcydN6nve.png)

There are three palm sensors: ID 30 (main palm), ID 31 (secondary palm) and ID 32 (side palm). Their point layout is shown below. Taking ID 30 as an example, each point maps to one channel (points 0–9 = channels 0–9; the side palm sensor, ID 32, has points 0–4), i.e. CH0–CH9 of the channelData output.

![](images/tactile-sensor-en/RgWlbVhoiofujrxw8xsc146gnDh.jpg)

### Converting to 3-D Force

| Fz = nf        | Normal force is the Z component |
|-|-|
| Fx = tf × sin(tfdif)       | Projection of the tangential force on X |
| Fy = tf × cos(tfdif)      | Projection of the tangential force on Y |

### Using the Zeroing Command

The SDK provides a sensor zeroing command, sensor_clear, which resets the baseline. Use it to clear sensor anomalies such as residual force, zero drift and temperature drift.

### Sensor Firmware Upgrade

**Note:** there are currently two mutually incompatible sensor firmware versions. To avoid installing the wrong one, do not upgrade the firmware yourself; contact us first to confirm the compatible version, and provide the device model, serial number and current firmware version.

## Version History

| **Version** | **Date** | **Changes** |
|-|-|-|
| V2.0 | 2026-11-26 | Module overview details corrected; specification details corrected; sensor dimensions corrected; firmware upgrade note added |
| V2.1 | 2026-12-03 | Simulation support added; SDK return parameters clarified; point-to-channel mapping added; minor corrections |
