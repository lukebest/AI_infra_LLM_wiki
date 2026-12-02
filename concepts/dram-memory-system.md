---
type: Concept
title: DRAM and Memory System
description: DRAM 访问时序与 Row Buffer、Channel/Bank 并行、DDR/HBM 带宽公式、内存墙与 Roofline Ridge Point、WSE 分布式 SRAM 对 HBM 的绕过
tags:
- architecture
- memory
- memory-bandwidth
- dram
- hbm
- wse
timestamp: '2026-12-02T00:00:00Z'
updated: 2026-12-02
created: 2026-06-24
sources:
- raw/articles/arch-study-30d-day-17.md
- raw/articles/arch-study-30d-day-20.md
- raw/papers/Upright_DRAM_on_Logic_Memory_Cubes_2026.pdf
- raw/papers/PUD_LLM_InDRAM_Parallelism_Decoding_2026.pdf
---

# DRAM and Memory System（DRAM 与内存系统）

CPU Cache 之上是 [Memory Hierarchy and Cache](/concepts/memory-hierarchy-cache.md)；**DRAM/HBM** 是层次最底、容量最大、也是 AI 时代**带宽瓶颈**所在。Hennessy & Patterson **内存墙**：DRAM 延迟 ~1.05×/年 vs 算力 ~1.5×/年（历史）→ 绝大多数 AI workload **带宽受限**。

## DRAM 物理与层次

```
Channel → DIMM/Rank → Chip → Bank → Row → Cell (1T1C)
```

访问时序（DDR5-6400 量级）：

| 参数 | 典型 | 含义 |
|------|------|------|
| t_RCD | ~14 ns | 行选通 → 列选通 |
| t_RP | ~14 ns | 行预充电 |
| t_CAS (tCL) | ~16 ns | 列选通 → 数据 |
| t_BURST | ~5 ns | 突发传输 |

| 场景 | 延迟 |
|------|------|
| 冷启动 / 跨行 | t_RP + t_RCD + t_CAS + Burst ≈ **49 ns** |
| **Row Buffer 命中** | t_CAS + Burst ≈ **21 ns**（~4× 差距） |

Row Buffer 命中率由**访问顺序**决定（硬件被动）；不同于 Cache 可通过替换策略优化——推理 KV 访问模式差时命中率仅 ~30–50%。

## 带宽与并行

```
带宽 = 数据速率 (MT/s 或 GT/s) × 总线宽度 (bit) ÷ 8
```

| 类型 | 峰值带宽（示例） |
|------|------------------|
| DDR5-6400 单通道 | 51.2 GB/s |
| DDR5-6400 双通道 | 102.4 GB/s |
| HBM3 单 stack (1024b @ 6.4 GT/s) | 819.2 GB/s |
| H100（5× HBM3 stack） | **3350 GB/s** |

三层并行：**Channel**（粗）→ **Rank**（中，交错隐藏 precharge）→ **Bank**（细，16–32 bank/rank）。单 bank 等效 ~2.1 GB/s；需多 bank 并行才能打满通道。

**HBM**：TSV 垂直堆叠 8-Hi/12-Hi，1024-bit 宽接口——在 die  perimeter 受限下突破带宽；见 [3D-Stacked AI Chip](/concepts/3d-stacked-ai-chip.md)。

## 内存墙与 Roofline

H100 FP16：**1979 TFLOPS** / **3350 GB/s** → Ridge Point ≈ **590 FLOPS/byte**。

| 工作负载 | 算力强度 | 瓶颈 |
|----------|----------|------|
| GPT-3 175B 训练 forward | ~30 | 带宽 |
| LLM 推理 / Diffusion | ~50 | 带宽 |
| GPT-3 单 token 推理 | ~590 | 临界 |

算力强度 < Ridge Point → **memory-bound**（与 [Prefill-Decode Resource Divergence](/concepts/prefill-decode-divergence.md) decode 阶段一致）。100 TFLOPS @ 50 FLOPS/byte 需 **2 TB/s**——DDR5 双通道远不够，必须 HBM 或片上 SRAM。

## WSE：用 SRAM 绕过 DRAM

| | H100 HBM3 | WSE-3 片上 SRAM |
|--|-----------|-----------------|
| 容量 | ~80 GB | ~40 GB |
| 带宽 | ~3.35 TB/s | ~21 PB/s |
| 带宽/容量 | ~42 GB/s per GB | ~525,000 GB/s per GB |

无 DRAM、900K PE × 48 KB SRAM；**带宽密度比 GPU 高约 12,500×**，单 GB SRAM 成本远高于 HBM 但 AI 瓶颈在带宽而非容量——[Cerebras WSE](/entities/cerebras-wse.md) / [DSA Processor Design Tradeoffs](/concepts/dsa-processor-design-tradeoffs.md) 的核心经济逻辑。

代价：整晶圆面积、良率、显式数据布局（[Deterministic Execution](/concepts/deterministic-execution.md)）。

## 相关页面

- [Memory Hierarchy and Cache](/concepts/memory-hierarchy-cache.md) — Cache 层与 AMAT
- [3D-Stacked AI Chip](/concepts/3d-stacked-ai-chip.md) — TSV + 堆叠 DRAM
- [Prefill-Decode Resource Divergence](/concepts/prefill-decode-divergence.md) — decode 带宽 bound
- [Reasoning Cliff](/concepts/reasoning-cliff.md) — KV/HBM 容量饱和
- [Quantitative Architecture Fundamentals](/concepts/quantitative-architecture-fundamentals.md) — 局部性与量化权衡
- [SSD and NVMe Storage System](/concepts/ssd-nvme-storage-system.md) — DRAM 以下片外存储 tier
- [End-to-End Memory Data Path](/concepts/end-to-end-memory-data-path.md) — Day 17–22 存储篇综合
- [NoC Fundamentals (H&P Appendix F)](/concepts/noc-fundamentals-hp-appendix-f.md) — NoC 五问（Day 21）
- [GPU SIMT Architecture](/concepts/gpu-simt-architecture.md) — H100 HBM Roofline 与 WSE 带宽密度对比（Day 24）
- [DASH](/papers/dash-dual-path-hbf-moe-inference.md) — HBF 与 HBM 并列近 GPU；专家权重走 Direct∥Relay，不经 HBM 阵列
- [FLINT](/papers/flint-hbf-llm-inference.md) — 级联 HBF 当只读权重层；phantom-plane 把 NAND refresh 移出 decode 关键路径
- [ReXpert](/papers/rexpert-reram-nmc-disaggregated-moe.md) — 用 ReRAM 读带宽密度（0.128 B/FLOP）绕开 HBM 权重复用膝点
- [Handy HBM 开场](/papers/hc2026-handy-hbm-tutorial.md) — Hot Chips 2026：HBM 吃 **3×** DDR 晶圆面积；DRAM 产能十年未涨
- [SK hynix packaging](/papers/hc2026-skhynix-hbm-advanced-packaging.md) — HBM4 2048 IO / 2048 GB/s；12Hi 量产、16Hi Qual
- [OXMIQ HBF](/papers/hc2026-oxmiq-hbf.md) — HBF 是低 α/低 β 容量点；同机柜 ~14× 容量 / ~0.6× 带宽
- [Pistil](/papers/hc2026-pistil-20-chiplet-slm.md) — 边缘 2.5D RPC-DRAM flower，512 MB / 51.2 GB/s

## 可编程内存控制器（2026-10-07）

[Terracotta](/papers/terracotta-flexible-dram-interface-controller.md)（MICRO 2026）：PuD、低成本维护、子阵列并行（MASA）、降延迟（ChargeCache/CROW）等技术共享"自定义命令 + 控制器状态/触发/更新/动作"结构。DDR5 上一次性标准化命令编码 + 可编程控制器，4 类技术保留 **>96%** 定制收益；DRAM 能耗开销 0.6–3.2%，面积/功耗 0.03%/0.56%。


## HBM 功耗实测（2026-10-15）

[HBM2 power 实测](/papers/hbm2-power-characterization-real-chips.md)（ETH SAFARI，MICRO 2026）用 36 颗真实 HBM2 测命令电流：读电流是 refresh 的 **3.1×**（平面 DDR3L 里 refresh 最大）；跨 bank group 差 **8.1%**、跨 bank 差 **5.3%**；bank group 总线全翻转比不翻转多耗 **29.4%**；构造的访存模式比 JEDEC 最高功耗测试环 IDD4R 平均高 **23.6%**（最高 35.4%）。新模型 Ayna 单独建模 TSV 与 bank group 总线翻转，MAPE **7.6–8.1%**（现有模型 20–42%），对 H200 HBM3E 高读带宽功耗误差 **2.4–5.3%**；作者实测 H200 显存功耗可达约 **248 W**（约 GPU 预算 35%）。推算 8 Gbps HBM4 读能耗与 6.4 Gbps HBM3E 基本持平，降压后低 1.5–6.0%。含义：HBM 功耗预算要按数据模式与读占比来估，LLM decode 这类读密集负载会落在高功耗区。


## Grace–Blackwell 主机内存路径（2026-10-16）

[GB200 UM 微基准](/papers/grace-blackwell-unified-memory-placement-microbenchmarks.md)：GPU 经 host-mapped 访问 Grace LPDDR5X 上 1 GiB triad 仅 **304 GB/s**，约为本地 HBM **3963 GB/s** 的 **7.7%**；冷 managed first-touch 与超订换出才是更慢的路径。

## 2026-11-05 补充：In-DRAM 并行 decode（PUD）
[PUD-LLM](/papers/pud-llm-indram-parallelism-decoding.md) 在 Processing-using-DRAM 上做投影打包与 SIMD/MIMD 映射，抬高列/bank 利用率：端到端 decode 相对 PUD 基线最高 **1.41×**，相对处理器 **2.45×**。

## 3D 本地栈上的行局部性（2026-10-20）
- 3D DRAM 贴近 CU 后仍是 bank + row buffer：[TileDRAM](/papers/tiledram-tile-to-dram-layouts-3d-dram-gpgpu.md) 在固定地址映射下按 tile 访问签名选布局，MoE FFN 行冲突 75.7% → 15.2%，几何均值 1.77× [5]。
- 容量层：HBF 进入 HBM 与 host DRAM 之间，见 [HBFSim (MBZUAI)](/papers/hbfsim-hbm-hbf-llm-memory-hierarchy.md) [6]。

## 2026-11-06 补充：LPDDR×HBF 与 UMA 装载
[HyPAIC](/papers/hypaic-hbf-personal-ai-computer.md) 把 LPDDR 专给可变 KV/激活，权重走 HBF。[UMLoad](/papers/umload-unified-memory-model-loading.md) 在统一主存池上消除冗余权重拷贝与加速页清零。


## 2026-12-01：直立 DRAM 立方体的带宽由压降和凸点间距共同决定

[Upright DRAM on Logic](/papers/upright-dram-on-logic-memory-cubes.md) 指出：已演示凸点间距下边缘触点把 MPU 限制在 2.6 TB/s，投影间距下链路可到 64.3 TB/s，供电压降把交付带宽压到 45.2 TB/s。通道就近映射把中线穿越降到 0.2 TB/s 以下，避免 864 条通道均匀交错对 16.9 TB/s mesh 对剖的过载。

## 2026-12-02：cHBM 阵列用有机基板把岸线外的带宽做成可量产封装

[CASCADE](/papers/cascade-cost-aware-chbm-array.md) 把整段 MoE decode 放到 16 颗同构 cHBM（HBM4 8-Hi，每栈 24 GB / 2.75 TB/s，器件 384 GB）上，D2D 降到 UCIe-S 单向 128 GB/s 以配合标准有机基板。自研仿真里单器件相对 Rubin 吞吐最高 1.71×、能效 3.74×；成本模型在 10 万套、不含 DRAM 核心裸片时，每套 SiP 相对 AMMA 低 38.4%（$1,897 vs $3,081）。

# Citations

[1] [raw/articles/arch-study-30d-day-17.md](raw/articles/arch-study-30d-day-17.md) — H&P Ch.2 内存技术（Day 17）
[2] [arXiv:2610.06475](https://arxiv.org/pdf/2610.06475) — Terracotta
[3] [arXiv:2610.14244](https://arxiv.org/abs/2610.14244) — HBM2 power characterization
[4] [arXiv:2610.20354](https://arxiv.org/abs/2610.20354) — Grace–Blackwell UM
[5] [arXiv:2610.23767](https://arxiv.org/abs/2610.23767) — TileDRAM
[6] [arXiv:2610.23503](https://arxiv.org/abs/2610.23503) — HBFSim (MBZUAI)

[7] [arXiv:2611.02401](https://arxiv.org/abs/2611.02401) — PUD-LLM
- [arXiv:2611.35524](https://arxiv.org/abs/2611.35524) — Upright DRAM on Logic
- [arXiv:2611.40808](https://arxiv.org/abs/2611.40808) — CASCADE
