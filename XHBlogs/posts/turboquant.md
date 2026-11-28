---
title: "TurboQuant：具有近最优失真率的在线向量量化"
date: "2026-11-28 13:00:00"
description: "TurboQuant 论文中文翻译：在线向量量化、随机旋转、残差 QJL，以及 KV 缓存与最近邻检索实验。"
tags: ["论文阅读", "中文翻译", "向量量化", "KV缓存", "ICLR 2026"]
---

## 文献与翻译说明

- 英文题名：**TurboQuant: Online Vector Quantization with Near-Optimal Distortion Rate**。
- 作者：Amir Zandieh（Google Research）、Majid Daliri（New York University）、Majid Hadian（Google DeepMind）、Vahab Mirrokni（Google Research）。
- 发表：ICLR 2026。
- 翻译依据：用户提供的 22 页会议版 PDF，文件名 `ICLR-2026-turboquant-online-vector-quantization-with-near-optimal-distortion-rate-Paper-Conference.pdf`。
- 日期：2026-11-26。
- 范围：覆盖正文、两个算法、三个定理、图表说明以及附录 A—E 的实质文字与证明。参考文献书目信息保留英文，附于文末，以便准确检索。文中公式改写为 Markdown/LaTeX；参考文献采用作者—年份形式。
- 本文是中文翻译，不是作者认可的官方译本。原稿编号从 0.1 开始，译文保留这一结构。原文存在的公式表述或数值疑点不擅自改成新的定理，集中在配套《科研框架与课题启发》中的“校读与理论核查”说明。
- “最优”“无偏”“性能不变”等用语在翻译部分忠实转述作者主张，其适用范围和证据边界请结合配套分析阅读。

## 摘要〔原文第 1 页〕

向量量化源于香农的信源编码理论，其目标是在压缩高维欧氏向量的同时，尽量减少几何结构的失真。我们提出 TurboQuant，同时处理均方误差（MSE）与内积失真，克服现有方法无法达到最优失真率的局限。我们的算法不依赖数据，适合在线应用，并在不同位宽与维度下达到近最优失真率，与最优值仅相差一个较小常数因子。

TurboQuant 首先对输入向量进行随机旋转，使各坐标服从集中的 Beta 分布。利用高维空间中不同坐标近似独立的性质，可以直接对各坐标应用最优标量量化器。由于 MSE 最优量化器会使内积估计产生偏差，我们提出两阶段方法：先进行 MSE 量化，再对残差施加 1-bit 的量化 Johnson–Lindenstrauss（QJL）变换，获得无偏的内积量化器。

我们还正式证明了任意向量量化器所能达到的最佳失真率的信息论下界，说明 TurboQuant 接近这些下界，仅相差较小常数因子，约为 2.7。实验验证了理论结果：KV 缓存在每通道 3.5 bit 时，质量与全精度一致；每通道 2.5 bit 时，质量仅略有下降。在最近邻搜索任务中，TurboQuant 的召回率优于现有乘积量化方法，同时使索引构建时间接近于零。

## 引言〔原文第 1—2 页，无单独编号〕

欧氏空间中的向量量化（VQ）对高效处理高维向量至关重要，应用范围包括大型人工智能与深度学习模型的训练和部署，以及搜索和检索中的向量数据库。其核心目标是通过量化压缩高维向量：把浮点坐标转换为低位宽整数，同时尽量减少以 MSE 或内积误差衡量的失真。保持这些性质，可以用较少计算与通信资源、较低延迟快速回答内积查询。

这一问题可以追溯到 Shannon（1948）和 Shannon 等（1959）的信源编码研究。该理论指出，分组信源编码，也就是今天的向量量化器，所能达到的最小失真由失真—码率函数刻画；这一函数取决于信源统计性质以及选定的失真度量，例如 MSE。如今，向量量化已成为人工智能、深度学习及大规模搜索系统的核心技术。

VQ 的一个重要用途是人工智能模型部署，包括大语言模型。LLM 能力高度依赖模型规模和上下文长度（Kaplan 等，2020），因此服务这些模型需要大量内存，并带来更高推理延迟。延迟主要来自加速器上 HBM 与 SRAM 之间，或者分布式集群之间的通信瓶颈。压缩或量化模型权重和激活可以缓解瓶颈，显著降低推理成本。激活与权重之间的内积运算是深度学习模型的核心，因此量化方案需要在压缩权重和／或激活向量的同时，准确保留内积。

基于解码器的 Transformer（Vaswani 等，2017）提供了另一种应用。模型必须把先前生成 token 的键／值嵌入存入 KV 缓存，其大小随模型规模，包括层数和注意力头数，以及上下文长度共同增长。这对长上下文模型的内存占用和计算速度构成明显瓶颈。因此，需要在不牺牲准确率的前提下减小 KV 缓存。保留嵌入向量的欧氏几何结构，特别是内积与距离，对维持模型性能至关重要。VQ 为此提供了有效框架。

此外，使用内积或余弦相似度的高维最近邻搜索是向量数据库的基础，而这些数据库又支撑检索增强生成与信息检索（Gao 等，2023；Edge 等，2024；Khattab 与 Zaharia，2020；Santhanam 等，2021）。在这一领域，VQ 常以乘积量化（PQ）的形式出现。它能压缩数据库向量、降低存储成本，并以低延迟准确估计查询向量与数据库向量的内积。

已有 VQ 算法面临权衡：有些不适合加速器或向量化，计算慢，难以用于 KV 缓存量化等实时场景；另一些在位宽与失真关系上没有同样紧的理论保证。我们的目标是设计轻量、支持在线处理、对加速器友好的算法 TurboQuant。

其核心是两阶段过程。首先，构造在 MSE 意义下具有最优失真率的量化器；随后对残差施加 1-bit 量化器，得到无偏且低失真的内积估计。我们说明，MSE 优化并不能自动产生无偏的内积估计，两阶段方法弥补了这一差距。

算法从随机旋转输入向量开始。随机旋转此前已多次用于量化及低精度 Transformer，例如 Chee 等（2024）、Xi 等（2023）、Ashkboos 等（2024b）。关键观察是：旋转后各坐标服从 Beta 分布。我们将其标量量化写成连续的一维 k-means 问题，并使用 Lloyd–Max 算法求解最优码本。这使 MSE 失真较小，同时减少残差的 L2 范数。再将其与 QJL（Zandieh 等，2024a）组合，对残差的每个坐标使用 1 bit，获得无偏、低失真的内积量化器。作者称，相比现有方法，该算法在位宽依赖方面实现指数级改善，并对 MSE 和内积失真给出最优阶保证。

## 0.1 问题定义〔原文第 2—3 页〕

目标是设计量化映射：

$$
Q:\mathbb R^d\rightarrow\{0,1\}^{B},
\qquad B=bd.
$$

即把 d 维向量编码为 B 位二进制串。b 为位宽，表示每个坐标平均使用的比特数。还需要反量化映射：

$$
Q^{-1}:\{0,1\}^{B}\rightarrow\mathbb R^d,
$$

根据编码近似重建向量。Q 不是双射，因此编码有损。主要目标是减少 MSE 与内积失真。

本文不假设输入向量的分布，而按最坏情况处理。允许量化器使用随机性，因此使用相对于量化随机性的期望失真。对任意固定输入 $x,y\in\mathbb R^d$，定义：

$$
D_{\mathrm{mse}}:=\mathbb E_Q\left[\|x-Q^{-1}(Q(x))\|_2^2\right].\tag{1}
$$

$$
D_{\mathrm{prod}}:=\mathbb E_Q\left[|\langle y,x\rangle-\langle y,Q^{-1}(Q(x))\rangle|^2\right].\tag{2}
$$

对内积量化器，还要求估计无偏：

$$
\mathbb E_Q[\langle y,Q^{-1}(Q(x))\rangle]=\langle y,x\rangle.
$$

目标是构造计算高效的 $Q_{\mathrm{mse}}$ 和 $Q_{\mathrm{prod}}$，在给定位宽下达到最优失真界，并使后者具有无偏性。给定 n 个向量 $x_1,\ldots,x_n$，提供两个操作：

- **QUANT：**高效量化数据集，计算各向量的编码。
- **DEQUANT：**从编码近似重建对应向量。

## 0.2 相关工作〔原文第 3 页〕

在线、数据无关的量化方法可以立即应用，无须数据特定的调参或校准（Dettmers 等，2022；Ashkboos 等，2024a；Liu 等，2024b；Shah 等，2024；Han 等，2025a）。离线、数据相关的方法需要大量预处理和学习，使量化映射适应数据，因此不适合动态数据场景（Kim 等，2023；Nikdan 等，2026）。例如 Frantar 等（2022）、Lin 等（2024）、Xiao 等（2023a）、Chee 等（2023）使用二阶 Hessian 信息调整量化映射，需要大量预处理，有时还需要后处理。更详细讨论见附录 A。

## 0.3 技术与贡献概述〔原文第 3—4 页〕

### MSE 优化的 TurboQuant

第一个算法最小化式（1）的 MSE。随机旋转使任意输入的各坐标具有相同的 Beta 分布。维度较大时，坐标分布趋近正态，不同坐标近似不相关，并进一步近似独立。利用这一性质，可以忽略坐标间交互，对每个坐标使用最优标量量化。

通过 Lloyd–Max 算法求解连续的一维 k-means，预先计算实际常用位宽的最优码本并保存。作者在定理 1 中对任意单位向量给出：

$$
D_{\mathrm{mse}}\leq\frac{\sqrt{3}\pi}{2}\,4^{-b}.
$$

在低位宽 b=1、2、3、4 时，数值约为 0.36、0.117、0.03、0.009。单位范数假设可以通过额外保存浮点 L2 范数并在解码时缩放来处理。

### 内积优化的 TurboQuant

MSE 优化量化器会使内积估计产生偏差。两阶段方案先用 b−1 bit 的 MSE 量化器，再对残差应用 QJL。定理 2 给出无偏性以及：

$$
D_{\mathrm{prod}}\leq\frac{\sqrt{3}\pi^2\|y\|_2^2}{d}\,4^{-b}.
$$

对单位查询、b=1、2、3、4 的低位宽情况，失真约为 $1.57/d$、$0.56/d$、$0.18/d$、$0.047/d$。

### 下界

作者在附录定理 3 中利用 Shannon 下界与 Yao 极小极大原理，声称任意 b-bit 随机量化器都存在困难输入，使：

$$
D_{\mathrm{mse}}\geq4^{-b},\qquad
D_{\mathrm{prod}}\geq\frac{\|y\|_2^2}{d}4^{-b}.
$$

据此，作者称 TurboQuant 的 MSE 至多是信息论下界的 $\sqrt3\pi/2\approx2.7$ 倍。低位宽时差距更小，例如 b=1 时约为 1.45 倍。

### 实验与符号

实验在真实数据上对照理论上下界；在 KV 缓存量化、长上下文“大海捞针”与其他任务中验证效果，并用于高维近邻搜索。作者报告在超过 5 倍 KV 压缩下仍有较强检索表现，并在近邻搜索中优于数据相关 PQ，同时减少索引时间。

小写粗体表示向量，大写粗体表示矩阵；$x_{i:j}$ 表示从 i 到 j 的坐标切片；$M_i$ 表示矩阵第 i 行；$S^{d-1}$ 表示 $\mathbb R^d$ 中半径为 1 的球面。

## 1 TurboQuant：高性能量化〔原文第 4—7 页〕

本文设计两个 VQ 算法，分别针对重建 MSE 和无偏内积估计。附录 C.3 讨论信息论下界，以比较不同位宽下算法与最优失真率的差距。

### 1.1 MSE 最优的 TurboQuant

设 $x\in S^{d-1}$。先用随机旋转矩阵 $\Pi\in\mathbb R^{d\times d}$ 计算 $y=\Pi x$。可从独立标准正态元素组成的矩阵经 QR 分解生成旋转矩阵。

旋转后的向量在球面均匀分布。引理 1 指出，各坐标具有密度：

$$
f_X(u)=\frac{\Gamma(d/2)}{\sqrt\pi\,\Gamma((d-1)/2)}(1-u^2)^{(d-3)/2},\qquad -1\le u\le1.
$$

这一 Beta 型密度在高维下接近 $\mathcal N(0,1/d)$。高维坐标近似独立，因此可以逐坐标量化。

给定分布的最优标量量化可以表示为一维连续 k-means：把 [−1,1] 划分为 $2^b$ 个区间。最优分区满足 Voronoi 条件，即相邻中心点的中点构成区间边界。按递增顺序排列中心 $c_i$，目标为：

$$
C(f_X,b)=\min_{-1\le c_1\le\cdots\le c_{2^b}\le1}
\sum_{i=1}^{2^b}\int_{t_{i-1}}^{t_i}(u-c_i)^2f_X(u)\,du,\tag{3}
$$

其中内部边界 $t_i=(c_i+c_{i+1})/2$，端点为 −1、1。式（3）是原公式边界的等价显式写法。

可以使用迭代数值方法求解。对常见位宽只需预计算一次码本，之后重复使用。中高维、近似高斯时，b=1 的中心约为 $\{\pm\sqrt{2/\pi}/\sqrt d\}$，b=2 的中心约为 $\{\pm0.453/\sqrt d,\pm1.51/\sqrt d\}$。

量化器先旋转，再保存各坐标最近中心点的索引。解码时查表恢复坐标，再用 $\Pi^\top$ 旋转回原坐标系。

**算法 1：TurboQuant_mse**

```text
输入：维度 d、位宽 b
初始化：生成随机旋转矩阵 Π；求解式（3），构造 2^b 个中心的码本

QUANT_mse(x):
    y = Πx
    对每个坐标 j，idx[j] = argmin_k |y[j] - c[k]|
    返回 idx                        # 每个索引 b bit

DEQUANT_mse(idx):
    对每个坐标 j，y_hat[j] = c[idx[j]]
    返回 Πᵀ y_hat
```

**定理 1（作者表述）：**对 b≥1、任意 $x\in S^{d-1}$，算法返回重建向量 $\tilde x$，其 MSE 满足前述 $(\sqrt3\pi/2)4^{-b}$ 上界；b=1、2、3、4 的近似数值分别为 0.36、0.117、0.03、0.009。证明见附录 C.1。原定理正文在条件 b≥1 后又写“对任意 b≥0”，此处保留其主条件，相关边界问题见配套核查。

### 1.2 内积最优的 TurboQuant

最近邻搜索等应用需要无偏内积估计，但 MSE 版本不具备这一性质。以 b=1 为例，大维度时最优码本为 $\{\pm\sqrt{2/(\pi d)}\}$，量化等价于 $\operatorname{sign}(\Pi x)$，重建为 $\sqrt{2/(\pi d)}\Pi^\top\operatorname{sign}(\Pi x)$。由引理 4，在高维近似下，内积估计的期望为：

$$
\mathbb E\langle y,\tilde x_{\mathrm{mse}}\rangle=\frac2\pi\langle y,x\rangle.
$$

它具有乘法偏差。位宽提高时偏差减弱，实验对此进行了验证。

解决方式是先用 b−1 bit 的 MSE 量化器得到 $\tilde x_{\mathrm{mse}}$，令残差 $r=x-\tilde x_{\mathrm{mse}}$，再用 QJL 对残差方向做 1-bit 编码，并保存残差范数。组合估计是 MSE 重建贡献与残差校正贡献之和。

**算法 2：TurboQuant_prod**

```text
输入：维度 d、总位宽 b
初始化：构造位宽 b-1 的 TurboQuant_mse
        生成独立标准正态元素构成的矩阵 S ∈ R^(d×d)

QUANT_prod(x):
    idx = QUANT_mse(x)
    r = x - DEQUANT_mse(idx)
    qjl = sign(Sr)
    返回 (idx, qjl, ||r||₂)

DEQUANT_prod(idx, qjl, γ):
    x_mse = DEQUANT_mse(idx)
    x_qjl = (sqrt(π/2)/d) γ Sᵀ qjl
    返回 x_mse + x_qjl
```

编码可写为：

$$
Q_{\mathrm{prod}}(x)=
\left[Q_{\mathrm{mse}}(x),\ Q_{\mathrm{qjl}}(r),\ \|r\|_2\right].
$$

**定理 2（作者表述）：**对 b≥1、单位数据库向量 x 与任意查询 y，算法产生索引、符号向量和非负标量，解码后满足：

$$
\mathbb E\langle y,\tilde x\rangle=\langle y,x\rangle,
\qquad
\mathbb E|\langle y,x\rangle-\langle y,\tilde x\rangle|^2
\le\frac{\sqrt3\pi^2\|y\|_2^2}{d}4^{-b}.
$$

低位宽数值如 0.3 节所述。证明见附录 C.2。

## 2 实验〔原文第 7—10 页〕

所有实验在单张 NVIDIA A100 GPU 上进行。第一组验证理论，第二组评价 KV 缓存量化与近邻搜索。

### 2.1 经验验证

使用 OpenAI3 嵌入得到的 1536 维 DBpedia Entities 数据。随机采样 100,000 个点作为训练集，另取 1,000 个不同条目作为查询集。

比较无偏内积优化的 TurboQuant_prod 与 MSE 优化的 TurboQuant_mse。量化数据库向量后，在不同位宽下估计内积。图 1 显示，增加位宽都会降低两种方法的误差方差；mse 版本产生偏差，且偏差随位宽提高而减弱；prod 版本在各位宽下保持无偏，与理论一致。

图 2 同时绘制平均内积误差和重建 MSE，并与理论上下界对照。低位宽时 prod 版本的内积估计更好；随着位宽提高，mse 版本偏差下降，最终在内积误差上表现更好。

**图 1 中文图注：**TurboQuant_prod 与 TurboQuant_mse 的内积误差分布。分别比较 1、2、3、4 bit；纵轴为出现频数。图中横轴名为“Inner Product Distortion”，但直方图包含正负值，实际展示带符号误差，不能把每个样本的横坐标理解为平方误差。

**图 2 中文图注：**（a）内积误差；（b）重建 MSE 与理论界随位宽变化；（c）不同位宽下 KV 缓存 $QK^\top$ 计算相对于 PyTorch einsum 的加速比。该子图的加速比针对特定计算，不等于端到端生成加速比。

### 2.2 大海捞针测试

该测试（Kamradt，2023）要求从长文档中找回唯一隐藏句子。遵循 Fu 等（2024），使用 Llama-3.1-8B-Instruct，长度从 4k 到 104k token，指标为隐藏句子的召回分数。

比较 PolarQuant、SnapKV、PyramidKV、KIVI，统一使用完整 KV 缓存 25% 的内存，即名义 4 倍压缩。图 3 中 TurboQuant 与全精度取得相同分数。作者据此认为，在这一测试下，其长上下文检索鲁棒性较好。

**图 3 中文图注与读数：**Llama-3.1-8B-Instruct 在不同文档长度和插入深度上的大海捞针表现。横轴为 token 上限，纵轴为隐藏句子深度百分比。图中汇总分数如下：

| 方法 | 分数 |
|---|---:|
| SnapKV | 0.858 |
| PyramidKV | 0.895 |
| KIVI | 0.981 |
| PolarQuant | 0.995 |
| 全精度 | 0.997 |
| TurboQuant | 0.997 |

### 2.3 LongBench 上的端到端生成

使用 LongBench 中长度分布更均匀的 LongBench-E 子集，以便公平比较上下文长度。模型为 Llama-3.1-8B-Instruct 和 Ministral-7B-Instruct。与不量化生成 token 的 KIVI、PolarQuant 不同，TurboQuant 在流式生成全过程进行量化。

作者使用两级、按通道分配的混合精度，为异常通道分配更多位，从而形成 2.5 和 3.5 的非整数平均位宽。原文举例称“32 个通道用 3 bit，96 个通道用 2 bit，得到 2.5-bit 精度”；该算术例子与加权平均不符，保留并在配套文档核查。

**表 1 中文转录：**KV Size 按原表保留，是位宽列而非实际字节数。分数保持原值，不额外推断统计显著性。

| 模型 | 方法 | KV Size | 单文档问答 | 多文档问答 | 摘要 | 少样本 | 合成任务 | 代码 | 平均 |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Llama-3.1-8B-Instruct | 全缓存 | 16 | 45.29 | 45.16 | 26.55 | 68.38 | 59.54 | 46.28 | 50.06 |
| 同上 | KIVI | 3 | 43.38 | 37.99 | 27.16 | 68.38 | 59.50 | 44.68 | 48.50 |
| 同上 | KIVI | 5 | 45.04 | 45.70 | 26.47 | 68.57 | 59.55 | 46.41 | 50.16 |
| 同上 | PolarQuant | 3.9 | 45.18 | 44.48 | 26.23 | 68.25 | 60.07 | 45.24 | 49.78 |
| 同上 | TurboQuant | 2.5 | 44.88 | 44.01 | 26.75 | 68.39 | 59.07 | 46.03 | 49.74 |
| 同上 | TurboQuant | 3.5 | 45.01 | 45.31 | 26.00 | 68.63 | 59.95 | 46.17 | 50.06 |
| Ministral-7B-Instruct | 全缓存 | 16 | 47.53 | 49.06 | 26.09 | 66.83 | 53.50 | 47.90 | 49.89 |
| 同上 | TurboQuant | 2.5 | 48.38 | 49.22 | 24.91 | 66.69 | 53.17 | 46.83 | 49.62 |

原表标题称 LongBench-V1 结果，正文称使用 LongBench-E。作者总体结论是：较低位宽下接近未量化性能，并获得超过 4.5 倍压缩。3.5-bit 与全缓存的平均分都为 50.06，但各任务分数并不逐项相同。

### 2.4 近邻搜索实验

使用 DBpedia Entities 的 1536 维和 3072 维 OpenAI3 嵌入，以及较低维的 GloVe 嵌入。每个数据集使用全部数据库向量进行训练，抽取 10,000 个不同条目作查询；GloVe 使用已有的 10,000 查询集合。

基线为 Product Quantization（Douze 等，2024）和 RabitQ（Gao 等，2024）。报告 recall@k：真实内积第一近邻是否出现在近似搜索前 k 个结果中，即图中的 Recall@1@k。

PQ 使用 k-means 学习码本，码本存储随位宽增长迅速增加。查询采用 AVX2 LUT256 实现：2-bit 时每 4 个坐标分组，4-bit 时每 2 个坐标分组。尽管 PQ 使用相同数据训练和评估，低位宽 LUT16 配置仍有质量下降。

作者指出，其比较中的 RabitQ 实现没有向量化和 GPU 支持，CPU 速度较慢，且位数统计未包含一些额外开销。即使有这些对基线有利的设置，TurboQuant 仍在绝大多数数据集和位宽组合下得到最高召回率。例外是 GloVe 的部分 2-bit 配置，RabitQ 略高。

**图 4 中文图注：**在 GloVe（d=200）、OpenAI3（d=1536）和 OpenAI3（d=3072）上，比较 TurboQuant、PQ、RabitQ 在 2-bit 与 4-bit 下的召回曲线。横轴 k 为 1、2、4、8、16、32、64，纵轴为 Recall@1@k。图形未给出完整数表，译文不伪造各点精确值。

数据地址按原文保留：

- [DBpedia OpenAI3，1536 维](https://huggingface.co/datasets/Qdrant/dbpedia-entities-openai3-text-embedding-3-large-1536-1M)
- [DBpedia OpenAI3，3072 维](https://huggingface.co/datasets/Qdrant/dbpedia-entities-openai3-text-embedding-3-large-3072-1M)
- [GloVe，200 维](http://ann-benchmarks.com/glove-200-angular.hdf5)

## 附录 A 扩展相关工作〔原文第 15 页〕

### 向量量化的起源

Shannon 的研究建立了可达到失真—码率函数的理论。Zador（1964）采用高分辨率方法，推导固定码率量化在高码率极限下的实际失真—码率函数，与 Shannon 的函数接近，但没有专门考虑可实现算法。Gersho（1979）进一步推广高分辨率理论，简化 Zador 的结果，引入格向量量化，并提出影响深远的猜想。早期 VQ 的实际适用性仍不明确：暴力最近邻编码计算昂贵，限制了应用。

### 基于旋转的量化

随机正交旋转与 Hadamard 类旋转已成为常用预处理，用于减少异常值并使坐标更规则，然后进行标量量化。相关工作包括 Chee 等（2024）、Xi 等（2023）、Ashkboos 等（2024b），以及 HIGGS、EDEN 和 Hadad 与 Erez（2016）。这些方法也将旋转与 MSE 导向的一维码本结合。

本文思想与之相近，作者强调主要新意在理论：推导随机旋转诱导的精确坐标分布，并称首次对这类旋转后逐坐标标量量化规则给出正式最优性证明。

### 在线 KV 缓存压缩

架构方法通过重组 Transformer 减少需保存的 KV 对，如 Shazeer（2019）、Ainslie 等（2023）、Dai 等（2024）。另一类方法剪除或驱逐冗余、低重要性 token，包括 Longformer、H2O、Scissorhands、StreamingLLM、SubGen、SnapKV、BalanceKV 等。

量化也是简单有效的方案，已有 WKVQuant、混合精度、QAQ、GEAR、耦合量化、KIVI、KVQuant、Lexico、PolarQuant 等方法。QJL（Zandieh 等，2024a）提供无需数据调参的 1-bit sketching 方法，产生无偏内积估计。本文内积版本复用这一技术。

### 乘积量化

欧氏近邻搜索的索引大小是重要内存瓶颈。PQ 等方法在索引阶段使用 k-means 变体构造码本，包括 Jégou 等（2010）、Babenko 与 Lempitsky（2014）、Ge 等（2013）、Wang 等（2017）、Guo 等（2020）。大量预处理使它们不适合本文关注的在线场景。

### 显式常数与渐近最优性

Gao 等（2024）提出无需预处理的网格量化：将均匀网格投影到球面，并把数据点分配给最近投影。其分析在隐含常数意义下证明了给定失真所需位宽的渐近最优性。本文贡献是显式给出失真随位宽变化的关系，说明实际中不仅渐近阶数重要，位预算中的常数也重要。算法还适合向量化，便于 GPU 实现。

## 附录 B 数学预备知识〔原文第 16—17 页〕

随机变量 x 的微分熵记为 h(x)，互信息为 $I(x;y)=h(x)-h(x|y)$。算法使用随机旋转处理最坏输入，因此需要球面均匀随机点的统计性质。

### 引理 1：球面均匀随机点的坐标分布

若 $x\in S^{d-1}$ 在单位球面均匀分布，则任意坐标具有前述 Beta 型密度，且高维下趋近 $\mathcal N(0,1/d)$。

**原文证明：**固定一个坐标为 u，剩余坐标构成半径 $\sqrt{1-u^2}$ 的球面。对其截面积与单位球面面积取比，并乘以来自几何关系的 $1/\sqrt{1-u^2}$，得到：

$$
f_X(u)=
\frac{\frac{2\pi^{(d-1)/2}}{\Gamma((d-1)/2)}(1-u^2)^{(d-2)/2}}
{\frac{2\pi^{d/2}}{\Gamma(d/2)}}\frac1{\sqrt{1-u^2}}
=\frac{\Gamma(d/2)}{\sqrt\pi\Gamma((d-1)/2)}(1-u^2)^{(d-3)/2}.
$$

### B.1 失真的 Shannon 下界

Shannon 下界（SLB）源于有损信源编码定理，对给定失真度量提供最优可达失真率的通用下界。本文采用针对 d 维信源及 MSE 的形式。

**引理 2：**设随机向量 x 在 $\mathbb R^d$ 中有任意分布 $p_X$，微分熵有限。定义总位预算 B 下的失真—码率函数：

$$
D(p_X,B)=\inf\{\mathbb E\|x-y\|_2^2:I(x;y)\le B\}.
$$

下确界对满足互信息约束的所有 x 与重建 y 的联合分布取得。则：

$$
D(p_X,B)\ge\frac d{2\pi e}\,2^{\frac2d(h(x)-B)}.
$$

这是经典结果，可通过反向高斯测试信道证明，参见 Cover（1999）。

**引理 3（按原文转述）：**若 x 在单位球面均匀分布，则：

$$
D(B)\ge2^{-2B/d}.
$$

**原文证明：**以 $A_d$ 表示球面面积，取 $h(x)=\log_2A_d$，代入引理 2 得：

$$
D(B)\ge\frac d{2\pi e}A_d^{2/d}2^{-2B/d}.
$$

由 Stirling 近似，原文写：

$$
A_d=\frac{2\pi^{d/2}}{\Gamma(d/2)}
\ge\left(\frac{2\pi e}{d}\right)^{d/2}
\sqrt{\frac{2d}{\pi}}\,(1-O(1/d)).
$$

代入后得到所声称下界。**译者提示：这一球面熵与环境空间微分熵的替换存在理论适用性疑点，详见配套文档，不应未经核查直接引用该下界。**

### B.2 QJL：1-bit 内积量化

MSE 最优量化器不保证无偏内积，尤其低位宽时偏差明显。两阶段方案先用少一位的 MSE 量化降低残差范数，再用 QJL 编码残差。QJL 是 Zandieh 等（2024a）提出的 1-bit 内积量化器。

**定义 1：**令 S 是元素独立服从 $\mathcal N(0,1)$ 的 d×d 矩阵，逐元素施加符号函数：

$$
Q_{\mathrm{qjl}}(x)=\operatorname{sign}(Sx),
\qquad
Q_{\mathrm{qjl}}^{-1}(z)=\frac{\sqrt{\pi/2}}dS^\top z.
$$

**引理 4：**对任意单位向量 x 和任意查询 y，QJL 满足：

$$
\mathbb E\langle y,Q_{\mathrm{qjl}}^{-1}(Q_{\mathrm{qjl}}(x))\rangle=\langle y,x\rangle,
$$

$$
\operatorname{Var}(\langle y,Q_{\mathrm{qjl}}^{-1}(Q_{\mathrm{qjl}}(x))\rangle)
\le\frac\pi{2d}\|y\|_2^2.
$$

**证明：**无偏性来自 QJL 原论文引理 3.2。令 $s_i$ 是 S 的各行，则估计量是 d 个独立同分布随机变量的平均：

$$
\frac1d\sum_{i=1}^d z_i,
\qquad z_i=\sqrt{\pi/2}(s_i^\top y)\operatorname{sign}(s_i^\top x).
$$

单个随机变量的方差满足：

$$
\operatorname{Var}(z_i)
\le\frac\pi2\mathbb E(s_i^\top y)^2
=\frac\pi2\|y\|_2^2.\tag{4}
$$

最后一步使用 $s_i^\top y\sim\mathcal N(0,\|y\|_2^2)$。独立性给出平均量方差至多 $\pi\|y\|_2^2/(2d)$。

## 附录 C 证明与技术说明〔原文第 17—20 页〕

### C.1 TurboQuant_mse

**说明 1：码本索引的熵编码。**索引 i 出现的概率为：

$$
p_i=\int_{t_{i-1}}^{t_i}f_X(u)\,du.
$$

对索引做最优编码，可使平均位宽接近该分布的熵，不改变失真。b=4 时，索引熵约为 3.8，最优前缀编码平均可节省约 5% 位宽。由于收益较小，作者为保持简单与速度，没有纳入实现。

**定理 1 的证明：**由旋转保持范数，设 $y=\Pi x$，$\tilde y$ 是码本重建，则：

$$
\begin{aligned}
D_{\mathrm{mse}}
&=\mathbb E\|y-\tilde y\|_2^2\\
&=\sum_{j=1}^d\mathbb E|y_j-\tilde y_j|^2\\
&=\sum_{j=1}^d\mathbb E|y_j-c_{\mathrm{idx}_j}|^2\\
&=d\,\mathbb E|y_1-c_{\mathrm{idx}_1}|^2\\
&=d\,C(f_X,b).
\end{aligned}
$$

各坐标同分布，因此可转化为 d 倍标量量化误差。这里求和不要求坐标独立。

接着需控制最优 k-means 代价。中等至较大维度下 $f_X$ 接近 $\mathcal N(0,1/d)$。对 b=1、2、3、4 数值求解，得到 $C$ 约为 0.36/d、0.117/d、0.03/d、0.009/d。对 b>4，原文使用 Panter–Dite 高分辨率公式，写为：

$$
C(f_X,b)\le\frac1{12}\left(\int f_X(u)^{1/3}\,du\right)^3 4^{-b}
=\frac{\sqrt3\pi}{2d}4^{-b}.
$$

乘以 d 得到定理结论。**译者提示：这里从有限维 Beta 分布到高斯近似、从高分辨率公式到全位宽上界的步骤，需结合配套理论核查阅读。**

### C.2 TurboQuant_prod

**定理 2 的证明：**先以 MSE 重建 $\tilde x_{\mathrm{mse}}$ 为条件。由 QJL 的无偏性：

$$
\begin{aligned}
\mathbb E[\langle y,\tilde x\rangle\mid\tilde x_{\mathrm{mse}}]
&=\langle y,\tilde x_{\mathrm{mse}}\rangle+
\mathbb E[\langle y,\tilde x_{\mathrm{qjl}}\rangle\mid\tilde x_{\mathrm{mse}}]\\
&=\langle y,\tilde x_{\mathrm{mse}}\rangle+\langle y,r\rangle\\
&=\langle y,x\rangle.
\end{aligned}
$$

再用全期望公式得到无条件无偏性。

对平方误差做相同条件化：

$$
\begin{aligned}
\mathbb E[|\langle y,x\rangle-\langle y,\tilde x\rangle|^2\mid\tilde x_{\mathrm{mse}}]
&=\mathbb E[|\langle y,r\rangle-\langle y,\tilde x_{\mathrm{qjl}}\rangle|^2\mid\tilde x_{\mathrm{mse}}]\\
&=\operatorname{Var}(\langle y,\tilde x_{\mathrm{qjl}}\rangle\mid\tilde x_{\mathrm{mse}})\\
&\le\frac\pi{2d}\|r\|_2^2\|y\|_2^2.
\end{aligned}
$$

其中残差 QJL 重建按 $\gamma=\|r\|_2$ 缩放。全期望给出：

$$
D_{\mathrm{prod}}
\le\frac\pi{2d}\|y\|_2^2\mathbb E\|x-\tilde x_{\mathrm{mse}}\|_2^2
=\frac\pi{2d}\|y\|_2^2D_{\mathrm{mse}}(b-1).
$$

代入定理 1 的 b−1 位结果，即得到 $\sqrt3\pi^2\|y\|_2^2 4^{-b}/d$。

### C.3 下界

作者通过证明任意压缩算法的最优可达失真下界，比较 TurboQuant 与最优值的差距。证明使用 Yao 极小极大原理，将最坏固定输入上的随机算法转化为困难输入分布上的确定性算法，再应用 Shannon 下界。

**定理 3（按原文转述）：**任意 $Q:S^{d-1}\to\{0,1\}^{bd}$ 和解码映射，存在单位向量 x，使 MSE 至少为 $4^{-b}$；还存在单位查询 y，使内积平方误差至少为 $4^{-b}/d$。

作者指出，球面填充也可以得到最坏情况误差下界，但这里的下界针对期望失真，与上界中的期望度量一致。

**原文证明：**由 Yao 原理，最优随机算法在最坏输入上的期望误差，等于最优确定性算法在最困难输入分布下的期望误差。该值不小于输入在球面均匀分布时的最优误差。使用引理 3 得 $D_{\mathrm{mse}}\ge4^{-b}$。

又有：

$$
D_{\mathrm{mse}}
=\sum_{j=1}^d\mathbb E|x_j-[Q^{-1}(Q(x))]_j|^2
=\sum_{j=1}^d\mathbb E|\langle e_j,x\rangle-\langle e_j,Q^{-1}(Q(x))\rangle|^2.
$$

由抽屉原理，至少存在一个标准基向量 $e_j$，使对应内积平方误差不小于 $4^{-b}/d$。证明完成。**译者提示：其结论依赖附录 B 的球面下界，不能脱离该前提单独视作已核实的有限维普适定理。**

## 附录 D 补充实验〔原文第 20—21 页〕

图 5 比较 2-bit 情况下，不同原始平均内积对应的误差分布。TurboQuant_prod 的方差基本不随原始内积改变；TurboQuant_mse 的偏差则依赖平均内积，平均内积越大，偏差越大。

**图 5 中文图注：**在 b=2 时，TurboQuant_prod 的内积误差方差保持相对稳定，而 TurboQuant_mse 的误差分布随平均内积变化。四组平均内积为 0.01、0.06、0.10、0.17。原图图注使用“方差增加”的说法，正文强调“偏差增加”，二者不完全一致，不宜混用。

## 附录 E 实现〔原文第 20—22 页〕

量化与解码阶段都需要随机旋转。实践中使用结构化随机 Hadamard 变换：先随机翻转坐标符号，再执行快速 Hadamard 变换，把矩阵向量乘法从朴素 $O(d^2)$ 降为 $O(d\log d)$，适合 CPU 与 GPU。

prod 版本概念上仍是两阶段：先用 b−1 bit 的 mse 版本量化，再用 1-bit QJL 量化残差，保存两部分所需信息。

### 向量搜索

数据库向量 $x_1,\ldots,x_n$ 量化后，对查询 q 估计 $\langle q,x_i\rangle$。它可以分解为残差 QJL 项与码本项。由算法 2 写成完整形式为：

$$
\widehat{\langle q,x_i\rangle}
=\frac{\sqrt{\pi/2}}d\gamma_i\langle Sq,z_i\rangle
+\sum_{k=1}^d(\Pi q)_k c_{\mathrm{idx}_{ik}},
\qquad z_i=\operatorname{sign}(Sr_i).
$$

这一公式按算法展开，显式补足了原附录 E 简写中未清楚保留的归一化系数。残差项只需按符号累加 Sq 的坐标。码本项可为每个查询预计算 d 张小查找表：

$$
L^{(k)}_j=(\Pi q)_k c_j.
$$

原文使用 LUT16 的 AVX2 寄存器内查表技术：对总位宽 b≤5，mse 子量化器位宽为 b−1，因此至多 16 个中心。PSHUFB 指令可并行查表，还可以把查表项本身量化为 8-bit，以利用 SIMD。

### KV 缓存

设键、值缓存 $K,V\in\mathbb R^{n\times d}$。逐行量化得到压缩表示。自回归解码时，先用查询 q 与重建键计算注意力分数，经 softmax 得权重 a，再与重建值相乘。

直接把整个缓存解码回 HBM 中的全精度表示效率较低。更好的方式是融合 GPU 内核：从 HBM 把量化数据加载到片上共享内存和寄存器，在内核中即时查表解码并完成混合精度矩阵乘法，减少昂贵的 HBM 数据传输。

FLUTE（Guo 等，2024）为非均匀 LUT 量化开发了高效融合内核，最初用于静态 LLM 权重，并采用 Stream-K 等负载分配技术。本文基于其公开代码修改反量化模块，实现 KV 缓存的混合精度矩阵乘法。作者报告该实现比传统浮点 GEMM 内核快 2—4 倍。

## 术语速查

| 英文 | 中文 | 阅读提示 |
|---|---|---|
| Vector quantization | 向量量化 | 压缩数值表示，不自动完成语义归纳或选择性遗忘 |
| Distortion–rate function | 失真—码率函数 | 给定位预算可达到的失真关系 |
| Data-oblivious | 数据无关 | 无需在目标数据库上学习专用码本 |
| Random rotation | 随机旋转 | 改善坐标分布，保留原始欧氏几何 |
| Lloyd–Max quantizer | Lloyd–Max 标量量化器 | 通过阈值和条件均值交替迭代求码本 |
| Residual | 残差 | 原向量减去第一阶段重建向量 |
| QJL | 量化 Johnson–Lindenstrauss 变换 | 通过符号 sketch 估计内积 |
| Unbiased | 无偏 | 对随机性取期望正确，不保证每次检索排序正确 |
| MSE | 均方误差 | 本文向量级为期望平方 L2 范数，不除以 d |
| Recall@1@k | 真正第一近邻的前 k 命中率 | 不等于常见的 top-k 集合平均召回 |
| KV cache | 键值缓存 | Transformer 历史 token 的中间表示 |

## 参考文献〔原文第 10—14 页〕

以下保留原书目信息和顺序，清理 PDF 的换行、连字和重复页眉，不将论文标题强译，以便检索。附录 A 中的比较是原论文的讨论，不是译者对所有被引论文重新完成的独立评审。

```text
Elastic search., 2025. https://www.elastic.co/enterprise-search/ vector-search. Qdrant vectore search., 2025. https://qdrant.tech/. Pgvector search., 2025. https://github.com/pgvector/pgvector/. Pinecone vectore database., 2025. https://www.pinecone.io/. Josh Achiam, Steven Adler, Sandhini Agarwal, Lama Ahmad, Ilge Akkaya, Florencia Leoni Ale- man, Diogo Almeida, Janko Altenschmidt, Sam Altman, Shyamal Anadkat, et al. Gpt-4 technical report. arXiv preprint arXiv:2303.08774, 2023. Thomas D Ahle, Michael Kapralov, Jakob BT Knudsen, Rasmus Pagh, Ameya Velingker, David P Woodruff, and Amir Zandieh. Oblivious sketching of high-degree polynomial kernels. In Pro- ceedings of the Fourteenth Annual ACM-SIAM Symposium on Discrete Algorithms, pp. 141–160. SIAM, 2020. Joshua Ainslie, James Lee-Thorp, Michiel de Jong, Yury Zemlyanskiy, Federico Lebron, and Sumit Sanghai. Gqa: Training generalized multi-query transformer models from multi-head check- points. In Proceedings of the 2023 Conference on Empirical Methods in Natural Language Pro- cessing, pp. 4895–4901, 2023. Anthropic. Claude, 2024. https://www.anthropic.com/news/claude-3-family. Saleh Ashkboos, Amirkeivan Mohtashami, Maximilian L Croci, Bo Li, Pashmina Cameron, Martin Jaggi, Dan Alistarh, Torsten Hoefler, and James Hensman. Quarot: Outlier-free 4-bit inference in rotated llms. arXiv preprint arXiv:2404.00456, 2024a. Saleh Ashkboos, Amirkeivan Mohtashami, Maximilian L. Croci, Bo Li, Pashmina Cameron, Martin Jaggi, Dan Alistarh, Torsten Hoefler, and James Hensman. Quarot: Outlier-free 4-bit inference in rotated llms, 2024b. URL https://arxiv.org/abs/2404.00456. Artem Babenko and Victor Lempitsky. Additive quantization for extreme vector compression. In Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition, pp. 931–938, 2014. Yushi Bai, Xin Lv, Jiajie Zhang, Hongchang Lyu, Jiankai Tang, Zhidian Huang, Zhengxiao Du, Xiao Liu, Aohan Zeng, Lei Hou, Yuxiao Dong, Jie Tang, and Juanzi Li. Longbench: A bilingual, multitask benchmark for long context understanding. arXiv preprint arXiv:2308.14508, 2023. Iz Beltagy, Matthew E Peters, and Arman Cohan. Longformer: The long-document transformer. arXiv preprint arXiv:2004.05150, 2020.

Zefan Cai, Yichi Zhang, Bofei Gao, Yuliang Liu, Tianyu Liu, Keming Lu, Wayne Xiong, Yue Dong, Baobao Chang, Junjie Hu, et al. Pyramidkv: Dynamic kv cache compression based on pyramidal information funneling. arXiv preprint arXiv:2406.02069, 2024. Jerry Chee, Yaohui Cai, Volodymyr Kuleshov, and Christopher M De Sa. Quip: 2-bit quantization of large language models with guarantees. Advances in Neural Information Processing Systems, 36:4396–4429, 2023. Jerry Chee, Yaohui Cai, Volodymyr Kuleshov, and Christopher De Sa. Quip: 2-bit quantization of large language models with guarantees, 2024. URL https://arxiv.org/abs/2307. 13304. Thomas M Cover. Elements of information theory. John Wiley & Sons, 1999. Damai Dai, Chengqi Deng, Chenggang Zhao, RX Xu, Huazuo Gao, Deli Chen, Jiashi Li, Wangding Zeng, Xingkai Yu, Y Wu, et al. Deepseekmoe: Towards ultimate expert specialization in mixture- of-experts language models. arXiv preprint arXiv:2401.06066, 2024. Tim Dettmers, Mike Lewis, Younes Belkada, and Luke Zettlemoyer. Gpt3. int8 (): 8-bit matrix multiplication for transformers at scale. Advances in Neural Information Processing Systems, 35: 30318–30332, 2022. Shichen Dong, Wen Cheng, Jiayu Qin, and Wei Wang. Qaq: Quality adaptive quantization for llm kv cache. arXiv preprint arXiv:2403.04643, 2024. Matthijs Douze, Alexandr Guzhva, Chengqi Deng, Jeff Johnson, Gergely Szilvasy, Pierre- Emmanuel Mazar´e, Maria Lomeli, Lucas Hosseini, and Herv´e J´egou. The faiss library. 2024. Abhimanyu Dubey, Abhinav Jauhri, Abhinav Pandey, Abhishek Kadian, Ahmad Al-Dahle, Aiesha Letman, Akhil Mathur, Alan Schelten, Amy Yang, Angela Fan, et al. The llama 3 herd of models. arXiv preprint arXiv:2407.21783, 2024. Darren Edge, Ha Trinh, Newman Cheng, Joshua Bradley, Alex Chao, Apurva Mody, Steven Truitt, and Jonathan Larson. From local to global: A graph rag approach to query-focused summariza- tion. arXiv preprint arXiv:2404.16130, 2024. Elias Frantar, Saleh Ashkboos, Torsten Hoefler, and Dan Alistarh. Gptq: Accurate post-training quantization for generative pre-trained transformers. arXiv preprint arXiv:2210.17323, 2022. Yao Fu, Rameswar Panda, Xinyao Niu, Xiang Yue, Hannaneh Hajishirzi, Yoon Kim, and Hao Peng. Data engineering for scaling language models to 128k context. arXiv preprint arXiv:2402.10171, 2024. URL https://github.com/FranxYao/ Long-Context-Data-Engineering. Jianyang Gao, Yutong Gou, Yuexuan Xu, Yongyi Yang, Cheng Long, and Raymond Chi-Wing Wong. Practical and asymptotically optimal quantization of high-dimensional vectors in euclidean space for approximate nearest neighbor search. arXiv preprint arXiv:2409.09913, 2024. Yunfan Gao, Yun Xiong, Xinyu Gao, Kangxiang Jia, Jinliu Pan, Yuxi Bi, Yi Dai, Jiawei Sun, Haofen Wang, and Haofen Wang. Retrieval-augmented generation for large language models: A survey. arXiv preprint arXiv:2312.10997, 2, 2023. Tiezheng Ge, Kaiming He, Qifa Ke, and Jian Sun. Optimized product quantization for approximate nearest neighbor search. In Proceedings of the IEEE conference on computer vision and pattern recognition, pp. 2946–2953, 2013. Allen Gersho. Asymptotically optimal block quantization. IEEE Transactions on information the- ory, 25(4):373–380, 1979. Allen Gersho. On the structure of vector quantizers. IEEE Transactions on Information Theory, 28 (2):157–166, 1982. Han Guo, William Brandon, Radostin Cholakov, Jonathan Ragan-Kelley, Eric P Xing, and Yoon Kim. Fast matrix multiplications for lookup table-quantized llms. arXiv preprint arXiv:2407.10960, 2024.

Ruiqi Guo, Philip Sun, Erik Lindgren, Quan Geng, David Simcha, Felix Chern, and Sanjiv Ku- mar. Accelerating large-scale inference with anisotropic vector quantization. In International Conference on Machine Learning, pp. 3887–3896. PMLR, 2020. Ran Hadad and Uri Erez. Dithered quantization via orthogonal transformations. IEEE Transactions on Signal Processing, 64(22):5887–5900, 2016. Insu Han, Praneeth Kacham, Amin Karbasi, Vahab Mirrokni, and Amir Zandieh. Polarquant: Quan- tizing kv caches with polar transformation. arXiv preprint arXiv:2502.02617, 2025a. Insu Han, Michael Kapralov, Ekaterina Kochetkova, Kshiteej Sheth, and Amir Zandieh. Balancekv: Kv cache compression through discrepancy theory. arXiv preprint arXiv:2502.07861, 2025b. Coleman Hooper, Sehoon Kim, Hiva Mohammadzadeh, Michael W Mahoney, Yakun Sophia Shao, Kurt Keutzer, and Amir Gholami. Kvquant: Towards 10 million context length llm inference with kv cache quantization. arXiv preprint arXiv:2401.18079, 2024. Herve Jegou, Matthijs Douze, and Cordelia Schmid. Product quantization for nearest neighbor search. IEEE transactions on pattern analysis and machine intelligence, 33(1):117–128, 2010. Greg Kamradt. Needle in a haystack - pressure testing llms., 2023. https://github.com/ gkamradt/LLMTest_NeedleInAHaystack. Hao Kang, Qingru Zhang, Souvik Kundu, Geonhwa Jeong, Zaoxing Liu, Tushar Krishna, and Tuo Zhao. Gear: An efficient kv cache compression recipefor near-lossless generative inference of llm. arXiv preprint arXiv:2403.05527, 2024. Jared Kaplan, Sam McCandlish, Tom Henighan, Tom B Brown, Benjamin Chess, Rewon Child, Scott Gray, Alec Radford, Jeffrey Wu, and Dario Amodei. Scaling laws for neural language models. arXiv preprint arXiv:2001.08361, 2020. Omar Khattab and Matei Zaharia. Colbert: Efficient and effective passage search via contextualized late interaction over bert. In Proceedings of the 43rd International ACM SIGIR conference on research and development in Information Retrieval, pp. 39–48, 2020. Junhyuck Kim, Jongho Park, Jaewoong Cho, and Dimitris Papailiopoulos. Lexico: Ex- treme kv cache compression via sparse coding over universal dictionaries. arXiv preprint arXiv:2412.08890, 2024. Sehoon Kim, Coleman Hooper, Amir Gholami, Zhen Dong, Xiuyu Li, Sheng Shen, Michael W Mahoney, and Kurt Keutzer. Squeezellm: Dense-and-sparse quantization. arXiv preprint arXiv:2306.07629, 2023. Yuhong Li, Yingbing Huang, Bowen Yang, Bharat Venkitesh, Acyr Locatelli, Hanchen Ye, Tianle Cai, Patrick Lewis, and Deming Chen. Snapkv: Llm knows what you are looking for before generation. arXiv preprint arXiv:2404.14469, 2024. Ji Lin, Jiaming Tang, Haotian Tang, Shang Yang, Wei-Ming Chen, Wei-Chen Wang, Guangxuan Xiao, Xingyu Dang, Chuang Gan, and Song Han. Awq: Activation-aware weight quantization for on-device llm compression and acceleration. Proceedings of Machine Learning and Systems, 6: 87–100, 2024. Zichang Liu, Aditya Desai, Fangshuo Liao, Weitao Wang, Victor Xie, Zhaozhuo Xu, Anastasios Kyrillidis, and Anshumali Shrivastava. Scissorhands: Exploiting the persistence of importance hypothesis for llm kv cache compression at test time. Advances in Neural Information Processing Systems, 36, 2024a. Zirui Liu, Jiayi Yuan, Hongye Jin, Shaochen Zhong, Zhaozhuo Xu, Vladimir Braverman, Beidi Chen, and Xia Hu. Kivi: A tuning-free asymmetric 2bit quantization for kv cache. arXiv preprint arXiv:2402.02750, 2024b. Stuart Lloyd. Least squares quantization in pcm. IEEE transactions on information theory, 28(2): 129–137, 1982.

Vladimir Malinovskii, Andrei Panferov, Ivan Ilin, Han Guo, Peter Richt´arik, and Dan Alistarh. Pushing the limits of large language model quantization via the linearity theorem, 2024. URL https://arxiv.org/abs/2411.17525. Joel Max. Quantizing for minimum distortion. IRE Transactions on Information Theory, 6(1):7–12, 1960. Mahdi Nikdan, Amir Zandieh, Dan Alistarh, and Vahab Mirrokni. Eco: Quantized training without full-precision master weights. arXiv preprint arXiv:2601.22101, 2026. PF Panter and Wu Dite. Quantization distortion in pulse-count modulation with nonuniform spacing of levels. Proceedings of the IRE, 39(1):44–48, 1951. Jeffrey Pennington, Richard Socher, and Christopher Manning. GloVe: Global vectors for word representation. In Alessandro Moschitti, Bo Pang, and Walter Daelemans (eds.), Proceedings of the 2014 Conference on Empirical Methods in Natural Language Processing (EMNLP), pp. 1532–1543, Doha, Qatar, October 2014. Association for Computational Linguistics. doi: 10. 3115/v1/D14-1162. URL https://aclanthology.org/D14-1162/. Keshav Santhanam, Omar Khattab, Jon Saad-Falcon, Christopher Potts, and Matei Zaharia. Colbertv2: Effective and efficient retrieval via lightweight late interaction. arXiv preprint arXiv:2112.01488, 2021. Jay Shah, Ganesh Bikshandi, Ying Zhang, Vijay Thakkar, Pradeep Ramani, and Tri Dao. Flashattention-3: Fast and accurate attention with asynchrony and low-precision. arXiv preprint arXiv:2407.08608, 2024. Claude E Shannon. A mathematical theory of communication. The Bell system technical journal, 27(3):379–423, 1948. Claude E Shannon et al. Coding theorems for a discrete source with a fidelity criterion. IRE Nat. Conv. Rec, 4(142-163):1, 1959. Noam Shazeer. Fast transformer decoding: One write-head is all you need. arXiv preprint arXiv:1911.02150, 2019. Zunhai Su, Zhe Chen, Wang Shen, Hanyu Wei, Linge Li, Huangqi Yu, and Kehong Yuan. Rotatekv: Accurate and robust 2-bit kv cache quantization for llms via outlier-aware adaptive rotations, 2025. URL https://arxiv.org/abs/2501.16383. Gemini Team, Petko Georgiev, Ving Ian Lei, Ryan Burnell, Libin Bai, Anmol Gulati, Garrett Tanzer, Damien Vincent, Zhufeng Pan, Shibo Wang, et al. Gemini 1.5: Unlocking multimodal under- standing across millions of tokens of context. arXiv preprint arXiv:2403.05530, 2024. Nandan Thakur, Nils Reimers, Andreas R¨uckl´e, Abhishek Srivastava, and Iryna Gurevych. BEIR: A heterogeneous benchmark for zero-shot evaluation of information retrieval models. In Thirty-fifth Conference on Neural Information Processing Systems Datasets and Benchmarks Track (Round 2), 2021. URL https://openreview.net/forum?id=wCu6T5xFjeJ. Shay Vargaftik, Ran Ben Basat, Amit Portnoy, Gal Mendelson, Yaniv Ben Itzhak, and Michael Mitzenmacher. Eden: Communication-efficient and robust distributed mean estimation for fed- erated learning. In International Conference on Machine Learning, pp. 21984–22014. PMLR, 2022. Ashish Vaswani, Noam Shazeer, Niki Parmar, Jakob Uszkoreit, Llion Jones, Aidan N Gomez, Lukasz Kaiser, and Illia Polosukhin. Attention is all you need. NeurIPS, 2017. Roman Vershynin. High-dimensional probability: An introduction with applications in data science, volume 47. Cambridge university press, 2018. Jingdong Wang, Ting Zhang, Nicu Sebe, Heng Tao Shen, et al. A survey on learning to hash. IEEE transactions on pattern analysis and machine intelligence, 40(4):769–790, 2017.

Xiang Wu, Ruiqi Guo, David Simcha, Dave Dopson, and Sanjiv Kumar. Efficient inner product approximation in hybrid spaces. arXiv preprint arXiv:1903.08690, 2019. Haocheng Xi, Changhao Li, Jianfei Chen, and Jun Zhu. Training transformers with 4-bit integers, 2023. URL https://arxiv.org/abs/2306.11987. Guangxuan Xiao, Ji Lin, Mickael Seznec, Hao Wu, Julien Demouth, and Song Han. Smoothquant: Accurate and efficient post-training quantization for large language models. In International Conference on Machine Learning, pp. 38087–38099. PMLR, 2023a. Guangxuan Xiao, Yuandong Tian, Beidi Chen, Song Han, and Mike Lewis. Efficient streaming language models with attention sinks. arXiv preprint arXiv:2309.17453, 2023b. June Yong Yang, Byeongwook Kim, Jeongin Bae, Beomseok Kwon, Gunho Park, Eunho Yang, Se Jung Kwon, and Dongsoo Lee. No token left behind: Reliable kv cache compression via importance-aware mixed precision quantization. arXiv preprint arXiv:2402.18096, 2024. Yuxuan Yue, Zhihang Yuan, Haojie Duanmu, Sifan Zhou, Jianlong Wu, and Liqiang Nie. Wkvquant: Quantizing weight and key/value cache for large language models gains more. arXiv preprint arXiv:2402.12065, 2024. Paul Laszlo Zador. Development and evaluation of procedures for quantizing multivariate distribu- tions. Stanford University, 1964. Amir Zandieh, Majid Daliri, and Insu Han. Qjl: 1-bit quantized jl transform for kv cache quantiza- tion with zero overhead, 2024a. URL https://arxiv.org/abs/2406.03482. Amir Zandieh, Insu Han, Vahab Mirrokni, and Amin Karbasi. Subgen: Token generation in sublin- ear time and memory. arXiv preprint arXiv:2402.06082, 2024b. Tianyi Zhang, Jonah Yi, Zhaozhuo Xu, and Anshumali Shrivastava. Kv cache is 1 bit per channel: Efficient large language model inference with coupled quantization. arXiv preprint arXiv:2405.03917, 2024a. Zhenyu Zhang, Ying Sheng, Tianyi Zhou, Tianlong Chen, Lianmin Zheng, Ruisi Cai, Zhao Song, Yuandong Tian, Christopher R´e, Clark Barrett, et al. H2o: Heavy-hitter oracle for efficient gen- erative inference of large language models. Advances in Neural Information Processing Systems, 36, 2024b.
```
