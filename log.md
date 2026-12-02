# Bundle Update Log

## 2026-12-02

### Enrich: SparseWafer / CASCADE / Glimpse / Ambar（论文早报）
- 新增 Paper：[SparseWafer](papers/sparsewafer-dynamic-sparse-prefill-wse.md)（2611.39931）、[CASCADE](papers/cascade-cost-aware-chbm-array.md)（2611.40808）、[Glimpse](papers/glimpse-edge-speculative-decoding.md)（2611.39994，HPCA 2027）、[Ambar](papers/ambar-agentic-sandbox-memory.md)（2611.35212）
- Raw：四份 stub + PDF 入 raw/papers/；更新 papers/index.md、raw/papers/index.md
- Concepts：补 [waferllm-system](concepts/waferllm-system.md)、[network-on-wafer](concepts/network-on-wafer.md)、[dram-memory-system](concepts/dram-memory-system.md)、[3d-stacked-ai-chip](concepts/3d-stacked-ai-chip.md)、[dspark-speculative-decoding](concepts/dspark-speculative-decoding.md)、[cxl-tiered-memory](concepts/cxl-tiered-memory.md)、[dsec-sandbox](concepts/dsec-sandbox.md)、[end-to-end-memory-data-path](concepts/end-to-end-memory-data-path.md)
- SCHEMA taxonomy 无新标签
- 来源：2026-12-02 AI Infra 论文早报（周二 12-01 新公告已切换；本轮消化其中的 SparseWafer、CASCADE、Glimpse，以及上轮优先、主科跨到智能体沙箱内存路径的 Ambar。上轮优先的 Barter、Mind the Gap / Headway、ROSS 仍挂）
- **下轮优先**：Headway / Mind the Gap（2611.36722，Meta，流水线并行服务消泡）；Barter（2611.36233，工具交错服务里用工作流进度交换 KV 驻留）；TAMER（2611.40457，HBF 无硬件 FTL 的运行时磨损均衡，写放大至多 1.01、寿命 8.5×–123.1×）；Tetris（2611.38943，HPCA 2027，GPU–PIM 上可组合测试时扩展）。周二还记下但未深挖：Let2Gain（2611.40538，2.5D 芯粒上用 2T Gain-Cell 替换 SRAM 缓存）；HBFWeave（2611.39751，DRAM–HBF 混合服务稀疏 KV，相对纯 HBF 平均吞吐 2.65×）；Rogue（2611.40809，流式 CGRA 近似激活函数）；LogPIM（2611.40272，CAL，HBM PIM 对数算术）；Lattice（2611.41132，闪存内处理）；Reducing Memory Traffic in FP4 LLM Training（2611.39032）。更早仍挂：ROSS（2611.34978）、FlexEngram（2611.37738）、Presage（2611.36851）、GPUFREELINSCALELLM（2611.37426）、What Is Reconfiguration Delay（2611.34955）、ChipArc（2611.37679）、QiMeng-TheoremV（2611.36857）、RankCast（2611.33542）、GPS（2611.33859）、Libtt（2611.34273）、Any-Rate（2611.34402）。

## 2026-12-01

### Enrich: Upright DRAM on Logic / NoP Generator / TokenSimV3 / Tree SD on ATOM+（论文早报）
- 新增 Paper：[Upright DRAM on Logic](papers/upright-dram-on-logic-memory-cubes.md)（2611.35524）、[NoP Generator](papers/nop-generator-chiplet-package-codesign.md)（2611.37169）、[TokenSimV3](papers/tokensimv3-agentic-serving-simulator.md)（2611.35704）、[Tree Speculative Decoding on ATOM+](papers/tree-speculative-decoding-static-graph-npu.md)（2611.35587）
- Raw：四份 stub + PDF 入 raw/papers/；更新 papers/index.md、raw/papers/index.md
- Concepts：补 [3d-stacking-technologies](concepts/3d-stacking-technologies.md)、[3d-stacked-ai-chip](concepts/3d-stacked-ai-chip.md)、[dram-memory-system](concepts/dram-memory-system.md)、[end-to-end-memory-data-path](concepts/end-to-end-memory-data-path.md)、[interconnection-network-design-space](concepts/interconnection-network-design-space.md)、[disaggregated-inference](concepts/disaggregated-inference.md)、[ssd-nvme-storage-system](concepts/ssd-nvme-storage-system.md)、[dspark-speculative-decoding](concepts/dspark-speculative-decoding.md)
- SCHEMA taxonomy 无新标签
- 来源：2026-12-01 AI Infra 论文早报（周一 11-30 新公告已切换；本轮消化其中的 Upright DRAM、NoP Generator、TokenSimV3，以及跨列到 cs.AR、主科为 cs.DC 的 ATOM+ 树形投机解码。上轮优先的 RankCast、GPS、Libtt、Any-Rate 仍挂）
- **下轮优先**：Barter（2611.36233，工具交错服务里用工作流进度交换 KV 驻留）；Mind the Gap（2611.36722，流水线并行服务消泡）；Ambar（2611.35212，智能体沙箱内存管理）；ROSS（2611.34978，双平面 LLM 服务仿真）。周一还记下但未深挖：FlexEngram（2611.37738，分层 CXL 上扩展 Engram，平均 decode 只比 VanillaEngram 高 3.15%）；Presage（2611.36851）；GPUFREELINSCALELLM（2611.37426）；What Is Reconfiguration Delay（2611.34955，光子交换的端到端重配时延）；ChipArc（2611.37679）；QiMeng-TheoremV（2611.36857）。更早仍挂：RankCast（2611.33542）、GPS（2611.33859，HPCA 2027 预取器选择）、Libtt（2611.34273，Tenstorrent 编译器/运行时）、Any-Rate（2611.34402）、模拟存内计算扩散语言模型（2611.32223，DATE 2027）、RePrism（2611.32545）、RankServe（2611.31869）、TokenJoule（2611.31509）、FlashQLA（2611.32039）、Pudding（2611.30446）、HLWalk（2611.30505）、GC-MoE K3（2611.30542）。

## 2026-11-30

### Enrich: HBF-EventLab / MixMoMo / PipeAxes / RISC-V QBS·AKV（论文早报）
- 新增 Paper：[HBF-EventLab](papers/hbf-eventlab-ocp-hbf-simulator.md)（2611.19861）、[MixMoMo](papers/mixmomo-mobile-gpu-npu-moe.md)（2611.33981）、[PipeAxes](papers/pipeaxes-pipeline-compute-comm-granularity.md)（2611.34615）、[RISC-V QBS / AKV](papers/riscv-qbs-akv-block-quant-kv.md)（2611.31937）
- Raw：四份 stub + PDF 入 raw/papers/；更新 papers/index.md、raw/papers/index.md
- Concepts：补 [end-to-end-memory-data-path](concepts/end-to-end-memory-data-path.md)、[ssd-nvme-storage-system](concepts/ssd-nvme-storage-system.md)、[heterogeneous-inference](concepts/heterogeneous-inference.md)、[numeric-formats-ai-hardware](concepts/numeric-formats-ai-hardware.md)、[prefill-decode-divergence](concepts/prefill-decode-divergence.md)、[disaggregated-inference](concepts/disaggregated-inference.md)
- SCHEMA taxonomy 无新标签
- 来源：2026-11-30 AI Infra 论文早报（周一列表仍停在 Thursday 26 November 2026，无新于 11-27 的公告；本轮消化上轮优先的 HBF-EventLab、MixMoMo、PipeAxes、RISC-V 块量化矩阵乘与 KV 驻留）
- **下轮优先**：RankCast（2611.33542）、GPS（2611.33859，HPCA 2027 预取器选择）、Libtt（2611.34273，Tenstorrent 编译器/运行时）、Any-Rate（2611.34402）。更早仍挂：模拟存内计算扩散语言模型（2611.32223，DATE 2027）、RePrism（2611.32545）、RankServe（2611.31869）、TokenJoule（2611.31509）、FlashQLA（2611.32039）、Pudding（2611.30446）、HLWalk（2611.30505）、GC-MoE K3（2611.30542）、BitPrefill（2611.26657）、3D-NAND-CIM（2611.27479）、Contexture（2611.26980）、Weave（2611.27765，与已有 2609.21483 Weave 不是同一篇）、VQACC（2611.27561）、PIVOT（2611.27010）、Twindex（2611.25078）、TideCache（2611.26619）、Aggron（2611.26435）、Callo（2611.18459）、FlashX（2611.25580）、Splice-Core（2611.25617）、CAIMS（2611.25141）、Towards Scale-Up Networking（2611.26156）、DexAttention（2611.23512）、BubbleTea（2611.24496）、LazyWeights（2611.17108）

## 2026-11-27

### Enrich: L2C2 / Gossamer / EdgeALM / ISTS（论文早报）
- 新增 Paper：[L2C2](papers/l2c2-chiplet-sparse-distributed-attention.md)（2611.33691，ICCAD 2026）、[Gossamer](papers/gossamer-constant-budget-kv-compression.md)（2611.29497，MICRO 2026）、[EdgeALM](papers/edgealm-fpga-audio-language-model.md)（2611.30216）、[ISTS](papers/ists-bit-slice-steiner-llm-accelerator.md)（2611.34630）
- Raw：四份 stub + PDF 入 raw/papers/；更新 papers/index.md、raw/papers/index.md
- Concepts：补 [end-to-end-memory-data-path](concepts/end-to-end-memory-data-path.md)、[prefill-decode-divergence](concepts/prefill-decode-divergence.md)、[numeric-formats-ai-hardware](concepts/numeric-formats-ai-hardware.md)、[dnn-accelerator-systolic-dataflow](concepts/dnn-accelerator-systolic-dataflow.md)；并在 [ANOR](papers/anor-gpu-pnm-sparse-attention.md)、[LASH-PAT](papers/lash-pat-inter-chiplet-routing.md)、[CarrierKV](papers/carrierkv-positional-carrier-kv.md)、[Chimera](papers/chimera-fpga-llm-decode.md)、[Cruella](papers/cruella-mxfp4-bf16-dot-product-fpga.md)、[Kameleo](papers/kameleo-bit-serial-activation-precision.md) 补交叉
- SCHEMA taxonomy 无新标签
- 来源：2026-11-27 AI Infra 论文早报（上轮优先的 Gossamer、EdgeALM + 周四 26 日新公告中的 L2C2、ISTS。本轮扫描时 cs.AR / cs.DC recent 已切换到 Thursday 26 November 2026）
- **下轮优先**：HBF-EventLab（2611.19861，OCP HBF 离散事件仿真，已连续多轮挂账）；MixMoMo（2611.33981，移动 SoC 上 GPU–NPU 混合精度超大 MoE）；PipeAxes（2611.34615，流水线并行服务里把计算切片与激活传输粒度拆开）；RISC-V 块量化矩阵乘与 KV 驻留（2611.31937）。周四还记下但未深挖：RankCast（2611.33542）、GPS（2611.33859，HPCA 2027 预取器选择）、Libtt（2611.34273，Tenstorrent 编译器/运行时）、Any-Rate（2611.34402）。更早仍挂：模拟存内计算扩散语言模型（2611.32223，DATE 2027）、RePrism（2611.32545）、RankServe（2611.31869）、TokenJoule（2611.31509）、FlashQLA（2611.32039）、Pudding（2611.30446）、HLWalk（2611.30505）、GC-MoE K3（2611.30542）、BitPrefill（2611.26657）、3D-NAND-CIM（2611.27479）、Contexture（2611.26980）、Weave（2611.27765，与已有 2609.21483 Weave 不是同一篇）、VQACC（2611.27561）、PIVOT（2611.27010）、Twindex（2611.25078）、TideCache（2611.26619）、Aggron（2611.26435）、Callo（2611.18459）、FlashX（2611.25580）、Splice-Core（2611.25617）、CAIMS（2611.25141）、Towards Scale-Up Networking（2611.26156）、DexAttention（2611.23512）、BubbleTea（2611.24496）、LazyWeights（2611.17108）

## 2026-11-26

### Enrich: ProtoBridge / ANOR / IndexerStage / Mayfly（论文早报）
- 新增 Paper：[ProtoBridge](papers/protobridge-superpod-interconnect-sim.md)（2611.30191，HPCA 2027）、[ANOR](papers/anor-gpu-pnm-sparse-attention.md)（2611.30417）、[IndexerStage](papers/indexerstage-indexerk-memory-tiers.md)（2611.28625）、[Mayfly](papers/mayfly-lifecycle-aware-hbf-rsi.md)（2611.32264）
- Raw：四份 stub + PDF 入 raw/papers/；更新 papers/index.md、raw/papers/index.md
- Concepts：补 [nvlink-nvswitch-scale-up-fabric](concepts/nvlink-nvswitch-scale-up-fabric.md)、[nvidia-cpo-roadmap](concepts/nvidia-cpo-roadmap.md)、[cxl-tiered-memory](concepts/cxl-tiered-memory.md)、[end-to-end-memory-data-path](concepts/end-to-end-memory-data-path.md)；并在 [ScaleWire](papers/scalewire-scale-up-ethernet-simulation.md)、[XM-Sparse](papers/xm-sparse-scale-up-memory-pool.md)、[Hot–Cold HBM/HBF](papers/hotcold-hbm-hbf-agentic-llm.md)、[Synapse](papers/synapse-hbm-hbf-nmc-agentic.md) 补交叉
- SCHEMA taxonomy 无新标签
- 来源：2026-11-26 AI Infra 论文早报（上轮优先的 ProtoBridge、ANOR、IndexerStage + 周三 25 日新公告中的 Mayfly。本轮扫描时 cs.AR / cs.DC recent 已切换到 Wednesday 25 November 2026）
- **下轮优先**：HBF-EventLab（2611.19861，OCP HBF 离散事件仿真）；EdgeALM（2611.30216，U50 上音频语言模型加速器）；Gossamer（2611.29497，推理 LLM 的恒定预算 KV 压缩架构）。周三还记下但未深挖：RISC-V 块量化矩阵乘与 KV 驻留（2611.31937）、模拟存内计算扩散语言模型（2611.32223，DATE 2027）、RePrism（2611.32545，智能体请求与表示联合调度）、RankServe（2611.31869）、TokenJoule（能量模型）、FlashQLA（2611.32039）、Pudding（2611.30446）、HLWalk（2611.30505）、GC-MoE K3（2611.30542）。更早仍挂：BitPrefill（2611.26657）、3D-NAND-CIM（2611.27479）、Contexture（2611.26980）、Weave（2611.27765，与已有 2609.21483 Weave 不是同一篇）、VQACC（2611.27561）、PIVOT（2611.27010）、Twindex（2611.25078）、TideCache（2611.26619）、Aggron（2611.26435）、Callo（2611.18459）、FlashX（2611.25580）、Splice-Core（2611.25617）、CAIMS（2611.25141）、Towards Scale-Up Networking（2611.26156）、DexAttention（2611.23512）、BubbleTea（2611.24496）、LazyWeights（2611.17108）

## 2026-11-25

### Enrich: GPCPlace / MiracleGro·BLOOM / Cruella / Synapse（论文早报）
- 新增 Paper：[GPCPlace](papers/gpcplace-sm-partitioned-gpu.md)（2611.24458）、[MiracleGro / BLOOM](papers/bloom-miraclegro-ooo-core.md)（2611.26517）、[Cruella](papers/cruella-mxfp4-bf16-dot-product-fpga.md)（2611.27323）、[Synapse](papers/synapse-hbm-hbf-nmc-agentic.md)（2611.29901）
- Raw：四份 stub + PDF 入 raw/papers/；更新 papers/index.md、raw/papers/index.md
- Concepts：补 [gpu-simt-architecture](concepts/gpu-simt-architecture.md)、[superscalar-cpu-research-2023-2026](concepts/superscalar-cpu-research-2023-2026.md)、[out-of-order-execution](concepts/out-of-order-execution.md)、[numeric-formats-ai-hardware](concepts/numeric-formats-ai-hardware.md)、[end-to-end-memory-data-path](concepts/end-to-end-memory-data-path.md)；并在 [SubGPU Pipelining](papers/subgpu-pipelining-intra-gpu-spatial.md)、[Chimera](papers/chimera-fpga-llm-decode.md)、[Hot–Cold HBM/HBF](papers/hotcold-hbm-hbf-agentic-llm.md) 补交叉
- SCHEMA taxonomy 无新标签
- 来源：2026-11-25 AI Infra 论文早报（上轮优先的 GPCPlace、BLOOM / MiracleGro、Cruella + 周二 24 日新公告中的 Synapse。本轮扫描时 cs.AR / cs.DC recent 已切换到 Tuesday 24 November 2026；周三 25 日列表在上海 8:56 尚未到达公告时刻）
- **下轮优先**：ProtoBridge（2611.30191，HPCA 2027，superpod 互连的 LLM-to-packet 仿真）；ANOR（2611.30417，GPU–PNM 稀疏注意力）；IndexerStage（2611.28625，16+16 H800 上暂存 Indexer-K）；HBF-EventLab（2611.19861）。周二还记下但未深挖：EdgeALM（2611.30216）、Gossamer（2611.29497）、HLWalk（2611.30505，2.5D/3D 热分析）、GC-MoE K3（2611.30542，已有 GC-MoE 页的 K3 续作）、Pudding（2611.30446）。更早仍挂：BitPrefill（2611.26657）、3D-NAND-CIM（2611.27479）、Contexture（2611.26980）、Weave（2611.27765，与已有 2609.21483 Weave 不是同一篇）、VQACC（2611.27561）、PIVOT（2611.27010）、Twindex（2611.25078）、TideCache（2611.26619）、Aggron（2611.26435）、Callo（2611.18459）、FlashX（2611.25580）、Splice-Core（2611.25617）、CAIMS（2611.25141）、Towards Scale-Up Networking（2611.26156）、DexAttention（2611.23512）、BubbleTea（2611.24496）、LazyWeights（2611.17108）

## 2026-11-24

### Enrich: TripleKV / FOREST / CarrierKV / ScaleWire（论文早报）
- 新增 Paper：[TripleKV](papers/triplekv-predict-prefetch-protect-agent-kv.md)（2611.25112）、[FOREST](papers/forest-hbf-rram-hbm-speculative.md)（2611.27701）、[CarrierKV](papers/carrierkv-positional-carrier-kv.md)（2611.26857）、[ScaleWire](papers/scalewire-scale-up-ethernet-simulation.md)（2611.26086）
- Raw：四份 stub + PDF 入 `raw/papers/`；更新 `papers/index.md`、`raw/papers/index.md`
- Concepts：补 [end-to-end-memory-data-path](concepts/end-to-end-memory-data-path.md)、[ssd-nvme-storage-system](concepts/ssd-nvme-storage-system.md)、[numeric-formats-ai-hardware](concepts/numeric-formats-ai-hardware.md)、[nvlink-nvswitch-scale-up-fabric](concepts/nvlink-nvswitch-scale-up-fabric.md)、[3d-stacking-technologies](concepts/3d-stacking-technologies.md)、[prefill-decode-divergence](concepts/prefill-decode-divergence.md)
- SCHEMA taxonomy 无新标签
- 来源：2026-11-24 AI Infra 论文早报（上轮优先的 TripleKV 与 ScaleWire + 周一 23 日新公告中的 FOREST、CarrierKV。本轮扫描时 cs.AR / cs.DC / cs.ET `/new` 已切换到 Monday 23 November 2026）
- **下轮优先**：GPCPlace（2611.24458，GPC 端口争用）；HBF-EventLab（2611.19861）；BLOOM / MiracleGro（2611.26517，乱序核 + 超标量）；Cruella（2611.27323，FPGA 上统一 MXFP4/BF16 点积单元）。周一还记下但未深挖：BitPrefill（2611.26657）、3D-NAND-CIM（2611.27479，混合键合 3D NAND 模拟存内计算）、Contexture（2611.26980，智能体上下文驱逐）、Weave（2611.27765，MoE megakernel 运行时 warp 调度）、VQACC（2611.27561）、PIVOT（2611.27010）。更早仍挂：Twindex（2611.25078）、TideCache（2611.26619）、Aggron（2611.26435）、Callo（2611.18459）、FlashX（2611.25580）、Splice-Core（2611.25617）、CAIMS（2611.25141）、Towards Scale-Up Networking（2611.26156）、DexAttention（2611.23512）、BubbleTea（2611.24496）、LazyWeights（2611.17108）

## 2026-11-23

### Enrich: OptiDecode / GNoF / Rising-Precision VLA Accelerator / Kameleo（论文早报）
- 新增 Paper：[OptiDecode](papers/optidecode-fso-kv-regeneration.md)（2611.19279）、[GNoF](papers/gnof-gpu-native-nvme-of.md)（2611.21288）、[Rising-Precision VLA Accelerator](papers/rising-precision-vla-accelerator.md)（2611.24234）、[Kameleo](papers/kameleo-bit-serial-activation-precision.md)（2611.25971）
- Raw：四份 stub + PDF 入 raw/papers/；更新 papers/index.md、raw/papers/index.md
- Concepts：补 [prefill-decode-divergence](concepts/prefill-decode-divergence.md)、[end-to-end-memory-data-path](concepts/end-to-end-memory-data-path.md)、[ssd-nvme-storage-system](concepts/ssd-nvme-storage-system.md)、[dnn-accelerator-systolic-dataflow](concepts/dnn-accelerator-systolic-dataflow.md)、[numeric-formats-ai-hardware](concepts/numeric-formats-ai-hardware.md)；并在 [Optical Broadcast Memory](papers/optical-broadcast-memory-obm.md)、[uGDS](papers/ugds-userspace-gpu-direct-storage.md)、[VLA Workload Characterization](papers/vla-workload-characterization-embodied-ai.md)、[FlexPosit](papers/flexposit-tunable-fractional-precision-llm.md) 补交叉
- SCHEMA taxonomy 无新标签
- 来源：2026-11-23 AI Infra 论文早报（上轮优先的 OptiDecode 与 GNoF + 周四记下的 VLA 加速器 + 周五 20 日新公告中的 Kameleo。本轮扫描时 cs.AR / cs.DC /new 已切换到 Friday 20 November 2026；周一 23 日列表尚未切换）
- **下轮优先**：TripleKV（2611.25112，智能体 KV 的预测/预取/保护）；GPCPlace（2611.24458，GPC 端口争用）；ScaleWire（2611.26086，scale-up Ethernet 仿真）；HBF-EventLab（2611.19861）；并重扫 Mon 23 新公告（若仍延迟则以实际页面为准）。周五还记下但未深挖：Twindex（2611.25078）、TideCache（2611.26619）、Aggron（2611.26435）、BLOOM / MiracleGro（2611.26517，乱序核）、Callo（2611.18459）、FlashX（2611.25580）、Splice-Core（2611.25617）、CAIMS（2611.25141）、Towards Scale-Up Networking（2611.26156）、DexAttention（2611.23512）、BubbleTea（2611.24496）、LazyWeights（2611.17108）

## 2026-11-20

### Enrich: PAISF / XM-Sparse / HETEROVLM / KIWI（论文早报）
- 新增 Paper：[PAISF](papers/paisf-in-order-selection-function.md)（2611.22772）、[XM-Sparse](papers/xm-sparse-scale-up-memory-pool.md)（2611.22280）、[HETEROVLM](papers/heterovlm-versal-aie-vlm-serving.md)（2611.23878）、[KIWI](papers/kiwi-reverse-offload-gpu-initiated.md)（2611.23848）
- Raw：四份 stub + PDF 入 `raw/papers/`；更新 `papers/index.md`、`raw/papers/index.md`
- Concepts：补 [adaptive-routing-noc](concepts/adaptive-routing-noc.md)、[deadlock-free-routing-cdg-dally](concepts/deadlock-free-routing-cdg-dally.md)、[network-on-wafer](concepts/network-on-wafer.md)、[end-to-end-memory-data-path](concepts/end-to-end-memory-data-path.md)、[prefill-decode-divergence](concepts/prefill-decode-divergence.md)、[nvlink-nvswitch-scale-up-fabric](concepts/nvlink-nvswitch-scale-up-fabric.md)、[llm-distributed-training-collectives](concepts/llm-distributed-training-collectives.md)、[disaggregated-inference](concepts/disaggregated-inference.md)；并在 [LASH-PAT](papers/lash-pat-inter-chiplet-routing.md)、[Chimera](papers/chimera-fpga-llm-decode.md)、[Obaleth](papers/obaleth-gpu-initiated-networking.md) 补交叉
- SCHEMA taxonomy 无新标签
- 来源：2026-11-20 AI Infra 论文早报（上轮优先的 PAISF 与 XM-Sparse + 周四 19 日新公告中的 HETEROVLM、KIWI。本轮扫描时 cs.AR / cs.DC `/new` 已切换到 Thursday 19 November 2026；周五 20 日列表尚未切换）
- **下轮优先**：OptiDecode（2611.19279，自由空间光学再生 KV）；HBF-EventLab（2611.19861）；GNoF（2611.21288）；Callo（2611.18459，PD 解耦下用失效 KV 做投机）；并重扫 Fri 20 新公告（若仍延迟则以实际页面为准）。周四还记下但未深挖：GPCPlace（2611.24458）、VLA 精度随 flow step 上升的加速器（2611.24234）、DexAttention（2611.23512）、BubbleTea（2611.24496）

## 2026-11-19

### Enrich: LASH-PAT / LaFlash / Chimera / Obaleth（论文早报）
- 新增 Paper：[LASH-PAT](papers/lash-pat-inter-chiplet-routing.md)（2611.22937）、[LaFlash](papers/laflash-qlc-hbf-coding-agents.md)（2611.22746）、[Chimera](papers/chimera-fpga-llm-decode.md)（2611.21677）、[Obaleth](papers/obaleth-gpu-initiated-networking.md)（2611.18145）
- Raw：四份 stub + PDF 入 `raw/papers/`；更新 `papers/index.md`、`raw/papers/index.md`
- Concepts：补 [adaptive-routing-noc](concepts/adaptive-routing-noc.md)、[deadlock-free-routing-cdg-dally](concepts/deadlock-free-routing-cdg-dally.md)、[network-on-wafer](concepts/network-on-wafer.md)、[end-to-end-memory-data-path](concepts/end-to-end-memory-data-path.md)、[llm-distributed-training-collectives](concepts/llm-distributed-training-collectives.md)、[nvlink-nvswitch-scale-up-fabric](concepts/nvlink-nvswitch-scale-up-fabric.md)、[prefill-decode-divergence](concepts/prefill-decode-divergence.md)
- SCHEMA taxonomy 无新标签
- 来源：2026-11-19 AI Infra 论文早报（上轮优先的 Obaleth + 周三 18 日新公告中的 LASH-PAT、LaFlash、Chimera。本轮扫描时 cs.AR / cs.DC `/new` 已切换到 Wednesday 18 November 2026；周四 19 日列表尚未切换）
- **下轮优先**：PAISF（2611.22772，与 LASH-PAT 同组的保序选择函数）；XM-Sparse（2611.22280，稀疏注意力在 scale-up 内存池上卸载）；Callo（2611.18459）；OptiDecode（2611.19279）；HBF-EventLab（2611.19861）；GNoF（2611.21288）；并重扫 Thu 19 新公告（若仍延迟则以实际页面为准）


## 2026-11-18

### Enrich: Exstill / Zero-SM NCCL / SURMA / LWS（论文早报）
- 新增 Paper：[Exstill](papers/exstill-single-chip-next-token.md)（2611.18859）、[Zero-SM NCCL](papers/zero-sm-nccl.md)（2611.18075）、[SURMA](papers/surma-scale-up-rma-engine.md)（2611.21274）、[LWS / Mutable Inference](papers/lws-learning-while-serving.md)（2611.18523）
- Raw：四份 stub + PDF 入 `raw/papers/`；更新 `papers/index.md`、`raw/papers/index.md`
- Concepts：补 [end-to-end-memory-data-path](concepts/end-to-end-memory-data-path.md)、[prefill-decode-divergence](concepts/prefill-decode-divergence.md)、[gpu-simt-architecture](concepts/gpu-simt-architecture.md)、[llm-distributed-training-collectives](concepts/llm-distributed-training-collectives.md)、[nvlink-nvswitch-scale-up-fabric](concepts/nvlink-nvswitch-scale-up-fabric.md)、[in-core-nonlinear-operator-acceleration](concepts/in-core-nonlinear-operator-acceleration.md)、[dnn-accelerator-systolic-dataflow](concepts/dnn-accelerator-systolic-dataflow.md)
- SCHEMA taxonomy 无新标签
- 来源：2026-11-18 AI Infra 论文早报（上轮优先的 Zero-SM NCCL 与 LWS + 周二新公告中的 Exstill、SURMA。本轮扫描时 cs.AR / cs.DC `/new` 已切换到 Tuesday 17 November 2026；周三 18 日列表尚未切换）
- **下轮优先**：Obaleth（2611.18145，编译器纳入 GPU-initiated 通信）；Callo（2611.18459，PD 解耦下用失效 KV 做投机）；OptiDecode（2611.19279，自由空间光学再生 KV）；HBF-EventLab（2611.19861）；GNoF（2611.21288）；并重扫 Wed 18 新公告（若仍延迟则以实际页面为准）


## 2026-11-17

### Enrich: OBM / SubGPU / Tideway / WaferTetris（论文早报）
- 新增 Paper：[Optical Broadcast Memory](papers/optical-broadcast-memory-obm.md)（2611.17097）、[SubGPU Pipelining](papers/subgpu-pipelining-intra-gpu-spatial.md)（2611.14904）、[Tideway](papers/tideway-phase-aware-tiered-moe.md)（2611.14848）、[WaferTetris](papers/wafertetris-freeform-wafer-mapping.md)（2611.18527）
- Raw：四份 stub + PDF 入 `raw/papers/`；更新 `papers/index.md`、`raw/papers/index.md`
- Concepts：补 [end-to-end-memory-data-path](concepts/end-to-end-memory-data-path.md)、[prefill-decode-divergence](concepts/prefill-decode-divergence.md)、[gpu-simt-architecture](concepts/gpu-simt-architecture.md)、[waferllm-system](concepts/waferllm-system.md)、[cerebras-wse](entities/cerebras-wse.md)、[network-on-wafer](concepts/network-on-wafer.md)、[cerebras-color-mechanism](concepts/cerebras-color-mechanism.md)、[ssd-nvme-storage-system](concepts/ssd-nvme-storage-system.md)、[dnn-accelerator-systolic-dataflow](concepts/dnn-accelerator-systolic-dataflow.md)；并在 [GC-MoE](papers/gc-moe-green-context-expert-parallel.md)、[ThunderEP](papers/thunderep-pcie-consumer-gpu-moe.md) 补交叉
- SCHEMA taxonomy 无新标签
- 来源：2026-11-17 AI Infra 论文早报（上轮优先三篇全部入选 + Mon 16 新上 WaferTetris。本轮扫描至约 09:00 Asia/Shanghai，周二 `/new` 仍显示 Monday 16 November 2026）
- **下轮优先**：Mutable Inference / LWS（2611.18523，推理期学习加速器）；Zero-SM NCCL（2611.18075，GB200 NVL72 / B200 NVL8）；Obaleth（2611.18145，编译器纳入 GPU-initiated 通信）；Callo（2611.18459，PD 解耦下用失效 KV 做投机）；并重扫 Tue 17 新公告（若仍延迟则以实际页面为准）

## 2026-11-16

### Enrich: SHADOWPREFILL / SlipStream / Starscream / Host-Tier KV（论文早报）
- 新增 Paper：[SHADOWPREFILL](papers/shadowprefill-per-step-model-routing.md)（2611.13176）、[SlipStream](papers/slipstream-hbf-gpu-prefetch.md)（2611.14776，HPCA’27）、[Starscream](papers/starscream-amd-gpu-partitioning.md)（2611.15951）、[Host-Tier KV on ATOM+](papers/host-tier-kv-npu-agent-workflows.md)（2611.15126）
- Raw：四份 stub + PDF 入 `raw/papers/`；更新 `papers/index.md`、`raw/papers/index.md`
- Concepts：补 [end-to-end-memory-data-path](concepts/end-to-end-memory-data-path.md)、[prefill-decode-divergence](concepts/prefill-decode-divergence.md)、[disaggregated-inference](concepts/disaggregated-inference.md)、[gpu-simt-architecture](concepts/gpu-simt-architecture.md)、[llm-distributed-training-collectives](concepts/llm-distributed-training-collectives.md)
- SCHEMA taxonomy 无新标签
- 来源：2026-11-16 AI Infra 论文早报（上轮留下的 SHADOWPREFILL + 补扫 Fri 13 Nov 公告。Veterans Day 导致无 Thu 12 列表；本轮扫描至 08:58 Asia/Shanghai，周一 /new 仍显示 Friday 13 November 2026，周一列表尚未切换）
- **下轮优先**：Optical Broadcast Memory / Broadcast Don’t Replicate（2611.17097，Uppsala，光纤广播权重、取消复制 HBM）；SubGPU Pipelining（2611.14904，NVIDIA，B200 卡内空间流水）；Tideway（2611.14848，消费级 MoE 分层内存）；并重扫 Mon 16 新公告（若仍延迟则以实际页面为准）

## 2026-11-13

### Enrich: NVLinkOneSided / SFU-Sim / SlackTier / TKNP（论文早报）
- 新增 Paper：[NVLinkOneSided](papers/nvlinkonesided-ep-all-to-all.md)（2611.13188）、[SFU-Sim](papers/sfu-sim-nvidia-mufu-bit-exact.md)（2611.13879）、[SlackTier](papers/slaktier-engram-prefetch-deadlines.md)（2611.13413）、[Decode Token Parallelism](papers/decode-token-parallelism-tknp.md)（2611.13293）
- Raw：四份 stub + PDF 入 `raw/papers/`；更新 `papers/index.md`、`raw/papers/index.md`
- Concepts：补 [nvlink-nvswitch-scale-up-fabric](concepts/nvlink-nvswitch-scale-up-fabric.md)、[llm-distributed-training-collectives](concepts/llm-distributed-training-collectives.md)、[in-core-nonlinear-operator-acceleration](concepts/in-core-nonlinear-operator-acceleration.md)、[end-to-end-memory-data-path](concepts/end-to-end-memory-data-path.md)、[disaggregated-inference](concepts/disaggregated-inference.md)、[prefill-decode-divergence](concepts/prefill-decode-divergence.md)
- SCHEMA taxonomy 无新标签
- 来源：2026-11-13 AI Infra 论文早报（上轮优先五篇评完，入选四篇；SHADOWPREFILL 2611.13176 留待下轮。Fri 09:00 时段 arXiv `/new` 仍显示 Wednesday 11 November 2026，Thu 12 列表尚未切换）
- **下轮优先**：SHADOWPREFILL 2611.13176（智能体逐步换模型时的影子 prefill）；并重扫 Thu 12 / Fri 13 新公告（若仍延迟则以实际页面为准）


## 2026-11-12

### Enrich: Evolving Infra / Relief / HBF 成本判据 / Tri-Stack-PIM（论文早报）
- 新增 Paper：[Evolving Infra](papers/evolving-infra-agent-adaptive-llm-serving.md)（2611.12304）、[Relief](papers/relief-per-step-ep-load-balancing.md)（2611.11402）、[When Is HBF Cost-Effective](papers/when-is-hbf-cost-effective-llm-inference.md)（2611.11036）、[Tri-Stack-PIM](papers/tri-stack-pim-heterogeneous-3d-llm.md)（2611.13644，ICCAD’26）
- Raw：四份 stub + PDF 入 `raw/papers/`；更新 `papers/index.md`、`raw/papers/index.md`
- Concepts：补 [disaggregated-inference](concepts/disaggregated-inference.md)、[prefill-decode-divergence](concepts/prefill-decode-divergence.md)、[3d-stacking-technologies](concepts/3d-stacking-technologies.md)、[in-core-nonlinear-operator-acceleration](concepts/in-core-nonlinear-operator-acceleration.md)、[end-to-end-memory-data-path](concepts/end-to-end-memory-data-path.md)；并在 [Characterizing HBF](papers/characterizing-hbf-llm-serving.md)、[HBFSim (MBZUAI)](papers/hbfsim-hbm-hbf-llm-memory-hierarchy.md)、[HyPAIC](papers/hypaic-hbf-personal-ai-computer.md) 补成本扫描交叉
- SCHEMA taxonomy 无新标签
- 来源：2026-11-12 AI Infra 论文早报（上轮优先三篇全部入选 + Wed 11 Nov 新上 Tri-Stack-PIM）
- **下轮优先**：NVLinkOneSided 2611.13188（NVLink 域一侧 EP all-to-all，相对 DeepEP dispatch/combine 1.2–3.0×）；SFU-Sim 2611.13879（NVIDIA MUFU 比特级反演）；SHADOWPREFILL 2611.13176；SlackTier / Engram 表放置 2611.13413；Decode Token Parallelism 2611.13293


## 2026-11-11

### Enrich: FastAFD / flash-comm / RVV-CGRA 非线性 / NCCL-EP dispatch offload（论文早报）
- 新增 Paper：[FastAFD](papers/fastafd-attention-ffn-disaggregation-nvl72.md)（2611.07149）、[flash-comm](papers/flash-comm-self-synchronizing-collectives.md)（2611.06634）、[RVV vs CGRA 非线性](papers/rvv-cgra-nonlinear-functions-soc.md)（2611.12435，H2RC@SC26）、[NCCL-EP dispatch offload](papers/nccl-ep-moe-dispatch-offload-dbo.md)（2611.12362）
- Raw：四份 stub + PDF 入 `raw/papers/`；更新 `papers/index.md`、`raw/papers/index.md`
- Concepts：补 [disaggregated-inference](concepts/disaggregated-inference.md)、[prefill-decode-divergence](concepts/prefill-decode-divergence.md)、[nvlink-nvswitch-scale-up-fabric](concepts/nvlink-nvswitch-scale-up-fabric.md)、[llm-distributed-training-collectives](concepts/llm-distributed-training-collectives.md)、[mpi-reduce-allreduce-algorithms](concepts/mpi-reduce-allreduce-algorithms.md)、[in-core-nonlinear-operator-acceleration](concepts/in-core-nonlinear-operator-acceleration.md)；并在 [SiliconForge](papers/siliconforge-should-you-split-decode.md) 补 FastAFD 实测 1.17× 交叉注释
- SCHEMA taxonomy 补 `cgra`, `soc`
- 来源：2026-11-11 AI Infra 论文早报（上轮优先两篇 + 11/10 新上两篇；全部 NEW）
- **下轮优先**：Evolving Infra 2611.12304；Relief 2611.11402；When Is HBF Cost-Effective 2611.11036（若需与既有 HBF 页对照）


## 2026-11-10

### Enrich: MeshRT / CAMP / SiliconForge（论文早报）
- 新增 Paper：[MeshRT](papers/meshrt-wafer-scale-runtime.md)（2611.08508，SOSP’26）、[CAMP](papers/camp-3d-imc-mapping-placement.md)（2611.07707）、[SiliconForge / Should You Split Decode](papers/siliconforge-should-you-split-decode.md)（2611.08299）
- Raw：三份 stub + PDF 入 `raw/papers/`；更新 `papers/index.md`、`raw/papers/index.md`
- Concepts：补 [cerebras-wse](entities/cerebras-wse.md)、[waferllm-system](concepts/waferllm-system.md)、[network-on-wafer](concepts/network-on-wafer.md)、[3d-stacking-technologies](concepts/3d-stacking-technologies.md)、[end-to-end-memory-data-path](concepts/end-to-end-memory-data-path.md)、[disaggregated-inference](concepts/disaggregated-inference.md)、[prefill-decode-divergence](concepts/prefill-decode-divergence.md)、[nvlink-nvswitch-scale-up-fabric](concepts/nvlink-nvswitch-scale-up-fabric.md)
- SCHEMA taxonomy 补 `afd`, `imc`, `aimc`
- 来源：2026-11-10 AI Infra 论文早报（全部 NEW）
- **下轮优先**：FastAFD 2611.07149、flash-comm 2611.06634


## 2026-11-09

### Enrich: Coffee / AMD data pipelining / CHARM+（论文早报）
- 新增 Paper：[Coffee / Elastic Precision](papers/coffee-elastic-precision-mixed-precision-llm.md)（2611.00915）、[AMD Scheduling Data to Compute](papers/amd-scheduling-data-to-compute-tdm-sdma.md)（2611.05751）、[CHARM+](papers/charm-plus-cross-hardware-attention.md)（2611.05906）
- Raw：三份 stub + PDF 入 `raw/papers/`；更新 `papers/index.md`、`raw/papers/index.md`
- Concepts：补 [numeric-formats-ai-hardware](concepts/numeric-formats-ai-hardware.md)、[dnn-accelerator-systolic-dataflow](concepts/dnn-accelerator-systolic-dataflow.md)、[end-to-end-memory-data-path](concepts/end-to-end-memory-data-path.md)、[pagedattention-vllm](concepts/pagedattention-vllm.md)、[mixed-precision-training](concepts/mixed-precision-training.md)、[gpu-simt-architecture](concepts/gpu-simt-architecture.md)、[llm-distributed-training-collectives](concepts/llm-distributed-training-collectives.md)、[flashattention](concepts/flashattention.md)、[nvlink-nvswitch-scale-up-fabric](concepts/nvlink-nvswitch-scale-up-fabric.md)、[heterogeneous-inference](concepts/heterogeneous-inference.md)
- SCHEMA taxonomy 补 `mixed-precision`, `systolic`, `sdma`, `cdna`, `sequence-parallelism`, `numa`, `pcie`, `nvlink`
- 来源：2026-11-09 AI Infra 论文早报（上轮挂起三篇）
- **下轮优先**：CAMP 2611.07707（3D-IMC mapping）；Should You Split Decode 2611.08299（若口径内）

## 2026-11-06

### Enrich: HyPAIC / OCS Decode / GC-MoE / UMLoad（论文早报）
- 新增 Paper：[HyPAIC](papers/hypaic-hbf-personal-ai-computer.md)（2611.04144）、[Workload-Static OCS Decode](papers/workload-static-ocs-llm-inference-decode.md)（2611.05104）、[GC-MoE](papers/gc-moe-green-context-expert-parallel.md)（2611.04222）、[UMLoad](papers/umload-unified-memory-model-loading.md)（2611.04253）
- Raw：四份 stub + PDF 入 `raw/papers/`；更新 `papers/index.md`、`raw/papers/index.md`
- Concepts：补 [end-to-end-memory-data-path](concepts/end-to-end-memory-data-path.md)、[ssd-nvme-storage-system](concepts/ssd-nvme-storage-system.md)、[heterogeneous-inference](concepts/heterogeneous-inference.md)、[dram-memory-system](concepts/dram-memory-system.md)、[tpu-v4-ocs-reconfigurable-fabric](concepts/tpu-v4-ocs-reconfigurable-fabric.md)、[llm-distributed-training-collectives](concepts/llm-distributed-training-collectives.md)、[disaggregated-inference](concepts/disaggregated-inference.md)、[megamoe-kernel](concepts/megamoe-kernel.md)、[flashmoe-kernel](concepts/flashmoe-kernel.md)、[pagedattention-vllm](concepts/pagedattention-vllm.md)、[virtual-memory-tlb](concepts/virtual-memory-tlb.md)
- SCHEMA taxonomy 补 `paic`, `uma`, `green-context`
- 来源：2026-11-06 AI Infra 论文早报（上轮挂起四篇）
- **下轮优先**：可续扫当日 cs.AR/cs.DC 其余候选（由 search agent 补清单）

## 2026-11-05

### Enrich: ARK / TIDE / PUD-LLM / AnchorKV（论文早报）
- 新增 Paper：[ARK](papers/ark-kv-path-reservation-disagg.md)（2610.41160）、[TIDE](papers/tide-fsdp-layout-aware-collectives.md)（2610.38228）、[PUD-LLM](papers/pud-llm-indram-parallelism-decoding.md)（2611.02401）、[AnchorKV](papers/anchorkv-residual-anchor-kv.md)（2611.00117）
- Raw：四份 stub + PDF 入 `raw/papers/`；更新 `papers/index.md`、`raw/papers/index.md`
- Concepts：补 [disaggregated-inference](concepts/disaggregated-inference.md)、[llm-distributed-training-collectives](concepts/llm-distributed-training-collectives.md)、[dram-memory-system](concepts/dram-memory-system.md)、[pagedattention-vllm](concepts/pagedattention-vllm.md)、[end-to-end-memory-data-path](concepts/end-to-end-memory-data-path.md)
- SCHEMA taxonomy 补 `fsdp`, `pud`
- 来源：2026-11-05 AI Infra 论文早报（上轮挂起四篇）

## 2026-11-04

### Enrich: NORmal / HiState / PagedMoE / Schnizo（论文早报）

- **ingest 4 篇**：
  - [NORmal](/papers/normal-3d-fenor-lpddr6-main-memory.md)（2610.40000）— BEOL 3D FeNOR × 未改 LPDDR6；vs UFS **8.9×–28.0×**，相对无限 DRAM **≤0.4%**，>256K vs HBF **2.8×–6.3×** / 能耗/token **8.1×–17.8×**
  - [HiState](/papers/histate-hybrid-prefix-cache-agent.md)（2610.41508）— 混合 LLM agent 前缀；checkpoint→SSD；p99 TTFT vs Marconi/HiCache 最高 **5.73× / 5.44×**
  - [PagedMoE](/papers/pagedmoe-cross-precision-expert-cache.md)（2611.03173）— 跨精度专家缓存；Avg **2.5 bit**；24 GiB **8.89 tok/s**（**1.33× / 1.56×**）
  - [Schnizo / SLP](/papers/superscalar-loop-processors-schnizo.md)（2611.01904，MICRO'26）— 循环轻量多发射；LA **4.4×**、面积效率 **+72%**；理想 IPC/FPU 几何均值 **92%**
- **concepts**：3d-stacking / end-to-end-memory-data-path / pagedattention-vllm / ssd-nvme / heterogeneous-inference / superscalar-cpu-research-2023-2026 / out-of-order-execution / dsa-processor-design-tradeoffs / numeric-formats-ai-hardware
- **SCHEMA**：补 flash, nor, fenor, lpddr, hybrid-llm, bitplane
- **下轮优先**：ARK（2610.41160）、FSDP Endgame/TIDE（2610.38228）、In-DRAM PUD-LLM（2611.02401）、AnchorKV（2611.00117）

## 2026-11-03

### Watch (morning)
* **Watch**: 2026-11-03（周二）Asia/Shanghai 论文巡检。挂起优先 RISK-KV / KVLearn / ConfluxServe / PDScope；并扫 ARK / HiState / NORmal / FSDP Endgame 等候选。口径含 WSE/NoC/NoW/SoC/3D IC、LLM 架构/互连/加速器、agentic AI 硬件、超标量微架构、核内非线性运算加速（本轮超标量/非线性无单独合格新篇；增量来自挂起四篇）。
* **Ingest**: RISK-KV（2610.29544）、KVLearn（2610.28637）、ConfluxServe（2610.37810）、PDScope（2610.39216）PDF + raw 摘录 stub；数字取自原文。
* **Creation** (papers): [RISK-KV](/papers/risk-kv-selective-reconstruction.md)（省略 **18.2–33.3%** 历史 KV，PPL 变化 **<0.5%**；512-token 恢复 **1.51–3.31×**）；[KVLearn](/papers/kvlearn-disagg-kv-retention.md)（TTFT 最高 **−56% / −38% / −33%** vs No-Cache / LRU-Pool / Mooncake；跨节点传输最高 **−53%**；MM-Session 吞吐约在 oracle **~5%** 内）；[ConfluxServe](/papers/confluxserve-heterogeneous-pd-parallelism.md)（生产负载 goodput **1.26–1.62×**）；[PDScope](/papers/pdscope-phase-aware-moe-cpu-gpu.md)（prefill **2.5–10.3×**、decode **2.1–6.1×**）。
* **Update**: [PagedAttention / vLLM](/concepts/pagedattention-vllm.md)、[Disaggregated Inference](/concepts/disaggregated-inference.md)、[Prefill-Decode Resource Divergence](/concepts/prefill-decode-divergence.md)、[End-to-End Memory Data Path](/concepts/end-to-end-memory-data-path.md)、[Heterogeneous Inference](/concepts/heterogeneous-inference.md)。
* **Indexes**: 手动同步 `papers/index.md`、`raw/papers/index.md`；未跑 `generate_indexes.py`。
* **Considered not ingested**: ARK（2610.41160）；HiState（2610.41508）；NORmal（2610.40000）；FSDP Endgame（2610.38228）；Double KV Apple（2610.33076）；TMA Hopper（2610.34907）；Proba；MFSA；PAGE404；DualColl；BaGuaLu-2；PlaneZip；TideKV；HyScale；Agentic HW/SW（2610.39380）；Caerus（2610.39797）；Blackwell matching（2610.41919）；PhOSv1（2610.39999）；SpecDecode energy（2610.40287）。

## 2026-11-02

### Watch (morning)
* **Watch**: 2026-11-02（周一）Asia/Shanghai 论文巡检。挂起候选优先 UlaCache / FlatCake / GPU–WSE；并扫周末/周一 new 列表口径（WSE/NoC/NoW/SoC/3D IC、LLM 架构/互连/加速器、agentic AI 硬件、超标量微架构、核内非线性运算加速；本轮超标量/非线性无单独合格新篇）。
* **Ingest**: UlaCache（2610.29820）、FlatCake（2610.38355）、GPU–WSE Complementarity（2610.39222）PDF + raw 摘录 stub；数字取自原文。
* **Creation** (papers): [UlaCache](/papers/ulacache-unified-logical-sparse-kv-serving.md)（投机下 vs HiSparse 峰值 **1.16×/1.70×** H200 DP/TP、**1.73×/2.51×** B300；B300 TP 无投机峰值 **3.51×** SGLang；PB-LRU 调度约 **1.5–2.3×**）；[FlatCake](/papers/flatcake-flat-kvcache-storage.md)（命中 **94.2–94.6%** vs Mooncake **87.9%→64.3%**；峰值 mean TTFT **1.6×**、P50 **1.8×**、吞吐 **1.6×**；SSD 读放大消除 **6.5×–6.7×**）；[GPU–WSE Complementarity](/papers/gpu-wse-heterogeneity-complementarity.md)（DP 两阈值三区制；标准 PP 未超单平台；架构感知 PP 7B/13B/35B 可超 WSE-only；模型中位误差 DP **6.8%** / PD **8.2%**）。
* **Update**: [PagedAttention / vLLM](/concepts/pagedattention-vllm.md)、[End-to-End Memory Data Path](/concepts/end-to-end-memory-data-path.md)、[SSD and NVMe Storage System](/concepts/ssd-nvme-storage-system.md)、[Disaggregated Inference](/concepts/disaggregated-inference.md)、[Heterogeneous Inference](/concepts/heterogeneous-inference.md)、[Prefill-Decode Resource Divergence](/concepts/prefill-decode-divergence.md)、[Cerebras WSE](/entities/cerebras-wse.md)。
* **Indexes**: 手动同步 `papers/index.md`、`raw/papers/index.md`；未跑 `generate_indexes.py`。
* **Considered not ingested**: RISK-KV（2610.29544，选择性 KV 重建，省略 18.2–33.3% KV）；KVLearn（2610.28637，学习式 retention）；ConfluxServe（2610.37810）；PDScope（2610.39216）；Double KV Apple（2610.33076）；TMA Hopper（2610.34907）；Proba（2610.30448）；MFSA；PAGE404；DualColl；BaGuaLu-2；PlaneZip；TideKV；HyScale；NORmal（2610.40000）；FSDP Endgame（2610.38228）。

## 2026-10-30

### Watch (morning)
* **Watch**: 2026-10-30（周五）Asia/Shanghai 论文巡检。arXiv **Thu 10/29** new 列表（及 Fri 若已放出）+ 挂起候选。口径含 WSE/NoC/NoW/SoC/3D IC、LLM 架构/互连/加速器、agentic AI 硬件、超标量微架构、核内非线性运算加速（本轮超标量/非线性无单独合格新篇；增量来自挂起 DualPace/uGDS/MCF）。
* **Ingest**: DualPace（2610.33501）、uGDS（2610.30868）、MCF（2610.34731）PDF + raw 摘录 stub；数字取自原文。
* **Creation** (papers): [DualPace](/papers/dualpace-decoupled-gpu-cpu-decoding.md)（吞吐 vs NEO **+6.9–43.2%**、vs vLLM **+11.5–90.6%**；同级 P99 ITL 请求率 **+7.3–50.5%**）；[uGDS](/papers/ugds-userspace-gpu-direct-storage.md)（batch 读/写最高 **12.12× / 30.69×** GDS；LMCache 中位 TTFT **−62.7%**、goodput **2.63×**）；[MCF](/papers/mcf-memory-communication-aware-long-context.md)（16K N=16 TTFT **0.62 s**，相对 Ring/Zigzag ~**3.1× / 2.9×**；4×KR260 **17.3 tok/s**）。
* **Update**: [Heterogeneous Inference](/concepts/heterogeneous-inference.md)、[SSD and NVMe Storage System](/concepts/ssd-nvme-storage-system.md)、[Disaggregated Inference](/concepts/disaggregated-inference.md)、[LLM Distributed Training Collectives](/concepts/llm-distributed-training-collectives.md)、[End-to-End Memory Data Path](/concepts/end-to-end-memory-data-path.md)。
* **Indexes**: 手动同步 `papers/index.md`、`raw/papers/index.md`；未跑 `generate_indexes.py`。
* **Considered not ingested**: UlaCache（2610.29820，统一逻辑地址稀疏 KV，B300 TP 最高 2.51× HiSparse）；RISK-KV（2610.29544，选择性 KV 重建，省略 18.2–33.3% KV）；KVLearn（2610.28637，学习式 retention）；Double KV Apple（2610.33076）；TMA Hopper（2610.34907）；PipeLink / Morph / TAO / JustGoal（10/29 列表偏软件编排）；遗留 Proba、MFSA、PAGE404、DualColl、BaGuaLu-2、PlaneZip、TideKV、HyScale、UlaCache、RISK-KV、KVLearn 继续挂候选。


## 2026-10-29

### Watch (morning)
* **Watch**: 2026-10-29（周四）Asia/Shanghai 论文巡检。arXiv **Wed 10/28** new 列表（cs.AR 8 新 + 2 交叉 + 4 替换；cs.DC 8 新 + 6 交叉 + 10 替换；并扫挂起候选）。口径含 WSE/NoC/NoW/SoC/3D IC、LLM 架构/互连/加速器、agentic AI 硬件、超标量微架构、核内非线性运算加速（非线性方向本轮入 FuseLSE/IntLSE；超标量无单独合格新篇）。
* **Ingest**: INC-MoE（2610.36339）、FuseLSE/IntLSE（2610.33647，NeurIPS'26）、p-DCIM（2610.37033）PDF + raw 摘录 stub；数字取自原文。
* **Creation** (papers): [INC-MoE](/papers/inc-moe-innetwork-collectives-moe-inference.md)（TTFT **−20.2–33.1%**，prefill 吞吐 **+25.3–49.5%**；理论通信缩短 N=4 **33.3%** / N=8 **42.9%**）；[FuseLSE/IntLSE](/papers/fuselse-intlse-logsumexp-neurips2026.md)（GPU **~10–11× / ~6×**，HBM **~6×→1×**；CPU IntLSE **3–6×** vs FuseLSE）；[p-DCIM](/papers/pdcim-sram-ising-rag-context-selection.md)（28 nm **0.16 mm² / 0.41 mW**；选择 **~0.9 µJ**，整查询 **−67%**）。
* **Update**: [LLM Distributed Training Collectives](/concepts/llm-distributed-training-collectives.md)、[In-Core Nonlinear Operator Acceleration](/concepts/in-core-nonlinear-operator-acceleration.md)、[3D-Stacked AI Chip](/concepts/3d-stacked-ai-chip.md)。
* **Schema**: SCHEMA tag taxonomy 新增 cim、rag、ising。
* **Indexes**: 手动同步 `papers/index.md`、`raw/papers/index.md`；未跑 `generate_indexes.py`。
* **Considered not ingested**: MCF（2610.34731，16K prefill 相对 Ring/Zigzag 约 3.1×/2.9×，FPGA 集群路径）；DualPace（2610.33501，吞吐 vs NEO 6.9–43.2%、vs vLLM 11.5–90.6%）；Double KV Apple（2610.33076，M5 Max Metal Polar 46.8 tok/s / 3.64×，32K 塌缩）；TMA Hopper（2610.34907，刻画文）；R2CC（2512.25059，NSDI'27 替换）；TAO / Morph / PipeLink / JustGoal / SLICE-CiM / Kernel DSMEM floorsweep；遗留 uGDS、UlaCache、RISK-KV、KVLearn、Proba、MFSA、PAGE404、DualColl、BaGuaLu-2、PlaneZip、TideKV、HyScale 继续挂候选。


## 2026-10-28

### Watch (morning)
* **Watch**: 2026-10-28（周三）Asia/Shanghai 论文巡检。arXiv **Tue 10/27** new 列表（及挂起候选）。口径含 WSE/NoC/NoW/SoC/3D IC、LLM 架构/互连/加速器、agentic AI 硬件、超标量微架构、核内非线性运算加速（超标量方向本轮入 PaFeDSE；非线性无单独合格新篇）。
* **Ingest**: ZipFusion（2610.33719）、SPARTA（2610.34824）、PaFeDSE（2610.34838，ASP-DAC'27）PDF + raw 摘录 stub；数字取自原文。
* **Creation** (papers): [ZipFusion](/papers/zipfusion-lossless-kv-attention-fusion.md)（FlashInfer attention **1.23–1.25×**；8K 最大 batch 吞吐 Llama **+26.3%** / Qwen **+25.8%**；vs 最佳无损基线最高 **2.76×**；batch **46→57** / **40→50**）；[SPARTA](/papers/sparta-sparse-ternary-edge-llm-accelerator.md)（28 nm **13.9 mm²**；KV 流量 **4.1–4.8×**；Jetson 吞吐 **3.9×** / 能效 **8.3×**；vs FIGLUT/TeLLMe/MCBP 吞吐 **1.6–12.0×**）；[PaFeDSE](/papers/pafedse-pareto-feedback-microarch-dse.md)（相对 MoDSE 达目标 HV 最高少 **49.0%** 仿真；探索开销 **7.1×**；平均 90/95/99% HV **32.9 / 43.3 / 118.8** 次；PPA MAPE **0.731%**）。
* **Update**: [PagedAttention / vLLM](/concepts/pagedattention-vllm.md)、[End-to-End Memory Data Path](/concepts/end-to-end-memory-data-path.md)、[Numeric Formats](/concepts/numeric-formats-ai-hardware.md)、[DNN Accelerator Systolic Dataflow](/concepts/dnn-accelerator-systolic-dataflow.md)、[Superscalar CPU Research](/concepts/superscalar-cpu-research-2023-2026.md)、[Out-of-Order Execution](/concepts/out-of-order-execution.md)、[DSA Processor Design Trade-offs](/concepts/dsa-processor-design-tradeoffs.md)。
* **Indexes**: 手动同步 `papers/index.md`、`raw/papers/index.md`；未跑 `generate_indexes.py`。
* **Considered not ingested**: MCF（2610.34731）、DualPace（2610.33501）、Double KV Apple（2610.33076）、TMA Hopper（2610.34907）、Proba replace（2610.30448）、ChroNoC、MEERKAT、CCAaaS Meta；遗留 uGDS、UlaCache、RISK-KV、KVLearn、MFSA、PAGE404、DualColl、BaGuaLu-2、PlaneZip、TideKV、HyScale 继续挂候选。

## 2026-10-27

### Watch (morning)
* **Watch**: 2026-10-27（周二）Asia/Shanghai 论文巡检。arXiv **Mon 10/26** new 列表（cs.AR 7 新 + 交叉/替换，cs.DC 21 新 + 交叉/替换，cs.NI 无相关）。口径含 WSE/NoC/NoW/SoC/3D IC、LLM 架构/互连/加速器、agentic AI 硬件、超标量微架构、核内非线性运算加速（这两个新方向本轮无合格论文）。
* **Ingest**: TranSAGE（2610.32279，ASPLOS'27）、KVStream（2610.31827）、Embodied Emissions 2.5D vs 3D（2610.32830，imec）PDF + raw 摘录 stub；数字取自原文。
* **Creation** (papers): [TranSAGE](/papers/transage-spatial-accelerator-generation.md)（decode 比 A100 吞吐 **1.62×**、能效 **8.57×**；比 Gemmini/LEGO 最高 **11.33×**）；[KVStream](/papers/kvstream-parallel-storage-kv-cache.md)（距聚合带宽上界 **5%** 内，离线吞吐比 LMCache **1.49×**，突发 TTFT 降 **6.1×**）；[Embodied Emissions](/papers/embodied-emissions-2p5d-3d-chiplet-gpu.md)（2.5D 隐含碳 **+141%**，3D **+89%**；2.5D 仅快 **6.8–13.5%**）。
* **Update**: [DNN Accelerator Systolic Dataflow](/concepts/dnn-accelerator-systolic-dataflow.md)、[3D Stacking Technologies](/concepts/3d-stacking-technologies.md)、[SSD and NVMe Storage System](/concepts/ssd-nvme-storage-system.md)。
* **Schema**: SCHEMA tag taxonomy 新增 carbon。
* **Indexes**: 手动同步 `papers/index.md`、`raw/papers/index.md`；未跑 `generate_indexes.py`。
* **Considered not ingested**: Decode Late, Multiply Once（2610.31913，k-bit 权重按码分桶累加、最后乘一次的 SA-PE，作者声明恒等式非新，无 LLM 端到端数字）；PARIS（2610.32410，MSDF 内积并行，45 nm MNIST 级）；HyScale（2610.32057，learned sparse attention 长上下文训练，GLM-5.1 1M token 512×H20 比 Megatron 2.07×，偏系统软件）；Beyond Hotness（2610.32711，ARM SPE 分层内存刻画，摘要无量化）；Open ISA HPC 对比（2610.32632）；InferSlice（2610.32638，电信广域推理参考架构）；KnitTrans（2610.32389，RL 轨迹传输）；Tile-Based Decompression（2610.32695）。遗留 uGDS、UlaCache、RISK-KV、KVLearn、Proba、MFSA、PAGE404、DualColl、BaGuaLu-2、PlaneZip、TideKV 继续挂候选。

## 2026-10-26

### Watch (morning)
* **Watch**: 2026-10-26（周一）Asia/Shanghai 论文巡检。arXiv **Fri 10/23** new 列表（cs.AR 6 新 + 交叉/替换，cs.DC 12 新 + 交叉/替换；周一新列表尚未放出）。口径含 WSE/NoC/NoW/SoC/3D IC、LLM 架构/互连/加速器、agentic AI 硬件、超标量微架构、核内非线性运算加速（非线性方向本轮入 FlashAttention 长向量重排；超标量方向 Proba 预取器只挂候选）。
* **Ingest**: SnakeCharmer（2610.30990，MICRO'26）、FIGFLEX（2610.30480）、FlashAttention long-vector（2610.29489，上轮候选）PDF + raw 摘录 stub；数字取自原文。
* **Creation** (papers): [SnakeCharmer](/papers/snakecharmer-gpu-prefetch-backend-control.md)（比 Snake 性能 **+12.8%**、能效 **+20.8%**，**2.7 KB/SM**、**0.04 mm²**）；[FIGFLEX](/papers/figflex-mixed-precision-fp-int-gemm.md)（3-bit 吞吐/面积比 AxCore **1.56×**、FIGLUT **1.42×**；LLaMA-2-7B PPL **5.85/8.77**）；[FlashAttention long-vector](/papers/flashattention-long-vector-riscv.md)（硅上 cycle 降 **1.84–2.08×**，FP 利用率 **16.2%→29.7%**，FPGA **2.71×**）。
* **Update**: [In-Core Nonlinear Operator Acceleration](/concepts/in-core-nonlinear-operator-acceleration.md)、[Memory Hierarchy and Cache](/concepts/memory-hierarchy-cache.md)、[Numeric Formats](/concepts/numeric-formats-ai-hardware.md)。
* **Schema**: SCHEMA tag taxonomy 新增 prefetch、risc-v、vector-processor。
* **Indexes**: 手动同步 `papers/index.md`、`raw/papers/index.md`；未跑 `generate_indexes.py`。
* **Considered not ingested**: uGDS（2610.30868，开源用户态 GPU Direct Storage，batch 读带宽最高 12.12× GDS，LMCache 中位 TTFT 降 62.7%）；Proba（2610.30448，概率式 SMS 预取器，摘要无量化数字）；Apple Silicon 推理优化可移植性（2610.31479，NeurIPS'26 workshop 评测）；太空数据中心 MoE 无线供能（2610.30923）；Ray-by-Ray GPU 光追单元（2610.31630）；DRAM 地址映射逆向（2610.30397）；ARES RTL agent（2607.27879，替换）；MCP vs CLI（纯 agent 应用）。遗留 UlaCache、RISK-KV、KVLearn、MFSA、PAGE404、DualColl、BaGuaLu-2、PlaneZip、TideKV、uGDS 继续挂候选。

## 2026-10-23

### Watch (morning)
* **Watch**: 2026-10-23（周五）Asia/Shanghai 论文巡检。arXiv **Thu 10/22** new / Fri 列表。口径含 WSE/NoC/NoW/SoC/3D IC、LLM 架构/互连/加速器、agentic AI 硬件、超标量微架构、核内非线性运算加速（本轮这两个新方向无合格论文）。
* **Ingest**: HAWK（2610.29873）、MCCL（2610.17091，PACMNET/CoNEXT'26 replacement）、NanoCP（2605.21100，ASPLOS'27 replacement）PDF + raw 摘录 stub；数字取自原文。
* **Creation** (papers): [HAWK](/papers/hawk-gpu-npu-heterogeneous-kv-transfer.md)（同 SLO 吞吐差 ≤**7.88%**，功耗效率最高 **1.26×**、成本效率最高 **1.72×**；相对 host staging 最高 **27.69×**）；[MCCL](/papers/mccl-measurement-based-collective-communication.md)（灰障下训练时间最高 **4.99×**；热切换 ≈**12 ms**，开销 **<2%**、误差 **<1.2%**）；[NanoCP](/papers/nanocp-dynamic-context-parallelism-moe.md)（99% TPOT-SLO 下可持续请求率最高 **3.27×**，P99 TPOT 最高降 **2.01×**）。
* **Update**: [Heterogeneous Inference](/concepts/heterogeneous-inference.md)、[Disaggregated Inference](/concepts/disaggregated-inference.md)、[Prefill-Decode Resource Divergence](/concepts/prefill-decode-divergence.md)、[LLM Distributed Training Collectives](/concepts/llm-distributed-training-collectives.md)。
* **Indexes**: 手动同步 `papers/index.md`、`raw/papers/index.md`；未跑 `generate_indexes.py`。
* **Considered not ingested**: Reorienting Vector Axis / FlashAttention long-vector（2610.29489，RISC-V 2KB 向量寄存器 FlashAttention 改写，硅上 1.84–2.08× cycle）；UlaCache（2610.29820，稀疏 LLM serving 统一逻辑地址 KV）；RISK-KV（2610.29544，分布式推理选择性历史 KV 重建）；KVLearn（2610.28637，disaggregated serving 学习式 KV retention）；VHDLBench（纯 LLM 写 VHDL）；生物医学 nanowatt 滤波器 agent。遗留 MFSA、PAGE404、DualColl、BaGuaLu-2、PlaneZip、TideKV、FlashAttention long-vector、UlaCache、RISK-KV、KVLearn 继续挂候选。

## 2026-10-22

### Watch (morning)
* **Watch**: 2026-10-22（周四）Asia/Shanghai 论文巡检。arXiv **Wed 10/21** new 已放出（cs.AR 9 新 + 交叉/替换、cs.DC 18 新 + 交叉/替换、cs.ET 4 + 交叉、cs.PF 1 + 交叉/替换）。口径含 WSE/NoC/NoW/SoC/3D IC、LLM 架构/互连/加速器、agentic AI 硬件、超标量微架构、核内非线性运算加速（超标量本轮无；非线性方向 M3D-FLOW 的 LUT 非线性引擎作为案例补入）。
* **Ingest**: 3D-MoE（2610.26991）、Token-Energy Law（2610.28576）、M3D-FLOW（2610.27371，CASES'26 / TCAD）PDF + raw 摘录 stub；数字取自原文。
* **Creation** (papers): [3D-MoE](/papers/3d-moe-complementarity-nmp-moe-decode.md)（MoE 层比 EP 平均 **4.63×**，端到端比最强 NMP 基线 **1.58–1.86×**，逻辑 die 面积 **+2.11%**）；[Token-Energy Law](/papers/token-energy-law-llm-decode.md)（GH200/GB300 270 次留出执行误差 ≤**3.73%**；权重/KV 分开系数 GB300 最大误差 **0.887–2.137%**）；[M3D-FLOW](/papers/m3d-flow-monolithic-3d-pnm-normalizing-flow.md)（比已有 PNM ≥**6.6×** 性能、**3×** 能效；随机尾数乘法器面积 **13×**、功耗 **46×** 省）。
* **Update**: [3D-Stacked AI Chip](/concepts/3d-stacked-ai-chip.md)、[In-Core Nonlinear Operator Acceleration](/concepts/in-core-nonlinear-operator-acceleration.md)、[Prefill-Decode Resource Divergence](/concepts/prefill-decode-divergence.md)。
* **Schema**: SCHEMA tag taxonomy 新增 energy、load-balancing、stochastic-computing。
* **Indexes**: 手动同步 `papers/index.md`、`raw/papers/index.md`；未跑 `generate_indexes.py`。
* **Considered not ingested**: MLIPS（2610.27438，DSV4-Flash 稀疏注意力索引器跨层共享候选池，vLLM 实测 1.14–1.40×、GPU 能耗降 14.8–27.4%）；KPage（2610.28096，视频 DiT 块稀疏注意力跨块 K/V 页压实，比 NVIDIA BSA 几何均值 1.77×）；多节点 CPU 三值 LLM decode 同步（2610.28620，比 ik_llama.cpp 1.5–2.1×）；PID 推理服务器碳足迹（2610.27345，ICEdge'26）；KatoANN（2610.27508，CPU 矩阵引擎向量检索）；VS-Flash（2610.26960，计算型闪存向量检索）；BitMTP（2610.28500）；Intel Arc INT8 仿 DGEMM（2610.26945）；ZKPU（2610.27530）；Green Light 光子 Transformer 碳感知（2610.27376）；RTL 仿真日志加速（2610.27356）。遗留 MCCL、MFSA、PAGE404、ETH 2610.22035、DualColl、BaGuaLu-2、PlaneZip、OCS 信息几何、TideKV 继续挂候选。

## 2026-10-21

### Watch (morning)
* **Watch**: 2026-10-21（周三）Asia/Shanghai 论文巡检。arXiv **Tue 10/20** new 已放出（cs.AR 10+8 交叉、cs.DC 26+14 交叉、cs.ET 5+5、cs.PF 3+5）。口径含 WSE/NoC/NoW/SoC/3D IC、LLM 架构/互连/加速器、agentic AI 硬件、超标量微架构、核内非线性运算加速（本轮这两个新方向无合格论文）。
* **Ingest**: DuoPD（2610.26131）、MX-like Tensor Core（2610.26083）、KVCompass（2610.24179，POMACS）PDF + raw 摘录 stub；数字取自原文。
* **Creation** (papers): [DuoPD](/papers/duopd-hybrid-gpu-pnm-pd-disaggregation.md)（吞吐比 PD 分离最高 **2.23×**；PNM **6.51 mm²** / 空余 38.6 mm²）；[MX-like Tensor Core](/papers/mx-like-tensor-core-npu-codesign.md)（UE5M3 比 NVFP4-like 降 **25.3%** ΔPPL，**+0.06%** 面积 / **+0.49%** 功耗）；[KVCompass](/papers/kvcompass-internet-scale-prefix-cache-discovery.md)（P99 TTFT **1.3–14×**，吞吐最高 **4.7×**）。
* **Update**: [Disaggregated Inference](/concepts/disaggregated-inference.md)、[3D-Stacked AI Chip](/concepts/3d-stacked-ai-chip.md)、[Numeric Formats](/concepts/numeric-formats-ai-hardware.md)、[PagedAttention / vLLM](/concepts/pagedattention-vllm.md)。
* **Schema**: SCHEMA tag taxonomy 新增 near-memory-processing、npu、edge、numeric-format、prefix-cache、geo-distributed。
* **Indexes**: 手动同步 `papers/index.md`、`raw/papers/index.md`；未跑 `generate_indexes.py`。
* **Considered not ingested**: OCS 可重构拓扑信息几何框架（2610.25173，单作者理论框架，对比整数规划，缺系统级数字）；PlaneZip（2610.25033，PCIe 换出激活的位平面无损压缩，BF16 1.71×、重算开销降 31–47%，引擎 0.036 mm²，训练向）；SigmaTrace（2610.24328，CPU/GPU 发起 RDMA 可观测）；HEL（2610.24830，GPU 常驻运行时编排）；TideKV（2610.24499，分层分块 prefill 延迟淘汰 KV）；Conjugate Compilation（2610.25012，投机解码 agentic 协同编译）；Tiny Tapeout 2×2 int8 脉动 MAC（2610.24326）；SpikeDuet（2610.24677）；Ride/Raise/Wake 多层处理器轻线程放置理论（2610.25546）。遗留 MCCL（2610.17091）、MFSA（2610.19645）、PAGE404（2610.20962）、ETH 异构流水（2610.22035）、DualColl（2610.15704）、BaGuaLu-2（2610.23064）继续挂候选。

## 2026-10-20

### Watch (morning)
* **Watch**: 2026-10-20（周二）Asia/Shanghai 论文巡检。arXiv **Mon 10/19** new 已放出（cs.AR 9+3 交叉、cs.DC 10+10 交叉、cs.ET 3、cs.PF 3、cs.NI 7 + 替换）。cs.LG new 只按硬件/非线性关键词过滤，无合格。口径含 WSE/NoC/NoW/SoC/3D IC、LLM 架构/互连/加速器、agentic AI 硬件、超标量微架构、核内非线性运算加速（本轮这两个新方向无合格论文）。
* **Ingest**: Agentic KV Residency（2610.22863）、TileDRAM（2610.23767）、ArchAgent（2610.23724）、HBFSim MBZUAI（2610.23503，RACS'26）PDF + raw 摘录 stub；数字取自原文。
* **Creation** (papers): [Agentic KV Residency](/papers/agentic-kv-residency-m365-production.md)（全驻留约 **501.8 TB**，1 小时上限 **3.6×**；1/10 预算 LRU/FNU/MRR **62.9%/31.1%/13.6%**；跨部署复用 **88.9%→29.0%**）；[TileDRAM](/papers/tiledram-tile-to-dram-layouts-3d-dram-gpgpu.md)（行冲突 **75.7%→15.2%**，**1.77×**，六种组织 **2.20×**）；[ArchAgent](/papers/archagent-heterogeneous-system-design.md)（1 MW 等功耗 **1.93×**，第 18 次评估超爬山法 **1.65×**）；[HBFSim (MBZUAI)](/papers/hbfsim-hbm-hbf-llm-memory-hierarchy.md)（比 host DRAM **11.0–19.0×**，寿命 **2.0–6.9 年**）。
* **Update**: [Disaggregated Inference](/concepts/disaggregated-inference.md)、[End-to-End Memory Data Path](/concepts/end-to-end-memory-data-path.md)、[3D-Stacked AI Chip](/concepts/3d-stacked-ai-chip.md)、[DRAM and Memory System](/concepts/dram-memory-system.md)、[DSA Processor Design Trade-offs](/concepts/dsa-processor-design-tradeoffs.md)。
* **Schema**: SCHEMA tag taxonomy 新增 dram、workload-characterization、chip-design、design-space-exploration、simulator。
* **Indexes**: 手动同步 `papers/index.md`、`raw/papers/index.md`；未跑 `generate_indexes.py`。
* **Considered not ingested**: BaGuaLu-2（2610.23064，万卡 MoE 训练按批精确分配激活内存，12,288 GPU 上 1040B 参数、>2 EFlops、MFU 35%，相对 Megatron-Kuai/AdaPipe 1.14×/1.13×）；MailRail（2610.22890，IA3'26，节点级 credit 流控抗 incast，4096:1 下最高 1132×）；CMM-MP（2610.22716，CXL+以太网内存池设备，延迟 2.7 µs、23 GB/s）；BS-Spec（2610.22877，BFP 位共享自投机解码 + LUT 混合精度加速器，最高 1.9×）；MemLLM（2610.22579，存内 RAG 预计算 KV）；GUMPIM（2610.23406）；qGAMMA（2610.23222）；DIFFLET（2610.23047，Trainium 上 DiT 推理）；PairSight（2610.23086，GPU 共享算子干扰）；LLM 软错误幻觉（2610.22520）；MoA 三厂商 MPI（2610.22769）。遗留 MCCL（2610.17091）、MFSA（2610.19645）、PAGE404（2610.20962）、ETH 异构流水（2610.22035）、DualColl（2610.15704）继续挂候选。

## 2026-10-19

### Watch (morning)
* **Watch**: 2026-10-19（周一）Asia/Shanghai 论文巡检。arXiv **Fri 10/16** new 已放出（cs.AR 6、cs.DC 9、cs.ET 1、cs.PF 2、cs.NI 5 + 交叉/替换）；**Mon 10/19** 列表上海约 9:00 未放出，留待下轮。cs.LG new 只按硬件/非线性关键词过滤。口径含 WSE/NoC/NoW/SoC/3D IC、LLM 架构/互连/加速器、agentic AI 硬件、超标量微架构、核内非线性运算加速（本轮两个新方向各入库一篇）。
* **Ingest**: Meta × AMD MI350X（2610.22230，MICRO'26）、Remote KV tier for PCP prefill（2610.21500）、Multi-threshold activations（2610.21825）、CTMA（2610.21387）PDF + raw 摘录 stub；数字取自原文。
* **Creation** (papers): [Meta × AMD MI350X](/papers/meta-amd-mi350x-training-codesign.md)（相对直接移植最高 **1.5×**，十模型几何均值 **101.2%** of B200；Origami **93%**；LL64 AllGather/RS **2×**；高争用原子 >**10×** 慢→树归约 **4.34×**）；[Remote KV Tier](/papers/remote-kv-tier-context-parallel-prefill.md)（B*≈**2.53 GB/s**，T0≈**0.33 s**，<17k token 命中输给重算；GET **6.3×** 到 10.76 GB/s；p99 **83.32→0.67 s**）；[Multi-Threshold](/papers/multi-threshold-non-monotonic-activations-finn.md)（非单调只多几百 LUT；图级分解最高 **1.5×**；细粒度直实现 **58×**）；[CTMA](/papers/causal-top-down-microarchitecture-analysis.md)（CPI 不变耗时 >**100%**；幽灵态 SPEC2017 **+22.75%**）。
* **Creation** (concepts): [In-Core Nonlinear Operator Acceleration](/concepts/in-core-nonlinear-operator-acceleration.md)（新方向概念页，汇总 wiki 内 softmax/GELU/Norm 硬件案例）。
* **Update**: [GPU SIMT Architecture](/concepts/gpu-simt-architecture.md)、[LLM Distributed Training Collectives](/concepts/llm-distributed-training-collectives.md)、[PagedAttention / vLLM](/concepts/pagedattention-vllm.md)、[Disaggregated Inference](/concepts/disaggregated-inference.md)、[Superscalar CPU Research](/concepts/superscalar-cpu-research-2023-2026.md)、[Out-of-Order Execution](/concepts/out-of-order-execution.md)、[Numeric Formats](/concepts/numeric-formats-ai-hardware.md)。
* **Schema**: SCHEMA tag taxonomy 新增 superscalar、microarchitecture、out-of-order、branch-prediction、smt、performance-analysis、nonlinear、activation、fpga、recommendation、context-parallelism。
* **Indexes**: 手动同步 `papers/index.md`、`raw/papers/index.md`、`concepts/index.md`；未跑 `generate_indexes.py`。
* **Considered not ingested**: PAGE404（2610.20962，GH200 访问计数器页迁移侧信道，跨 MIG 隐蔽信道约 8,500 bit/s）；ETH 异构流水并行（2610.22035，NSDI'27，最高 2×）；Cyclotron（2610.20981，递推方程编译分布式通信）；GPipe 异构 makespan 精确界（2610.21815）；ReFlow（2610.21640，RL 后训练经验回放 2.06×）；Apple Neural Engine 逆向（2606.22283 替换版，303 页）；Helix Krylov FPGA（2610.21096）；Hardware-Software Leakage Contracts（2610.20754）；Minimum RISC-V FPGA（2610.21552）；LLM 覆盖率闭环数据完整性（2610.21570）；HyCo（2610.21436）；Geo KV 迁移（2610.22172）；PriorityFEC（2610.21390）。遗留 MCCL（2610.17091）、MFSA（2610.19645）、DualColl（2610.15704）继续挂候选。

## 2026-10-16

### Watch (morning)
* **Watch**: 2026-10-16（周五）Asia/Shanghai 论文巡检。arXiv **Thu 10/15** new 已放出（cs.AR 10、cs.DC 6+交叉；cs.ET/PF/NI 同步扫）；**Fri 10/16** 列表上海约 9:00 仍未单独放出（recent 最新公告日停在 Thu 10/15）。遗留候选 DualColl/LizTail/MCCL/FastEEP 一并深挖。口径含 WSE/NoC/NoW/SoC/3D IC、LLM 架构/互连/加速器、agentic AI 硬件、超标量微架构、核内非线性运算加速（本轮无合格非线性/超标量论文）。
* **Ingest**: LizTail（2610.16159）、FastEEP（2610.18451）、CacheSmith（2610.18925）、Grace–Blackwell UM（2610.20354）PDF + raw 摘录 stub；数字取自原文。
* **Creation** (papers): [LizTail](/papers/liztail-segment-reconfigurable-systolic-arrays.md)（LLM decode 几何均值 **25.67×**，CNN **5.02×**，EDP 最高 **38.23×**）；[FastEEP](/papers/fasteep-intra-instance-elastic-ep-moe-serving.md)（相对 vLLM Elastic EP **4.5–11.7×**，几何均值 **7.0×**）；[CacheSmith](/papers/cachesmith-adaptive-kv-reuse-rag-slo.md)（quality-gated SLO 最高 **+27.5%**，P99 TTFT 最高 **−86%**）；[Grace–Blackwell UM](/papers/grace-blackwell-unified-memory-placement-microbenchmarks.md)（HBM triad **3963 GB/s** vs host-mapped **304**；冷 **14.1** vs prefetch/reuse **4606/4504**；125% 超订 **968/1214**）。
* **Update**: [DNN Accelerator Systolic Dataflow](/concepts/dnn-accelerator-systolic-dataflow.md)、[End-to-End Memory Data Path](/concepts/end-to-end-memory-data-path.md)、[PagedAttention / vLLM](/concepts/pagedattention-vllm.md)、[LLM Distributed Training Collectives](/concepts/llm-distributed-training-collectives.md)、[DRAM and Memory System](/concepts/dram-memory-system.md)。
* **Indexes**: 手动同步 `papers/index.md`、`raw/papers/index.md`；未跑 `generate_indexes.py`。
* **Considered not ingested**: MCCL（2610.17091，测量闭环 CCL，灰故障下训练最高 4.99×，原型热切换 ≈12 ms；本轮优先硬件/EP/KV/UM）；MFSA（2610.19645，多格式脉动 + OBSR，MX 面积开销相对朴素实现 −64.2%）；DualColl（2610.15704，分数树打包 AllReduce 近似最优，无集群实测吞吐）；JointServe（2610.19822，多模型 agent 显存驻留）；ATTUNE（2610.17528）；Scaling LLM Inference Parallelism（2610.19405）；GPU Goldmines WebGPU（2610.17321）；From Prompts to Silicon / AI-HDL（2610.18891，LLM 辅助芯片设计工具链）；TALU（2610.19277）；Primus Projection（2610.19423）。

## 2026-10-15

### Watch (morning)
* **Watch**: 2026-10-15（周四）Asia/Shanghai 论文巡检，补扫前两轮未放出的列表。arXiv pastweek 显示公告日为 Mon 10/12 后直接到 **Wed 10/14**，没有单独的 Tue 10/13 列表（10/14 一期覆盖两天投稿：cs.AR 18+5、cs.DC 42+34、cs.PF 7+9、cs.NI 31）；周四 10/15 列表上海 9:00 仍停在 10/14。cs.LG new 只按硬件/非线性关键词过滤。口径含 WSE/NoC/NoW/SoC/3D IC、LLM 架构/互连/加速器、agentic AI 硬件、超标量微架构、核内非线性运算加速（本轮无合格非线性/超标量论文）。
* **Ingest**: FORGE（2610.16890）、HBM2 power（2610.14244）、SP-Allreduce（2610.16387）、API-level memory model / rocSHMEM（2610.16190）PDF + raw 摘录 stub；数字取自原文。
* **Creation** (papers): [FORGE](/papers/forge-procedural-weight-generation-sparse-moe.md)（专家 FFN **2.3–3.2×**，KV 容量 **1.2–2.6×**，系统吞吐 **1.3–2.8×**，RGU **0.032 mm²/SM**）；[HBM2 power](/papers/hbm2-power-characterization-real-chips.md)（读/refresh **3.1×**，超 JEDEC IDD4R **23.6%**，Ayna MAPE **7.6–8.1%**）；[SP-Allreduce](/papers/sp-allreduce-symmetric-tree-tori.md)（方环面 **1.19×**、长条 **1.65×**、HyperX **14.82×**）；[API-level memory model](/papers/api-level-memory-model-multi-gpu-communication.md)（RS **2.48×**、GEMM+RS **1.77×**、DeepEP **1.18×**）。
* **Update**: [GPU SIMT Architecture](/concepts/gpu-simt-architecture.md)、[DRAM and Memory System](/concepts/dram-memory-system.md)、[Mesh and Torus Topology](/concepts/mesh-torus-topology.md)、[MPI Reduce/AllReduce Algorithms](/concepts/mpi-reduce-allreduce-algorithms.md)、[Memory Consistency Model](/concepts/memory-consistency-model.md)、[LLM Distributed Training Collectives](/concepts/llm-distributed-training-collectives.md)。
* **Indexes**: 手动同步 `papers/index.md`、`raw/papers/index.md`；未跑 `generate_indexes.py`。
* **Considered not ingested**: DualColl（2610.15704，分数树打包 AllReduce 近似最优，摘要无实测数字）；LizTail（2610.16159，分段可重构脉动阵列，LLM decode 几何均值 25.67× vs TPU-like）；MCCL（2610.17091，测量闭环 CCL，灰故障下训练最高 4.99×）；FastEEP（2610.18451，EP 组实例内弹性伸缩 4.5–11.7×）；AgentWeave（2610.14804，agent 流分解）；Prorsa（2610.16592，agentic RL 的 PD 分离）；Hybrid 模型 KV/SSM 状态内存组织（2610.15755）；分层 KV 集群性能模型（2610.15366）；DTU 在线数据布局变换（2610.15193）；Graphcore IPU 脉冲网络仿真（2610.18217）；CSNB SDC 检测（2610.18557）；chiplet DSE + LLM 贝叶斯优化（2610.14612）。

## 2026-10-14

### Watch (morning)
* **Watch**: 2026-10-14（周三）Asia/Shanghai 论文巡检。arXiv cs.AR/cs.DC/cs.ET/cs.PF/cs.NI 的 new 与 recent 页上海 9:05 仍停在 **Mon 10/12**，周二、周三列表都未放出（export API 查询超时），本轮改为处理 10/13 遗留候选并用 WebSearch 补查 NoC/chiplet、晶圆级/混合键合、超标量、非线性单元近两月论文，命中均已入库或超出窗口。
* **Ingest**: Ember（2610.13408）、Adaptive DHiSparse（2610.13708）PDF + raw 摘录 stub；数字取自原文。
* **Creation** (papers): [Ember](/papers/ember-uvm-oversubscription-discrete-gpu.md)（1.5× 超订比 UVM **6.8–10.6×**，LLM 生成 **4.7–16×**，GH200 约 **3.5×**）；[Adaptive DHiSparse](/papers/adaptive-dhisparse-speculative-hierarchical-kv.md)（GLM-5.3 每 decode GPU **793 tok/s**，HiSparse **1.45×**；同延迟并发最高 **4×**）。
* **Update**: [End-to-End Memory Data Path](/concepts/end-to-end-memory-data-path.md)、[DSpark Speculative Decoding](/concepts/dspark-speculative-decoding.md)。
* **Indexes**: 手动同步 `papers/index.md`、`raw/papers/index.md`；未跑 `generate_indexes.py`。
* **Considered not ingested**: Helios（2603.04797，MICRO'26 混合键合 3D-DRAM 近存服务加速器，含在线 softmax 单元；预印本 3 月已出，超出窗口）；ATLAS 3D-DRAM 模拟器（MICRO'26，此前已跳过）；LightningRMS（GLSVLSI'26 RMSNorm FPGA 加速器，6 月）；Speculative Branch Resolution（2601.13804，1 月）；SlackSwap、UMA 共享刻画等 10/13 遗留项维持不入库。

## 2026-10-13

### Watch (morning)
* **Watch**: 2026-10-13（周二）Asia/Shanghai 论文巡检。arXiv **Mon 10/12** new + 交叉：cs.AR 6+4、cs.DC 12+7、cs.ET 1+4、cs.PF 1+2、cs.NI 8+2；周二 10/13 列表上海 9:10 仍未放出，留待下轮。WebSearch 补近两周 MICRO'26/非线性单元，命中均为已入库或较早论文。口径含 WSE/NoC/NoW/SoC/3D IC、LLM 架构/互连/加速器、agentic AI 硬件、超标量微架构、核内非线性运算加速（本轮非线性方向仅 Threshold Gating 一篇，硬件部分只有参考电路拓扑，未入库）。
* **Ingest**: CacheFlex（2610.12940）、PCM（2610.13130）、GraphTok（2610.13325）、ByteExpress（2610.12815）PDF + raw 摘要 stub；数字取自原文。
* **Creation** (papers): [CacheFlex](/papers/cacheflex-l2-scratchpad-scalable-vector.md)（VL=16 GEMM **1.44×**、能耗 **−40%**）；[PCM](/papers/pcm-programmable-congestion-management-rdma-nic.md)（CX-8 **48/256** 线程、UCCL **1.56 Tbit/s**）；[GraphTok](/papers/graphtok-gpu-tokenization-agentic-serving.md)（TTFT **2.1–2.4×**、**518 req/s**）；[ByteExpress](/papers/byteexpress-rdma-deployment-inference-training.md)（推理 P99 **−43.7%**、训练 push P99 **−74.0%**）。
* **Update**: [Memory Hierarchy & Cache](/concepts/memory-hierarchy-cache.md)、[Out-of-Order Execution](/concepts/out-of-order-execution.md)、[Network Interface & System Design](/concepts/network-interface-and-system-design.md)、[PagedAttention / vLLM](/concepts/pagedattention-vllm.md)。
* **Indexes**: 手动同步 `papers/index.md`、`raw/papers/index.md`；未跑 `generate_indexes.py`。
* **Considered not ingested**: Threshold Gating（2607.03148，激活函数统一为阈值门控，模拟存内计算仅给参考拓扑）；Ember（2610.13408，UVM 超订 1.5× 下 6.8–10.6×）；Adaptive DHiSparse（2610.13708，分层稀疏 KV + 投机解码）；SlackSwap（2610.13003，按 host 链路预算换出/重算激活）；CPU-GPU UMA 共享刻画（2610.13125，EuroSys'27）；跨区域 AIDC + OCS 迁移调度（2610.13061）；VortexSynth（2610.12661）；TPCS（2610.13067）；Minions（2610.12970）；CompileMask（2610.13474）。

## 2026-10-12

### Watch (morning)
* **Watch**: 2026-10-12（周一）Asia/Shanghai 论文巡检，补 10/9 失败欠账。arXiv cs.AR/cs.DC pastweek：**Thu 10/8、Fri 10/9** 两日 new + 交叉（cs.AR 8+9、cs.DC 22+12）；10/7 列表遗留候选 Ofan 一并处理；周一 10/12 新列表上海 9 点前未放出。口径含 WSE/NoC/NoW/SoC/3D IC、LLM 架构/互连/加速器/chiplet、agentic AI 硬件，以及新增超标量微架构、核内非线性运算加速（本轮无合格非线性加速论文）。
* **Ingest**: Ofan（2610.07230）、Expert Coupling（2610.09372）、Zepp（2610.11158）、CacheFit（2610.10579）PDF + raw 摘录 stub；数字取自原文。
* **Creation** (papers): [Ofan](/papers/ofan-destination-aware-load-balancing-ai-training.md)（CCT 膨胀降 **16–39×**）；[Expert Coupling](/papers/expert-coupling-moe-pretraining-all-to-all.md)（all-to-all **1.16–2.63×**，step 最高 **1.41×**）；[Zepp](/papers/zepp-distributed-moe-serving-relaxed-balance.md)（vs 最快基线最高 **2.78×**、几何均值 **1.86×**）；[CacheFit](/papers/cachefit-cost-aware-llc-replacement.md)（Fit-MPPPB 存储 **−60.3%**、IPC **+1.1%**）。
* **Update**: [LLM Distributed Training Collectives](/concepts/llm-distributed-training-collectives.md)、[Clos / Fat-Tree](/concepts/clos-fat-tree-topology.md)、[Memory Hierarchy & Cache](/concepts/memory-hierarchy-cache.md)。
* **Indexes**: 手动同步 `papers/index.md`、`raw/papers/index.md`；未跑 `generate_indexes.py`。
* **Considered not ingested**: CHiRP (2610.07685，MICRO'20 旧文上传，TLB 替换 MPKI −28.21%)；DynaTE (2610.11284，扩散 LLM 动态 token 执行)；PageWeaver (2610.11201，稀疏注意力 KV 引导查询合并)；50M token 长期记忆 (2610.10845)；CoMoE (2610.09424，消费级 GPU MoE)；混合 XPU 卸载训练 (2610.09657)；vLLM-Omni 技术报告 (2610.09307)；3D-DRAM PIM 动态规划编译 (2610.09156)；SUSpMV (2610.10403，HBM FPGA SpMV)；BenchmarkAnything (2610.09447，agent 生成微架构基准)；DEX (2610.11748，MSDF 逐位早退)；RFChipAgent (2610.10858)；ReSAFT (2610.09999)；CXDVirt (2610.08899)。

## 2026-10-08

### Watch (morning)
* **Watch**: 2026-10-08 Asia/Shanghai AI infra 论文巡检。arXiv cs.AR/cs.DC **new = Wed 10/7**（cs.AR 18 新 + 交叉/替换；cs.DC 18 新 + 交叉/替换）。口径含 WSE/NoC/NoW/SoC/3D IC、LLM architecture/interconnect/accelerator/chiplet 与 **agentic AI architecture / chip design**。去重：HBF 已有 characterizing-hbf / hotcold / hbflex / dash 页，Lachesis 放置依据（寿命）不同；Terracotta 2610.06475 昨日已入库；其余新候选 grep 未命中。
* **Ingest**: Lachesis PDF + stub（arXiv:2610.08378）；DynaCore（2610.07443）；T-CCL（2610.07098，SC'26 Workshops）；NCCL M2N（2610.07516）。量化数字均复核自本地原文 PDF。
* **Creation** (papers): [Lachesis](/papers/lachesis-lifetime-aware-kv-hbm-hbf.md)（HBF 寿命 vs HBM-first **1.19–3.13×**，**3.3–12.2** device-years）；[DynaCore](/papers/dynacore-shape-adaptive-disaggregated-quantization.md)（TTFT vs FIGLUT/Planaria **3.50×/2.97×**，TPOT **36.55×/8.02×**）；[T-CCL](/papers/t-ccl-tma-collective-communication.md)（vs NCCL 最高 **2.4×**，受限预算 **3.42×**；vLLM 最高 **1.31×**）；[NCCL M2N](/papers/nccl-m2n-layout-topology-aware-resharding.md)（单层最高 **7.9×**；DeepSeek-V3 权重同步 **5.78→2.77 s**）。
* **Update**: [End-to-End Memory Data Path](/concepts/end-to-end-memory-data-path.md)、[LLM Distributed Training Collectives](/concepts/llm-distributed-training-collectives.md)、[M2N Communication](/concepts/m2n-communication.md)、[DNN Accelerator Systolic Dataflow](/concepts/dnn-accelerator-systolic-dataflow.md)、[Prefill-Decode Divergence](/concepts/prefill-decode-divergence.md)。
* **Indexes**: 手动同步 `papers/index.md`、`raw/papers/index.md`；未跑 `generate_indexes.py`。
* **Considered not ingested**: Ofan (2610.07230，胖树目的地感知交换机负载均衡，CCT 膨胀降 16–39×，下轮候选)；fbnic (2610.07644，Meta 自研多主机网卡运维，NSDI'27，偏运维)；NeMo-DCR (2610.08430，agentic RL 增量 bit-exact refit，1T 3% 变化 150 s vs 87.5 min)；TRANSIT (2610.07593，CPU DRAM 透明扩展训练显存)；ECO (2610.08373，AFD 能耗配置 BO，−40.5%)；Cascadia (2610.07219，975B MoE 跑在 11 台 AI PC)；TraceDSE (2610.07191，MLCAD'26，agent 做异构 SoC DSE)；ActTune (2610.08444，VLA 精度/DVFS)；SVRF (2610.07078)、Trail (2610.08483)、gem5 计算型 DRAM (2610.08186)、DySCo (2610.08268)、多 agent 持久记忆评测 (2610.07782) 等非本轮主线。

## 2026-10-07

### Watch (morning)
* **Watch**: 2026-10-07 Asia/Shanghai AI infra 论文巡检。arXiv cs.AR/cs.DC **new = Tue 10/6**（cs.AR 23 条含交叉/替换；cs.DC 68 条）。口径含 WSE/NoC/NoW/SoC/3D IC、LLM architecture/interconnect/accelerator/chiplet 与 **agentic AI architecture / chip design**。去重：2608.24637（晶圆级光互连热调谐）、2609.39131（HBF）已有页，2609.14643（BigMoMo）log 已提；新候选 grep 均未命中。
* **Ingest**: VLA workload characterization PDF + stub（arXiv:2610.05062，ASPLOS'27）；HiNa-MoE（2610.05123，PACT'26）；Parallelism compute–comm trade-offs（2610.05305）；Terracotta（2610.06475，MICRO 2026 扩展版）。量化数字均复核自本地原文 PDF。
* **Creation** (papers): [VLA Workload Characterization](/papers/vla-workload-characterization-embodied-ai.md)（Orin 降频省能 **24–32%**、Thor **1–4%**；重叠执行精度 **−56 pp**/速度 **3.9×**/能耗 **5.1×**）；[HiNa-MoE](/papers/hina-moe-cpu-amx-moe-inference.md)（FFN 最高 **3.37×**；端到端 decode 最高 **2.09×**）；[Parallelism Trade-offs](/papers/llm-inference-parallelism-compute-comm-tradeoffs.md)（prefill TP8 约 **40%** TTFT 在 NCCL；decode 有效 NVLink ~**150 GB/s**）；[Terracotta](/papers/terracotta-flexible-dram-interface-controller.md)（保留 **>96%** 定制收益；面积 **0.03%**、功耗 **0.56%**）。
* **Update**: [Heterogeneous Inference](/concepts/heterogeneous-inference.md)、[Prefill-Decode Divergence](/concepts/prefill-decode-divergence.md)、[Parallelism Transition Point](/concepts/parallelism-transition-point.md)、[DRAM and Memory System](/concepts/dram-memory-system.md)。
* **Indexes**: 手动同步 `papers/index.md`、`raw/papers/index.md`；未跑 `generate_indexes.py`。
* **Considered not ingested**: PhaseGate (2610.04537，M4 UMA 上按 LLM 阶段准入 CPU 检索；检索吞吐 **2.0×**，NeurIPS workshop，与 EdgeAgent 同向)；Nexus (2610.05709，云-边 agent 执行平台，软件)；SparseCraft (2610.05037，LLM agent 闭环改 Gemmini RTL；周期少 **2.1×**，A3@MICRO workshop，用 agent 做设计而非为 agent 设计硬件)；MOLT (2610.05748，serving 与微调细粒度共享显存)；LearnSched (2610.06212，agent 自进化调度)；RetainZ (2610.05554，ZNS SSD 检查点放置)；RL-PDN (2610.06148，供电网络 RL 优化)；Alkaid (2610.04808)、AID (2610.04801)、CommuteProp (2610.05105)、SyclKittens (2610.04277)、HLS 修复/VHDL 基准等非本轮主线。

## 2026-10-06

### Watch (morning)
* **Watch**: 2026-10-06 Asia/Shanghai AI infra 论文巡检。arXiv cs.AR/cs.DC **new = Mon 10/5**（cs.AR 13 新 + 4 交叉 + 3 替换；cs.DC 16 新 + 交叉/替换；Tue 10/6 列表上海 9 点仍未放出）。口径含 WSE/NoC/NoW/SoC/3D IC、LLM architecture/interconnect/accelerator/chiplet 与 **agentic AI architecture / chip design**。去重 MegaFlux/GPU-initiated comm/RapidMoE/HBF/ThunderEP/HAPMoE 等，新候选 grep 均未命中。
* **Ingest**: Divide and Conquer MCM GPU PDF + stub（arXiv:2610.03061）；RailWave（2610.03415）；AFORE（2610.03203）；EdgeAgent（2610.03394，ASPLOS'27）。量化数字均复核自本地原文 PDF。
* **Creation** (papers): [MCM GPU Divide and Conquer](/papers/mcm-gpu-divide-and-conquer-disaggregation.md)（16-chiplet Torus/256 SM vs 同算力 SOTA MCM 性能 **2.40×**、能耗 **−4.45×**；Ring 16/64 chiplet 跌破单片 **50%/10%**）；[RailWave](/papers/railwave-ep-rail-incast-scheduling.md)（P50 通信 H800 **2.02–5.84×**、H20 **1.74–4.36×**；同需求 incast 延迟 **+67.1%**）；[AFORE](/papers/afore-afd-expert-reconfiguration.md)（吞吐 **+10.1–17.6%**、P95 ITL **−7.1–9.5%** vs 最强基线；迁移 0 暴露）；[EdgeAgent](/papers/edgeagent-uma-multi-agent-edge-inference.md)（UMA 执行 **1.29×**、极端工具停顿 makespan **1.77×**）。
* **Update**: [Flattened Butterfly](/concepts/flattened-butterfly-topology.md)、[Interconnection Network Design Space](/concepts/interconnection-network-design-space.md)、[LLM Distributed Training Collectives](/concepts/llm-distributed-training-collectives.md)、[Disaggregated Inference](/concepts/disaggregated-inference.md)、[Heterogeneous Inference](/concepts/heterogeneous-inference.md)。
* **Indexes**: 手动同步 `papers/index.md`、`raw/papers/index.md`；未跑 `generate_indexes.py`。
* **Considered not ingested**: Hardware-Native Joint Sparse-Quantization for Trillion-Scale MoE (2610.02241，SpTC 稀疏量化 grouped GEMM；B200 kernel 最高 1.65×，偏压缩算法)；FlashAttention on Blackwell Fixed-Shift Softmax (2610.02229，TLX 几何均值 +7.3%，kernel 增量)；Backside Clock Meshes for 2 nm BSPDN (2610.02401，背面时钟网格 skew −45%，物理设计)；RAPID Row-Parallel PIM in DRAM (2610.02502)；Coda coding-agent serving (2610.03088，准入调度软件)；VenusRL agentic RL (2610.03286，最高 4.24× 训练，软件框架)；ServeTwin (2610.02732，分布式 serving 模拟器)；WakeKV (2610.02713)、BCR (2610.02233)、CORE (2610.02235) KV 压缩/复用算法；CUDA→Tenstorrent Blackhole MLIR 迁移 (2610.02658)；100 MW AI 集群功耗管理 (2605.24461 替换版)。

## 2026-10-05

### Watch (morning)
* **Watch**: 2026-10-05 Asia/Shanghai AI infra 论文巡检。arXiv cs.AR/cs.DC **new = Fri 10/2**（Mon 10/5 美东列表上海早晨尚未放出；相对 10/2 早报当时仅到 Thu 10/1）。口径含 WSE/NoC/NoW/SoC/3D IC、LLM architecture/interconnect/accelerator/chiplet 与 **agentic AI architecture / chip design**。去重 HBF-char/ThunderEP/HAPMoE/MoK/Purlin 等；cs.AR 交叉列表 2608.24637（晶圆级光互连热调谐）已有页。
* **Ingest**: MegaFlux PDF + stub（arXiv:2610.00671）；GPU-Initiated Communication Dissected（2610.01380）；RapidMoE（2610.01265，EuroSys'27）。量化数字均复核自本地原文 PDF。
* **Creation** (papers): [MegaFlux](/papers/megaflux-skew-resilient-moe-megakernels.md)（8×B200 前向/反向几何均值 **1.45×/1.28×**，峰值 **2.14×/2.64×**；vLLM DeepSeek-V4-Pro prefill 中位 **1.13–1.26×**）；[GPU-Initiated Communication Dissected](/papers/gpu-initiated-communication-dissected.md)（最小 GPU 路径发起 **0.7 µs**/完成 **4.0 µs**；库额外最高 **4.6 µs**；~3000 连接 all-to-all 丢 **59%** NIC 消息率）；[RapidMoE](/papers/rapidmoe-residual-offloading-moe-inference.md)（decode 最高 **3.5×**、prefill 最高 **2.1×**；峰值 DRAM **240 GB** vs KTransformers **385 GB**）。
* **Update**: [MegaMoE Kernel](/concepts/megamoe-kernel.md)、[LLM Distributed Training Collectives](/concepts/llm-distributed-training-collectives.md)、[Heterogeneous Inference](/concepts/heterogeneous-inference.md)、[Network Interface and System Design](/concepts/network-interface-and-system-design.md)。
* **Indexes**: 手动同步 `papers/index.md`、`raw/papers/index.md`；未跑 `generate_indexes.py`。
* **Considered not ingested**: Leto (2610.00687，训练 in-place 故障恢复；恢复快 **3.6–6.5×**，偏可靠性软件)；MoE-CORE (2610.01950，NPU 内存受限专家驻留/预取，与 RapidMoE 同向但对比口径不齐)；Serving a Revisable World (2610.01160，可中断 agent 的版本化执行，vLLM 控制面软件；修订后 TTFT 中位 −17.1%)；ePACT (2610.01784，能耗承诺跟踪)；ShatterQuant (2610.00207，16nm 块级混合精度脉动 Transformer 加速器，评测在 ViT/DiT 非 LLM)；EdgeDAE (2610.00311，VLA 扩散动作 FPGA-GPU)；Redundancy Meets Synergy (2610.00558，MoE 专家选择算法)；CONFERM CGRA / Catscan / ZTA-Q 等非本轮主线。

## 2026-10-02

### Watch (morning)
* **Watch**: 2026-10-02 Asia/Shanghai AI infra 论文巡检。arXiv cs.AR/cs.DC **new = Thu 10/1**（相对 10/1 早报当时仅到 Wed 9/30）。口径含 WSE/NoC/NoW/SoC/3D IC、LLM architecture/interconnect/accelerator/chiplet 与 **agentic AI architecture / chip design**。去重 MoK/Janus/Purlin/SPLASH-layouts/SpecStream/SPIMOE/RR-Evict 等。
* **Ingest**: Characterizing HBF PDF + stub（arXiv:2609.39131）；ThunderEP（2609.40093）；HAPMoE（2609.39350）。量化数字均复核自本地原文 PDF。
* **Creation** (papers): [Characterizing HBF](/papers/characterizing-hbf-llm-serving.md)（完成时间相对 HBM-only **−36.1–87.0%**；能耗最高 **−55.8%**；寿命 **4.77→14.82 年**）；[ThunderEP](/papers/thunderep-pcie-consumer-gpu-moe.md)（dispatch/combine vs NCCL **2.00×/1.53×**；prefill 最高 **1.66×**、decode 最高 **1.26×**）；[HAPMoE](/papers/hapmoe-heterogeneity-aware-moe-parallelism.md)（e2e 训练吞吐最高 **3.2×**；非均匀 PP 再最高 **+78%**；搜索 **<1 分钟**）。
* **Update**: [End-to-End Memory Data Path](/concepts/end-to-end-memory-data-path.md)、[Memory Hierarchy and Cache](/concepts/memory-hierarchy-cache.md)、[LLM Distributed Training Collectives](/concepts/llm-distributed-training-collectives.md)、[Heterogeneous Inference](/concepts/heterogeneous-inference.md)。
* **Indexes**: 手动同步 `papers/index.md`、`raw/papers/index.md`；未跑 `generate_indexes.py`。
* **Considered not ingested**: SpecScale (2609.39334，TTS 投机服务；MATH 上吞吐 vs naive/FastTTS **2.18×/1.87×**，相对 SpecStream/SPECTRA/DynBranch 增量偏搜索树服务软件)；Provenance-blind KV (2609.38706，共享 KV 正确性/合约，非体系结构主线)；Cascadia (2609.38697，AIPC 无控制面 serving)；HPC-for-Agents (2609.38723，测量/展望)；Vosti (2609.38981，确定性推理形式化)；NDS (2609.38454，通用近数据 strand)；Cobalt/CadenceRL/DScale/vSkipper/MEDEM/Joint MoE sim 等昨日已列理由仍适用；cs.AR STELLA CGRA / HLS pragma LLM 等非本轮主线。

## 2026-10-01

### Watch (morning)
* **Watch**: 2026-10-01 Asia/Shanghai AI infra 论文巡检。arXiv cs.AR/cs.DC **new = Wed 9/30**（相对 9/30 早报当时仅到 Tue 9/29）。口径含 WSE/NoC/NoW/SoC/3D IC、LLM architecture/interconnect/accelerator/chiplet 与 **agentic AI architecture / chip design**。去重 SpecStream/SPIMOE/RR-Evict/EAServe/DynBranch/KV-SoK/HBF-Sim 等。
* **Ingest**: Mixture-of-Kittens PDF + stub（arXiv:2609.36070）；Janus（2609.36938）；Purlin（2609.36954）；SPLASH-layouts（2609.37626，**异文于**既有 HBF-SPLASH 2609.23816）。量化数字均复核自本地原文 PDF。
* **Creation** (papers): [Mixture-of-Kittens](/papers/mixture-of-kittens-moe-megakernel-nvl72.md)（vs 最强公开基线最高 **2.37×**；512 GPU 生产 e2e **1.41×**）；[Janus](/papers/janus-agentic-ssd-sparse-kv.md)（TTFT 最高 **1.57–3.69×**，均值 **1.22–1.85×**；关键路径 SSD I/O **<6.5%**）；[Purlin](/papers/purlin-collectives-orchestration-datapath.md)（集体延迟最高 **5.14×**、带宽 **4.50×**；SGLang 离线均值 **1.13×**/最高 **1.37×**，在线交互最高 **2.85×**）；[SPLASH-layouts](/papers/splash-switching-parallel-layouts-attention.md)（吞吐 **1.3–1.73×**；中位切换 **<0.51%** step；DOP KV 容量 **+27–60%**）。
* **Update**: [NVLink/NVSwitch](/concepts/nvlink-nvswitch-scale-up-fabric.md)、[LLM Distributed Training Collectives](/concepts/llm-distributed-training-collectives.md)、[Memory Hierarchy and Cache](/concepts/memory-hierarchy-cache.md)、[End-to-End Memory Data Path](/concepts/end-to-end-memory-data-path.md)、[Disaggregated Inference](/concepts/disaggregated-inference.md)、[FlashMoE Kernel](/concepts/flashmoe-kernel.md)。
* **Indexes**: 手动同步 `papers/index.md`、`raw/papers/index.md`；未跑 `generate_indexes.py`。
* **Considered not ingested**: Cobalt (2609.36959，专家共激活布局；相对 MoK 同日 MoE 训练增量偏 EP 放置)；CadenceRL (2609.36899，异构 RL rollout 调度)；DScale (2609.37532，block-diffusion 投机，相对 SpecStream/SPECTRA/DSpark 增量偏软件)；vSkipper (2609.37062，层跳过 serving 插件)；MEDEM (2609.37399，多引擎加速器 DSE)；MemExplorer (2604.16007 replaced，agentic NPU 异构内存综合)；Scepsy (2604.15186 replaced，agentic 工作流 GPU 分配)；ParaAnya (2609.36522，扩散并行采样缓存)；Joint MoE topology sim (2609.37828，仿真剖析)；FP64/INT8/FP4 Ozaki (2609.37693，数值仿真)；昨日已列 EfficientAgent/PackServe/CascadeEP/TopoEP/VarioPath 等仍适用。

## 2026-09-30

### Watch (morning)
* **Watch**: 2026-09-30 Asia/Shanghai AI infra 论文巡检。arXiv cs.AR/cs.DC **new = Tue 9/29**（Wed 9/30 美东列表上海早晨尚未放出）。相对 9/29 早报已扫 Fri 9/25+Mon 9/28。口径含 WSE/NoC/NoW/SoC/3D IC、LLM architecture/interconnect/accelerator/chiplet 与 **agentic AI architecture / chip design**。去重 EAServe/DynBranch/KV-SoK/HBF-Sim/HeteroReason/Fancy Eviction 等。
* **Ingest**: SpecStream PDF + stub（arXiv:2609.33184）；SPIMOE（2609.34612，ICCAD’26）；RR-Evict（2609.32278）。量化数字均复核自本地原文 PDF。SCHEMA 标签新增 `pim`。
* **Creation** (papers): [SpecStream](/papers/specstream-resource-efficient-speculative-decoding.md)（vs 卸荷基线 Qwen3 **1.41×** / InternLM2.5 **1.32×**；同 GPU 每 GPU 吞吐均值 **+55.4%**）；[SPIMOE](/papers/spimoe-hybrid-sparsity-reasoning-moe-pim.md)（vs A100 最高 **8.35×**；MoE FFN vs PIMoE 最高 **3.33×**）；[RR-Evict](/papers/rrevict-prefix-cache-eviction-agentic.md)（vs LRU P99 TTFT 最高 **−75.4%**、P99 uncached 最高 **−65.7%**）。
* **Update**: [DSpark Speculative Decoding](/concepts/dspark-speculative-decoding.md)、[Memory Hierarchy and Cache](/concepts/memory-hierarchy-cache.md)、[End-to-End Memory Data Path](/concepts/end-to-end-memory-data-path.md)、[Disaggregated Inference](/concepts/disaggregated-inference.md)、[Fancy Eviction](/papers/fancy-eviction-llm-prefix-cache.md)。
* **Indexes**: 手动同步 `papers/index.md`、`raw/papers/index.md`；未跑 `generate_indexes.py`。
* **Considered not ingested**: EfficientAgent (2609.33762，KV 卸荷何时划算的特征/策略研究，相对 SpecStream/RR-Evict 增量偏软件)；PackServe (2609.33224，agentic SLO 调度)；CascadeEP (2609.33252，MoE prefill 异步 EP)；Tessera RAG-KV (2609.32999，与既有 Tessera BSA 同名异文，需求驱动 RAG KV)；Hybrid Attention on NPUs (2609.32114)；MpFA Blackwell QK4V8 (2609.33135)；TopoEP (2609.35481)；VarioPath PCIe AlltoAllv (2609.34340)；Torch-PIM / PolyCIM / MorphAtt；AgentReplay；OLED-MoE；TempoKV；WavePP；Spexis；SmartNIC 建模；昨日已列 EAAC/PipeDRAM/CXL-SSD 等仍适用。

## 2026-09-29

### Watch (morning)
* **Watch**: 2026-09-29 Asia/Shanghai AI infra 论文巡检。**补扫** arXiv cs.AR/cs.DC 美东列表 **Fri 9/25 + Mon 9/28**（9/28 早报当时只到 Wed 9/24；Sat–Sun 无新增 AR 日栏）。口径含 WSE/NoC/NoW/SoC/3D IC、LLM architecture/interconnect/accelerator/chiplet 与 **agentic AI architecture / chip design**。去重 HBF-Sim/HeteroReason/Fancy Eviction/Flux/Co-Fabric/HotCold/Crossflow/EMA/Tessera/SPECTRA/SPLASH 等。
* **Ingest**: EAServe PDF + stub（arXiv:2609.31551，PACT’26）；DynBranch（2609.31047）；KV Cache Memory Wall SoK（2609.30854）。量化数字均复核自本地原文 PDF。
* **Creation** (papers): [EAServe](/papers/easerve-encode-aware-disaggregated-mllm.md)（goodput vs Dynamo 最高 4.3×、vs vLLM 1.7×；A100 4.91 req/s）；[DynBranch](/papers/dynbranch-speculative-subgraph-agentic.md)（vs 最强基线延迟最高 −32%；vs 无复用底 −46–66%）；[KV Cache Memory Wall](/papers/kv-cache-new-memory-wall-sok.md)（70B@128k +42 GB；crossover b=32→13.4k）。
* **Update**: [Disaggregated Inference](/concepts/disaggregated-inference.md)、[Prefill-Decode Divergence](/concepts/prefill-decode-divergence.md)、[Memory Hierarchy and Cache](/concepts/memory-hierarchy-cache.md)、[End-to-End Memory Data Path](/concepts/end-to-end-memory-data-path.md)。
* **Indexes**: 手动同步 `papers/index.md`、`raw/papers/index.md`；未跑 `generate_indexes.py`。
* **Considered not ingested**: PipeDRAM (2609.30998，MICRO’26 PUD 通用，非 LLM 主线)；AI Datacenter HW Survey (2609.26829，昨日已跳)；EAAC (2609.30099)；CXL-SSD KV (2609.26828)；PatchKV (2609.26219，后缀编辑 KV 恢复偏软件)；Dynamo Fast Recovery (2609.25451)；Power-Aware PD (2609.24639)；Cross-Model Autoscaling (2609.29160)；KernelOPT/KREX；Blackwell agent 能耗剖析 (2609.29707，测量研究)；Xtrace；GRADE-RTL/AgenticSizing/Agentic-IC3；BitNet/Mamba CGLA 等既有跳过理由仍适用。


## 2026-09-28

### Watch (morning)
* **Watch**: 2026-09-28 Asia/Shanghai AI infra 论文巡检。arXiv cs.AR/cs.DC 覆盖到 **Wed 9/24**（Fri–Sun 美东列表上海早晨尚未放出）；相对 9/25 早报已扫 Flux/Co-Fabric 与 9/24 HotCold/Crossflow/EMA/Tessera。口径含 WSE/NoC/NoW/SoC/3D IC、LLM architecture/interconnect/accelerator/chiplet 与 **agentic AI architecture / chip design**。
* **Ingest**: HBF-Sim PDF + stub（arXiv:2609.29246）；HeteroReason（2609.28717，MICRO’26）；Fancy Eviction（2609.28870）。量化数字均复核自本地原文 PDF。
* **Creation** (papers): [HBF-Sim](/papers/hbfsim-extensible-hbf-simulator.md)（媒体 15.94×；page-service −41.9%；条带化 3.94×）；[HeteroReason](/papers/heteroreason-fpga-gpu-speculative-reasoning.md)（延迟 1.01–1.42×；能效 1.25–1.57×；回退 +4.2%）；[Fancy Eviction](/papers/fancy-eviction-llm-prefix-cache.md)（TTFT −19.9%；prefill +18.8%）。
* **Update**: [End-to-End Memory Data Path](/concepts/end-to-end-memory-data-path.md)、[Memory Hierarchy and Cache](/concepts/memory-hierarchy-cache.md)、[Disaggregated Inference](/concepts/disaggregated-inference.md)、[DSpark Speculative Decoding](/concepts/dspark-speculative-decoding.md)、[Heterogeneous Inference](/concepts/heterogeneous-inference.md)。
* **Indexes**: 手动同步 `papers/index.md`、`raw/papers/index.md`；未跑 `generate_indexes.py`。
* **Considered not ingested**: AI Datacenter Hardware Survey (2609.26829，综述有用但今日优先仿真器/异构/生产轨迹三篇)；EAAC compiler–HW co-design (2609.30099，通用加速器栈)；Cross-Model Autoscaling (2609.29160，MaaS 调度软件)；Analytical Power-Aware PD Provisioning (2609.24639，运维配比)；Dynamo Fast Recovery (2609.25451，运行时恢复)；KernelOPT/KREX agent 核优化；GRADE-RTL/AgenticSizing/Agentic-IC3（相对 AHRR 增量弱）；BitNet/Mamba CGLA、Tetris RNB、CXL-SSD KV、SARA、MicroQonv、MVP CV SoC 等 9/25 已跳理由仍适用。


## 2026-09-25

### Watch (morning)
* **Watch**: 2026-09-25 Asia/Shanghai AI infra 论文巡检。arXiv cs.AR/cs.DC/cs.NI 覆盖 **Tue 9/22** 及窗口内增量（相对 9/24 早报已扫 HotCold/Crossflow/EMA/Tessera）；去重 SPECTRA/SPLASH/Die Scaling/AHRR/CARDAN/Weave/COMET/DSec 等。口径含 WSE/NoC/NoW/SoC/3D IC、LLM architecture/interconnect/accelerator/chiplet 与 **agentic AI architecture / chip design**。
* **Ingest**: Flux PDF + stub（arXiv:2609.25949）；Co-Fabric（2609.25560）。量化数字均复核自本地原文 PDF。
* **Creation** (papers): [Flux](/papers/flux-ocs-scheduling-llm-training.md)（iteration 最高 10×；峰值 NIC buffer >三个数量级）；[Co-Fabric](/papers/cofabric-unified-xpu-interconnection.md)（延迟 >50%↓；带宽 2–5×；R1 +30–80%；互连成本 −80%、功耗 −5%）。
* **Update**: [TPU v4 OCS](/concepts/tpu-v4-ocs-reconfigurable-fabric.md)、[LLM Distributed Training Collectives](/concepts/llm-distributed-training-collectives.md)、[Interconnection Network Design Space](/concepts/interconnection-network-design-space.md)、[Interconnection Network Protocol Stack](/concepts/interconnection-network-protocol-stack.md)、[NVLink/NVSwitch](/concepts/nvlink-nvswitch-scale-up-fabric.md)、[AI Infra Supernode](/concepts/ai-infra-supernode.md)。
* **Indexes**: 手动同步 `papers/index.md`、`raw/papers/index.md`；未跑 `generate_indexes.py`。
* **Considered not ingested**: BitNet CGLA (2609.27453，host-bound 2.52 tok/s)；Mamba CGLA (2609.27437)；Tetris RNB photonic scheduling (2609.25434，与 Flux 互补但今日增量弱)；CXL-SSD KV (2609.26828)；KV Working Set (2609.27746)；SARA (2609.26763)；MicroQonv；MVP CV SoC；quantum/DPD/fuzzing/tapeout education；9/24 已 ingest 的 HotCold/Crossflow/EMA/Tessera 不重复。

## 2026-09-24

### Watch (morning)
* **Watch**: 2026-09-24 Asia/Shanghai AI infra 论文巡检。arXiv cs.AR/cs.DC submittedDate 覆盖 **Tue 9/22–Wed 9/23**（相对 9/23 早报已扫到 Mon 9/21）；去重 SPECTRA/SPLASH/Die Scaling/AHRR/CARDAN/Weave/COMET/DSec/MeshKV/HBFlex 等。口径含 WSE/NoC/NoW/SoC/3D IC、LLM architecture/interconnect/accelerator/chiplet 与 **agentic AI architecture / chip design**。
* **Ingest**: Hot–Cold HBM/HBF PDF + stub（arXiv:2609.25782）；Crossflow（2609.27085）；EMA（2609.27040）；Tessera（2609.25869）。量化数字均复核自本地原文 PDF。
* **Creation** (papers): [Hot–Cold HBM/HBF](/papers/hotcold-hbm-hbf-agentic-llm.md)（14 ms TBT；resume +≈0.1 ms；会话 24×；−7.6 kW/8-GPU）；[Crossflow](/papers/crossflow-pd-elasticity-agentic.md)（吞吐 geomean +16.2–17.4%；高负载最高 +43.4%）；[EMA](/papers/ema-elastic-memory-across-gpus.md)（吞吐最高 +52%；达 2× 容量静态的 96%）；[Tessera](/papers/tessera-dynamic-block-sparse-attention.md)（BSA 最高 6.79×；50-step 环 1.22–2.08×）。
* **Update**: [End-to-End Memory Data Path](/concepts/end-to-end-memory-data-path.md)（修 SPLASH sources 错位 + HotCold/EMA）、[Disaggregated Inference](/concepts/disaggregated-inference.md)、[Prefill-Decode Divergence](/concepts/prefill-decode-divergence.md)、[GPU SIMT](/concepts/gpu-simt-architecture.md)。
* **Indexes**: 手动同步 `papers/index.md`、`raw/papers/index.md`；未跑 `generate_indexes.py`。
* **Considered not ingested**: SARA SLO 资源分配 (2609.26763，排队论/部署优化偏软件)；KV Cache Working Set 容量规划 (2609.27746，在线规划方法)；GRADE-RTL / AgenticSizing / Agentic-IC3（EDA/验证 agent，相对昨 AHRR 增量弱）；Toki HBM FPGA 剖析 (2609.26551，工具框架)；DSAC near-threshold TPU (2609.26644，NTC 时钟，非 LLM 主线)；Multi-kW 3D HI Power (2609.24904，昨已跳)；nondeterminism GEMM (2609.25624，数值可复现内核)；PyTorch→NPU agent 转换 (2609.27249)。

## 2026-09-23

### Watch (morning)
* **Watch**: 2026-09-23 Asia/Shanghai AI infra 论文巡检。arXiv cs.AR/cs.DC submittedDate 扫到 **Mon 9/21**；去重 CARDAN/Weave/COMET/DSec/MeshKV/HBFlex/Ask the Tool/Fathom 等。口径含 WSE/NoC/NoW/SoC/3D IC、LLM architecture/interconnect/accelerator/chiplet 与 **agentic AI architecture / chip design**。
* **Ingest**: SPECTRA PDF + stub（arXiv:2609.24847）；SPLASH（2609.23816）；Die Scaling GPU Scheduling（2609.24270）；AHRR（2609.21157）。量化数字均复核自本地原文 PDF。
* **Creation** (papers): [SPECTRA](/papers/spectra-speculative-decoding-tiled.md)（tile 最高 2.09×；系统级再最高 1.25×）；[SPLASH](/papers/splash-sparse-attention-hbf.md)（100 ms TPOT 下 3.5–11.4×）；[Die Scaling](/papers/die-scaling-gpu-fine-grained-scheduling.md)（远端 HBM +67%；decode +14.3%）；[AHRR](/papers/ahrr-agents-hls-chip-design.md)（vs Direct RTL 2.6× geomean）。
* **Update**: [GEMM vs GEMV](/concepts/gemm-vs-gemv.md)、[DSpark Speculative Decoding](/concepts/dspark-speculative-decoding.md)、[DNN Systolic](/concepts/dnn-accelerator-systolic-dataflow.md)、[End-to-End Memory Data Path](/concepts/end-to-end-memory-data-path.md)、[GPU SIMT](/concepts/gpu-simt-architecture.md)、[DSA Tradeoffs](/concepts/dsa-processor-design-tradeoffs.md)。
* **Indexes**: 手动同步 `papers/index.md`、`raw/papers/index.md`、`concepts/index.md`；未跑 `generate_indexes.py`。
* **Considered not ingested**: Multi-kW 3D HI Power Delivery (2609.24904，方法综述缺本轮量化增量)；WaveletECO (2609.23444，ECO agent/本地 9B，偏 EDA 工具链)；MoSim network contention sim (2609.23278，DT 仿真器)；QEffect CUDA Graph FP8 PP (2609.23536，runtime 契约偏软件)；Presage prefetch agent (2609.22636，预取搜索)；MiX VLM (2609.19683，9/21 已跳过)；NSP Nested Sequence Parallelism (2609.22755，训练 SP 软件)；NPU vehicle FINN (2609.24757)；AWE FP4 GEMM (2609.24519)；ScaleMPA RRT* (2609.24497)；CIM SAR skipping (2609.24288)；Measured Joules Learned Routes (2609.23085，能耗路由软件)；MCP-GRANITE (2609.24161，agent 接口评测)；XDNA FlashAttention case (2609.21264，编译案例)；Verification Reward Model (2609.22347)；Quality over Quantity Verilog data (2609.22765)。

## 2026-09-22

### Watch (morning)
* **Watch**: 2026-09-22 Asia/Shanghai AI infra 论文巡检。arXiv cs.AR/cs.DC submittedDate 扫到 **Sat 9/19**；去重 MeshKV/HBFlex/Ask the Tool/Fathom/PipeSwift/Nested Parallel/Express-Mesh/WMHA 等近期条目。口径含 WSE/NoC/NoW/SoC/3D IC、LLM architecture/interconnect/accelerator/chiplet 与 **agentic AI architecture / chip design**。
* **Ingest**: CARDAN PDF + stub（arXiv:2609.21137）；Weave（2609.21483）；COMET（2609.21774）；DeepSeek DSec（2609.22978）。量化数字均复核自本地原文 PDF。
* **Creation** (papers): [CARDAN](/papers/cardan-moe-scratchpad-dataflow.md)（HBM read −26–50%；batch-1 1.15–1.31×）；[Weave](/papers/weave-dynamic-sm-moe-overlap.md)（MoE layer 2.89×；端到端 1.33×，摘要汇总）；[COMET](/papers/comet-erasure-coded-rdma-packet-tracking.md)（400 Gb/s；资源 <1%；连接数 vs SDR 6×）；[DSec](/papers/dsec-agentic-sandbox-infrastructure.md)（300 万 sandbox/日；>380K 并发；>5,000/s）。
* **Update**: [DNN Accelerator Systolic Dataflow](/concepts/dnn-accelerator-systolic-dataflow.md)、[LLM Distributed Training Collectives](/concepts/llm-distributed-training-collectives.md)、[Interconnection Network Protocol Stack](/concepts/interconnection-network-protocol-stack.md)、[DSec Sandbox Platform](/concepts/dsec-sandbox.md)。
* **Indexes**: 手动同步 `papers/index.md`、`raw/papers/index.md`、`concepts/index.md`；未跑 `generate_indexes.py`。
* **Considered not ingested**: ExoFlow (2609.21427，通用 Ray dataflow fault tolerance，未给 LLM/AI accelerator 增量)；Towards Efficient Serverless LLM Serving (2609.22358，K8s/Knative 启发式调度，缺体系结构增量)；From Deployment Hell to Stability (2609.22064，MLOps framework 经验)；Efficient Wide-Area Communication for Federated Foundation Model Training (2609.22673，联邦优化/仿真，非互连硬件)；The Cost-Efficiency of AI Inferencing (2609.22597，经济模型)；EdgeServerlessBench (2609.22330，通用 edge benchmark)；Agent Model Measurement (2609.21943，代码测量 agent 应用)；DaYu (2609.22090，DPU stream analytics，非本轮 AI/LLM workload)。9/21 已列教程、VLM 格式、纯 agent/评测与软件 runtime 等跳过理由仍适用。

## 2026-09-21

### Watch (morning)
* **Watch**: 2026-09-21 Asia/Shanghai AI infra 论文巡检。cs.AR/cs.DC API 到 **Thu 9/17**（Fri–Mon 美东列表上海早晨尚未放出）。已 ingest 的 HBFlex/Ask the Tool/Fathom/PipeSwift/Nested Parallel/Express-Mesh/WMHA 等不重复。口径含 **agentic AI architecture / chip design**。补扫发现 **MeshKV 2609.19207**（9/16 投稿）在 9/18 早报漏列。
* **Ingest**: MeshKV PDF → `raw/papers/MeshKV_NoC_KV_Cache_Fabric_2026.pdf` + stub `raw/papers/meshkv-noc-kv-cache-fabric.md`（arXiv:2609.19207, 2026-09-16, cs.AR）。
* **Creation** (papers): [MeshKV](/papers/meshkv-noc-kv-cache-fabric.md)（流量 −58%；KV 利用率 2.1×；多流 1.9×）。
* **Update**: [Mesh/Torus](/concepts/mesh-torus-topology.md)、[End-to-End Memory Data Path](/concepts/end-to-end-memory-data-path.md)、[Interconnection Network Design Space](/concepts/interconnection-network-design-space.md)。
* **Indexes**: 手动同步 `papers/index.md`（+1）、`raw/papers/index.md`。未跑 `generate_indexes.py`。
* **Considered not ingested**: The Life of a Token 教程 (2609.19924)；SiliconBench 桌面统一内存评测 (2609.19169)；MiX VLM 微缩放格式 (2609.19683)；PixelFlow DiT serving (2609.20723)；Do AI Agents Understand Computer Architecture? / AutoTuring 评测 (2609.19387)；Rosetta 多代理建分析模型 (2609.19376)；Shared KV / Hybrid-State LMCache 正确性笔记 (2609.15021/15030)；DeepSeek-V4-Flash AMD gfx90a 工程笔记 (2609.15627)；Token Latency Fairness (2609.18112)；Xronos 边缘 CPU TP (2609.19909)；ASRB K8s 路由 (2609.20497)；Agentic Autoscaling 文本分类 (2609.14898)；9/18 已跳过 Rect3D/Locus/HCL/GPU ISA/VeriBug/GeoMesh/SSD-LLaMA 等仍适用。BusyBarn 仍无公开全文 PDF。

## 2026-09-18

### Watch (morning)
* **Watch**: 2026-09-18 Asia/Shanghai AI infra 论文巡检。cs.AR/cs.DC pastweek 到 **Thu 9/17**（Fri 9/18 美东列表上海早晨尚未放出）。已 ingest 的 PipeSwift/Nested Parallel/Express-Mesh/WMHA/Trillion HBF/BOOST/PDD/UNISON 等不重复。口径含 **agentic AI architecture / chip design**。
* **Ingest**: HBFlex PDF → `raw/papers/HBFlex_Flexible_Memory_HBF_LLM_2026.pdf` + stub `raw/papers/hbflex-flexible-memory-hbf-llm.md`（arXiv:2609.18675, 2026-09-16, cs.AR）。
* **Ingest**: Ask the Tool PDF → `raw/papers/Ask_Tool_Progress_Agent_KV_Serving_2026.pdf` + stub `raw/papers/ask-tool-progress-agent-kv-serving.md`（arXiv:2609.18849, cs.DC）。
* **Ingest**: Fathom PDF → `raw/papers/Fathom_Sparse_Decoding_Offloaded_KV_2026.pdf` + stub `raw/papers/fathom-sparse-decoding-offloaded-kv.md`（arXiv:2609.17652, cs.LG；DC 列表）。
* **Creation** (papers): [HBFlex](/papers/hbflex-flexible-memory-hbf-llm.md)（vs FA 1.58× / vs H3 3.30×）；[Ask the Tool](/papers/ask-tool-progress-agent-kv-serving.md)（p90 TTFT −20.7%/−20.8%）；[Fathom](/papers/fathom-sparse-decoding-offloaded-kv.md)（1M 1.67×；−18% bytes）。
* **Update**: [End-to-End Memory Data Path](/concepts/end-to-end-memory-data-path.md)（HBFlex/Fathom）、[Disaggregated Inference](/concepts/disaggregated-inference.md)（Ask the Tool）、[CXL Tiered Memory](/concepts/cxl-tiered-memory.md)（Fathom host 卸荷对照）。
* **Indexes**: 手动同步 `papers/index.md`（+3）、`raw/papers/index.md`。未跑 `generate_indexes.py`。
* **Considered not ingested**: Rect3D 3D-IC floorplan CAD (2609.18946)；Locus ZKP (2609.18846)；HCL MXFP4 (2609.18792)；GPU ISA encoding (2609.18662)；VeriBugBench/RTL Trojans/FAME/Lyapunov/WARD/REQAP/Analog pin/PLC ladder/analog EML/FairCompressAgent/BLADE；OAK/Ermes/Fluid Notarization/Vigil/AUPE/COMPASS-ABS/DiverseFT/UAV Edge/GeoMesh geo-training (2609.18388, WAN 训练非 WSE/NoC)/Zero-I/O FT/Token Latency Fairness/SSD-LLaMA consumer MoE (2609.18110, 消费级 SSD 栈)/Thunderbolt RDMA/ASPIRE speculative/vidax video JAX mesh/GroupKV dLLM/State P2P；Wed 已跳过 OptiPrime/FSNIC/SpecLens/CGRA/ScaleLUT/FINNAS/Carry-Through/DT-RAID/BusyBarn 等仍适用。

## 2026-09-17

### Watch (morning)
* **Watch**: 2026-09-17 Asia/Shanghai AI infra 论文巡检。cs.AR recent 到 **Wed 9/16**（15 篇；Thu 9/17 美东列表上海早晨尚未放出）。cs.DC Wed 9/16 同步覆盖。已 ingest 的 Trillion MoE HBF/BOOST/PDD/UNISON/Vortex/Hopper Util/RoofLang 等不重复。口径含 **agentic AI architecture / chip design**。
* **Ingest**: PipeSwift PDF → `raw/papers/PipeSwift_Pipeline_Parallel_Agentic_Serving_2026.pdf` + stub `raw/papers/pipeswift-pipeline-parallel-agentic-serving.md`（arXiv:2609.16491, 2026-09-15, cs.DC）。
* **Ingest**: Nested Parallel PDF → `raw/papers/Nested_Parallel_von_Neumann_Nested_BSP_2026.pdf` + stub `raw/papers/nested-parallel-von-neumann-nested-bsp.md`（arXiv:2609.16787, Huawei 廖恒）。
* **Ingest**: Budgeted Express-Mesh PDF → `raw/papers/Budgeted_Express_Mesh_NoC_2026.pdf` + stub `raw/papers/budgeted-express-mesh-noc.md`（arXiv:2609.17057, cs.AR/cs.NI）。
* **Ingest**: WMHA PDF → `raw/papers/World_Model_Hardware_Accelerator_WMHA_2026.pdf` + stub `raw/papers/world-model-hardware-accelerator-wmha.md`（arXiv:2609.16244, cs.AR）。
* **Creation** (papers): [PipeSwift](/papers/pipeswift-pipeline-parallel-agentic-serving.md)（JCT 1.21–1.45× / 1.60–2.33× / 1.14–1.54×）；[Nested Parallel](/papers/nested-parallel-von-neumann-nested-bsp.md)（Nested BSP+UB peer）；[Budgeted Express-Mesh](/papers/budgeted-express-mesh-noc.md)（Tornado +50.7%）；[WMHA](/papers/world-model-hardware-accelerator-wmha.md)（MSE×23；1.484×；68.4 mm²）。
* **Update**: [Disaggregated Inference](/concepts/disaggregated-inference.md)（PipeSwift JCT/PP）、[Topology Optimization Variants](/concepts/topology-optimization-variants.md) + [Mesh/Torus](/concepts/mesh-torus-topology.md)（Express-Mesh）、[UnifiedBus](/entities/unifiedbus-ub.md) + [AI Infra Supernode](/concepts/ai-infra-supernode.md)（Nested Parallel）、[DNN Systolic](/concepts/dnn-accelerator-systolic-dataflow.md)（WMHA）。
* **Indexes**: 手动同步 `papers/index.md`（+4）、`raw/papers/index.md`。未跑 `generate_indexes.py`。
* **Considered not ingested**: OptiPrime HE-MPC 私有推理 (2609.16898, 出核心 WSE/NoC/LLM serving 口径)；Cognitive Admission Control agentic (列表错位，API 为 PipeSwift)；XMPIaaS / BOA ANNS / INT8 portable / SpecLens Verilog / CGRA / ScaleLUT / FINNAS / FSNIC / Carry-Through Checksum / DT-RAID / Nested BSP 同窗联邦/FL/农业 DS2；Tue 9/15 已跳过 GVA/VAMP/InplaceKV/AgentKV/FlashGPU-sim/BigMoMo/BrainScaleS/Cnuas 等仍适用。BusyBarn 仍无公开全文 PDF。

## 2026-09-16

### Watch (morning)
* **Watch**: 2026-09-16 Asia/Shanghai AI infra 论文巡检。cs.AR recent 到 **Tue 9/15**（24 篇；Wed 9/16 美东列表上海早晨尚未放出）。已 ingest 的 Vortex/Hopper Util/RoofLang/Fengshui/Entwine/SAGE/Composable CXL 等不重复。口径含 **agentic AI architecture / chip design**。
* **Ingest**: Trillion MoE HBF PDF → `raw/papers/Trillion_Param_MoE_HBF_Memory_Provisioning_2026.pdf` + stub `raw/papers/trillion-param-moe-hbf-memory-provisioning.md`（arXiv:2609.15636, 2026-09-14, cs.AR）。
* **Ingest**: BOOST PDF → `raw/papers/BOOST_Concurrent_Host_HBM_LLM_Inference_2026.pdf` + stub `raw/papers/boost-concurrent-host-hbm-llm-inference.md`（arXiv:2609.13592, 2026-09-11, cs.DC/cs.AR）。
* **Ingest**: PDD PDF → `raw/papers/PDD_Cross_Datacenter_Prefill_Decode_Disaggregation_2026.pdf` + stub `raw/papers/pdd-cross-datacenter-prefill-decode-disaggregation.md`（arXiv:2609.13161, cs.AR/cs.DC；Tue 9/15 列表）。
* **Ingest**: UNISON PDF → `raw/papers/UNISON_Near_Memory_Scheduler_LLM_Agents_2026.pdf` + stub `raw/papers/unison-near-memory-scheduler-llm-agents.md`（arXiv:2609.09643, 2026-09-09, cs.AR；先前作 NMP KV 跳过，今日按 agentic 硬件口径入库）。
* **Creation** (papers): [Trillion MoE HBF](/papers/trillion-param-moe-hbf-memory-provisioning.md)（状态层 1.4–4.0 s⁻¹；HBF×6 → 2.30 TB/s）；[BOOST](/papers/boost-concurrent-host-hbm-llm-inference.md)（TPOT +4.3% / 吞吐 +31%）；[PDD](/papers/pdd-cross-datacenter-prefill-decode-disaggregation.md)（跨 DC BCR +37.5%）；[UNISON](/papers/unison-near-memory-scheduler-llm-agents.md)（hit +0.3–23.1%、AMAT −22–51%、TTFT −58–89%；0.169 mm²）。
* **Update**: [Disaggregated Inference](/concepts/disaggregated-inference.md)（PDD+对照）、[End-to-End Memory Data Path](/concepts/end-to-end-memory-data-path.md)（BOOST/HBF/UNISON）、[CXL Tiered Memory](/concepts/cxl-tiered-memory.md)（BOOST/UNISON 对照）、[Heterogeneous Inference](/concepts/heterogeneous-inference.md)（PDD）。
* **Indexes**: 手动同步 `papers/index.md`（+4）、`raw/papers/index.md`。未跑 `generate_indexes.py`。
* **Considered not ingested**: Grouped Value Attention (2609.13285, 算法侧 KV 表示压缩)；Dynamic HBM Repartitioning / VAMP (2609.13537, serving 运行时边界)；InplaceKVCache (2609.14507, KV 抽象格式)；AgentKV (2609.14872, cs.LG 软件淘汰)；FlashGPU-sim (2609.15311, 仿真器)；AMD Matrix Cores (2609.14845, 数值模型)；BigMoMo (2609.14643, 手机 MoE)；DVFS SLM (2609.13153)；NPU Eval v1.0 (2609.13166)；BrainScaleS chiplet NoC (2609.13563, 神经形态非 LLM)；mKernel (2609.13585)；ETCInfer 热调度 (2609.15230)；OpWeave (2609.14237)；Cnuas (2609.15889)；HBF Sucks 等先验跳过仍适用。BusyBarn 仍无公开全文 PDF。AccelForge/PATTON/py-kvcache/TinyML/HeatCache 等 9/14–15 跳过项仍适用。

## 2026-09-15

### Watch (morning)
* **Watch**: 2026-09-15 Asia/Shanghai AI infra 论文巡检。cs.AR/cs.DC recent 到 **Mon 9/14**（Tue 9/15 美东列表上海早晨尚未放出）。已 ingest 的 Fengshui/Entwine/SAGE/Composable CXL 与 WaferTrans/HDA-MoE 等不重复。
* **Ingest**: Vortex PDF → `raw/papers/Vortex_Extreme_Compression_LLM_Inference_2026.pdf` + stub `raw/papers/vortex-extreme-compression-llm-inference.md`（arXiv:2609.12208, 2026-09-10, cs.AR）。
* **Ingest**: Hopper Utilization PDF → `raw/papers/Dissecting_GPU_Utilization_LLM_Inference_Hopper_2026.pdf` + stub `raw/papers/dissecting-gpu-utilization-llm-inference-hopper.md`（arXiv:2609.12923, 2026-09-11, cs.PF/cs.AR）。
* **Ingest**: RoofLang PDF → `raw/papers/RoofLang_AI_Driven_LLM_Inference_Architecting_2026.pdf` + stub `raw/papers/rooflang-ai-driven-llm-inference-architecting.md`（arXiv:2609.12551, 2026-09-11, cs.DC）。
* **Creation** (papers): [Vortex](/papers/vortex-extreme-compression-llm-inference.md)（脉动 bi-flow VQ+稀疏；8.03×–23.7× / 5.68×–12.5×）；[Hopper Utilization](/papers/dissecting-gpu-utilization-llm-inference-hopper.md)（GMMA fill 1.6–12.5%；SOL 92%→7.9%）；[RoofLang](/papers/rooflang-ai-driven-llm-inference-architecting.md)（V4 峰值 decode 3.5–39.5×；B300 agent +6.23–50.1%）。
* **Update**: [DNN Systolic](/concepts/dnn-accelerator-systolic-dataflow.md)（Vortex）、[GPU SIMT](/concepts/gpu-simt-architecture.md)（Hopper util）、[FlashAttention-3](/concepts/flashattention-3.md)（FA3 serving 利用率）、[GEMM vs GEMV](/concepts/gemm-vs-gemv.md)（fragment fill + bi-flow）、[Disaggregated Inference](/concepts/disaggregated-inference.md)（RoofLang+M 杠杆）、[End-to-End Memory Data Path](/concepts/end-to-end-memory-data-path.md)（KV 压缩/流量）。
* **Indexes**: 手动同步 `papers/index.md`（+3）、`raw/papers/index.md`。未跑 `generate_indexes.py`。
* **Considered not ingested**: py-kvcache (2609.11744, 外部 KV/NVMe 表征；有数字但相对既有 CXL/disagg 页增量偏 serving 连接器)；AccelForge (2609.11906, DSE 框架)；PATTON (2609.11392, PIM runtime)；TinyML multi-exit (2609.11939)；PyTorch operator profiling (2609.11938)；VLA robot factories (2609.12075)；HeatCache (2609.12449, 热调度)；ForgeMegakernel (2609.12379, codegen)；Argus (2609.12299, 测量编排)；CHERI/病理 BEACON/SNN/Ising/HLS agents/电网/三角格点/AMEND/UNISON/REACH/HBFSim 等先验跳过仍适用。BusyBarn 仍无公开全文 PDF。

## 2026-09-14

### Ingest: bojieli《深入理解 AI Infra》
* **Ingest**: 李博杰开源书（Apache-2.0）`bojieli/ai-infra-book`。只拉 `manuscripts/*.md`（`gh api` / raw.githubusercontent.com），**未 clone Git LFS**。
* **Creation** (raw): [源 stub](/raw/articles/bojieli-ai-infra-book.md) — 许可、仓库/PDF/站点、章节清单；不收录正文。
* **Creation** (entities): [深入理解 AI Infra](/entities/bojieli-ai-infra-book.md) — 从约束推导设计、五问、阅读地图。
* **Creation** (analyses): [AI Infra Book](/analyses/ai-infra-book/index.md) — 前言 + 12 章摘要（优先深度 Ch.6/7/9/10）。
* **Creation** (concepts, 2/5 cap): [Constraint-Driven AI Infra Design](/concepts/constraint-driven-ai-infra-design.md)、[AI Infra Supernode](/concepts/ai-infra-supernode.md)。Engram / 分层集合通信 / 多 rail 溢出写在章节页与既有概念补丁中。
* **Update**: [Disaggregated Inference](/concepts/disaggregated-inference.md)（Ch.9 PD/AF）、[NVLink fabric](/concepts/nvlink-nvswitch-scale-up-fabric.md)（Ch.6–7 域/超售）、[LLM Collectives](/concepts/llm-distributed-training-collectives.md)（环/树、分层 AR、1024 卡）、[Interconnection Design Space](/concepts/interconnection-network-design-space.md)（环面 vs 交换）、[Heterogeneous Inference](/concepts/heterogeneous-inference.md)（A100/H20 + CPU/GPU 专家）、[CXL Tiered Memory](/concepts/cxl-tiered-memory.md)（远端读类比）、[Clos](/concepts/clos-fat-tree-topology.md)（QM9700 超售/rail）、[Network-on-Wafer](/concepts/network-on-wafer.md)（OpenTallas 对照）、[UB](/entities/unifiedbus-ub.md)（OpenURMA μs）。
* **SCHEMA**: 增 tag `book`、`methodology`、`supernode`、`datacenter`。
* **Indexes**: 手工同步 `analyses/index.md`、`entities/index.md`、`concepts/index.md`、`raw/articles/index.md`。未跑 `generate_indexes.py`。**未部署 Pages**。
* **Deferred**: `experiments/`、`calculations/` 代码树、`archive/reviews`、逐字章节转写；Ch.11 工具环境/API 成本、Ch.12 鹊桥/WAN 只做薄摘要。OpenTallas ROM 晶圆数字为书中分析、非实测硅。

### Watch (morning)
* **Watch**: 2026-09-14 Asia/Shanghai AI infra 论文巡检。cs.AR/cs.DC recent 到 **Fri 9/11**（周末无新表；Mon 9/14 美东列表上海早晨尚未放出）。补扫 9/10–9/11（9/11 早报失败窗口）。已 ingest 的 WaferTrans/HDA-MoE/Sharing-a-Fabric/CIERA/REACT/FlexPosit/Huawei τ 等不重复。
* **Ingest**: Fengshui PDF → `raw/papers/Fengshui_Chiplet_Ecosystem_BASIC_Codesign_2026.pdf` + stub `raw/papers/fengshui-chiplet-ecosystem-basic-codesign.md`（arXiv:2609.10970, 2026-09-10, cs.AR）。
* **Ingest**: Entwine PDF → `raw/papers/Entwine_Tiled_Computation_Fine_Grained_GPU_Comm_2026.pdf` + stub `raw/papers/entwine-tiled-computation-fine-grained-gpu-comm.md`（arXiv:2609.11562, 2026-09-10, cs.DC）。
* **Ingest**: SAGE PDF → `raw/papers/SAGE_Semantic_Aware_Geographic_Error_Recovery_AI_2026.pdf` + stub `raw/papers/sage-semantic-aware-geographic-error-recovery.md`（arXiv:2609.10126, 2026-09-09, cs.AR）。
* **Ingest**: Composable CXL PDF → `raw/papers/Composable_CXL_Memory_K8s_LLM_Serving_2026.pdf` + stub `raw/papers/composable-cxl-memory-k8s-llm-serving.md`（arXiv:2609.10790, 2026-09-09, cs.DC）。
* **Creation** (papers): [Fengshui](/papers/fengshui-chiplet-ecosystem-basic-codesign.md)（8 chiplet 池；能量/EDP×$ −48.5–97.8%）；[Entwine](/papers/entwine-tiled-computation-fine-grained-gpu-comm.md)（tile×SM；vs NCCL 1.232×）；[SAGE](/papers/sage-semantic-aware-geographic-error-recovery.md)（语义重放；vs 34-hop −28%/Ψ_del −30.1%）；[Composable CXL](/papers/composable-cxl-memory-k8s-llm-serving.md)（K8s DRA+DAX；TTFT 5.5–36.6×）。
* **Update**: [Interconnection Design Space](/concepts/interconnection-network-design-space.md)（Fengshui+SAGE）、[Protocol Stack](/concepts/interconnection-network-protocol-stack.md)（SAGE）、[LLM Collectives](/concepts/llm-distributed-training-collectives.md)（Entwine）、[NVLink fabric](/concepts/nvlink-nvswitch-scale-up-fabric.md)（Entwine）、[CXL Tiered Memory](/concepts/cxl-tiered-memory.md)（Composable CXL）、[Disaggregated Inference](/concepts/disaggregated-inference.md)（Fengshui+CXL）。
* **Indexes**: 手动同步 `papers/index.md`（+4）、`raw/papers/index.md`。未跑 `generate_indexes.py`。
* **Considered not ingested**: AccelForge (2609.11906, 加速器建模框架/DSE)；PATTON (2609.11392, 商品 PIM runtime，无新 fabric/NoC)；AMEND (2609.09823, GPU-PIM attention)；UNISON (2609.09643, NMP KV 调度)；REACH (2609.10861, HBM ECC)；HBFSim (2609.09800, HBF 仿真工具)；三角格点 NoC 路由 (2609.09746, 纯理论无 LLM)；电源/数据中心电网 (2609.11649)；CHERI/病理 BEACON/FlexSpIM SNN/Shift-Accumulate Attention；MoE Comp-Comm Overlap (2609.07536, 已于 9/10 跳过)；Tools-CC-Bench；Epoch diffusion MoE serving；EStream mobile NPU。BusyBarn 仍无公开全文 PDF。

## 2026-09-10

### Public PDF links
* **Fix**: Quartz/`generate_site.py` 发布 `papers/` 但不发布 `raw/` 二进制，相对 `raw/papers/*.pdf` 在 https://lukebest.github.io/ 会 404。有已知 arXiv id 的论文页，把正文 **PDF:** 与 `# Citations` 里的本地 PDF 链接改为 `https://arxiv.org/pdf/<id>`（frontmatter `sources:` 仍保留本地 ingest 路径）。无 arXiv 的会议论文 / Hot Chips 幻灯改为纯文本路径（非公开本地路径），不编造 arXiv id。未跑 `generate_indexes.py`。

### Watch (morning)
* **Watch**: 2026-09-10 Asia/Shanghai AI infra 论文巡检。cs.AR/cs.DC recent 到 **Wed 9/9**（Thu 9/10 美东列表上海早晨尚未放出）。昨日无增量日已扫过的 Mon 9/7 项不重复。
* **Ingest**: WaferTrans PDF → `raw/papers/WaferTrans_IOMMU_free_Wafer_Scale_GPU_2026.pdf` + stub `raw/papers/wafertrans-iommu-free-wafer-scale-gpu.md`（arXiv:2609.06125, 2026-09-05, cs.AR）。
* **Ingest**: HDA-MoE PDF → `raw/papers/HDA_MoE_3D_NMP_Hybrid_Parallel_2026.pdf` + stub `raw/papers/hda-moe-3d-nmp-hybrid-parallel.md`（arXiv:2609.08682, 2026-09-09, cs.AR）。
* **Ingest**: Sharing a Fabric PDF → `raw/papers/Sharing_Fabric_Collective_Storage_Penalties_2026.pdf` + stub `raw/papers/sharing-fabric-collective-storage-penalties.md`（arXiv:2609.06506, 2026-09-09, cs.DC）。
* **Creation** (papers): [WaferTrans](/papers/wafertrans-iommu-free-wafer-scale-gpu.md)（IOMMU-free 片上翻译；vs Trans-FW 2.5×）；[HDA-MoE](/papers/hda-moe-3d-nmp-hybrid-parallel.md)（3D NMP hybrid 放置+调度；vs TP 1.1–3.4×）；[Sharing a Fabric](/papers/sharing-fabric-collective-storage-penalties.md)（存储×集体争用；DYAD 7.4× vs Lustre）。
* **Update**: [Network-on-Wafer](/concepts/network-on-wafer.md)（UM 翻译面）、[3D Stacking](/concepts/3d-stacking-technologies.md)（3D NMP MoE）、[LLM Collectives](/concepts/llm-distributed-training-collectives.md)（fabric×存储）、[Interconnection Design Space](/concepts/interconnection-network-design-space.md)（一行）。
* **Indexes**: 手动同步 `papers/index.md`（+3）、`raw/papers/index.md`。未跑 `generate_indexes.py`。
* **Considered not ingested**: MoE Comp-Comm Overlap 资源管理 (2609.07536, FLUX/COMET SM residency，无新 fabric/NoC PHY)；Poseidon (2609.06086, 异构集群并行搜索)；EStream (2609.06551, 手机 NPU MoE prefill)；Interface-Aware KV NVM (2609.05764, 片上 NVM 量化接口)；Photonic chiplet HT (2609.06796, 安全威胁综述)；Flash KV for recsys (2609.07175)；Multichip Ising Pegasus (2609.07907)；Gutenberg NDP (2609.06691)；DejaVu unified-memory SoC (2609.05635)；Tools-CC-Bench (2609.08739, 基准)；MonoMoE/Budgeting Bytes 等 9/9 已跳过项仍适用。BusyBarn 仍无公开全文 PDF。

## 2026-09-09

### Watch (morning)
* **Watch**: 2026-09-09 Asia/Shanghai AI infra 论文巡检。**无增量**。cs.AR/cs.DC recent/new 仍停在 **Mon 9/7**（Tue 9/8 与 Wed 9/9 美东列表上海早晨尚未放出）。昨日已 ingest 的 CIERA/REACT/FlexPosit/Huawei τ 与 BASP/CREDIT/Einsummable/Photonic Prefill/AInfer-PD/LEAP/DynaNDE/CHIPSMORE/Sync Tax 等不重复。
* **Indexes**: 无 papers 变更。未跑 `generate_indexes.py`。
* **Considered not ingested**: MonoMoE (2609.04244, H200 量化 MoE fused megakernel，无 NoC/fabric 增量)；Budgeting Bytes (2609.04238, 边缘存储字节/token roofline，非互连)；TreeFI/EOSQR/Proton irradiation/APEX-RBD/HCST/edge DVFS/GreenPipe/Serverless CVM/Atlas；LevelSyn EDA、systolic beamforming、Barnacle 区块链、JuPyLive、Iapetus 卫星 ViT。BusyBarn 仍无公开全文 PDF（仅 artifact/Zenodo）。先验跳过 Beacon/AXI4/survey 等仍适用。

## 2026-09-08

### Watch (morning)
* **Watch**: 2026-09-08 Asia/Shanghai AI infra 论文巡检。cs.AR/cs.DC recent 列表到 **Mon 9/7**（Tue 9/8 美东列表上海早晨尚未放出）。已 ingest 的 BASP/CREDIT/Einsummable/Photonic Prefill/AInfer-PD/LEAP/DynaNDE/CHIPSMORE/Sync Tax 等不重复。
* **Ingest**: CIERA PDF → `raw/papers/CIERA_Cross_Iteration_Exponent_Reuse_Allgather_2026.pdf` + stub `raw/papers/ciera-cross-iteration-exponent-reuse-allgather.md`（arXiv:2609.04609, 2026-09-04, cs.DC）。
* **Ingest**: REACT PDF → `raw/papers/REACT_Tuning_Collective_Patterns_Shared_AI_Clusters_2026.pdf` + stub `raw/papers/react-tuning-collective-patterns-shared-clusters.md`（arXiv:2609.04417, 2026-09-03, cs.NI/cs.DC）。
* **Ingest**: FlexPosit PDF → `raw/papers/FlexPosit_Tunable_Fractional_Precision_LLM_2026.pdf` + stub `raw/papers/flexposit-tunable-fractional-precision-llm.md`（arXiv:2609.04724, 2026-09-04, cs.AR）。
* **Ingest**: Huawei τ PDF → `raw/papers/Huawei_Tau_Chip_LogicFolding_Thermal_2026.pdf` + stub `raw/papers/huawei-tau-chip-logicfolding-thermal.md`（arXiv:2609.04287, 2026-09-02, cs.AR）。
* **Creation** (papers): [CIERA](/papers/ciera-cross-iteration-exponent-reuse-allgather.md)（无损指数复用 Allgather；OLMoE@16 3.70×/3.68×）；[REACT](/papers/react-tuning-collective-patterns-shared-clusters.md)（拥塞改写集体；+13–38% / ns-3 ~75%）；[FlexPosit](/papers/flexposit-tunable-fractional-precision-llm.md)（Posit bit-serial；vs BitMoD 1.8×/1.2×）；[Huawei τ](/papers/huawei-tau-chip-logicfolding-thermal.md)（LogicFolding HB；NPU −66% iso-perf）。
* **Update**: [LLM Collectives](/concepts/llm-distributed-training-collectives.md)（CIERA+REACT），[3D Stacking](/concepts/3d-stacking-technologies.md)（τ/LogicFolding），[DNN Systolic](/concepts/dnn-accelerator-systolic-dataflow.md)（FlexPosit 一行）。SCHEMA 补 `collective`/`allreduce`/`distributed`。
* **Indexes**: 手动同步 `papers/index.md`（+4）、`raw/papers/index.md`。未跑 `generate_indexes.py`。
* **Considered not ingested**: CIM Analog Softmax (2609.04266, 电路级 softmax、无 NoC/fabric 增量)；Atlas compound AI deploy (2609.04513, 编排)；KV low-rank adapt (2609.04263)；Prefix-cache×量化 divergence (2609.04748, serving 可复现)；GreenPipe/TreeFI/Proton/APEX-RBD/EOSQR/edge DVFS/BF16 AMX/progressive compression/MemGuard/量子/FL/电网柔性；Sep 7 已跳过 Para-Pipe/FlowTT/Analog Photonic Interposer/Latency-Aware Multi-Agent。BusyBarn 仍无公开全文 PDF。先验跳过 Beacon/AXI4/survey 等仍适用。

## 2026-09-07

### Watch (morning)
* **Watch**: 2026-09-07 Asia/Shanghai AI infra 论文巡检。cs.AR/cs.DC recent 列表到 Fri 9/4（周一美东新稿上海早晨尚未放出；Labor Day 窗口）。已 ingest 的 Photonic Prefill/AInfer-PD/LEAP/DynaNDE/CHIPSMORE/Sync Tax 等不重复。
* **Ingest**: BASP PDF → `raw/papers/BASP_Batch_Aware_Sequence_Parallelism_2026.pdf` + stub `raw/papers/basp-batch-aware-sequence-parallelism.md`（arXiv:2609.03151, 2026-09-04, cs.DC）。
* **Ingest**: CREDIT PDF → `raw/papers/CREDIT_DSMEM_Inter_CTA_Tiling_2026.pdf` + stub `raw/papers/credit-dsmem-inter-cta-tiling.md`（arXiv:2609.01864, 2026-09-02, cs.DC）。
* **Ingest**: Einsummable PDF → `raw/papers/Einsummable_Multi_GPU_Parallelism_2026.pdf` + stub `raw/papers/einsummable-multi-gpu-parallelism.md`（arXiv:2609.03905, 2026-09-04, cs.DC）。
* **Creation** (papers): [BASP](/papers/basp-batch-aware-sequence-parallelism.md)（Ulysses 子组 A2A；1.17–1.32×）；[CREDIT](/papers/credit-dsmem-inter-cta-tiling.md)（DSMEM reduction-reuse；5090/H100 1.466×/1.318×）；[Einsummable](/papers/einsummable-multi-gpu-parallelism.md)（自动 join-agg；LLaMA block 8.97 vs 13.65/14.87 ms）。
* **Update**: [LLM Collectives](/concepts/llm-distributed-training-collectives.md)（SP/Ulysses 子组 + 自动分解），[NVLink fabric](/concepts/nvlink-nvswitch-scale-up-fabric.md)（训练侧关 NVLink 域），[GPU SIMT](/concepts/gpu-simt-architecture.md)（DSMEM 一行）。
* **Indexes**: 手动同步 `papers/index.md`（+3）、`raw/papers/index.md`。未跑 `generate_indexes.py`。
* **Considered not ingested**: Para-Pipe (2609.04168, 边缘异构 SoC 算子流水，非 LLM fabric)；FlowTT (2609.03459, DLRM TT embedding GPU kernel)；Analog Photonic Interposer (2609.03125, 视觉 sensor↔模拟加速器)；Latency-Aware Multi-Agent LLM on Heterogeneous GPUs (2609.03335, serving 编排)；Einsummable 同窗 Barnacle/JuPyLive/区块链/FL/5G 等出范围；Sep 4 已跳过 AceSpec/Atlas/NOVA/CREDIT 当时仅扫过标题——今日全文入库；Characterizing multi-tenancy (2609.00817) 仍表征文。BusyBarn 仍无公开全文 PDF。先验跳过 Beacon/AXI4/survey 2608.28048 等仍适用。

## 2026-09-04

### Watch (morning)
* **Watch**: 2026-09-04 Asia/Shanghai AI infra 论文巡检。cs.AR recent/new = Thu 9/3 提交（含 cross）；已 ingest 的 LEAP/DynaNDE/CHIPSMORE/Sync Tax/FLINT/Maia/光互连/HYDRA/ReXpert/HCCL/DASH/DICE/Fovea/C2C/ThAME/3DLS/Mozart 与全部 hc2026-* 不重复。
* **Ingest**: Photonic Prefill PDF → `raw/papers/Scaling_Inference_Prefill_High_Radix_Photonic_2026.pdf` + stub `raw/papers/scaling-inference-prefill-photonic.md`（arXiv:2609.01821, 2026-09-01, cs.DC/cs.AR）。
* **Ingest**: AInfer-PD PDF → `raw/papers/AInfer_PD_InPlace_Prefill_Decode_MoE_2026.pdf` + stub `raw/papers/ainfer-pd-inplace-prefill-decode-moe.md`（arXiv:2609.00993, 2026-09-01, cs.DC）。
* **Creation** (papers): [Photonic Prefill](/papers/scaling-inference-prefill-photonic.md)（3D 光子 4× SU BW / 1152 pod；高 batch 2.1–3.2×、跨 pod 2.2–4.5×）；[AInfer-PD](/papers/ainfer-pd-inplace-prefill-decode-moe.md)（Ant；turnstile+DeepEP 相位隔离；vs Normal −7.1–22.5%、vs SGLang −24.8–32.9%）。
* **Update**: [Disaggregated Inference](/concepts/disaggregated-inference.md)（同池 P/D 复用一行 + 光学 DES），[NVLink NVSwitch Scale-Up Fabric](/concepts/nvlink-nvswitch-scale-up-fabric.md)（光学 1152 pod 对照），[NVIDIA CPO Roadmap](/concepts/nvidia-cpo-roadmap.md)（推理 prefill 量化）。
* **Indexes**: 手动同步 `papers/index.md`（+2）、`raw/papers/index.md`。未跑 `generate_indexes.py`。
* **Considered not ingested**: AceSpec (2609.02514, edge-cloud WAN speculative，出 WSE/NoC/NoW)；Atlas 3DGS VR (2609.02352)；NOVA eNVM on-chip training (2609.01948)；RunSoC automotive (2609.01614)；Batch Before You Time EDA (2609.02470)；H3DNAS / FORGE MCU / GadIR / HDL repair；CREDIT DSMEM；MeanField GPU scheduling；Characterizing multi-tenancy AI training (2609.00817, 表征)；Just Talk Once split FL (2609.01457)。先验跳过仍适用：Block-Diffusion/VARA/HBQ、Beacon、AXI4、LLM-H、survey 2608.28048、Gen-TAS、SNN、MeshReduce-U、Redwood、Ankhdjet、TerraceMoE、FPGA Transformer survey。BusyBarn 仍无公开全文 PDF。

## 2026-09-03

### Watch (morning)
* **Watch**: 2026-09-03 Asia/Shanghai AI infra 论文巡检。cs.AR new/recent = Wed 9/2 提交（12+cross）；Thu 9/3 美东列表上海早晨可能尚未放出。已 ingest 的 CHIPSMORE/Sync Tax/FLINT/Maia/光互连/HYDRA/ReXpert/HCCL/DASH/DICE/Fovea/C2C/ThAME/3DLS/Mozart 与全部 hc2026-* 不重复。
* **Ingest**: LEAP PDF → `raw/papers/LEAP_IMC_NoC_LLM_Inference_2026.pdf` + stub `raw/papers/leap-imc-noc-llm-inference.md`（arXiv:2609.00857, 2026-09-01, cs.AR；ICCAD'25 扩展）。
* **Ingest**: DynaNDE PDF → `raw/papers/DynaNDE_Near_Data_Expert_Scheduling_2026.pdf` + stub `raw/papers/dynande-near-data-expert-scheduling.md`（arXiv:2609.00407, 2026-09-01, cs.AR）。
* **Creation** (papers): [LEAP](/papers/leap-imc-noc-llm-inference.md)（NUS；IMC+NMC+INC；LEAP-D 片上 PD；vs A100 ≥2.55×/≥71.94×，vs H100 1.52×/24.91×）；[DynaNDE](/papers/dynande-near-data-expert-scheduling.md)（IIT；NPU–NDP 分析模型调度；vs MoNDE prefill/decode 2.6×/2.2×）。
* **Update**: [Disaggregated Inference](/concepts/disaggregated-inference.md)（LEAP-D 片上行），[Heterogeneous Inference](/concepts/heterogeneous-inference.md)（IMC/NMC/INC；NPU–NDP），[Interconnection Network Design Space](/concepts/interconnection-network-design-space.md)（IRCU INC），[Collective-Capable NoC](/concepts/collective-capable-noc.md)（对照 LEAP IRCU），[CXL Tiered Memory](/concepts/cxl-tiered-memory.md)（MoE CXL-NDP）。
* **Indexes**: 手动同步 `papers/index.md`（+2）、`raw/papers/index.md`。未跑 `generate_indexes.py`。
* **Considered not ingested**: Block-Diffusion edge (2609.01084, LPDDR/systolic 压缩，无 NoC/NoW/chiplet 互连增量)；VARA ReRAM (2609.00421, 通用激活稀疏 IMC)；HBQ (2609.00450, MICRO 量化)；SPEC CPU 2026 EPYC (2609.01527)；FPGA Transformer survey (2609.01212)；Analog-DB / FALCON / JENGA / energy-law / version-space / SILK replace。先验跳过仍适用：Beacon 2608.30932、AXI4 monitor、LLM-H、survey 2608.28048、Gen-TAS、SNN、MeshReduce-U、Redwood、Ankhdjet、TerraceMoE。BusyBarn（ISCA 2026）仍仅 artifact/Zenodo，无公开全文 PDF。3DLS 已入库不重复。

## 2026-09-02

### Watch (morning)
* **Watch**: 2026-09-02 Asia/Shanghai AI infra 论文巡检。cs.AR new 页 = Tue 9/1 提交；Wed 9/2 美东列表上海早晨可能尚未放出。已 ingest 的 Sync Tax/FLINT/Maia/光互连/HYDRA/ReXpert/HCCL/DASH/DICE/Fovea/C2C/ThAME/3DLS/Mozart 与全部 hc2026-* 不重复。
* **Ingest**: CHIPSMORE PDF → `raw/papers/CHIPSMORE_CIM_Chiplets_LLM_Inference_2026.pdf` + stub `raw/papers/chipsmore-cim-chiplets-llm-inference.md`（arXiv:2608.30509, 2026-08-31, cs.AR）。
* **Creation** (papers): [CHIPSMORE](/papers/chipsmore-cim-chiplets-llm-inference.md)（NUS；RRAM-ACIM+SRAM-DCIM + IPCN in-network DMAC；分层 KV；非复制多请求层流水；vs H100 Mistral-7B INT8 最高 2.38× 吞吐 / 27× 能效）。
* **Update**: [Disaggregated Inference](/concepts/disaggregated-inference.md)（层流水共享权重一行），[Heterogeneous Inference](/concepts/heterogeneous-inference.md)（CIM PE 异构），[Interconnection Network Design Space](/concepts/interconnection-network-design-space.md)（IPCN compute-in-interconnect）。
* **Indexes**: 手动同步 `papers/index.md`（+1）、`raw/papers/index.md`。未跑 `generate_indexes.py`。
* **Considered not ingested**: Beacon (2608.30932, LLM multi-agent chiplet HW-DSE，方法文、无新 fabric PHY/拓扑数，与 HYDRA 域重叠)；AXI4 transaction monitoring (2608.30435, Benini mixed-crit SoC)；LLM-based HW development hierarchical IRs (2608.30659, EDA)；Clock-gating MSP430 (2608.30954)；FABO routing (2608.30268)；adiabatic systolic (2608.30058)；SNN memory (2608.30444)；genomic storage thesis (2608.31004)；KORD (2608.30379)。先验跳过仍适用：survey 2608.28048、Gen-TAS、TerraceMoE gate-fail、VPP、CE-MoE、Blackwell CC、MeshReduce-U、edge Hydra 2608.25053、Intelligent Network WAN 2608.26453（出 WSE/NoC/NoW 范围）。BusyBarn（ISCA 2026）仍无公开全文 PDF。

## 2026-09-01

### Watch (morning)
* **Watch**: 2026-09-01 Asia/Shanghai AI infra 论文巡检。**无增量**。cs.AR recent/new 到 Mon 8/31（5 条；Tue 9/1 美东列表上海早晨尚未放出）。已 ingest 的 Sync Tax/FLINT/Maia/光互连/HYDRA/ReXpert/HCCL/DASH/DICE/Fovea/C2C/ThAME/3DLS/Mozart 与全部 hc2026-* 不重复。
* **Indexes**: 无 papers 变更。未跑 `generate_indexes.py`。
* **Considered not ingested**: AI Hardware Accelerators survey (2608.28048, 综述无新一作互连数)；Gen-TAS (2608.28160, FPGA-GPP 任务分配)；Neuromorphic numerical solvers (2608.28387)；DeepSeq3 (2608.28188, EDA GNN)；RVV 1.0 HPC (2608.28097)；TerraceMoE (2608.27874, MoE 分层 A2A 代价模型，step-level gate 失败、实测未进 hierarchical 区)；VPP (2608.26523, Ascend chunked-prefill 软件流水)；CE-MoE layer reconfig (2608.28511, 减 A2A 的模型层型，非 fabric)；Blackwell CC TEE (2608.26575)；LLM energy token/request (2608.28044)；cache LAH/S4-FIFO (2608.27975)。Fri 8/28 已跳过项（MeshReduce-U/SNN/Redwood/Ankhdjet/HOLMES/LLM-EDA 等）仍跳过。BusyBarn（ISCA 2026）仍仅 artifact/IEEE，无公开全文 PDF。

## 2026-08-31

### Watch (morning)
* **Watch**: 2026-08-31 Asia/Shanghai AI infra 论文巡检。cs.AR recent 到 Fri 8/28；Mon 8/31 美东列表上海早晨可能尚未放出。已 ingest 的 FLINT/Maia/光互连/HYDRA/ReXpert/HCCL/DASH/DICE/Fovea/C2C/ThAME/3DLS/Mozart/Iff 与全部 hc2026-* 不重复。
* **Ingest**: Synchronization Tax PDF → `raw/papers/Synchronization_Tax_GPU_Scale_Up_Domains_2026.pdf` + stub `raw/papers/synchronization-tax-gpu-scale-up.md`（arXiv:2608.22503, 2026-08-23, cs.DC）。
* **Creation** (papers): [Synchronization Tax](/papers/synchronization-tax-gpu-scale-up.md)（Cornell；8-GPU 域集体 >50% 是 barrier 等待；增广 Hockney T=pα+qS/B+τ，B* 随域规模下降）。
* **Update**: [NVLink fabric](/concepts/nvlink-nvswitch-scale-up-fabric.md)（带宽缩放 vs 域规模张力），[LLM Collectives](/concepts/llm-distributed-training-collectives.md)（墙钟含与 B 无关的 τ）。
* **Indexes**: 手动同步 `papers/index.md`（+1）、`raw/papers/index.md`。未跑 `generate_indexes.py`。
* **Considered not ingested**: MeshReduce-U (2608.26220, GNN/不规则 mesh NoC 编译器，非 LLM fabric)；SNN multicast (2608.26223)；Redwood (2608.26418, AI 设计加速器 EDA)；Ankhdjet (2608.26206, 三值 CiROM)；HOLMES yield (2608.26758)；LLM EDA orchestration (2608.27184)；DNA storage；SILK TOCTOU；vision generative edge。3D-IC Benchmark (2608.25155) 与 edge Hydra (2608.25053) 已于 8/28 跳过。BusyBarn 仍无公开 arXiv PDF。2603.22774 CPU slowdowns 替换版在窗口外。昨日跳过的 Simthesizer/NOVA/FlashAccel/TMR/SPICE 仍跳过。

## 2026-08-28

### Watch (morning)
* **Watch**: 2026-08-28 Asia/Shanghai AI infra 论文巡检。cs.AR new/recent 到 Thu 8/27（7 篇新稿 + 替换）；Fri 8/28 列表尚未放出。已 ingest 的 Maia/光互连/HYDRA/ReXpert/HCCL/DASH/DICE/Fovea/C2C/ThAME/3DLS/Mozart/Iff 与全部 hc2026-* 不重复。2608.24637 v2 数字未变（2.7×/3.8×/3.3×），不重入库。
* **Ingest**: FLINT PDF → `raw/papers/FLINT_HBF_LLM_Inference_2026.pdf` + stub `raw/papers/flint-hbf-llm-inference.md`（arXiv:2608.25062, 2026-08-25）。
* **Creation** (papers): [FLINT](/papers/flint-hbf-llm-inference.md)（HBF 基座 burst-buffer / phantom-plane / 只读 FTL；级联不是 DASH 双路径）。
* **Update**: [DASH](/papers/dash-dual-path-hbf-moe-inference.md)，[OXMIQ HBF](/papers/hc2026-oxmiq-hbf.md)，[TSV](/concepts/tsv-3d-physical-layer.md)，[DRAM](/concepts/dram-memory-system.md)，[3D Stacking](/concepts/3d-stacking-technologies.md)。
* **Indexes**: 手动同步 `papers/index.md`（+1）、`raw/papers/index.md`。未跑 `generate_indexes.py`。
* **Considered not ingested**: 3D-IC Benchmark Suite (2608.25155, UCLA Gupta，CATCH→3Dblox 物理设计测试集，无 LLM/NoC/NoW)；edge Hydra 表征 (2608.25053, AGX SoC + llama.cpp，与已入库 HYDRA 2608.19395 不是同一篇)；APT DiT 剪枝 (2608.25380)；BOOSTEDSOSA (2608.25346)；Syn2Logic (2608.25536)；Ising anneal (2608.26100)。cs.NI 近窗 5G/UAV/IoT/BGP/SlimTCP，无 LLM 互连。昨日跳过的 Simthesizer/NOVA/FlashAccel/TMR/SPICE/FIBER/HyperCut 与 2608.24637 v2 仍跳过。BusyBarn 仍无公开 PDF。

## 2026-08-27

### Watch (morning)
* **Watch**: 2026-08-27 Asia/Shanghai AI infra 论文巡检。cs.AR new/recent 到 Wed 8/26（Tue 8/25 提交；API 最新 2608.24664 15:05 UTC）。Thu 8/27 列表尚无更新提交。cs.NI 近窗多为 5G/量子/IoT；MemChannel CXL pooling 与 WiCi 无线 GPU 不入库。已 ingest 的 HYDRA/ReXpert/HCCL/DASH/DICE/Fovea/C2C/ThAME/3DLS/Mozart/Iff 与全部 hc2026-* 不重复。
* **Ingest**: Maia 200 全文 PDF → `raw/papers/Maia_200_Software_Defined_Dataflow_2026.pdf` + stub `raw/papers/maia-200-sdla.md`（arXiv:2608.24664, 2026-08-25）。
* **Ingest**: 晶圆级光互连热调谐 PDF → `raw/papers/Thermal_Tuning_Wafer_Scale_Optical_Interconnect_LLM_MoE_2026.pdf` + stub `raw/papers/wafer-scale-optical-interconnect-moe-thermal.md`（arXiv:2608.24637, 2026-08-25）。
* **Creation** (papers): [Maia 200 SDLA](/papers/maia-200-sdla.md)（归档全文，链到 HC 幻灯页，不重复峰值 TOPS）；[晶圆级光互连热 stall](/papers/wafer-scale-optical-interconnect-moe-thermal.md)。
* **Update**: [HC Maia 200](/papers/hc2026-microsoft-maia-200.md)（加归档指针；幻灯 <1 µs 与全文 ~4 µs 不混用），[Network-on-Wafer](/concepts/network-on-wafer.md)（光 interposer 近亲），[LLM Collectives](/concepts/llm-distributed-training-collectives.md)，[Protocol Stack](/concepts/interconnection-network-protocol-stack.md)（ATLv2），[3D Stacking](/concepts/3d-stacking-technologies.md)。
* **Indexes**: 手动同步 `papers/index.md`（+2）、`raw/papers/index.md`。未跑 `generate_indexes.py`。
* **Considered not ingested**: Simthesizer (2608.24650, serving 仿真器+agent，无互连架构)；Pipeline-Native Transformers (2608.23841, CPU decode 带宽)；Elastic KV (2608.23658)；MemChannel CXL (2608.21731, cs.NI pooling transport)；WiCi (2608.24204)。昨日跳过的 NOVA/FlashAccel/TMR/SPICE/FIBER/HyperCut/VIPER/M3D SRAM/MCM GPU/SYNTLOG/Optalysys 仍跳过。BusyBarn 仍无公开 PDF。NVHBM 是新闻博客，不是论文。

## 2026-08-26

### Hot Chips 2026 ingest
* **Ingest**: Day1/Day2 KEEP 幻灯 PDF → `raw/papers/HC2026_*.pdf` + Raw Source stub。数字只取 extract notes。**未**拷贝 Micron Confidential。
* **Creation** (papers): [Rubin](/papers/hc2026-nvidia-rubin.md), [MI455X](/papers/hc2026-amd-instinct-mi455x.md), [Helios UALoE](/papers/hc2026-amd-helios-ualoe.md), [Crescent Island](/papers/hc2026-intel-crescent-island.md), [Vera CPU](/papers/hc2026-nvidia-vera.md), [CS-4](/papers/hc2026-cerebras-cs4.md), [MTIA 400](/papers/hc2026-meta-mtia-400.md), [Maia 200](/papers/hc2026-microsoft-maia-200.md), [TPU 8](/papers/hc2026-google-tpu8.md), [SN50](/papers/hc2026-sambanova-sn50.md), [BlueField-4](/papers/hc2026-nvidia-bluefield-4.md), [Groq 3 LPX](/papers/hc2026-nvidia-groq-3-lpx.md), [Spectrum-X Multiplane](/papers/hc2026-nvidia-spectrum-x-multiplane.md), [Jalapeño](/papers/hc2026-openai-jalapeno.md), [Thor Ultra](/papers/hc2026-broadcom-thor-ultra.md)。教程/海报 7 页见同日上一小节。
* **Update**: [Vera Rubin NVL72](/entities/nvidia-vera-rubin-nvl72.md), [Groq 3 LPX](/entities/nvidia-groq-3-lpx.md), [Cerebras WSE](/entities/cerebras-wse.md), [NVLink fabric](/concepts/nvlink-nvswitch-scale-up-fabric.md), [HCCL](/papers/hccl-meta-mtia-300-collective-communication.md)（MTIA 400 2D mesh / 1.2 TB/s SU）, [CXL Tiered Memory](/concepts/cxl-tiered-memory.md)（Diamond Rapids CXL 3.0 1LM/Flat2LM 三行）, [TPU v4 OCS](/concepts/tpu-v4-ocs-reconfigurable-fabric.md)（链 TPU 8）。
* **Schema**: 公司加 `microsoft / openai / broadcom / intel / sambanova`；网络加 `ualink / ualoe`。
* **Indexes**: 手动同步 `papers/index.md`（+15）、`entities/index.md`、`raw/papers/index.md`。未跑 `generate_indexes.py`。
* **Skip as full papers**: Micron Confidential；Opticore；LUTs and Bolts；RISC-V / Canonical / Infineon；Day1 Arm AGI / IBM Z / Diamond Rapids（仅 CXL 三行）/ welcome / awards / Waymo / BosSemi / Fujitsu / Wildcat；Day2 Samsung LPDDR5X-PIM / XCENA MX1 / closing / Versal RF / Versal Premium Gen2。

### Hot Chips 2026 tutorials / posters ingest
* **Ingest**: Handy / Samsung / SK hynix / d-Matrix / OXMIQ / NVIDIA Fusion 教程 PDF + Pistil 海报 PDF → `raw/papers/HC2026_*.pdf` + Raw Source stub。**未**拷贝、未 ingest Micron Confidential 教程。
* **Creation** (papers): [Handy HBM 开场](/papers/hc2026-handy-hbm-tutorial.md), [Samsung B-die / zHBM](/papers/hc2026-samsung-hbm-base-die.md), [SK hynix packaging](/papers/hc2026-skhynix-hbm-advanced-packaging.md), [d-Matrix Raptor](/papers/hc2026-dmatrix-raptor-3d-dram.md), [OXMIQ HBF](/papers/hc2026-oxmiq-hbf.md), [NVIDIA NVLink Fusion](/papers/hc2026-nvidia-riscv-nvlink-fusion.md), [Pistil](/papers/hc2026-pistil-20-chiplet-slm.md)。
* **Update**: [3D Stacking](/concepts/3d-stacking-technologies.md)（SK HyB vs HBM4E；Samsung zHBM WoW+HCB）, [Hybrid Bonding](/papers/hybrid-bonding-3d-integration-recent.md), [3D-Stacked AI Chip](/concepts/3d-stacked-ai-chip.md)（Raptor 1-Hi logic-on-top）, [DRAM](/concepts/dram-memory-system.md), [TSV](/concepts/tsv-3d-physical-layer.md), [Network-on-Wafer](/concepts/network-on-wafer.md)（zHBM 不是晶圆级 NoW）, [DASH](/papers/dash-dual-path-hbf-moe-inference.md)（OXMIQ 对照）, [NVLink fabric](/concepts/nvlink-nvswitch-scale-up-fabric.md), [Vera Rubin NVL72](/entities/nvidia-vera-rubin-nvl72.md)。
* **Schema**: 公司标签加 `samsung / sk-hynix / d-matrix / oxmiq`；技术加 `hbf`。未加 intel / microsoft / openai。
* **Indexes**: 手动同步 `papers/index.md`（+7）、`raw/papers/index.md`。未跑 `generate_indexes.py`。
* **Skip**: Micron Confidential；Opticore（photonic compute）；LUTs and Bolts（edu ring NoC）；RISC-V / Canonical / Infineon。


### Watch (morning, no increment)
* **Watch**: 2026-08-26 Asia/Shanghai AI infra 论文巡检。cs.AR new/recent 聚焦 Tue 8/25（Wed 8/26 列表尚未出）；扩展核对 FlashAccel 替换版（2607.10186v2, replaced 2026-08-22）。已 ingest 的 HYDRA/ReXpert/HCCL/DASH 等不重复。
* **No increment**: 本轮无 WSE/NoC/NoW/3D/chiplet/LLM 互连合格全文。不硬凑入库。
* **Considered not ingested**: NOVA (2608.22613, 4F² VCT + peri-over-cell 两层 NMP，HB/TSV 仅作 DRAM 堆叠带宽，无 NoC/chiplet/NoW 拓扑增量)；FlashAccel (2607.10186v2, GPU 内 HBF 权重+KV 布局/SRAM 预取/管理软件，相对已 ingest 的 DASH 双路径 UCIe 无互连架构增量)；SYNTLOG FSM FPGA (2608.23288)；systolic PE approx (2608.22378)；NoTB RTL (2608.21962)；FPGA compression survey (2608.21657)；Optalysys photonic compute-in-transit (2608.21536)；M3D 6T SRAM 2nm (2608.22741)；VIPER PIM DSE (2608.23404)；MCM GPU cycle simulator (2608.22602)；TherMapNet (2608.21887)。昨日跳过的 TMR/SPICE/FIBER/HyperCut/FPGA NoC CAD/DTX/SLA/H100 load/HBM reliability/MAGMA/TokenPowerSandbox/HCRMap 仍跳过。BusyBarn 仍无公开 PDF。WATOS (2512.12279) 在窗口外。

## 2026-08-25
* **Watch**: 2026-08-25 Asia/Shanghai AI infra 论文巡检。cs.AR pastweek 最新到 Mon 8/24（6 篇）；Tue 8/25 列表尚未出。昨日已 ingest 的 HYDRA（2608.19395）不重复。
* **No increment**: 本轮无 WSE/NoC/NoW/3D/LLM 互连合格全文。不硬凑入库。
* **Considered not ingested**: TMR wide-link NoC router (2608.21288, Benini 组，512-bit/2-cycle/7nm TMR，偏 SEE 可靠性而非 LLM 互连拓扑)；SPICE MoE prefetch (2608.21240, PCIe expert offload 投机预取，软件编排)；FIBER (2608.19628)；HyperCut (2608.19296, tiled NoC 层间调度，唯一偏 LLM 的是 GPT-2 decode)；FPGA NoC CAD / DTX / SLA / H100 load / HBM reliability / MAGMA / TokenPowerSandbox / HCRMap 仍跳过。BusyBarn 仍无公开 PDF。

## 2026-08-24
* **Watch**: 2026-08-24 Asia/Shanghai AI infra 论文巡检。近 7 天 cs.AR（8/17–8/21）仍多 FPGA/RTL/GPU SIMT；WSE/NoC/NoW/3D/LLM 互连增量里只选出 1 篇有架构实质的全文。已 ingest 的 ReXpert/HCCL/DASH（08-21）、DICE（08-20）、Fovea/C2C-Explorer/ThAME（08-19）、Iff/3DLS/Mozart（08-18）不重复。
* **Ingest**: HYDRA PDF → `raw/papers/HYDRA_Heterogeneous_Chiplet_DSE_Hybrid_LLM_2026.pdf` + stub `raw/papers/hydra-heterogeneous-chiplet-dse-hybrid-llm.md`（arXiv:2608.19395, 2026-08-19）。
* **Creation** (papers): [HYDRA](/papers/hydra-heterogeneous-chiplet-dse-hybrid-llm.md)。
* **Update**: [C2C-Explorer](/papers/c2c-explorer-chip-to-chip-interconnect-llm.md), [Disaggregated Inference](/concepts/disaggregated-inference.md), [Interconnection Network Design Space](/concepts/interconnection-network-design-space.md), [Interconnection Network Protocol Stack](/concepts/interconnection-network-protocol-stack.md), [Network-on-Wafer](/concepts/network-on-wafer.md)。
* **Indexes**: 手动同步 `papers/index.md`（+1）、`raw/papers/index.md`。
* **Considered not ingested**: FPGA NoC CAD (2608.17266)；DTX (2608.16953)；SLA scheduling (2608.16336)；H100 global load (2608.15764)；FIBER (2608.19628, GPU SIMT/寄存器)；HBM reliability (2608.19471)；MAGMA (2608.18366, FPGA GMM 视觉)；TokenPowerSandbox (2608.18149, 能耗 serving)；HCRMap (2607.11586, 3.5D MoE 映射，先前跳过、与 Mozart 重叠)。BusyBarn 仍无公开全文 PDF。本周合格增量只有 HYDRA，不硬凑 2–4 篇。

## 2026-08-21
* **Watch**: 2026-08-21 Asia/Shanghai AI infra 论文巡检。近 7–14 天 cs.AR 仍多 GNN/RTL/FPGA/SNN；WSE/NoC/NoW/3D/LLM 互连增量里选出 3 篇有架构实质的全文。已 ingest 的 Iff/3DLS/Mozart（08-18）、Fovea/C2C-Explorer/ThAME（08-19）、DICE（08-20）不重复。
* **Ingest**: ReXpert PDF → `raw/papers/ReXpert_MoE_ReRAM_Near_Memory_Disaggregated_Serving_2026.pdf` + stub `raw/papers/rexpert-reram-nmc-disaggregated-moe.md`（arXiv:2608.13962, 2026-08-14）。
* **Ingest**: HCCL PDF → `raw/papers/HCCL_Collective_Communication_Meta_MTIA_300_2026.pdf` + stub `raw/papers/hccl-meta-mtia-300-collective-communication.md`（arXiv:2608.00358；abs 自称 SC '26，未核程序册）。
* **Ingest**: DASH PDF → `raw/papers/DASH_Dual_Path_HBF_MoE_LLM_Inference_2026.pdf` + stub `raw/papers/dash-dual-path-hbf-moe-inference.md`（arXiv:2608.14333, 2026-08-14）。
* **Creation** (papers): [ReXpert](/papers/rexpert-reram-nmc-disaggregated-moe.md), [HCCL](/papers/hccl-meta-mtia-300-collective-communication.md), [DASH](/papers/dash-dual-path-hbf-moe-inference.md)。
* **Update**: [Disaggregated Inference](/concepts/disaggregated-inference.md), [LLM Distributed Training Collectives](/concepts/llm-distributed-training-collectives.md), [DRAM and Memory System](/concepts/dram-memory-system.md), [TSV Physical Layer](/concepts/tsv-3d-physical-layer.md), [3D Stacking Technologies](/concepts/3d-stacking-technologies.md)；交叉 [ThAME](/papers/thame-3d-memory-enabled-heterogeneous-moe.md)、[3DLS](/papers/3dls-3d-logic-stacked-disaggregated-llm-serving.md)、[C2C-Explorer](/papers/c2c-explorer-chip-to-chip-interconnect-llm.md)、[Meta RDMA](/papers/rdma-over-ethernet-meta-training.md)。
* **Schema**: `SCHEMA.md` 公司标签加 `meta`。
* **Indexes**: 手动同步 `papers/index.md`（+3）、`raw/papers/index.md`。
* **Considered not ingested**: FPGA NoC CAD (2608.17266, FPL 2024 投稿窗口、FPGA 布局布线，无 LLM 架构增量)；DTX (2608.16953, 训练脉动/VLIW，无互连/3D/chiplet)；Dryas (2608.12934, Enzian ECI 跟踪引擎)；HBF Sucks / Potential Applications of HBF / Beyond Capacity 的姊妹短文 (2608.11668/13127/13868, 表征或短 CAL，架构增量已被 DASH 覆盖)；Hardware Design and Security (2608.05063, 安全)；SLA scheduling (2608.16336)；H100 global load (2608.15764)；BusyBarn 仍无公开全文 PDF（仅 artifact/IEEE）；先前跳过的 SHIFT/HCRMap/SiFAR/CLIP-3D/Chiplet-Contiguous/DeepStack/3D-Flow/DyPNet-MSC/Trivance/200mm InOx/2608.15118 仍无新全文增量。

## 2026-08-20
* **Watch**: 2026-08-20 Asia/Shanghai AI infra 论文巡检。近 7–14 天 cs.AR 多为 GNN/RTL/FPGA CAD，WSE/NoC/NoW/3D/LLM 互连增量很少。已 ingest 的 Iff/3DLS/Mozart（08-18）与 Fovea/C2C-Explorer/ThAME（08-19）不重复。
* **Ingest**: DICE PDF → `raw/papers/DICE_Detailed_Inter_Chiplet_End_to_End_PHY_Modeling_2026.pdf` + stub `raw/papers/dice-detailed-inter-chiplet-end-to-end-phy-modeling.md`（arXiv:2607.24221；PDF 页眉仍为 ISCA 2026 submission draft）。
* **Creation** (papers): [DICE](/papers/dice-detailed-inter-chiplet-end-to-end-phy-modeling.md)。
* **Update**: [Interconnection Network Protocol Stack](/concepts/interconnection-network-protocol-stack.md)（chiplet PHY/FEC/PAM4）、[C2C-Explorer](/papers/c2c-explorer-chip-to-chip-interconnect-llm.md)、[Network-on-Wafer](/concepts/network-on-wafer.md)、[UB 物理层](/concepts/ub-physical-layer.md)。
* **Indexes**: 手动同步 `papers/index.md`（+1）、`raw/papers/index.md`。
* **Considered not ingested**: Collective Communication for Distributed LLM Systems (2608.15118, 集群级 AR/RS/AG/A2A 教程，与已有 collectives 概念重叠、非 WSE/NoC/NoW/3D)；200 mm M3D InOx (2608.09508, 器件/工艺)；BusyBarn (ISCA 2026 晶圆级 LLM 映射+BALD，IEEE 付费、无公开 PDF，数字无法核)；Ouroboros / FlatAttention / ELMoE-3D / ATLAS 等 3–5 个月前工作超出 1–2 月窗口。先前跳过的 SHIFT/HCRMap/SiFAR/CLIP-3D/Chiplet-Contiguous/DeepStack/3D-Flow/DyPNet-MSC/Trivance 仍无新全文增量。

## 2026-08-19
* **Watch**: 2026-08-19 Asia/Shanghai AI infra 论文巡检。检索近 7–14 天并扩展到约 2 个月：WSE / NoC / NoW / 3D IC / LLM 加速器互连。昨日已 ingest 的 Iff/3DLS/Mozart 未重复。
* **Ingest**: Fovea PDF → `raw/papers/Fovea_Physical_Implication_Aware_Wafer_Scale_DSE_2026.pdf` + stub `raw/papers/fovea-physical-implication-aware-wafer-scale-dse.md`（arXiv:2608.03285, 2026-08-04）。
* **Ingest**: C2C-Explorer PDF → `raw/papers/C2C_Explorer_Chip_to_Chip_Interconnect_LLM_2026.pdf` + stub `raw/papers/c2c-explorer-chip-to-chip-interconnect-llm.md`（arXiv:2608.08611, DAC 2026 自称）。
* **Ingest**: ThAME PDF（v2）→ `raw/papers/ThAME_3D_Memory_Enabled_Heterogeneous_MoE_2026.pdf` + stub `raw/papers/thame-3d-memory-enabled-heterogeneous-moe.md`（arXiv:2607.17074；昨日仅摘要、今日全文）。
* **Creation** (papers): [Fovea](/papers/fovea-physical-implication-aware-wafer-scale-dse.md), [C2C-Explorer](/papers/c2c-explorer-chip-to-chip-interconnect-llm.md), [ThAME](/papers/thame-3d-memory-enabled-heterogeneous-moe.md)。
* **Update**: [Network-on-Wafer](/concepts/network-on-wafer.md)（Fovea 可行域/DSE）, [3D Stacking Technologies](/concepts/3d-stacking-technologies.md)（CBA+HB）, [3D-Stacked AI Chip](/concepts/3d-stacked-ai-chip.md), [LLM Distributed Training Collectives](/concepts/llm-distributed-training-collectives.md), [Cerebras WSE](/entities/cerebras-wse.md), Mozart / WoW / 3DLS 论文页交叉引用。
* **Indexes**: 手动同步 `papers/index.md`（+3）。
* **Considered not ingested**: SHIFT (2606.28754, 计算搬迁 vs 数据搬迁，对比「晶圆级 LLM 服务」但主贡献偏 runtime)；HCRMap (2607.11586, 3.5D MoE 映射，与 Mozart 重叠且偏调度)；SiFAR (2607.08973, 软件同步-free AllReduce)；HyNoC (FPGA VLIW NoC, LLaMA 只作负载)；CLIP-3D (2607.12788, 通用 3D-IC 热/布局, 非 LLM)；200 mm M3D InOx (2608.09508, 器件/工艺为主)；Chiplet-Contiguous Layout / locality simulator (2606.11718/11716, 多 chiplet GPU GEMM)；DeepStack / 3D-Flow / DyPNet-MSC / Trivance 仍缺相对 wiki 的新增量或全文无新实质。无增量条目不单列「无增量」，因本轮有三篇 ingest。

## 2026-08-18
* **Watch (first-run)**: 2026-08-18 Asia/Shanghai 首轮 AI infra 论文巡检。检索 2025–2026（偏近 2–8 周）WSE / NoC / NoW / 3D IC / LLM 加速器。已有页未重复 ingest：FlooNoC collectives、Cerebras/WSE、Voxel、WaferLLM、MOCAP、hybrid bonding 综述。
* **Considered not ingested**: ThAME (arXiv:2607.17074, ESWEEK-26, 15.7×/9.8× 仅摘要级)；DeepStack (2604.04750, 与 Voxel DSE 重叠)；3D-Flow FlashAttention hybrid-bond (2602.11016)；DyPNet-MSC photonic NoW (ISPASS 2026)；Trivance AllReduce (2602.17254)；RPU (2602.18568)；CHIME (2601.19908)。
* **Ingest**: Iff et al. WoW NoW PDF → `raw/papers/Network_Design_Wafer_Scale_WoW_Hybrid_Bonding_2026.pdf` + stub `raw/papers/network-design-wafer-scale-wow-hybrid-bonding.md`（arXiv:2603.05266）。
* **Ingest**: 3DLS PDF → `raw/papers/3DLS_3D_Logic_Stacked_Disaggregated_LLM_Serving_2026.pdf` + stub `raw/papers/3dls-3d-logic-stacked-disaggregated-llm-serving.md`（arXiv:2607.01617, IEEE CAL 2026）。
* **Ingest**: Mozart PDF → `raw/papers/Mozart_35D_Wafer_Scale_MoE_Training_2026.pdf` + stub `raw/papers/mozart-35d-wafer-scale-moe-training.md`（arXiv:2603.07006）。
* **Creation** (papers): [WoW Network Design](/papers/network-design-wafer-scale-wow-hybrid-bonding.md), [3DLS](/papers/3dls-3d-logic-stacked-disaggregated-llm-serving.md), [Mozart](/papers/mozart-35d-wafer-scale-moe-training.md)。
* **Creation** (concepts): [Network-on-Wafer](/concepts/network-on-wafer.md) — 三条 WSI 物理路线 + 放置即拓扑。
* **Update**: [3D Stacking Technologies](/concepts/3d-stacking-technologies.md), [3D-Stacked AI Chip](/concepts/3d-stacked-ai-chip.md), [Disaggregated Inference](/concepts/disaggregated-inference.md), [Cerebras WSE](/entities/cerebras-wse.md), [Post-Moore Architecture Frontiers](/concepts/post-moore-architecture-frontiers.md), [LLM Distributed Training Collectives](/concepts/llm-distributed-training-collectives.md), `SCHEMA.md`（加 `now / network-on-wafer / wafer-on-wafer`）。
* **Indexes**: 手动同步 `concepts/index.md`（+1）、`papers/index.md`（+3）。

## 2026-08-13
* **Ingest**: Corner To Corner Route 交互可视化 → `raw/articles/corner-to-corner-route.html` + 摘录 `raw/articles/corner-to-corner-route.md`（6×8 AIC 折叠多环、RBRG 转弯服务、相位约束最短路）。
* **Creation**: [AIC Folded Multi-Ring NoC](/concepts/aic-folded-multi-ring-noc.md) — floorplan 常量、微边周期表、H→V→H 合法性、对角 194 cyc / 53.7 mm 复现。
* **Update**: [Linear and Ring Topology](/concepts/linear-ring-topology.md), [Mesh and Torus Topology](/concepts/mesh-torus-topology.md), [Deterministic Routing and DOR](/concepts/deterministic-routing-dor.md), [Topology Optimization Variants](/concepts/topology-optimization-variants.md) — 折叠多环/几何 DOR 交叉引用。
* **Indexes**: 手动同步 `concepts/index.md`（+1 条）。

## 2026-07-31
* **Layer 1 Ingest (New Study Series)**: 3D NoC 研究 Phase 1（Layer 1 物理层）开篇，4 raw 学记 → `raw/articles/3d-noc-study-{01-tsv-process-tech,02-monolithic-vs-tsv,03-hybrid-bonding,04-3d-mesh-baseline}.md`（侧重 TSV 物理 + 三路线对比 + 商业现实 + Feero baseline）。
* **Creation** (papers): [Katti TSV 2010](papers/katti-tsv-technology-roadmap-2010.md) — TSV 综述原典入口；[Batude Monolithic 2011](papers/batude-monolithic-3d-review-2011.md) — Monolithic 综述入口；[Hybrid Bonding Recent](papers/hybrid-bonding-3d-integration-recent.md) — Cu-Cu 直接键合综述；[Feero 3D Mesh Stan 2008](papers/feero-3d-mesh-noc-stan-2008.md) — 3-D Mesh NoC 拓扑 baseline。
* **Creation** (concepts): [TSV Physical Layer](concepts/tsv-3d-physical-layer.md) — TSV 工艺 + KOZ + 寄生 + 热 + 良率 五约束概念页；[3D Stacking Technologies](concepts/3d-stacking-technologies.md) — TSV / Monolithic / Hybrid Bonding 三路线对比 + 对 3D NoC 设计含义。
* **Update**: [3D-Stacked AI Chip](concepts/3d-stacked-ai-chip.md) + [Post-Moore Architecture Frontiers](concepts/post-moore-architecture-frontiers.md) 反向链接在 #5 步补。`SCHEMA.md` tag taxonomy 加 `3d / tsv / monolithic / hybrid-bonding / through-silicon-via / microbump / cu-cu / packaging / integration / sequential-integration`（既有 `chiplet / physical-layer` 等保留，无重复）。
* **Indexes**: 手动同步 `concepts/index.md`（+2 条）、`papers/index.md`（+4 条）。

## 2026-07-30
* **Ingest**: Ali (@waterloo_intern) '22580: From GPT2 to Kimi3, Explained' (2026-07-27 X 长文) → `raw/articles/22580 From GPT2 to Kimi3, Explained.md`（551 行，已存）。
* **Creation** (entities): [Moonshot AI Kimi K3](/entities/moonshot-ai-kimi-k3.md) — K3 模型实体 + 架构骨架 + 与 GPT-2 尺度对照。
* **Creation** (concepts): [Linear Attention Evolution](/concepts/linear-attention-evolution.md) — GPT-2 → Linear Attn → DeltaNet → Gated DeltaNet → KDA 七年演化主线；[Attention Residuals](/concepts/attention-residuals.md) — AttnRes 深度方向选择性残差检索；[Stable Latent MoE](/concepts/stable-latent-moe.md) — K3 MoE 框架（latent-space + Quantile Balancing + 898 expert/16+2 active）。
* **Creation** (papers): [Ali 22580 From GPT2 to Kimi3](/papers/ali-22580-from-gpt2-to-kimi3.md) — 论文摘要页（含全部章节结构 + 关键代码 + 数学公式）。
* **Update**: [WaferLLM System](/concepts/waferllm-system.md) — 新增 §"与 Kimi K3 的同构关系" + 相关概念交叉引用，frontmatter sources/updated 同步；[Prefill-Decode Resource Divergence](/concepts/prefill-decode-divergence.md) — 新增 Linear Attention Evolution 与 K3 交叉引用（KDA 改变 decode bandwidth 格局），frontmatter 同步。
* **Update**: [SCHEMA.md](/SCHEMA.md) tag taxonomy 实际未改动（新页 tags 全部命中既有 taxonomy：attention/moe/llm/architecture/moonshot/optimization/kernel/inference 等）。
* **Indexes**: 手动同步 `concepts/index.md`（+3 条）、`entities/index.md`（+1 条）、`papers/index.md`（+1 条）。

## 2026-07-24
* **Ingest**: 金观涛、华国凡《控制论与科学方法论》→ `raw/books/控制论与科学方法论-金观涛-华国凡.mobi` + 结构化摘录 `raw/books/cybernetics-and-scientific-methodology.md`（源：`/home/luke/下载/控制论与科学方法论.mobi`）。
* **Creation**: [Cybernetics and Scientific Methodology](/concepts/cybernetics-and-scientific-methodology.md), [Black-Box Epistemology](/concepts/black-box-epistemology.md)。
* **Update**: [Architecture Paper Reading Methodology](/concepts/architecture-paper-reading-methodology.md), [Architecture Benchmark Methodology](/concepts/architecture-benchmark-methodology.md), [Network Interface and System-Level Design](/concepts/network-interface-and-system-design.md), [Quantitative Architecture Fundamentals](/concepts/quantitative-architecture-fundamentals.md) — 黑箱/负反馈方法论交叉引用。

## 2026-07-22
* **Ingest**: 论文精读专项 paper-deepdive Day 1–8 + OVERVIEW → `raw/articles/paper-deepdive-day-01.md` … `day-08.md`、`paper-deepdive-overview.md`（源：`openclawdata/.../paper-deepdive/`）。
* **Creation**: [CMP NoC Pareto Design Tradeoffs](/concepts/cmp-noc-pareto-design-tradeoffs.md), [High-Radix Clos Adaptive Routing](/concepts/high-radix-clos-adaptive-routing.md), [TPU v4 OCS Reconfigurable Fabric](/concepts/tpu-v4-ocs-reconfigurable-fabric.md), [NVLink NVSwitch Scale-Up Fabric](/concepts/nvlink-nvswitch-scale-up-fabric.md), [Paper Deep-Dive Map](/summaries/paper-deepdive.md)；papers：`route-packets-not-wires`, `hoskote-5ghz-mesh-polaris`, `balfour-tiled-cmp-noc-tradeoffs`, `dally-virtual-channel-flow-control`, `kim-adaptive-routing-high-radix-clos`, `tpu-v4-optically-reconfigurable`, `nvidia-nvlink-hopper-blackwell`。
* **Update**: [WSE Reduce Algorithms](/concepts/wse-reduce-algorithms.md), [NoC Research Methodology and Case Studies](/concepts/noc-research-methodology-case-studies.md), [Virtual Channel Flow Control](/concepts/virtual-channel-flow-control.md), [Clos and Fat-Tree Topology](/concepts/clos-fat-tree-topology.md), [Adaptive Routing for NoC](/concepts/adaptive-routing-noc.md), [Architecture Paper Reading Methodology](/concepts/architecture-paper-reading-methodology.md), [Post-Moore Architecture Frontiers](/concepts/post-moore-architecture-frontiers.md), [Near-Optimal Wafer-Scale Reduce](/papers/near-optimal-wafer-scale-reduce.md), [Interconn-Study 21d Knowledge Map](/summaries/interconn-study-21d-knowledge-map.md), [Cerebras WSE](/entities/cerebras-wse.md), [Nvidia Vera Rubin NVL72](/entities/nvidia-vera-rubin-nvl72.md) — 精读链与 OCS/NVLink 对照交叉引用。

## 2026-07-21
* **Ingest**: Dally & Towles 互连网络 Day 19–21 → `raw/articles/interconn-study-21d-day-19.md` … `day-21.md`（源：`openclawdata/.../interconn-study-21d/day-19..21.md`；21 天计划完结）。
* **Creation**: [Network Interface and System-Level Design](/concepts/network-interface-and-system-design.md), [NoC Research Methodology and Case Studies](/concepts/noc-research-methodology-case-studies.md), [Interconn-Study 21d Knowledge Map](/summaries/interconn-study-21d-knowledge-map.md)。
* **Update**: [Interconnection Network Design Space](/concepts/interconnection-network-design-space.md), [Interconnection Network Protocol Stack](/concepts/interconnection-network-protocol-stack.md), [Flow Control Fundamentals](/concepts/flow-control-fundamentals.md), [Virtual Channel Flow Control](/concepts/virtual-channel-flow-control.md), [Mesh and Torus Topology](/concepts/mesh-torus-topology.md), [Architecture Paper Reading Methodology](/concepts/architecture-paper-reading-methodology.md), [NoC Router Pipeline Optimizations](/concepts/noc-router-pipeline-optimizations.md), [Cerebras WSE](/entities/cerebras-wse.md), [Arch-Study 30d Knowledge Map](/summaries/arch-study-30d-knowledge-map.md) — NI/拥塞、论文案例、21 天地图交叉引用。

## 2026-07-17
* **Ingest**: Zotero 新下载 22 篇 PDF → `raw/papers/*.pdf`（上次批量 Find Available PDF / arXiv 直下）。
* **Creation** (papers + raw stubs): [MOCAP](/papers/mocap-wafer-scale-chunked-pipelining.md), [SuperInfer](/papers/superinfer-slo-aware-rotary-scheduling.md), [Heterogeneous Computing Agents](/papers/heterogeneous-computing-ai-agent-inference.md), [pHost](/papers/phost-coflow-aware-packet-scheduling.md), [Multi-Branch Self-Drafting](/papers/multi-branch-self-drafting-llm-inference.md), [M5 CXL](/papers/m5-cxl-tiered-memory-page-migration.md), [DynaX](/papers/dynax-sparse-attention-acceleration.md), [HyperMR](/papers/hypermr-hypergraph-matrix-storage-cim.md), [Comm/Comp Parallelism](/papers/optimizing-comm-comp-parallelism-training.md), [Silent Data Corruptions](/papers/silent-data-corruptions-production-cpu.md), [Cache-Resident LLC](/papers/cache-resident-llm-inference-llc.md), [PRESERVE](/papers/preserve-prefetch-weights-kv-cache.md), [FlexInfer](/papers/flexinfer-on-device-llm-offloading.md), [Code-Form Planning](/papers/code-form-planning-llm-reasoning.md), [Mixed Precision Training](/papers/mixed-precision-training.md), [HCache](/papers/hcache-fast-state-restoration.md), [Cloud-Scale RPC](/papers/cloud-scale-rpc-characterization.md), [CosMoS](/papers/cosmos-disaggregated-memory-data-movement.md), [PANDA](/papers/panda-adaptive-prefetch-dataflow.md), [Aurelia](/papers/aurelia-cxl-fabric-tentacle.md), [Alibaba HPN](/papers/alibaba-hpn-datacenter-network-llm.md), [Meta RDMA](/papers/rdma-over-ethernet-meta-training.md).
* **Creation** (concepts): [CXL Tiered Memory](/concepts/cxl-tiered-memory.md), [Mixed Precision Training](/concepts/mixed-precision-training.md).
* **Update**: [WaferLLM System](/concepts/waferllm-system.md), [Prefill-Decode Divergence](/concepts/prefill-decode-divergence.md), [Disaggregated Inference](/concepts/disaggregated-inference.md), [DSpark Speculative Decoding](/concepts/dspark-speculative-decoding.md), [LLM Distributed Training Collectives](/concepts/llm-distributed-training-collectives.md), [Heterogeneous Inference](/concepts/heterogeneous-inference.md), `SCHEMA.md`（补 speculative-decoding / dataflow / cxl / rdma）。
* **Indexes**: `generate_indexes.py` 重生成。

## 2026-07-14
* **Ingest**: Goossens et al. Æthereal NoC PDF → `raw/papers/Aethereal_Network_on_Chip_Concepts_Architectures_Implementations_2005.pdf`（Zotero: 4PFJG7KE, IEEE MDT 2005, DOI 10.1109/MDT.2005.99）。
* **Creation**: [Æthereal NoC](/concepts/aethereal-noc.md), [papers/aethereal-network-on-chip.md](/papers/aethereal-network-on-chip.md), `raw/papers/aethereal-network-on-chip.md`。
* **Update**: [Switching Principles](/concepts/switching-principles.md), [Flow Control Fundamentals](/concepts/flow-control-fundamentals.md), [Virtual Channel Flow Control](/concepts/virtual-channel-flow-control.md), [NoC Router 微架构](/concepts/noc-router-microarchitecture.md), [Deterministic Execution](/concepts/deterministic-execution.md), [Cerebras Color Mechanism](/concepts/cerebras-color-mechanism.md), [Interconnection Network Design Space](/concepts/interconnection-network-design-space.md) — TDM GS / 确定性通信对照交叉引用。

## 2026-07-13
* **Ingest**: Dally & Towles 互连网络 Day 15–18 → `raw/articles/interconn-study-21d-day-15.md` … `day-18.md`（源：`openclawdata/.../interconn-study-21d/day-15..18.md`）。
* **Creation**: [Flow Control Fundamentals](/concepts/flow-control-fundamentals.md), [Virtual Channel Flow Control](/concepts/virtual-channel-flow-control.md), [NoC Router Pipeline and Allocators](/concepts/noc-router-pipeline-allocators.md), [NoC Router Pipeline Optimizations](/concepts/noc-router-pipeline-optimizations.md)。
* **Update**: [Switching Principles](/concepts/switching-principles.md), [NoC Router 微架构](/concepts/noc-router-microarchitecture.md), [Deadlock-Free Routing CDG and Dally Theorem](/concepts/deadlock-free-routing-cdg-dally.md), [Duato Escape VC Deadlock-Free Routing](/concepts/duato-escape-vc-deadlock-free-routing.md), [Topology Optimization Variants](/concepts/topology-optimization-variants.md), [Cerebras Color Mechanism](/concepts/cerebras-color-mechanism.md), [Interconnection Network Design Space](/concepts/interconnection-network-design-space.md), [Cerebras WSE](/entities/cerebras-wse.md) — 流控/VC/流水线交叉引用。
* **Ingest**: 体系结构 30 天学习笔记 Day 27–30 → `raw/articles/arch-study-30d-day-27.md` … `day-30.md`（源：`openclawdata/.../arch-study-30d/day-27..30.md`）。
* **Creation**: [LLM Distributed Training Collectives](/concepts/llm-distributed-training-collectives.md), [Architecture Paper Reading Methodology](/concepts/architecture-paper-reading-methodology.md), [Post-Moore Architecture Frontiers](/concepts/post-moore-architecture-frontiers.md), [Arch-Study 30d Knowledge Map](/summaries/arch-study-30d-knowledge-map.md)。
* **Update**: [MPI Reduce/AllReduce Algorithms](/concepts/mpi-reduce-allreduce-algorithms.md), [WSE Reduce Algorithms](/concepts/wse-reduce-algorithms.md)（补 FRED/FREDR 笔记命名对照）, [Parallelism Transition Point](/concepts/parallelism-transition-point.md), [WSE Quantitative Architecture Analysis](/concepts/wse-quantitative-architecture-analysis.md), [Cerebras WSE](/entities/cerebras-wse.md), [Architecture Benchmark Methodology](/concepts/architecture-benchmark-methodology.md), [DNN Accelerator Systolic Dataflow](/concepts/dnn-accelerator-systolic-dataflow.md), [Quantitative Architecture Fundamentals](/concepts/quantitative-architecture-fundamentals.md), [Interconnection Network Design Space](/concepts/interconnection-network-design-space.md) — Day 27–30 交叉引用。

## 2026-07-22
* **Ingest**: 4 篇 layout/NoC paper PDF → `raw/papers/MAERI_*`, `SIGMA_*`, `SmartMem_*`, `Venus_*`。
* **Creation**: [MAERI](/papers/maeri-flexible-dataflow-reconfigurable-interconnects.md), [SIGMA](/papers/sigma-sparse-gemm-flexible-interconnects.md), [SmartMem](/papers/smartmem-layout-transformation-elimination.md), [Venus](/papers/venus-versatile-reconfigurable-accelerator.md), [Layout-Aware NoC and Flexible Dataflow Accelerators](/concepts/layout-aware-noc-flexible-dataflow.md)。
* **Update**: [WaferLLM Compiler Research Gaps](/analyses/waferllm-compiler-research-gaps.md) — 新增 Gap 7 (layout-aware mesh GEMV) + 阶段 B 加 3 个新 pass。
* **Update**: [Cerebras WSE](/entities/cerebras-wse.md), [FEATHER Accelerator](/concepts/feather-accelerator.md) — 反向链接到新概念页。
* **Validation**: `validate_bundle.py` 通过；11 个 index 自动重生成。

## 2026-07-09
* **Ingest**: Dally & Towles 互连网络 Day 13–14 → `raw/articles/interconn-study-21d-day-13.md`、`day-14.md`（源：`openclawdata/.../interconn-study-21d/day-13..14.md`）。
* **Creation**: [Deadlock-Free Routing CDG and Dally Theorem](/concepts/deadlock-free-routing-cdg-dally.md), [Duato Escape VC Deadlock-Free Routing](/concepts/duato-escape-vc-deadlock-free-routing.md).
* **Update**: [Adaptive Routing for NoC](/concepts/adaptive-routing-noc.md), [Deterministic Routing and DOR](/concepts/deterministic-routing-dor.md), [Interconnection Network Design Space](/concepts/interconnection-network-design-space.md), [Mesh and Torus Topology](/concepts/mesh-torus-topology.md), [NoC Router 微架构](/concepts/noc-router-microarchitecture.md), [Switching Principles](/concepts/switching-principles.md), [Cerebras WSE](/entities/cerebras-wse.md) — CDG/Dally、逃逸 VC、协议层死锁、Mesh vs Torus 交叉引用。
* **Ingest**: 体系结构 30 天学习笔记 Day 25–26 → `raw/articles/arch-study-30d-day-25.md`、`day-26.md`（源：`openclawdata/.../arch-study-30d/day-25..26.md`）。
* **Creation**: [DNN Accelerator Systolic Dataflow](/concepts/dnn-accelerator-systolic-dataflow.md), [WSE Quantitative Architecture Analysis](/concepts/wse-quantitative-architecture-analysis.md).
* **Update**: [GPU SIMT Architecture](/concepts/gpu-simt-architecture.md), [DSA Processor Design Tradeoffs](/concepts/dsa-processor-design-tradeoffs.md), [Eyeriss Accelerator](/concepts/eyeriss-accelerator.md), [Plasticine Accelerator](/concepts/plasticine-accelerator.md), [Cerebras WSE](/entities/cerebras-wse.md), [GEMM vs GEMV in LLM Inference](/concepts/gemm-vs-gemv.md), [WaferLLM System](/concepts/waferllm-system.md) — 脉动/WS·OS·RS、Amdahl/Roofline/Mesh 量化、SLA vs TPU 交叉引用。

## 2026-07-07
* **Creation**: [GEMM vs GEMV in LLM Inference](/concepts/gemm-vs-gemv.md) — 算子基础概念页：算术强度公式、Roofline、H100 decode <1% 峰值 FLOPS、prefill/decode 对应、编译器优化空间。
* **Update**: [Prefill-Decode Resource Divergence](/concepts/prefill-decode-divergence.md), [WaferLLM System](/concepts/waferllm-system.md), [FlashDecoding++](/concepts/flashdecoding-plus-plus.md), [WaferLLM Compiler Research Gaps](/analyses/waferllm-compiler-research-gaps.md) — 反向链接到新 GEMM vs GEMV 页。

* **Ingest**: 4 篇 paper PDF → `raw/papers/LoopLynx_*`, `SambaNova_SN40L_*`, `LLM_Inference_Acceleration_*`, `AI_Accelerators_LLM_*`（arXiv: 2504.09561, 2405.07518, 2410.04466, 2506.00008）。
* **Creation**: [LoopLynx](/papers/looplynx-scalable-dataflow-llm-inference.md), [SambaNova SN40L](/papers/sambanova-sn40l-dataflow-coe.md), [LLM Inference Hardware Survey](/papers/llm-inference-acceleration-comprehensive-hardware-survey.md), [AI Accelerators Cross-Architecture](/papers/ai-accelerators-llm-inference.md), [PagedAttention / vLLM](/concepts/pagedattention-vllm.md), [WaferLLM Compiler Research Gaps](/analyses/waferllm-compiler-research-gaps.md)。
* **Update**: [WaferLLM System](/concepts/waferllm-system.md) — 补 §7.5/§8 作者承认的 3 个未解瓶颈，[Cerebras WSE](/entities/cerebras-wse.md) — 新增 compiler research gaps 链接。
* **Validation**: `validate_bundle.py` 通过（4 个新 raw + 1 个新 analyses + 4 个新 paper 摘要 + 1 个新 concept）；11 个 index 自动重生成。

* **Ingest**: WaferLLM PDF → `raw/papers/WaferLLM_LLM_Inference_at_Wafer_Scale_2025.pdf`（Zotero: arXiv:2502.04563v3）。
* **Creation**: [WaferLLM System](/concepts/waferllm-system.md), [papers/waferllm-wafer-scale-llm-inference.md](/papers/waferllm-wafer-scale-llm-inference.md), `raw/papers/waferllm-wafer-scale-llm-inference.md`.
* **Update**: [Cerebras WSE](/entities/cerebras-wse.md), [Prefill-Decode Resource Divergence](/concepts/prefill-decode-divergence.md), [SpaDA Programming Language](/concepts/spada-programming-language.md), [DSA Processor Design Tradeoffs](/concepts/dsa-processor-design-tradeoffs.md) — PLMR/MeshGEMM/V、KV shift、WSE LLM serving 交叉引用。
* **Ingest**: 体系结构 30 天学习笔记 Day 24 → `raw/articles/arch-study-30d-day-24.md`（源：`openclawdata/.../arch-study-30d/day-24.md`）。
* **Creation**: [GPU SIMT Architecture](/concepts/gpu-simt-architecture.md).
* **Update**: [Multicore SMT and NUCA](/concepts/multicore-smt-nuca.md), [Instruction-Level Parallelism](/concepts/instruction-level-parallelism.md), [Branch Prediction](/concepts/branch-prediction.md), [DRAM and Memory System](/concepts/dram-memory-system.md), [DSA Processor Design Tradeoffs](/concepts/dsa-processor-design-tradeoffs.md) — SIMT/Warp/Tensor Core、Roofline、WSE 对照交叉引用。
* **Ingest**: Dally & Towles 互连网络 Day 12 → `raw/articles/interconn-study-21d-day-12.md`（源：`openclawdata/.../interconn-study-21d/day-12.md`）。
* **Creation**: [Adaptive Routing for NoC](/concepts/adaptive-routing-noc.md).
* **Update**: [Deterministic Routing and DOR](/concepts/deterministic-routing-dor.md), [Interconnection Network Design Space](/concepts/interconnection-network-design-space.md), [NoC Router 微架构](/concepts/noc-router-microarchitecture.md), [Cerebras WSE](/entities/cerebras-wse.md) — 最小/VRR/VC、Duato 预告、DOR 选型交叉引用。

## 2026-07-06
* **Ingest**: Dally & Towles 互连网络 21 天学习笔记 Day 9–11 → `raw/articles/interconn-study-21d-day-09.md`、`day-10.md`、`day-11.md`（源：`openclawdata/.../interconn-study-21d/day-09..11.md`）。
* **Creation**: [Topology Optimization Variants](/concepts/topology-optimization-variants.md), [Deterministic Routing and DOR](/concepts/deterministic-routing-dor.md).
* **Update**: [Interconnection Topology Metrics](/concepts/interconnection-topology-metrics.md) — 六拓扑统一比较、选型决策树（Day 10）；[Mesh and Torus Topology](/concepts/mesh-torus-topology.md), [Interconnection Network Design Space](/concepts/interconnection-network-design-space.md), [Butterfly and MIN Topology](/concepts/butterfly-min-topology.md), [Flattened Butterfly Topology](/concepts/flattened-butterfly-topology.md), [Collective-Capable NoC](/concepts/collective-capable-noc.md), [NoC Router 微架构](/concepts/noc-router-microarchitecture.md), [Cerebras WSE](/entities/cerebras-wse.md) — Folding/CMesh/Express、Dally 1990、XY/e-cube 路由交叉引用。
* **Ingest**: 体系结构 30 天学习笔记 Day 21–23 → `raw/articles/arch-study-30d-day-21.md`、`day-22.md`、`day-23.md`（源：`openclawdata/.../arch-study-30d/day-21..23.md`）。
* **Creation**: [NoC Fundamentals (H&P Appendix F)](/concepts/noc-fundamentals-hp-appendix-f.md), [End-to-End Memory Data Path](/concepts/end-to-end-memory-data-path.md), [Multicore SMT and NUCA](/concepts/multicore-smt-nuca.md).
* **Update**: [Interconnection Network Cost Model](/concepts/interconnection-network-cost-model.md), [DRAM and Memory System](/concepts/dram-memory-system.md), [Memory Hierarchy and Cache](/concepts/memory-hierarchy-cache.md), [Cache Coherence](/concepts/cache-coherence.md), [Memory Consistency Model](/concepts/memory-consistency-model.md), [SSD and NVMe Storage System](/concepts/ssd-nvme-storage-system.md), [Quantitative Architecture Fundamentals](/concepts/quantitative-architecture-fundamentals.md), [NoC Router 微架构](/concepts/noc-router-microarchitecture.md), [Cerebras WSE](/entities/cerebras-wse.md) — 存储篇综合、NoC 五问、SMT/NUCA/Amdahl 交叉引用。
* **Ingest**: TileLoom PDF → `raw/papers/TileLoom_Automatic_Dataflow_Planning_2026.pdf`（Zotero: arXiv:2512.22168v2）。
* **Creation**: [TileLoom Compiler](/concepts/tileloom-compiler.md), [papers/tileloom-automatic-dataflow-planning.md](/papers/tileloom-automatic-dataflow-planning.md), `raw/papers/tileloom-automatic-dataflow-planning.md`.
* **Update**: [SpaDA Programming Language](/concepts/spada-programming-language.md), [Plasticine Accelerator](/concepts/plasticine-accelerator.md), [Collective-Capable NoC](/concepts/collective-capable-noc.md), [DSA Processor Design Tradeoffs](/concepts/dsa-processor-design-tradeoffs.md) — Triton/Helion dataflow planning vs WSE SpaDA 交叉引用。

## 2026-07-03
* **Ingest**: Constable 精读笔记 → `raw/reports/constable-deepdive.md`（源：`openclawdata/.../superscalar-cpu/constable-deepdive.md`）。
* **Creation**: [Constable Load Elimination](/concepts/constable-load-elimination.md), [papers/constable-load-elimination.md](/papers/constable-load-elimination.md).
* **Update**: [Superscalar CPU Research (2023-2026)](/concepts/superscalar-cpu-research-2023-2026.md), [Out-of-Order Execution](/concepts/out-of-order-execution.md), [Instruction-Level Parallelism](/concepts/instruction-level-parallelism.md), [Prefill-Decode Resource Divergence](/concepts/prefill-decode-divergence.md) — SLD/RMT/AMT、ISCA'24 Best Paper 交叉引用。
* **Ingest**: OpenClaw 超标量 CPU 研究综述 → `raw/reports/superscalar-cpu-final-report.md`、`raw/reports/superscalar-cpu-report.md`（源：`openclawdata/.../superscalar-cpu/FINAL-report.md`）。
* **Creation**: [Superscalar CPU Research (2023-2026)](/concepts/superscalar-cpu-research-2023-2026.md), [summaries/superscalar-cpu-research-2023-2026.md](/summaries/superscalar-cpu-research-2023-2026.md).
* **Update**: [Branch Prediction](/concepts/branch-prediction.md), [Out-of-Order Execution](/concepts/out-of-order-execution.md), [Instruction-Level Parallelism](/concepts/instruction-level-parallelism.md), [DSA Processor Design Tradeoffs](/concepts/dsa-processor-design-tradeoffs.md), [Cerebras WSE](/entities/cerebras-wse.md), [Prefill-Decode Resource Divergence](/concepts/prefill-decode-divergence.md), [Memory Consistency Model](/concepts/memory-consistency-model.md) — Constable/Bullseye/Prophet/CVA6S+ 与 WSE/LLM 交叉引用。
* **Ingest**: Dally & Towles 互连网络 21 天学习笔记 Day 8 → `raw/articles/interconn-study-21d-day-08.md`（源：`openclawdata/.../interconn-study-21d/day-08.md`）。
* **Creation**: [Butterfly and MIN Topology](/concepts/butterfly-min-topology.md).
* **Update**: [Clos and Fat-Tree Topology](/concepts/clos-fat-tree-topology.md), [Switching Networks](/concepts/switching-networks.md), [Flattened Butterfly Topology](/concepts/flattened-butterfly-topology.md), [Mesh and Torus Topology](/concepts/mesh-torus-topology.md) — Butterfly/Omega/Banyan/Batcher-Banyan 与 Clos/Mesh 交叉引用。
* **Ingest**: 体系结构 30 天学习笔记 Day 20 → `raw/articles/arch-study-30d-day-20.md`（源：`openclawdata/.../arch-study-30d/day-20.md`）。
* **Creation**: [SSD and NVMe Storage System](/concepts/ssd-nvme-storage-system.md).
* **Update**: [DRAM and Memory System](/concepts/dram-memory-system.md), [Memory Hierarchy and Cache](/concepts/memory-hierarchy-cache.md), [Cerebras WSE](/entities/cerebras-wse.md), [CMX & STX](/concepts/cmx-stx.md), [Prefill-Decode Resource Divergence](/concepts/prefill-decode-divergence.md), [Inference Capacity Trap](/concepts/inference-capacity-trap.md) — FTL/RAID/NVMe/io_uring、memoryX、KV tier 交叉引用。
* **Ingest**: 郑启航 知乎「分布式存储架构下的矩阵乘与编译器」→ `raw/articles/分布式存储架构下的矩阵乘与编译器.md`（已有 clippings；补 OKF frontmatter）。
* **Creation**: [Distributed GEMM Algorithms](/concepts/distributed-gemm-algorithms.md), [summaries/distributed-gemm-and-compiler.md](/summaries/distributed-gemm-and-compiler.md).
* **Update**: [Mesh and Torus Topology](/concepts/mesh-torus-topology.md), [Linear and Ring Topology](/concepts/linear-ring-topology.md), [MPI Reduce/AllReduce Algorithms](/concepts/mpi-reduce-allreduce-algorithms.md), [Parallelism Transition Point](/concepts/parallelism-transition-point.md), [Graphcore IPU](/entities/graphcore-ipu.md), [SpaDA Programming Language](/concepts/spada-programming-language.md) — Cannon/SUMMA/2.5D/3D GEMM 与 T10 rTensor 交叉引用。

## 2026-06-24
* **Ingest**: Rabenseifner 2004 MPI collective reduction ICCS PDF → `raw/papers/Rabenseifner_Collective_Reduction_Operations_2004.pdf`（Zotero: ICCS 2004, LNCS 3036）。
* **Creation**: [MPI Reduce/AllReduce Algorithms](/concepts/mpi-reduce-allreduce-algorithms.md), [papers/rabenseifner-collective-reduction-operations.md](/papers/rabenseifner-collective-reduction-operations.md), `raw/papers/rabenseifner-collective-reduction-operations.md`.
* **Update**: [WSE Reduce Algorithms](/concepts/wse-reduce-algorithms.md), [Linear and Ring Topology](/concepts/linear-ring-topology.md), [Interconnection Network Cost Model](/concepts/interconnection-network-cost-model.md), [Parallelism Transition Point](/concepts/parallelism-transition-point.md), [Near-Optimal Wafer-Scale Reduce](/papers/near-optimal-wafer-scale-reduce.md) — MPI Ring/RHD 与 WSE collective 谱系交叉引用。
* **Ingest**: Aimuyo et al. 2025 FlashMoE NeurIPS PDF → `raw/papers/FlashMoE_Fast_Distributed_MoE_Single_Kernel_2025.pdf`（Zotero: arXiv:2506.04667）。
* **Creation**: [FlashMoE Kernel](/concepts/flashmoe-kernel.md), [papers/flashmoe-fast-distributed-moe-single-kernel.md](/papers/flashmoe-fast-distributed-moe-single-kernel.md), `raw/papers/flashmoe-fast-distributed-moe-single-kernel.md`.
* **Update**: [MegaMoE Kernel](/concepts/megamoe-kernel.md), [M2N Communication](/concepts/m2n-communication.md), [Disaggregated Inference](/concepts/disaggregated-inference.md), [Parallelism Transition Point](/concepts/parallelism-transition-point.md), [MegaScale-Infer](/papers/megascale-infer-2504.02263.md) — MoE EP kernel 栈交叉引用。
* **Ingest**: Shah et al. 2024 FlashAttention-3 PDF → `raw/papers/FlashAttention3_Asynchrony_Low_Precision_2024.pdf`（Zotero: arXiv:2407.08608）。
* **Creation**: [FlashAttention-3](/concepts/flashattention-3.md), [papers/flashattention-3-asynchrony-low-precision.md](/papers/flashattention-3-asynchrony-low-precision.md), `raw/papers/flashattention-3-asynchrony-low-precision.md`.
* **Update**: [FlashAttention](/concepts/flashattention.md), [FlashAttention-2](/concepts/flashattention-2.md), [FlashDecoding++](/concepts/flashdecoding-plus-plus.md), [Prefill-Decode Resource Divergence](/concepts/prefill-decode-divergence.md), [papers/flashattention-2-faster-attention.md](/papers/flashattention-2-faster-attention.md), [papers/flashdecoding-plus-plus-llm-gpu-inference.md](/papers/flashdecoding-plus-plus-llm-gpu-inference.md) — FA→FA2→FA3 谱系补全。
* **Ingest**: Dao et al. 2022 FlashAttention NeurIPS PDF → `raw/papers/FlashAttention_Fast_IO_Aware_Attention_2022.pdf`（Zotero: arXiv:2205.14135, NeurIPS 2022）。
* **Creation**: [FlashAttention](/concepts/flashattention.md), [papers/flashattention-io-aware-exact-attention.md](/papers/flashattention-io-aware-exact-attention.md), `raw/papers/flashattention-io-aware-exact-attention.md`.
* **Update**: [FlashAttention-2](/concepts/flashattention-2.md), [FlashDecoding++](/concepts/flashdecoding-plus-plus.md), [Prefill-Decode Resource Divergence](/concepts/prefill-decode-divergence.md), [papers/flashattention-2-faster-attention.md](/papers/flashattention-2-faster-attention.md), [papers/flashdecoding-plus-plus-llm-gpu-inference.md](/papers/flashdecoding-plus-plus-llm-gpu-inference.md) — FA→FA2→FlashDecoding 谱系交叉引用。
* **Ingest**: Dao 2023 FlashAttention-2 PDF → `raw/papers/FlashAttention2_Faster_Attention_2023.pdf`（Zotero: arXiv:2307.08691）。
* **Creation**: [FlashAttention-2](/concepts/flashattention-2.md), [papers/flashattention-2-faster-attention.md](/papers/flashattention-2-faster-attention.md), `raw/papers/flashattention-2-faster-attention.md`.
* **Update**: [FlashDecoding++](/concepts/flashdecoding-plus-plus.md), [Prefill-Decode Resource Divergence](/concepts/prefill-decode-divergence.md), [papers/dspark-speculative-decoding.md](/papers/dspark-speculative-decoding.md) — prefill attention vs decode kernel 栈交叉引用。
* **Ingest**: Hong et al. 2024 FlashDecoding++ PDF → `raw/papers/FlashDecoding_PlusPlus_LLM_Inference_GPUs_2024.pdf`（Zotero: arXiv:2311.01282）。
* **Creation**: [FlashDecoding++](/concepts/flashdecoding-plus-plus.md), [papers/flashdecoding-plus-plus-llm-gpu-inference.md](/papers/flashdecoding-plus-plus-llm-gpu-inference.md), `raw/papers/flashdecoding-plus-plus-llm-gpu-inference.md`.
* **Update**: [Prefill-Decode Resource Divergence](/concepts/prefill-decode-divergence.md), [DSpark Speculative Decoding](/concepts/dspark-speculative-decoding.md), [Heterogeneous Inference](/concepts/heterogeneous-inference.md), [papers/dspark-speculative-decoding.md](/papers/dspark-speculative-decoding.md) — decode kernel vs speculative/异构推理交叉引用。
* **Ingest**: Prabhakar et al. 2017 Plasticine ISCA PDF → `raw/papers/Plasticine_Reconfigurable_Parallel_Patterns_2017.pdf`（Zotero: ISCA 2017, DOI 10.1145/3079856.3080256）。
* **Creation**: [Plasticine Accelerator](/concepts/plasticine-accelerator.md), [papers/plasticine-reconfigurable-parallel-patterns.md](/papers/plasticine-reconfigurable-parallel-patterns.md), `raw/papers/plasticine-reconfigurable-parallel-patterns.md`.
* **Update**: [Basic Data-Flow Processor](/concepts/basic-data-flow-processor.md), [SpaDA Programming Language](/concepts/spada-programming-language.md), [DSA Processor Design Tradeoffs](/concepts/dsa-processor-design-tradeoffs.md), [FEATHER Accelerator](/concepts/feather-accelerator.md), [Eyeriss Accelerator](/concepts/eyeriss-accelerator.md) — parallel patterns CGRA、dataflow 谱系交叉引用。
* **Ingest**: Chen et al. 2017 Eyeriss JSSC PDF → `raw/papers/Eyeriss_Energy_Efficient_CNN_Accelerator_2017.pdf`（Zotero: JSSC 2017, DOI 10.1109/JSSC.2016.2616357）。
* **Creation**: [Eyeriss Accelerator](/concepts/eyeriss-accelerator.md), [papers/eyeriss-energy-efficient-cnn-accelerator.md](/papers/eyeriss-energy-efficient-cnn-accelerator.md), `raw/papers/eyeriss-energy-efficient-cnn-accelerator.md`.
* **Update**: [FEATHER Accelerator](/concepts/feather-accelerator.md), [papers/feather-reconfigurable-accelerator.md](/papers/feather-reconfigurable-accelerator.md), [DSA Processor Design Tradeoffs](/concepts/dsa-processor-design-tradeoffs.md), [Collective-Capable NoC](/concepts/collective-capable-noc.md), [NoC Router 微架构](/concepts/noc-router-microarchitecture.md) — RS dataflow、GIN 组播 NoC、FEATHER 固定基线交叉引用。
* **Ingest**: Dennis & Misunas 1975 basic data-flow processor PDF → `raw/papers/Dennis_Misunas_Basic_Data_Flow_Processor_1975.pdf`（Zotero: ISCA 1975, ACM 641675.642111）。
* **Creation**: [Basic Data-Flow Processor](/concepts/basic-data-flow-processor.md), [papers/dennis-misunas-basic-data-flow-processor.md](/papers/dennis-misunas-basic-data-flow-processor.md), `raw/papers/dennis-misunas-basic-data-flow-processor.md`.
* **Update**: [Deterministic Execution](/concepts/deterministic-execution.md), [DSA Processor Design Tradeoffs](/concepts/dsa-processor-design-tradeoffs.md), [CPU Pipeline Fundamentals](/concepts/cpu-pipeline-fundamentals.md), [SpaDA Programming Language](/concepts/spada-programming-language.md), [Cerebras WSE](/entities/cerebras-wse.md) — 数据流架构历史交叉引用。
* **Update**: [Collective-Capable NoC](/concepts/collective-capable-noc.md), [papers/collective-capable-noc-ml-accelerators.md](/papers/collective-capable-noc-ml-accelerators.md) — 扩充 DCA 范式。
* **Ingest**: Colagrande et al. 2026 collective-capable NoC PDF → `raw/papers/Collective_Capable_NoC_ML_Accelerators_2026.pdf`（Zotero: MLSys 2026, arXiv:2603.26438）。
* **Creation**: [Collective-Capable NoC](/concepts/collective-capable-noc.md), [papers/collective-capable-noc-ml-accelerators.md](/papers/collective-capable-noc-ml-accelerators.md), `raw/papers/collective-capable-noc-ml-accelerators.md`.
* **Update**: [NoC Router 微架构](/concepts/noc-router-microarchitecture.md), [Mesh and Torus Topology](/concepts/mesh-torus-topology.md), [WSE Reduce Algorithms](/concepts/wse-reduce-algorithms.md), [Memory Consistency Model](/concepts/memory-consistency-model.md), [Cerebras WSE](/entities/cerebras-wse.md) — FlooNoC multicast/reduction/DCA/barrier 交叉引用。
* **Ingest**: 体系结构 30 天学习笔记 Day 19 → `raw/articles/arch-study-30d-day-19.md`.
* **Creation**: [Memory Consistency Model](/concepts/memory-consistency-model.md).
* **Update**: [Cache Coherence](/concepts/cache-coherence.md), [Memory Fence and Barrier](/concepts/memory-fence-barrier.md), [Out-of-Order Execution](/concepts/out-of-order-execution.md), [Deterministic Execution](/concepts/deterministic-execution.md), [DSA Processor Design Tradeoffs](/concepts/dsa-processor-design-tradeoffs.md), [Cerebras WSE](/entities/cerebras-wse.md), [WSE Reduce Algorithms](/concepts/wse-reduce-algorithms.md) — SC/TSO/ARM、fence、CAS/MCS 锁、WSE barrier 交叉引用。
* **Ingest**: Dally & Towles 互连网络 21 天学习笔记 Day 7 → `raw/articles/interconn-study-21d-day-07.md`.
* **Creation**: [Clos and Fat-Tree Topology](/concepts/clos-fat-tree-topology.md).
* **Update**: [Mesh and Torus Topology](/concepts/mesh-torus-topology.md), [Linear and Ring Topology](/concepts/linear-ring-topology.md), [Interconnection Topology Metrics](/concepts/interconnection-topology-metrics.md), [Interconnection Network Design Space](/concepts/interconnection-network-design-space.md), [Interconnection Network Cost Model](/concepts/interconnection-network-cost-model.md), [Switching Networks](/concepts/switching-networks.md), [Multi-plane Clos Topology for AI Training](/concepts/multi-plane-clos-topology.md) — Clos 定理、Fat-Tree、间接网络交叉引用。
* **Ingest**: FEATHER 论文 PDF → `raw/papers/FEATHER_Reconfigurable_Accelerator_Dataflow_Switching_2024.pdf`（Zotero: Tong et al. 2024, arXiv:2405.13170）。
* **Creation**: [FEATHER Accelerator](/concepts/feather-accelerator.md), [papers/feather-reconfigurable-accelerator.md](/papers/feather-reconfigurable-accelerator.md), `raw/papers/feather-reconfigurable-accelerator.md`.
* **Update**: [3D-Stacked AI Chip](/concepts/3d-stacked-ai-chip.md), [DSA Processor Design Tradeoffs](/concepts/dsa-processor-design-tradeoffs.md), [SpaDA Programming Language](/concepts/spada-programming-language.md) — dataflow/layout 可重构交叉引用。
* **Ingest**: SpaDA 论文 PDF → `raw/papers/SpaDA_Spatial_Dataflow_Architecture_Programming_Language_2026.pdf`（Zotero: Gianinazzi et al. 2026, arXiv:2511.09447）。
* **Creation**: [SpaDA Programming Language](/concepts/spada-programming-language.md), [papers/spada-spatial-dataflow-architecture.md](/papers/spada-spatial-dataflow-architecture.md), `raw/papers/spada-spatial-dataflow-architecture.md`.
* **Update**: [Cerebras WSE](/entities/cerebras-wse.md), [Deterministic Execution](/concepts/deterministic-execution.md), [Cerebras Color Mechanism](/concepts/cerebras-color-mechanism.md), [WSE Reduce Algorithms](/concepts/wse-reduce-algorithms.md), [Cache Coherence](/concepts/cache-coherence.md) — SpaDA/CSL 编程模型交叉引用。
* **Ingest**: Dally & Towles 互连网络 21 天学习笔记 Day 6 → `raw/articles/interconn-study-21d-day-06.md`.
* **Creation**: [Mesh and Torus Topology](/concepts/mesh-torus-topology.md).
* **Update**: [Interconnection Topology Metrics](/concepts/interconnection-topology-metrics.md), [Linear and Ring Topology](/concepts/linear-ring-topology.md), [Interconnection Network Design Space](/concepts/interconnection-network-design-space.md), [Interconnection Network Cost Model](/concepts/interconnection-network-cost-model.md) — 2-D Mesh/Torus、k-ary n-cube、Dally d_opt 交叉引用。
* **Ingest**: 体系结构 30 天学习笔记 Day 18 → `raw/articles/arch-study-30d-day-18.md`.
* **Creation**: [Cache Coherence](/concepts/cache-coherence.md).
* **Update**: [Memory Hierarchy and Cache](/concepts/memory-hierarchy-cache.md), [DSA Processor Design Tradeoffs](/concepts/dsa-processor-design-tradeoffs.md), [Memory Fence and Barrier](/concepts/memory-fence-barrier.md), [Virtual Memory and TLB](/concepts/virtual-memory-tlb.md), [Cerebras WSE](/entities/cerebras-wse.md) — MESI/Snooping/Directory/False Sharing 交叉引用。
* **Ingest**: 体系结构 30 天学习笔记 Day 17 → `raw/articles/arch-study-30d-day-17.md`.
* **Creation**: [DRAM and Memory System](/concepts/dram-memory-system.md).
* **Update**: [Memory Hierarchy and Cache](/concepts/memory-hierarchy-cache.md), [Cerebras WSE](/entities/cerebras-wse.md) — DRAM/HBM/内存墙交叉引用。
* **Ingest**: Dally & Towles 互连网络 21 天学习笔记 Day 5 → `raw/articles/interconn-study-21d-day-05.md`.
* **Creation**: [Linear and Ring Topology](/concepts/linear-ring-topology.md).
* **Update**: [Interconnection Topology Metrics](/concepts/interconnection-topology-metrics.md), [Interconnection Network Design Space](/concepts/interconnection-network-design-space.md) — 1-D 基线、TileLink Ring 交叉引用。
* **Ingest**: DSpark 论文 PDF → `raw/papers/DSpark_Confidence-Scheduled_Speculative_Decoding_2026.pdf`（Zotero: Cheng et al. 2026）。
* **Creation**: [DSpark Speculative Decoding](/concepts/dspark-speculative-decoding.md), [papers/dspark-speculative-decoding.md](/papers/dspark-speculative-decoding.md), `raw/papers/dspark-speculative-decoding.md`.
* **Update**: [DeepSeek-V4](/entities/deepseek-v4.md), [Prefill-Decode Resource Divergence](/concepts/prefill-decode-divergence.md), [Heterogeneous Inference](/concepts/heterogeneous-inference.md) — speculative decode 交叉引用。
* **Ingest**: Memory Fence 深度研究报告 → `raw/articles/memory-fence-hardware-2026-06-28.md`（源：`openclawdata/.../notes/reports/`）。
* **Creation**: [Memory Fence and Barrier](/concepts/memory-fence-barrier.md).
* **Update**: [Out-of-Order Execution](/concepts/out-of-order-execution.md), [Deterministic Execution](/concepts/deterministic-execution.md), [Virtual Memory and TLB](/concepts/virtual-memory-tlb.md), [DSA Processor Design Tradeoffs](/concepts/dsa-processor-design-tradeoffs.md), [ISA Design Principles](/concepts/isa-design-principles.md), [Cerebras WSE](/entities/cerebras-wse.md) — fence/coherence 交叉引用。
* **Ingest**: Dally & Towles 互连网络 21 天学习笔记 Day 3–4 → `raw/articles/interconn-study-21d-day-03.md`, `interconn-study-21d-day-04.md`.
* **Creation**: [Interconnection Topology Metrics](/concepts/interconnection-topology-metrics.md), [Interconnection Network Cost Model](/concepts/interconnection-network-cost-model.md).
* **Update**: [Interconnection Network Design Space](/concepts/interconnection-network-design-space.md), [Cerebras WSE](/entities/cerebras-wse.md) — 拓扑度量、延迟/B_b 模型、Mesh vs Torus 权衡。
* **Ingest**: 体系结构 30 天学习笔记 Day 15–16 → `raw/articles/arch-study-30d-day-15.md`, `arch-study-30d-day-16.md`.
* **Creation**: [Virtual Memory and TLB](/concepts/virtual-memory-tlb.md), [DSA Processor Design Tradeoffs](/concepts/dsa-processor-design-tradeoffs.md).
* **Update**: [Memory Hierarchy and Cache](/concepts/memory-hierarchy-cache.md), [Cerebras WSE](/entities/cerebras-wse.md), [Deterministic Execution](/concepts/deterministic-execution.md) — TLB/核心篇总结交叉引用。
* **Ingest**: Hennessy & Patterson 30 天体系结构学习笔记 Day 1–14 → `raw/articles/arch-study-30d-day-*.md`（14 文件）。
* **Creation**: [Quantitative Architecture Fundamentals](/concepts/quantitative-architecture-fundamentals.md), [ISA Design Principles](/concepts/isa-design-principles.md), [Numeric Formats for AI Hardware](/concepts/numeric-formats-ai-hardware.md), [Architecture Benchmark Methodology](/concepts/architecture-benchmark-methodology.md), [CPU Pipeline Fundamentals](/concepts/cpu-pipeline-fundamentals.md), [Instruction-Level Parallelism](/concepts/instruction-level-parallelism.md), [Out-of-Order Execution](/concepts/out-of-order-execution.md), [Branch Prediction](/concepts/branch-prediction.md), [Memory Hierarchy and Cache](/concepts/memory-hierarchy-cache.md).
* **Update**: [Cerebras WSE](/entities/cerebras-wse.md), [Deterministic Execution](/concepts/deterministic-execution.md), [FP4 Quantization-Aware Training](/concepts/fp4-qat.md) — 与 CPU 体系结构概念交叉引用。
* **Schema**: 标签 taxonomy 新增 `isa`, `pipeline`, `cache`, `power`。
* **Ingest**: Dally & Towles 互连网络 21 天学习笔记 Day 1–2 → `raw/articles/interconn-study-21d-day-01.md`, `interconn-study-21d-day-02.md`.
* **Creation**: [Interconnection Network Design Space](/concepts/interconnection-network-design-space.md), [Interconnection Network Protocol Stack](/concepts/interconnection-network-protocol-stack.md).
* **Update**: [Switching Principles](/concepts/switching-principles.md) — 报文/虫孔交换、历史里程碑；[Cerebras WSE](/entities/cerebras-wse.md) — Mesh 度量与虫孔选型。
* **Schema**: 标签 taxonomy 新增 `interconnect`。
* **Cleanup**: 删除重复的 `references/raw/`（OKF 转换副本）；唯一原始资料目录为 `raw/`。`megascale-infer-2504.02263.pdf`、`cassini-network-aware-scheduling-2308.00852.pdf` 本就位于 `raw/papers/`（与 `references/raw/papers/` 为同内容副本），无需迁移。
* **Docs**: README 与 OKF skill 统一为仅使用 `raw/`。
* **Creation**: [Graphcore IPU](/entities/graphcore-ipu.md), [Core Group (DRAM Access Synchronization)](/concepts/core-group-dram-access.md).
* **Update**: [3D-Stacked AI Chip](/concepts/3d-stacked-ai-chip.md), [Voxel Simulator](/concepts/voxel-simulator.md), [Voxel 3D-Stacked AI Chip LLM Inference](/papers/voxel-3d-stacked-ai-chip-llm-inference.md) — 交叉引用拆分页。
* **Schema**: 标签 taxonomy 新增 `graphcore`。
* **Ingest**: [Voxel 3D-Stacked AI Chip LLM Inference](/papers/voxel-3d-stacked-ai-chip-llm-inference.md) from `raw/papers/Exploring the efficiency of 3D-stacked AI chip architecture for LLM inference with voxel.pdf` (arXiv:2604.26821).
* **Creation**: [3D-Stacked AI Chip](/concepts/3d-stacked-ai-chip.md), [Voxel Simulator](/concepts/voxel-simulator.md).
* **Update**: [Prefill-Decode Resource Divergence](/concepts/prefill-decode-divergence.md) — 3D chip prefill/decode 设计空间差异。
* **Creation**: Converted LLM wiki at `/home/luke/wiki` to OKF v0.1 bundle (54 work pages + raw sources).
* **Source**: Karpathy-style LLM wiki (entities, concepts, papers, summaries, analyses).
* **Update**: Generated interactive `viz.html` (74 concepts, 237 cross-links).
