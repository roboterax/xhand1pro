# XHAND 1 Pro触觉传感器说明文档

## 模组介绍

XHAND 1 Pro触觉传感器模组是一款高度集成的触觉感知单元。该模组专门设计用于模拟人类指尖的触觉感知，采用高灵敏度传感技术，特别具备接近觉能力。指尖配备三维力与接近觉感知，旨在为灵巧手提供精细、全面的触觉信息。通过集成该模组，机器人或灵巧手能够在未直接接触物体前预测和感知物体的存在，同时能够精确捕捉到接触物体的受力信息，从而实现更高级的操控智能与自适应抓取。

### 主要功能

传感器的核心功能在于实现对触觉信号的实时采样与读取。这使得灵巧手能够在执行接触和操控任务时，获得关于物体表面特征、接触力分布等关键信息。基于这些数据，灵巧手可以更深入地理解其操作环境，并采取更精确、适应性更强的交互策略。

无论是精细装配还是人机协作，XHAND 1 Pro触觉传感器模组都能显著提升灵巧手的灵活性与智能化水平。它不仅可以非接触探测周围物体位置，还可以在接触时用于自适应抓取。

### 工作原理

XHAND 1 Pro 触觉传感器采用半柔性结构设计，基于电容场效应原理进行精确的力分布测量和多维力数据获取。该传感器由柔性硅胶作为皮肤表面，内部包含硬质电路板和塑胶绝缘底壳。柔性硅胶内表面采用碳基导电硅胶材质并带有凸起圆点，与硬质电路板上的金属电极相接触，中间以绝缘油墨隔离，共同组成电容的正负极板。

当受到外界压力时，柔性硅胶发生形变，导致与硬质电路板电极的接触面积发生变化，从而引起电容值的改变。通过依据柔性硅胶的力学曲线以及面积与电容的对应关系，传感器内置的硬件和算法能够计算出受力情况，实现一维到三维力的精确感知。

**重要提示： 本触觉传感器可以进行非接触电容检测，但由于外部接近电容易受周边电场环境、温度、湿度的影响，使用过程中应保证传感器处于相对稳定的环境中。同时，柔性硅胶在长时间受到过压时易发生回弹不完全的情况，应严格避免长时间超量程使用，以免造成永久性损坏。**

## 模组规格

XHAND 1 Pro使用5种规格的触觉传感器模组，以适应灵巧手不同位置的触觉感应需求。

![这张图标注出XHAND 1 Pro灵巧手全身32个触觉传感点位的具体分布位置，所有传感点均以带数字编号的亮蓝色标识醒目呈现。其中拇指区域分布有编号1、2、3共3个传感点位，其余四根手指每根各分布有编号从5到19的4个传感点位，手掌核心区域分布有编号30、31两个大尺寸传感点位，手掌侧边还有编号32的传感点位，直观对应说明文档中提到的5种规格触觉传感器模组，适配灵巧手不同位置的触觉感应需求。](images/tactile-sensor/YYOGbk3Klo02k4xLRVxcpjGtn8f.png)

| 参数 | 指尖触觉传感器  | 关节2指腹触觉传感器 | 关节3指腹触觉传感器 | 手掌主体触觉传感器 | **侧手掌**传感器 |
|-|-|-|-|-|-|
| **对应传感器ID** | 3，7，11，15，19 | 2，6，10，14，18 | 1，5，9，13，17 | 30（主手掌传感器），31（主副手掌传感器） | 32 |
| **点阵数量 / 维度** | 单点三维力（4通道） + 单点二维力（2通道） | 10 点 (3x3+1) | 10 点 (3x3+1) | 20 点 (D4) | 5 点 (D4) |
| **通信接口** | IIC | IIC | IIC | IIC | IIC |
| **输出线类型** | 4P 刺破线 | 4P FPC | 4P 刺破线 | 4P 刺破线 | 4P 刺破线 |
| **压力量程** | 0-20N (最大25N) | 20N | 20N | 30N | 30N |
| **压力灵敏度** | 三维力区域0.1N；二维力区域0.2N | 0.1N | 0.1N | 0.5N | 0.5N |
| **过载极限** | 100N | 100N | 100N | 100N | 100N |
| **非接触检测** | ≥1 厘米 (金属，人体) | 1 厘米 | 1 厘米 | 1 厘米 | 1 厘米 |
| **测量精度** | 5%FS | 5%FS | 5%FS | - | - |
| **按压寿命** | 30 万次 | 30 万次 | 30 万次 | 30 万次 | 30 万次 |
| **工作温度** | 0 \~ 60°C | 0 \~ 60°C | 0 \~ 60°C | 0 \~ 60°C | 0 \~ 60°C |


## 结构、电气与测点分布

### 尺寸

#### 指尖触觉传感器

![这张图是XHAND 1 Pro触觉传感器相关的尺寸与结构示意图，具体展示了指尖触觉传感器的多种视图细节：左上角视图标注了该传感器的总长度为14.89，总高度为17.14，上方间距为4.50的两个小孔结构；左下角视图显示该传感器另一视角的总长度14.89、总高度25.82的轮廓；右上角为该传感器的侧面轮廓线框图，右下角则是该传感器的实体效果示意图，通过不同视角的呈现，清晰展现了该传感器的外形尺寸与立体结构。](images/tactile-sensor/DY75bIQu1oD7T5xzyINc8kmUnze.png)

#### 关节2指腹传感器

![这张图是XHAND 1 Pro关节2指腹触觉传感器的工程尺寸说明图，包含多视角的尺寸标注视图与实体效果图，用于明确该传感器的外形规格。图中呈现三个带尺寸标注的正投影视图，分别从不同方向标注了该部件的长宽高参数：其中一侧视图标注高度5.2、横向内距12.8、总宽度14.6，另一侧视图标注高度5.2、横向内距14、总宽度24，第三视图标注总长度34、宽度14.6；右下角搭配红色的传感器立体效果图，直观展示该传感器的带弧形边缘与表面波浪纹理的外观形态。](images/tactile-sensor/FruEbYbyKoYYhoxJA1QcO6Hun1y.png)

#### 关节3指腹传感器

![这张图是XHAND 1 Pro触觉传感器说明文档中关节2指腹传感器的尺寸工程标注图，共包含四个视图：上方两张分别为侧视和侧剖视的二维投影视图，下方左侧是正视二维投影视图，下方右侧为该传感器的立体外观示意图。图中标注了该传感器的多项核心尺寸，分别是宽度15.54、主体厚度5、侧部延伸结构厚度1.4、高度24，直观呈现了该款关节2指腹触觉传感器的外形参数与立体结构。](images/tactile-sensor/Vu7bbWT3polzt6xJKzNcwpZAnKg.png)

#### 手掌主体传感器

![这张图展示的是XHAND 1 Pro的手掌主体触觉传感器的多视角结构与测点分布。图中标注有两处核心感应区域，分别为感应区域1和感应区域2，同时标注了该传感器的主体尺寸，长74.16mm、宽58.12mm。图中同时呈现了该传感器的侧视二维线框图、底部视角二维线框图，以及带纹理外观的三维实体效果图，直观呈现出该传感器的整体造型与测点排布细节。](images/tactile-sensor/DOwMbU6rfo7dPwxtBpecnMepnDh.png)

#### **侧手掌**传感器

![这是XHAND 1 Pro触觉传感器中关节2指腹传感器的结构尺寸示意图，图中包含三个视角的结构工程图与一个三维示意图，用于展示该传感器的外形规格。左侧上方的主视工程图标注了该传感器的长度为59.5、宽度为21.8；左侧下方的侧视工程图标注了传感器的厚度为2.6；右侧的局部剖面图与三维示意图，分别展现了传感器的剖面结构和整体外形。这些尺寸参数直观呈现了该传感器的物理规格，为结构设计与选型提供了明确的尺寸参考。](images/tactile-sensor/VFZLb2CryoXEOVxgV9jc4jcwnab.png)

### 电气连接

传感器采用 0.8mm 间距 4Pin 插座进行电气连接。具体的接口定义如下表所示。

| **引脚编号** | **信号名称** | **描述** |
|-|-|-|
| **1** | VDDA | 供电正极 (3.3V) |
| **2** | I2C_SCK | IIC 时钟线 |
| **3** | I2C_SDA | IIC 数据线 |
| **4** | GND | 电源地 |

![这是XHAND 1 Pro指尖触觉传感器的PCB布线示意图，背景为黑色，外围带有粉色轮廓边框，布线主体使用醒目的黄色走线，搭配红色引脚标识区域。图中自上而下依次标注了4个引脚的对应信息：1号引脚对应NotF1、2号引脚对应I2C_SCK、3号引脚对应I2C_SDA、4号引脚对应GND，各引脚旁还配有圆形焊点标识，直观呈现该传感器的引脚布局与走线设计，和文档前文列出的引脚定义表格完全对应。](images/tactile-sensor/Ciczb4jxUofUA4xAaLPc8gyrn4c.png)

## 物理与仿真特性

### 分布力空间分辨率

空间分辨率是衡量传感器区分两个相邻接触点能力的关键指标。它由测点之间的平均最近邻距离决定。

| 分辨率指标 | 指尖 | 指腹 | 手掌 |
|-|-|-|-|
| 平均最近邻距离 | 3\~4mm | 2mm | 5mm |

### 触觉阵列测点坐标

#### 左手坐标

![这张图是XHAND 1 Pro左手的触觉阵列测点坐标示意图，左上角标注有“左手”字样。图中清晰呈现左手各手指的分节结构，每根手指的指尖区域标注有“指尖传感器”，对应测点旁标注有“mcp原点”“关节2触觉传感器”等字样，同时用红色箭头标注出对应测点的X、Y轴方向尺寸。图中还展示了手掌主体、侧方、腕部的触觉传感器点位，各区域的测点均搭配对应标识与红色坐标指示，左下角还配有XYZ坐标系，用于明确各触觉测点的空间位置参考，直观呈现左手所有触觉测点的布局与坐标定义。](images/tactile-sensor/ZBUGbLtwuodbFnxmWoVcFhmmnjH.png)

<table><colgroup><col/><col/><col/><col/><col/><col/><col/><col/></colgroup><tbody><tr><td rowspan="2"></td><td rowspan="2"><b>部位</b></td><td rowspan="2"><b>基准</b></td><td rowspan="2"><b>测点</b></td><td colspan="3"><b>坐标</b></td><td rowspan="2"><b>点位示意图</b></td></tr><tr><td><b>X</b></td><td><b>Y</b></td><td><b>Z</b></td></tr><tr><td rowspan="47" vertical-align="middle"><h1><b>左手</b></h1></td><td rowspan="2"><b>指尖传感器</b></td><td rowspan="2">dip原点</td><td>0</td><td>5.97</td><td>0</td><td>24.2</td><td rowspan="2"><img src="images/tactile-sensor/QSqsbxvQBocsamxlypAc24a5nAg.png" alt="该图片为XHAND 1 Pro触觉传感器左手指尖部位的点位示意图，是左手指尖传感器测点的点位示意图，对应文档中“指尖传感器dip原点”的点位说明。图中展示了类似指尖的结构轮廓，用红色数字0和1分别标注了两处关键点位，清晰呈现了左手指尖区域测点的位置标识，与文档里左手测点坐标的内容相互对应，直观体现了指尖部位相关测点的分布位置。"></td></tr><tr><td>1</td><td>8.27</td><td>0</td><td>16.57</td></tr><tr><td rowspan="10"><b>关节2指腹传感器</b></td><td rowspan="10">pip原点</td><td>0</td><td>7.43</td><td>-4</td><td>24.99</td><td rowspan="10"><img src="images/tactile-sensor/WTJtb7E7vosu2OxIHRFcRpqCnwb.png" alt="这是XHAND 1 Pro左手关节2指腹传感器的点位示意图，该示意图清晰展示了该传感器的测点排布：绿色基底上共分布9个带灰色圆形区域的测点，测点以红色阿拉伯数字1至9依次标识编号，编号数字醒目突出。图中的红色竖线是该传感器的基准参考轴线，用来对应文档中pip原点的定位基准，能够直观呈现该传感器各测点的分布位置，辅助理解对应表格里记录的各测点X、Y、Z坐标参数。"></td></tr><tr><td>1</td><td>7.83</td><td>0</td><td>24.99</td></tr><tr><td>2</td><td>7.44</td><td>4</td><td>24.99</td></tr><tr><td>3</td><td>7.27</td><td>-4</td><td>20.99</td></tr><tr><td>4</td><td>7.59</td><td>0</td><td>20.99</td></tr><tr><td>5</td><td>7.22</td><td>4</td><td>20.99</td></tr><tr><td>6</td><td>7.21</td><td>-4</td><td>16.99</td></tr><tr><td>7</td><td>7.59</td><td>0</td><td>16.99</td></tr><tr><td>8</td><td>7.27</td><td>4</td><td>16.99</td></tr><tr><td>9</td><td>7.83</td><td>0</td><td>12.99</td></tr><tr><td rowspan="10"><b>关节3指腹传感器</b></td><td rowspan="10">mcp1原点</td><td>0</td><td>11.51</td><td>-4</td><td>21</td><td rowspan="10"><img src="images/tactile-sensor/JNwvbzPRWoAnO2xSenlclK7NnOf.png" alt="这张图是XHAND 1 Pro左手关节3指腹传感器的触觉点位示意图，对应文档中mcp1原点及相关测点的坐标说明。图中以三行三列加底部1点的布局，排布了10个带黑色星标的圆形测点，每个测点都标注有醒目的红色数字序号，从0依次排列到9。该示意图直观展示了关节3指腹区域所有触觉测点的排布位置，和文档中对应测点的XYZ坐标参数一一对应，用于明确该部位触觉阵列测点的具体分布。"></td></tr><tr><td>1</td><td>11.79</td><td>0</td><td>21</td></tr><tr><td>2</td><td>11.52</td><td>4</td><td>21</td></tr><tr><td>3</td><td>11.45</td><td>-4</td><td>17</td></tr><tr><td>4</td><td>11.6</td><td>0</td><td>17</td></tr><tr><td>5</td><td>11.36</td><td>4</td><td>17</td></tr><tr><td>6</td><td>11.36</td><td>-4</td><td>13</td></tr><tr><td>7</td><td>11.6</td><td>0</td><td>13</td></tr><tr><td>8</td><td>11.45</td><td>4</td><td>13</td></tr><tr><td>9</td><td>11.79</td><td>0</td><td>9</td></tr><tr><td rowspan="10"><b>主手掌传感器</b></td><td rowspan="10">整手原点</td><td>0</td><td>22.09</td><td>11.38</td><td>77.79</td><td rowspan="10"><img src="images/tactile-sensor/Z9idbKmwSog8Z3xch6Kcb8Qtntb.png" alt="这是XHAND 1 Pro左手主手掌传感器的点位示意图，呈现出适配手掌弧度的双分区弧形结构，整体边框为紫色，基底区域为黑色，所有测点编号均以亮红色数字清晰标注。图中按照文档给出的测点坐标对应排布了0至9共10个测点的位置，右区从右至下依次标注0、1、2、7，从右至上依次标注5、6；左区从左至下依次标注9、4，从右至上依次标注3、8，直观展示了主手掌各触觉测点的分布布局。"></td></tr><tr><td>1</td><td>22.5</td><td>0.38</td><td>80.19</td></tr><tr><td>2</td><td>22.76</td><td>-11.12</td><td>81.02</td></tr><tr><td>3</td><td>23.52</td><td>-22.62</td><td>80.19</td></tr><tr><td>4</td><td>23.28</td><td>-33.62</td><td>77.79</td></tr><tr><td>5</td><td>21.39</td><td>11.38</td><td>86.38</td></tr><tr><td>6</td><td>22.16</td><td>0.38</td><td>91.08</td></tr><tr><td>7</td><td>22.14</td><td>-11.12</td><td>92.62</td></tr><tr><td>8</td><td>22.12</td><td>-22.62</td><td>91.08</td></tr><tr><td>9</td><td>22.77</td><td>-33.62</td><td>86.38</td></tr><tr><td rowspan="10"><b>主副手掌传感器</b></td><td rowspan="10">整手原点</td><td>0</td><td>27.17</td><td>-10.53</td><td>46</td><td rowspan="10"><img src="images/tactile-sensor/FUHLbhSkfoZcwSxcMgpc1Zs2nJb.png" alt="这是XHAND 1 Pro左手主副手掌传感器的测点点位示意图，图中为一块边缘带紫色包边的扇形黑色传感区域，传感区域内用醒目的红色阿拉伯数字标注了0至9共10个测点的对应位置，测点的排布和该文档中列出的主副手掌传感器各测点的坐标参数一一对应，可直观展示该传感器各测点的实际分布布局，辅助理解对应测点的方位信息。"></td></tr><tr><td>1</td><td>26.98</td><td>-3.75</td><td>46.37</td></tr><tr><td>2</td><td>26.73</td><td>3.03</td><td>45.59</td></tr><tr><td>3</td><td>26.59</td><td>9.31</td><td>42.91</td></tr><tr><td>4</td><td>28.48</td><td>-9.49</td><td>38.31</td></tr><tr><td>5</td><td>28.25</td><td>-0.64</td><td>38.28</td></tr><tr><td>6</td><td>27.71</td><td>7.61</td><td>36.37</td></tr><tr><td>7</td><td>28.67</td><td>-8.44</td><td>30.63</td></tr><tr><td>8</td><td>28.57</td><td>-1.23</td><td>30.55</td></tr><tr><td>9</td><td>28.02</td><td>5.91</td><td>29.83</td></tr><tr><td rowspan="5"><b>侧手掌传感器</b></td><td rowspan="5">整手原点</td><td>0</td><td>22.14</td><td>39.06</td><td>44.7</td><td rowspan="5"><img src="images/tactile-sensor/Es4JbkHiDoGlaBxH50jceI6Gnsd.png" alt="这是XHAND 1 Pro触觉传感器侧手掌传感器的点位示意图，对应文档里侧手掌传感器的测点标识说明。该传感器为带紫色边框的弧形黑色结构，表面从下到上依次标注有醒目的红色数字序号0、1、2、3、4，这些序号和文档中记录的侧手掌传感器各测点编号一一对应，用来直观展示该部位触觉测点的分布排列形式，辅助理解表格里侧手掌各测点的坐标参数对应的物理点位位置。"></td></tr><tr><td>1</td><td>20.99</td><td>41.08</td><td>54.4</td></tr><tr><td>2</td><td>19.77</td><td>42.06</td><td>62.9</td></tr><tr><td>3</td><td>19.02</td><td>41.74</td><td>71.4</td></tr><tr><td>4</td><td>18.91</td><td>40.06</td><td>80.9</td></tr></tbody></table>

#### 右手坐标

![这张图是XHAND 1 Pro触觉传感器右手的触觉阵列测点坐标标注示意图，左上角标注有“右手”字样。图中从上到下依次排布4列指尖触觉结构，每列共3个指节单元，在右侧指节旁分别标注有“dzh原点”“qs原点”“mpw原点”标识，对应分布有多个天方智控传感器。手掌区域、侧面部位、末端转接底座等不同结构的对应位置也标注了对应的传感器或测点标识，左下角还配有三维坐标系用于明确空间方位，直观呈现该右手触觉阵列各测点的空间分布位置。](images/tactile-sensor/EuXab1MXooD1wkxBdeBcUXrfntd.png)

<table><colgroup><col/><col/><col/><col/><col/><col/><col/><col/></colgroup><tbody><tr><td rowspan="2"></td><td rowspan="2"><b>部位</b></td><td rowspan="2"><b>基准</b></td><td rowspan="2"><b>测点</b></td><td colspan="3"><b>坐标</b></td><td rowspan="2"><b>点位示意图</b></td></tr><tr><td><b>X</b></td><td><b>Y</b></td><td><b>Z</b></td></tr><tr><td rowspan="47" vertical-align="middle"><h1><b>右手</b></h1></td><td rowspan="2"><b>指尖传感器</b></td><td rowspan="2">dip原点</td><td>0</td><td>5.97</td><td>0</td><td>24.2</td><td rowspan="2"><img src="images/tactile-sensor/ZqhGbLAnNoqChvxrNMLcH9a4nCd.png" alt="这是XHAND 1 Pro右手指尖传感器的点位示意图，对应说明文档中右手指尖传感器的测点标注需求。图中呈现了右手手指指尖部位的线框轮廓，内部以黑色网格划分区域，蓝色虚线勾勒出指尖的传感器布设范围，区域内用醒目的红色数字分别标注出编号0和1的两个测点位置，其中测点0对应文档里dip原点的基准测点，测点1对应文档中指尖的另一组测点，直观展示了该指尖处两个触觉测点的布设相对位置。"></td></tr><tr><td>1</td><td>8.27</td><td>0</td><td>16.57</td></tr><tr><td rowspan="10"><b>关节2指腹传感器</b></td><td rowspan="10">pip原点</td><td>0</td><td>7.43</td><td>-4</td><td>24.99</td><td rowspan="10"><img src="images/tactile-sensor/NRmjbUbH9o0pZoxs4etcaRXDnCe.png" alt="这是XHAND 1 Pro右手关节2指腹传感器的点位示意图，整体外覆浅灰色半透明外壳，内部基底为绿色。图中以醒目的红色数字依次标注出0至9共10个测点，测点呈规整的三行三列圆形排布，底部额外设置编号为9的长条形测点；一条红色竖直线贯穿1、4、7、9测点的中心，明确标识出传感器的对称基准轴线，直观对应文档中该关节2指腹传感器各测点的空间坐标排布定义。"></td></tr><tr><td>1</td><td>7.83</td><td>0</td><td>24.99</td></tr><tr><td>2</td><td>7.44</td><td>4</td><td>24.99</td></tr><tr><td>3</td><td>7.27</td><td>-4</td><td>20.99</td></tr><tr><td>4</td><td>7.59</td><td>0</td><td>20.99</td></tr><tr><td>5</td><td>7.22</td><td>4</td><td>20.99</td></tr><tr><td>6</td><td>7.21</td><td>-4</td><td>16.99</td></tr><tr><td>7</td><td>7.59</td><td>0</td><td>16.99</td></tr><tr><td>8</td><td>7.27</td><td>4</td><td>16.99</td></tr><tr><td>9</td><td>7.83</td><td>0</td><td>12.99</td></tr><tr><td rowspan="10"><b>关节3指腹传感器</b></td><td rowspan="10">mcp1原点</td><td>0</td><td>11.51</td><td>-4</td><td>21</td><td rowspan="10"><img src="images/tactile-sensor/JNhUbirbZorNp8xvNclc00F3ntc.png" alt="这张图是XHAND 1 Pro触觉传感器的点位示意图，对应文档里右手关节3指腹传感器的测点点位，图中一共标注了10个带星号的测点，分别用红色数字0到9标识，其中0到8为上三行各3个的测点，9为最下方的测点，该图用于直观展示对应触觉传感器测点的分布情况，帮助理解文档中对应位置的测点坐标信息。"></td></tr><tr><td>1</td><td>11.79</td><td>0</td><td>21</td></tr><tr><td>2</td><td>11.52</td><td>4</td><td>21</td></tr><tr><td>3</td><td>11.45</td><td>-4</td><td>17</td></tr><tr><td>4</td><td>11.6</td><td>0</td><td>17</td></tr><tr><td>5</td><td>11.36</td><td>4</td><td>17</td></tr><tr><td>6</td><td>11.36</td><td>-4</td><td>13</td></tr><tr><td>7</td><td>11.6</td><td>0</td><td>13</td></tr><tr><td>8</td><td>11.45</td><td>4</td><td>13</td></tr><tr><td>9</td><td>11.79</td><td>0</td><td>9</td></tr><tr><td rowspan="10"><b>主手掌传感器</b></td><td rowspan="10">整手原点</td><td>0</td><td>23.38</td><td>33.62</td><td>77.79</td><td rowspan="10"><img src="images/tactile-sensor/NzYjbz91WocUvVxB98rcPnHxnTd.png" alt="这是XHAND 1 Pro触觉传感器说明文档中主手掌传感器的点位示意图，图中为适配手掌形态的弧形传感区域，被紫色边框包裹的黑色面板分为左右两个分区。面板上用醒目的红色数字标注出10个测点的编号，对应文档中主手掌传感器从0到9的全部测点，各测点编号的排布与文档内主手掌传感器的测点坐标数据一一对应，直观呈现了所有测点的实际分布位置，辅助用户清晰了解该传感器各触觉测点的布局。"></td></tr><tr><td>1</td><td>23.31</td><td>22.62</td><td>80.19</td></tr><tr><td>2</td><td>22.85</td><td>11.12</td><td>81.02</td></tr><tr><td>3</td><td>22.7</td><td>-0.38</td><td>80.19</td></tr><tr><td>4</td><td>21.83</td><td>-11.38</td><td>77.79</td></tr><tr><td>5</td><td>22.79</td><td>33.62</td><td>86.38</td></tr><tr><td>6</td><td>22.14</td><td>22.62</td><td>91.08</td></tr><tr><td>7</td><td>22.21</td><td>11.12</td><td>92.62</td></tr><tr><td>8</td><td>22.17 </td><td>-0.38</td><td>91.08</td></tr><tr><td>9</td><td>21.45</td><td>-11.38</td><td>86.38</td></tr><tr><td rowspan="10"><b>主副手掌传感器</b></td><td rowspan="10">整手原点</td><td>0</td><td>27.17</td><td>10.53</td><td>46</td><td rowspan="10"><img src="images/tactile-sensor/KDTibQKg0onHXzxVhTdcQE0fnYc.png" alt="这是XHAND 1 Pro右手主副手掌传感器的测点点位示意图，整体为扇面形结构，外层包裹一圈紫色边框，内部黑色区域标注了10个用红色醒目数字标识的测点，数字编号从0到9依次排布。其中编号0的测点位于区域右上角，1位于上方中部，2位于上方偏左，3位于左上角，4位于区域右侧中部，5位于中心位置，6位于左侧中部，7位于右下角，8位于底部偏右，9位于左下角，和文档中主副手掌传感器对应整手原点的各测点坐标参数一一对应，可直观呈现该部位测点的实际排布位置。"></td></tr><tr><td>1</td><td>26.98</td><td>3.75</td><td>46.37</td></tr><tr><td>2</td><td>26.73</td><td>-3.03</td><td>45.59</td></tr><tr><td>3</td><td>26.59</td><td>-9.31</td><td>42.91</td></tr><tr><td>4</td><td>28.48</td><td>9.49</td><td>38.31</td></tr><tr><td>5</td><td>28.25</td><td>0.64</td><td>38.28</td></tr><tr><td>6</td><td>27.71</td><td>-7.61</td><td>36.37</td></tr><tr><td>7</td><td>28.67</td><td>8.44</td><td>30.63</td></tr><tr><td>8</td><td>28.57</td><td>1.23</td><td>30.55</td></tr><tr><td>9</td><td>28.02 </td><td>-5.91</td><td>29.83</td></tr><tr><td rowspan="5"><b>侧手掌传感器</b></td><td rowspan="5">整手原点</td><td>0</td><td>22.14</td><td>-39.07</td><td>44.73</td><td rowspan="5"><img src="images/tactile-sensor/NvfJbf3B1orWHgxzGeactRQ0n0g.png" alt="这是XHAND 1 Pro触觉传感器侧手掌传感器的点位示意图，整体呈适配侧掌形态的弯曲弧形，主体传感区域为黑色，边缘带有一圈醒目的紫色轮廓。传感区域上沿纵向依次标注有红色的数字序号0、1、2、3、4，共5个测点标识，和文档中侧手掌传感器对应整手原点的测点定义相匹配，直观呈现了该款侧手掌触觉传感器测点的排布形态，辅助说明该传感器测点的分布布局。"></td></tr><tr><td>1</td><td>20.99</td><td>-41.21</td><td>54.41</td></tr><tr><td>2</td><td>19.78</td><td>-42.29</td><td>62.89</td></tr><tr><td>3</td><td>19.03</td><td>-42.07</td><td>71.4</td></tr><tr><td>4</td><td>18.91</td><td>-40.51</td><td>80.92</td></tr></tbody></table>

### 触觉仿真支持

目前已经提供可用的 XHAND 1 Pro 触觉仿真库（支持 Isaac Sim），如需获取请联系 [support@robotera.com](mailto:support@robotera.com)。

![这张图展示了XHAND 1 Pro触觉传感器对应的仿真机械手三维模型，该模型运行于Issac Sim仿真环境中。这款仿真机械手以黑绿配色为主，三根手指竖直伸展，其余手指弯曲后与拇指相触，比出OK手势，机械手表面的绿色块为仿真触觉感应区域，关节处为黑色的机械结构，局部搭配白色构件，整体在浅灰色背景下投射出清晰的阴影。画面右上角标注了该仿真场景运行的硬件设备与相关性能参数，直观呈现了XHAND 1 Pro触觉仿真库的可视化仿真效果。](images/tactile-sensor/JUGdbkrOPoOKURxdfrTc43gRnpd.jpg)

## 触觉反馈参数

### 在SDK中返回的参数格式

<table><colgroup><col/><col/><col/><col/></colgroup><thead><tr><th>参数名称</th><th>含义</th><th>单位转换</th><th>备注</th></tr></thead><tbody><tr><td>sProxData</td><td>接近觉</td><td>无单位，adc采样值</td><td></td></tr><tr><td>channelData</td><td>通道值，对应每一个物理点位，最后一位为接近觉</td><td>无单位，adc采样值</td><td><ol><li seq="1">数据长度</li></ol><img src="images/tactile-sensor/LNYobKPjaocEkFxr8TYczi7Mnbh.png" alt="这是一张表格图，用于说明不同类型XHAND 1 Pro触觉传感器的参数长度规格，对应文档中SDK返回的参数格式说明内容。表格第一行是表头，分为“传感器类型”“channel_data 长度”“sprox_data 长度”三列。其中，30号特殊传感器的channel_data长度为13、sprox_data长度为2；其他传感器的channel_data长度为11、sprox_data长度为1，对应文档中输出数组长度的相关描述，明确了不同传感器对应参数的长度差异。"><br/>输出数组的长度分为11、13，但有意义的读数以每个传感器实际的物理通道数量为准。<ol><li>数据类型：详见下方说明</li></ol></td></tr><tr><td>First_ydds_nf</td><td>第一感应单元法向力</td><td>除以1000为N</td><td></td></tr><tr><td>First_ydds_tf</td><td>第一感应单元切向力</td><td>除以1000为N</td><td></td></tr><tr><td>First_ydds_tfDir</td><td>第一感应单元切向力方向</td><td>单位为1°</td><td></td></tr><tr><td>Second_ydds_nf</td><td>第二感应单元法向力</td><td>除以1000为N</td><td></td></tr><tr><td>Second_ydds_tf</td><td>第二感应单元切向力</td><td>除以1000为N</td><td></td></tr><tr><td>Second_ydds_tfDir</td><td>第二感应单元切向力方向</td><td>单位为1°</td><td></td></tr><tr><td colspan="3">备注：只有指尖有第二感应单元</td><td></td></tr></tbody></table>

更多详情参考：[XHAND 1 Pro 灵巧手 SDK 使用文档](https://docs.cloud.robotera.com/manuals/XHAND-1-Pro/v1.0/)


channelData数据类型说明：

<table><colgroup><col/><col/><col/><col/><col/></colgroup><thead><tr><th></th><th>原始值</th><th>滤波值</th><th>基值</th><th>差值</th></tr></thead><tbody><tr><td>说明</td><td>芯片外设采集的输出，可以等效成该通道的电容值</td><td>比原始值平滑一点</td><td>传感器研发调试用，不建议客户使用</td><td>滤波值-基值，无符号</td></tr><tr><td>实现方式</td><td>参考[XHAND 1 Pro 产品说明书](https://docs.cloud.robotera.com/manuals/XHAND-1-Pro/v1.0/)设置寄存器</td><td>参考[XHAND 1 Pro 产品说明书](https://docs.cloud.robotera.com/manuals/XHAND-1-Pro/v1.0/)设置寄存器</td><td>参考[XHAND 1 Pro 产品说明书](https://docs.cloud.robotera.com/manuals/XHAND-1-Pro/v1.0/)设置寄存器</td><td>参考[XHAND 1 Pro 产品说明书](https://docs.cloud.robotera.com/manuals/XHAND-1-Pro/v1.0/)设置寄存器</td></tr></tbody></table>


### 指尖测点与三维力方向说明

5个指尖传感器（ID3，7，11，15，19）的测点分布与三维力方向说明如下图，通道0\~5分别对应CH0\~CH5的channelData的输出。

![](images/tactile-sensor/WbczbN7JRoxoRGx62igcoCgBneb.png)

### 指腹和手掌的测点和通道说明

指腹传感器分为两种，关节2指腹触觉传感器（ID2，6，10，14，18）、关节3指腹触觉传感器（ID1，5，9，13，17）。关节2指腹触觉传感器和关节3指腹触觉传感器的测点分布如下图，每个测点对应一个通道，测点0\~9=通道0\~9，对应CH0\~CH9的channelData的输出。

![这张图展示了关节2与关节3指腹触觉传感器的测点分布，整体传感器外壳为浅灰色，内部基底区域为绿色。所有测点均以醒目的红色数字依次标注，0~9共10个测点对应分布在三行三列的圆形点位，最下方另有一个长圆形的测点9，测点排布沿一条竖向红线对称，直观呈现了测点与对应通道的对应关系，清晰对应文档中“测点0~9依次对应通道0~9，关联CH0~CH9的channelData输出”的说明。](images/tactile-sensor/EnYfbHMSJo9qE7xqR06cLRydnrc.png)

手掌传感器分为三种，ID30（主手掌传感器），ID31（主副手掌传感器），ID32（侧手掌传感器）。测点分布如下图，以ID30为例，每个测点对应一个通道，测点0\~9=通道0\~9，对应CH0\~CH9的channelData的输出。

![画板](images/tactile-sensor/wb_BNIQwCYF4hzndcbtyh7cw7D7n2g.jpg)

### 如何转换为三维力

| Fz = nf        | 法向力直接作为Z轴分量 |
|-|-|
| Fx = tf × sin(tfdif)       | 切向力在X轴的投影 |
| Fy = tf × cos(tfdif)      | 切向力在Y轴的投影 |

### 清零命令的使用

我们提供对传感器的清零命令 sensor_clear，本质上相当于基线重置。用于在清除传感器的异常情况，包括残余力，零漂，温漂。

### 传感器固件升级

**温馨提示：**当前传感器固件有两个互不兼容的版本。为避免误升级，请勿自行操作升级；升级前请联系我方人员确认适配版本。联系时请提供设备型号、序列号及当前固件版本，谢谢配合。


## 版本信息

| 版本号 | 日期 | 修改内容 |
|-|-|-|
| V2.0 | 2026-11-26 | 模组介绍部分细节修正、模组规格细节修正、传感器尺寸修正、固件升级说明 |
| V2.1 | 2026-12-03 | 仿真补充、SDK返回参数补充说明、测点与通道说明、部分细节勘误 |
