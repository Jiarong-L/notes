<script>
MathJax = {
  tex: {
    inlineMath: [['$', '$'], ['\\(', '\\)']]
  },
  svg: {
    fontCache:   'global'   // 'local',or 'global' or 'none'
  }
};
</script>
<script type="text/javascript" id="MathJax-script" async
  src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-svg.js">
</script>

<style>
img{
    width: 60%;
}
</style>


一些经常被使用的设计

关于DL的基础，可以参考 [CS231n 课程笔记](https://cs231n.github.io/) ，[深度学习（花书 Ian Goodfellow）](https://github.com/exacity/deeplearningbook-chinese)，[Easy-RL](https://datawhalechina.github.io/easy-rl/)


## Transformer [.ipynb](https://github.com/Jiarong-L/GAN_tutorial/blob/main/Basis/Transformer_PyTorch.ipynb)


$attention = softmax(\frac{QK'}{\sqrt{d_K}})V$

```text
某个批次的输入矩阵 [batch, seq_len, token_embd]
W_ 是可学习的权重矩阵  [token_embd, d_k（用户自定义）]

Q = input @ W_Q    ## query [batch, seq_len, d_k] <== (b,seq,emb) × (emb,d_k)
K = input @ W_K    ##   key [batch, seq_len, d_k]    
V = input @ W_V    ## value [batch, seq_len, d_k]

可见 batch, seq_len 的变化都不影响 W_ 的形状，只要batch内部序列长度对齐就行了

注：NLP中我们会将句子拆成一系列tokens、每个token就是一个向量（token_embd，论文里写成 d_model）
```

如果 K、Q 均来自同一组输入，称之为自注意力（self-attention）。 如果将多个并行输出的 Attention 进行 weighted sum，称之为多头注意力（Multi-Head Attention）。 

----------------------

**Positional Encoding** 给输入附上定位信息: `concat(token_emb, position_enc)`

$PE_{(pos,2i)} = sin(pos/10000^{2i/d_{token}})$  
$PE_{(pos,2i+1)} = cos(pos/10000^{2i/d_{token}})$ 

其中，$pos$指token在句子中的定位，$i$指在token向量中的定位


## Flow Model

Flow Model 的生成映射是确定性的，它的不确定性来自隐变量（“初始噪声”）。


图示经典 **Normalizing Flows** 是一个**可逆且可微**的确定性映射，Encoder $z=f_\theta(x)$ 与 Decoder $x=f_\theta^{-1}(z)$ 共用一个网络。

损失函数  $NLL(x;\theta) = -\log p_\theta(x)$ 中，$p_\theta(x)=p_Z(f_\theta(x))\left|\det \frac{\partial f_\theta(x)}{\partial x}\right|=p_Z(z) × Jacobi$ 表示 “模型给真实数据 x 的概率密度”。这是一个确定性的可微计算图，于此相对的是：VAE[.ipynb](https://github.com/Jiarong-L/GAN_tutorial/blob/main/1.VAE_PyTorch.ipynb) 用编码器输出一个分布，然后从这个分布中随机采样 z 送入解码器。


```mermaid
flowchart TB
  Z["z ~ Normal(μ, σ) <br> dim(z) = dim(x)"] 
  Z<-.->E
  Z-->|"VAE: 采样"|D

  subgraph E[" "]
    direction BT
    imgIn["输入图像 x"] --> enc["Encoder f"]
    enc --> Z1["隐变量 z"]
  end

  subgraph D[" "]
    direction TB
    Z2["隐变量 z"] --> dec["Decoder f<sup>-1</sup>"]
    dec --> imgOut["生成图像 x̂"]
  end

  style Z fill:#a8d5a2,stroke:#333
  classDef redbox fill:#dce8fa,stroke:#e53935,stroke-width:3.5px,rx:12,ry:12,color:#111;
  class enc,dec redbox;
```

以上经典 Flow 在架构上有限制、因为必须保证可逆性和行列式的易计算性。**Flow Matching** 则无此限制，简而言之：求解一个 ODE，用以多步生成图片。


## Diffusion Model

从噪音生成图像/学习如何**渐进式的**去噪：```T=t (Noise) --> T=t-1 (Less Noisy) --> ...  --> T=0 (Original Image)```

训练过程即：```AddNoise --> (Noise) --> Denoise```

经典模型：[DDPM](https://zhuanlan.zhihu.com/p/563661713)的去噪过程通常需要迭代1000步、适合高质量图像生成；[DDIM](https://www.cnblogs.com/myhz/p/18265650)加快生成速度（通常只需50-100步）、但在复杂纹理上略逊

（忽略论文的公式吧，反正图像loss最终还是MSE）




## Autoregressive Models

[什么是自回归模型？](https://aws.amazon.com/cn/what-is/autoregressive-models/)

$p(x_t) = \prod \limits_{i=1}^{t-1} p(x_i|x_1, x_2, ... , x_{i-1})$

$y_t = c + \sum \limits_{i=1}^{p}\phi_i y_{t-i} + \epsilon_t$

对于文本：给定前面的词，预测下一个词（似乎很久之前RNN/LSTM就是这样）

## Multimodel ML

[多模态学习 - 知乎](https://zhuanlan.zhihu.com/p/582878508)


## Few Shot Learning

[小样本学习](https://www.ibm.com/cn-zh/think/topics/few-shot-learning)只有极少量的标签可被用于进行训练，一般采用[半监督学习](https://www.ibm.com/cn-zh/think/topics/semi-supervised-learning)策略、或从预训练模型进行迁移学习




