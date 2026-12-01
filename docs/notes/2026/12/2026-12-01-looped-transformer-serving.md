---
layout: default
title: "Looped Transformer：共享权重如何换来更深计算，代价转移到哪里？"
date: 2026-12-01
track: cross-deployment
tags: [transformer, recurrent-depth, looped-transformer, inference, kv-cache, ml-systems, serving, latent-reasoning]
permalink: /notes/2026/12/2026-12-01-looped-transformer-serving/
---
# Looped Transformer：共享权重如何换来更深计算，代价转移到哪里？

**[打开中文交互原理演示]({{ '/interactive/2026-12-01-looped-transformer-serving-map.html' | relative_url }})** · [知识关系图]({{ '/knowledge-graph.html' | relative_url }}) · [Study QA]({{ '/study-qa/' | relative_url }}) · [选题记录]({{ '/selection-history/' | relative_url }})

> **研究性质**：跨论文、开源实现和模型发布的工程综合，不是一篇新论文，也不是把不同公司的模型拼成一个共同架构。本文把共享权重循环深度的共同问题、各家具体机制、推理引擎约束和部署取舍放在同一比较框架中。所有作者数据均标为原始报告；本站没有独立复现这些大模型结果。

**它解决什么？** 传统 Transformer 想增加计算深度，通常要增加不同层的权重；循环式 Transformer 复用一段层来多次计算，但这会把成本从权重存储转移到重复计算、显存带宽、KV Cache 和动态批处理。**你会学到什么？** 怎样区分参数量、执行深度和每 token 计算量，判断不同循环架构的训练稳定性与缓存策略，并为单卡 96GB 和受控多 GPU 部署设计可验证的 Serving 路径。

## 研究贡献、具体创新与非创新边界

**本篇实际贡献**

1. 建立可比较的系统模型：把“存了多少套不同权重”“每个 token 实际执行多少层”“每轮激活多少专家”“需要多少 KV 状态”分开核算，避免把参数量下降误读成推理 FLOPs 同比例下降。
2. 对照不同架构改动：循环块如何读取历史残差、循环状态怎样更新、训练时如何采样循环次数、推理时如何共享或释放 KV Cache。
3. 纳入 Looped CED 研究，解释为什么循环要放在全局 KV 来源所在的 encoder，以及随机循环深度训练如何支持 last-round KV sharing；同时区分小模型质量实验与 552B 规模的纯 Serving 成本实验。
4. 将模型机制映射到 Serving：固定循环与 token 级动态循环对批处理、缓存池、监控指标和引擎兼容性的不同要求，并分别给出 On-prem 与 Controlled Hybrid 的落地路径。

**具体创新在哪里**

本篇没有提出新的 Transformer 算法。新增价值在于把近期产品与论文的机制拆成互不替代的设计轴：参数共享决定“重复使用哪套权重”；残差记忆决定“前几轮的信息如何被保留”；循环调度决定“哪些 token 需要再算”；KV 策略决定“重复计算要保留多少注意力状态”；Serving 调度决定“不同循环深度能否有效共批”。其中，Looped CED（Leng et al., 2026-11-09）是最直接的 Serving 研究案例：它把循环放在生成全局 KV 的 encoder，并用随机循环深度训练固定点，使推理时可以只保留最后一轮 KV。这个创新属于该论文，不是本站提出的新算法。所有路线仍须联合评估，不能仅凭参数量或单一 benchmark 下结论。

**哪些不是新发明**

- 共享层和递归深度有更早的基础工作。Universal Transformer 在 2018 年预印本、2019 年发表，已研究共享 Transformer 块、时间步编码和自适应计算；ALBERT 也曾通过跨层参数共享减少参数，但它的主要目标不是现代 decoder-only LLM 的潜在推理与动态循环 Serving。
- 残差连接、门控、注意力、KV Cache、MoE、早停和批处理都不是本轮新发明。新论文的贡献通常是把这些组件以不同方式用于“沿网络深度重复计算”。
- 厂商报告、研究原型和开源模型的结果不是同一 Benchmark。没有同参数、同训练 FLOPs、同推理 FLOPs、同硬件、同量化和同任务 Harness 的统一对照，就不能宣称某种 Loop 架构普遍优于标准 Transformer。

## 1. 先把“循环”定义清楚

本文的 Loop 指 **recurrent depth / looped Transformer**：同一个 token 的隐藏表示反复经过同一组 Transformer 层，层的权重被共享，但每轮看到的隐藏状态不同。

它与以下概念不同：

| 名称 | 发生循环或共享的轴 | 不能混为一谈的原因 |
|---|---|---|
| Looped / recurrent-depth Transformer | 同一 token 沿网络深度重复经过共享层 | 增加每 token 的串行计算深度，参数集合可以不变 |
| SSM / Mamba / ReplaySSM | 随 token 序列推进的状态递归 | 主要状态对象是序列状态，不是重复执行同一 Transformer 深度块 |
| MoE | 每层按 token 路由到不同专家 | 专家选择改变每轮激活权重，但本身不等于重复执行同一层 |
| Test-time token scaling / CoT | 继续生成更多可见 token | 增加序列长度和自回归步数，不等于隐藏层深度循环 |
| ALBERT 式跨层共享 | 不同网络层使用共享参数 | 共享参数本身不保证有循环状态、循环步数控制或 latent reasoning 训练 |

特别注意缩写 RLT 有歧义：本文的 RLT 专指 2026 年 11 月 12 日的 **Rectified Looped Transformer**，不是泛指所有 Recurrent Transformer，也不是 SSM。

## 2. 计算图到底改变了什么？

### 2.1 标准 Transformer

标准 decoder 可以写成：

\[
h_{l+1}=F_{\theta_l}(h_l), \quad l=0,\ldots,L-1
\]

每层有自己的一套参数 \(\theta_l\)。忽略 Embedding、输出头和 MoE 路由差异时，模型保存的 Transformer 层数和执行层数都约为 \(L\)。

### 2.2 循环式 Transformer

常见结构把层划成前缀、共享循环块和后缀：

\[
[P\text{ layers}\rightarrow K\text{ shared layers}\times R\rightarrow C\text{ layers}]
\]

共享块为 \(B_\theta\)，则：

\[
h_{\mathrm{loop}}^{(r+1)}=B_\theta(h_{\mathrm{loop}}^{(r)})
\]

模型只保存 \(P+K+C\) 套不同层参数，但每个 token 执行：

\[
D_{\mathrm{exec}}=P+RK+C
\]

例如一个示意结构 [4 → 12×3 → 4]：

- 不同层权重：\(4+12+4=20\) 层；
- 实际层执行：\(4+12\times3+4=44\) 次；
- 共享核心权重只存一份，但核心仍要执行三轮。

**关键区别：参数存储量没有乘以 R，不代表计算量没有乘以 R。** 如果循环块占据主要计算量，前向 FLOPs 仍大致随 R 增长；实际数值还取决于注意力模式、上下文长度、MoE 激活专家数、KV 复用和 Kernel。

### 2.3 三个容易混淆的量

定义：

- \(P_{\mathrm{unique}}\)：模型中不同权重的总量；
- \(P_{\mathrm{active}}\)：一次模型执行中实际参与矩阵运算的权重规模；
- \(D_{\mathrm{exec}}\)：按执行顺序计算的层访问次数。

对于稠密循环块，\(P_{\mathrm{unique}}\) 可以明显下降，但每个 token 的计算仍需多次运行同一块。对于 MoE 循环块，单轮激活专家参数较少，但每多循环一次仍需再次读取和计算被选中的专家。

以 Thinking Machines Lab 的 Inkling 2 Mini 为例，模型卡明确给出 26.4B 总参数、3.4B 单轮 active parameters；三轮循环后报告 5.4B active parameters per token。它不是“只计算 3.4B 参数三次却仍只有 3.4B 成本”，而是把每轮执行的专家计算计入每 token 的激活规模。[官方模型卡](https://thinkingmachines.ai/model-card/inkling-2-mini/)

## 3. 代表性模型和论文：共享的是哪部分，改变的是哪一步？

### 3.1 近期可运行模型

| 模型 | 已核实的循环结构 | 资源与开放程度 | 需要特别核实的边界 |
|---|---|---|---|
| **Inkling 2 Mini**，Thinking Machines Lab，2026-11-20 | 24 层 decoder，中间 12 层执行三次；MoE 每层 top-8 / 128 experts；总参数 26.4B，active 5.4B（含循环） | Apache 2.0 权重；约 20GB 混合 NVFP4/MXFP8 checkpoint；官方列出 vLLM、SGLang 等本地路径，建议至少 32GB VRAM | 1M context 是模型支持上限，不等于 1M token、并发请求在任意 32GB GPU 上都能跑；量化格式与 Kernel 对 GPU 架构敏感 |
| **SenseNova-Loop-9B**，商汤，2026-11-17；AWQ/GGUF 于 11-18 更新 | 32 个不同 decoder layers；[4,28) 的 24 层共享块执行两次，总计 56 次层执行；两条 mHC 残差流；每四层为 3 个 linear attention + 1 个 full attention | Apache 2.0；公开 BF16、AWQ 4-bit、GGUF；512K context；官方估算 256K、8-bit KV 约 15 GiB，4-bit KV 约 12 GiB | vLLM PR #64832 和 SGLang PR #47281 是专门分支，不等于所有主线版本已完整支持；README 明确指出 vLLM 路径先支持 BF16 文本，不能假定 AWQ、多模态和长上下文都已验证 |
| **Ouro-1.4B / 2.6B**，ByteDance，2025-10-29 首发 | 分别使用 24 / 48 层共享堆栈，默认四轮；训练了可学习退出分布，推理时可按阈值提前退出 | Apache 2.0；训练 7.7T tokens；公开权重和研究代码 | 官方项目页说明 vLLM 原生支持在 v0.26.0 后被移除，v0.27.0+ 不再原生加载；旧版 Pin 不是长期生产方案 |
| **GLM-5.4 Loop Transformer**，Z.ai，2026-11-23 | 以预训练 GLM-5 为基础，将 28 层作为共享块执行两次（公告未公开完整基础模型层数）；每 token 的门控控制第二轮更新；第二轮复用第一轮的稀疏 KV 索引并增加局部窗口 | 厂商称约 750B 总参数；截至 2026-12-01 未找到可下载公开权重，官方公告称完成安全加固后再开放权重，公开 API 也仍待开放 | 官方公布的 30B 等参数消融不能替代 750B 旗舰模型的独立 Benchmark；“达到 2T–3T 模型水平”是厂商主张，不能作为已验证行业结论 |

来源： [Inkling 2 Mini 模型卡](https://thinkingmachines.ai/model-card/inkling-2-mini/)；[SenseNova-Loop 官方仓库](https://github.com/OpenSenseNova/SenseNova-Loop)；[Ouro 项目页](https://ouro-llm.github.io/)；[Z.ai GLM-5.4 公告](https://z.ai/blog/glm-5.4)。

### 3.2 各项研究的实际贡献

**Universal Transformer（2018/2019，基础工作）**

- 通过共享 Transformer 变换在深度方向反复计算；
- 引入时间步编码，让模型区分同一块的不同迭代；
- 探索 Adaptive Computation Time（ACT）式停止机制。

这证明共享权重递归深度不是 2026 年才出现的思想。现代 LLM 的新增问题是大规模预训练、长上下文 KV Cache、MoE、分布式 Serving 和可审计性。

原文：[Universal Transformers](https://arxiv.org/abs/1807.03819)。

**Ouro / ByteDance（2025-10-29）**

- 从预训练阶段构建循环语言模型，而不是只在推理时把一个普通模型硬重复几遍；
- 用熵正则化的退出分布训练不同深度的任务损失，再训练退出门；
- 在 7.7T tokens 上训练 1.4B / 2.6B 模型，并报告四轮深度效果及早停、KV Cache 共享实验。

Ouro 的项目页报告，在其 1.4B 模型上只保留最后一轮 KV Cache，GSM8K 从完整缓存的 78.9 降至 78.8，KV memory 降为四分之一；MATH-500 则从 82.4 降至 80.4。这个结果只说明该模型和该实验中的缓存策略可行，不能推广为任意 Loop 模型都可直接丢弃其他轮的 KV。[Ouro 结果与部署说明](https://ouro-llm.github.io/)。

**LOTUS / Microsoft Research（2026-06-30）**

- 在问题和答案之间放入可学习的 latent blocks；
- 用同一个基础 Transformer 循环处理这些 latent blocks；
- 训练时让每个 latent 位置通过基础 LM Head 对齐到对应的 gold CoT token，多个位置并行监督。

论文在 Llama-3.2-3B 上报告 GSM8K 70.0%，显式 CoT 为 71.5%；H100、batch size 1 下思考阶段 latency 从 338.8ms 降到 133.0ms。它优化的是“把可见 CoT token 的串行生成换成并行 latent refinement”，不是所有通用聊天模型都可直接套用的 Serving 架构。论文结果来自数学任务，不能推断企业 Agent、多轮工具调用和其他领域也有相同收益。

原文与代码：[Microsoft Research](https://www.microsoft.com/en-us/research/publication/bridging-the-gap-between-latent-and-explicit-reasoning-with-looped-transformers/) · [arXiv](https://arxiv.org/abs/2606.31779) · [GitHub](https://github.com/yingfan-bot/lotus)。

**ARLoop（2026-11-03）**

- 将 Attention Residuals 引入循环深度，让每个子层通过注意力选择此前哪些深度更新应被复用；
- 发现保留完整残差历史并非总是必要：保留初始 embedding 和最近若干块的 sliding window，在较大循环深度下可以达到或超过 full-history 版本；
- 提供受控 140M / 370M 实验，以及 0.6B / 1.2B 的更大预训练模型、数据准备、训练与评测代码。

论文报告 0.6B 模型在 180B tokens、三轮循环下，GSM8K 为 40.9，PreNormLoop 为 35.7；1.2B 模型使用 500B tokens。单 H100 训练对照中，sliding-window 版本平均吞吐比 PreNormLoop 低约 10%，full-history 低约 15%，显存基本相近。因此它证明的是残差读取方式影响质量，而不是“Attention Residuals 免费加速推理”。

原文：[arXiv](https://arxiv.org/abs/2611.05234) · [官方 MIT 仓库](https://github.com/OSU-NLP-Group/ARLoop)。

**Loopback Transformer（2026-11-04）**

- 将残差视为沿网络深度写入、传递和读取的记忆；
- 不存储包含历史输入的完整 block output，而是单独存储每次 block update，并把循环初始输入放在独立路径上；
- 用几何衰减给更新总权重设上限，再用 attention 按内容重新分配权重。

它针对一个具体耦合问题：如果对完整 block output 做加权，历史输入也会被重复加权；如果把输入和所有更新一起放入一个 softmax，它们会争夺固定的总权重。Loopback 把输入强度、更新总量和更新分配拆开控制。

论文在 ClimbMix 上比较 191M、374M、778M、1.4B、3B 五个规模，训练 tokens 与执行深度匹配；报告 Loopback 使用标准 Transformer 40%–75% 的 Transformer 参数。1.4B 与 3B 的每个实验臂只有一次训练运行，因此较大规模的结果不具备多 seed 统计保证。代码与项目页：[arXiv](https://arxiv.org/abs/2611.07226) · [MIT 代码](https://github.com/yancyou/Loopback) · [作者交互页](https://yancyou.github.io/Loopback_page/)。

**Rectified Looped Transformer（2026-11-12）**

- 把每轮网络输出解释为一个 endpoint prediction；
- 下一轮输入不再完全替换为预测值，而是按剩余循环时间在旧状态和预测之间插值；
- 在给定 Lipschitz / 更新幅度假设下，证明状态范数可获得与循环深度无关的界，并把初始扰动放大上界从指数级降低为多项式级。

其关键更新是：

\[
x_{k+1}=(1-\eta_k)x_k+\eta_k F_\theta(x_k,t_k),\qquad
\eta_k=\frac{1}{K-k}
\]

这不是新参数或额外前向层，而是改变反馈状态如何前进。理论保证依赖论文假设；不能把它解释为任意模型、任意输入和任意深度下都稳定。论文给出语言建模和深度外推实验，但本轮没有确认到作者发布的完整训练代码与模型权重。

原文：[Rectified Looped Transformer](https://arxiv.org/abs/2611.16265)。

**Loop-Count Schedules（2026-11-22）**

- 在每个循环 pass 上加入 attention / FFN 两个可学习残差门；
- 比较固定 R=2、R 从 1–6 均匀采样、R 从 2–4 采样三种训练调度；
- 记录逐 token、逐层的隐藏状态方向、范数、gate 值与 KV Cache 复用代价。

作者在 46M–110M 模型、2B tokens、单张 RTX 5080 16GB 上运行 13 组实验；其中六层主对照的 headline runs 用两个 seed 重复。作者报告训练时允许 R=1 会使后续 pass 的门值偏小，而不允许 R=1 的 {2,3,4} 设置能保留更强的循环更新。但这里的因果解释必须谨慎：{1,…,6} 与 {2,3,4} 不只改变下界，也改变上界和平均循环数，因此不能把所有差异都归因于“是否出现 R=1”。

该研究还报告：第一轮 K/V 在后续轮次复用会牺牲约 0.01–0.03 nats，并把推理 KV Cache 减半；这是小模型实验，不是所有长上下文架构的通用结论。

原文与代码：[arXiv](https://arxiv.org/abs/2611.29704) · [训练代码与 traces](https://github.com/kvoyager/gatedloop-transformer)。

**Looped CED：把循环放到全局 KV 来源，而不只是重复读取缓存（2026-11-09）**

Jiaqi Leng 等人的 [Looping Deeper Without Growing the KV Cache: Recurrent Depth for Causal Encoder-Decoders](https://arxiv.org/abs/2611.13378) 是本篇最直接关联 Serving 的一手研究。它不是一个通用的 KV 压缩插件，而是把 Causal Encoder–Decoder（CED）的跨层 KV 共享，与循环 Transformer 的跨轮 KV 共享结合起来。

- **结构与循环位置**：CED 的每层保留短窗口 Sliding-Window Attention（SWA），只有稀疏 encoder 层产生完整上下文的 global KV；decoder 多层读取 encoder 投影出的共享 global KV。论文的 12 层控制模型把 encoder 放在 L0–5、decoder 放在 L6–11，SWA 窗口为 128 tokens；L2 是 encoder global-KV source，L6 生成 decoder 侧共享投影。四层循环核心放在 L2–5，因此每轮都会重新计算 global-KV source。相反，decoder loop 在 L7–10 重复读取已经固定的 global KV；只循环 SWA-only 区域则无法持续改善 128-token 窗口以外的长程检索。
- **训练与缓存**：每条训练序列的循环深度从均值为 8 的 Poisson 分布采样（至少 1 轮），梯度回传最后 4 轮；推理时固定运行 8 轮。训练让后续层在不同深度的状态上工作，促使循环状态收敛到对深度变化不敏感的固定点。推理时，一个历史 token 完成全部轮次后只保留最后一轮的 global KV 和循环核心的 local SWA KV；后续 token 的每一轮都读取这些历史终态缓存，但当前 token 自己的中间状态仍按轮更新。
- **固定点证据**：论文定义相邻轮相对状态变化 \(\rho_r=\|h_r-h_{r-1}\|/\|h_{r-1}\|\)。150M、6B-token 的随机深度模型中，\(\rho_r\) 从第 4 轮约 13% 降至第 8 轮约 1.7%，第 32 轮约 0.014%；第 7 到第 8 轮的 L2 global KV 变化约 3%。确定性固定 8 轮的对照没有收敛，而出现周期 4 的状态循环；其 last-round KV 相对 per-round KV 的 BPB 退化为 +0.0317。**所以 last-round cache 不是只要权重共享就能开启的优化，必须先验证状态收敛与缓存语义。**
- **模型质量实验**：作者从头训练 90M、150M、340M 的稠密模型，2048-token context，标准模型每层保留完整因果 KV；CED 模型用 128-token SWA 和稀疏 global KV。150M、6B tokens、8 轮时，encoder-loop CED 的验证 BPB 为 0.8468，未循环 CED 为 0.8716，dense loop 为 0.8461（越低越好）。150M CED encoder loop 的 last-round / per-round KV 分别为 0.8463 / 0.8465，差异约 -0.0002；作者在全部 2,829 个验证样本上的配对区间也支持差异很小。作者匹配了参数规模和训练 token 数，**没有匹配训练 FLOPs**，因为循环模型实际执行更多轮次。
- **Serving 实验**：在 4×GB200（TP4）上，用原始 DeepSeek-V4.1-Flash 权重把 18 层核心循环 8 轮。作者报告 global KV 从 per-layer/per-round baseline 的 60.0KB/token 降到 Looped CED 的 1.6KB/token（36.8×），8K 输入/1K 输出的峰值吞吐为 185.1 vs 50.9 tokens/s/GPU（3.6×），128K 请求从 baseline 的 OOM 变为 38 个并发请求。8×H200 附录报告 last-round CED 可容纳 44 个 524K 请求、23 个 1M 请求；per-round KV 对照分别只能容纳 5 个和 2 个。1M/524K 的部分结果是预分配 KV 后测 decode，不等于完整 prefill 与端到端首 token 延迟。

**证据边界**：作者明确说明 552B serving 使用未经循环训练的原始权重，测的是成本，不是 552B 模型质量；last-round KV 在这个大模型上的有效性是假设从 90M–340M 小模型迁移而来。论文的 552B 模型实验使用 SGLang commit da64c5cbb 加作者 plugin；本次检索没有找到该 plugin 的公开仓库或正式发布，因此不能把它当作当前主线 SGLang 已支持的通用功能。论文本身也指出 encoder loop 增加 prefill 计算：GB200 的 8 轮 prefill 约为未循环 CED 的 5.12×；decode 每步延迟约 3.95×。高并发吞吐收益主要来自 KV 容量释放，而不是计算量下降。


### 3.3 不同产品之间的共同点与分歧

| 设计轴 | Inkling 2 Mini | SenseNova Loop-9B | GLM-5.4 | 研究路线中的代表 |
|---|---|---|---|---|
| 循环范围 | 中间 12 层 | 中间 24 层 | 中间 28 层 | Ouro 可循环完整堆栈；Huginn 使用前缀/核心/后缀 |
| 循环次数 | 默认 3 | 默认 2；作者报告 1–4 的深度实验 | 2 | Ouro 有学习退出；LOTUS 固定 R；CDB 处理 token 级不同 R |
| 残差 / 状态 | Attention Residuals 相关设计；模型卡未公开全部内部细节 | 两条 mHC 流，Sinkhorn 约束流间映射 | 每 token 门控，第一轮较小更新、第二轮更强更新 | ARLoop 读深度历史；Loopback 分离 input 与 update；RLT 用剩余时间插值 |
| 注意力 | Hybrid local/global | 每四层 3 linear + 1 full | 复用第一轮稀疏索引，第二轮增加局部窗口 | 取决于具体论文与模型，不是 Loop 的固定属性 |
| KV 策略 | 模型卡未完整披露跨轮 KV 共享细节 | 公开部署估算包含量化 KV；不应推断 cache 与普通 32 层模型相同 | 第一轮 sparse KV 与 index 复用，另加局部窗口 | Ouro last-loop-only；Loop-Count first-pass static KV；CDB last-exited/shared cache |
| 训练目标 | 模型级预训练与后训练 | 模型级预训练，mHC 与循环联合训练 | 从预训练 GLM-5 继续训练 | LOTUS 加并行 CoT 监督；Loop-Count 显式研究循环次数采样 |

这些设计并非互相排斥。例如循环核心内部可以是 MoE，也可以使用 mHC 或 Attention Residuals；循环数可以固定，也可以动态；KV Cache 可以按轮保存，也可以在训练和数值验证后共享。不能从一个模型的设计推断另一模型也使用同样机制。

**Looped CED 与 CDB 不同**：Looped CED 在训练中随机采样每条序列的循环深度，但 production inference 使用固定 8 轮；这不是 token 级动态早停。CDB 解决的是不同 token 以不同轮数退出后如何重新合批和回收 KV slot。两者可以在系统层面研究组合，但论文没有证明它们已经组成同一实现。

## 4. 为什么残差和反馈控制会影响循环稳定性？

### 4.1 朴素直接反馈

最简单的循环是：

\[
x_{r+1}=F_\theta(x_r)
\]

如果 \(F_\theta\) 的输出范数或扰动敏感性在重复应用时不断增长，状态可能放大、震荡或偏离训练时的深度范围。训练时只使用某个固定 R，部署时临时把 R 改大，不等于模型自然具备可靠的更深计算能力。

### 4.2 门控更新

一种常见形式是：

\[
x_{r+1}=x_r+\alpha_r\Delta_r,\qquad
\Delta_r=F_\theta(x_r)-x_r
\]

其中 \(\alpha_r=\sigma(\theta_r)\) 或者由输入决定。门控可以降低后续循环更新的强度，但也可能让模型把主要工作压到第一轮，后续循环只做小修正。Loop-Count Schedules 的价值在于它不仅报告最终分数，还记录 gate 值和逐轮轨迹。

### 4.3 Loopback：保存更新，而不是反复保存完整状态

普通残差把每次更新直接加到一个状态：

\[
h_s=h_0+\sum_{i=0}^{s}\delta_i
\]

Loopback 试图把“原始输入系数”“更新总权重”和“各次更新之间如何分配”分开：

\[
h=h_0+B_s\sum_i\pi_{s,i}\delta_i,\qquad \sum_i\pi_{s,i}=1
\]

其中 \(B_s\) 由几何衰减设置总更新量，\(\pi\) 由内容注意力重新分配。它的设计对象是深度方向的残差记忆，不是 token 轴的 KV Cache，也不是 SSM 状态压缩。

### 4.4 ARLoop：让每个子层选择读哪段深度历史

ARLoop 将历史更新按深度组织成可读取的来源。Full-history 版本可以访问全部历史；sliding-window 版本保留初始 embedding 和最近的若干块。论文观察到在某些更深循环设置中，远处历史贡献较少，窗口版本在质量上可匹配或超过 full-history。

这不意味着历史越短总是越好。其结论与模型规模、循环次数、残差相似度和训练配方有关；在 140M、R=2 的某个对照中，窗口版本的验证 PPL 还略差于 full-history。

### 4.5 Rectified：把“预测终点”和“状态前进”分开

RLT 不让每轮输出直接覆盖当前状态，而是把预测看作一个 endpoint，再按剩余步数分配更新幅度。它的优势是理论上能控制状态范数和扰动放大；代价是必须训练、验证并监控这种时间步条件化的反馈规则，不能把它当成不改变模型的任意推理参数。

**工程结论**：循环次数、残差更新强度和退出阈值是模型行为的一部分。若它们可被请求参数任意修改，就应被视为受控的模型版本或策略变更，而不是普通的推理配置开关。

## 5. KV Cache：共享权重不等于共享缓存

这是最容易导致错误容量估算的地方。

### 5.1 为什么每轮可能需要不同 KV？

自回归注意力的 K/V 来自某层对当前隐藏状态的投影。循环块在不同 pass 上看到不同隐藏状态，因此同一组权重在第 1 轮和第 2 轮生成的 K/V 通常也不同。

如果每轮都保留自己的 K/V，循环核心的 KV 容量可能接近按执行轮数增长；如果模型训练时明确允许缓存共享，或者作者设计了稀疏 / 局部窗口策略，才能减少保留的状态。**参数共享不自动推出 KV 可共享。**

常见策略：

| 策略 | 做法 | 主要收益 | 主要风险 |
|---|---|---|---|
| 每轮独立缓存 | 每个循环 pass 都保留自己的 K/V | 保留每轮真实注意力语义 | KV 占用随循环层执行次数增加 |
| 第一轮缓存向后复用 | 后续轮只重算 Q，继续使用首轮 K/V | 减少重复 K/V 投影与缓存 | 后续轮的 K/V 不再对应当前隐藏状态；需训练和质量验证 |
| 只保留最后一轮缓存 | 用最后一次循环产生的 K/V 服务后续 token | Ouro 报告约四分之一缓存占用 | 早期循环产生的信息是否仍能被正确注意，依赖模型训练方式 |
| 稀疏全局 + 局部窗口 | 保留少量全局位置，再增加当前轮局部窗口 | 在长上下文中限制新增缓存 | 稀疏选择、窗口长度与召回质量形成新的耦合 |
| Last-exited / shared cache | 动态退出时把跳过深度映射到最近一次有效 KV，并释放槽位 | 适配不同 token 的退出深度 | 跳过层的注意力状态被近似；必须验证退出策略与 cache 语义 |

GLM-5.4 公告提出的设计是：第二轮复用第一轮选出的稀疏 KV / attention indices，再增加局部窗口；这是它的特定架构设计，不代表所有 Loop 模型都可以复用缓存。

### 5.2 容量公式

普通 decoder 的 KV Cache 估算为：

\[
M_{\mathrm{KV}}\approx
2BT\sum_{l\in\mathcal{L}_{\mathrm{cache}}}
n_{\mathrm{kv},l}d_{\mathrm{head},l}b
\]

其中：

- \(B\)：并发序列数；
- \(T\)：每条序列的上下文 token 数；
- \(n_{\mathrm{kv},l}\)：第 l 层 KV heads；
- \(d_{\mathrm{head},l}\)：每个 KV head 的维度；
- \(b\)：每个元素字节数；
- 系数 2 对应 Key 与 Value。

对于循环模型，集合 \(\mathcal{L}_{\mathrm{cache}}\) 必须按真实缓存策略定义：若每轮都有独立 KV，就要把每轮执行的注意力层计入；若共享或压缩，就按实际保留的状态计入。不能直接拿“不同层数”替代“缓存层数”。

SenseNova 官方估算 256K 上下文、8-bit KV 约 15 GiB，4-bit KV 约 12 GiB；这些是其模型和配置的厂商部署估算，不是所有循环模型的通用常数。

### 5.3 CED 的两层共享：跨层与跨轮

CED 与 Looped CED 解决的是两个不同乘数：

1. **跨层共享**：不让每个 decoder layer 都保存一份完整 global KV，而由稀疏 encoder source 生成，decoder 层共享投影。它改变的是“哪些层需要一份全上下文缓存”。
2. **跨轮共享**：循环核心训练到固定点后，历史 token 只保留最后一轮 KV，后续 token 的各个循环轮次读取同一份终态缓存。它改变的是“同一循环层在不同轮次要不要保留多份缓存”。

因此 global KV 的主要容量项可以概念化为：

\[
M_{global}\approx 2 B T_{context} N_{source} R_{retained} n_{kv} d_{head} b
\]

其中 \(B\) 是并发序列数，\(N_{source}\) 是 global-KV source 数量，\(R_{retained}\) 是实际保留的轮次副本数，\(n_{kv}\) 与 \(d_{head}\) 是 KV heads 与 head dimension，\(b\) 是每元素字节数。CED 降低 \(N_{source}\)，last-round sharing 把 \(R_{retained}\) 从 \(R\) 降到 1。**这不意味着整个 KV Cache 为零**：各层的局部 SWA ring、未循环层缓存、block table 和 runtime metadata 仍然存在。

| 作者配置 | Per-layer + per-round | CED + per-round | Looped CED + last-round |
|---|---:|---:|---:|
| 552B DeepSeek-V4.1-Flash，8 轮，global KV/token | 60.0 KB | 8.5 KB | 1.6 KB |
| 150M CED，8 轮，global KV/token | 论文对照为 36 KB per-round | — | 8 KB last-round |

表中是作者报告的 **global KV**，不是模型总显存，也不是权重、激活、SWA、workspace 的合计。生产数据还显示 3.6× 的 8K/1K 吞吐比来自 per-layer/per-round baseline；与 CED per-round 相比，Looped CED 只有约 1.3×，因为跨层共享已经先释放了大部分缓存容量。不要把 36.8× KV footprint 误读成 36.8× tokens/s。

### 5.4 何时可以共享：固定点是前提，不是部署开关

若循环状态满足 \(h_{r+1}=F_\theta(h_r,e)\)，且在目标输入范围内收敛到 \(h^*\)，那么同一历史 token 在后续轮次生成的 KV 才可能足够接近终态 KV。对线性投影 \(K=W_K h\) 的简化情形，有 \(\|K_r-K^*\|\leq\|W_K\|\,\|h_r-h^*\|\)；真实模型还包含归一化、RoPE、稀疏索引和量化误差，必须直接测实际缓存与 attention 输出差异。

生产门禁至少应检查：逐轮 \(\rho_r\)、global KV source 的相对变化、last-round vs per-round 的 teacher-forced logits/BPB、长文位置分桶、Prefix Cache hit、P95/P99 TTFT、不同 batch 下的 KV block 生命周期。没有这些证据时，退回 per-round KV 或关闭跨轮共享。

## 6. 动态循环为什么会卡在 Serving，而不只是模型结构？

固定 R 时，一个 batch 中的 token 通常执行相同轮数，传统连续批处理较容易适配。动态 R 则可能让同一 batch 中的 token 在不同循环深度退出：

- 已退出的 token 需要运行 coda；
- 仍在循环的 token 需要再次运行共享核心；
- 新进入的 token 需要运行 prefill / prelude；
- 不同 token 的 KV Cache 深度也不一样。

如果只在 GPU Kernel 中加一个 if/else，未必能把不同深度的 token 高效合批。未退出 token 可能等待已退出 token，或者 GPU batch slot 空置。

**Continuous Depth Batching（CDB）** 正是研究这个系统问题。它在循环步骤之间重建批次，调度 prefill、prelude、core、coda，提前预测退出并异步准备下一批，还管理 last-exited / shared KV。作者在 Ouro 1.4B 和 Huginn 3.5B 上报告：Ouro 在部分设置下可达到约 1.5× 吞吐，接近其估算可用上限；在 77.4% GSM8K 与 78.5% full-depth 对照附近，报告 1.28× 吞吐。论文页面所谓“达到最大可用 speedup 的 99%”指的是接近模型与退出行为给定后的理论上限，不是吞吐提高 99%。

来源：[CDB 项目页](https://kschwethelm.github.io/continuous-depth-batching/) · [arXiv:2608.09444](https://arxiv.org/abs/2608.09444) · [Loop-SGLang](https://github.com/kschwethelm/loop-sglang)。

**不要把训练深度随机化等同于推理动态退出**：Looped CED 的 Poisson 采样发生在训练阶段，作者的 production inference 仍固定为 8 轮；它主要避免每轮保存 KV。CDB 才处理 token 级不同 R 的退出与重新合批。若把 CDB 用在 Looped CED 上，必须重新验证 last-exited KV 与固定点缓存的兼容性，论文没有报告这项组合实验。

## 7. 公平比较：不能只比较参数量或单次延迟

至少应分别报告下面六组条件：

| 比较维度 | 必须固定或披露的条件 | 常见错误 |
|---|---|---|
| 参数量 | unique parameters、embedding / LM head 是否计入、MoE expert 总量 | 把循环次数乘入或漏掉 active parameters |
| 训练 FLOPs | tokens、每轮执行次数、注意力长度、训练步数、checkpointing | 用相同 token 数就宣称训练算力相同 |
| 推理 FLOPs | prefill/decode 分开、R、active experts、KV policy | 只看权重参数，不计重复核心计算 |
| 延迟与吞吐 | 同 GPU、batch、并发、上下文、量化、Kernel、输出长度 | 把不同硬件或不同输出长度的 tok/s 放在一张表 |
| 内存与带宽 | 权重常驻、KV cache、激活、workspace、CPU offload、PCIe 流量 | 只报告权重文件大小 |
| 质量与安全 | 同任务版本、prompt、工具环境、解码、隐藏测试、失败率 | 用厂商不同 Harness 的最好分数做排名 |

稠密模型训练 FLOPs 常用 \(6ND\) 作为粗略估算，其中 N 是 token 数、D 是模型参数规模；循环与 MoE 应把每 token 实际执行的计算量纳入，而不是直接使用 checkpoint 文件大小。Decode 还要单独计算注意力读取历史 KV 的成本。

**建议报告 Pareto Frontier**：横轴可分别用单请求 latency、吞吐、显存或成本，纵轴用固定评测集的质量。循环模型若只降低 unique weights，却使 decode latency、KV memory 和能耗显著上升，就不一定适合生产。

## 8. 与已有系统研究的关系：不是把所有优化串成一条流水线

### Paged Experts：管理专家权重驻留

[Paged Experts]({{ '/notes/2026/11/2026-11-07-paged-experts/' | relative_url }}) 解决的是 MoE Router 选择专家后，哪些专家权重应驻留 GPU、哪些从 Host RAM 分页搬运。Looped Transformer 解决的是同一组层重复执行；如果循环核心本身是 MoE，Paged Experts 可能需要在每一轮面对专家访问，但它不负责决定循环次数或残差状态。两者共享 GPU 内存层次与 PCIe 带宽问题，职责不同。

### ReplaySSM：用重放减少 SSM 状态写回

[ReplaySSM]({{ '/notes/2026/10/2026-10-31-onprem-replayssm/' | relative_url }}) 通过缓存近期输入并在需要时重放，减少 SSM 大状态频繁写回 HBM 的成本。Looped Transformer 主要重复读取同一组 Transformer 权重，并面对每轮隐藏状态和 KV 的语义；ReplaySSM 的状态对象与注意力 KV 不同。两者共同体现“用计算换内存带宽”，但不能把 SSM 的 replay window 直接套到 Transformer KV Cache。

### KVGuard：管理请求级 KV 内存权限

[KVGuard]({{ '/notes/2026/11/2026-11-13-kv-cache-safety/' | relative_url }}) 关注 PagedAttention 物理 KV block 的请求归属、初始化和生命周期。Looped Transformer 可能增加每个请求的 KV 槽位、深度元数据和提前退出后的槽位回收。KVGuard 不负责 Loop 架构的语义正确性，但请求级 ownership 仍是循环模型缓存池不能绕过的安全前提。

## 9. On-prem 与 Controlled Hybrid：同一模型，两种治理边界

### 9.1 On-prem / Self-hosted

适合模型权重、提示词、检索文档、KV Cache 和执行日志都必须留在受控网络的场景。

- **模型**：优先选有可核实权重、许可证、Tokenizer、模型代码和离线依赖包的检查点。SenseNova-Loop-9B 和 Inkling 2 Mini 都公开权重，但需先确认许可证与 Acceptable Use Policy。
- **Serving**：先验证 Transformers 参考实现，再验证目标 vLLM / SGLang / LightLLM 版本。对专门 PR 建立 commit pin、镜像摘要、依赖 SBOM 和回滚路径。
- **数据边界**：提示词、RAG 片段、图片、KV Cache、Trace 和评测数据都应留在内网。不要把厂商 playground 或第三方 API 当成 On-prem 验证。
- **GPU**：单卡 96GB 可以优先评估 9B 量化模型和 20GB 级 checkpoint；真正的瓶颈可能是 KV、并发和 Kernel，而不是权重文件本身。
- **Looped CED 特例**：论文的 552B DeepSeek-V4.1-Flash backbone 不是 96GB 单卡目标；仅按 4-bit 粗算 552B 参数就约 276GB 原始权重字节，尚未计入量化 scales、其他 checkpoint 模块、workspace 和 KV。96GB 可以复现小型 90M–340M 机制实验，但不能复现论文 552B Serving 结果。DeepSeek 模型卡标注 MIT 权重许可；这不等于作者的 SGLang plugin 已公开或已被主线支持。
- **监控**：记录 R、每轮耗时、每轮退出比例、gate 分布、KV slot 数、Cache hit、HBM 使用、PCIe 传输、OOM 和输出质量；日志应只保留符合数据政策的统计和脱敏 trace。
- **安全**：循环深度、退出阈值和模型代码属于可影响行为的控制面；必须有版本化配置、上限、审计和灰度，而不是允许请求随意覆盖。

### 9.2 Controlled Hybrid

Controlled Hybrid 不等于把敏感请求发给任意闭源 API。更可控的形态是：

1. 权重部署在经批准的云 GPU / 私有 VPC / 专用租户中，模型文件和运行镜像仍由组织管理；
2. 业务数据先按分类做最小化、脱敏或本地检索，只有获准的数据通过 Private Link / VPN / 专用网络进入受控 Serving；
3. 网络出口 allowlist、身份、密钥、日志保留、租户隔离和模型版本由组织治理；
4. 评测、缓存和 Trace 按数据分类决定留在本地还是受控租户，不把模型 API Key 或原始工作数据写进公开项目。

对 GLM-5.4 而言，截至研究日公开权重和标准 API 仍不可用，因此它不是本篇建议的可自托管目标。若未来只提供外部托管 API，是否可用必须由组织政策单独批准；它不能被描述为已经完成的 Hybrid 部署。

Looped CED 的 4×GB200 与 8×H200 结果可以作为受控多 GPU Serving 的容量研究参考，但不是用户可直接复用的部署包：论文使用特定 SGLang commit 与作者 plugin，且大模型只测成本。若在组织控制的私有租户复现，应先验证插件来源、模型权重版本、GPU 拓扑、TP/EP、数据出入口和 KV 正确性；不得把 552B 论文结果当作外部闭源 API 的性能保证。

### 9.3 许可证与供应链

- Apache 2.0 / MIT 允许范围不同；还要核对模型 Acceptable Use Policy、数据许可、Tokenizer、模型代码和依赖。
- 使用 trust_remote_code 时，固定仓库 revision，审阅 Python 源码，检查网络访问、文件访问、动态加载和第三方依赖。
- 专门的 vLLM / SGLang PR 分支要锁定 commit，并验证 CUDA、PyTorch、FlashAttention / Triton 和 GPU 架构兼容性。
- 不要为了加载新模型长期固定到无安全补丁的旧推理引擎。Ouro 的 vLLM 原生支持已从较新版本移除，就是一个真实的维护风险。

## 10. 单卡 96GB 与多卡 H200：现实部署门槛

### 单卡 96GB

优先从 SenseNova-Loop-9B 或 Inkling 2 Mini 做推理实验：

- SenseNova 官方给出 4-bit 权重约 4.9GB，256K、8-bit KV 的估算约 15GiB；这不包括所有进程、CUDA workspace、碎片和高并发余量。单卡 96GB 有足够空间做单实例基线，但必须限制 max context、并发和 KV block 预算，再逐步增加。
- Inkling 2 Mini 的官方 checkpoint 约 20GB，32GB VRAM 是推荐起点；但它混合 NVFP4/MXFP8，Ada、Hopper、Blackwell 的原生 Kernel 支持并不相同。不能仅凭 96GB 容量推断原始 checkpoint 可直接运行；需验证目标 GPU 的数据类型、转换路径和推理引擎支持。
- 不要一开始追求 1M context。先做 8K、32K、64K、128K 的 Prefill/Decode、KV、并发阶梯测试，再决定是否值得向 256K 或更高扩展。

### 多卡 H200

多卡 H200 的主要用途是：

- 训练或继续预训练 0.6B–数十 B 的开放模型，验证循环次数、残差设计和 cache 策略；
- 用张量并行/流水并行提高大模型吞吐或上下文容量；
- 在相同 GPU 数量、功率和并发下比较标准深度、循环深度与动态批处理。

Looped CED 论文给出了 8×H200（TP8/EP8）Serving 附录：last-round KV 在 524K context 可容纳 44 个请求、1M context 可容纳 23 个请求；per-round KV 对照分别为 5 个和 2 个。524K 的 decode 为 195 tokens/s/node（batch 32），per-round 对照为 55.7 tokens/s/node（batch 4）。但这些长上下文测试使用预分配而未计算的 KV，测的是 decode 容量，不是完整 prefill/端到端质量。

**资源可行性**：DeepSeek 模型卡称 552B backbone，Hugging Face safetensors 元数据另列 763B total parameters；两种口径不可混用。即使只按 552B backbone 的 4-bit 原始下界估算也约 276GB，单卡 96GB 不可能完整驻留。H200 多卡方案必须按实际权重格式、Engram/其他模块、TP/EP、KV pool 和引擎 plugin 重算。

论文的小模型训练使用 90M–340M 稠密模型，不含 MoE/GQA/MLA，训练 context 2048；这些机制可以在 96GB 单卡做小型实验，但复现 3.4B–13.6B tokens 训练曲线仍需时间和算力。GLM-5.4 约 750B 的厂商模型没有公开权重时，8×H200 也不能让它变成可自托管模型。硬件容量不能替代权重许可和可执行代码。

## 11. 30–60 分钟本地实验：相同执行深度，不同权重数量

下面的实验不下载模型、不调用闭源 API、不读取真实业务数据。它用一个小型 PyTorch decoder block 比较：

- 标准结构：14 个不同 Block，各执行一次；
- 循环结构：2 个 prefix + 2 个共享 Block 重复 5 次 + 2 个 coda，共执行 14 次；
- 两者执行层数相同，但循环结构只保存 6 个不同 Block。

实验只回答参数存储和系统成本，不评估模型质量，也不复现任何论文分数。完整矩阵包含三个 seed、三个 batch/sequence 组合、前向与训练步测量；实际耗时取决于 GPU / CPU，可把 repeats 调小以先验证脚本。

~~~python
import json
import statistics
import time
import torch
import torch.nn as nn


class Block(nn.Module):
    def __init__(self, width=128, heads=4, expansion=4):
        super().__init__()
        self.n1 = nn.LayerNorm(width)
        self.attn = nn.MultiheadAttention(
            width, heads, batch_first=True, dropout=0.0
        )
        self.n2 = nn.LayerNorm(width)
        self.ff = nn.Sequential(
            nn.Linear(width, expansion * width),
            nn.GELU(),
            nn.Linear(expansion * width, width),
        )

    def forward(self, x, mask):
        q = self.n1(x)
        a, _ = self.attn(q, q, q, attn_mask=mask, need_weights=False)
        x = x + a
        return x + self.ff(self.n2(x))


class Standard(nn.Module):
    def __init__(self, width=128, depth=14):
        super().__init__()
        self.blocks = nn.ModuleList([Block(width) for _ in range(depth)])

    def forward(self, x, mask):
        for block in self.blocks:
            x = block(x, mask)
        return x


class Looped(nn.Module):
    def __init__(self, width=128, prefix=2, core=2, loops=5, coda=2):
        super().__init__()
        self.prefix = nn.ModuleList([Block(width) for _ in range(prefix)])
        self.core = nn.ModuleList([Block(width) for _ in range(core)])
        self.loops = loops
        self.coda = nn.ModuleList([Block(width) for _ in range(coda)])

    def forward(self, x, mask):
        for block in self.prefix:
            x = block(x, mask)
        for _ in range(self.loops):
            for block in self.core:
                x = block(x, mask)
        for block in self.coda:
            x = block(x, mask)
        return x


def sync(device):
    if device.type == "cuda":
        torch.cuda.synchronize()


def count_parameters(model):
    return sum(p.numel() for p in model.parameters() if p.requires_grad)


def measure_forward(model, x, mask, device, warmup=8, repeats=40):
    model.eval()
    with torch.inference_mode():
        for _ in range(warmup):
            model(x, mask)
        sync(device)
        times = []
        for _ in range(repeats):
            start = time.perf_counter()
            model(x, mask)
            sync(device)
            times.append((time.perf_counter() - start) * 1000)
    ordered = sorted(times)
    return {
        "forward_p50_ms": round(statistics.median(ordered), 2),
        "forward_p95_ms": round(ordered[min(len(ordered) - 1, int(0.95 * len(ordered)))], 2),
    }


def run_case(model, x, mask, device, warmup=8, repeats=40):
    forward = measure_forward(model, x, mask, device, warmup, repeats)
    model.train()
    optimizer = torch.optim.AdamW(model.parameters(), lr=1e-4)

    for _ in range(warmup):
        optimizer.zero_grad(set_to_none=True)
        loss = model(x, mask).float().square().mean()
        loss.backward()
        optimizer.step()

    sync(device)
    if device.type == "cuda":
        torch.cuda.reset_peak_memory_stats(device)

    times = []
    for _ in range(repeats):
        start = time.perf_counter()
        optimizer.zero_grad(set_to_none=True)
        loss = model(x, mask).float().square().mean()
        loss.backward()
        optimizer.step()
        sync(device)
        times.append((time.perf_counter() - start) * 1000)

    peak_gib = None
    if device.type == "cuda":
        peak_gib = torch.cuda.max_memory_allocated(device) / (1024 ** 3)

    ordered = sorted(times)
    p50 = statistics.median(ordered)
    p95 = ordered[min(len(ordered) - 1, int(0.95 * len(ordered)))]
    tokens = x.shape[0] * x.shape[1]

    return {
        **forward,
        "unique_parameters": count_parameters(model),
        "train_step_p50_ms": round(p50, 2),
        "train_step_p95_ms": round(p95, 2),
        "train_tokens_per_second": round(tokens * 1000 / p50, 1),
        "peak_cuda_gib": None if peak_gib is None else round(peak_gib, 3),
    }


def main():
    device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
    if device.type == "cuda":
        torch.backends.cuda.matmul.allow_tf32 = True

    results = []
    for seed in (7, 17, 27):
        torch.manual_seed(seed)
        for batch, seq in [(1, 128), (2, 256), (2, 512)]:
            width = 128
            x = torch.randn(batch, seq, width, device=device)
            mask = torch.triu(
                torch.ones(seq, seq, dtype=torch.bool, device=device),
                diagonal=1,
            )

            standard = Standard(width=width, depth=14).to(device)
            looped = Looped(
                width=width, prefix=2, core=2, loops=5, coda=2
            ).to(device)

            for name, model in [("standard_14", standard), ("looped_2x5", looped)]:
                row = run_case(model, x, mask, device)
                row.update({
                    "seed": seed,
                    "model": name,
                    "batch": batch,
                    "sequence": seq,
                    "executed_blocks": 14,
                    "device": str(device),
                })
                results.append(row)

    print(json.dumps(results, indent=2))


if __name__ == "__main__":
    main()
~~~

建议把结果填入自己的实验表，并额外执行：

1. 用三种 seed 重复，报告中位数和波动范围；
2. 把循环数从 2、3、5 改变，分别测量固定执行深度与增加执行深度两种对照；
3. 对循环模型启用 activation checkpointing，再比较训练显存与重算时间；
4. 若有真实开放权重，再分别测量每轮独立 KV、静态 KV 和 last-loop KV；每种策略都要重新验证任务质量。

**解释限制**：此脚本使用随机隐藏状态和 PyTorch MultiheadAttention，不包含 RoPE、MoE、FlashAttention、真实 tokenizer、KV Cache 或语言建模训练。它只能验证“参数共享不等于少执行层”的系统成本，不能证明循环模型在语言任务上更好。

### 11.2 固定点与 last-round KV 的本地诊断

这个补充实验只验证“为什么需要收敛，才能把多轮缓存折叠为终态缓存”，不训练语言模型，也不复现论文的 Poisson-depth 训练。使用 NumPy 生成一个收敛系统和一个周期系统，比较相邻轮变化与终态状态误差：

~~~python
import numpy as np

def contractive(x, e, rounds=32):
    states = [x.astype(float)]
    for _ in range(rounds):
        states.append(0.65 * states[-1] + 0.35 * e)
    return np.stack(states)

def oscillatory(x, rounds=32):
    A = np.array([[0.0, -1.0], [1.0, 0.0]])
    states = [x.astype(float)]
    for _ in range(rounds):
        states.append(A @ states[-1])
    return np.stack(states)

def report(name, states):
    denom = np.maximum(np.linalg.norm(states[:-1], axis=1), 1e-9)
    rho = np.linalg.norm(np.diff(states, axis=0), axis=1) / denom
    terminal_error = np.linalg.norm(states[1:-1] - states[-1], axis=1)
    print(name, "rho@8=", round(float(rho[7]), 6),
          "rho@32=", round(float(rho[-1]), 6),
          "mean intermediate-to-last error=", round(float(terminal_error.mean()), 6))

x = np.array([1.0, -0.5])
e = np.array([0.2, 0.8])
report("contractive", contractive(x, e))
report("oscillatory", oscillatory(x))
~~~

预期是 contractive 系统的 \(\rho_r\) 与中间状态到终态的误差逐步下降；旋转系统不会稳定到一个固定点，拿最后一轮状态替代早期轮次会产生明显误差。若将状态通过一个随机矩阵投影成 K/V，还可测量 \(\|K_r-K_R\|\) 与 attention 输出差异。

**不能从此实验推出**：随机深度训练一定能让任意 Transformer 收敛，也不能证明缓存共享对语言任务无损。它只验证固定点是 last-round KV sharing 的必要工程证据之一；真正验证必须用目标模型逐 token teacher forcing、长上下文、不同 batch 与量化路径比较 logits/BPB。


## 12. 深入复现路径

| 路线 | 复现目标 | 资源门槛与注意事项 |
|---|---|---|
| SenseNova-Loop-9B 推理 | 先运行官方 Transformers 单卡示例，再测试官方 AWQ、SGLang PR #47281、vLLM PR #64832 | 96GB 单卡适合先做基线；PR 分支要固定 commit；分别测试 BF16、AWQ、8/4-bit KV；记录 8K–256K 峰值显存和 P99 |
| Inkling 2 Mini | 先跑官方模型卡指定的 vLLM / SGLang 路径，再对比 GGUF 与 NVFP4/MXFP8 | 先确认 GPU Kernel 与 checkpoint dtype 兼容；本地量化不能直接继承厂商 benchmark；对长上下文单独测 KV |
| Ouro | 固定 vLLM v0.26.0 做研究复现，或使用作者提供的 Loop-SGLang / 其他实现 | vLLM 原生支持在 v0.27.0+ 被移除；必须评估旧版本安全和依赖风险，不建议未经补丁直接生产 |
| ARLoop | 从 140M FineWeb-Edu 配置开始，比较 PreNormLoop、full-history 与 sliding-window | 官方仓库提供 4 GPU 的 140M 和 8 GPU 的 0.6B / 1.2B 训练脚本；复现 500B tokens 不属于单卡实验 |
| Loopback | 按 191M / 374M 的 20 tokens-per-parameter 设置，比较 Plain Loop 与 Loopback | 官方项目页披露 8 ranks、不同规模的 batch / steps；1.4B / 3B 每个实验臂单次运行，需自行增加 seeds |
| LOTUS | 使用公开 Llama-3.2-3B checkpoint 与 GSM8K-Aug，比较 answer-only、step supervision 和 auxiliary decoder | 研究重点是数学任务的 latent CoT 训练目标；不要将其延迟结果外推到通用 Agent |
| CDB | 用 Ouro 1.4B 和 Huginn 3.5B 比较连续深度批处理、无 refill 与固定深度 | 需要改造的 Loop-SGLang Serving；对照相同退出行为、KV 近似误差、batch 和 prefill 占比 |
| Looped CED | 复现 90M–340M CED encoder loop、Poisson recurrence depth、fixed-point 诊断和 last-round KV 对照 | 论文未提供可定位的公开训练仓库；生产 Serving 使用 SGLang da64c5cbb 与作者 plugin。96GB 可做小模型/机制原型，但不能复现 552B 4×GB200 / 8×H200 Serving；需要自行实现并报告与论文的差异 |

## 13. 失败模式与治理边界

1. **循环增加了计算但没有增加有效能力**：如果模型未在训练中适应重复深度，推理时简单多跑几轮可能导致状态漂移或重复检查。
2. **KV Cache 估算错误**：权重只存一份，缓存却可能按 pass 增长；长上下文下 KV 可能比权重更先成为瓶颈。
3. **动态退出导致 batch 碎片**：不同 token 的 R 不一致，若没有深度感知调度，理论节省的 FLOPs 可能变成 GPU 空转。
4. **量化与 Kernel 不匹配**：NVFP4、MXFP8、AWQ 和 GGUF 的支持范围不同；能加载 checkpoint 不代表 Kernel、KV cache 和多模态路径都正确。
5. **隐藏推理难以审计**：循环计算可以在可见 CoT 之外进行。Inkling 模型卡明确研究了 monitorability，并指出模型可见 CoT 对内部计算的可控性有限；这是该模型的观察，不是所有 Loop 模型的统一结论。
6. **把固定点假设外推到未训练模型**：Looped CED 的 552B Serving 运行使用未经过循环训练的原始权重，作者明确将 last-round KV 的有效性作为从小模型迁移的假设。若目标模型没有固定点证据，必须保留 per-round cache 或关闭共享，不能仅凭吞吐数据启用。
7. **无限循环和 Agent 成本失控**：模型可能长时间重复检查。设置最大循环深度、输出 token 上限、工具调用上限、超时、预算和人工确认；退出条件必须可观测、可审计。
8. **缓存安全不因循环而消失**：每轮新增 KV slot、提前退出释放和共享映射都必须保持 request ownership，不能跨请求复用未授权的物理块。
9. **研究结果不可直接当生产 SLA**：小模型、单卡、固定 batch 或作者内部 benchmark 只能说明特定实验条件，不能替代真实负载、长上下文和失败注入。

## 14. 求职系统设计问题

面试 AI Engineering / ML Systems / Research Engineering 岗位时，建议能回答：

1. 一个 24 层模型把中间 12 层循环三次，参数量、执行层数、active parameters 和 FLOPs 分别怎样计算？
2. 如果权重只保存一份，为什么显存、HBM 带宽和 decode latency 仍可能上升？
3. 每轮生成不同 K/V 时，什么条件下可以共享 KV？怎样验证误差不会影响长上下文质量？
4. 固定 R 和 token 级动态 R 对 continuous batching 的影响是什么？如何重建批次并避免 GPU 空槽？
5. 如何公平比较标准 Transformer 和 Looped Transformer？怎样同时匹配参数、训练 FLOPs、推理 FLOPs 和端到端 latency？
6. Attention Residuals、mHC、Loopback、Rectified feedback 分别控制哪一部分？它们是否可以组合？
7. 在单卡 96GB 上部署 9B 循环模型，先测权重、KV、workspace 还是吞吐？为什么？
8. 如何让模型的循环深度、退出决策和 latent computation 在企业环境可审计？哪些统计能保留，哪些原始数据不应记录？
9. 当 vLLM 主线不支持某个循环模型、只在 PR 分支支持时，如何管理依赖、回归测试和生产回滚？
10. 如果模型在更深循环下准确率上升但 P99 latency、KV memory 和能耗恶化，应该用什么 Pareto 指标决定上线？

## 15. 三项结论与未来研究

**结论一：Loop 省的是不同权重，不是执行次数。** 只有把 unique parameters、active parameters、executed depth、FLOPs、KV 和带宽分开，才能正确判断它是否更便宜。

**结论二：循环模型的关键差异不止 R。** 残差记忆、门控、训练时循环次数采样、KV 共享和退出调度会决定重复计算是否稳定、是否值得、能否高效 Serving。Looped CED 给出一个具体例子：循环位置必须持续更新 global-KV source，随机深度训练要提供固定点证据，last-round KV 才有可检验的适用条件。

**结论三：部署成熟度取决于引擎与治理，不取决于模型名字。** 开放权重、明确许可证、可维护的 Serving 实现、真实长上下文测试和请求级 KV 安全，缺一不可。

**后续值得研究的问题**

- 是否能建立公开统一的 looped-model benchmark，同时报告同参数、同训练 FLOPs、同推理 FLOPs、KV、延迟、吞吐和质量？
- 能否在训练时联合学习 loop count、残差反馈和 KV sharing，使退出策略对任务难度有意义，而不是只对训练分布有效？
- 深度方向的残差记忆是否可压缩成固定大小状态，同时保持足够质量并降低 HBM 流量？
- 如何把 latent computation 的监控与可见 CoT、外部 verifier、工具执行 Trace 结合，避免把“看不到推理”误判成“推理安全”？
- vLLM、SGLang 和其他 Serving 引擎是否应提供通用的 recurrent-depth scheduler、KV layout API 与逐轮 profile 接口？

## 16. 一手资料与代码

### 模型与厂商资料

- [Thinking Machines Lab：Inkling 2 Mini Model Card，2026-11-20](https://thinkingmachines.ai/model-card/inkling-2-mini/)
- [OpenSenseNova：SenseNova-Loop-9B 官方仓库，2026-11-17](https://github.com/OpenSenseNova/SenseNova-Loop)
- [Z.ai：GLM-5.4 Loop Transformer，2026-11-23](https://z.ai/blog/glm-5.4)
- [Ouro 官方项目页：论文、模型、训练与 Serving 说明](https://ouro-llm.github.io/)
- [DeepSeek-V4.1-Flash 模型卡（MIT 权重、CED 架构）](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash)
- [DeepSeek-V4.1-Flash 技术报告](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash/blob/main/DeepSeek_V41_Tech_Report.pdf)

### 论文与研究代码

- [Universal Transformers，arXiv:1807.03819](https://arxiv.org/abs/1807.03819)
- [Looping Deeper Without Growing the KV Cache / Looped CED，arXiv:2611.13378（2026-11-09）](https://arxiv.org/abs/2611.13378)
- [LOTUS，arXiv:2606.31779](https://arxiv.org/abs/2606.31779) · [Microsoft Research](https://www.microsoft.com/en-us/research/publication/bridging-the-gap-between-latent-and-explicit-reasoning-with-looped-transformers/) · [代码](https://github.com/yingfan-bot/lotus)
- [ARLoop，arXiv:2611.05234](https://arxiv.org/abs/2611.05234) · [代码](https://github.com/OSU-NLP-Group/ARLoop)
- [Loopback Transformer，arXiv:2611.07226](https://arxiv.org/abs/2611.07226) · [代码](https://github.com/yancyou/Loopback)
- [Rectified Looped Transformer，arXiv:2611.16265](https://arxiv.org/abs/2611.16265)
- [Loop-Count Schedules，arXiv:2611.29704](https://arxiv.org/abs/2611.29704) · [代码与权重](https://github.com/kvoyager/gatedloop-transformer)
- [Continuous Depth Batching，arXiv:2608.09444](https://arxiv.org/abs/2608.09444) · [项目页](https://kschwethelm.github.io/continuous-depth-batching/) · [代码](https://github.com/kschwethelm/loop-sglang)

### 推理引擎与版本核查

- [vLLM Releases](https://github.com/vllm-project/vllm/releases)
- [SGLang Releases](https://github.com/sgl-project/sglang/releases)
- [SenseNova vLLM PR #64832](https://github.com/vllm-project/vllm/pull/64832)
- [SenseNova SGLang PR #47281](https://github.com/sgl-project/sglang/pull/47281)

### 社区讨论（仅作采用与问题线索，不作性能证据）

- [Hacker News：Inkling 2 Mini，2026-11-20](https://news.ycombinator.com/item?id=50581260)：讨论涉及本地推理、KV cache、模型评测可比性和循环模型的硬件带宽。
- [Reddit：Inkling 2 Mini 用户反馈，2026-11-22](https://www.reddit.com/r/LocalLLaMA/comments/1y2qgee/am_i_missing_something_with_inkling_2_mini/)：评价存在分歧，属于个体 Harness 和硬件下的体验。
- [Hacker News：GLM-5.4，2026-11-23](https://news.ycombinator.com/item?id=50611759)：当前页面只显示一条可见评论，提出预训练模型转换为 Loop 的训练/质量问题；不能作为社区共识或性能验证。

**证据说明**：模型结构与发布日期以模型方/作者一手资料为准；论文结果是作者报告；代码存在不等于已在本站环境复现；社区帖子只用于识别实际部署疑问。本文的部署容量、治理和系统设计结论是基于公开结构的独立工程推导，必须在目标 GPU、引擎版本、量化和真实请求分布下重新测量。
