---
type: Concept
title: End-to-End Memory Data Path
description: 存储篇综合（Day 17-22）：load 全路径 AMAT 层级展开、内存墙时间线、一致性决策树、同步成本量级、WSE 消除 off-chip 的简化路径
tags:
- architecture
- memory
- cache
- dram
- ssd
- noc
- wse
- amat
timestamp: '2026-12-02T00:00:00Z'
created: 2026-07-06
updated: 2026-12-02
sources:
- raw/papers/UlaCache_Unified_Logical_Sparse_KV_Serving_2026.pdf
- raw/papers/FlatCake_Flat_KVCache_Storage_2026.pdf
- raw/papers/uGDS_UserSpace_GPU_Direct_Storage_2026.pdf
- raw/papers/Ember_UVM_Oversubscription_Discrete_GPU_2026.pdf
- raw/papers/MeshKV_NoC_KV_Cache_Fabric_2026.pdf
- raw/articles/arch-study-30d-day-22.md
- raw/articles/arch-study-30d-day-17.md
- raw/articles/arch-study-30d-day-18.md
- raw/articles/arch-study-30d-day-19.md
- raw/articles/arch-study-30d-day-20.md
- raw/articles/arch-study-30d-day-21.md
- raw/papers/Vortex_Extreme_Compression_LLM_Inference_2026.pdf
- raw/papers/RoofLang_AI_Driven_LLM_Inference_Architecting_2026.pdf
- raw/papers/BOOST_Concurrent_Host_HBM_LLM_Inference_2026.pdf
- raw/papers/Trillion_Param_MoE_HBF_Memory_Provisioning_2026.pdf
- raw/papers/UNISON_Near_Memory_Scheduler_LLM_Agents_2026.pdf
- raw/papers/HBFlex_Flexible_Memory_HBF_LLM_2026.pdf
- raw/papers/Fathom_Sparse_Decoding_Offloaded_KV_2026.pdf
- raw/papers/SPLASH_Sparse_Attention_High_Bandwidth_Flash_2026.pdf
- raw/papers/HotCold_HBM_HBF_Agentic_LLM_2026.pdf
- raw/papers/HBFSim_Extensible_HBF_Simulator_GPU_2026.pdf
- raw/papers/Fancy_Eviction_LLM_Prefix_Cache_2026.pdf
- raw/papers/EMA_Elastic_Memory_Across_GPUs_2026.pdf
- raw/papers/KV_Cache_New_Memory_Wall_SoK_2026.pdf
- raw/papers/SpecStream_Resource_Efficient_Speculative_Decoding_2026.pdf
- raw/papers/SPIMOE_Hybrid_Sparsity_Reasoning_MoE_PIM_2026.pdf
- raw/papers/RREvict_Prefix_Cache_Eviction_Agentic_2026.pdf
- raw/papers/Janus_Agentic_SSD_Sparse_KV_2026.pdf
- raw/papers/SPLASH_Switching_Parallel_Layouts_Attention_2026.pdf
- raw/papers/RISK-KV_Selective_KV_Reconstruction_2026.pdf
- raw/papers/PDScope_Phase_Aware_MoE_CPU_GPU_2026.pdf
- raw/papers/KVLearn_Disagg_KV_Retention_2026.pdf
- raw/papers/NORmal_3D_FeNOR_LPDDR6_Main_Memory_2026.pdf
- raw/papers/HiState_Hybrid_Prefix_Cache_Agent_2026.pdf
- raw/papers/PagedMoE_Cross_Precision_Expert_Cache_2026.pdf
- raw/papers/ARK_KV_Path_Reservation_Disagg_Inference_2026.pdf
- raw/papers/TIDE_FSDP_Layout_Aware_Collectives_2026.pdf
- raw/papers/PUD_LLM_InDRAM_Parallelism_Decoding_2026.pdf
- raw/papers/AnchorKV_Residual_Anchor_KV_Reconstruction_2026.pdf
- raw/papers/Coffee_Elastic_Precision_Mixed_Precision_LLM_2026.pdf
- raw/papers/AMD_Scheduling_Data_to_Compute_TDM_SDMA_2026.pdf
- raw/papers/SlackTier_Engram_Prefetch_Deadlines_2026.pdf
- raw/papers/SlipStream_HBF_GPU_Prefetch_HPCA2027.pdf
- raw/papers/Host_Tier_KV_NPU_Agent_Workflows_2026.pdf
- raw/papers/L2C2_Chiplet_Sparse_Distributed_Attention_2026.pdf
- raw/papers/Gossamer_Constant_Budget_KV_Compression_2026.pdf
- raw/papers/EdgeALM_FPGA_Audio_Language_Model_2026.pdf
- raw/papers/HBF-EventLab_OCP_HBF_Simulator_2026.pdf
- raw/papers/PipeAxes_Pipeline_Compute_Comm_Granularity_2026.pdf
- raw/papers/Upright_DRAM_on_Logic_Memory_Cubes_2026.pdf
- raw/papers/RISC-V_QBS_AKV_Block_Quant_KV_2026.pdf
- raw/papers/TokenSimV3_Agentic_Serving_Simulator_2026.pdf
- raw/papers/Tree_Speculative_Decoding_Static_Graph_NPU_2026.pdf
---

# End-to-End Memory Data Path（端到端存储数据路径）

arch-study **第三阶段（Day 17–22）** 收官：把 DRAM、一致性、同步、SSD、NoC 从「分章知识点」拼成**一条 load 指令的真实路径**，并用 AMAT 量化各级贡献。

**Source:** [raw/articles/arch-study-30d-day-22.md](raw/articles/arch-study-30d-day-22.md)（Day 22 阶段总结）

## 传统 CPU 全路径

```
Core → L1 → L2 → LLC → NoC → Memory Controller → DRAM
  ↑                              ↓ (写回/DMA)
  └──────── coherence / atomic ← NoC ← 远端 Core/LLC
  ↓ (冷数据)
SSD / NVMe
```

| 层级 | 典型延迟 |
|------|----------|
| L1 | ~1 cycle |
| L2 | ~10 cycles |
| LLC | ~40 cycles |
| NoC（跨 die） | ~10–50 ns |
| DRAM | ~100 ns（tRCD+tCAS+burst） |
| SSD/NVMe | **50 μs–10 ms**（GC 尖峰） |

详见 [Memory Hierarchy and Cache](/concepts/memory-hierarchy-cache.md)、[DRAM and Memory System](/concepts/dram-memory-system.md)、[SSD and NVMe Storage System](/concepts/ssd-nvme-storage-system.md)、[NoC Fundamentals (H&P Appendix F)](/concepts/noc-fundamentals-hp-appendix-f.md)。

## AMAT 层级展开

```
AMAT = HT_L1 + MR_L1 × (HT_L2 + MR_L2 × (HT_LLC + MR_LLC × Penalty_DRAM))
```

**必须用条件概率逐层嵌套**——不能用 AMAT 算 AMAT。

**教科书例题**（L1: 1c/5% miss；L2: 10c/3%|L1 miss；LLC: 40c/30%|L2 miss；DRAM: 200c）：

```
AMAT = 1 + 0.05 × (10 + 0.03 × (40 + 0.30 × 200))
     = 1.65 cycles  →  @3 GHz ≈ 0.55 ns
```

**贡献分解**：

| 来源 | cycles | 占比 |
|------|--------|------|
| L1 hit（必付） | 1.0 | **60.6%** |
| L1 miss → L2 hit | 0.5 | 30.3% |
| → LLC hit | 0.06 | 3.6% |
| → DRAM | 0.09 | **5.5%** |

**敏感性结论**（Day 22 练习）：
- **降 L1 hit time 1→0.5 cycle**：AMAT −30%（最大）——每次访问都付 hit time
- **LLC miss rate 30→15% 或 DRAM 200→100 cycle**：各仅 −2.7%——因 MR 小，深层优化乘积有限
- 启示：HBM「延迟减半」对 AMAT 收益小，除非 LLC miss 已很高

## 内存墙（Memory Wall）时间线

Wulf & McKee：内存访问时间改善远慢于 CPU 频率 → `Memory_Wall_Gap = CPU_Clock / Memory_Access` 单调增。

| 世代解药 | 机制 |
|----------|------|
| Cache 层次 | L1/L2/L3 |
| Huge Pages | 减 TLB miss |
| Prefetch | 隐藏延迟 |
| HBM / 3D DRAM | **带宽**解药，非延迟 |
| PIM | 重构数据移动方向 |
| **WSE 式** | 消除 off-chip，全 on-chip SRAM |

见 [Quantitative Architecture Fundamentals](/concepts/quantitative-architecture-fundamentals.md)、[DRAM and Memory System](/concepts/dram-memory-system.md)。

## 一致性协议决策树

```
需要 MESI/目录？
├── 共享地址空间？ → 否 → 不需要（WSE 走此分支）
│   ├── 多核共享数据 + 同时读写？ → 是 → 需要
```

**WSE**：每 PE 私有 SRAM + NoC 消息传递 → **无 MESI/Directory**。见 [Cache Coherence](/concepts/cache-coherence.md)、[Memory Consistency Model](/concepts/memory-consistency-model.md)。

## 同步原语成本（量级）

| 原语 | 典型延迟 |
|------|----------|
| Memory Fence (x86 MFENCE) | ~50–200 ns |
| Atomic CAS（L1 命中） | ~20–100 ns |
| Lock acquire | ~50–500 ns |
| Barrier（多核） | ~1–10 μs |
| **WSE 硬件 barrier** | **~1–10 ns**（单时钟域 + 短链路） |

见 [Memory Fence and Barrier](/concepts/memory-fence-barrier.md)。

## WSE 简化路径

```
传统: Core → L1 → L2 → LLC → NoC → MC → DRAM   (~100+ ns 到 DRAM)
WSE:  Core → on-chip SRAM（NoC 搬运，~10 ns 量级）
```

```
              冷数据                    热数据
                │                         │
                ▼                         ▼
         SSD/NVMe ── DMA ── DRAM ── Cache ── Core
         (10-100μs)  (1μs)  (100ns) (1-40c)  (1c)
                              │
                              │ NoC → 远端 LLC (50-100ns)

WSE 简化（无 off-chip）:

    on-chip SRAM (distributed, ~43 GB)
              │
              │ 2D Mesh (~632 hop avg, 21 PB/s)
              ▼
         ~900K SLA PE
```

- **无 L1/L2/L3/DRAM miss 概念**——SRAM 即存储
- **无 coherence 协议**——显式消息 + placement（[SpaDA](/concepts/spada-programming-language.md)）
- **容量瓶颈**：~43 GB SRAM vs 大模型权重 → streaming / 模型并行 / [memoryX NVMe tier](/concepts/ssd-nvme-storage-system.md)

**LLM 100 GB×10 次访问量级**（Day 22 练习）：
- H100 + HBM3：1 TB / 3 TB/s ≈ **333 ms**（纯传输）
- WSE SRAM：1 TB / 21 PB/s ≈ **48 μs** → 传输加速 ~7000×（未计 overlap/布局）

## 第三阶段知识地图（Day 17–22）

| Day | 主题 | 概念页 |
|-----|------|--------|
| 17 | DRAM / 内存墙 | [DRAM and Memory System](/concepts/dram-memory-system.md) |
| 18 | Cache 一致性 | [Cache Coherence](/concepts/cache-coherence.md) |
| 19 | 同步 / Memory Ordering | [Memory Consistency Model](/concepts/memory-consistency-model.md) |
| 20 | SSD / NVMe / RAID | [SSD and NVMe Storage System](/concepts/ssd-nvme-storage-system.md) |
| 21 | NoC / 互连 | [NoC Fundamentals (H&P Appendix F)](/concepts/noc-fundamentals-hp-appendix-f.md) |
| 22 | **本页** | 端到端综合 |

## 相关页面

- [Memory Hierarchy and Cache](/concepts/memory-hierarchy-cache.md) — AMAT 与层次
- [Prefill-Decode Resource Divergence](/concepts/prefill-decode-divergence.md) — LLM 内存 bound
- [Inference Capacity Trap](/concepts/inference-capacity-trap.md) — HBM→NVMe KV
- [Cerebras WSE](/entities/cerebras-wse.md) — 消除存储墙实例
- [Multicore SMT and NUCA](/concepts/multicore-smt-nuca.md) — 第四阶段入口（Day 23）

## 推理侧压缩与 KV 流量（2026-09）

[Vortex](/papers/vortex-extreme-compression-llm-inference.md) 同时量化静态权重与运行时 KV，把压缩从权重延伸到动态路径。[RoofLang](/papers/rooflang-ai-driven-llm-inference-architecting.md) 用仿真说明紧凑 KV（如 V4 FP8+FP4 index）如何抬高峰值 decode batch、拉开相对大 KV 模型的 **3.5–39.5×** 吞吐差距。


## Full-HBF KV 与 Host 扫索引（2026-09-18）

[HBFlex](/papers/hbflex-flexible-memory-hbf-llm.md) 去掉混合栈中的 HBM 槽位，用平面均衡读 + 窗口写回 + 寿命回收把动态 KV 放进全 HBF（吞吐 vs FlashAccel 最高 **1.58×**、vs H3 **3.30×**）。[Fathom](/papers/fathom-sparse-decoding-offloaded-kv.md) 在 **host 卸荷** regime 用 per-query bit-plane 读深压 top-k 前的 key scan（Qwen3-8B@1M GPU time **1.67×** vs 136-bit 扫）。

## Host/HBF/近存调度（2026-09-16）

[BOOST](/papers/boost-concurrent-host-hbm-llm-inference.md) 把 host DRAM 与 HBM 当对等带宽源（CAP），Grace Hopper 上高吞吐 **+31%**。[Trillion MoE in a Box](/papers/trillion-param-moe-hbf-memory-provisioning.md) 在权重驻 HBF 后给出状态层 **1.4–4.0 s⁻¹** 膝点。[UNISON](/papers/unison-near-memory-scheduler-llm-agents.md) 用近存核做 agent 会话 KV 驻留（AMAT **−22–51%**）。

## 片上 NoC KV 流量（2026-09-21）

[MeshKV](/papers/meshkv-noc-kv-cache-fabric.md) 不先压缩字节，而把瓦片加速器上的 KV 块做成 NoC 分组流（TaKV 条带 + Mare 多播 + Pad 重叠）。FPGA 8×8：互连流量最高 **−58%**，二分 KV 利用率约 **2.1×**，多流吞吐最高 **1.9×**——瓶颈从 off-chip 挪到片上 bisection 背压。



## HBM+HBF 虚拟化 KV × 稀疏读（2026-09-23）

[SPLASH](/papers/splash-sparse-attention-hbf.md) 保留 HBM 热层、HBF 容量层，并把稀疏注意力做成 page/plane 友好；100 ms TPOT 下每 GPU decode 吞吐相对基线 **3.5–11.4×**（vs LongSight-HBF **3.5×**、vs HBM-only **11.4×** geomean）。与 HBFlex「去掉 HBM」路线形成对照。

## 2026-09-24 增量

- [Hot–Cold HBM/HBF](/papers/hotcold-hbm-hbf-agentic-llm.md)：agentic 热集驻 HBM、冷池共封装 HBF；14 ms TBT、resume +≈0.1 ms、会话 24×；相对全闪读 −7.6 kW/8-GPU。
- [EMA](/papers/ema-elastic-memory-across-gpus.md)：机内 peer-HBM 弹性地址空间；吞吐最高 +52%，达 2× 容量静态的 96%。

## 2026-09-28 增量

- [HBF-Sim](/papers/hbfsim-extensible-hbf-simulator.md)：公共 Accel-Sim 集成 GPU–HBF 全路径仿真；媒体吞吐最高 **15.94×**，contiguous 放置 page-service 放大 **−41.9%**，活跃页条带化 kernel 最高 **3.94×**——给 SPLASH/HBFlex/HotCold 类系统设计一个可复现底座。
- [Fancy Eviction](/papers/fancy-eviction-llm-prefix-cache.md)：生产 prefix-cache 轨迹显示花哨淘汰打不过 LRU；partial-node compute-aware vs LRU 平均 TTFT **−19.9%**、prefill **+18.8%**。


## Decode KV 主导与多 die 带宽（2026-09-29）

[KV Cache Memory Wall SoK](/papers/kv-cache-new-memory-wall-sok.md)：Llama-3-70B@128k 再加 **≈42 GB** KV；H100 ridge ≈**295 FLOP/B**，长上下文 decode 深陷带宽区。B200/MI300X 上 **条带 vs 钉死** 页放置可把有效带宽从聚合打到 per-die（MI300X 钉死惩罚可达 **8×**）。PCIe Gen5 x16 ≈**50×** 慢于 H100 HBM，解释分层卸荷的适用窗。

[SpecStream](/papers/specstream-resource-efficient-speculative-decoding.md)：A800 上 PCIe Gen4×16 ≈**31.5 GB/s** 远低于 HBM **1935 GB/s**，故卸荷必须与计算重叠——分块 H2D + commit 边界约束。[SPIMOE](/papers/spimoe-hybrid-sparsity-reasoning-moe-pim.md) 把 Attention 放到 SRAM-PIM、Expert-FFN 放到 HBM-PIM（4×8 NoC），端到端相对 A100 最高 **8.35×**。[RR-Evict](/papers/rrevict-prefix-cache-eviction-agentic.md) 不改物理层级，而改 **前缀树淘汰分布**，压低 agent 冷预填尾延迟。


## SSD 稀疏 KV 与布局侧容量（2026-10-01）

[Janus](/papers/janus-agentic-ssd-sparse-kv.md)：稀疏注意力下 SSD 读易进关键路径；预测重叠 + I/O 整形后 TTFT 最高 **1.57–3.69×**，关键路径 SSD **<6.5%**。[SPLASH-layouts](/papers/splash-switching-parallel-layouts-attention.md) 通过 DOP 在不复制 KV 的前提下提高每卡 KV 容量（**+27–60%**），与 HBF/SSD 介质扩容正交。


## HBF 放置×调度共设计（2026-10-02）

[Characterizing HBF for LLM Serving](/papers/characterizing-hbf-llm-serving.md)：HBM–HBF–host 分层 + buffered cache-aware 准入；最快配置相对 HBM-only 完成时间 **−36.1–87.0%**，建模能耗最高 **−55.8%**；预留 **10%** 余量使 HBF KV 写 **−69%**、估计寿命 **4.77→14.82 年**——把写寿命从「介质硬约束」变成可调度量。

## HBF 写寿命：按 KV 寿命放置（2026-10-08）

[Lachesis](/papers/lachesis-lifetime-aware-kv-hbm-hbf.md) 把 HBM/HBF 放置依据从读写比换成**段寿命**：agent harness 已知推理段在回合末丢弃、子 agent 段在返回后丢弃，短命段进 HBM 让 HBM 块快速周转、替 HBF 吸收写入。trace 模拟下 HBF 寿命 vs HBM-first **1.19–3.13×**（3.3–12.2 device-years），HBM 承接的 KV 写入量 **8.2–19.5×**。含义：HBF 能否承载生成型 KV，取决于 harness 与 engine 之间是否传递生命周期信息。

## GPU 显存与 host DRAM 之间的透明放置（2026-10-14）

[Ember](/papers/ember-uvm-oversubscription-discrete-gpu.md) 处理 UVM 超订：分配先映射在 host，GPU 约 256 个硬件访问计数器挑出热区再上提，冷区后台按衰减批量回收，回收因此离开缺页关键路径。约 1.5× 超订下比 stock UVM 快 **6.8–10.6×**；每卡封顶 16 GB 跑 Qwen 14B/32B 生成快 **4.7–16×**，但绝对速率仍不超过 3 tok/s，上限由 PCIe 决定。到 GH200 NVLink-C2C（显存/互连带宽比约 9×）上优势收窄到约 **3.5×**，只读一遍的数据直接映射读取更划算，反复读的数据仍值得搬进显存。含义：数据该不该搬进快层，取决于复用次数与快慢层带宽比，这条规律对 HBM/HBF、CXL 分层同样适用。


## RAG 上下文 KV 选择性重算（2026-10-16）

[CacheSmith](/papers/cachesmith-adaptive-kv-reuse-rag-slo.md) 把跨 chunk 缺失的 attention 恢复拆成 WarmUp / Probe / Patch，按剩余 TTFT 与质量门动态配预算。相对静态选择性重算基线，quality-gated SLO attainment 最高 **+27.5%**，P99 TTFT 最高 **−86%**。慢存储上通过加深 WarmUp 掩盖 KV 传输，stall 比例可压到 **3–7%**（基线 12–72%）。

## GB200 统一内存路径带宽（2026-10-16）

[Grace–Blackwell UM 微基准](/papers/grace-blackwell-unified-memory-placement-microbenchmarks.md) 在 GB200 上拆开放置：1 GiB triad 本地 HBM **3963 GB/s**、host-mapped **304 GB/s**；256 MiB 冷 first-touch **14.1 GB/s**，prefetch/reuse **4606 / 4504 GB/s**。超订到 CUDA-visible **125%** 时 prefetch/reuse 跌至 **968 / 1214 GB/s**。含义：统一地址下仍要按 residency 与容量压力选路径，与 Ember 的 UVM 超订结论同向。

## agentic 会话驻留规模与 HBF 用法（2026-10-20）
- 生产侧规模：M365 Deep Research 全会话峰值驻留约 **501.8 TB** HBM，推理只占驻留时间 **5.6%**；1 小时空闲上限降到 140.8 TB；紧预算下把受害会话降成 int4 留在 HBM（MRR），重算率 13.6%，低于 clairvoyant 淘汰的 31.1% [25]。
- HBF 用法：MBZUAI HBFSim 显示 HBM 放不下时 HBF 比 host DRAM 快 **11.0–19.0×**；HBM 优先留给运行中序列的 KV，按需落 HBF；extent 条带化映射；SLC 100k P/E 假设下寿命 **2.0–6.9 年** [26]。见 [Agentic KV Residency](/papers/agentic-kv-residency-m365-production.md)、[HBFSim (MBZUAI)](/papers/hbfsim-hbm-hbf-llm-memory-hierarchy.md)。

## 2026-10-28 补充：压缩态 KV 不回写再读

[ZipFusion](/papers/zipfusion-lossless-kv-attention-fusion.md)：IBP/SplitZip/LZ4 先解压再 attention，解压可占 instrumented decode **32.7–73.8%**，且 HBM 上仍按未压缩字节反复读。融合解压后 attention 直接读压缩块，H100 上相对 FlashInfer 延迟降 **18.5–20.2%**，同显存预算最大 batch 吞吐最高 **+26.3%**。



## 用户态 GDS 控制路径（2026-10-30）
[uGDS](/papers/ugds-userspace-gpu-direct-storage.md) 显示 SSD↔GPU P2P 数据路径上，内核控制路径仍可主导小 I/O；用户态队列后 batch 带宽相对 GDS 最高 **12.12×/30.69×**，LMCache 中位 TTFT **−62.7%**。


## 2026-11-05 补充：KV 网络预留、FSDP 布局、PUD decode、残差锚点
[ARK](/papers/ark-kv-path-reservation-disagg.md) 把解耦 KV 大象流的 FCT/TTFT 压到 fabric 路径预留（mean FCT 最高 **−27.3%**）。[TIDE](/papers/tide-fsdp-layout-aware-collectives.md) 消掉 FSDP2 布局拷贝与 RS SM 干扰（step 最高 **−27.1%**）。[PUD-LLM](/papers/pud-llm-indram-parallelism-decoding.md) 把 GeMV 留在 DRAM 列/bank 并行内（vs PUD **1.41×**）。[AnchorKV](/papers/anchorkv-residual-anchor-kv.md) 用残差锚点谱换可再激活会话容量（32k **5.78–54.0×**）。

## FeNOR 主存 rank、混合 checkpoint、跨精度专家（2026-11-04）

[NORmal](/papers/normal-3d-fenor-lpddr6-main-memory.md) 把已流片 BEOL 3D FeNOR 接到**未改 LPDDR6** 当主存 rank：相对 UFS **8.9×–28.0×**，相对无限 DRAM 差距 **≤0.4%**；>256K 相对 HBF **2.8×–6.3×** 更快、能耗/token **8.1×–17.8×** 更低。[HiState](/papers/histate-hybrid-prefix-cache-agent.md) 把混合模型历史循环 checkpoint 放 SSD、KV 占快存，p99 TTFT 相对 Marconi/HiCache 最高 **5.73× / 5.44×**。[PagedMoE](/papers/pagedmoe-cross-precision-expert-cache.md) 用树码本+bitplane 做跨精度专家缓存复用：Avg **2.5 bit**，24 GiB 缓存 **8.89 tok/s**（相对独立精度对象 **1.33×**）。

## 选择性 KV 重建与 MoE 专家预取（2026-11-03）

[RISK-KV](/papers/risk-kv-selective-reconstruction.md) 用跨层锚点重建省略部分历史 KV（**18.2–33.3%**）。[KVLearn](/papers/kvlearn-disagg-kv-retention.md) 控制解耦池的 admit 传输量（最高 **−53%**）。[PDScope](/papers/pdscope-phase-aware-moe-cpu-gpu.md) 把专家权重预取做成相位感知零拷贝异步 I/O（prefill/decode 最高 **10.3× / 6.1×**）。

## 稀疏逻辑地址与扁平 DRAM–SSD（2026-11-02）
[UlaCache](/papers/ulacache-unified-logical-sparse-kv-serving.md) 把 GPU/可选 CPU KV 放进统一逻辑地址，PB-LRU 共享 GPU 池；投机下相对 HiSparse 峰值吞吐最高 **2.51×**（B300 TP）。[FlatCake](/papers/flatcake-flat-kvcache-storage.md) 取消 DRAM→SSD 迁移分层：写时对等放置 + GDS 合并读，消除 Mooncake SSD 读放大 **6.5×–6.7×**，峰值 mean TTFT **1.6×**。

## 2026-11-06 补充：HBF PAIC 与 UMA 装载
[HyPAIC](/papers/hypaic-hbf-personal-ai-computer.md) 把只读权重放到 HBF、可变 KV/激活留在 LPDDR：1T MoE 单机相对八台无 HBF 合计 E2E 最高 **1.04×**、TDP 归一最高 **3.59×**。[UMLoad](/papers/umload-unified-memory-model-loading.md) 在 UMA 上按需重建去掉冗余 H2D，装载相对 vanilla **−36.6%–71.9%**，路由 TTFT **−51.3%–59.3%**。


## 2026-11-09 补充：attention 引导 KV 读与 AMD 数据流水
[Coffee](/papers/coffee-elastic-precision-mixed-precision-llm.md) 用同一混合精度读路径做 attention 引导 KV 读取与 V 跳过，缓解长上下文 decode 带宽。[AMD Scheduling Data to Compute](/papers/amd-scheduling-data-to-compute-tdm-sdma.md) 用 TDM/transpose-load/SDMA/RDMA 把 HBM→片上→跨 GPU 供给做成显式流水。

## 2026-11-10 补充：3D-IMC 权重驻留与映射冲突

[CAMP](/papers/camp-3d-imc-mapping-placement.md) 把静态权重留在 3D AIMC 阵列内做 MVM，消除权重搬运；同一垂直栈不能并发访问，映射决定哪些 MVM 能并行。利用率 **42.4%→60.3%**，3D-IMC 吞吐最高 **2.0×**（Qwen-72B）。长上下文时 attention/KV 仍主导 E2E：A100 attention + seq=4096 时映射优化收益有限，综合策略下相对 GPU 基线从 Greedy-Util 的 **12.7×** 升到 **16.3×**。


## 2026-11-12：HBF 的成本账与 3D PIM 的栈内带宽

[When Is HBF Cost-Effective](/papers/when-is-hbf-cost-effective-llm-inference.md) 把「更少 GPU」「可服务性」「购入成本」「吞吐」分开扫描：98 组降低最少 GPU 数，每栈半价 GPU 时 63 组仍划算；100 张 4090 规模卡上三家大 MoE 离线吞吐 **16.4–26.5×**。工具会话上 GPU 数胜场为 0/108。[Tri-Stack-PIM](/papers/tri-stack-pim-heterogeneous-3d-llm.md) 则把权重/KV 带宽收进三层混合键合栈，非线性不再走 host。


## 2026-11-13：按层预取窗口下沉 Engram 表

[SlackTier](/papers/slaktier-engram-prefetch-deadlines.md) 把 DeepSeek-V4.1 的 203 GB Engram 表按层窗口放到 NVMe 或远端内存：第 14 层窗口 **9.35 ms**，可以无缓存走 NVMe；第 1 层只有 **0.27 ms**，需要缓存或更快的 RDMA。四盘放置后服务进程宿主内存从 **212 GiB** 降到 **34 GiB**，相对未修改 SGLang 的均值 TPOT 最多高 **1.4%**；省下的内存在 GPU KV 偏紧时做 host KV，中位吞吐 **+36%**。


## 2026-11-16：HBF 预取把 20 µs 延迟藏进 16–40 MB 缓冲

[SlipStream](/papers/slipstream-hbf-gpu-prefetch.md)（HPCA’27）按 kernel 需求顺序做页级预取，STAGE 表项等到需求首次碰到该页才退役。40 MB 暂存达到理想 HBF 性能的 **92.4%**，16 MB 为 **88.8%**；H3 即使用 320 MB 也只有 **43.1%**。[Host-Tier KV](/papers/host-tier-kv-npu-agent-workflows.md) 则在静态图 NPU 上把被赶走的前缀放回宿主 DRAM：崩溃时规划器已执行 prompt token 的 **89.5%** 是重复物化，两个过载条件上 SLO 达成从 22.8%/9.4% 升到 100%/99.8%。

## 2026-11-17：光纤广播权重、消费级统一池、卡内空间流水抬升 DRAM 利用率

[Optical Broadcast Memory](/papers/optical-broadcast-memory-obm.md) 把只读权重从每卡复制的 HBM 收到层次化 Tap-and-Amplify 光纤广播；80,000 加速器的建模里，split-port 相对 HBM3e 在 405B / Maverick / V4-Pro 上去掉 **4.05 / 4.00 / 8.44 PB** 权重 HBM，吞吐 **0.96× / 0.97× / 1.57×**。[Tideway](/papers/tideway-phase-aware-tiered-moe.md) 把消费级 VRAM 与主机 RAM 收成统一池，并按 prefill / decode 改布局，RTX 5090 上 270 个固定形状端到端平均 **1.97×**。[SubGPU Pipelining](/papers/subgpu-pipelining-intra-gpu-spatial.md) 在一块 B200 上把平均 DRAM 读写从峰值的 **71.8%** 抬到 **83.6%**。




## 2026-11-18：把权重和 KV 留在算术旁边，以及把 Learning 流量放进空闲带宽

[Exstill](/papers/exstill-single-chip-next-token.md) 把权重与每路对话的 KV 全部放在片上、挨着算术单元，用预硅 5 nm class 设计把 Qwen3-1.7B 的搬运从 decode 路径里拿掉；协同设计后 12 路 16K 上下文每 token **0.52 mJ**。[LWS](/papers/lws-learning-while-serving.md) 让推理期学习的梯度与权重流量走 Prediction 留下的空闲 DRAM 带宽，从而不必把 Learning 放到前向的关键路径上。

2026-11-19：[LaFlash](/papers/laflash-qlc-hbf-coding-agents.md) 把 QLC-HBF 的容量分给编程智能体的休眠 KV 保留，并用会话分组与快页分配维持读并行；[Chimera](/papers/chimera-fpga-llm-decode.md) 在多裸片 FPGA 上用 HBM Proxy Ports 和 DDR4 / 主机 / NVMe 四级存放超出 HBM 的专家权重。

2026-11-20：[XM-Sparse](/papers/xm-sparse-scale-up-memory-pool.md) 把稀疏注意力的 KV 与 K-index 都卸到仿真的 scale-up 内存池，用织物带宽换 HBM 容量；[HETEROVLM](/papers/heterovlm-versal-aie-vlm-serving.md) 让并发请求共享一次权重读取，并把暂停请求的中间结果留在 DDR 以便抢占恢复。


## 2026-11-23：激活缓存上的光学再生，以及 GPU 原生的远端 NVMe-oF

[OptiDecode](/papers/optidecode-fso-kv-regeneration.md) 把历史路径从反复读 KV 改成读激活再光学再生，主对照是等峰值 HBM 带宽的理想 KV 读取。[GNoF](/papers/gnof-gpu-native-nvme-of.md) 让 GPU 直接走 NVMe-oF/RDMA 完成路径，200 Gb/s 织物上达到约 1.77 M 4 KB IOPS，主机 CPU 0.37%。


## 2026-11-24：智能体三层 KV 预取，以及 HBF/RRAM/HBM 与边缘 4-bit Key

[TripleKV](/papers/triplekv-predict-prefetch-protect-agent-kv.md) 在 H100 NVL 上把智能体下一轮所需的 KV 从 SSD 预取到主机 DRAM，临界路径 SSD 读取从 45–76% 降到 10% 以下，P95 TTFT 相对带三层存储的 vLLM 最高降 49%。[FOREST](/papers/forest-hbf-rram-hbm-speculative.md) 用 HBF、3D RRAM 与 HBM 三棵树分担投机解码的校验、起草和注意力。[CarrierKV](/papers/carrierkv-positional-carrier-kv.md) 在边缘加速器上先去掉 Key 的位置载波再做 4-bit 量化。[ScaleWire](/papers/scalewire-scale-up-ethernet-simulation.md) 则把 scale-up Ethernet 网卡的片上缓存一并算进端到端路径。

## 2026-11-25：HBF 近存计算与 GPU 跨智能体重叠，以及 GPC 端口上的排队

[Synapse](/papers/synapse-hbm-hbf-nmc-agentic.md) 把就绪的注意力和专家计算放到 HBF 近存单元上，与 GPU 上其他智能体的工作重叠。GPU 时间在 H100 上测量，HBF 侧按 OCP 参数仿真。相对 Passive HBF，三模型端到端延迟降低 48.92–66.60%，吞吐最高 2.98×，建模每 token 能量最高降低 64.48%。[GPCPlace](/papers/gpcplace-sm-partitioned-gpu.md) 则指出，SM 分区之后，时延关键请求仍可能在 GPC 到 L2 的共享交叉开关端口上排队。


## 2026-11-27：芯粒上的稀疏 KV 访问，以及恒定预算压缩

[L2C2](/papers/l2c2-chiplet-sparse-distributed-attention.md) 在 8×8 MCM 上用上下文并行保存完整 KV 块，部分 prefill 用 NoI 换访存，decode 再用交织分配与敏捷迁移平衡各秩访问。[Gossamer](/papers/gossamer-constant-budget-kv-compression.md) 把 KV 足迹锁在恒定预算里，用混合精度条目换更大的 batch 和更少的注意力流量。[EdgeALM](/papers/edgealm-fpga-audio-language-model.md) 在 8 GB HBM 的 U50 上靠量化与词表裁剪放下 13B 级音频语言模型，并测到 94% 的带宽利用率。

## 2026-11-30：OCP HBF 请求循环进入 token 时间，以及流水线边界上的激活传输

[HBF-EventLab](/papers/hbf-eventlab-ocp-hbf-simulator.md) 按 OCP HBF v0.7.0 把主机请求、分片写装配与 NAND 调度放进同一事务级事件循环，并与 RTX 5070 上 Qwen3-0.6B 的真实执行拼接：选中 FFN 覆盖到全部 28 层（504 MiB）时，TTFT 从零等待基线 6.392 ms 到 20.166 ms，平均 TPOT 从 4.872 ms 到 18.647 ms；时序参数尚未对照硬件校准，KV 仍留在 GPU。[PipeAxes](/papers/pipeaxes-pipeline-compute-comm-granularity.md) 让流水线各 stage 本地保留 KV，边界激活用 Hadamard-INT4 按独立行组传输；混合 64K 负载上短请求 p95 TTFT 从原生 vLLM 的 129.8 s 到 512 ms。[RISC-V QBS / AKV](/papers/riscv-qbs-akv-block-quant-kv.md) 则把 K/V 显式驻留在向量核旁的 banked SRAM 里，按计算方向供给列/行视图。

## 2026-12-01：直立近逻辑内存、智能体三层 KV，以及静态图上的同呼 KV 修复

[Upright DRAM on Logic](/papers/upright-dram-on-logic-memory-cubes.md) 把权重与 KV 的逐步读取映射到立在逻辑裸片上的 DRAM 立方体，并用通道就近映射压低片上对剖流量。[TokenSimV3](/papers/tokensimv3-agentic-serving-simulator.md) 把智能体工具暂停与父子同步接到 L1 GPU / L2 主机 DRAM / L3 共享存储的可编程 KV 层次，并在仿真里扫描 HBF 的读写调度。[Tree Speculative Decoding on ATOM+](/papers/tree-speculative-decoding-static-graph-npu.md) 在运行时拥有物理 KV 的静态图 NPU 上，用同一次固定形状调用完成树验证和水位修复。

## 2026-12-02：晶圆组播停顿、cHBM 岸线外带宽、端侧选块验证，以及沙箱 DRAM/CXL/SSD

[SparseWafer](/papers/sparsewafer-dynamic-sparse-prefill-wse.md) 说明 WSE 上稀疏 prefill 的时间由共享 KV 流的反压决定。[CASCADE](/papers/cascade-cost-aware-chbm-array.md) 把完整 decode 放到 cHBM 阵列上以绕开 GPU 岸线。[Glimpse](/papers/glimpse-edge-speculative-decoding.md) 用草稿注意力减少端侧验证的前缀 KV 装入。[Ambar](/papers/ambar-agentic-sandbox-memory.md) 则把智能体沙箱的空闲内存在本机 DRAM、CXL 与 SSD 之间调度。

# Citations

[1] [raw/articles/arch-study-30d-day-22.md](raw/articles/arch-study-30d-day-22.md) — 存储篇阶段总结（Day 22）
[2] [raw/articles/arch-study-30d-day-17.md](raw/articles/arch-study-30d-day-17.md) — DRAM（Day 17）
[3] [raw/articles/arch-study-30d-day-20.md](raw/articles/arch-study-30d-day-20.md) — SSD/NVMe（Day 20）
[4] [raw/articles/arch-study-30d-day-21.md](raw/articles/arch-study-30d-day-21.md) — NoC（Day 21）
[5] [arXiv:2609.13592](https://arxiv.org/pdf/2609.13592) — BOOST host+HBM CAP
[6] [arXiv:2609.15636](https://arxiv.org/pdf/2609.15636) — HBF 供给膝点
[7] [arXiv:2609.09643](https://arxiv.org/pdf/2609.09643) — UNISON
[8] [arXiv:2609.18675](https://arxiv.org/pdf/2609.18675) — HBFlex
[9] [arXiv:2609.17652](https://arxiv.org/pdf/2609.17652) — Fathom
[10] [arXiv:2609.19207](https://arxiv.org/pdf/2609.19207) — MeshKV
[11] [arXiv:2609.23816](https://arxiv.org/pdf/2609.23816) — SPLASH
[12] [arXiv:2609.29246](https://arxiv.org/pdf/2609.29246) — HBF-Sim
[13] [arXiv:2609.28870](https://arxiv.org/pdf/2609.28870) — Fancy Eviction
[14] [arXiv:2609.30854](https://arxiv.org/pdf/2609.30854) — KV Cache Memory Wall SoK
[15] [arXiv:2609.33184](https://arxiv.org/pdf/2609.33184) — SpecStream
[16] [arXiv:2609.34612](https://arxiv.org/pdf/2609.34612) — SPIMOE
[17] [arXiv:2609.32278](https://arxiv.org/pdf/2609.32278) — RR-Evict
[18] [arXiv:2609.36938](https://arxiv.org/pdf/2609.36938) — Janus
[19] [arXiv:2609.37626](https://arxiv.org/pdf/2609.37626) — SPLASH-layouts
[20] [arXiv:2609.39131](https://arxiv.org/pdf/2609.39131) — Characterizing HBF LLM Serving
[21] [arXiv:2610.08378](https://arxiv.org/abs/2610.08378) — Lachesis
[22] [arXiv:2610.13408](https://arxiv.org/abs/2610.13408) — Ember
[23] [arXiv:2610.18925](https://arxiv.org/abs/2610.18925) — CacheSmith
[24] [arXiv:2610.20354](https://arxiv.org/abs/2610.20354) — Grace–Blackwell UM
[25] [arXiv:2610.22863](https://arxiv.org/abs/2610.22863) — Agentic KV Residency (M365)
[26] [arXiv:2610.23503](https://arxiv.org/abs/2610.23503) — HBFSim (MBZUAI, RACS 2026)
[27] [arXiv:2610.33719](https://arxiv.org/abs/2610.33719) — ZipFusion
[28] [arXiv:2610.29820](https://arxiv.org/abs/2610.29820) — UlaCache
[29] [arXiv:2610.38355](https://arxiv.org/abs/2610.38355) — FlatCake
[30] [arXiv:2610.29544](https://arxiv.org/abs/2610.29544) — RISK-KV
[31] [arXiv:2610.28637](https://arxiv.org/abs/2610.28637) — KVLearn
[32] [arXiv:2610.39216](https://arxiv.org/abs/2610.39216) — PDScope
[33] [arXiv:2610.40000](https://arxiv.org/abs/2610.40000) — NORmal
[34] [arXiv:2610.41508](https://arxiv.org/abs/2610.41508) — HiState
[35] [arXiv:2611.03173](https://arxiv.org/abs/2611.03173) — PagedMoE
[36] [arXiv:2610.41160](https://arxiv.org/abs/2610.41160) — ARK
[37] [arXiv:2610.38228](https://arxiv.org/abs/2610.38228) — TIDE
[38] [arXiv:2611.02401](https://arxiv.org/abs/2611.02401) — PUD-LLM
[39] [arXiv:2611.00117](https://arxiv.org/abs/2611.00117) — AnchorKV
- [arXiv:2611.07707](https://arxiv.org/abs/2611.07707) — CAMP
- [arXiv:2611.11036](https://arxiv.org/abs/2611.11036) — When Is HBF Cost-Effective
- [arXiv:2611.13644](https://arxiv.org/abs/2611.13644) — Tri-Stack-PIM
- [arXiv:2611.13413](https://arxiv.org/abs/2611.13413) — SlackTier / Engram prefetch deadlines
- [arXiv:2611.14776](https://arxiv.org/abs/2611.14776) — SlipStream
- [arXiv:2611.15126](https://arxiv.org/abs/2611.15126) — Host-Tier KV on ATOM+
- [arXiv:2611.17097](https://arxiv.org/abs/2611.17097) — Optical Broadcast Memory
- [arXiv:2611.14848](https://arxiv.org/abs/2611.14848) — Tideway
- [arXiv:2611.14904](https://arxiv.org/abs/2611.14904) — SubGPU Pipelining
- [arXiv:2611.18859](https://arxiv.org/abs/2611.18859) — Exstill
- [arXiv:2611.18523](https://arxiv.org/abs/2611.18523) — LWS / Mutable Inference
- [arXiv:2611.22746](https://arxiv.org/abs/2611.22746) — LaFlash
- [arXiv:2611.21677](https://arxiv.org/abs/2611.21677) — Chimera
- [arXiv:2611.22280](https://arxiv.org/abs/2611.22280) — XM-Sparse
- [arXiv:2611.23878](https://arxiv.org/abs/2611.23878) — HETEROVLM
- [arXiv:2611.19279](https://arxiv.org/abs/2611.19279) — OptiDecode
- [arXiv:2611.21288](https://arxiv.org/abs/2611.21288) — GNoF
- [arXiv:2611.25112](https://arxiv.org/abs/2611.25112) — TripleKV
- [arXiv:2611.27701](https://arxiv.org/abs/2611.27701) — FOREST
- [arXiv:2611.26857](https://arxiv.org/abs/2611.26857) — CarrierKV
- [arXiv:2611.26086](https://arxiv.org/abs/2611.26086) — ScaleWire
- [arXiv:2611.29901](https://arxiv.org/abs/2611.29901) — Synapse
- [arXiv:2611.24458](https://arxiv.org/abs/2611.24458) — GPCPlace
- [arXiv:2611.30191](https://arxiv.org/abs/2611.30191) — ProtoBridge
- [arXiv:2611.30417](https://arxiv.org/abs/2611.30417) — ANOR
- [arXiv:2611.28625](https://arxiv.org/abs/2611.28625) — IndexerStage
- [arXiv:2611.32264](https://arxiv.org/abs/2611.32264) — Mayfly
- [arXiv:2611.33691](https://arxiv.org/abs/2611.33691) — L2C2
- [arXiv:2611.29497](https://arxiv.org/abs/2611.29497) — Gossamer
- [arXiv:2611.30216](https://arxiv.org/abs/2611.30216) — EdgeALM
- [arXiv:2611.19861](https://arxiv.org/abs/2611.19861) — HBF-EventLab
- [arXiv:2611.34615](https://arxiv.org/abs/2611.34615) — PipeAxes
- [arXiv:2611.31937](https://arxiv.org/abs/2611.31937) — RISC-V QBS / AKV
- [arXiv:2611.35524](https://arxiv.org/abs/2611.35524) — Upright DRAM on Logic
- [arXiv:2611.35704](https://arxiv.org/abs/2611.35704) — TokenSimV3
- [arXiv:2611.35587](https://arxiv.org/abs/2611.35587) — Tree Speculative Decoding on ATOM+
- [arXiv:2611.39931](https://arxiv.org/abs/2611.39931) — SparseWafer
- [arXiv:2611.40808](https://arxiv.org/abs/2611.40808) — CASCADE
- [arXiv:2611.39994](https://arxiv.org/abs/2611.39994) — Glimpse
- [arXiv:2611.35212](https://arxiv.org/abs/2611.35212) — Ambar
