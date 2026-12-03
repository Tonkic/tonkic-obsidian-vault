---
tags:
aliases:
  - FFN
  - 前馈神经网络
---
### 本质就是一个两层的[MLP](MLP.md)
- 两个W矩阵分别对应两层
- 原始[transformer](Transformer.md)中的FFN:
![FFN-图02](../../../../pic/FFN-图02.png)

- 现代大多数transformer中的FFN:(原因见[dropping bias](../../03_工程与框架/02_Transformers实战/dropping%20bias.md))
![FFN-图01](../../../../pic/FFN-图01.png)