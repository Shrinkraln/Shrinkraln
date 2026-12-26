![Shrinkraln · 深夜工位](./assets/cover.png)

### <img src="./assets/cup.svg" width="24" height="24" align="absmiddle" alt=""> 今晚的工作台

[四轮小车](https://github.com/Shrinkraln/Yahboom_Rover/tree/main/Yahboom_S3_Rover)　·　[9 串 BMS](https://github.com/Shrinkraln/bms_learning)　·　[技术博客](https://shrinkraln.github.io/blog/)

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

<img src="./assets/notes.svg" width="24" height="24" align="absmiddle" alt=""> **手边的笔记**　[直流电机](https://shrinkraln.github.io/blog/blog/stm32/06-4/) · [编码器](https://shrinkraln.github.io/blog/blog/stm32/06-6/) · [I²C](https://shrinkraln.github.io/blog/blog/stm32/010-1/) · [DMA](https://shrinkraln.github.io/blog/blog/stm32/08-1/)
