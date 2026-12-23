![语言](https://img.shields.io/badge/语言-verilog_(IEEE1364_2001)-9A90FD.svg) ![部署](https://img.shields.io/badge/部署-vivado-FF1010.svg)

| [中文](#cn)  |  [English](#en)

<span id="cn">Xilinx系列FPGA纯VHDL代码解码MIPI视频，基于OV5640摄像头实现，提供3套工程源码和技术支持</span>
===========================

# 1、创作背景
FPGA实现MIPI视频解码现状：

MIPI视频解码分为D-PHY和CSI-2两大部分，其中D-PHY属于物理层，依托硬件，灵活性不高，方案不多；CSI-2属于协议层，依托代码，灵活性很高，方案很多；所以只要实现了D-PHY，MIPI-CSI解码其实就很灵活了；

第一种D-PHY方案是使用FPGA内部资源，目前FPGA内部继承了硬核MIPI D-PHY的可选方案还是很丰富，国产的高云、安路、易灵思等都有，Xilinx则只有UltraScale高端系列FPGA才有，该方案优点是设计简单，缺点是硬件成本较高；

第二种是使用专用的D-PHY芯片，比如MC20901，该方案优点是设计简单，缺点是硬件成本较高；

第三种是使用权电阻网络实现D-PHY功能，该方案是Xilinx官方推荐的一种简单、低速的D-PHY方案，通常用于测试，该方案优点是电路简单，硬件成本低，缺点是性能适中，无法用于高端场景；

本设计使用权电阻网络实现D-PHY功能；

D-PHY过后是协议层的CSI-2 RX解码，目前各大FPGA厂商几乎都有自己的IP核，当然，用户也可以自己用RTL实现CSI-2 RX解码；

本设计直接使用纯VHDL代码实现MIPI CSI-2 RX解码。

## 工程概述
本设计基于Xilinx系列FPGA的开发板采集OV5640摄像头MIPI视频并转换为HDMI输出显示；

其中MIPI CSI-2 RX解码部分采用纯VHDL代码实现，这是本设计的主要亮点；

本设计所包含的Xilinx系列FPGA型号很丰富，从Artix7到的Kintex7、Zynq7000等系列全都包含；

本设计提供完整的、上板验证过的vivado工程源文件，并提供配套的PDF版本的原理图，您可直接进行项目移植；

适用于在校学生、研究生项目开发，或者在职工程师做项目开发，加速您的项目开发进度，缩短您的项目开发进度；

可应用于医疗、军工等行业的数字成像和图像传输领域；

FPGA采集OV5640摄像头的2Lane MIPI视频，OV5640摄像头配置为MIPI模式，RAW10数据格式，引脚经过权电阻方案后接入FPGA的HS BANK的LVDS差分IO；

首先调用纯VHDL实现的、已封装为自定义IP Core的MIPI-DPHY IP核实现MIPI协议物理层解串和通道绑定融合功能；

然后调用纯VHDL实现的、已封装为自定义IP Core的MIPI-CSI2-RX IP核实现MIPI协议层解析功能，并提取出有效的像素数据以及行场等同步信号，输出接口已封装为AXI4-Stream；

然后调用纯VHDL实现的、已封装为自定义IP Core的RAW转RGB IP核实现WAR10数据到RGB数据的转换；

然后调用纯VHDL实现的、已封装为自定义IP Core的伽马校正 IP核实现伽马校正功能，使输出图像更符合人眼识别特征；

再调用Xilinx的VDMA IP实现图像三帧缓存功能；

再调用Xilinx的Video Timing Controller和AXI4-Stream toVideo Out IP实现视频流从AXI4-Stream到VGA时序的转换；

最后用调用纯verilog实现的HDMI转RGB模块将视频输出显示器显示；

整个工程调用MicroBlaze/Zynq软核做IP的配置，配置代码在Vitis SDK里以C语言软件代码的形式运行；

所以整个工程包括FPGA逻辑设计和Vitis SDK软件设计两部分，需要具备FPGA和嵌入式C语言的综合能力；

针对目前市面上主流的FPGA，本Xilinx系列FPGA解码OV5640-MIPI视频方案一共移植了3套工程源码，详情如下：

![](https://i-blog.csdnimg.cn/blog_migrate/fcacf586758e2d35f0a77ba265bfde1f.png)

现对上述13套工程源码做如下解释，方便读者理解：

工程源码1

FPGA开发板型号为Xilinx–Artix7–xc7a100tfgg484-2；

输入视频为OV5640摄像头，MIPI模式，2 Line，RAW10输出像素，分辨率配置为1280x720@60Hz；

经过VHDL实现的MIPI-DPHY IP核实现MIPI协议物理层解串和通道绑定融合功能；

再经过VHDL实现的MIPI-CSI2-RX IP核实现MIPI协议层解析功能；

再经过VHDL实现的RAW转RGB IP核实现WAR10数据到RGB数据的转换；

再经过VHDL实现的伽马校正 IP核实现伽马校正功能；

再经过VDMA实现视频三帧缓存，图像缓存介质为DDR3；

最后视频以HDMI接口输出，输出分辨率为1280x720@60Hz；

该方案适用于Xilinx 7系列FPGA的MIPI解码应用，需要运行MicroBlaze软核；

工程源码2

FPGA开发板型号为Xilinx–Kintex7–xc7k325tffg900-2；

输入视频为OV5640摄像头，MIPI模式，2 Line，RAW10输出像素，分辨率配置为1280x720@60Hz；

经过VHDL实现的MIPI-DPHY IP核实现MIPI协议物理层解串和通道绑定融合功能；

再经过VHDL实现的MIPI-CSI2-RX IP核实现MIPI协议层解析功能；

再经过VHDL实现的RAW转RGB IP核实现WAR10数据到RGB数据的转换；

再经过VHDL实现的伽马校正 IP核实现伽马校正功能；

再经过VDMA实现视频三帧缓存，图像缓存介质为DDR3；

最后视频以HDMI接口输出，输出分辨率为1280x720@60Hz；

该方案适用于Xilinx 7系列FPGA的MIPI解码应用，需要运行MicroBlaze软核；

工程源码3

FPGA开发板型号为Xilinx--Zynq7020--xc7z020clg400-2；

输入视频为OV5640摄像头，MIPI模式，2 Line，RAW10输出像素，分辨率配置为1280x720@60Hz；

经过VHDL实现的MIPI-DPHY IP核实现MIPI协议物理层解串和通道绑定融合功能；

再经过VHDL实现的MIPI-CSI2-RX IP核实现MIPI协议层解析功能；

再经过VHDL实现的RAW转RGB IP核实现WAR10数据到RGB数据的转换；

再经过VHDL实现的伽马校正 IP核实现伽马校正功能；

再经过VDMA实现视频三帧缓存，图像缓存介质为DDR3；

最后视频以HDMI接口输出，输出分辨率为1280x720@60Hz；

该方案适用于Xilinx 7系列FPGA的MIPI解码应用，需要运行Zynq软核；

## 免责声明
本工程及其源码即有自己写的一部分，也有网络公开渠道获取的一部分(包括CSDN、Xilinx官网、Altera官网以及其他开源免费获取渠道等等)，若大佬们觉得有所冒犯，请私信批评教育；

部分模块源码转载自上述网络，版权归原作者所有，如有侵权请联系我们删除；

基于此，本工程及其源码仅限于读者或粉丝个人学习和研究，若由于读者或粉丝自身原因用于商业用途所导致的法律问题，与本博客及博主无关，请谨慎使用。

# 2、相关方案推荐
## 我已有的所有FPGA工程源码总目录----方便你快速找到自己喜欢的项目
其实一直有朋友反馈，说我的博客文章太多了，看得一头雾水，不方便快速定位找到自己想要的项目，所以本博文置顶，列出我目前已有的所有项目，并给出总目录，每个项目的文章链接，当然，本博文实时更新。以下是博客地址：

[点击直接前往](https://blog.csdn.net/qq_41667729/article/details/136248861)

## 我这里已有的 MIPI 编解码方案
我这里目前已有丰富的基于FPGA的MIPI编解码方案，主要是MIPI解码的，既有纯vhdl实现的MIPI解码，也有调用Xilinx官方IP实现的MIPI解码，既有2line的MIPI解码，也有4line的MIPI解码，既有4K分辨率的MIPI解码，也有小到720P分辨率的MIPI解码，既有基于Xilinx平台FPGA的MIPI解码也有基于Altera平台FPGA的MIPI解码，还有基于Lattice平台FPGA的MIPI解码，还有国产FPGA的MIPI解码方案，基于此，我专门建了一个MIPI编解码的专栏，并将MIPI编解码的博客都放到了专栏里整理，对FPGA编解码MIPI有项目需求或学习兴趣的兄弟可以去我的专栏看看，专栏地址如下：

[点击直接前往专栏](https://blog.csdn.net/qq_41667729/category_12243354.html?spm=1001.2014.3001.5482)

# 3、纯VHDL代码解码MIPI方案--性能及其优越性
表现如下：
1：纯VHDL代码实现，学习性和阅读性很强；

2：移植性还可以，只要兼容Xilinx解串源语的FPGA均可移植；

3：算法很强，标准的CSI2接收协议实现解码；

4：实用性很强，采用OV5640摄像头作为输入(主要是便宜)，不同于市面上验证性和实验性的工程，本设计直接面向实用工程，贴近真实项目，做类似项目的兄弟可直接拿去用，一个月工资直接拿到手；

5：支持高达1920X1080分辨率的MIPI视频解码；

6：时序收敛很到位，考虑到MIPI协议的复杂性和时序的高要求，所以没有采用时序收敛不强的verilog，而是VHDL，虽然阅读性可能会低一些，但用户只需要知道用户接口即可，并不需要去看内部的复杂代码；

7：使用方便，虽然是VHDL代码实现，但均已封装为自定义IP，用户无需关心代码实现的复杂逻辑，仅需调用IP，通过UI界面配置即可使用，当然，如果你想看里面的源码依然可以直接打开观看；

# 4、详细设计方案

## 设计原理框图
设计原理框图如下：

![](https://i-blog.csdnimg.cn/blog_migrate/beadc665726d4af67913ce74a2d2b18c.png)

## OV5640及其配置
输入视频采用廉价的OV5640摄像头模组，配置为MIPI模式，2 Lane，数据格式为RAW10，线速率为1000Mbps，视频分辨率为1280X720，一个时钟一个像素，OV5640需要SCCB总线配置才能运行，该总线等价于I2C总线，纯FPGA的工程调用AXI-GPIO模拟I2C；

利用Vitis软件配置OV5640；Zynq的工程使用PS端自带的i2c片内外资源，利用Vitis软件配置OV5640，配置部分代码有C语言实现；

具体参考Vitis程序；

## MIPI-DPHY硬件权电阻方案
使用Xilinx官方推荐的权电阻硬件方案将输入的差分MIPI对恢复HS和PL，原理图部分截图如下：

![](https://i-blog.csdnimg.cn/blog_migrate/b76087882312338c5c3d90dc7dde8ba7.png)

注意：权电阻方案只在低速率的MIPI模式下可用，高速率的MIPI请用专用芯片实现，比如MC20001，MC系列这种方案可以支持到2Gbps/Lane速率以上，只要FPGA的IO速率够用；

## MIPI-DPHY 模块
关于MIPI D-PHY，网上介绍原理和概念的文章一大堆，在此不再重复，这里重点介绍用FPGA实现；

MIPI-DPHY 模块实现MIPI协议物理层解串和通道绑定融合功能；采用纯VHDL代码实现，为了照顾大家不习惯阅读VHDL代码的习惯，我们已经将改部分代码封装成为了自定义IP，用户无需关心代码实现的复杂逻辑，仅需调用IP，通过UI界面配置即可使用；

当然，如果你想看里面的源码依然可以直接打开观看；本MIPI D-PHY只能支持1 line或者2 line的MIPI视频；参考时钟为200M，本工程中的D-PHY自定义IP调用如下：

![](https://i-blog.csdnimg.cn/blog_migrate/9663e996326972701cdb1d34553242e4.png)
![](https://i-blog.csdnimg.cn/blog_migrate/a90ace6a0233713720267ec050612b2f.png)

MIPI D-PHY纯VHDL源码如下：

![](https://i-blog.csdnimg.cn/blog_migrate/647d68ae53a78c3348e072495d3d41e9.png)

在本工程的纯VHDL代码解码MIPI视频架构中，MIPI D-PHY模块调用如下：

![](https://i-blog.csdnimg.cn/blog_migrate/1d302fcd7f223b299bfc76ca8992264f.png)

## MIPI-CSI-2-RX 模块
关于MIPI CSI-2-RX，网上介绍原理和概念的文章一大堆，在此不再重复，这里重点介绍用FPGA实现；

MIPI-CSI-2-RX 模块实现MIPI协议层解析功能，并提取出有效的像素数据以及行场等同步信号，并封装为AXI4-Stream接口协议输出，采用纯VHDL代码实现，为了照顾大家不习惯阅读VHDL代码的习惯，我们已经将改部分代码封装成为了自定义IP，用户无需关心代码实现的复杂逻辑，仅需调用IP，通过UI界面配置即可使用；

当然，如果你想看里面的源码依然可以直接打开观看；本MIPI CSI-2-RX只能支持1 line或者2 line的MIPI视频，数据格式支持RAW10；

本工程中的CSI-2-RX自定义IP调用如下：

![](https://i-blog.csdnimg.cn/blog_migrate/548189adaebbd5db4e942bd7ded97279.png)

MIPI CSI-2-RX纯VHDL源码如下：

![](https://i-blog.csdnimg.cn/blog_migrate/b43610a195968a205431403fc5025961.png)

在本工程的纯VHDL代码解码MIPI视频架构中，MIPI CSI-2-RX模块调用如下：

![](https://i-blog.csdnimg.cn/blog_migrate/99847869f4dbf037325614adbdbf3433.png)

## Bayer转RGB模块
关于MIPI Bayer转RGB，网上介绍原理和概念的文章一大堆，在此不再重复，这里重点介绍用FPGA实现；

Bayer转RGB模块实现WAR10数据到RGB888数据的转换，采用纯VHDL代码实现，为了照顾大家不习惯阅读VHDL代码的习惯，我们已经将改部分代码封装成为了自定义IP，用户无需关心代码实现的复杂逻辑，仅需调用IP，通过UI界面配置即可使用；

当然，如果你想看里面的源码依然可以直接打开观看；

本工程中的Bayer转RGB自定义IP调用如下：

![](https://i-blog.csdnimg.cn/blog_migrate/2353f94ce5c7358d4206279bc318cb5e.png)

MIPI Bayer转RGB纯VHDL源码如下：

![](https://i-blog.csdnimg.cn/blog_migrate/5cfc77cb790187805cfec889d406a57f.png)

代码层面很简单，将输入视频存入RAM中，然后采用插值方式补齐RGB即可；输出数据位宽为32为，其中最高两位为填充数据，可丢弃不用，低30位数据为RGB顺序，每个颜色分量10 bit；

在本工程的纯VHDL代码解码MIPI视频架构中，Bayer转RGB模块调用如下：

![](https://i-blog.csdnimg.cn/blog_migrate/f747b19a4767b2e67626d3e1714a1c1a.png)

## 伽马矫正模块
关于MIPI 伽马矫正，网上介绍原理和概念的文章一大堆，在此不再重复，这里重点介绍用FPGA实现；

伽马矫正模块实现伽马校正功能，使输出图像更符合人眼识别特征；

我们采用纯VHDL代码实现MIPI 伽马矫正功能，为了照顾大家不习惯阅读VHDL代码的习惯，我们已经将改部分代码封装成为了自定义IP，用户无需关心代码实现的复杂逻辑，仅需调用IP，通过UI界面配置即可使用；

当然，如果你想看里面的源码依然可以直接打开观看；

本工程中的伽马矫正自定义IP调用如下：

![](https://i-blog.csdnimg.cn/blog_migrate/31fb7496f417fd77dd75ac3edcbd0829.png)

MIPI 伽马矫正纯VHDL源码如下：

![](https://i-blog.csdnimg.cn/blog_migrate/15def52a071e1c527e8d86fe2b404b7a.png)

代码层面，将RGB的10 bit颜色分量减为8 bit，输出图像顺序为RBG，所以还需调用Xilinx官方的AXI4-Stream Subset Converter IP核将视频顺序调整为RGB；伽马矫正需要在SDK中配置；

在本工程的纯VHDL代码解码MIPI视频架构中，Bayer转RGB模块调用如下：

![](https://i-blog.csdnimg.cn/blog_migrate/7f8f2539413eefe77d88da0d3dd1c202.png)

## VDMA图像缓存
调用Xilinx的VDMA IP实现图像三帧缓存功能，该IP通过Vitis的C代码软件配置；VDMA调用和C代码软件配置代码截图如下：

![](https://i-blog.csdnimg.cn/blog_migrate/7b790ea9cd9ab3f5aa8614a6a3db144a.png)

## AXI4-Stream toVideo Out
再调用Xilinx的Video Timing Controller和AXI4-Stream toVideo Out IP实现视频流从AXI4-Stream到VGA时序的转换；
Video Timing Controller配置为1280x720@60Hz，输出分辨率为1280x720@60Hz；这两个IP不需要软件配置；
Video Timing Controller和AXI4-Stream toVideo Out调用截图如下：

![](https://i-blog.csdnimg.cn/blog_migrate/093874d00453f63849eca16d047e3657.png)

## HDMI输出
最后用纯verilog实现的HDMI发送模块将视频输出显示器显示，该IP最大输出分辨率只支持1920*1080@60Hz；
IP调用截图如下：

![](https://i-blog.csdnimg.cn/blog_migrate/b31069a21fb15fe9fafe7261e64fc49e.png)

## 工程源码架构
该工程由vivado Block Design设计和SDK软件设计构成；

vivado Block Design设计主要是MIPI解码、ISP处理、图像缓存、图像输出等逻辑部分设计；

SDK软件设计主要是对Block Design设计中使用到的各种IP进行初始化和配置；

以工程3为例，vivado Block Design设计架构如下：

![](https://i-blog.csdnimg.cn/blog_migrate/aadddbda2cfc57dce7537f2991570a14.png)

以工程3为例，综合后的工程代码架构如下：

![](https://i-blog.csdnimg.cn/blog_migrate/f1fcf1dd76fe0e8a9d09cec13bdd1e8b.png)

以工程3为例，SDK C语言软件是为了配置FPGA调用的IP，用SDK 打开即可查看，代码内容如下：

![](https://i-blog.csdnimg.cn/blog_migrate/9b6c95dc1401dd80c0d7f1e219a01e70.png)

# 5、vivado工程1介绍-Artix7-100T
开发板FPGA型号：Xilinx–Artix7–xc7a100tfgg484-2；

开发环境：Vivado2019.1；

输入：OV5640摄像头--MIPI--2 Line--RAW10-1280x720@60Hz；

输出：HDMI ，分辨率1280x720@60Hz；

MIPI-D-PHY方案：硬件全电阻网络方案，配合VHDL代码解析；

MIPI-CSI-2-RX方案：纯VHDL代码实现，已封装为自定义IP Core；

ISP图像处理：Bayer转RGB处理，伽马矫正处理，纯VHDL代码实现，已封装为自定义IP Core；

应用：Xilinx系列FPGA解码MIPI视频；

工程代码架构请参考第4章节的《工程源码架构》小节内容；

工程的资源消耗和功耗如下：

![](https://i-blog.csdnimg.cn/blog_migrate/778ca3ea522b36283359ac7c1eb44fea.png)

# 6、vivado工程2介绍-Kintex7
开发板FPGA型号：Xilinx–Kintex7–xc7k325tffg900-2；

开发环境：Vivado2019.1；

输入：OV5640摄像头--MIPI--2 Line--RAW10-1280x720@60Hz；

输出：HDMI ，分辨率1280x720@60Hz；

MIPI-D-PHY方案：硬件全电阻网络方案，配合VHDL代码解析；

MIPI-CSI-2-RX方案：纯VHDL代码实现，已封装为自定义IP Core；

ISP图像处理：Bayer转RGB处理，伽马矫正处理，纯VHDL代码实现，已封装为自定义IP Core；

应用：Xilinx系列FPGA解码MIPI视频；

工程代码架构请参考第4章节的《工程源码架构》小节内容；

工程的资源消耗和功耗如下：

![](https://i-blog.csdnimg.cn/blog_migrate/7bbd4b357cf94e757acc55b4f3f318a5.png)

# 7、vivado工程3介绍-Zynq7020
开发板FPGA型号：Xilinx--Zynq7020--xc7z020clg400-2；

开发环境：Vivado2019.1；

输入：OV5640摄像头--MIPI--2 Line--RAW10-1280x720@60Hz；

输出：HDMI ，分辨率1280x720@60Hz；

MIPI-D-PHY方案：硬件全电阻网络方案，配合VHDL代码解析；

MIPI-CSI-2-RX方案：纯VHDL代码实现，已封装为自定义IP Core；

ISP图像处理：Bayer转RGB处理，伽马矫正处理，纯VHDL代码实现，已封装为自定义IP Core；

应用：Xilinx系列FPGA解码MIPI视频；

工程代码架构请参考第4章节的《工程源码架构》小节内容；

工程的资源消耗和功耗如下：

![](https://i-blog.csdnimg.cn/blog_migrate/cf31d2faea1dc9e27706c03700d05074.png)

# 8、工程移植说明
## vivado版本不一致处理
1：如果你的vivado版本与本工程vivado版本一致，则直接打开工程；

2：如果你的vivado版本低于本工程vivado版本，则需要打开工程后，点击文件-->另存为；但此方法并不保险，最保险的方法是将你的vivado版本升级到本工程vivado的版本或者更高版本；

![](https://i-blog.csdnimg.cn/blog_migrate/bc48ac9fcff3ccf75afc3b8c93903943.png)

3：如果你的vivado版本高于本工程vivado版本，解决如下：

![](https://i-blog.csdnimg.cn/blog_migrate/5339765854d33895fd1ef5f32b7c7316.png)

打开工程后会发现IP都被锁住了，如下：

![](https://i-blog.csdnimg.cn/blog_migrate/2ac63999d842a4c6fb1d7380d6ca5e97.png)

此时需要升级IP，操作如下：

![](https://i-blog.csdnimg.cn/blog_migrate/89ba314f110850af150597ba2bc53bc5.png)
![](https://i-blog.csdnimg.cn/blog_migrate/927dd0bd87ca3d4e31ff5dfd91915c65.png)
## FPGA型号不一致处理
如果你的FPGA型号与我的不一致，则需要更改FPGA型号，操作如下：

![](https://i-blog.csdnimg.cn/blog_migrate/bfd4a4312f7a07d96dbdf352ca7cdf56.png)
![](https://i-blog.csdnimg.cn/blog_migrate/62e7842d8f47097e251eab0531279f6c.png)
![](https://i-blog.csdnimg.cn/blog_migrate/1a056eeffb8fd0c0e59755520973eb2c.png)

更改FPGA型号后还需要升级IP，升级IP的方法前面已经讲述了；

## 其他注意事项
1：由于每个板子的DDR不一定完全一样，所以MIG IP需要根据你自己的原理图进行配置，甚至可以直接删掉我这里原工程的MIG并重新添加IP，重新配置；

2：根据你自己的原理图修改引脚约束，在xdc文件中修改即可；

3：纯FPGA移植到Zynq需要在工程中添加zynq软核；

# 9、上板调试验证
## 准备工作
需要准备的器材如下：

FPGA开发板，可以自己准备，也可以购买本博主使用的同款开发板，省事儿；

MIPI-OV5640摄像头，可以自己准备，也可以购买本博主使用的同款开发板，省事儿；

HDMI显示器；

MIPI-OV5640摄像头与开发板连接如下：

![](https://i-blog.csdnimg.cn/blog_migrate/4ca696ae1734dd7633e09b4156042c29.jpeg#pic_center)

然后上电并下载bit测试；

## 上板调试-视频演示
视频如下：

[点击前往观看](https://live.csdn.net/v/embed/388819)

# 10、工程代码获取
代码太大，无法邮箱发送，以百度网盘链接方式发送；

网盘资料如下：

![](https://i-blog.csdnimg.cn/blog_migrate/6aadcbf1329479e7465fc63afcd2202f.png)

工程代码可直接到阿里巴巴旗下的淘宝购买；

购买链接如下：

[点击前往购买](https://item.taobao.com/item.htm?ft=t&id=819527004074)

# 相关链接
本博主所有FPGA工程源码总目录-方便你快速找到自己喜欢的项目：

https://blog.csdn.net/qq_41667729/article/details/136248861

本博主阿里巴巴旗下淘宝主页：

https://shop383361986.taobao.com/category.htm?spm=pc_detail.30350276.shop_block.dshopinfo.23f27dd68UlkDT&topIds=705256298361　

<span id="en">Pure-VHDL MIPI Video Decoding on Xilinx FPGAs with the OV5640 Camera -- Three Project Source Releases and Technical Support</span>
===========================

# 1. Background
Current state of MIPI video decoding on FPGAs:

MIPI video decoding consists of two parts: D-PHY and CSI-2. D-PHY is the physical layer, which depends on hardware and therefore offers limited flexibility and few implementation options; CSI-2 is the protocol layer, implemented in logic, which offers high flexibility and many possible architectures. Once the D-PHY is in place, MIPI CSI-2 decoding becomes highly flexible;

The first D-PHY option uses resources inside the FPGA. There is now a wide choice of FPGAs integrating a hardened MIPI D-PHY, including domestic devices from Gowin, Anlogic and Efinix; at Xilinx, only the high-end UltraScale families offer it. This option is simple to design but has a higher hardware cost;

The second option uses a dedicated D-PHY device such as the MC20901. It is likewise simple to design but carries a higher hardware cost;

The third option implements the D-PHY with a passive resistor network. Recommended by Xilinx as a simple, low-speed D-PHY solution, it is typically used for test and evaluation. Its advantages are a simple circuit and low hardware cost; its limitations are moderate performance and unsuitability for high-end applications;

This design uses the resistor network to implement the D-PHY function;

Beyond the D-PHY comes CSI-2 RX decoding at the protocol layer. Nearly every major FPGA vendor now offers its own IP core, although users may of course implement a CSI-2 RX decoder in RTL themselves;

This design implements MIPI CSI-2 RX decoding entirely in pure VHDL.

## Project Overview
This design captures MIPI video from an OV5640 camera on Xilinx FPGA development boards and converts it to HDMI output for display;

The MIPI CSI-2 RX decoding section is implemented entirely in pure VHDL, which is the main highlight of this design;

A wide range of Xilinx FPGA families is covered, including Artix7, Kintex7 and Zynq7000;

Complete, board-validated Vivado project sources are provided together with the schematics in PDF format, so the design can be ported directly;

It is intended for undergraduate and postgraduate project work as well as for practicing engineers, accelerating development and shortening time-to-market;

Target applications include digital imaging and image transmission in the medical and defense industries;

The FPGA captures 2-lane MIPI video from the OV5640, which is configured for MIPI mode with RAW10 data format; its pins pass through the resistor network and connect to LVDS differential I/Os in a high-speed (HS) bank of the FPGA;

First, a pure-VHDL custom IP core -- the MIPI-DPHY IP core -- performs physical-layer deserialization and lane alignment/merging of the MIPI protocol;

Then a pure-VHDL custom IP core -- the MIPI-CSI2-RX IP core -- parses the MIPI protocol layer, extracts valid pixel data and line/frame synchronization signals, with the output interface packaged as AXI4-Stream;

Then a pure-VHDL custom IP core -- the RAW-to-RGB IP core -- converts RAW10 data to RGB;

Then a pure-VHDL custom IP core -- the gamma correction IP core -- performs gamma correction so that the output image better matches the perceptual characteristics of the human eye;

The Xilinx VDMA IP then implements triple-frame buffering;

The Xilinx Video Timing Controller and AXI4-Stream to Video Out IPs then convert the video stream from AXI4-Stream to VGA timing;

Finally, a pure-Verilog HDMI TX module drives the video to a monitor;

A MicroBlaze soft processor or the Zynq PS configures the IP cores; the configuration code runs as C software in Vitis SDK;

The complete design therefore comprises both FPGA logic design and Vitis SDK software design, requiring combined FPGA and embedded-C expertise;

For the mainstream FPGAs available today, this Xilinx OV5640-MIPI video decoding solution has been ported into three complete project source releases, as listed below:

![Overview of the three ported project variants](./figures/fig_project_list_EN.png)

The three project source releases listed above are explained below for clarity:

Project 1

The FPGA development board is a Xilinx--Artix7--xc7a100tfgg484-2;

The input video comes from an OV5640 camera in MIPI mode, 2 lanes, RAW10 pixel output, configured for 1280x720@60Hz;

The VHDL-implemented MIPI-DPHY IP core performs physical-layer deserialization and lane alignment/merging of the MIPI protocol;

The VHDL-implemented MIPI-CSI2-RX IP core then parses the MIPI protocol layer;

The VHDL-implemented RAW-to-RGB IP core then converts RAW10 data to RGB;

The VHDL-implemented gamma correction IP core then performs gamma correction;

VDMA then implements triple-frame buffering, with DDR3 as the frame buffer memory;

Finally the video is output over HDMI at 1280x720@60Hz;

This solution targets MIPI decoding applications on Xilinx 7-series FPGAs and requires a MicroBlaze soft processor;

Project 2

The FPGA development board is a Xilinx--Kintex7--xc7k325tffg900-2;

The input video comes from an OV5640 camera in MIPI mode, 2 lanes, RAW10 pixel output, configured for 1280x720@60Hz;

The VHDL-implemented MIPI-DPHY IP core performs physical-layer deserialization and lane alignment/merging of the MIPI protocol;

The VHDL-implemented MIPI-CSI2-RX IP core then parses the MIPI protocol layer;

The VHDL-implemented RAW-to-RGB IP core then converts RAW10 data to RGB;

The VHDL-implemented gamma correction IP core then performs gamma correction;

VDMA then implements triple-frame buffering, with DDR3 as the frame buffer memory;

Finally the video is output over HDMI at 1280x720@60Hz;

This solution targets MIPI decoding applications on Xilinx 7-series FPGAs and requires a MicroBlaze soft processor;

Project 3

The FPGA development board is a Xilinx--Zynq7020--xc7z020clg400-2;

The input video comes from an OV5640 camera in MIPI mode, 2 lanes, RAW10 pixel output, configured for 1280x720@60Hz;

The VHDL-implemented MIPI-DPHY IP core performs physical-layer deserialization and lane alignment/merging of the MIPI protocol;

The VHDL-implemented MIPI-CSI2-RX IP core then parses the MIPI protocol layer;

The VHDL-implemented RAW-to-RGB IP core then converts RAW10 data to RGB;

The VHDL-implemented gamma correction IP core then performs gamma correction;

VDMA then implements triple-frame buffering, with DDR3 as the frame buffer memory;

Finally the video is output over HDMI at 1280x720@60Hz;

This solution targets MIPI decoding applications on Xilinx 7-series FPGAs and requires the Zynq processing system (PS);

## Disclaimer
This project and its source code consist partly of my own work and partly of material obtained from public sources (including CSDN, the Xilinx and Altera websites, and other open/free channels). If any original author considers this inappropriate, please contact me privately so that I can correct it;

Some module sources are reproduced from the above sources and remain the property of their original authors; please contact me for removal in the event of infringement;

Accordingly, this project and its source code are provided for the personal study and research of readers only. Any legal issues arising from commercial use by readers are the sole responsibility of the user and are unrelated to this blog or its author. Please use with care.

# 2. Related Solutions
## Master Index of All My FPGA Project Sources ---- Find the Project You Want Quickly
Readers have often told me that my blog has so many posts that it is hard to locate a specific project quickly. This post is therefore pinned as a master index listing all projects I currently offer, with a link to each article; it is updated continuously. Blog address:

[Go to the post](https://blog.csdn.net/qq_41667729/article/details/136248861)

## MIPI Encode/Decode Solutions Available Here
I offer a broad set of FPGA-based MIPI encode/decode solutions, mainly MIPI decoding: pure-VHDL MIPI decoding as well as decoding using official Xilinx IPs; 2-lane and 4-lane MIPI decoding; resolutions from 4K down to 720P; MIPI decoding on Xilinx, Altera and Lattice FPGAs, plus solutions on domestic FPGAs. I have created a dedicated column for MIPI encoding/decoding and collected all related posts there. Readers with project requirements or an interest in FPGA-based MIPI encoding/decoding are welcome to visit the column:

[Go to the column](https://blog.csdn.net/qq_41667729/category_12243354.html?spm=1001.2014.3001.5482)

# 3. Pure-VHDL MIPI Decoding Solution -- Performance and Advantages
The advantages are as follows:
1: Implemented entirely in pure VHDL, which makes the code highly instructive and readable;

2: Reasonably portable -- it can be ported to any FPGA that supports the Xilinx deserialization primitives;

3: A robust algorithm implements decoding according to the standard CSI-2 receiver protocol;

4: Highly practical -- the OV5640 camera (chosen mainly for its low cost) is used as the input. Unlike proof-of-concept or experimental projects on the market, this design targets real engineering applications and closely matches actual projects; engineers working on similar projects can use it directly, saving weeks of development effort;

5: Supports MIPI video decoding at resolutions up to 1920x1080;

6: Timing closure is well under control. Given the complexity of the MIPI protocol and its demanding timing requirements, VHDL was chosen rather than Verilog, which is weaker in timing closure; readability may be slightly lower, but users only need to understand the user interface and do not need to inspect the complex internal code;

7: Easy to use -- although implemented in VHDL, all modules are packaged as custom IP cores; users need not deal with the complex internal logic, and simply instantiate the IP and configure it through the GUI; the source code is of course still available for inspection;

# 4. Detailed Design

## Design Block Diagram
The design block diagram is shown below:

![Pure-VHDL MIPI decoding design block diagram](./figures/fig_block_diagram_EN.png)

## OV5640 and Its Configuration
The input video uses a low-cost OV5640 camera module configured for MIPI mode, 2 lanes, RAW10 data format, 1000 Mbps lane rate, 1280x720 video resolution and one pixel per clock. The OV5640 requires configuration over the SCCB bus, which is equivalent to I2C; the pure-FPGA projects use AXI GPIO to emulate I2C;

Vitis software configures the OV5640; the Zynq projects use the on-chip I2C peripheral of the PS, with the OV5640 configured by Vitis software, and part of the configuration code implemented in C;

Refer to the Vitis application for details;

## MIPI D-PHY Hardware Resistor-Network Solution
The Xilinx-recommended resistor-network hardware solution recovers the HS and LP (low-power) signals from the incoming differential MIPI pairs; a schematic excerpt is shown below:

![Schematic excerpt of the resistor-network D-PHY solution](https://i-blog.csdnimg.cn/blog_migrate/b76087882312338c5c3d90dc7dde8ba7.png)

## MIPI D-PHY Module
There are countless online articles explaining the principles and concepts of the MIPI D-PHY, so they are not repeated here; the focus is on the FPGA implementation;

The MIPI-DPHY module performs physical-layer deserialization and lane alignment/merging of the MIPI protocol. It is implemented in pure VHDL; to accommodate readers who are not accustomed to reading VHDL, this portion of the code has been packaged as a custom IP core, so users need not deal with the complex internal logic and simply instantiate and configure the IP through the GUI;

The source code is of course still available for inspection; this MIPI D-PHY supports only 1-lane or 2-lane MIPI video; the reference clock is 200 MHz. The D-PHY custom IP instantiation in this project is shown below:

![MIPI D-PHY custom IP core instantiation](https://i-blog.csdnimg.cn/blog_migrate/9663e996326972701cdb1d34553242e4.png)
![MIPI D-PHY custom IP core configuration](https://i-blog.csdnimg.cn/blog_migrate/a90ace6a0233713720267ec050612b2f.png)

The pure-VHDL MIPI D-PHY source code is shown below:

![Pure-VHDL MIPI D-PHY source code](https://i-blog.csdnimg.cn/blog_migrate/647d68ae53a78c3348e072495d3d41e9.png)

The MIPI D-PHY module within the pure-VHDL MIPI video decoding architecture of this project is instantiated as follows:

![MIPI D-PHY module in the pure-VHDL decoding architecture](https://i-blog.csdnimg.cn/blog_migrate/1d302fcd7f223b299bfc76ca8992264f.png)

## MIPI CSI-2 RX Module
There are countless online articles explaining the principles and concepts of MIPI CSI-2 RX, so they are not repeated here; the focus is on the FPGA implementation;

The MIPI-CSI-2-RX module parses the MIPI protocol layer, extracts the valid pixel data together with line/frame (horizontal/vertical) synchronization signals, and outputs them over an AXI4-Stream interface. It is implemented in pure VHDL; to accommodate readers who are not accustomed to reading VHDL, this portion of the code has been packaged as a custom IP core, so users need not deal with the complex internal logic and simply instantiate and configure the IP through the GUI;

The source code is of course still available for inspection; this MIPI CSI-2-RX supports only 1-lane or 2-lane MIPI video and the RAW10 data format;

The CSI-2-RX custom IP instantiation in this project is shown below:

![MIPI CSI-2 RX custom IP core instantiation](https://i-blog.csdnimg.cn/blog_migrate/548189adaebbd5db4e942bd7ded97279.png)

The pure-VHDL MIPI CSI-2-RX source code is shown below:

![Pure-VHDL MIPI CSI-2 RX source code](https://i-blog.csdnimg.cn/blog_migrate/b43610a195968a205431403fc5025961.png)

The MIPI CSI-2-RX module within the pure-VHDL MIPI video decoding architecture of this project is instantiated as follows:

![MIPI CSI-2 RX module in the pure-VHDL decoding architecture](https://i-blog.csdnimg.cn/blog_migrate/99847869f4dbf037325614adbdbf3433.png)

## Bayer-to-RGB Module
There are countless online articles explaining the principles and concepts of MIPI Bayer-to-RGB conversion, so they are not repeated here; the focus is on the FPGA implementation;

The Bayer-to-RGB module converts RAW10 data to RGB888. It is implemented in pure VHDL; to accommodate readers who are not accustomed to reading VHDL, this portion of the code has been packaged as a custom IP core, so users need not deal with the complex internal logic and simply instantiate and configure the IP through the GUI;

The source code is of course still available for inspection;

The Bayer-to-RGB custom IP instantiation in this project is shown below:

![Bayer-to-RGB custom IP core instantiation](https://i-blog.csdnimg.cn/blog_migrate/2353f94ce5c7358d4206279bc318cb5e.png)

The pure-VHDL MIPI Bayer-to-RGB source code is shown below:

![Pure-VHDL Bayer-to-RGB source code](https://i-blog.csdnimg.cn/blog_migrate/5cfc77cb790187805cfec889d406a57f.png)

At the code level the design is straightforward: the input video is stored in RAM and interpolation is used to reconstruct the RGB components; the output data width is 32 bits, of which the two most significant bits are padding and can be discarded, while the lower 30 bits carry RGB data with a 10-bit width for each color component;

The Bayer-to-RGB module within the pure-VHDL MIPI video decoding architecture of this project is instantiated as follows:

![Bayer-to-RGB module in the pure-VHDL decoding architecture](https://i-blog.csdnimg.cn/blog_migrate/f747b19a4767b2e67626d3e1714a1c1a.png)

## Gamma Correction Module
There are countless online articles explaining the principles and concepts of MIPI gamma correction, so they are not repeated here; the focus is on the FPGA implementation;

The gamma correction module performs gamma correction so that the output image better matches the perceptual characteristics of the human eye;

We implement MIPI gamma correction in pure VHDL; to accommodate readers who are not accustomed to reading VHDL, this portion of the code has been packaged as a custom IP core, so users need not deal with the complex internal logic and simply instantiate and configure the IP through the GUI;

The source code is of course still available for inspection;

The gamma correction custom IP instantiation in this project is shown below:

![Gamma correction custom IP core instantiation](https://i-blog.csdnimg.cn/blog_migrate/31fb7496f417fd77dd75ac3edcbd0829.png)

The pure-VHDL MIPI gamma correction source code is shown below:

![Pure-VHDL gamma correction source code](https://i-blog.csdnimg.cn/blog_migrate/15def52a071e1c527e8d86fe2b404b7a.png)

At the code level, the 10-bit RGB color components are reduced to 8 bits and the output color order is RBG, so the official Xilinx AXI4-Stream Subset Converter IP core is also required to reorder the video to RGB; gamma correction must be configured in the SDK;

The Bayer-to-RGB module within the pure-VHDL MIPI video decoding architecture of this project is instantiated as follows:

![Gamma correction module in the pure-VHDL decoding architecture](https://i-blog.csdnimg.cn/blog_migrate/7f8f2539413eefe77d88da0d3dd1c202.png)

## VDMA Frame Buffering
The Xilinx VDMA IP implements triple-frame buffering and is configured by C code in Vitis; the VDMA instantiation and C configuration code are shown below:

![VDMA instantiation and C configuration code](https://i-blog.csdnimg.cn/blog_migrate/7b790ea9cd9ab3f5aa8614a6a3db144a.png)

## AXI4-Stream to Video Out
The Xilinx Video Timing Controller and AXI4-Stream to Video Out IPs then convert the video stream from AXI4-Stream to VGA timing;
The Video Timing Controller is configured for 1280x720@60Hz with an output resolution of 1280x720@60Hz; neither IP requires software configuration;
The Video Timing Controller and AXI4-Stream to Video Out instantiations are shown below:

![Video Timing Controller and AXI4-Stream to Video Out instantiation](https://i-blog.csdnimg.cn/blog_migrate/093874d00453f63849eca16d047e3657.png)

## HDMI Output
Finally, a pure-Verilog HDMI TX module drives the video to a monitor; the maximum output resolution of this IP is 1920x1080@60Hz;
The IP instantiation is shown below:

![HDMI TX module instantiation](https://i-blog.csdnimg.cn/blog_migrate/b31069a21fb15fe9fafe7261e64fc49e.png)

## Project Source Architecture
The project consists of a Vivado block design and SDK software;

The Vivado block design covers the logic for MIPI decoding, ISP processing, frame buffering and video output;

The SDK software initializes and configures the IP cores used in the block design;

Taking Project 3 as an example, the Vivado block design is shown below:

![Vivado block design (Project 3)](https://i-blog.csdnimg.cn/blog_migrate/aadddbda2cfc57dce7537f2991570a14.png)

Taking Project 3 as an example, the post-synthesis project hierarchy is shown below:

![Post-synthesis project hierarchy (Project 3)](https://i-blog.csdnimg.cn/blog_migrate/f1fcf1dd76fe0e8a9d09cec13bdd1e8b.png)

Taking Project 3 as an example, the SDK C software configures the IP cores instantiated in the FPGA; open it in the SDK to inspect the source, shown below:

![SDK C software source (Project 3)](https://i-blog.csdnimg.cn/blog_migrate/9b6c95dc1401dd80c0d7f1e219a01e70.png)

# 5. Vivado Project 1 -- Artix7-100T
FPGA part on the development board: Xilinx--Artix7--xc7a100tfgg484-2;

Development environment: Vivado 2019.1;

Input: OV5640 camera -- MIPI -- 2 lanes -- RAW10 -- 1280x720@60Hz;

Output: HDMI, 1280x720@60Hz;

MIPI D-PHY solution: hardware all-resistor-network solution with VHDL-based parsing;

MIPI CSI-2 RX solution: pure-VHDL implementation, packaged as a custom IP core;

ISP image processing: Bayer-to-RGB conversion and gamma correction, implemented in pure VHDL and packaged as custom IP cores;

Application: MIPI video decoding on Xilinx FPGAs;

For the project hierarchy, refer to the "Project Source Architecture" subsection in Section 4;

Resource utilization and power consumption are shown below:

![Artix7-100T resource utilization and power](https://i-blog.csdnimg.cn/blog_migrate/778ca3ea522b36283359ac7c1eb44fea.png)

# 6. Vivado Project 2 -- Kintex7
FPGA part on the development board: Xilinx--Kintex7--xc7k325tffg900-2;

Development environment: Vivado 2019.1;

Input: OV5640 camera -- MIPI -- 2 lanes -- RAW10 -- 1280x720@60Hz;

Output: HDMI, 1280x720@60Hz;

MIPI D-PHY solution: hardware all-resistor-network solution with VHDL-based parsing;

MIPI CSI-2 RX solution: pure-VHDL implementation, packaged as a custom IP core;

ISP image processing: Bayer-to-RGB conversion and gamma correction, implemented in pure VHDL and packaged as custom IP cores;

Application: MIPI video decoding on Xilinx FPGAs;

For the project hierarchy, refer to the "Project Source Architecture" subsection in Section 4;

Resource utilization and power consumption are shown below:

![Kintex7 resource utilization and power](https://i-blog.csdnimg.cn/blog_migrate/7bbd4b357cf94e757acc55b4f3f318a5.png)

# 7. Vivado Project 3 -- Zynq7020
FPGA part on the development board: Xilinx--Zynq7020--xc7z020clg400-2;

Development environment: Vivado 2019.1;

Input: OV5640 camera -- MIPI -- 2 lanes -- RAW10 -- 1280x720@60Hz;

Output: HDMI, 1280x720@60Hz;

MIPI D-PHY solution: hardware all-resistor-network solution with VHDL-based parsing;

MIPI CSI-2 RX solution: pure-VHDL implementation, packaged as a custom IP core;

ISP image processing: Bayer-to-RGB conversion and gamma correction, implemented in pure VHDL and packaged as custom IP cores;

Application: MIPI video decoding on Xilinx FPGAs;

For the project hierarchy, refer to the "Project Source Architecture" subsection in Section 4;

Resource utilization and power consumption are shown below:

![Zynq7020 resource utilization and power](https://i-blog.csdnimg.cn/blog_migrate/cf31d2faea1dc9e27706c03700d05074.png)

# 8. Project Porting Notes
## Handling Vivado Version Mismatches
1: If your Vivado version matches the version used for this project, simply open the project;

2: If your Vivado version is older, open the project and choose File -> Save As. This is not entirely reliable, however; the safest approach is to upgrade Vivado to the version used here or newer;

![Vivado: File -> Save As](https://i-blog.csdnimg.cn/blog_migrate/bc48ac9fcff3ccf75afc3b8c93903943.png)

3: If your Vivado version is newer, proceed as follows:

![Opening a project created with an older Vivado version](https://i-blog.csdnimg.cn/blog_migrate/5339765854d33895fd1ef5f32b7c7316.png)

After opening the project you will find that all IP cores are locked, as shown below:

![Locked IP cores after opening](https://i-blog.csdnimg.cn/blog_migrate/2ac63999d842a4c6fb1d7380d6ca5e97.png)

The IP cores must then be upgraded, as follows:

![IP upgrade (step 1)](https://i-blog.csdnimg.cn/blog_migrate/89ba314f110850af150597ba2bc53bc5.png)
![IP upgrade (step 2)](https://i-blog.csdnimg.cn/blog_migrate/927dd0bd87ca3d4e31ff5dfd91915c65.png)
## Handling FPGA Part Mismatches
If your FPGA part differs from mine, change the target part as follows:

![Changing the FPGA part (step 1)](https://i-blog.csdnimg.cn/blog_migrate/bfd4a4312f7a07d96dbdf352ca7cdf56.png)
![Changing the FPGA part (step 2)](https://i-blog.csdnimg.cn/blog_migrate/62e7842d8f47097e251eab0531279f6c.png)
![Changing the FPGA part (step 3)](https://i-blog.csdnimg.cn/blog_migrate/1a056eeffb8fd0c0e59755520973eb2c.png)

After changing the FPGA part, the IP cores must also be upgraded using the procedure described above;

## Additional Notes
1: Since DDR memory is not identical on every board, the MIG IP must be configured according to your own schematic. You may even delete the MIG from the original project, add a fresh IP and reconfigure it from scratch;

2: Modify the pin constraints according to your own schematic, by editing the XDC file;

3: Porting a pure-FPGA design to Zynq requires adding the Zynq processing system (PS) to the project;

# 9. Hardware Bring-up and Verification
## Required Equipment
The following equipment is required:

An FPGA development board, either your own or the same model used here for convenience;

An MIPI OV5640 camera, either your own or the same module used here for convenience;

An HDMI monitor;

The MIPI OV5640 camera is connected to the development board as shown below:

![Connecting the MIPI OV5640 camera to the development board](https://i-blog.csdnimg.cn/blog_migrate/4ca696ae1734dd7633e09b4156042c29.jpeg#pic_center)

Then power up the board, download the bitstream and run the test;

## Hardware Debug -- Video Demo
Video demo:

[Watch the video](https://live.csdn.net/v/embed/388819)

# 10. Obtaining the Project Source
The source package is too large for e-mail delivery and is distributed via a Baidu Netdisk link;

Package contents:

![Baidu Netdisk package contents](./figures/fig_netdisk_EN.png)

The project source can be purchased directly on Taobao (Alibaba Group);

Purchase link:

[Go to the purchase page](https://item.taobao.com/item.htm?ft=t&id=819527004074)

# Related Links
Master index of all my FPGA project sources -- find the project you want quickly:

https://blog.csdn.net/qq_41667729/article/details/136248861

My Taobao (Alibaba Group) storefront:

https://shop383361986.taobao.com/category.htm?spm=pc_detail.30350276.shop_block.dshopinfo.23f27dd68UlkDT&topIds=705256298361　

