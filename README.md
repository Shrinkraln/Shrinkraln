![Shrinkraln · 深夜工位](./assets/cover.png)

### <img src="./assets/cup.svg" width="24" height="24" align="absmiddle" alt=""> 今晚的工作台

[四轮小车](https://github.com/Shrinkraln/Yahboom_Rover/tree/main/Yahboom_S3_Rover)　·　[9 串 BMS](https://github.com/Shrinkraln/bms_learning)　·　[技术博客](https://shrinkraln.github.io/blog/)

<details open>
<summary><strong>01　小车突然停了，为什么先查左后轮 M2？</strong></summary>

触发保护的那一帧，四个轮子的编码器增量全是 `0`。但最先报错的是左后轮 M2。它的目标轮速为 `-80 mm/s`，反馈偏低持续了 `410 ms`，超过了 `400 ms` 的保护阈值。

**还在排查。** 一帧全零，不能说明四个轮子都卡住了。新版日志会逐轮统计最近 40 个控制周期里有多少次编码器增量非零。复测时还要对照车轮的实际转动，分清是 M2 没转，还是转了却没读到脉冲。

[实车记录](https://github.com/Shrinkraln/Yahboom_Rover/blob/4747171898f862da15f3589d5d94b6d5e84fcc36/HANDOFF.md?plain=1#L69-L70) · [四轮反馈分析](https://github.com/Shrinkraln/Yahboom_Rover/blob/4747171898f862da15f3589d5d94b6d5e84fcc36/Yahboom_S3_Rover/wheel_wifi_log.py#L68-L87)

</details>

<details>
<summary><strong>02　BMS 上位机里，为什么只有前四节电芯的电压一闪就没了？</strong></summary>

复位后，C1 到 C4 的电压短暂显示正常，随后都变成了 `---`。这四个读数都在 CAN 帧 `0x110` 里。PCAN-USB 分批交付数据时，旧版上位机只保留最后一批，先到的 `0x110` 就在界面刷新前被覆盖了。

**已修改接收逻辑。** 上位机现在把 `30 ms` 刷新周期内收到的各批数据追加到同一个缓冲区，再一起解码。

[问题复盘](https://github.com/Shrinkraln/bms_learning/blob/403839dcf43e21e08d707546ebbc737e4daac144/DEVELOPMENT_LOG.md?plain=1#L433-L448) · [接收代码](https://github.com/Shrinkraln/bms_learning/blob/403839dcf43e21e08d707546ebbc737e4daac144/BmsHostApp/model/BmsDataModel.cpp#L5-L40)

</details>

---

<img src="./assets/notes.svg" width="24" height="24" align="absmiddle" alt=""> **手边的笔记**　[直流电机](https://shrinkraln.github.io/blog/blog/stm32/06-4/) · [编码器](https://shrinkraln.github.io/blog/blog/stm32/06-6/) · [I²C](https://shrinkraln.github.io/blog/blog/stm32/010-1/) · [DMA](https://shrinkraln.github.io/blog/blog/stm32/08-1/)