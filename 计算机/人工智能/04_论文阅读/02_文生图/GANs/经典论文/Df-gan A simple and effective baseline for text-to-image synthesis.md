---
tags:
  - 计算机
  - 人工智能
  - 论文阅读
  - 文生图
  - GANs
  - 经典论文
---
![Df-gan-A-simple-and-effective-baseline-for-text-图01](../../../../../../pic/Df-gan-A-simple-and-effective-baseline-for-text-图01.png)![Df-gan-A-simple-and-effective-baseline-for-text-图02](../../../../../../pic/Df-gan-A-simple-and-effective-baseline-for-text-图02.png)![Df-gan-A-simple-and-effective-baseline-for-text-图03](../../../../../../pic/Df-gan-A-simple-and-effective-baseline-for-text-图03.png)

GAN 主要由两个相互竞争的神经网络组成 ：
- **生成器 (Generator, G)**：你可以把它想象成一个“伪造者”。它的任务是接收随机噪声向量（在文本到图像任务中，还会接收文本向量），并努力合成出看起来像真实的图像 。
- **判别器 (Discriminator, D)**：你可以把它想象成一个“鉴定专家”。它的任务是将生成器合成的假图像与真实的样本区分开来 。

互相博弈，当生成器强大到生成的图像连判别器都无法分辨真假时，我们就得到了一个可以随时凭空生成逼真图像的模型。