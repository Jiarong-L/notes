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


一些经常被使用的设计，它们通常可以自由组合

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

训练过程即：AddNoise --> ```(Noise)``` --> Denoise

```mermaid
flowchart LR
  subgraph Denoise["Denoise (one step)"]
    direction LR
    Img["Img <sub>T=t</sub>"]:::gray --> NoisePredictor["NoisePredictor <br> U-net/Transformer/..."]:::green
    Prompt:::plain --> TextEncoder
    TextEncoder --> Text_emb:::plain
    Text_emb --> NoisePredictor
    Timestep["T=t"]:::plain --> NoisePredictor

    subgraph col[" "]
      direction TB
      Minus(("-")):::blue
      Noise["Noise <sub>Pred</sub>"]:::gray
    end

    NoisePredictor --> Noise
    Img --> Minus
    Noise --> Minus
    Minus --> ImgNext["Img <sub>T=t-1</sub>"]:::gray
  end

  classDef gray  fill:#d3d3d3,stroke:#333,color:#000
  classDef green fill:#90ee90,stroke:#333,color:#000
  classDef blue  fill:#87ceeb,stroke:#333,color:#000
  classDef plain fill:none,stroke:none,color:#000
  style col fill:none,stroke:none
```

相比于必须生成全量序列的经典模型[DDPM](https://arxiv.org/pdf/2006.11239)采样过程 $q(x_{t-1} |x_{t})$，[DDIM](https://www.cnblogs.com/myhz/p/18265650) 在 AddNoise 时进行跳步、可以只取子序列，即直接 $x_t = \sqrt{\bar{\alpha}_t}\,\hat{x}_0 + \sqrt{1-\bar{\alpha}_t}\,\varepsilon_\theta$

如果认为 Pixel Space 中的操作计算量巨大，加噪/去噪也可以发生在 Latent Space 中，例如：[Stable Diffusion](https://arxiv.org/pdf/2112.10752), DALL-E Series ([1](https://arxiv.org/pdf/2102.12092), [2](https://arxiv.org/pdf/2204.06125))

另一方面，[Imagen](https://arxiv.org/pdf/2205.11487) 则选择优化 Text_emb 来提供更加准确的语义关系（i.e. 增大 Text Encoder 的规模），似乎比增大图像扩散模型能更加有效的提升图片生成质量

----------------------

对齐图像与文本：CLIP score = `Text_emb ↔ Img_emb` 间的距离

对齐图像与图像：FID = `真实图像的分布 ↔ 生成图像的分布` 间的距离


## Autoregressive Models

[什么是自回归模型？](https://aws.amazon.com/cn/what-is/autoregressive-models/)

$p(x_t) = \prod \limits_{i=1}^{t-1} p(x_i|x_1, x_2, ... , x_{i-1})$

$y_t = c + \sum \limits_{i=1}^{p}\phi_i y_{t-i} + \epsilon_t$

以文本为例，当前几乎所有主流LLM的核心生成范式都是自回归：给定前面的文本，预测下一个词（似乎从很久之前的RNN/LSTM起就是这样？）

## Multimodel ML

多模态模型的目标是同时感知、理解并生成多种异构信息（如文本、图像、音频、传感器信号等），关键在于显式或隐式的**让不同模态处于同一个语义空间（或建立语义对应关系）**。另：[一些基础概念 - 知乎](https://zhuanlan.zhihu.com/p/582878508)

```text
第一代：判别模型，证明了跨模态语义空间可以对齐，e.g. 文本是否与图匹配 
第二代：桥接的生成模型，e.g. “编码器—投影器—LLM” 看图说话
第三代：原生多模态，e.g. 把所有模态都统一离散化到同一个表示空间，然后从零开始训练一个单一的Transformer
```

Hints：tokenizer 算是得到每个模态的有损压缩（也可以用VAE/GAN来训练它），需要保证表示本身的内在完备性、但不用承担跨模态的显式对齐。

第三代更优，可能是因为它的理解和生成使用同一个模型（第二代中，编码/解码是独立的、可以分开训练）


## Few Shot Learning

[小样本学习](https://www.ibm.com/cn-zh/think/topics/few-shot-learning)只有极少量的标签可被用于进行训练，一般采用[半监督学习](https://www.ibm.com/cn-zh/think/topics/semi-supervised-learning)策略、或从预训练模型进行迁移学习




