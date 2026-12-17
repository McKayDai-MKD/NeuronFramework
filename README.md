# NeuronFramework

用 C# 从零写的神经网络框架（学习用途）：BP 神经网络、PCA、SOM 三种经典算法，一个计算图实现，以及 LSTM 网络的前向计算。

A neural-network framework written from scratch in C# for learning: back-propagation, PCA and SOM, plus a compute-graph implementation and an LSTM network.

## 三个版本的库

这个仓库保留了作者迭代过程中的三代代码：

| 项目 | 内容 |
|---|---|
| `NFramework/` | 最早的一版：按输入层、隐藏层、输出层、神经元、连接这些对象直接建模 |
| `NNeuron/` | 第二版：`Algorithm/` 下是 BP、PCA、SOM 的实现，`ConcreteNetwork/` 和 `ConcreteTrainer/` 是对应的网络和训练器，`OutputConverters/` 负责结果归一化 |
| `NNeuronFramework/` | 第三版：用计算图搭建网络（`ComputeGraph/` 下有全连接、乘、加、Sigmoid、Tanh 等节点），并在这个基础上写了 `LSTMNetwork` |

## 示例

`ConsoleApp1/` 里每个算法都有一个示例（`BPNetworkDemo`、`PCANetworkDemo`、`PCADemo2`、`SOMDemo`、`LSTMDemo`），数据由 `DataGenerator` 生成。`Program.cs` 里一次只打开一个示例，想看哪个就取消对应那行的注释。

## 怎么跑

用 Visual Studio 打开 `NeuronFramework.sln`，把 `ConsoleApp1` 设为启动项目并运行。

## 注意

- 全部用 C# 循环实现，没有矩阵库加速，只适合小规模数据。
- LSTM 示例只演示前向计算。
> **状态**：个人早期项目，已停止维护，代码原样保留，仅供参考。
> **许可证**：Apache-2.0，见 [LICENSE](LICENSE)。
