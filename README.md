![Shrinkraln · 嵌入式软件与移动机器人](./assets/rover.svg)

## [四轮麦克纳姆小车](https://github.com/Shrinkraln/Yahboom_Rover/tree/main/Yahboom_S3_Rover)

我用 ESP32-S3 控制四个车轮，通过 micro-ROS 把里程计和雷达数据传给电脑，在 ROS 2 端建图、规划路线。

**同一个坐标，换个动作，小车该停在哪儿？**

- `去(1.2,1)点转圈`　车心要到达指定位置，转圈前还要检查四周的空间。
- `去(1.2,1)拍照`　坐标指向被摄物。规划器要在附近找一个能看清目标的停车点。

不用接开发板就能在本地模拟绕障。实车导航还在调试中。

[运行模拟演示](https://github.com/Shrinkraln/Yahboom_Rover/blob/main/Yahboom_S3_Rover/docs/NAVIGATION.md) · [坐标任务解析](https://github.com/Shrinkraln/Yahboom_Rover/blob/main/Yahboom_S3_Rover/host/mission.py) · [轮速控制](https://github.com/Shrinkraln/Yahboom_Rover/blob/main/Yahboom_S3_Rover/main/drive.c)

## [9 串锂电池管理系统](https://github.com/Shrinkraln/bms_learning)

这个原型用两种方法估算电量。充放电时，固件对电流做安时积分，跟踪电量变化。电池充分静置后，再根据开路电压查表，修正荷电状态（SOC）。

STM32F103 通过 I²C 读取 BQ76940 的采样数据，FreeRTOS 调度采样、保护和通信任务。Qt 上位机通过 CAN 接收数据，显示单体电压和故障状态。

[SOC 估算](https://github.com/Shrinkraln/bms_learning/blob/main/bms_9s_f103/bms_9s_f103/App/Src/soc_ocv.c) · [保护逻辑](https://github.com/Shrinkraln/bms_learning/blob/main/bms_9s_f103/bms_9s_f103/App/Src/protection.c) · [Qt 上位机](https://github.com/Shrinkraln/bms_learning/tree/main/BmsHostApp)

## [技术博客](https://shrinkraln.github.io/blog/)

- **电机与轮速**　[PWM 控制直流电机](https://shrinkraln.github.io/blog/blog/stm32/06-4/) · [编码器接口](https://shrinkraln.github.io/blog/blog/stm32/06-6/)
- **采样与通信**　[I²C 协议](https://shrinkraln.github.io/blog/blog/stm32/010-1/) · [DMA 数据传输](https://shrinkraln.github.io/blog/blog/stm32/08-1/)
