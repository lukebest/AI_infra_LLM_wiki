---
type: Paper
title: "Tree Speculative Decoding: 商用静态图 NPU 上的树形验证与同呼 KV 修复"
description: "高丽大学 — Rebellions ATOM+ 板测；去掉块边界回放后线性基线从 59.3 升到 92.3 token/s；预登记的 120 道 GSM8K 上，32 行树验证器相对最快线性基线在 Qwen3-4B / 8B 吞吐 +12.2% / +13.2%，板级每 token 能量 −10.0% / −11.1%"
tags:
- npu
- speculative-decoding
- kv-cache
- inference
- decode
- serving
- energy
- llm
- architecture
created: 2026-12-01
updated: 2026-12-01
timestamp: '2026-12-01T00:00:00Z'
paper_author: [Sungwon Woo, Seyeon Kim]
year: 2026
venue: preprint
arxiv: '2611.35587'
sources:
  - raw/papers/Tree_Speculative_Decoding_Static_Graph_NPU_2026.pdf
  - raw/papers/tree-speculative-decoding-static-graph-npu.md
---

# 在静态图 NPU 上做树形投机解码：把修复行和树行塞进同一次固定形状调用

## 一句话结论
高丽大学在 Rebellions ATOM+（RBLN-CA22，SDK 0.10.2）上实现树形投机验证：把修复行和树行打包进一次固定的 32 行调用，用逐 token 旋转表、祖先掩码，以及精确水位规则，在下一次调用里重打分 KV 顺序偏离规范的已接受 token，从而省掉单独的缓存搬移调用。草稿器为 DFlash。先去掉块边界回放，16 行线性路径从 **59.31 token/s** 升到 **92.29 token/s**（+55.6%）。随后在预先冻结的协议下，用未见过的 120 道 GSM8K 题目做确认：带分组 32 行投影头的树验证器（T32-H32）相对最快线性基线 D16-H16，Qwen3-4B 吞吐 **+12.2%**（95% CI 10.7–13.8%），Qwen3-8B **+13.2%**（CI 12.1–14.4%）；板级每 token 能量分别降 **10.0%** 和 **11.1%**。编译验证形状本身就会改变浮点输出：4B 上 55/120 道、8B 上 9/120 道文本不同；4B 丢失的那一道可以用查询形状单独复现。

## 动机
树形投机解码在一次目标模型调用里验证多条草稿分支，常见实现假定查询形状可变，并且调用者能直接控制 KV 布局。静态图 NPU 上，每个编译图固定查询长度，运行时拥有物理 KV。ATOM+ 上 16 行和 32 行验证器是两份延迟不同的二进制。关键观察是：32 行目标调用只比 16 行贵 **3.5%**（前缀 256，30 次调用中位），多出来的行可以同时验证侧枝并修复顺序偏离的 KV。

## 方案
硬件与 SDK：产品简介给出单芯片 32 TFLOPS FP16、256 GB/s。Qwen3-4B 占用一张卡；Qwen3-8B 把目标放在两张张量并行卡上，草稿器与投影头放在第三张。DFlash 公开的块大小 16 检查点下，线性验证块是 1 个已知锚点加 15 个贪婪草稿。树构建改编 DDTree 的乘积概率堆，每层只扩展前四个 token，并种上完整贪婪路径。确认协议在探索扫描之前冻结：种子 20261013，从探索与预热未用过的 819 道 GSM8K 测试题中无放回均匀抽取 120 道；T32-H32 对照 D16-H16 与 D16-H32；每臂三个独立进程按拉丁方排序，20 s 预热，贪婪解码（关闭 thinking，2048 token 上限），计时含 prefill、起草、验证、投影和主机选择，不含装模、分词与预热。能量按占用 NPU 卡的总板功耗每 0.25 s 采样积分（4B 一张，8B 三张），未扣空闲功耗，也未计入主机 CPU/DRAM。

## 量化结果
表 1（60 条提示、每配置单进程）：R16（q=16，回放）59.31 token/s、318.8 s、59/60 正确、6,549 次目标调用；D16（同一编译图、直接起步）**92.29 token/s**、204.9 s、同样 59/60、3,556 次调用。目标侧累计运行时间从 246.1 s 降到 133.6 s，占墙钟减少量 113.9 s 的 98.7%。L64（q=64，回放）为 64.85 token/s，与 D16 只有 25/60 条输出相同，形状变化本身就会改轨迹。

确认运行（120 题 × 3 次进程，时间与 token 对重复求和）。Qwen3-4B：D16-H16 **94.71 token/s**、0.590 J/token、104 题正确；T32-H32 **106.24 token/s**、0.531 J/token、103 题正确，相对 +12.2% / −10.0%，逐题吞吐几何均值 +12.1%（CI 11.0–13.4%）。Qwen3-8B：D16-H16 **79.11 token/s**、1.694 J/token、104 题正确；T32-H32 **89.56 token/s**、1.507 J/token、105 题正确，相对 +13.2% / −11.1%，几何均值 +13.3%（CI 12.2–14.6%）。相对 D16-H32，4B / 8B 聚合吞吐分别 +13.3% 与 +14.5%。每臂三次重复的 token 序列完全相同。GSM8K 对错各只移动一道，精确 McNemar 检验 p = 1。T32-H32 相对 D16-H16 改变 55/120（4B）与 9/120（8B）道输出；只换投影头的 D16-H32 在 4B 已改 20/120 道。丢失的那道 4B 题在共同的 269 个 token 之后分叉，把同一前缀送进 32 行目标图即可逐位复现树臂的隐藏状态与分叉 token。

范围限定在这一代加速器、SDK 0.10.2、两个 Qwen3 规模和贪婪 GSM8K。编译 16/32 行验证图需要绕过独立研究封装里的高层形状检查，这些形状不是开箱配置。8B 实验同时改变了模型规模和多卡放置，并复用了 4B 的 120 题样本。

# Related

- [DSpark Speculative Decoding](/concepts/dspark-speculative-decoding.md)
- [Prefill–Decode Divergence](/concepts/prefill-decode-divergence.md)
- [SpecStream](/papers/specstream-resource-efficient-speculative-decoding.md)
- [DSpark](/papers/dspark-speculative-decoding.md)
- [SPECTRA](/papers/spectra-speculative-decoding-tiled.md)
- [HeteroReason](/papers/heteroreason-fpga-gpu-speculative-reasoning.md)

# Citations

[1] [raw/papers/Tree_Speculative_Decoding_Static_Graph_NPU_2026.pdf](raw/papers/Tree_Speculative_Decoding_Static_Graph_NPU_2026.pdf) — Woo, Kim, arXiv:2611.35587 (2026)
[2] [arXiv:2611.35587](https://arxiv.org/abs/2611.35587)
