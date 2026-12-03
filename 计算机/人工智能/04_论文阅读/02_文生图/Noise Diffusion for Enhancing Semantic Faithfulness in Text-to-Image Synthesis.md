---
tags:
  - 计算机
  - 人工智能
  - 论文阅读
  - 文生图
---
![Noise-Diffusion-for-Enhancing-Semantic-Faithfuln-图01](../../../../pic/Noise-Diffusion-for-Enhancing-Semantic-Faithfuln-图01.png)

LVLM：Large VLM
1.随机的初始噪声Initial Noisy Latent开始（左下角），经过一个完整的去噪模型，得到没有车的初稿
2.使用LVLM判断是否符合prompt，得到低VQA score
3.因为分数很低，系统决定“我们得对最初始的那个噪声做一次大改"，
- 分数越低，调整的步长（扰动幅度）就越大
- 系统随机生成了一批（比如代码里的 50 个）候选的噪声变化方向
- 这 50 个候选方向哪个最好呢？系统通过反向传播，计算出 VQA 分数相对于最初那个噪声的**梯度**（虚线箭头 Gradient）。梯度指明了“分数变高的理论方向”。系统会从池子里挑出与这个梯度方向最契合的候选噪声 。
4.把挑出来的“最优步长差异（Optimal Step Difference）”加到最初的那个噪声上（图左侧的 $\oplus$ 符号）