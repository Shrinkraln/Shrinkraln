<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/bench-night.svg">
  <img width="100%" src="./assets/bench-day.svg" alt="Shrinkraln 的深夜工位。小车沿桌面往返，示波器滚动显示方波，橘猫在旁边打盹。">
</picture>

### 今晚的工作台

**[四轮麦克纳姆小车](https://github.com/Shrinkraln/Yahboom_Rover/tree/main/Yahboom_S3_Rover)**　[轮速控制](https://github.com/Shrinkraln/Yahboom_Rover/blob/main/Yahboom_S3_Rover/main/drive.c) · [雷达建图](https://github.com/Shrinkraln/Yahboom_Rover/blob/main/Yahboom_S3_Rover/docs/MAPPING.md)  
我用 ESP32-S3 控制四个车轮，电脑端用 ROS 2 建图和规划路线。实车还在调试，没接开发板也可以跑模拟演示。

**[9 串锂电池管理系统](https://github.com/Shrinkraln/bms_learning)**　[任务调度](https://github.com/Shrinkraln/bms_learning/blob/main/bms_9s_f103/bms_9s_f103/App/Src/bms_app.c) · [Qt 上位机](https://github.com/Shrinkraln/bms_learning/tree/main/BmsHostApp)  
STM32F103 通过 I²C 读取电芯数据，FreeRTOS 调度采样和保护任务。电脑端从 CAN 报文里解析出每节电芯的电压。

**[micro-ROS 通信实验](https://github.com/Shrinkraln/microROS_esp32s3_setup)**　[消息定义](https://github.com/Shrinkraln/microROS_esp32s3_setup/tree/master/tracing_msgs/msg) · [搭建步骤](https://github.com/Shrinkraln/microROS_esp32s3_setup/blob/master/TIMELINE.md)  
电脑发出一条指令，怎么知道开发板收到了？我给消息加上序号和校验值，让 ESP32-S3 回传确认信息，用来查丢包和重复包。

### 随手记

<details open>
<summary><strong>01　同一个坐标，转圈和拍照应该停在同一个位置吗？</strong></summary>

转圈时，坐标指定车心位置，转动前要检查四周的空间。拍照时，坐标指定被摄物，小车得留出拍摄距离。

[查看任务解析](https://github.com/Shrinkraln/Yahboom_Rover/blob/main/Yahboom_S3_Rover/host/mission.py) · [在电脑上模拟](https://github.com/Shrinkraln/Yahboom_Rover/blob/main/Yahboom_S3_Rover/docs/NAVIGATION.md)

</details>

<details>
<summary><strong>02　电池静置后，为什么还要再算一次电量？</strong></summary>

电流采样的微小偏差会随积分时间累积。电池充分静置后，固件用开路电压查表，给电量估算提供一个校准点。

[查看 SOC 状态机](https://github.com/Shrinkraln/bms_learning/blob/main/bms_9s_f103/bms_9s_f103/App/Src/soc_ocv.c) · [查看保护逻辑](https://github.com/Shrinkraln/bms_learning/blob/main/bms_9s_f103/bms_9s_f103/App/Src/protection.c)

</details>

---

**[技术博客](https://shrinkraln.github.io/blog/)**　[直流电机](https://shrinkraln.github.io/blog/blog/stm32/06-4/) · [编码器](https://shrinkraln.github.io/blog/blog/stm32/06-6/) · [I²C](https://shrinkraln.github.io/blog/blog/stm32/010-1/) · [DMA](https://shrinkraln.github.io/blog/blog/stm32/08-1/)
