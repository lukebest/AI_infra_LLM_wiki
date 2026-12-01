---
type: Concept
title: Disaggregated Inference
description: 解耦推理：attention/FFN 分离部署，独立扩展，batch 聚合
tags:
- inference
- serving-system
- moe
- disaggregated-inference
timestamp: '2026-12-01T00:00:00Z'
created: 2026-04-17
updated: 2026-12-01
sources:
- raw/papers/UlaCache_Unified_Logical_Sparse_KV_Serving_2026.pdf
- raw/papers/FlatCake_Flat_KVCache_Storage_2026.pdf
- raw/papers/GPU_WSE_Heterogeneity_Complementarity_2026.pdf
- raw/papers/AFORE_AFD_Expert_Reconfiguration_2026.pdf
- raw/articles/bojieli-ai-infra-book.md
- arXiv:2504.02263
- raw/articles/GTC 2026 – The Inference Kingdom Expands.md
- raw/papers/Understanding_Inference_Scaling_for_LLMs.pdf
- raw/papers/ReXpert_MoE_ReRAM_Near_Memory_Disaggregated_Serving_2026.pdf
- raw/papers/DASH_Dual_Path_HBF_MoE_LLM_Inference_2026.pdf
- raw/papers/HYDRA_Heterogeneous_Chiplet_DSE_Hybrid_LLM_2026.pdf
- raw/papers/CHIPSMORE_CIM_Chiplets_LLM_Inference_2026.pdf
- raw/papers/LEAP_IMC_NoC_LLM_Inference_2026.pdf
- raw/papers/Scaling_Inference_Prefill_High_Radix_Photonic_2026.pdf
- raw/papers/AInfer_PD_InPlace_Prefill_Decode_MoE_2026.pdf
- raw/papers/HeteroReason_FPGA_GPU_Speculative_Reasoning_2026.pdf
- raw/papers/Fengshui_Chiplet_Ecosystem_BASIC_Codesign_2026.pdf
- raw/papers/Composable_CXL_Memory_K8s_LLM_Serving_2026.pdf
- raw/papers/RoofLang_AI_Driven_LLM_Inference_Architecting_2026.pdf
- raw/papers/Dissecting_GPU_Utilization_LLM_Inference_Hopper_2026.pdf
- raw/papers/PDD_Cross_Datacenter_Prefill_Decode_Disaggregation_2026.pdf
- raw/papers/Trillion_Param_MoE_HBF_Memory_Provisioning_2026.pdf
- raw/papers/PipeSwift_Pipeline_Parallel_Agentic_Serving_2026.pdf
- raw/papers/Crossflow_PD_Elasticity_Agentic_2026.pdf
- raw/papers/EAServe_Encode_Aware_Disaggregated_MLLM_2026.pdf
- raw/papers/DynBranch_Speculative_Subgraph_Agentic_2026.pdf
- raw/papers/RREvict_Prefix_Cache_Eviction_Agentic_2026.pdf
- raw/papers/HAWK_GPU_NPU_Heterogeneous_KV_Transfer_2026.pdf
- raw/papers/NanoCP_Dynamic_Context_Parallelism_MoE_ASPLOS27.pdf
- raw/papers/MCF_Memory_Communication_Aware_Long_Context_2026.pdf
- raw/papers/DualPace_Decoupled_GPU_CPU_Decoding_2026.pdf
- raw/papers/KVLearn_Disagg_KV_Retention_2026.pdf
- raw/papers/ConfluxServe_Heterogeneous_PD_Parallelism_2026.pdf
- raw/papers/RISK-KV_Selective_KV_Reconstruction_2026.pdf
- raw/papers/ARK_KV_Path_Reservation_Disagg_Inference_2026.pdf
- raw/papers/FastAFD_When_Does_AFD_Pay_NVL72_2026.pdf
- raw/papers/NCCL_EP_Offload_MoE_Dispatch_DBO_2026.pdf
- raw/papers/Decode_Token_Parallelism_TKNP_2026.pdf
- raw/papers/ShadowPrefill_Per_Step_Model_Routing_2026.pdf
- raw/papers/TokenSimV3_Agentic_Serving_Simulator_2026.pdf
- raw/papers/PipeAxes_Pipeline_Compute_Comm_Granularity_2026.pdf
---

# Disaggregated Inference（解耦推理）

## 定义

将 Transformer 的不同模块（attention、FFN/MoE）部署在**不同硬件/节点**上，各自独立扩展和优化。核心思想：不同模块的资源瓶颈不同，解耦后可以针对性分配硬件。

## 动机

传统部署中，attention 和 FFN 共享同一 GPU，导致：
- **Attention（decode 阶段）**：memory-bound（需读全部 KV cache），但计算量低 → GPU 算力浪费
- **FFN（dense）**：compute-bound，batch 大时算力利用率高
- **FFN（MoE）**：sparse activation → 每个 expert 的 effective batch 小 → 变成 memory-bound

**矛盾**：同一 GPU 上，attention 需要内存带宽，MoE FFN 需要聚合 batch 提升算力利用率，两者互相牵制。

## 核心架构

```
Attention Nodes (M个)          Expert Nodes (N个)
┌──────────┐                  ┌──────────┐
│ Attn + KV│ ── M2N ──→      │ Expert 0 │
│ Cache    │                  │ Expert 1 │
│ (replica)│ ←── N2M ──      │ ...      │
└──────────┘                  └──────────┘
  Data Parallel                Expert Parallel
  独立扩展                     独立扩展
```

- **Attention nodes**：存储 KV cache，用 data parallelism 复制多份
- **Expert nodes**：每个 GPU 存一个 expert，用 expert parallelism 扩展
- **通信**：M2N（dispatch tokens）+ N2M（collect results）

## NVIDIA LPX 产品化（AFD）

NVIDIA 在 [Nvidia Groq 3 Lpx](/entities/nvidia-groq-3-lpx.md) 中将 AFD（Attention FFN Disaggregation）产品化：
- **GPU 运行 attention**（stateful，需要 HBM 存 KV cache）
- **LPU 运行 FFN/MoE expert**（stateless，确定性架构适配静态工作负载）
- Token routing 通过 Spectrum-X Ethernet scale-out fabric
- Ping-pong pipeline 掩盖通信延迟
- 这是 M2N 通信模式在 GPU+LPU 异构场景的具体实现

## 关键优势

1. **独立扩展**：attention 和 expert 各自选择 parallelism 策略
2. **异构部署**：attention 用 HBM 大的 GPU，expert 用 SRAM 快的 LPU
3. **Batch 聚合**：多个 attention replica 聚合请求 → expert 的 effective batch 增大 → MoE FFN 回到 compute-intensive
4. **资源利用率**：每种硬件只做自己擅长的事

## 核心技术挑战

### 1. Ping-Pong Pipeline
disaggregation 引入额外通信 → 需要用 pipeline 并行掩盖延迟。将 batch 分成 m 个 micro-batch，在 attention 和 expert 之间"乒乓"传递。

必要条件：
- Ta ≈ Te（计算时间匹配）
- Tc < Tf（通信 < 计算）
- m ≥ 2 × (1 + Tc/Tf)

### 2. M2N 通信
见 [M2N Communication](/concepts/m2n-communication.md)

### 3. 部署规划
给定模型 + workload + SLO → 自动确定 parallelism 策略、micro-batch 数、硬件配置。优化目标：throughput per dollar。

## 与其他解耦方案的关系

| 方案 | 解耦维度 | 通信模式 | 目标 |
|------|----------|----------|------|
| **Disaggregated Attn/FFN** | 模块层 | M2N/N2M | MoE 推理效率 |
| **Disaggregated Prefill/Decode** | 阶段层 | KV transfer | 降低 TTFT/TPOT |
| **Pool-based KV** | 内存层 | KV routing | KV cache 管理 |
| **3DLS 物理隔离** | 封装垂直维 | 垂直 KVT + 侧向 AR | 去掉共享 D2D 争用 |
| **HYDRA 封装内 PD×算子** | 封装内 chiplet | NoI mesh | hybrid Transformer–Mamba serving |
| **CHIPSMORE 层流水共享权重** | 封装内 CT cluster | IPCN mesh + UCIe | base/LoRA 多请求，不复制 RRAM 权重 |
| **LEAP-D 片上 PD 解耦** | 同片 prefill/decode 宏区 | mesh INC + KV 区传 | IMC 留 prefill；decode 扩 scratchpad |
| **AInfer-PD 同池复用** | 同设备 P/D 并发（非第二池） | turnstile 排交叉集体 + DeepEP 相位私有态 | 共享权重/KV；防 ADP/ATP 进度环 |
| **光学 scale-up × PD DES** | 解耦 prefill/decode worker | 4× SU BW / 1152 pod | TTFT↓ 但 decode 饱和可抬 TPOT |
| **PipeSwift 共置 PP（JCT）** | 阶段共置 + 管线并行 | stage P2P + MTP | agentic **completion time**，非 token SLO |
| **Crossflow 弹性 P/D 边界** | 同集群相位池 | decode 租约本地 prefill | 吞吐 geomean +16.2–17.4%；高负载最高 +43.4% |
| **书 Ch.9 PD / AF** | 阶段池 / 层内算子池 | KV 整份交接；逐层激活 | 异构配比；同构常先分块 prefill |

## 与 Luke 研究的关联

- **Scale-up fabric**：disaggregation 意味着跨节点的高频通信，是 scale-up fabric 的核心场景
- **可重构网络**：不同模型、不同 expert 数量 → M:N 比例变化 → 需要动态适配
- **MoE 路由**：expert 的稀疏激活 + disaggregation = 通信模式高度动态

## 开放问题

1. Attention/FFN 解耦是否适用于 dense model？还是仅限 MoE？
2. Prefill/Decode 解耦 + Attn/FFN 解耦能否叠加？
3. 光交换/可重构网络能否简化 M2N 的复杂性？

## 实证支持

[Understanding Inference Scaling For Llms](/papers/understanding-inference-scaling-for-llms.md) 通过 8B-671B 模型的系统实验为 prefill/decode 解耦提供了实证基础：
- Prefill 是 compute-bound（低 HBM BW util），Decode 是 bandwidth-bound（高 HBM BW saturation）
- Reasoning >99% wall-clock 在 decode → 硬件应物理解耦
- [Prefill Decode Divergence](/concepts/prefill-decode-divergence.md) 量化了两阶段的正交资源需求

## 相关页面

- [RoofLang](/papers/rooflang-ai-driven-llm-inference-architecting.md) — 仿真搜索并行/放置；V4 紧凑 KV 带来 3.5–39.5× 峰值 decode（相对对照模型）
- [Dissecting Hopper Utilization](/papers/dissecting-gpu-utilization-llm-inference-hopper.md) — 测量侧：抬高 decode M（packing / persistent）与 PD 同属抬利用率杠杆

- [Megascale Infer 2504.02263](/papers/megascale-infer-2504.02263.md) — 首个大规模 disaggregated expert parallelism 系统
- [FlashMoE Kernel](/concepts/flashmoe-kernel.md) — 单节点 EP megakernel（与 disagg 正交，可叠在 expert 侧）
- [MegaMoE Kernel](/concepts/megamoe-kernel.md) — DeepSeek wave EP overlap
- [M2N Communication](/concepts/m2n-communication.md) — disaggregation 产生的通信模式
- [Heterogeneous Inference](/concepts/heterogeneous-inference.md) — GPU + LPU 异构推理
- [Nvidia Groq 3 Lpx](/entities/nvidia-groq-3-lpx.md) — LPX 产品化 AFD
- [Prefill Decode Divergence](/concepts/prefill-decode-divergence.md) — Prefill vs Decode 的资源特性分歧
- [Understanding Inference Scaling For Llms](/papers/understanding-inference-scaling-for-llms.md) — 系统性推理 scaling 瓶颈分析
- [PRESERVE Prefetch](/papers/preserve-prefetch-weights-kv-cache.md) — 分布式 serving 中权重/KV HBM→L2 prefetch
- [HCache State Restoration](/papers/hcache-fast-state-restoration.md) — 会话状态快速恢复（隐藏激活）
- [FlexInfer Offloading](/papers/flexinfer-on-device-llm-offloading.md) — 端侧预算自适应 offload
- [SuperInfer Superchips](/papers/superinfer-slo-aware-rotary-scheduling.md) — GH200 NVLink-C2C 上 SLO-aware KV 调度
- [3DLS](/papers/3dls-3d-logic-stacked-disaggregated-llm-serving.md) — chiplet 上 PD+TP 的 KVT/AR 物理隔离（IEEE CAL 2026）
- [ReXpert](/papers/rexpert-reram-nmc-disaggregated-moe.md) — 驻留 ReRAM FFN 池 + 有界组播；iso-compute vs H20 **9.5×** FFN 延迟
- [DASH](/papers/dash-dual-path-hbf-moe-inference.md) — 不拆模块池，拆 HBF→GPU 的 Direct/Relay 投递
- [HYDRA](/papers/hydra-heterogeneous-chiplet-dse-hybrid-llm.md) — 封装内 prefill/decode × Attention/Mamba chiplet 拆分，不是机柜 AFD
- [ThAME](/papers/thame-3d-memory-enabled-heterogeneous-moe.md) — 同包内 host / DRAM-PNM attn / FeFET expert
- [CHIPSMORE](/papers/chipsmore-cim-chiplets-llm-inference.md) — CIM chiplet 层流水多请求共享权重 + 分层 KV；不是机柜 AFD
- [LEAP](/papers/leap-imc-noc-llm-inference.md) — 片上 IMC-NoC 的 LEAP-D PD 解耦；vs H100 1.52× 吞吐 / 24.91× 能效（仿真）
- [AInfer-PD](/papers/ainfer-pd-inplace-prefill-decode-moe.md) — 同池 P/D 复用的集体/DeepEP 隔离；vs Normal −7.1–22.5%、vs SGLang −24.8–32.9%
- [Photonic Prefill](/papers/scaling-inference-prefill-photonic.md) — 光学扩大 scale-up pod 后对 PD 解耦 serving 的 TTFT/TPOT 传导（DES）
- [Fengshui](/papers/fengshui-chiplet-ecosystem-basic-codesign.md) — 算子级 BASIC/chiplet 池；与相位拆分互补的 die 经济学
- [Composable CXL](/papers/composable-cxl-memory-k8s-llm-serving.md) — **内存**解耦共享 KV（非 P/D 池）；跨节点 prefix TTFT 5.5–36.6×
- [AI Infra Book Ch.9](/analyses/ai-infra-book/ch09-distributed-inference.md) — PD/AF 预算与配比
- [PDD](/papers/pdd-cross-datacenter-prefill-decode-disaggregation.md) — **跨 DC** Prefill+RelayDecode+MainDecode；H100×H200 BCR 最高 **+37.5%**（面向 agentic TTFT）
- [Trillion MoE in a Box](/papers/trillion-param-moe-hbf-memory-provisioning.md) — 对照：低并发 **单节点** HBF 一体机，不是机柜 PD 池
- [UNISON](/papers/unison-near-memory-scheduler-llm-agents.md) — 会话级 KV 近存调度（与 PD 池正交）
- [PipeSwift](/papers/pipeswift-pipeline-parallel-agentic-serving.md) — **JCT 目标下复活 PP+MTP**；vs SGLang EP **1.21–1.45×**、vs PD-disagg **1.14–1.54×**（agentic 轨迹）
- [Ask the Tool](/papers/ask-tool-progress-agent-kv-serving.md) — 工具等待期 **progress→KV keep/evict/prefetch**；p90 TTFT after tool vs LRU **−20.7%/−20.8%**

## 书 Ch.9：配比与交接预算（2026-09）

李博杰教材把解耦写成可算的配比，而不是「一定更快」：[Ch.9](/analyses/ai-infra-book/ch09-distributed-inference.md)。

- 稳定：\(\lambda d_r < n_r\)；共置 \(\mu=N/(d_P+d_D)\)。4×A100+4×H20、8K/1025、Qwen3-8B：共置 **3.02 req/s**，到达 3.5 时持续积压。
- **同构 8×A100** 整数划分 PD 上限 2.83 < 共置 3.05；分离换的是排队隔离。分块 prefill 理想捎带可到 4.50——同构通常先分块。
- **异构** A100×4 做 P、H20×4 做 D：4.55 req/s（**1.51×** 共置）。角色对调 2.22。H20 算力弱、带宽约 2× A100，适合 D。
- KV 交接：GQA 8K = 1.125 GiB @ 25 GB/s → **48.3 ms**；紧凑 MLA 549 MiB → 23.0 ms。\(\mu_{PD}=\min(\mu_P,\mu_D,B_{\mathrm{net}}/V_{KV})\)。无前缀复用时经共享池中转多搬一次、多等 48.3 ms，应直传。
- AF / 专家分离每层 dispatch+combine；稠密逐层 72×8 KiB 由**启动**主导（0.384 ms）。专家复用交点：AVX ~72 行、AMX ~689 行才值得搬权重上 GPU。

## FPGA–GPU 步级解耦投机推理（2026-09-28）

[HeteroReason](/papers/heteroreason-fpga-gpu-speculative-reasoning.md) 把 LRM 的 draft 卸到 FPGA、PRM/target 留在 GPU，并在 FPGA 本地做 prefill–decode 解耦 + step-ahead 管线；相对同构 GPU 延迟 **1.01×–1.42×**、能效 **1.25×–1.57×**（MICRO’26）。


## EPD Encode 控制点与 Agentic 分支投机（2026-09-29）

[EAServe](/papers/easerve-encode-aware-disaggregated-mllm.md)（PACT’26）把 MLLM 的 **Encode** 做成 EPD 管线控制点（微批 + 共驻 prefill offload + SM 分区 + HAS），moderate 档 goodput 相对 Dynamo / vLLM 最高 **4.3× / 1.7×**；A100 上 LLaVA-34B 达 **4.91 req/s**（vs EPDServe 4.86×）。[DynBranch](/papers/dynbranch-speculative-subgraph-agentic.md) 不改 P/D 池拓扑，而在 model-API 边界对 agentic **分支决议窗口**做可寻址投机子图与跨请求复用（32B@4×H200 vs 最强基线延迟最高 **−32%**）。

[RR-Evict](/papers/rrevict-prefix-cache-eviction-agentic.md) 在 **1P3D** PD 解耦编码 agent（Qwen3-8B / SWE-bench @ H100）上验证：轮转尾块淘汰相对 LRU 改善尾部 TTFT / 未缓存 token（对话共置工况摘要最高 **−75.4% / −65.7%**），说明 prefix-cache 策略与 P/D 池拓扑正交。


## 运行时并行布局与 SSD 稀疏 KV（2026-10-01）

[SPLASH-layouts](/papers/splash-switching-parallel-layouts-attention.md) 在不停机条件下热切换 TP/DP-attention/CP/DOP，相对固定布局吞吐 **1.3–1.73×**（GLM-5.3@B200），把「并行布局」做成与 P/D 池拓扑正交的服务旋钮。[Janus](/papers/janus-agentic-ssd-sparse-kv.md) 针对 agent append-prefill 的稀疏 KV SSD 路径，TTFT 最高 **1.57–3.69×**。

## AFD 放大专家不均与微批级重配（2026-10-06）

[AFORE](/papers/afore-afd-expert-reconfiguration.md)：AFD 把 FFN 变成独立流水级后，偏斜路由吞吐损失从单体 **−11.9%** 放大到 **−20.1%**。AFORE 利用"下一微批路由在 FFN 前可见"与"前序在飞微批构成迁移窗口"，用 NVLink p2p 复制热专家：GLM-4.5-Air 110B（2×8 A100）吞吐 **+10.1–17.6%**、P95 ITL **−7.1–9.5%**（vs 最强基线），迁移 **0.45–0.50 ms** 全被 **~2 ms** 前瞻窗口隐藏。是 [MegaScale-Infer](/papers/megascale-infer-2504.02263.md) 式 AFD 的动态负载补丁，与 [M2N Communication](/concepts/m2n-communication.md) 相关。

## 2026-10-19 补充：PD 分离下 prefill 侧远端 KV 层

[Remote KV Tier for PCP Prefill](/papers/remote-kv-tier-context-parallel-prefill.md)：上下文并行 prefill 锁步执行，任一 rank 加载卡顿会拖住全部 rank；同步加载使命中密集流成为 ρ≈1.13 的不稳定队列（GPU 仅 7% 忙）。按 rank 拆分远端实例 + 异步加载后，五节点 PD 部署通过 SLA。另见 [PagedAttention / vLLM](/concepts/pagedattention-vllm.md)。

## 2026-10-20 补充：agentic 会话 KV 驻留与跨部署放置
- [Agentic KV Residency](/papers/agentic-kv-residency-m365-production.md)（Microsoft M365 生产 trace）：同部署连续调用复用 **88.9%**，同区域换部署后 **29.0%**；KV 视作部署本地时首触重算下限 **5.4% → 20.2%**。PD 分离之外，会话路由要带部署亲和，或者支持 KV 复制/迁移 [26]。

## 2026-10-21 补充：PD 分离搬进同一 GPU-HBM 引擎
- [DuoPD](/papers/duopd-hybrid-gpu-pnm-pd-disaggregation.md)：decode 整体交给 HBM4 逻辑 die 上的 PNM，GPU 并发做 prefill，TSV 层分时共享带宽；端到端吞吐比常规 PD 分离最高 **2.23×**，SM 切分则必须在 TTFT 与 TPOT 之间二选一。
- [KVCompass](/papers/kvcompass-internet-scale-prefix-cache-discovery.md)：跨地域前缀 KV 发现与转发，P99 TTFT 降 **1.3–14×**。


## 2026-11-05 补充：解耦 KV 大象流路径预留
[ARK](/papers/ark-kv-path-reservation-disagg.md) 在端主机为 PD 解耦的 KV 转移做分布式 spine 预留（选 source port 对齐 ECMP hash），不改交换机：QPS=25 时 mean/P95 FCT **−27.3%/−34.0%**，mean TTFT 最高 **−12.9%**。

## 2026-11-03 补充：学习式保留与算子级共执行

[KVLearn](/papers/kvlearn-disagg-kv-retention.md) 把解耦 miss 的重算+传输代价写进 keep/admit（TTFT 最高 **−56%/−38%/−33%**，跨节点传输最高 **−53%**）。[ConfluxServe](/papers/confluxserve-heterogeneous-pd-parallelism.md) 走同实例算子级异构共执行，生产 goodput **1.26–1.62×**。[RISK-KV](/papers/risk-kv-selective-reconstruction.md) 降低迁移/恢复时的历史 KV 体积（省略 **18.2–33.3%**）。

## 2026-11-02 补充：稀疏/扁平 KV 与 GPU–WSE PD
[UlaCache](/papers/ulacache-unified-logical-sparse-kv-serving.md) 在 DP/TP 下拆分历史 KV 存储角色（统一逻辑地址）。[FlatCake](/papers/flatcake-flat-kvcache-storage.md) 把会话 KV 在 DRAM/SSD 对等放置，服务侧命中率在负载下仍 **94%+**。[GPU–WSE Complementarity](/papers/gpu-wse-heterogeneity-complementarity.md) 用 PD 解耦验证：GPU 偏 prefill、WSE decode 微秒级，模型 PD 中位误差 **8.2%**。

## 2026-11-06 补充：大规模 decode 域的静态 OCS
[Workload-Static OCS Decode](/papers/workload-static-ocs-llm-inference-decode.md) 面向 576 加速器 scale-up decode：电路按部署一次配置，配合并行与集体日程，相对过订阅 EPS 抬高每用户交互性与系统能效。


## 2026-11-10：独立优化 P/D 与 P/D+AFD

[SiliconForge](/papers/siliconforge-should-you-split-decode.md) 把服务分解（是否再拆 decode attention/FFN）与硬件指派做成两个独立轴，在 **128 kW** 预算下分别优化映射与池大小。主比较里 SLO goodput/kW 未见稳健的部署级 AFD 优势，多数名义结果偏向 P/D；单类上加 A/FFN 边界的变动为 **−10.4% 到 +8.1%**（Fig 4）。KV-heavy 且共置专家池跨多个小 scale-up 域时 AFD 有名义领先。提前锁定硬件的中位归一化 goodput 损失约 **36%**，同硬件重优化映射/池后约 **9%**。



## 2026-11-11：NVL72 上实测 AFD vs wide EP

[FastAFD](/papers/fastafd-attention-ffn-disaggregation-nvl72.md) 在 GB200 NVL72 上把调优过的 AFD 对照每负载调优的 vLLM wide EP。标准 decode 全 GPU 计入的 Sall：Qwen3-235B 最高 **1.17×**（16K），Qwen3.5 最高 **1.16×**（4K），MiniMax-M2.5 **1.00–1.02×**。加速比拆成 batch gain、overlap gain 与 disaggregation cost；只吃 colocated 画像的模型均值误差 **2.9%**。[NCCL-EP dispatch offload](/papers/nccl-ep-moe-dispatch-offload-dbo.md) 则在 2P2D 解耦服务的 decode 侧，把 DBO 里 dispatch send 的占用提前释放，中位 TPOT 相对默认 GDAKI **−15–25%**。


## 2026-11-12：智能体负载下的在线 PD 与可迁移 KV

[Evolving Infra](/papers/evolving-infra-agent-adaptive-llm-serving.md) 把节点的计算角色与 KV 管理拆开：对称引擎就地切换 P/D，共享 host-memory KV 池让其他节点可读切换节点上的 KV。在最多 256×GB300 上服务 GLM-5.2 / Kimi K2.6 的智能体负载，相对 Dynamo v1.5.1 均值 E2E 最高 **4.12×**、P95 TTFT 最高 **13.92×**；相切换平均 **6.2 s**，Dynamo 重启动平均 **754 s**。


## 2026-11-13：decode 池内的权重–注意力拆分

[TKNP](/papers/decode-token-parallelism-tknp.md) 在已经 PD 解耦的 decode 池里，再把一份权重按层块放在各节点，注意力按请求留在本地 KV。Llama 3.1 405B 上相对 DCP 完成吞吐最高 **1.7×**，相对 DP 最高 **2.06×**（最多 64 张 H100）。


## 2026-11-16：PD 解耦上收割空隙会改写能量账

[ShadowPrefill](/papers/shadowprefill-per-step-model-routing.md) 把影子 prefill 接到 PD 解耦集群：共置部署上每请求能量只升 **0.4%**，因为影子搭在本来就要跑的迭代上；解耦之后影子会唤醒本来空闲的 prefill GPU，能量升高 **11.5%**。


2026-11-20：[KIWI](/papers/kiwi-reverse-offload-gpu-initiated.md) 把 KIWI-EP 接到 vLLM 的 decode 侧，prefill 仍用 MORI-EP；在 GLM-5.3、PD 解耦的多节点部署上，八节点 TPOT 最高降低 29%。

## 2026-11-30：流水线并行把 KV 留在 stage 本地，只传压缩激活

[PipeAxes](/papers/pipeaxes-pipeline-compute-comm-granularity.md) 在 PCIe A800 与跨节点 RTX 4090 / 3090 上用流水线并行服务长上下文：各 stage 本地保留 KV，边界激活用 Hadamard-INT4 按独立行组经 TCP 传输。实现于 vLLM v0.23.0。四阶段 MoE、250 Mbps 上，SLO 合格率相对校准 Revisit-PP 为 23.3×、相对 Fixed-4096+Express 为 4.44×；混合 64K 负载上短请求 p95 TTFT 从原生 vLLM 的 129.8 s 到 512 ms。

## 2026-12-01：用全栈仿真扫描 P/D 与 AF 解耦，以及智能体多层 KV

[TokenSimV3](/papers/tokensimv3-agentic-serving-simulator.md) 在生产 GB200/GB300 上把多节点智能体吞吐误差落到 7.1%–9.9%，并用来扫描 P/D 配比和抗抖动的 Attention–FFN 解耦。8×B200 上可编程 KV 相对被动 LRU 最高把吞吐提高 41.1%；AF 在抖动和 1% 织物重试下把合格 goodput 恢复 27.1×。这些策略数字来自已校准仿真器上的探索。

# Citations

[1] [arXiv:2504.02263](arXiv:2504.02263)
[2] [raw/articles/GTC 2026 – The Inference Kingdom Expands.md](raw/articles/GTC 2026 – The Inference Kingdom Expands.md)
[3] [raw/papers/Understanding_Inference_Scaling_for_LLMs.pdf](raw/papers/Understanding_Inference_Scaling_for_LLMs.pdf)
[4] [raw/papers/3DLS_3D_Logic_Stacked_Disaggregated_LLM_Serving_2026.pdf](raw/papers/3DLS_3D_Logic_Stacked_Disaggregated_LLM_Serving_2026.pdf) — 3DLS 物理隔离
[5] [raw/papers/ReXpert_MoE_ReRAM_Near_Memory_Disaggregated_Serving_2026.pdf](raw/papers/ReXpert_MoE_ReRAM_Near_Memory_Disaggregated_Serving_2026.pdf) — ReXpert 驻留 FFN 池
[6] [raw/papers/DASH_Dual_Path_HBF_MoE_LLM_Inference_2026.pdf](raw/papers/DASH_Dual_Path_HBF_MoE_LLM_Inference_2026.pdf) — DASH HBF 双路径
[7] [raw/papers/HYDRA_Heterogeneous_Chiplet_DSE_Hybrid_LLM_2026.pdf](raw/papers/HYDRA_Heterogeneous_Chiplet_DSE_Hybrid_LLM_2026.pdf) — HYDRA 封装内 hybrid serving DSE
[8] [raw/papers/Scaling_Inference_Prefill_High_Radix_Photonic_2026.pdf](raw/papers/Scaling_Inference_Prefill_High_Radix_Photonic_2026.pdf) — 光学 prefill × PD DES
[9] [raw/papers/AInfer_PD_InPlace_Prefill_Decode_MoE_2026.pdf](raw/papers/AInfer_PD_InPlace_Prefill_Decode_MoE_2026.pdf) — AInfer-PD 同池复用
[10] [raw/papers/Fengshui_Chiplet_Ecosystem_BASIC_Codesign_2026.pdf](raw/papers/Fengshui_Chiplet_Ecosystem_BASIC_Codesign_2026.pdf) — Fengshui
[11] [raw/papers/Composable_CXL_Memory_K8s_LLM_Serving_2026.pdf](raw/papers/Composable_CXL_Memory_K8s_LLM_Serving_2026.pdf) — Composable CXL serving
[12] [Ch.9 分布式推理](https://github.com/bojieli/ai-infra-book/blob/main/manuscripts/09-分布式推理.md) — 李博杰《AI Infra》
[13] [AI-Infra-Book.pdf](https://github.com/bojieli/ai-infra-book/releases/latest/download/AI-Infra-Book.pdf)
[14] [arXiv:2609.13161](https://arxiv.org/pdf/2609.13161) — PDD 跨 DC PD
[15] [arXiv:2609.15636](https://arxiv.org/pdf/2609.15636) — Trillion MoE HBF 供给
[16] [arXiv:2609.09643](https://arxiv.org/pdf/2609.09643) — UNISON agent KV 近存调度
[17] [arXiv:2609.16491](https://arxiv.org/pdf/2609.16491) — PipeSwift agentic PP serving
[18] [arXiv:2609.18849](https://arxiv.org/pdf/2609.18849) — Ask the Tool progress-aware KV
[19] [arXiv:2609.28717](https://arxiv.org/pdf/2609.28717) — HeteroReason
[20] [arXiv:2609.31551](https://arxiv.org/pdf/2609.31551) — EAServe EPD
[21] [arXiv:2609.31047](https://arxiv.org/pdf/2609.31047) — DynBranch
[21] [arXiv:2609.32278](https://arxiv.org/pdf/2609.32278) — RR-Evict
[22] [arXiv:2609.37626](https://arxiv.org/pdf/2609.37626) — SPLASH-layouts
[23] [arXiv:2609.36938](https://arxiv.org/pdf/2609.36938) — Janus
[24] [arXiv:2610.03203](https://arxiv.org/pdf/2610.03203) — AFORE
[25] [arXiv:2610.21500](https://arxiv.org/abs/2610.21500) — Remote KV tier for PCP prefill
[26] [arXiv:2610.22863](https://arxiv.org/abs/2610.22863) — Agentic KV Residency (M365)
- [arXiv:2610.26131](https://arxiv.org/abs/2610.26131) — DuoPD
- [arXiv:2610.24179](https://arxiv.org/abs/2610.24179) — KVCompass
- [arXiv:2610.34731](https://arxiv.org/abs/2610.34731) — MCF
- [arXiv:2610.33501](https://arxiv.org/abs/2610.33501) — DualPace
- [arXiv:2610.29820](https://arxiv.org/abs/2610.29820) — UlaCache
- [arXiv:2610.38355](https://arxiv.org/abs/2610.38355) — FlatCake
- [arXiv:2610.39222](https://arxiv.org/abs/2610.39222) — GPU–WSE Complementarity
- [arXiv:2610.28637](https://arxiv.org/abs/2610.28637) — KVLearn
- [arXiv:2610.37810](https://arxiv.org/abs/2610.37810) — ConfluxServe
- [arXiv:2610.29544](https://arxiv.org/abs/2610.29544) — RISK-KV
- [arXiv:2611.08299](https://arxiv.org/abs/2611.08299) — SiliconForge / Should You Split Decode
- [arXiv:2611.07149](https://arxiv.org/abs/2611.07149) — FastAFD
- [arXiv:2611.12362](https://arxiv.org/abs/2611.12362) — NCCL-EP dispatch offload
- [arXiv:2611.12304](https://arxiv.org/abs/2611.12304) — Evolving Infra
- [arXiv:2611.13293](https://arxiv.org/abs/2611.13293) — Decode Token Parallelism (TKNP)
- [arXiv:2611.13176](https://arxiv.org/abs/2611.13176) — SHADOWPREFILL
- [arXiv:2611.23848](https://arxiv.org/abs/2611.23848) — KIWI
- [arXiv:2611.34615](https://arxiv.org/abs/2611.34615) — PipeAxes
- [arXiv:2611.35704](https://arxiv.org/abs/2611.35704) — TokenSimV3
