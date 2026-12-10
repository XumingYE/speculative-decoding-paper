# 投机解码主会 Oral 论文索引

检索范围为 2022–2026 年，截至 2026-12-10。关注直接研究语言模型起草、验证、采样校正及服务效率的论文，也收录将投机解码用于模型级联的工作。以下为经逐篇核实的写作样本。认定 oral 的依据是会议的 oral 条目或主会口头报告日程中的具体题名；正文用于核实方法、图表和写作做法。论文入选反映其报告类型，无法据此推断某种写法使论文获得 oral。

## ICML

| 年份、论文 | 可在原文中复查的做法 | 来源 |
|---|---|---|
| 2023 · Fast Inference from Transformers via Speculative Decoding | Fig. 1 每行展示一轮，在同一段生成文本上区分接受、拒绝与校正。Fig. 5 换到时间轴，比较两种草稿长度和自回归基线。Table 2 给出实测速比；附录 A.3 的 Table 4 将估计与实测并列。适合写从算法直觉走到壁钟时间的论证。 | [官方 Oral](https://icml.cc/virtual/2023/oral/25546) · [论文](https://proceedings.mlr.press/v202/leviathan23a/leviathan23a.pdf) |
| 2025 · Accelerating LLM Inference with Lossless Speculative Decoding Algorithms for Heterogeneous Vocabularies | Tables 1–2 在模型、任务、硬件设置内放入自回归基线，把绝对 TTFT、TPOT、吞吐和相对加速放在一起。Table 4 用 drafter 的特性解释何时选择哪种算法，可借鉴其条件化的结论写法。 | [官方 Oral](https://icml.cc/virtual/2025/oral/47176) · [论文](https://proceedings.mlr.press/v267/timor25a.html) |
| 2026 · ECHO: Elastic Speculative Decoding with Sparse Gating for High-Concurrency Scenarios | 首页 Fig. 1 左侧用折线拆解 LLaMA 延迟，右侧用成对柱展示 Qwen 上 EAGLE-3 与自回归吞吐随批大小的排名变化。两个模型的名称各放在对应面板上。Fig. 3 展开预算分配，Table 1 与 Fig. 5 分别呈现低负载和跨负载结果。 | [官方 Oral](https://icml.cc/virtual/2026/oral/71057) · [论文集与全文入口](https://proceedings.mlr.press/v306/hu26ar.html) |

## ICLR

| 年份、论文 | 可在原文中复查的做法 | 来源 |
|---|---|---|
| 2025 · Judge Decoding: Faster Speculative Sampling Requires Going Beyond Model Alignment | Fig. 1 让读者在同一提示下看到两种验证规则各自拒绝哪个 token；Fig. 2 扫描草稿长度，检验个例中观察到的现象。§5.3 报告域外质量变化，适合借鉴如何限定经验质量结论。 | [官方 Oral](https://iclr.cc/virtual/2025/oral/31778) · [论文](https://proceedings.iclr.cc/paper_files/paper/2025/file/656d6174fd5ffb01c843f269649ab5cb-Paper-Conference.pdf) |
| 2025 · Faster Cascades via Speculative Decoding | 引言将何时调用大模型与如何并行执行两项决定拆开。Fig. 1 用分布标记流程，Table 1 对齐目标分布与执行方式。Fig. 3 对六个任务用共同的拒绝率横轴和任务专属的质量指标；附录 Fig. 4 单独报告时延。 | [官方 Oral](https://iclr.cc/virtual/2025/oral/31741) · [论文](https://proceedings.iclr.cc/paper_files/paper/2025/file/6f43166f50f26e8d8f3edc5545b0749f-Paper-Conference.pdf) |
| 2026 · Global Resolution: Optimal Multi-Draft Speculative Sampling via Convex Minimization | §7.1、Fig. 1 比较草稿数和 top-k 对最优接受率的影响。Table 1 记录求解器每 token 耗时、成功率及资源限制，Table 2 固定平均求解时间预算后比较接受率。会议日程题名末词为 *Optimization*，同一投稿的定稿为 *Minimization*。 | [官方 Oral](https://iclr.cc/virtual/2026/oral/10008116) · [定稿](https://proceedings.iclr.cc/paper_files/paper/2026/file/83995c2acef585ae0f0d647154cfdd85-Paper-Conference.pdf) |
| 2026 · Overcoming Joint Intractability with Lossless Hierarchical Speculative Decoding | Fig. 1 用回溯路径标出最后接受的位置和下一次重采样的位置。Table 1 按数据集分行、按目标模型分列，同时列出每次目标模型运行的产出和每秒 token 数，正文分别解释这两类收益。 | [官方 Oral](https://iclr.cc/virtual/2026/oral/10010024) · [论文](https://proceedings.iclr.cc/paper_files/paper/2026/file/b06dbe97e29ba06bdfdb6949191d2591-Paper-Conference.pdf) |

## AAAI

| 年份、论文 | 可在原文中复查的做法 | 来源 |
|---|---|---|
| 2025 · Adaptive Draft-Verification for Efficient Large Language Model Decoding | 引言从固定草稿分布切入，提出缩小接受差距的问题。Fig. 1 对齐多个方法中的 token 角色，Fig. 2 再画自适应反馈；Fig. 3 按数据集分面，对照绝对吞吐量并注明速比。 | [主会 Oral 日程，第 8 页，ID 10921](https://aaai.org/wp-content/uploads/2025/02/AAAI-25-Main-Track-Oral-Talks-Schedule-2.22.pdf#page=8) · [论文](https://ojs.aaai.org/index.php/AAAI/article/download/34647/36802) |
| 2025 · Multi-Branch Self-Drafting for LLM Inference Acceleration | 摘要分别报告每次目标模型前向产生的 token 数与端到端吞吐。Fig. 2 对齐自回归解码与 Self-Draft 的流程，Table 1 为输入、分支、候选与验证结果建立符号对照，适合树较复杂的稿件。 | [主会 Oral 日程，第 12 页，ID 16813](https://aaai.org/wp-content/uploads/2025/02/AAAI-25-Main-Track-Oral-Talks-Schedule-2.22.pdf#page=12) · [论文](https://ojs.aaai.org/index.php/AAAI/article/download/34567/36722) |
| 2026 · Steering Pretrained Drafters During Speculative Decoding | Fig. 1 在三个方案中保留相同的模型角色，让新增的 steering 信号清晰可辨。Table 1 为每个任务配对给出 block efficiency 与相对预训练 drafter 的速度。§5 用本已对齐良好的 drafter 说明接受数增长后仍可能只有很小的速度收益。 | [主会 Oral 日程，第 19 页，ID 27795](https://aaai.org/wp-content/uploads/2026/01/Main-track-oral-talks.pdf#page=19) · [论文](https://ojs.aaai.org/index.php/AAAI/article/download/40255/44216) |
| 2026 · Scaling LLM Speculative Decoding: Non-Autoregressive Forecasting in Large-Batch Scenarios | Fig. 2 先展示预测模块，再用注意力方向说明上下文与草稿的依赖。Table 1 明示预算约束；Table 2 保留低于 1× 的消融结果；Table 3 按模型、批大小和预算报告绝对吞吐与相对值。 | [主会 Oral 日程，第 20 页，ID 23656](https://aaai.org/wp-content/uploads/2026/01/Main-track-oral-talks.pdf#page=20) · [论文](https://ojs.aaai.org/index.php/AAAI/article/download/40576/44537) |

## ACL 与 EMNLP

两会的官方 program 链接到包含报告形式的逐篇排期表。以下仅采用主会且行内标为 Oral、IP-Oral，或排入明确 oral 场次的论文。[ACL 2025 日程入口](https://2025.aclweb.org/program/) · [ACL 2026 日程入口](https://2026.aclweb.org/program/) · [EMNLP 2026 日程入口](https://2026.emnlp.org/program/)

| 会议、论文 | 可在原文中复查的做法 | 来源 |
|---|---|---|
| ACL 2025 · SPECTRA: Faster Large Language Model Inference with Optimized Internal and External Speculation | Fig. 1 先画整体，再分面与各模块最接近的前作配对比较；Table 1 并列对自回归解码的加速比和压缩比，Table 2 的消融固定解码方式和目标模型。 | [官方排期，第 2309 行，IP-Oral](https://docs.google.com/spreadsheets/d/1O-n3HPvv8vY0L_kjyP5AtRTcWWjqLk2deCYtrMgCGw4/edit#gid=580461323&range=A2309:J2309) · [论文](https://aclanthology.org/2025.acl-long.685.pdf) |
| ACL 2026 · LongSpec: Long-Context Lossless Speculative Decoding with Efficient Drafting and Verification | 摘要将三个长上下文问题与三个设计对应；Fig. 2 将设计拆成三个面板。Table 1 同时给出每步产出、tok/s 和加速比，图表解读要区分 Vanilla HF 分母与表中的 Vanilla FA 对照行。 | [官方 Oral 场次，第 119 行](https://docs.google.com/spreadsheets/d/16ZuzEVhY1BAeZGK9LJskLcvqacy-7YuoAaK1yXoRcFQ/edit#gid=0&range=B119:J119) · [论文](https://aclanthology.org/2026.acl-long.83.pdf) |
| ACL 2026 · UniSpec: Training-Free Speculative Decoding for Robust LLM Acceleration Across Languages and Hardware | Fig. 2 沿草稿长度考察接受长度与前向耗时，便于解释草稿变长后的净收益；Table 1 指明自回归基线与跨任务宏平均，Table 2 固定硬件做消融。 | [官方 Oral 场次，第 330 行](https://docs.google.com/spreadsheets/d/16ZuzEVhY1BAeZGK9LJskLcvqacy-7YuoAaK1yXoRcFQ/edit#gid=0&range=B330:J330) · [论文](https://aclanthology.org/2026.acl-long.285.pdf) |
| ACL 2026 · Double: Breaking the Acceleration Limit via Double Retrieval Speculative Parallelism | Fig. 1 用三条时序示意对齐串行等待、中途拒绝和双向检索。勾叉标记候选状态，纹理用于空闲时间。Fig. 4 继续用同一具体序列追踪预验证、纠正与扩展。 | [官方 Oral 场次，第 945 行](https://docs.google.com/spreadsheets/d/16ZuzEVhY1BAeZGK9LJskLcvqacy-7YuoAaK1yXoRcFQ/edit#gid=0&range=B945:J945) · [论文](https://aclanthology.org/2026.acl-long.879.pdf) |
| ACL 2026 · TokenTiming: A Dynamic Alignment Method for Universal Speculative Decoding Model Pairs | Fig. 2 用同一 token 序列贯穿重分词、距离矩阵、对齐与验证，比每个步骤另举一例更便于跟踪。Table 1 按目标模型及 drafter 配对，给出绝对 TPS 和相对自回归基线的倍数。 | [官方 Oral 场次，第 2088 行](https://docs.google.com/spreadsheets/d/16ZuzEVhY1BAeZGK9LJskLcvqacy-7YuoAaK1yXoRcFQ/edit#gid=0&range=B2088:J2088) · [论文](https://aclanthology.org/2026.acl-long.1983.pdf) |
| EMNLP 2026 · Spexis: Speculative Lookahead Scheduling for LLM Inference | Fig. 1 以三张 GPU 的时间线与内存状态解释调度动机；Fig. 2 缩到单个请求的起草、验证与拒绝。Table 2 固定为单机八卡及 batch size 64，给吞吐数字一个可复查的运行条件。 | [官方 Oral 排期，第 93 行](https://docs.google.com/spreadsheets/d/1aXGTy_7Xeh-OXIs3iJSbDpUsZ6YhbfA76b17kBZH0Yk/edit#gid=943432490&range=A93:J93) · [论文](https://aclanthology.org/2026.emnlp-main.29.pdf) |
| EMNLP 2026 · Domino: Decoupling Causal Modeling from Autoregressive Drafting in Speculative Decoding | Fig. 1 分开展示固定预算的时延组成，以及接受长度与端到端增益。Table 2 随并发变化报告绝对 TPS 与相对基线的倍数；摘要给出各自的推理框架以限定速度和吞吐结论。 | [官方 Oral 排期，第 1079 行](https://docs.google.com/spreadsheets/d/1aXGTy_7Xeh-OXIs3iJSbDpUsZ6YhbfA76b17kBZH0Yk/edit#gid=943432490&range=A1079:J1079) · [论文](https://aclanthology.org/2026.emnlp-main.1015.pdf) |

## NeurIPS 核查记录

在近年主会的官方 oral 目录中检索相关题名与摘要，本次尚未核实以语言模型投机解码为核心贡献的 oral。目录有明确报告形式才纳入样本，单有 proceedings、poster 或 spotlight 记录均不足以纳入。此记录说明本次检索结果；未来若找到逐篇 oral 证据即可更新。[2023 Oral](https://neurips.cc/virtual/2023/events/oral) · [2024 Oral](https://neurips.cc/virtual/2024/events/oral) · [2025 Oral](https://neurips.cc/virtual/2025/events/oral) · [2026 Oral](https://neurips.cc/virtual/2026/events/oral)
