<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/bench-night.svg">
  <img width="100%" src="./assets/bench-day.svg" alt="Shrinkraln 的深夜工位。小车沿桌面往返，示波器滚动显示方波，橘猫在旁边打盹。">
</picture>

### 今晚的工作台

**[四轮麦克纳姆小车](https://github.com/Shrinkraln/Yahboom_Rover/tree/main/Yahboom_S3_Rover)**　[轮速控制](https://github.com/Shrinkraln/Yahboom_Rover/blob/main/Yahboom_S3_Rover/main/drive.c) · [雷达建图](https://github.com/Shrinkraln/Yahboom_Rover/blob/main/Yahboom_S3_Rover/docs/MAPPING.md) · [导航模拟](https://github.com/Shrinkraln/Yahboom_Rover/blob/main/Yahboom_S3_Rover/docs/NAVIGATION.md)  
我用 ESP32-S3 控制四个车轮，电脑端用 ROS 2 建图。实车还在调试，我先在雷达地图上模拟[坐标任务](https://github.com/Shrinkraln/Yahboom_Rover/blob/main/Yahboom_S3_Rover/host/mission.py)。下图用虚线标出规划路线，小车绕过路障，在方格旗前停下。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/rover-night.svg">
  <img width="100%" src="./assets/rover-day.svg" alt="导航示意。小车沿虚线绕过两道路障，走过的路线变为实线，到达方格旗后停车。">
</picture>

**[9 串锂电池管理系统](https://github.com/Shrinkraln/bms_learning)**　[采样任务](https://github.com/Shrinkraln/bms_learning/blob/main/bms_9s_f103/bms_9s_f103/App/Src/bms_app.c) · [CAN 组帧](https://github.com/Shrinkraln/bms_learning/blob/main/bms_9s_f103/bms_9s_f103/App/Src/can_cmd.c) · [Qt 上位机](https://github.com/Shrinkraln/bms_learning/tree/main/BmsHostApp)  
STM32F103 通过 I²C 读取 BQ76940 采集的电压，再分三帧发给上位机。前两帧各带 4 节电压，第 9 节放在状态帧里。动画按这个顺序点亮电压柱，柱高仅作示意。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/battery-night.svg">
  <img width="100%" src="./assets/battery-day.svg" alt="9S BMS 流程示意。采样后，Qt 上位机从 0x110、0x111 和 0x120 三帧依次更新第 1 至 4 节、第 5 至 8 节和第 9 节电压。">
</picture>

**[micro-ROS 通信实验](https://github.com/Shrinkraln/microROS_esp32s3_setup)**　[消息定义](https://github.com/Shrinkraln/microROS_esp32s3_setup/tree/master/tracing_msgs/msg) · [搭建步骤](https://github.com/Shrinkraln/microROS_esp32s3_setup/blob/master/TIMELINE.md)  
我给每条指令加上序号和校验值，让 ESP32-S3 回传确认消息。对照电脑端的收发记录，就能查出哪些消息漏了、哪些收了两次。

---

**[技术博客](https://shrinkraln.github.io/blog/)**　[直流电机](https://shrinkraln.github.io/blog/blog/stm32/06-4/) · [编码器](https://shrinkraln.github.io/blog/blog/stm32/06-6/) · [I²C](https://shrinkraln.github.io/blog/blog/stm32/010-1/) · [DMA](https://shrinkraln.github.io/blog/blog/stm32/08-1/)
