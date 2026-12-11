---
title: Transformer 底层逻辑：从 Token 到生成
description: 从直观翻译案例出发，系统拆解 Transformer 的 Embedding、Self-Attention、Multi-Head Attention、残差连接、FFN、Decoder 自回归生成与 KV Cache 底层原理。
---

# Transformer 底层逻辑：从 Token 到生成

> 本文内容参考自 Jay Alammar 的经典文章 [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/)，在此基础上补充了大量底层推导、矩阵视角拆解以及面向现代大语言模型（LLM）的工程思考。

## Overview：宏观视角看 Transformer

我们从一个非常简单又常用的情景开始：**翻译**。输入一个英文句子，经过模型处理，输出它的法语翻译。

<figure>

![Transformer 黑盒翻译示意图：输入 I am Batman，输出 Je suis Batman](/images/transformer-1.jpg)

<figcaption>图 1：从外部视角看，Transformer 可以视作一个“输入源句 → 输出译文”的黑盒模型</figcaption>
</figure>

Transformer 模型在其中做了什么事呢？以原始的 **Encoder-Decoder** 架构（如经典翻译场景）为例，拆开这个黑盒，就会发现它由两大核心部分组成：**Encoders（编码器组）** 和 **Decoders（解码器组）**。

<figure>

![Transformer 内部由 Encoders 和 Decoders 两大部分组成](/images/transformer-2.jpg)

<figcaption>图 2：Transformer 架构由 Encoders 与 Decoders 两大模块串联而成</figcaption>
</figure>

**Encoders** 由一组堆叠的 Encoder 层组成（堆叠层数 $N$ 是超参数，原始论文为 $N=6$，现代模型一般为 12、24、32 层不等）；**Decoders** 则由一组相同数量的 Decoder 层堆叠而成。

<figure>

![Encoders 与 Decoders 分别由多层编码器与解码器堆叠而成](/images/transformer-3.jpg)

<figcaption>图 3：多层堆叠的 Encoder 与 Decoder 结构</figcaption>
</figure>

每个 Encoder 在**结构**上都是一模一样的。注意，仅仅在**结构**上一样，在**权重**上是不一样的（关于权重，后面会详细讲到）。每个 Encoder 由两部分组成：**Self-Attention** 和 **Feed-Forward Neural Network（FFNN）**。

<figure>

![单个 Encoder 内部结构：Self-Attention 与 Feed-Forward Neural Network](/images/transformer-4.jpg)

<figcaption>图 4：单个 Encoder 层由 Self-Attention 和 FFNN 两个子层构成</figcaption>
</figure>

输入进入 Encoder 层后，首先会流入 Self-Attention 层。该层帮助 Encoder 在编码特定单词时关注输入句子中的其他单词，我们将在后文详细探讨这一机制。随后，Self-Attention 层的输出会被送入 FFNN（Feed-Forward Neural Network）层。

Decoder 层同样包含 Self-Attention 和 FFNN，但与 Encoder 不同的是，它在两者之间多了一层 **Encoder-Decoder Attention** 层，也叫 **Cross-Attention** 层。

<figure>

![单个 Decoder 内部结构：包含 Self-Attention、Encoder-Decoder Attention 与 FFNN](/images/transformer-5.jpg)

<figcaption>图 5：相比 Encoder，Decoder 在中间多了一层 Encoder-Decoder Attention（Cross-Attention）；注：底部的 Self-Attention 实际为 Masked Self-Attention</figcaption>
</figure>

以上就是 Encoder 和 Decoder 的宏观概述。接下来，我们深入到核心的第一站——输入是如何变成矩阵的。

## Embedding：从文本到向量

从概述部分的例子，我们了解到输入（*I am Batman*）会先流入 Encoder 层，经过一系列处理最终输出 *Je suis Batman*。问题是：Encoder 怎么会认识 “I am Batman” 这句话？只要配上对应语言的词表与训练数据，完全相同的 Transformer 架构换成中文（“我是蝙蝠侠”）或荷兰语（“Ik ben Batman”）同样可以工作。为什么同一套架构能“懂”这么多国家的语言呢？

答案就是：**不，它不懂，它只知道数学运算。**

在输入传入 Encoder 之前，必须先经过一个至关重要的操作：**Embedding**。

在 PyTorch 等主流框架中，省略 batch 维度看单条样本时，输入矩阵 $X$ 的形状为 `[seq_len, d_model]`（实际前向计算通常传入带 batch 维度的 3D 张量 `[batch_size, seq_len, d_model]`），每一行对应一个 token 的 embedding 向量，从而能直接参与后续线性投影的矩阵乘法。行向量就是一个 $1 \times n$ 的矩阵；通常我们用“几行几列”来描述矩阵的形状，比如 $3 \times 4$ 就是一个三行四列的矩阵。与 Transformer 打交道的，自始至终都是矩阵。

> [!NOTE]
> 在研究 Transformer 的过程中，经常可以看到张量维度写作 `[batch_size, seq_len, d_model]`：
>
> - **`batch_size`**：**一次并行处理的样本数量**。比如值为 `2`，就代表同时处理两条独立输入。
>
>   “*可能你会有疑问：怎么算两句话？用句号、问号等标点符号区分吗？这段话算几句话？*”这算一句话。因为标点符号只是软约束、概率模式，而不是硬约束。默认情况下，模型不会把它“结构化地”识别成两句话，只会当成一个连续 token 序列处理。
>
>   如果想在同一条输入里显式区分多句话，可以采用分隔符 **`[SEP]`**（常见于 BERT 等模型），比如 `"AI is helpful. [SEP] I love AI"`。注意，此时它们仍然被拼接在**同一个序列**中，占用的是 `seq_len` 维度，因此 **`batch_size` 依然为 `1`**（形状为 `[1, seq_len, d_model]`），两句话之间默认仍会共享 attention。
>
>   如果要真正让模型把它们当成两个独立样本并行处理，需要完全拆开组成一个 batch：`batch = ["AI is helpful", "I love AI"]`。此时 **`batch_size = 2`**，两句话完全独立，不共享 attention。
>
>   在实际工程与训练中，除了直接传入字符串数组外，常见的形成 batch 的方法还有：
>   1. **DataLoader + 动态 Padding / 分桶（Bucketing）**：由 `DataLoader` 每次从数据集中取出 `batch_size` 条样本，再通过 `collate_fn`（如 `DataCollatorWithPadding`）动态补齐（Pad）到当前 batch 内最长序列的长度，拼成 `[batch_size, max_len]` 的张量，并配套生成 **`attention_mask`** 屏蔽 `[PAD]` 位置，防止填充符干扰注意力计算；若先按相近长度分桶再组 batch，还能大幅减少无效计算。
>   2. **文本切块（Chunking / 固定长度切片）**：在预训练或处理长文档时，先将大量文本 tokenize 成一维 token ID 流（文档间用 `[EOS]` 隔开），再按固定窗口长度 `block_size`（如 `1024`、`2048`）切成 $N$ 段，直接堆叠成 `[N, block_size]` 的 batch（此时 `batch_size = N`），无需 padding、计算利用率高；现代大模型预训练通常还会配合文档级掩码（Document Masking），避免跨 `[EOS]` 的无关文档互相 attend。
>
> - **`seq_len`**：每个序列的 **token 数**（矩阵有多少行）。
> - **`d_model`**：每个 token 的**向量维度**，也叫隐藏状态维度（矩阵有多少列）。

下面展示了一个 $1 \times 4$ 的行向量和一个 $3 \times 4$ 的矩阵，下标代表该元素所在的行列位置：

$$
\begin{bmatrix}
a_{11} & a_{12} & a_{13} & a_{14}
\end{bmatrix}
\qquad\qquad
\begin{bmatrix}
a_{11} & a_{12} & a_{13} & a_{14} \\
a_{21} & a_{22} & a_{23} & a_{24} \\
a_{31} & a_{32} & a_{33} & a_{34}
\end{bmatrix}
$$

回到我们的例子：传给 Encoder 的是一句话 “I am Batman”，这句话是怎么被 embedding 成矩阵的呢？矩阵中的数字又是什么？

在 Embedding 之前，还需要一步操作，叫做 **Tokenization（分词）**。顾名思义，就是把输入的句子切分成一个个基本单元。

<figure>

![Tokenization 示意图：将 I am Batman 切分为三个词元](/images/transformer-6.jpg)

<figcaption>图 6：Tokenization 将原始输入句子切分为离散的词元</figcaption>
</figure>

这里 “I am Batman” 被分成了三个词。尽管经过 Tokenizer 切分，它们依然是人类可读的字符串，而 Transformer 只与矩阵打交道。因此接下来需要把每个词转化为向量，再拼成矩阵。想象模型内部有一张很大的 **Vocabulary（词表）**，为每个词元约定了唯一的整数 ID，类似于：

<figure>

![词表（Vocabulary）映射示意图：每个词元对应唯一的整数 Token ID](/images/transformer-7.jpg)

<figcaption>图 7：词表将每个词元映射为一个唯一的整数 ID（此处仅为示意，实际词表规模因模型设计而异）</figcaption>
</figure>

几乎每个词都有了对应的 ID。为什么说“几乎”呢？因为英语单词有不同的时态变化或结尾带 `'s`，更何况人类隔三差五还会创造新词，显然不可能把所有词形都塞进词表。因此现代模型普遍采用**子词分词算法**（如 GPT / LLaMA 常用的 **Byte-level BPE**、BERT 使用的 **WordPiece**）：遇到罕见词或带词缀的词时，将其拆成更细的已知子词（Subword）。比如 “I am Batman's enemy”，其中 “Batman's” 会被拆成 `"Batman"` 和 `"'s"`——注意，它们**不会**在词表阶段重新合并成一个向量，而是作为**两个独立的 token** 各自查找 ID 与 Embedding，占据序列中的两个位置，再交由后续的 Self-Attention 理解它们的组合语义。借助字节级回退（Byte-level BPE），哪怕遇到全新生造词或生僻符号，模型也能无损编码，不再出现未登录词（`<unk>`）。

也许你已经注意到了，用“单词”这个说法并不严谨——实际上它们被称作 **Token**。Token 可以是完整英文单词，也可以是子词片段（如 `"##le"`），甚至可以是 Emoji（如 “🍎”）。这也解释了为什么各大 AI 公司的 LLM API 定价都以 token 为单位（例如 `$4 / million tokens`）。

完成 Tokenization 之后，每个 token 会被映射为一个离散的 **Token ID**。这个 ID 本身不携带任何语义，也没有大小顺序关系，纯粹只是一个索引。接下来进入 **Embedding**。

Transformer 不会直接对离散 ID 做数学运算，而是通过一个 **Embedding Layer** 将 token ID 映射为连续稠密向量——本质上就是根据 token ID 从训练好的 Embedding 矩阵中“按行查表”。在推理阶段，这张表保持冻结，不参与损失计算或梯度更新；在训练阶段，它则是**可训练参数**，会通过反向传播不断更新。

<figure>

![Embedding 查表示意图：根据 Token ID 从 Embedding 矩阵取出对应向量组成输入矩阵](/images/transformer-8.jpg)

<figcaption>图 8：Embedding 层根据 Token ID 查表，将离散索引转为连续向量矩阵</figcaption>
</figure>

一个 token 对应一个向量，多个 token 堆叠起来就组成了输入矩阵。需要注意的是，**训练和推理两个阶段的前向传播都在执行同样的“按行查表”操作**（数学上等价于 one-hot 向量乘以 Embedding 矩阵），两者的核心区别在于参数是否更新：

- **训练阶段（Pre-training / Fine-tuning）**：前向查表之后，根据损失函数的反向传播梯度，通过优化器**稀疏更新本次被查到的对应行向量**；
- **推理阶段（Inference）**：训练好的 Embedding 矩阵权重保持冻结，只执行前向查表，不再计算梯度或更新参数。

> [!NOTE]
> 最开始未经训练的 Embedding 矩阵是通过随机初始化得到的（如均匀分布、正态分布等），**不包含任何语义信息**，只是满足数值稳定性的随机值。

然而，组成句子的 token 集合可能完全相同，顺序不同却会导致语义天差地别——比如 `["dog", "bites", "man"]` 和 `["man", "bites", "dog"]`。在 Transformer 中，Encoder 里不带因果掩码的 Self-Attention 对输入顺序是**置换等变**（Permutation Equivariant）的：如果把输入序列打乱重排，每个 token 算出的注意力权重集合与输出向量**数值完全不变**，只是输出矩阵的行跟着一起移动了位置。也就是说，如果没有位置信息，两句话里的 `"dog"`、`"bites"`、`"man"` 会得到一模一样的向量表示，模型根本分不清“狗咬人”还是“人咬狗”。

因此，必须显式引入位置信息。不同代际的 Transformer 采用了不同的演进方案：

- **固定正余弦位置编码（Sinusoidal Positional Encoding，原始 Transformer）**：用不同频率的 $\sin / \cos$ 函数生成与 token embedding 同维度（$d_{\text{model}}$）的位置向量，再与词向量**逐元素相加**（原始论文在相加前还会先将 token embedding 乘以 $\sqrt{d_{\text{model}}}$，避免初始化较小的语义信号被位置编码淹没）。
- **可学习位置嵌入（Learnable Positional Embedding，如 BERT、GPT-2）**：直接将位置编码做成可训练的参数表，同样在输入端与 token embedding 相加。
- **旋转位置编码（RoPE，现代主流 LLM 如 LLaMA、Qwen、DeepSeek）**：注意，**RoPE 并不加在输入 Embedding 上**，而是在每一层 Attention 计算时，直接对投影后的 $Q$ 和 $K$ 向量按位置施加旋转变换，使点积天然携带相对位置信息，且具备更好的长上下文外推能力。

<figure>

![Token Embedding 与 Positional Encoding 逐元素相加示意图](/images/transformer-9.jpg)

<figcaption>图 9：Token Embedding 与 Positional Encoding 逐元素相加，得到注入位置信息后的输入表示</figcaption>
</figure>

> [!TIP]
> **你可能会有疑问：把 Embedding（$E$）和 Positional Encoding（$PE$）直接相加，不会把“词义”和“位置”混成一团，甚至恰好撞上另一个词的向量吗？**
>
> 几乎不会，背后有两个高维几何与线性代数原因：
> 1. **高维空间极度稀疏且近正交**：在 512 甚至 4096 维的连续空间中，词表里的几万个词向量只是极其稀疏的离散点，相加后恰好与其他词重合的概率几乎为零；更重要的是，高维空间中不同方向天然趋于**近似正交**，训练过程中模型会自发将“词义特征”和“位置特征”分布到近似正交的不同子空间中，后续的投影矩阵（$W^Q, W^K, W^V$）依然能把两者无损分离。
> 2. **相加近似等价于拼接但更省参数**：如果把 $E$ 和 $PE$ 拼接后再乘以权重矩阵，数学上是 $[E;\; PE] \begin{bmatrix} W_E \\ W_{PE} \end{bmatrix} = E W_E + PE W_{PE}$。当隐藏维度 $d_{\text{model}}$ 足够大时，直接相加就能达到相近的表达效果，同时省去了翻倍的通道维度与参数开销。

## Encoder：编码器核心机制

下面是一张 Encoder 层的内部概览。完成前文的嵌入与位置编码后，一组向量（即一个矩阵）作为输入进入 **Self-Attention** 层，接着流入 **Feed-Forward Neural Network** 层，随后作为该层 Encoder 的输出传递给下一层 Encoder。

<figure>

![单层 Encoder 数据流概览：输入向量 x1、x2、x3 依次流经 Self-Attention（生成 z1、z2、z3）和独立 FFNN（生成 r1、r2、r3）](/images/transformer-11.svg)

<figcaption>图 10：Encoder 内部数据流，每个位置向量在 Self-Attention 中交互，在 FFN 中独立变换</figcaption>
</figure>

现在我们已经清楚了宏观流向：一个矩阵流入第一层 Encoder，经过计算后传给第二层 Encoder，如此往复。那么内部到底做了什么计算？在拆解核心的 **Self-Attention** 之前，先看下面这句话：

> *"The animal didn't cross the street because it was too tired."*

这句话里的 `"it"` 指的是什么？是 `"The animal"` 还是 `"the street"`？对人类来说一目了然，但模型是怎么判断出来的？

当模型处理输入序列中的每一个位置时，**自注意力机制**（Self-Attention）让它能够“环顾”整个输入序列的其他位置，计算当前词与其他词之间的关联强弱，从而提取有助于理解当前词的上下文线索。

<figure>

![Tensor2Tensor 自注意力权重可视化：单词 it 重点关注 The animal](/images/transformer-12.png)

<figcaption>图 11：第 5 层自注意力可视化——编码 “it” 时，模型将最高权重分配给了 “The animal”</figcaption>
</figure>

你也可以在 [Tensor2Tensor Notebook](https://colab.research.google.com/github/tensorflow/tensor2tensor/blob/master/tensor2tensor/notebooks/hello_t2t.ipynb) 中亲自试验，直观观察不同词之间的关联权重。接下来，我们逐步拆解如何用向量与矩阵计算 Self-Attention。

### Self-Attention（自注意力机制）

计算 Self-Attention 的**第一步**，是将每个输入向量分别与三个**投影权重矩阵**——$W^Q$、$W^K$、$W^V$——相乘，得到对应的 `query`、`key`、`value` 向量。如果输入有 3 个 token（如图所示），就会得到 3 组 $(q, k, v)$ 向量。

<figure>

![输入向量 x1、x2、x3（1×4）分别右乘投影权重矩阵 WQ、WK、WV（4×3），并行生成对应的 q、k、v 向量（1×3）](/images/transformer-13.svg)

<figcaption>图 12：通过三组可训练投影权重矩阵（4×3），将每个输入向量（1×4）并行映射为对应的 q、k、v 向量（1×3）</figcaption>
</figure>

> [!NOTE]
> **你可能会好奇：$W^Q$、$W^K$、$W^V$ 这三个权重矩阵是什么，它们是怎么来的？**
>
> 在训练开始前，它们只是由深度学习框架（如 TensorFlow、PyTorch）随机初始化、符合特定分布（如正态分布）的参数矩阵。真正赋予它们“灵魂”的是训练过程。
>
> **训练是在给定监督目标（如翻译中的目标译文，或大模型自监督预训练中文本自身的下一个 token）的前提下，通过梯度下降算法不断更新模型参数（Weights），最小化损失函数，使模型输出分布逼近真实数据分布的过程**。完整闭环包含前向传播、计算损失、反向传播和参数更新。经过海量样本的迭代之后，这三个矩阵逐渐学会了如何提取有意义的特征：
>
> - $W^Q$ 可能学会在处理动词时，去寻找句子中的主语特征；
> - $W^K$ 可能学会在处理名词时，将其标记为潜在的主语或宾语特征，以回应 $W^Q$ 的查询；
> - $W^V$ 可能学会在识别到核心实体时，提取其具体的语义信息（词义、词性、时态等）作为最终聚合的内容。
>
> 当然，这只是拟人化的直觉解释；实际模型里 512 或 4096 个维度的特征往往是**高度抽象且交织**的。

> [!TIP]
> 一句话记住 Q / K / V 的角色分工：
> - **Q（Query）**：当前 token 正在“寻找”什么；
> - **K（Key）**：当前 token 能向其他 token “提供”什么特征标签；
> - **V（Value）**：当前 token 携带的“具体信息内容”。

`query`、`key`、`value` 究竟代表什么？可以用一个 Python 字典来类比：

```python
d = {'color': 'blue', 'age': 22, 'type': 'pickup'}
result = d['color']
```

在普通字典中查找 `query` 时，字典只做精确匹配：要么命中某个 `key` 返回对应的 `value`，要么报错。现在想象一个**模糊字典**——键不必完全一致。如果你去查 `d["species"]`，你可能希望它返回最接近的 `pickup`。Attention 层做的正是这种模糊查找，只不过它不会只挑“最像的那一个 `key`”，而是根据 `query` 与**每一个 `key`** 的匹配程度，按比例加权融合所有 `value`。

在 Attention 层中，`query`、`key`、`value` 都是向量。Attention 并不执行哈希查找，而是通过 `query` 与 `key` 的相似度计算得到 **Attention Score**，再用这组分数对所有 `value` 加权求和：查询序列的每个位置提供一个查询向量，上下文序列充当字典，为每个位置提供键向量和值向量，原始输入向量不会被直接拿来拼接。

这就是计算 Self-Attention 的**第二步**：计算 **Attention Score**。它决定了编码某个位置的词时，应该给句中其他词分配多少注意力。

<figure>

![Self-Attention 第二步：通过 q1 与 k1、k2、k3 的点积计算注意力分数（120、104、112）](/images/transformer-14.svg)

<figcaption>图 13：以第一个词 “I” 为例，将 q1 分别与所有词的 k 向量做点积得到原始注意力分数</figcaption>
</figure>

如图所示，Attention Score 的计算方式是将当前词的 `query` 向量与待评分词的 `key` 向量做点积。以第一个词 “I” 为例：
- 第一个分数 $q_1 \cdot k_1$：代表 “I” 对自身的注意力分数，衡量理解 “I” 时其自身特征有多重要；
- 第二个分数 $q_1 \cdot k_2$：代表 “I” 对第二个词 “am” 的注意力分数，衡量 “am” 提供了多少上下文线索；
- 第三个分数 $q_1 \cdot k_3$：代表 “I” 对第三个词 “Batman” 的注意力分数，衡量 “Batman” 提供了多少上下文线索。

**第三步**：缩放（Scale）。这里的 $d_k$ 是单个注意力头中 $q$ 和 $k$ 向量的维度。假设 $q$、$k$ 的各分量相互独立且均值为 $0$、方差为 $1$，两者的点积是 $d_k$ 个乘积项之和，每一项的方差为 $1$，加起来后点积的**方差就变成了 $d_k$**，也就是说点积的**标准差（典型数值量级）会按 $\sqrt{d_k}$ 放大**。因此需要将分数**除以 $\sqrt{d_k}$**（此处 $d_k = 64$，故除以 $8$），**将点积方差重新拉回 $1$ 左右，防止 `Softmax` 因输入绝对值过大进入饱和区间而导致梯度消失**。

**第四步**：归一化（`Softmax`）。将缩放后的分数转为概率分布，使所有权重均为正数且总和为 `1`，从而实现加权关注。

<figure>

![Self-Attention 第三、四步：分数除以根号 dk（8）得到 15、13、14，经 Softmax 归一化为 0.67、0.09、0.24](/images/transformer-15.svg)

<figcaption>图 14：分数除以 √dk 缩放，再经 Softmax 归一化为总和为 1 的概率权重</figcaption>
</figure>

**第五步**：加权求和。将每个 `value` 向量乘以对应的 `Softmax` 权重并相加，完成信息的加权聚合。如果说前面的 $q$、$k$ 是在“寻找关联”，这一步就是在“提取并融合信息”。`Softmax` 算出的概率本质上是**权重**：
- **高权重（`0.67`、`0.24`）**：保留该词的大部分特征信息（`value`）；
- **低权重（`0.09`）**：过滤掉该词大部分无关信息。

换句话说，$q$ 与 $k$ 的点积只回答了“我该看谁？看多少？”，并不包含这个词真正的语义内容；只有乘以 $v$，模型才能把“注意力比例”转化为“具体的语义表示”。如果没有这一步，模型只知道谁重要，却拿不到重要的数据。

因此，`Softmax` 权重乘以 `value` 再求和的本质意义是：**利用计算出的注意力分布，动态地从所有输入词中提取相关特征，聚合成一个融合了上下文信息的全新向量。**

<figure>

![Self-Attention 第五步：将 Softmax 权重（0.67、0.09、0.24）与各 Value 向量相乘并汇聚求和得到单个输出向量 z1](/images/transformer-16.svg)

<figcaption>图 15：用 Softmax 权重对 Value 向量加权求和，得到融合上下文信息的输出向量 z1</figcaption>
</figure>

上述计算结果（在完整架构中经多头融合与 Add & Norm 后）会流入 Feed-Forward Neural Network 层。在实际工程实现中，为了充分发挥 GPU 并行加速能力，整个过程都是以**矩阵运算**批量进行的（把同维度向量按行堆叠起来就是矩阵，概念上完全等价）：

**首先**，将当前层的输入矩阵 $X$（对第 1 层 Encoder 而言是 `Embedding + Positional Encoding`，对后续层而言是上一层 Encoder 的输出）分别右乘三个权重矩阵 $W^Q$、$W^K$、$W^V$，一次性得到矩阵 $Q$、$K$、$V$：

<figure>

![矩阵形式的 Q、K、V 计算：输入矩阵 X 分别乘以 WQ、WK、WV](/images/transformer-17.png)

<figcaption>图 16：矩阵视角下的 Q、K、V 线性投影</figcaption>
</figure>

**最后**，一步矩阵公式直接算出输出矩阵 $Z$：

<figure>

![缩放点积注意力矩阵公式图解：Z = softmax(Q K^T / sqrt(dk)) V](/images/transformer-18.png)

<figcaption>图 17：缩放点积注意力（Scaled Dot-Product Attention）的矩阵计算图解</figcaption>
</figure>

$$
Z = \text{Attention}(Q, K, V) = \text{softmax}\!\left(\frac{QK^T}{\sqrt{d_k}}\right)V
$$

想象你在自制一杯咖啡：`Softmax` 告诉你配方是“67% 浓缩咖啡 + 24% 牛奶 + 9% 厚奶泡”；乘以 $V$ 并相加的过程，就是按这个比例把咖啡液、牛奶和奶泡真正倒进杯子里混合；最后得到的 $z$，就是那杯调好的卡布奇诺。

> [!NOTE]
> **$Z$ 的行数严格等于输入序列的长度（`seq_len`）。**
>
> 从行向量的视角看：第 1 个 token 对应的上下文表示 $z_1$ 在 $Z$ 的第 1 行，第 2 个 token 对应的 $z_2$ 在 $Z$ 的第 2 行，以此类推。

### Multi-Head Attention（多头注意力）

到这里，你已经理解了 Single-Head Attention（单头注意力）。但如果只有一个头，所有语义关系都被挤在同一个投影子空间里，不同类型的依赖（语法结构、代词指代、位置临近、语义相似）会互相干扰。而 **Multi-Head Attention** 允许模型并行运行 8 个（或更多）独立的注意力头，例如：

- **头 1**：专注于代词指代（“I” 指向谁？）；
- **头 2**：专注于时态关系（“am” 代表现在时）；
- **头 3**：专注于情感或专有名词（“Batman” 的特定实体含义）；
- ……

> 注：以上只是便于理解的拟人化描述，实际上每个头学到的关注模式是在训练中自然涌现的，并非人工预先指定。

**Multi-Head 是怎么实现的？**

在数学形式上，Multi-Head Attention 写作：

$$
\text{head}_i = \text{Attention}\!\left(XW_i^Q,\; XW_i^K,\; XW_i^V\right)
$$

注意：**输入 $X$ 并没有被切分，每个头看到的都是完整的 $d_{\text{model}}$ 维输入 $X$**；真正被按列拆分的是投影权重矩阵——每个头各自拥有形状为 `[512, 64]` 的独立矩阵 $W_i^Q, W_i^K, W_i^V$，将完整输入投影到 64 维子空间中。

而在工程实现中，我们通常把 8 个头的权重矩阵按列拼成三个整体的 `[512, 512]` 大矩阵 $W^Q, W^K, W^V$，一次性与 $X$ 相乘，再把输出在特征维度上 `reshape / split` 成 8 个 `[seq_len, 64]` 的子头。根据分块矩阵乘法恒等式，这两种写法在**数值上完全恒等**，工程上合并成大矩阵计算是为了最大化 GPU 矩阵乘法的吞吐效率。

切分完成后，这 8 组矩阵各自独立执行 `Score → Scale → Softmax → Weighting` 流程，每个头输出一个相同形状的矩阵 $Z_i$（形状为 `[seq_len, 64]`）。接着把 8 个头的输出 $Z_1, Z_2, \dots, Z_8$ **横向拼接**在一起，再右乘一个输出投影矩阵 $W^O$，得到最终送往 FFNN 的矩阵 $Z$：

$$
\text{MultiHead}(X) = \text{Concat}(\text{head}_1, \dots, \text{head}_h) W^O
$$

> [!WARNING]
> 注意区分两种拼接方向：
> - **横向拼接**是指增加**列数**（特征维度），如将多个单头输出的 $Z_i$ 拼成 `[seq_len, 512]`；
> - **纵向拼接**是指增加**行数**（序列维度），如将多个 token 各自的输出向量 $z_t$ 堆叠成一个矩阵。

下面是多头注意力的完整计算流程示意图：

<figure>

![Multi-Head Attention 完整流程图：从输入 X 到多头投影、拼接并乘以 WO 得到输出 Z](/images/transformer-21.jpg)

<figcaption>图 18：Multi-Head Attention 完整数据流示意</figcaption>
</figure>

整个过程相当于把一个高维语义空间拆成多个“语义子空间”，从不同维度并行建模关系。想象你在评估一名**球员（输入 $X$）**：

- **头 1（球探视角）**：关注他的体能、速度、爆发力；
- **头 2（战术视角）**：关注他的跑位、团队配合、防守意识；
- ……
- **头 8（商业视角）**：关注他的商业价值、粉丝影响力。

最后把这些视角的评估汇总整合，就能得到对这名球员**全面且立体**的评价。

> [!IMPORTANT]
> 你可能会和我一样，产生下面两个追问：
>
> **问：为什么要额外乘以一个权重矩阵 $W^O$？**
>
> **答**：$W^O$ 承担了**融合与统一**的职责。拼接后的矩阵只是把 8 个头的特征简单排成一排，彼此孤立；乘以 $W^O$ 后，输出向量的每一个维度都能融合来自不同头的信息，完成**跨头特征交互**，决定如何综合所有视角的发现。
>
> **问：先切开再拼接的意义到底是什么？**
>
> **答**：如果不切分，直接把单头结果乘以 $W^O$，那单头和多头的差别岂不是只剩一个线性矩阵？这显然没有意义。切分再拼接的真正关键在于——**我们强制模型在 $h$ 个独立的低维子空间里各自做了一次非线性的 `Softmax` 归一化**。由于 `Softmax` 是非线性的，它会把概率质量向“最显著”的特征集中；如果所有语义关系（语法、指代、时态）被迫在同一个 `Softmax` 里竞争，最强特征就会统治全局、**抹杀其他弱势但同样关键的线索**。分头计算，才真正释放了多维度并发观察的能力。

### Residual Connection & Layer Norm（残差连接与层归一化）

在每个 Encoder 的每个子层（Self-Attention、FFNN）周围，都包裹着一层 **Residual Connection（残差连接）** 与 **Layer Normalization（层归一化）**，合称 **Add & Norm**。

- **Add（残差连接）**：将子层输入直接加回子层输出，核心形式为 $x + \text{Sublayer}(x)$。
- **Norm（Layer Norm）**：对每个 token 自身隐藏向量的所有特征维度做标准化（减去均值、除以标准差，使其样本均值为 `0`、方差为 `1`，但不改变分布形状），再按特征维度逐元素乘以可学习缩放向量 $\gamma$、加上平移向量 $\beta$，保证传向下一层的数值始终处于可控区间，大幅提升训练稳定性。（现代大模型如 LLaMA、Qwen 等通常进一步简化为 **RMSNorm**，省去减均值与 $\beta$ 平移，计算更高效。）

残差连接与 Layer Norm 的组合，从根本上缓解了深层网络训练中的**梯度消失**（Gradient Vanishing）和**模型退化**（Degradation）问题，并显著加速收敛。

<figure>

![Encoder 中的 Add & Norm 残差连接结构示意图](/images/transformer-22.png)

<figcaption>图 19：原始论文中 Encoder 的残差连接与 Add & Norm 架构</figcaption>
</figure>

> [!TIP]
> 为什么 $x + f(x)$ 能防梯度消失、保留原始语义？
>
> 1. **梯度高速公路（及 Post-LN → Pre-LN 的演进）**：以标量形式直观理解，对 $x + f(x)$ 求关于 $x$ 的导数会得到 $1 + f'(x)$；即使多层 $f'(x)$ 接近 `0`，有了常数项 `1` 兜底，梯度依然能顺畅流回浅层。值得一提的是，原始论文采用 **Post-LN**（$\text{LN}(x + \text{Sublayer}(x))$），归一化层位于残差主干上，深层训练仍较依赖学习率 Warmup；现代深层 LLM 普遍改用 **Pre-LN**（$x + \text{Sublayer}(\text{LN}(x))$），把归一化挪入子层入口，从而真正打通了一条从顶层直达底层的无阻断梯度高速公路。
> 2. **保留原始词义**：Self-Attention 是一个极具“侵略性”的全局混合操作，它会根据上下文大幅改写词向量；如果不加残差连接，原始 token 的自身静态语义容易被全局聚合覆盖。通过 $x + \text{Attention}(x)$，模型在吸收上下文的同时强制保留了原始输入特征。

把 Add & Norm 拆开到每个向量位置上看，数据流如下：

<figure>

![Encoder 子层内部每个向量经过 Add & Norm 的细节展开图](/images/transformer-23.png)

<figcaption>图 20：Encoder 内部向量级的 Add & Norm 计算展开</figcaption>
</figure>

完全相同的残差与归一化模式，也同样应用于 Decoder 的三个子层：

<figure>

![Encoder 与 Decoder 均在各自子层周围使用 Add & Norm](/images/transformer-24.jpg)

<figcaption>图 21：Encoder 与 Decoder 完整堆叠后的 Add & Norm 连接示意</figcaption>
</figure>

### Feed-Forward Network（前馈神经网络）

如果说 Attention 层负责处理 **token 之间的水平交互**，那么 FFNN 层就负责对每个 token 进行 **token 内部的深度特征变换**。FFNN 的全称是 **Position-wise Feed-Forward Network**，意味着它对序列中的每一个位置 $x$ 独立应用完全相同的两层全连接变换——由**两个线性层**和一个**非线性激活函数**组成：

$$
\text{FFN}(x) = \max(0,\; xW_1 + b_1)W_2 + b_2
$$

我们可以按计算顺序拆解这个公式的三步动作：

1. **升维**：将输入维度 $d_{\text{model}}$（如 `512`）投影到更高的隐藏维度 $d_{\text{ff}}$（通常是 $4 \times d_{\text{model}}$，如 `2048`）。这不是简单补零，而是右乘可训练权重矩阵 $W_1$（形状 `[512, 2048]`）并加上偏置 $b_1$。
2. **非线性激活**：引入非线性变换。$x^2$、$x^3$ 虽也是非线性函数，但出于计算效率与梯度稳定性的考量，经典架构通常采用 **`ReLU`**（$f(x) = \max(0, x)$）或 **`GELU`**（现代 LLM 如 LLaMA、Qwen 则普遍将整个两层 FFN 升级为带门控的**三矩阵结构 `SwiGLU`**，隐藏宽度常调整为 $\frac{8}{3} d_{\text{model}}$ 以保持总参数量接近）。这一步让模型具备拟合复杂模式的能力。
3. **降维**：右乘权重矩阵 $W_2$（形状 `[2048, 512]`）并加上偏置 $b_2$，将维度从 `2048` 压缩回 `512`，以便与残差连接对齐，同时保留对预测最关键的特征、剔除噪声。

> [!NOTE]
> **为什么必须引入非线性激活函数？**
>
> 反过来想：如果中间没有激活函数，只有纯粹的线性变换（矩阵乘法），会发生什么？
>
> 1. 假设升维为 $h = x \cdot W_1$；
> 2. 假设降维为 $y = h \cdot W_2$；
> 3. 代入可得 $y = (x \cdot W_1) \cdot W_2 = x \cdot (W_1 \cdot W_2)$；
> 4. 由于 $W_1 \cdot W_2$ 只是另一个矩阵 $W_{\text{new}}$，整体退化为 $y = x \cdot W_{\text{new}}$。
>
> 因为矩阵乘法满足结合律，任意多层线性变换复合起来都等价于单层线性变换——在高维空间中只能切出平坦的超平面，永远无法拟合环形、螺旋形等复杂非线性分布。引入 `ReLU` 等非线性激活函数之后，配合足够大的隐藏宽度与多层堆叠，模型才真正具备拟合复杂非线性函数与决策边界的能力。

> [!IMPORTANT]
> **$W_1$ 和 $W_2$ 是如何学会“提取与转换特征”的？**
>
> $W_1$ 和 $W_2$ 与 Attention 层的 $W^Q, W^K, W^V$ 一样，都是从随机数出发、经海量数据训练演化而来的。前向传播经过升维、激活、降维算出最终预测，与监督目标对比产生误差（Loss）后，梯度沿网络反向回传，按梯度方向精细调整 $W_1$ 与 $W_2$ 中各个参数的正负数值：当某类上下文模式出现时，$W_1$ 负责让对应的隐藏神经元跨过激活阈值（被触发）、而无关通道被激活函数抑制（如 `ReLU` 置零），随后 $W_2$ 将被触发神经元携带的语义特征重新映射回 $d_{\text{model}}$ 空间。从机理视角看，FFN 就像一个**条件触发的特征变换器（甚至被许多研究视作存储事实知识的 Key-Value 记忆库）**：$W_1$ 识别模式，$W_2$ 输出对应的语义更新。

至此，Encoder 部分全部拆解完毕。接下来进入负责“生成”的 Decoder。

## Decoder：解码器与自回归生成

先来看 Decoder 的整体架构图：

<figure>

![Decoder 整体架构图：包含 Masked Self-Attention、Encoder-Decoder Attention、FFN 以及顶部的 Linear 和 Softmax](/images/transformer-27.jpg)

<figcaption>图 22：Decoder 堆叠层以及顶部的 Linear 与 Softmax 输出层（注：每层底部的 Self-Attention 实际均为 Masked Self-Attention）</figcaption>
</figure>

在 Transformer 的分工中，Encoder 负责将输入序列编码为上下文感知的隐状态表示；Decoder 则一边参考 Encoder 提供的源句上下文，一边根据已经生成的 token 推测下一个 token。这里暗藏一个核心矛盾：**训练时我们知道完整答案，推理时却只能逐词生成**。为了避免训练慢到不可接受，模型必须在训练阶段把完整目标序列一次性并行输入，同时又严格禁止每个位置“偷看”后面的答案，从而与推理时的单向因果约束保持一致。破解这个矛盾的钥匙，就在 Decoder 的三层结构里。

### Masked Self-Attention（掩码自注意力）

所有**自回归生成任务**的本质都在回答同一个问题：

> 给定输入 $x$，输出序列 $y$ 的概率是多少？

根据概率链式法则，$P(y \mid x)$ 可以分解为每个位置条件概率的连乘，这就是**自回归生成**（Autoregressive Generation）的数学基石：

$$
P(y \mid x) = \prod_{t=1}^{T} P(y_t \mid y_1, \dots, y_{t-1}, x)
$$

公式的含义非常直观——生成第 $t$ 个 token 时，必须依赖**已经生成的前 $t-1$ 个 token** 以及**源序列 $x$ 经 Encoder 编码后的上下文表示 $Z$**：

- 生成第 1 个 token：依赖 Encoder 输出 $Z$（以及起始符 `[BOS]`）；
- 生成第 2 个 token：依赖 Encoder 输出 $Z$，以及第 1 个已生成 token；
- 生成第 3 个 token：依赖 Encoder 输出 $Z$，以及第 1、2 个已生成 token；
- 生成第 4 个 token：依赖 Encoder 输出 $Z$，以及第 1、2、3 个已生成 token；
- ……

“自回归”的字面意思就是：**用自己过去的输出作为下一步的输入**。但这一机制在**推理阶段**和**训练阶段**的执行方式截然不同。

#### 推理阶段：串行逐步生成

在**标准自回归推理阶段**，第 $t$ 个词必须依赖第 $t-1$ 个词的生成结果，这种因果依赖在时间轴上是**串行逐步推进**的（现代推理引擎虽然发展出 Speculative Decoding 投机解码来缓解串行瓶颈，但底层目标分布仍严格遵循自回归依赖）。以源句 `AI is helpful`（固定由 Encoder 编码为 $Z$）为例，Decoder 侧的逐步输入与输出如下：

- Decoder 输入 `[BOS]`（结合 $Z$）→ 预测 `"I"`
- Decoder 输入 `[BOS] I`（结合 $Z$）→ 预测 `"love"`
- Decoder 输入 `[BOS] I love`（结合 $Z$）→ 预测 `"AI"`
- Decoder 输入 `[BOS] I love AI`（结合 $Z$）→ 预测 `[EOS]`

不知道第 1 个词是什么，就无从预测第 2 个词。

#### 训练阶段：Teacher Forcing + Masked Self-Attention 并行计算

在**训练阶段**，模型借助 **Teacher Forcing** 与 **Masked Self-Attention** 实现了**全序列并行训练**。假设训练样本为：

- 源句：`AI is helpful`
- 目标句：`I love AI`

模型需要学习 4 步预测映射：
- 看到 `[BOS]` → 输出 `"I"`
- 看到 `[BOS] I` → 输出 `"love"`
- 看到 `[BOS] I love` → 输出 `"AI"`
- 看到 `[BOS] I love AI` → 输出 `[EOS]`

> 注：`[BOS]` 是 *Beginning of Sequence*（序列起始标记）的缩写，`[EOS]` 是 *End of Sequence*（序列结束标记）的缩写。

看起来似乎和推理差不多，但关键区别在于**训练时已经知道标准答案**。**Teacher Forcing** 的核心思想是：预测下一个词时，喂给模型的上一步输入**不是模型自己上一轮猜出来的词**，而是**真实答案里对应的那个词**。

> [!WARNING]
> **Teacher Forcing 的代价：Exposure Bias（曝光偏移）**
>
> 推理时每一步的输入来自**模型自己上一步的预测**，一旦某一步出错，偏差会沿着序列滚雪球般累积放大。这是因为训练阶段的输入分布（真实标签 ground truth）与推理阶段的输入分布（模型自身预测）存在偏差（Mismatch）——只要采用 Teacher Forcing（哪怕是在串行训练的传统 RNN 中），这一问题就会存在，是长文本生成出现逻辑漂移或重复退化的重要原因之一。

那么训练时是不是“算完 $\hat{y}_1$ → 用真实答案 $Y_1$ 替换 $\hat{y}_1$ → 再算下一步”呢？**不是的**——那样依然是串行的。回到训练的本质：**训练时我们不需要拿前一步的预测去生成下一步，我们只需要算出每个位置的预测分布，和真实标签对比求 Loss**。既然标准答案已经在手里，这 4 个前缀预测任务无需拆成 4 条独立样本，而是直接组成**同一条长度为 4 的输入序列** `[BOS, I, love, AI]`（单条样本矩阵形状 `[4, d_model]`），在**一次前向传播中并行算完**：

- 任务 1 输入：`[BOS]`
- 任务 2 输入：`[BOS] I`
- 任务 3 输入：`[BOS] I love`
- 任务 4 输入：`[BOS] I love AI`

新问题随之而来：整个序列一次性送进去，位置 3（`"love"`）在做 Self-Attention 时岂不是会“偷看”到位置 4（`"AI"`）？如果不加限制，确实会泄题。于是便引入了 **Masked Self-Attention（因果掩码自注意力）**：

| 当前位置 \ 可见位置 | `[BOS]` | `I` | `love` | `AI` | 说明 |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **`[BOS]`** | ✓ | ✗ | ✗ | ✗ | 只能看自己 |
| **`I`** | ✓ | ✓ | ✗ | ✗ | 能看 `[BOS]` 和自己 |
| **`love`** | ✓ | ✓ | ✓ | ✗ | 能看前两个位置和自己 |
| **`AI`** | ✓ | ✓ | ✓ | ✓ | 能看所有历史位置 |

实现手段极其优雅：**在完成 $QK^T / \sqrt{d_k}$ 缩放之后、`Softmax` 之前，把上三角（✗ 位置）的 Attention Score 加上 $-\infty$**（工程实现中常用极大负数掩码）。经过 `Softmax` 后，这些位置的权重严格变为 `0`，在加权聚合 $V$ 时贡献为零——等效于“未来位置在计算时完全不可见”。

### Cross-Attention（交叉注意力）

理解了 Masked Self-Attention，接着看 Decoder 最具特色的连接层：**Cross-Attention**（也称 **Encoder-Decoder Attention**）。回看图 22 的 Decoder 架构，可以看到来自 Encoder 的输出矩阵 $Z$ 直接连入了 Cross-Attention 层。

你可能会产生一个疑问：*为什么 Encoder 的输出 $Z$ 流向 Cross-Attention，而不是先给 Decoder 的 Self-Attention？推理刚启动时，Decoder 的 Self-Attention 岂不是什么输入都没有？*

我们同样分**推理阶段**和**训练阶段**拆解清楚。

#### 推理阶段：从人工起始符 `[BOS]` 启动

推理开始时，Decoder 的 Self-Attention **并不是没有输入**，而是会喂入一个人工给定的起始标记 `[BOS]`。推理第一步的完整数据流如下：

1. 输入起始 token：`[BOS]`
2. 经过 `Embedding + Positional Encoding`
3. 进入第 1 层 Decoder：先经 `Masked Self-Attention + Add & Norm` 得到隐状态 $h$
4. 线性投影得到查询矩阵 $Q = h W^Q$（此处的 $W^Q$ 是 Cross-Attention 层独立的可训练参数，与 Masked Self-Attention 层的 $W^Q$ 不共享）
5. 进入 `Cross-Attention + Add & Norm`，与 Encoder 最终输出 $Z$ 投影出的 $K$、$V$ 交互
6. 经过 `FFN + Add & Norm`，输出传给下一层 Decoder，如此**重复 $N$ 层**
7. 取**最后一层 Decoder** 输出的隐状态，送入 `Linear → Softmax` 并按解码策略选出第一个词

> [!TIP]
> 关于 Cross-Attention 中 $Q, K, V$ 的几个关键细节：
> - Decoder 同样在输入端进行 `Embedding + Positional Encoding`（在共享词表的翻译任务中，通常与 Encoder 共享同一张 Embedding 表；词表不共享时则各自独立）。
> - **每一层 Decoder** 的 Cross-Attention 都有自己独立的可训练投影矩阵 $W_l^Q, W_l^K, W_l^V$（从随机初始化训练而来）。
> - Encoder 顶层输出的隐状态矩阵 $Z$ 会同时送入每一层 Decoder，第 $l$ 层 Cross-Attention 拿到 $Z$ 后算出该层专属的 $K_l$ 和 $V_l$：
>   $$K_l = Z W_l^K, \qquad V_l = Z W_l^V$$
>   **$K_l$ 和 $V_l$ 并不是“预先存”在 Encoder 里的，而是各层 Cross-Attention 独立从 $Z$ 投影得到的**。由于 $Z$ 在整个解码过程中保持不变，每一层 Cross-Attention 的 $(K_l, V_l)$ 只需在解码开始时计算一次即可缓存复用（这与 Decoder Self-Attention 中随生成长度不断追加的 KV Cache 性质不同）。

#### 训练阶段：Shifted Right（整体右移）

训练阶段，Decoder 的 Self-Attention 更不是空的——它直接从数据集中拿到完整答案，做一个 **Shifted Right（整体右移一位）** 构造输入与目标：

```text
原始目标序列:    I       love     AI     [EOS]
Decoder 输入:  [BOS]      I      love     AI      ← 整体右移一位
Decoder 目标:    I       love     AI     [EOS]    ← 每个位置预测下一个词
```

随后，四个位置在同一轮前向传播中并行完成“Masked Self-Attention → Cross-Attention → FFN → 预测与计算 Loss”：

```text
Decoder 侧（四个位置同时并行）:

输入:     [BOS]      I       love      AI
            │        │        │        │
            ▼        ▼        ▼        ▼
       Masked Self-Attention（整合各自可见的前缀上下文）
                         │
                         ▼
                   隐状态 h → Q
                         │
                         ▼
       Cross-Attention（与 Encoder 输出 Z 投影出的 K、V 交互）
               （从源序列中检索并提取对应信息）
                         │
                         ▼
                        FFN
                         │
                         ▼
预测:       I       love      AI     [EOS]
```

由此也就能一眼看穿 **Cross-Attention 与 Self-Attention 的本质差异**：在 Self-Attention 中，$Q$、$K$、$V$ 三者同源；而在 Cross-Attention 中，它们实现了“跨界握手”——拿着目标侧的问题 $Q$，去源句的索引 $K$ 中检索最相关的位置，再按相关度加权提取源句信息 $V$。

### Feed-Forward Network（Decoder 侧前馈网络）

Decoder 层的 FFN 与 Encoder 层的 FFN 在**计算结构上完全相同**，都是两个线性层夹一个非线性激活函数：

$$
\text{FFN}(x) = \max(0,\; xW_1 + b_1)W_2 + b_2
$$

但两者接收的**信息性质截然不同**：
- **Encoder FFN 的输入**：仅包含源输入序列的自注意力特征；
- **Decoder FFN 的输入**：包含目标已生成序列的特征，且已通过 Cross-Attention 深度融合了源序列的上下文信息。

首先，Encoder 与 Decoder 的 FFN 本身就是各自独立声明、不共享权重的参数矩阵（实际上每一层 Transformer Block 的 FFN 参数都相互独立）；其次，由于两者的输入分布与优化梯度方向不同，收敛点自然截然不同——结构相同只意味着计算图一致，最终学到的参数完全不同。

### Linear & Softmax（词表投影与概率分布）

这是 Decoder 的最后两步，负责**把 FFN 输出的高维隐状态转换成词表上的概率分布**。没有这两层，模型将永远停留在抽象向量空间，无法吐出具体的词。

**Linear** 层将 Decoder 最后一个 Block 输出的隐藏状态矩阵 $h$ 投射到全局词表空间：

$$
\text{logits} = h W_{\text{vocab}} + b
$$

- $h$ 形状：`[seq_len, d_model]`
- $W_{\text{vocab}}$ 形状：`[d_model, vocab_size]`
- `logits` 形状：`[seq_len, vocab_size]`
- $b$：可训练偏置向量（部分现代模型会省略）

词表有多大，输出就有多少维。每个维度对应词表中的一个 token，该数值称为 **logit**，代表模型认为“下一个词是它”的**原始置信度得分**，得分越高可能性越大。

由于 logit 的取值范围在 $(-\infty, +\infty)$，不能直接当概率使用，因此最后需要通过 **Softmax** 将其归一化为长度为 `vocab_size` 的概率分布向量，每个位置即代表选择对应词的概率。

需要注意，**`Softmax` 输出的仍是概率分布，而非单个具体的词**，训练与推理阶段对它的使用方式不同：
- **训练阶段**：直接用全部 `seq_len` 个位置的 `logits`（结合数值稳定的 `log_softmax`）与真实目标 token 并行计算**交叉熵损失**（Cross-Entropy Loss）并反向传播，不需要采样选词；
- **推理阶段**：只取最后一个位置的概率分布，通过**解码策略**（Decoding Strategy）选出具体 token——例如**贪心搜索**（Greedy Search，直接取概率最大项）、**束搜索**（Beam Search，经典翻译常用），或现代大模型常用的 **Temperature + Top-k / Top-p**（核采样），再把选出的 token 追加回输入序列，循环直到输出 `[EOS]` 或达到最大长度。

> [!NOTE]
> **权重共享（Weight Tying）**：在许多 Transformer 实现中，输出 Linear 层的投影矩阵 $W_{\text{vocab}}$ 会与 **Decoder 的输入 Embedding 矩阵**共享同一套参数（在原始论文共享词表的翻译场景下，Encoder Embedding、Decoder Embedding 与 Linear 层三者共享同一矩阵）：
> - **Embedding 矩阵**：形状 `[vocab_size, d_model]`，负责 `token ID → 向量`；
> - **Linear 矩阵**：形状 `[d_model, vocab_size]`，负责 `向量 → logits`。
>
> 两者互为转置，本质上是复用同一个参数矩阵 $E$（形状 `[vocab_size, d_model]`）——输入端按行查表，输出端用其转置 $E^T$ 做投影。共享参数既显著减少了参数量，也让输入与输出两端的语义空间保持几何对齐。不过在现代超大参数 LLM（如 LLaMA-3 70B、大尺寸 Qwen/DeepSeek）中，由于词表投影层相对总参数占比已经很小，为了释放输出层表达能力，往往会取消共享（`tie_word_embeddings = false`），而中小尺寸模型仍普遍保留这一设计。

到这里，整个 Transformer 从 Token 到生成的完整底层闭环就全部走通了。接下来通过 5 个高频工程问题，把理论与现代 LLM 实践串起来。

## Q&A：深入思考与工程视角

### Q1：什么是 KV Cache？它省掉了什么计算，又有什么代价？

**核心逻辑是空间换时间**：自回归解码每一步只计算当前最新输入 token 的 $q, k, v$，历史 token 的 $K$ 和 $V$ 直接从显存缓存中读取。

问题根源来自自回归生成的特性：生成第 $n+1$ 个 token 时，前 $n$ 个 token 的 $K$、$V$ 与上一步完全一致（在 Causal Mask 下历史 token 看不到新 token，其表示不会改变）。如果不缓存，每生成一个新词都要把前面所有历史 token 重新投影计算一遍，造成海量冗余。

**KV Cache 的做法**：每计算完第 $t$ 个 token，就将它的 $k_t, v_t$ 追加写入缓存。生成第 $n+1$ 个 token 时，只需对**这 1 个新 token** 执行 $Q, K, V$ 投影与 FFN（不再重算前 $n$ 个历史 token），将新得到的 $k_{n+1}, v_{n+1}$ 追加入缓存，再用 $q_{n+1}$ 与缓存中全部 $K$ 做点积、加权聚合全部 $V$。这样，单步解码的注意力计算量就从整句重算的 $O(N^2)$ 降为 $O(N)$（$N$ 为当前序列总长度）。

> 注：这里的 $O(N)$ 是**单步**复杂度；设初始 Prompt 长度为 $N$，连续生成 $M$ 个 token 时，启用 KV Cache 后的总注意力计算量仍为 $O(N \cdot M + M^2)$（而不启用缓存则是接近立方级的 $O(M(N+M)^2)$）。KV Cache 消除的是步与步之间的**重复计算**，而非 Self-Attention 本身的平方计算复杂度——后者需要**稀疏注意力（Sparse Attention）、线性注意力或状态空间模型**等架构改动来降低（注意：**FlashAttention** 仍保持精确的 $O(N^2)$ 计算量，它优化的是 $O(N)$ 显存占用与 HBM 读写 IO）。

**代价是显存占用随上下文长度和并发数线性膨胀**。在标准 MHA 下，KV Cache 的总显存占用可按以下公式估算：

$$
\text{KV Cache} = 2 \times \text{batch\_size} \times N_{\text{layers}} \times d_{\text{model}} \times \text{seq\_len} \times \text{bytes\_per\_element}
$$

例如在 FP16 精度（`2 bytes`）下，一个经典的 7B 标准 MHA 模型（32 层、$d_{\text{model}} = 4096$）在 `2048` 上下文长度、`batch_size = 1` 时，单条请求的 KV Cache 占用为：

$$
2 \times 1 \times 32 \times 4096 \times 2048 \times 2 = 1\text{ GiB} \approx 1.07\text{ GB}
$$

（现代大模型普遍采用 **GQA** 减少 KV 头数，或如 DeepSeek 采用 **MLA** 将 KV 压缩至低秩潜空间，可将上述显存开销压缩数倍至十几倍。）

这就是典型的空间换时间——在 Decode 阶段，每生成 1 个 token 都必须从显存完整搬运一次全量模型权重与全部历史 KV Cache，但只做单 token 的矩阵-向量乘法，推理瓶颈因此从 GPU 的**算力受限**（Compute-bound）转移到了**显存带宽受限**（Memory-bandwidth-bound）。

### Q2：为什么首字延迟（TTFT）通常比后续字延迟（TPOT）大得多？

因为 **Prefill 与 Decode 两个阶段的单步计算负载完全不在一个量级，且 KV Cache 主要加速的是 Decode 阶段**。

- **Prefill（预填充阶段）**：用户输入完整 Prompt 后，模型必须一次性将全部 $N$ 个 Prompt token 送过所有层的投影、Self-Attention（$O(N^2)$ 复杂度）和 FFN，并将全部 $K, V$ 写入缓存。对首次出现的新 Prompt 而言这一步无法跳过（注：若多轮对话或不同请求共享相同前缀，现代推理引擎可通过 **Prefix Caching / Prompt Caching** 复用前缀 KV Cache 来加速），属于**算力受限**阶段，决定了 **TTFT（Time To First Token，首字延迟）**。
- **Decode（解码阶段）**：逐个生成后续 token，每步只对 1 个新 token 计算 $q, k, v$ 与 FFN，并与缓存中的历史 $K, V$ 交互（单步注意力 $O(N)$ 复杂度）。这正是 KV Cache 发挥威力的地方，属于**显存带宽受限**阶段，决定了 **TPOT（Time Per Output Token，单字生成延迟）**。

### Q3：为什么 AI 会一个字一个字地输出（Streaming）？

因为自回归模型底层本来就是**逐 token 生成**的。服务端既可以等所有 token 生成完毕后一次性返回，也可以每产出一个 token 就立刻推给前端。**Streaming（流式输出）是工程层的产品体验决策**，通常依托 **SSE（Server-Sent Events）** 或 **WebSocket** 等流式传输协议实现，让用户不必苦等整段回答生成完。

### Q4：为什么输入越长，回复越慢？

主要由以下两个阶段的开销同时增长导致：

- **Prefill 阶段**：输入长度为 $N$ 时，Self-Attention 计算量为 $O(N^2)$；$N$ 越大，预填充耗时越长，首字延迟（TTFT）越高。
- **Decode 阶段**：每生成一个新 token，都需要从显存读取全部历史 $K, V$，与 $K$ 做点积并对 $V$ 加权求和，单步计算与显存访存量都是 $O(N)$；输入越长，每吐出一个字的速度也会越慢。

### Q5：现代 GPT 系列用的是什么架构？

在当代大语言模型时代，GPT 系列及绝大多数主流 LLM 采用的是 **Decoder-only** 架构。它从设计上移除了独立的 Encoder 模块，因此也不存在 Cross-Attention 层；输入的 Prompt（原本属于 Encoder 的内容）与待生成的回答（原本属于 Decoder 的内容）被拼接在同一个 token 序列中，统一通过 **Causal Masked Self-Attention** 建模——Prompt 内部各位置按因果掩码建立上下文表示，生成部分只能 attend 到 Prompt 及已生成的内容。

Decoder-only 架构在**训练目标统一性、Scaling Law 扩展性以及多任务通用性**三个维度上展现出显著优势，因此成为了当前大模型时代的主流选择。
