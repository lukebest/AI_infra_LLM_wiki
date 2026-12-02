# Paper

* [SparseWafer](sparsewafer-dynamic-sparse-prefill-wse.md) - 康涅狄格大学 — WSE-3 模拟器及校准模型；XAttention mask 下相对条带稀疏放置 1.31–1.49×，稀疏相对稠密从 1.13–1.35× 提到 1.47–1.90×；RULER 最多低 1.8 分
* [CASCADE](cascade-cost-aware-chbm-array.md) - SK hynix / 伊利诺伊理工 — 16 颗同构 cHBM（HBM4 8-Hi，器件 384 GB）跑完整 MoE decode；单器件相对 Rubin 吞吐最高 1.71×、能效 3.74×，八器件相对 Rubin / AMMA+Rubin 最高 2.52× / 3.51×；10 万套下每套 SiP 成本相对 AMMA 低 38.4%
* [Glimpse](glimpse-edge-speculative-decoding.md) - KU Leuven MICAS / vivo — HPCA 2027；端侧投机验证用草稿注意力选块；相对 EAGLE-3，2K–64K 平均 TPOT 1.33–1.74×、能效 1.40–1.76×，16 nm 上 ISU 面积 +2.7%
* [Ambar](ambar-agentic-sandbox-memory.md) - UT Austin / Meta — 96 核 Turin 整机实测（LLM 轨迹回放）；相对常规预留并发 5.9×（965 vs 163），SWE-agent / DABStep 有用 CPU 为 4.9× / 6.6×，P50 任务时间 +5.5% / +3.3%

* [Upright DRAM on Logic](upright-dram-on-logic-memory-cubes.md) - 复旦 / Trace Intelligence / 爱丁堡 — MPU 直立 DRAM 立方体立在光刻尺寸逻辑裸片上；已演示凸点间距下达 2.6 TB/s（旁置 HBM 8.9 TB/s），投影间距下达 45.2 TB/s（旁置 HBM 14.9 TB/s，受压降限制）；8B–70B 在 12 ms TPOT 下 decode 吞吐为旁置 HBM 的 2.1–2.4×（主机步进按 H100 拟合）
* [NoP Generator](nop-generator-chiplet-package-codesign.md) - 复旦大学 — Network-on-Package 协同设计；七个商用处理器/加速器基准、100 万颗产量下，成本导向把封装成本几何均值降到人工参考的 73.1%；容量导向在成本上限内把已安装容量几何均值降 16.8%、成本降 2.1%
* [TokenSimV3](tokensimv3-agentic-serving-simulator.md) - 北京大学 — 智能体与解耦 LLM 服务全栈仿真；生产 GB200/GB300 上 188,580 条多节点请求吞吐误差 7.1%–9.9%；B200 分层条件 TTFT p50 误差 0.20%–7.47%；相对 LLMServingSim 2.0 最高 57.3×，相对 ASTRA-sim 平坦 Ring 为 553×
* [Tree Speculative Decoding on ATOM+](tree-speculative-decoding-static-graph-npu.md) - 高丽大学 — Rebellions ATOM+ 板测；去掉块边界回放后线性基线从 59.3 升到 92.3 token/s；120 道 GSM8K 上 32 行树验证器相对最快线性基线在 Qwen3-4B / 8B 吞吐 +12.2% / +13.2%，板级每 token 能量 −10.0% / −11.1%

* [HBF-EventLab](hbf-eventlab-ocp-hbf-simulator.md) - 上海交大 / 华中科大 / 中国地质大学 — OCP HBF v0.7.0 事务级离散事件仿真，时序参数尚未对照硬件校准；与 RTX 5070 上 Qwen3-0.6B F16 真实执行拼接，TTFT 从零等待基线 6.392 ms 到覆盖 28 层 FFN 的 20.166 ms，平均 TPOT 从 4.872 ms 到 18.647 ms
* [MixMoMo](mixmomo-mobile-gpu-npu-moe.md) - 北京大学 / 天津大学 — OnePlus 15（Snapdragon 8 Elite Gen 5）与 OnePlus 13（Snapdragon 8 Elite）板测；三模型五基准平均 decode 相对均匀 Q4_0 为 3.72×、相对最强混合精度基线 1.53×（TPOT，含专家加载与计算）
* [PipeAxes](pipeaxes-pipeline-compute-comm-granularity.md) - 浙江大学 — 实现于 vLLM v0.23.0；97 次回放、5016 请求，A800 / RTX 4090 / RTX 3090 实测；四阶段 MoE 上 SLO 合格率相对校准 Revisit-PP 为 23.3×、相对 Fixed-4096+Express 为 4.44×；混合 64K 下短请求 p95 TTFT 从原生 vLLM 的 129.8 s 到 512 ms
* [RISC-V QBS / AKV](riscv-qbs-akv-block-quant-kv.md) - 中科院自动化所 / 国科大 — TSMC 28 nm HPC+ 周期精确 RTL；QBS 在 projection 的 Compute / Matmul 几何均值 35.68× / 51.34×，AKV 相对 Tiled RVV 的 Decode Attention 几何均值 1.45×；完整设计面积 +12.65%，所评投影负载上单位面积吞吐 46.63×、能效 19.78×

* [L2C2](l2c2-chiplet-sparse-distributed-attention.md) - 北京大学 — ASTRA-sim + NS3 + Ramulator 2.0 + Timeloop，8×8 MCM 与资源对齐的 32 GPU 对照；P=512k、N=512 时 Split-Comm 相对 Ring Attention 部分 prefill 1.45×；交织分配与敏捷缓存均衡合在一起，decode 在 MCM / GPU-basic / GPU-NVL72 上平均 1.53× / 1.32× / 1.36×
* [Gossamer](gossamer-constant-budget-kv-compression.md) - Duke / Intel — MICRO 2026；SCALEsim-v2 周期精确仿真 + 28 nm 综合；8192 token 端到端吞吐相对未压缩最高 16.7×，相对 Oaken / Ecco / R-KV 为 5.5× / 4.9× / 1.8×；定制模块 1.46 mm²、811 mW，约占基线系统面积 0.68%、功耗 0.65%
* [EdgeALM](edgealm-fpga-audio-language-model.md) - 中山大学集成电路学院 — Alveo U50 装在普通台式主机上板测；8 GB HBM 内可跑到 13B 参数 ALM；Mini-Omni 音频到文本 decode 峰值 169.5 token/s，平均板功耗 26 W、带宽利用率 94%
* [ISTS](ists-bit-slice-steiner-llm-accelerator.md) - 中国科学技术大学 — 28 nm RTL 综合 + 基于 ANT 的周期精确仿真（DRAMSim3 DDR4，并与 RTL 对时序交叉验证）；相对 ANT / BBS / LUTA / TA-D / MCBP-BRCR 平均加速 3.09× / 2.41× / 2.18× / 1.27× / 1.41×，能效 1.67× / 1.52× / 1.41× / 1.17× / 1.22×

* [ProtoBridge](protobridge-superpod-interconnect-sim.md) - 清华 / MetaX / 无问芯穹 / 港科大 / 上交 — 集体通信对照 H200 NVLink4 平均延迟误差 17.76%、C500 MetaXLink 10.33%；代理模型把延迟-带宽模型的 MAPE 从 55.7% 降到 11.8%，单次操作评估 20.5 µs；一小时探索 38,232 个超节点设计
* [ANOR](anor-gpu-pnm-sparse-attention.md) - KAIST / SK hynix / Penn State — LLMServingSim（H100 NVL 剖析 GPU kernel、PNM 按 M2NDP 建模）；离线最大 batch 上相对 HiSparse，Qwen3-4B / 30B-A3B 平均吞吐 2.6× / 2.1×，相对 PNM 基线 2.3× / 1.7×
* [IndexerStage](indexerstage-indexerk-memory-tiers.md) - 湖南大学 / 腾讯 — 16+16 张 H800、SGLang 实测 DeepSeek-V3.2；相对主机内存 backing 的 HiSparse，静态 16K–64K 上 batch 增加 12.28–23.08%、decode TPS 为 1.08–1.14×；动态混合长度到达下 decode TPS 为 1.31×
* [Mayfly](mayfly-lifecycle-aware-hbf-rsi.md) - 新加坡国立 / 华中科大 — H200 校准的离散事件仿真、HBF 路径建模；128 会话 / 四个 HBF 位点上，相对 HBF-Park 提前 34% 结束、相对满 HBM 就读 HBF 提前 23%；256 会话 / 八个位点上相对停车提前 55%

* [GPCPlace](gpcplace-sm-partitioned-gpu.md) - 港科大广州 / 清华 — 14 张 NVIDIA GPU 实测；相对 CUDA Green Contexts，各卡 112 个用例的平均加速最高 1.15×，单用例最高 2.38×，中位 STP 为 1.00×
* [MiracleGro / BLOOM](bloom-miraclegro-ooo-core.md) - UC Berkeley — FireSim 跑完整 SPEC CPU2017 intspeed；SkyWater 130nm 上 IPC 几何均值 1.85×、频率 69.85→88.37 MHz，墙钟 2.34×，面积约 +33%；商业 16 nm 上关键路径大约长 14%
* [Cruella](cruella-mxfp4-bf16-dot-product-fpga.md) - HyperAccel / KAIST / NTU / Yonsei — Alveo U55C 板测；相对同板 BF16 权重，decode 1.15×–1.87×；相对等吞吐分离单元少 23% DSP、36% LUT；A40 更快，每 token 能量为板卡的 0.92×–2.01×
* [Synapse](synapse-hbm-hbf-nmc-agentic.md) - KAIST — H100 测 GPU 时间、HBF 按 OCP 参数仿真；相对 Passive HBF，三模型端到端延迟降低 48.92–66.60%，吞吐最高 2.98×，建模每 token 能量最高降低 64.48%；磨损仿真寿命大约长 46%

* [TripleKV](triplekv-predict-prefetch-protect-agent-kv.md) - UIUC / IBM Research / NTUA — 单卡 H100 NVL + vLLM 实测；相对带 DRAM/SSD 层的 vLLM，P95 TTFT 在四套智能体负载上最高降 49%；临界路径 SSD 读取从 45–76% 降到 10% 以下
* [FOREST](forest-hbf-rram-hbm-speculative.md) - 紫光国芯 / 北京大学 — 架构模型（A800 投机轨迹 + 22 nm 综合 + 存储器模型）；相对 A800 GPU 投机解码，GLM-4.5-Air 在 4096 输出 token 时端到端 5.5×，decode 吞吐最高 11.46×、decode 能效最高 16.5×
* [CarrierKV](carrierkv-positional-carrier-kv.md) - Brown / Google Research — 22 nm FDSOI 综合；与 NVFP4 相同缓存体积下，Qwen3-4B 的 32K RULER 从 79.4 升到 91.1，面积 +2.9%，20K token 推理请求能量 +0.12%
* [ScaleWire](scalewire-scale-up-ethernet-simulation.md) - 中科院信工所 / 微电子所 — 相对 ETH-X 四主机实测，全互连吞吐 MAPE 3.0%；DeepSeek-R1 dispatch 上六种网卡设计的片上存储预算相差 4.5×（862–3,858 KiB/XPU）

* [OptiDecode](optidecode-fso-kv-regeneration.md) - 新加坡国立 / Lumai — 架构流水线模型；相对等峰值 HBM 带宽的理想 GPU KV 读取基线，30B–175B 稠密 MHA 在 32K 上下文下 decode 注意力 1.92–1.99×
* [GNoF](gnof-gpu-native-nvme-of.md) - 国防科大 — 200 Gb/s InfiniBand 实测；每客户端最高约 1.77 M 4 KB IOPS，主机 CPU 0.37%、SM throughput 占用约 1%；列扫描相对整图装载 10–22×
* [Rising-Precision VLA Accelerator](rising-precision-vla-accelerator.md) - KU Leuven MICAS — LPDDR5X 时序下的 RTL；GR00T N1.6 的 [2,3,3,4] 为 8.02 ms / 78 mJ，在 Thor 一半带宽下相对 Thor 与 FlashRT NVFP4 为 1.7×，能量为后者的 1/9.1
* [Kameleo](kameleo-bit-serial-activation-precision.md) - KU Leuven MICAS — 四模型七数据集上，1% PPL 预算内把 prefill MXU 周期降到 2.11–2.34×；选择硬件使 16 nm 加速器面积 +3.7%

* [PAISF](paisf-in-order-selection-function.md) - ETH Zurich — BookSim2 评 NoC / ICI / WSI 不规则拓扑上的保序选择函数；相对已有保序方法，饱和吞吐平均 +15.2%、每包能量 −12.1%、负载下延迟 −11.3%
* [XM-Sparse](xm-sparse-scale-up-memory-pool.md) - Netpreme / 港科大 / 新加坡国立 — SGLang 上稀疏注意力卸载到仿真 scale-up 内存池；相对 PCIe 上的 ECHO / HiSparse，decode 吞吐最高 4.98× / 4.52×，相对同平台朴素接入最高 1.34×
* [HETEROVLM](heterovlm-versal-aie-vlm-serving.md) - UC Irvine — Versal VC1902 实测 LFM2.5-VL-3B；单请求 decode 相对 T4 / Orin Nano 为 1.3× / 4.0×，每 token 能量为二者的 61% / 73%、为 3090 Ti 的 51%
* [KIWI](kiwi-reverse-offload-gpu-initiated.md) - AMD — MI300X + RoCE 实测；反向卸载队列 RTT 中位 1.92 µs；EP 通信延迟相对最好已有后端最高 2.3×，vLLM 上 GLM-5.3 的 TPOT 最高降低 29%

* [LASH-PAT](lash-pat-inter-chiplet-routing.md) - ETH Zurich — BookSim2 评十个不规则 ICI 拓扑；相对每组最好基线，吞吐 +21.15%、每包能量 −12.77%，负载下延迟 −1.33%
* [LaFlash](laflash-qlc-hbf-coding-agents.md) - GIST / KAIST / Stanford — QLC-HBF 上用容量保留编程智能体的休眠 KV；相对 SLC-HBF+BE 平均 7.04× 吞吐、10.96× 能量效率（HBFSim）
* [Chimera](chimera-fpga-llm-decode.md) - UC Irvine — Alveo U280 实测十个设计；同板 Llama-3.2-1B W4 相对 FlexLLM 2.08×；相对四篇先前 FPGA 几何均值 1.6×，tok/J 相对 3090/A100 为 3.0×/1.5×（batch 1）
* [Obaleth](obaleth-gpu-initiated-networking.md) - Koç / fal — 把 GPU-initiated 通信编进 kernel IR；256 卡 all-to-all 相对 NVSHMEM/NCCL GIN 为 1.25×/2.3×；vLLM 上 16×B200 服务 Qwen3-235B，请求延迟相对 DeepEP 最高 1.29×（TTFT p95 更高）

* [Exstill](exstill-single-chip-next-token.md) - Exstill — 预硅 5 nm class；Qwen3-1.7B@16K 算术地板 0.89 mJ/token，同构模型上 3.0 mJ（3.4×地板）；协同设计后地板 0.29 mJ、token 0.52 mJ，12 用户各 50 µs；相对实测 B300 同 12 用户 110× 更快、能量 690× 更低（作者估计手调软件栈约收窄一半）
* [Zero-SM NCCL](zero-sm-nccl.md) - ETH Zurich / NVIDIA — GB200 NVL72 与 B200 NVL8 实测；域内 4 GiB AllGather 714–746 GB/s（摘要称相对 legacy 最高 1.36×）；Qwen GEMM 重叠中位减速 32.9%→3.9%；Megatron-LM 上 GPU-bound FSDP 最高 +3.5%，深流水线 one-sided put 最高 +14.9%
* [SURMA](surma-scale-up-rma-engine.md) - 清华大学 / 腾讯 / 港科大 — 双 FPGA 原型 + 两台 8-GPU Hopper；512 B 粒度单 SM 吃满可达带宽，NVLink 需超过 14% SM；共享队列把提交从 1.2 µs 降到 400 ns；512-GPU 估计占 GPU 面积不到 0.5%；轨迹回放上四模型推理 1.05–1.26×
* [LWS / Mutable Inference](lws-learning-while-serving.md) - 弗吉尼亚大学 — 建模数据中心/边缘 NPU（预算对标 TPU v5e / Jetson AGX Orin）；九模型平均相对串行 1.6×、相对最强共执行基线 1.3× 且保持 Prediction-only 吞吐；TTT-E2E 3B@128K 保留 fully fresh 质量收益的 99.3%；16 nm 综合，含 SRAM 后核心面积 +1.5% / +2.7%


* [Optical Broadcast Memory](optical-broadcast-memory-obm.md) - Uppsala — 80,000 加速器建模；split-port 相对 HBM3e，Llama-3.1-405B / Llama-4-Maverick / DeepSeek-V4-Pro 吞吐 0.96× / 0.97× / 1.57×，能量 0.90× / 0.90× / 0.58×，去掉 4.05 / 4.00 / 8.44 PB 权重 HBM
* [SubGPU Pipelining](subgpu-pipelining-intra-gpu-spatial.md) - NVIDIA — 仿真 Pareto 匹配每 GPU 吞吐时 per-user 最高 2.2×、匹配 per-user 时每 GPU 最高 1.9×；硅上单卡 B200 模拟 32 卡 rank，36 层迭代 14.970→13.424 ms（−10.33%），DRAM 71.8%→83.6%
* [Tideway](tideway-phase-aware-tiered-moe.md) - Duke — RTX 5090 实测；270 个固定形状端到端平均 1.97×、最高 3.18×；TraceLab TTFT 平均 2.40×（1.15×–9.04×），decode 吞吐平均 1.61×（1.20×–2.28×）
* [WaferTetris](wafertetris-freeform-wafer-mapping.md) - Edinburgh / Waterloo / Toronto — 商用 WSE-3 实测；相对重实现 CU.POKer 系统吞吐 3.24–4.42×；相对 WaferLLM per-user 1.04–1.10×，LLaMA3.1-8B 上下文 80k vs 44k（1.8×）

* [SHADOWPREFILL: Warm Prefix Cache for Per-Step Routing](shadowprefill-per-step-model-routing.md) - 微软 Azure — 用正常流量 SLO 空隙做影子 prefill；24 对模型上切换时延基准 −10.4%、编程轨迹 −14.3%（单对最高 −21.4%），路由 token 费用 −28.5%/−32.0%，能量 +0.4%
* [SlipStream: Demand-Paced HBF Prefetch for GPUs](slipstream-hbf-gpu-prefetch.md) - Georgia Tech/NVIDIA/Stanford HPCA’27 — 40 MB 达到理想 HBF 的 92.4%，H3 即使用 320 MB 也只有 43.1%；16 MB 相对 40 MB 只差 4%；MoE 40 MB 为 91.2%
* [Starscream: LLM Sharding on AMD GPU Partitioning](starscream-amd-gpu-partitioning.md) - AMD Research — MI300X/MI355X 沿正交维做卡内切分；相对不感知 chiplet 的基线，注意力最高 4×，融合 GEMM 1.43×
* [Host-Tier KV on Static-Graph NPU](host-tier-kv-npu-agent-workflows.md) - Korea University 通讯 — ATOM+ 上同步宿主 KV；规划器重复 prefill 占已执行 prompt token 的 89.5%；两个过载条件 SLO 从 22.8%/9.4% 升到 100%/99.8%

* [NVLinkOneSided: One-Sided EP All-to-All over NVLink](nvlinkonesided-ep-all-to-all.md) - NVIDIA — Fence/Sentinel 一侧 dispatch/combine；8×B300 相对 DeepEP V2.5 在 ≤128 token 时 1.75–3.00×、从 256 token 起 1.17–1.63×；MoE 层相对 DE+DG 最高 2.4×
* [SFU-Sim: Bit-Exact NVIDIA MUFU](sfu-sim-nvidia-mufu-bit-exact.md) - 中山大学 — 黑盒反演 MUFU 并补 PTX 外围；A100 / RTX 4060 / RTX PRO 5000 上 12 条常见路径全输入域 0 mismatch；8 个 FP32 函数系数不到 10 KB
* [SlackTier: Placing LLM Lookup Tables by Prefetch Deadlines](slaktier-engram-prefetch-deadlines.md) - Microsoft — V4.1 Engram 窗口 0.27 vs 9.35 ms；四盘 NVMe 相对未改 SGLang 均值 TPOT 最多 +1.4%，宿主内存 212→34 GiB；省下内存做 host KV 时中位吞吐 +36%
* [Decode Token Parallelism (TKNP)](decode-token-parallelism-tknp.md) - NVIDIA / 德州农工 — 权重放置与注意力所有权分离；vLLM 上 405B/340B，decode 池最多 64×H100，完成吞吐相对 DCP 最高 1.7×、相对 DP 最高 2.06×


* [Evolving Infra: Agent-Adaptive LLM Serving](evolving-infra-agent-adaptive-llm-serving.md) - Georgia Tech/UIUC/Berkeley/NVIDIA/OpenAI/MIT — 智能体自适应 PD 与 KV；最多 256×GB300，相对 Dynamo v1.5.1 均值 E2E 最高 4.12×、P95 TTFT 最高 13.92×；吞吐最高 2.73×
* [Relief: Per-Step EP Load-Balancing Engine](relief-per-step-ep-load-balancing.md) - HKU/HKUST — 逐步副本拆分替代逐步 LP；CUDA/FPGA/片上引擎；硅实现达逐步最优 99.5%，相对静态放置最多回收 37.3 个百分点，求解 0.75–0.79 µs
* [When Is HBF Cost-Effective for LLM Inference?](when-is-hbf-cost-effective-llm-inference.md) - UC Merced — 468 组扫描把 GPU 数、可服务性、购入成本与吞吐拆开；98 组降低最少 GPU 数，每栈半价 GPU 时 63 组仍划算；100 张 4090 规模卡上三家大 MoE 离线 16.4–26.5×
* [Tri-Stack-PIM: Heterogeneous 3D PIM for LLM Inference](tri-stack-pim-heterogeneous-3d-llm.md) - BUPT/复旦 ICCAD’26 — 顶层 DRAM + 45 nm buffer（PHY/非线性/UBAR）+ 7 nm SIMD MAC；相对边缘 GPU/AttAcc/H2-LLM 几何均值 4.95×/2.57×/1.68×；EDP 相对朴素参数 33–66×


* [FastAFD: When Does AFD Pay on Rack-Scale NVLink?](fastafd-attention-ffn-disaggregation-nvl72.md) - UCSD Hao AI Lab — GB200 NVL72 调优 AFD；相对每负载调优 vLLM wide EP，Qwen3 最高 1.17×、Qwen3.5 最高 1.16×，MiniMax-M2.5 持平；模型均值误差 2.9%；投机再加约 8%
* [flash-comm: Self-Synchronizing Collectives for Decode](flash-comm-self-synchronizing-collectives.md) - ScitiX.AI — 自同步传输 + 代价引导选择器；八卡 B300 相对 custom AR v2，all-reduce 中位 −28.8%、最高 −43.7%；all-gather 中位 −23.8%、最高 −58.9%；E2E TPOT −1.7–6.8%
* [RVV vs CGRA SoCs for Non-Linear Functions](rvv-cgra-nonlinear-functions-soc.md) - Fujitsu H2RC@SC26 — 同配 Gemmini；SiLU 激活阶段 CGRA 最高 7.12×，softmax 上 RVV 最高 9.8×；整块 FFN 对应 3.16× / 4.24×
* [NCCL-EP Dispatch Offload under DBO](nccl-ep-moe-dispatch-offload-dbo.md) - NVIDIA — GPI / GPI-MC / GDAKI Free Flow 提前释放 dispatch send；GB300 NVL72 相对默认 GDAKI 中位 TPOT −15–25%，相对 DeepEP v1 −16–42%

* [MeshRT: Compile-Time Governed Wafer-Scale Runtime](meshrt-wafer-scale-runtime.md) - Edinburgh/MSR SOSP’26 — WSE-3 编译期治理运行时动态；相对 WaferLLM 吞吐最高约 56×，匹配配置每 token 多 25–40 µs（7.6–9.5%）；相对单实例 SGLang@H200 延迟 4.5–7.0× 更低，功率匹配集群投影 decode 系统吞吐 1.7–13.0×
* [CAMP: 3D-IMC Mapping and Placement](camp-3d-imc-mapping-placement.md) - IBM Research — 冲突矩阵 + profiling + 剪枝束搜索；3D-IMC 利用率 42.4%→60.3%；相对 SOTA mapping 最高 2.0× 3D-IMC 吞吐、1.74× E2E 吞吐
* [SiliconForge: Should You Split Decode?](siliconforge-should-you-split-decode.md) - Hadidi — 独立优化 P/D vs P/D+AFD；SLO goodput/kW 无稳健 AFD 部署级优势，多数名义结果偏 P/D；固定硬件承诺中位损失 36%→重优化映射/池后 9%


* [Coffee / Elastic Precision Mixed-Precision LLM](coffee-elastic-precision-mixed-precision-llm.md) - Imperial/Cambridge — flattened systolic 双侧在线位宽；Llama-3-8B Avg4 PPL 6.58 vs PLENA 6.95、Avg 72.23 vs 69.63；vs PLENA 最高 2.55×/2.61×，vs 4×B200 最高 4.96×/12.56×
* [AMD Scheduling Data to Compute (TDM/SDMA)](amd-scheduling-data-to-compute-tdm-sdma.md) - AMD Primus/Primus-Turbo — 首个吃满 TDM/transpose/SDMA/RDMA；CSA TDM 几何均值 1.88×（峰 2.74×），transpose 1.19×，SDMA 1.16×，分层 DMA 1.33×
* [CHARM+: Cross-Hardware Attention](charm-plus-cross-hardware-attention.md) - 联想 NeurIPS’26 — RM+ + 跨硬件 QP；PCIe 均值 1.3×/1.7×，NVLink 2.8×/3.9×；H100 最高约 2.72×/4.21×；Megatron E2E 最高 2.17×

* [HyPAIC: HBF Personal AI Computer](hypaic-hbf-personal-ai-computer.md) - SK hynix HPCA’27 Rev. — PAIC+HBF；1T MoE 单机 vs 8 基线 E2E 最高 1.04×、TDP 归一 3.59×；小模型 ≥50 tok/s 并发最高 4×
* [Workload-Static OCS for LLM Decode](workload-static-ocs-llm-inference-decode.md) - Salience Labs/NVIDIA/Heidelberg — 部署期静态 OCS；576 加速器/5T MoE/5M ctx；vs 4:1 EPS 交互性最高 +65%、能效 +119%
* [GC-MoE: Green Context Expert Parallel](gc-moe-green-context-expert-parallel.md) - 阿里 — Green Context 拆通信/计算；8×H20 均值 1.188×（峰 1.296×/1.353×）；8×B300 1.106×/1.123×；54 点胜 Mega MoE
* [UMLoad: Unified Memory Model Loading](umload-unified-memory-model-loading.md) - 上交 IPADS — UMA 按需重建；装载 vs vanilla −36.6%–71.9%、vs 流水 −19.9%–62.7%；路由 TTFT −51.3%–59.3%

* [ARK: KV Path Reservation for Disagg Inference](ark-kv-path-reservation-disagg.md) - Georgia Tech NAIC’26 — 解耦 KV 大象流端侧预留；QPS=25 mean/P95 FCT −27.3%/−34.0%，mean TTFT 最高 −12.9%
* [TIDE: FSDP2 Layout-Aware Collectives](tide-fsdp-layout-aware-collectives.md) - KlingAI/快手 — 零拷贝 AG/RS；64 GPU step vs Stock −27.1%、vs SymmMem −6.0%；RS SM 12.5–14.5×
* [PUD-LLM: In-DRAM Parallelism for Decode](pud-llm-indram-parallelism-decoding.md) - 东大/RIKEN — PUD 投影打包 + SIMD/MIMD；vs PUD 最高 1.41×，vs 处理器 2.45×
* [AnchorKV: Residual-Anchor Lossless KV](anchorkv-residual-anchor-kv.md) - 西南交大 — 残差锚点谱 + cascade；4k 最高 16.3×，32k 容量 5.78–54.0× full-KV

* [NORmal: 3D FeNOR as LPDDR6 Main Memory](normal-3d-fenor-lpddr6-main-memory.md) - 北大/IME CAS/港科大广州 — BEOL FeNOR 未改 LPDDR6 rank；vs UFS 8.9×–28.0×，相对无限 DRAM ≤0.4%，>256K vs HBF 2.8×–6.3× / 能耗/token 8.1×–17.8×
* [HiState: Hybrid Prefix Cache for Agentic Workloads](histate-hybrid-prefix-cache-agent.md) - UCSD — 混合 LLM 前缀分层；历史循环 checkpoint→SSD；p99 TTFT vs Marconi/HiCache 最高 5.73×/5.44×
* [PagedMoE: Cross-Precision Expert Cache](pagedmoe-cross-precision-expert-cache.md) - 清华 — SSD 常驻 MoE 树码本+bitplane；Avg 2.5-bit≈GPTQ-INT4/MXFP4；24 GiB→8.89 tok/s，1.33×/1.56×
* [Superscalar Loop Processors (Schnizo)](superscalar-loop-processors-schnizo.md) - ETH Zurich MICRO'26 — 循环轻量多发射；LA 几何均值 4.4×、面积效率 +72%；理想 IPC/FPU 几何均值 92%

* [RISK-KV: Selective KV Reconstruction](risk-kv-selective-reconstruction.md) - 哈工大 — 跨层 ridge 重建；省略 18.2–33.3% 历史 KV，PPL 变化 <0.5%；512-token 恢复 1.51–3.31× Token Replay
* [KVLearn: Disagg KV Retention](kvlearn-disagg-kv-retention.md) - UCLA/Columbia SYSTOR'26 — PRP+CARS+ATC；TTFT 最高 −56%/−38%/−33% vs No-Cache/LRU/Mooncake；传输 −53%；MM 吞吐≈oracle±5%
* [ConfluxServe: Heterogeneous PD Parallelism](confluxserve-heterogeneous-pd-parallelism.md) - Waterloo — 算子级异构共执行；生产负载 goodput 1.26–1.62×
* [PDScope: Phase-Aware MoE CPU–GPU](pdscope-phase-aware-moe-cpu-gpu.md) - 国防科大 — 相位感知专家预取/放置；prefill 2.5–10.3×、decode 2.1–6.1×

* [UlaCache: Unified Logical Sparse KV Serving](ulacache-unified-logical-sparse-kv-serving.md) - Scitix.AI — 统一逻辑 KV 地址；相对 HiSparse 投机峰值 8×H200 1.16×/1.70×、8×B300 1.73×/2.51×；B300 TP 无投机 3.51× SGLang
* [FlatCake: Flat KVCache Storage](flatcake-flat-kvcache-storage.md) - 复旦/北大/沐曦/ICT — DRAM+SSD 对等扁平 KV；命中 94.2–94.6%（Mooncake→64.3%），峰值 TTFT/吞吐 1.6×，SSD 读放大消除 6.5–6.7×
* [GPU–WSE Heterogeneity Complementarity](gpu-wse-heterogeneity-complementarity.md) - Stevens/Argonne — WSE-3+A100 DP/PP/PD 互补边界；模型中位误差 DP 6.8%/PD 8.2%

* [DualPace: Decoupled GPU–CPU Decoding](dualpace-decoupled-gpu-cpu-decoding.md) - 浙大宁波 — AMX CPU 独立 decode 引擎；吞吐 vs NEO +6.9–43.2%、vs vLLM +11.5–90.6%；同 P99 ITL 请求率 +7.3–50.5%
* [uGDS: User-Space GPU Direct Storage](ugds-userspace-gpu-direct-storage.md) - HKUST(GZ) — 用户态 NVMe + P2P；batch 读/写最高 12.12×/30.69× GDS；LMCache TTFT −62.7%、goodput 2.63×
* [MCF: Memory- and Communication-Aware Long-Context](mcf-memory-communication-aware-long-context.md) - Essex — MARS + FPGA compute-NIC；16K N=16 TTFT 0.62 s，相对 Ring/Zigzag ~3.1×/2.9×

* [INC-MoE: In-Network Collectives for Expert-Parallel MoE Inference](inc-moe-innetwork-collectives-moe-inference.md) - EP MoE dispatch/combine 卸到交换机 AG 组播 + RS 规约并与 FFN 流水重叠；相对 vLLM 默认 TTFT −20.2–33.1%、prefill 吞吐 +25.3–49.5%
* [FuseLSE / IntLSE: Speeding up Log-Sum-Exp](fuselse-intlse-logsumexp-neurips2026.md) - NeurIPS'26 — 单遍融合 + 整数近似 LSE；GPU 相对 torch.logsumexp ~10–11× / ~6×，HBM ~6×→1×；CPU IntLSE 再 3–6×
* [p-DCIM: SRAM DCIM Ising for Near-Memory RAG Selection](pdcim-sram-ising-rag-context-selection.md) - Georgia Tech — 28 nm 0.16 mm² / 0.41 mW；选择 ~0.9 µJ（>6 数量级低于 LLM 重排），整查询能耗 −67%



* [ZipFusion: Lossless KV Decompression Fused into Attention](zipfusion-lossless-kv-attention-fusion.md) - CUHK — FlashInfer 上寄存器内无损重建；H100 attention 1.23–1.25×，8K 最大 batch 吞吐 +26.3%/+25.8%，vs 最佳无损基线最高 2.76×
* [SPARTA: Sparse Ternary Edge LLM Accelerator](sparta-sparse-ternary-edge-llm-accelerator.md) - 浙大/Veloxis — 28 nm 13.9 mm²；KV 流量 4.1–4.8×，Jetson 吞吐 3.9× / 能效 8.3×，vs FIGLUT/TeLLMe/MCBP 吞吐 1.6–12.0×
* [PaFeDSE: Pareto-Feedback Microarchitecture DSE](pafedse-pareto-feedback-microarch-dse.md) - KAIST ASP-DAC'27 — OoO DSE；相对 MoDSE 达目标 HV 最高少 49.0% 仿真，探索开销 7.1×，PPA MAPE 0.731%

* [TranSAGE: Spatial Accelerator Generation for Transformers](transage-spatial-accelerator-generation.md) - ASPLOS'27 — 多算子流水簇空间加速器生成器；decode 比 A100 吞吐 1.62×、能效 8.57×，比 Gemmini/LEGO 最高 11.33×
* [KVStream: Parallel Storage Tiers for KV Prefix Retrieval](kvstream-parallel-storage-kv-cache.md) - Argonne 等 — NVMe+PFS 复制与完成驱动路由；离线吞吐比 LMCache 最高 1.49×，突发 TTFT 最高降 6.1×
* [Embodied Emissions of 2.5D vs 3D Chiplet GPU Scaling](embodied-emissions-2p5d-3d-chiplet-gpu.md) - imec — 算力/HBM 翻倍：2.5D 隐含碳 +141%，3D +89%；2.5D 仅快 6.8–13.5%
* [SnakeCharmer: GPU Prefetch Backend Control](snakecharmer-gpu-prefetch-backend-control.md) - MICRO'26 — GPU 预取效用/时机/放置联合控制；比 Snake 性能 +12.8%、能效 +20.8%，2.7 KB/SM
* [FIGFLEX: Mixed-Precision FP-INT GEMM Accelerator](figflex-mixed-precision-fp-int-gemm.md) - UC Irvine — radix-4 + INT3 车道融合，吞吐随比特下降而上升；3-bit 下吞吐/面积比 AxCore 1.56×、FIGLUT 1.42×
* [Reorienting the Vector Axis: FlashAttention on Long-Vector RISC-V](flashattention-long-vector-riscv.md) - BSC — EPAC 16384-bit 向量核 FlashAttention 重排；硅上 cycle 降 1.84–2.08×，FP 利用率 16.2%→29.7%
* [HAWK: GPU–NPU Heterogeneous KV Transfer](hawk-gpu-npu-heterogeneous-kv-transfer.md) - Georgia Tech/ETRI — GPU prefill + Tenstorrent NPU decode；布局感知 RDMA；同 SLO 吞吐差 ≤7.88%，功耗效率最高 1.26×、成本效率最高 1.72×
* [MCCL: Measurement-based Collective Communication](mccl-measurement-based-collective-communication.md) - EURECOM 等 PACMNET/CoNEXT'26 — 测量闭环集体；灰障下训练时间最高 4.99×；热切换 ≈12 ms，开销 <2%
* [NanoCP: Dynamic Context Parallelism for MoE DP–EP](nanocp-dynamic-context-parallelism-moe.md) - 复旦/上交/上海 AI Lab ASPLOS'27 — 按请求动态 CP；99% TPOT-SLO 下可持续请求率最高 3.27×，P99 TPOT 最高降 2.01×

* [3D-MoE: Complementarity-Guided MoE Decode on 3D NMP](3d-moe-complementarity-nmp-moe-decode.md) - 中科院计算所/爱丁堡 — 专家负载互补分组 + 逻辑 die 局部广播热专家权重；MoE 层比 EP 4.63×，端到端比最强 NMP 基线 1.58–1.86×，面积 +2.11%
* [The Token-Energy Law of LLM Decode](token-energy-law-llm-decode.md) - NVIDIA/TTU/TACC — 每 token 能耗 = 权重字节项 + KV 字节项 + 时间项；GH200/GB300 留出误差 ≤3.73%
* [M3D-FLOW: Monolithic 3D PNM for Normalizing Flows](m3d-flow-monolithic-3d-pnm-normalizing-flow.md) - 肯塔基/CSU CASES'26 — Cu-Cu 混合键合 + 随机计算尾数乘法（面积 13×、功耗 46× 省）+ LUT 非线性引擎；比已有 PNM ≥6.6× 性能、3× 能效

* [DuoPD: Hybrid GPU–PNM PD Disaggregation](duopd-hybrid-gpu-pnm-pd-disaggregation.md) - SNU — HBM4 逻辑 die 内 PNM 跑整段 decode、GPU 并发 prefill，TSV 层共享带宽；吞吐比 PD 分离最高 2.23×，PNM 6.51 mm²
* [MX-Like Tensor Core for NPU](mx-like-tensor-core-npu-codesign.md) - KU Leuven 等 — 126 种块缩放配置 28 nm 综合；FP4 下推荐 UE5M3，比 NVFP4-like 降 25.3% 困惑度劣化，+0.06% 面积 / +0.49% 功耗
* [KVCompass: Internet-Scale Prefix Cache Discovery](kvcompass-internet-scale-prefix-cache-discovery.md) - UCSC POMACS — 跨地域前缀 KV 发现平面；P99 TTFT 降 1.3–14×，吞吐最高 4.7×

* [Understanding KV Residency in Agentic LLM Workloads](agentic-kv-residency-m365-production.md) - Microsoft M365/IISc — 4 条生产 trace >1.21 亿调用；P99 Research 会话 81.6 GiB 超 H100，全驻留约 501.8 TB（推理只占 5.6%）；1 小时空闲上限 3.6×；1/10 预算下 LRU/FNU/int4 MRR 重算 62.9%/31.1%/13.6%；跨部署复用 88.9%→29.0%
* [TileDRAM: Tile-to-DRAM Layouts for 3D DRAM GPGPUs](tiledram-tile-to-dram-layouts-3d-dram-gpgpu.md) - 上海科技大学/沐曦 — CU 本地混合键合 3D DRAM；编译器选 tile→DRAM 布局，MoE FFN 行冲突 75.7%→15.2%、1.77×，六种组织 2.20×，地址变换开销 0.17%
* [ArchAgent: Agentic Heterogeneous System Design](archagent-heterogeneous-system-design.md) - Argonne/UIUC — 多 agent 规划 + 确定性解析评估；1 MW 等功耗混合 AI+HPC 加权几何均值 1.93×，第 18 次评估超爬山法 100 次的 1.65×
* [HBFSim (MBZUAI): HBF in LLM Memory Hierarchies](hbfsim-hbm-hbf-llm-memory-hierarchy.md) - MBZUAI RACS'26 — HBM 放不下时 HBF 比 host DRAM 快 11.0–19.0×；KV 优先留 HBM；extent 条带映射；SLC 100k P/E 下寿命 2.0–6.9 年

* [Meta × AMD: End-to-End Co-Design for AI Training on MI350X](meta-amd-mi350x-training-codesign.md) - Meta/AMD MICRO'26 — 首份 hyperscaler AMD 生产训练报告：吃满 1.6× HBM、Origami 解析 GEMM 选型 93%、agent 化 kernel 1.6–2×、LL64 AllGather 2×；相对直接移植最高 1.5×，十模型几何均值 101.2% of B200
* [Remote KV Tiers for Context-Parallel Prefill](remote-kv-tier-context-parallel-prefill.md) - Multiverse — GLM-5.3/8×B300 PCP8：盈亏带宽 B*=sR≈2.53 GB/s、固定 0.33 s → <17k token 命中输给重算；按 rank 分片 GET 6.3×（10.76 GB/s），p99 83.32→0.67 s
* [Multi-Threshold Operators for Non-Monotonic Quantized Activations](multi-threshold-non-monotonic-activations-finn.md) - Paderborn — SiLU 等非单调激活折叠为带方向阈值并接入 FINN；U55C 非单调只多几百 LUT，图级分解最高 1.5×，细粒度直实现最高 58×
* [Causal Top-Down Microarchitecture Analysis (CTMA)](causal-top-down-microarchitecture-analysis.md) - ICT CAS — TMA 补两条「负载→指令数」因果路径；CPI 不变耗时变 >100%、过度投机拥塞、ROB→前端填充瓶颈转移、kill -9 幽灵态 SPEC2017 +22.75%

* [LizTail: Segment-Reconfigurable Systolic Arrays](liztail-segment-reconfigurable-systolic-arrays.md) - UESTC — 128×128 切 32 段端点回折；LLM decode 几何均值 25.67× vs TPU-like，CNN 5.02×，EDP 最高降 38.23×
* [FastEEP: Intra-Instance Elastic EP MoE Serving](fasteep-intra-instance-elastic-ep-moe-serving.md) - SJTU IPADS — 实例内改 EP；相对 vLLM Elastic EP 4.5–11.7×（几何均值 7.0×），缩放 4.2–13.4 s
* [CacheSmith: Adaptive KV Reuse for RAG SLOs](cachesmith-adaptive-kv-reuse-rag-slo.md) - POSTECH/MSR — WarmUp/Probe/Patch + SLO 调度；quality-gated SLO 最高 +27.5%，P99 TTFT 最高 −86%
* [Grace–Blackwell Unified Memory Microbenchmarks](grace-blackwell-unified-memory-placement-microbenchmarks.md) - UDel — GB200：HBM triad 3963 GB/s vs host-mapped 304；冷 14.1 vs prefetch/reuse 4606/4504；125% 超订 968/1214

* [FORGE: On-Chip Procedural Weight Generation for MoE](forge-procedural-weight-generation-sparse-moe.md) - UW-Madison/NVIDIA ASPLOS'27 — 专家权重改为旋转角种子，SM 内 0.032 mm² RGU 现场生成权重 tile；替换 30% MoE 层，专家 FFN 2.3–3.2×、KV 容量 1.2–2.6×、系统吞吐 1.3–2.8×，精度低于同预算 LoRA
* [HBM2 Power Characterization on Real Chips](hbm2-power-characterization-real-chips.md) - ETH SAFARI MICRO'26 — 36 颗 HBM2 实测：读电流为 refresh 3.1×、BG 总线翻转 +29.4%、构造模式超 JEDEC IDD4R 23.6%；Ayna 模型 MAPE 7.6–8.1%，H200 HBM3E 误差 2.4–5.3%
* [SP-Allreduce: Symmetric Tree Schedules for Tori](sp-allreduce-symmetric-tree-tori.md) - 环面对称最短路树，轮数约为 Bucket 一半且同类最优；SST 方环面 1.19×、长条环面 1.65×、HyperX 14.82×、spine-leaf 1.72×
* [API-Level Memory Model for GPU Device Communication](api-level-memory-model-multi-gpu-communication.md) - AMD — rocSHMEM 形式化内存模型 + com_id 定向排序（网络数据 cache bypass、fence 免刷缓存）；MI300X RS 2.48×、GEMM+RS 1.77×、DeepEP 1.18×

* [Ember: Practical UVM Oversubscription on Discrete GPUs](ember-uvm-oversubscription-discrete-gpu.md) - TUM — 分配先映射 host、GPU 硬件访问计数器挑热区上提、衰减批量回收；1.5× 超订比 UVM 快 6.8–10.6×，16 GB 封顶跑 Qwen 14B/32B 生成快 4.7–16×；GH200 上约 3.5×
* [Adaptive DHiSparse: Speculative Decoding over Load-Adaptive KV Hierarchy](adaptive-dhisparse-speculative-hierarchical-kv.md) - Umans AI — host 卸荷稀疏 KV 上接 DSpark/DFlash2，驻留随负载伸缩；B300 GLM-5.3 100K/C128 每 decode GPU 793 tok/s（HiSparse 1.45×），同延迟并发最高 4×

* [CacheFlex: Software-Managed L2 Scratchpad for Wide Vectors](cacheflex-l2-scratchpad-scalable-vector.md) - UW/Rutgers MICRO'26 — 私有 L2 部分 way 运行时转 SPM，ISA 扩展 + 双 LSQ；SVE VL=16 GEMM 几何均值 1.44×、访存能耗 −40%，整层 prefill 最高 1.78×，面积为 L2 的 2.02%
* [PCM: Programmable Congestion Management for RDMA NICs](pcm-programmable-congestion-management-rdma-nic.md) - ETH/Broadcom/Microsoft — 可移植 signal/trigger/control 处理器 + 厂商 shell；11 种 CC/LB，跑通 UET-htsim/UCCL/CX-8/Microsoft 1P；CX-8 1/5 线程 800G 下每 3 个 4 KiB 包一次反应
* [GraphTok: GPU Tokenization for Agentic Serving](graphtok-gpu-tokenization-agentic-serving.md) - KTH — 前缀命中后分词占 TTFT 最高 67%；整条 BPE 编码做成 CUDA graph，vLLM TTFT 降 2.1–2.4×，Dynamo 单前端 518 req/s（约 56 GPU 峰时负载）
* [ByteExpress: Deploying RDMA in Production ML](byteexpress-rdma-deployment-inference-training.md) - ByteDance — 分配器零拷贝、QP 复用、接收 credit、软件发送窗口、RPC 层恢复；推理 fetch P99 −43.7%、CPU −10.69%；训练 push P99 −74.0%，无 PFC 暂停

* [Ofan: Destination-Aware Switch Load Balancing](ofan-destination-aware-load-balancing-ai-training.md) - UC Berkeley/Technion/NVIDIA — 胖树上目的地无关的包喷洒会出现 Θ(√m) 排队；交换机目的地感知负载均衡 Ofan 做到 O(1)，P4/Tofino 可实现；Llama-3 405B FSDP2 CCT 膨胀降 16–39×
* [Expert Coupling: Correlated Placement & Token Shuffling](expert-coupling-moe-pretraining-all-to-all.md) - Zyphra — MoE 预训练早期路由已呈专家共现与跨层相关；相关专家同卡放置 + 下一层预测的 token 洗牌，MI300X 上 all-to-all 1.16–2.63×、step 最高 1.41×，不改路由与参数
* [Zepp: MoE Serving under Relaxed Balance](zepp-distributed-moe-serving-relaxed-balance.md) - UCSD/ETH — 把均衡当约束、以跨节点通信为目标：GPU 约束下副本放置 + NIC 约束下 split/merge 流 + 计算分片重叠；MoE 层 vs 7 个系统最高 6.68×，vs 最快基线最高 2.78×（几何均值 1.86×）
* [CacheFit: Cost-Aware LLC Replacement Search](cachefit-cost-aware-llc-replacement.md) - NC State — ChampSim + 电路级成本模型 HARCOM + LLM 提议策略，把面积/功耗/延迟预算放进 LLC 替换策略搜索目标；Fit-MPPPB 存储 −60.3%、静态功耗 −56.3%、IPC +1.1%

* [Lachesis: Lifetime-Aware KV Placement across HBM/HBF](lachesis-lifetime-aware-kv-hbm-hbf.md) - SNU/KAIST/UIUC — agent harness 定 KV 寿命，短命进 HBM、长命进 HBF；HBF 寿命 vs HBM-first 1.19–3.13×（3.3–12.2 device-years）
* [DynaCore: Shape-Adaptive Array + Disaggregated Quantization](dynacore-shape-adaptive-disaggregated-quantization.md) - Duke — 脉动 MEU 非对称重塑 + Split-K，prefill W8A8 / decode W4A16；TTFT vs FIGLUT/Planaria 3.50×/2.97×、TPOT 36.55×/8.02×
* [T-CCL: TMA-Based Collective Communication](t-ccl-tma-collective-communication.md) - Chalmers SC'26 WS — 搬运+规约交给 TMA；vs NCCL 最高 2.4×（受限预算 3.42×），SM 占用更少；vLLM 最高 1.31×
* [NCCL M2N: Layout-Aware Tensor Resharding](nccl-m2n-layout-topology-aware-resharding.md) - NVIDIA — RL 权重 M→N 重分片集体；单层 FFN-MoE 最高 7.9×；DeepSeek-V3 256 GB200 权重同步 5.78→2.77 s

* [VLA Workload Characterization for Embodied AI](vla-workload-characterization-embodied-ai.md) - KAIST ASPLOS'27 — batch-1 闭环 VLA 刻画；动作张量维度定访存/计算受限；Orin 降频省能 24–32%；重叠执行 −56 pp / 3.9× / 5.1× 无 Pareto 最优
* [HiNa-MoE: CPU AMX MoE Inference](hina-moe-cpu-amx-moe-inference.md) - 国防科大 PACT'26 — AMX 非侵入 MoE 算子；FFN 最高 3.37×、端到端 decode 最高 2.09×
* [LLM Inference Parallelism: Compute–Comm Trade-offs](llm-inference-parallelism-compute-comm-tradeoffs.md) - Dell — TP/PP/HB 解析模型；prefill 选 PP（TP8 约 40% TTFT 在 NCCL）、decode 选 TP；decode 有效 NVLink ~150 GB/s
* [Terracotta: Flexible DRAM Interface & Controller](terracotta-flexible-dram-interface-controller.md) - ETH SAFARI MICRO 2026 — 自定义命令 + 可编程内存控制器；>96% 定制收益，面积 0.03%、功耗 0.56%

* [Divide and Conquer: MCM GPU Disaggregation](mcm-gpu-divide-and-conquer-disaggregation.md) - Cantabria — MCM GPU 扩展策略×拓扑 DSE；16-chiplet Torus/256 SM 性能 2.40×、能耗 −4.45×；Ring 在 64 chiplet 跌破单片 10%
* [RailWave: EP Rail & Incast Scheduling](railwave-ep-rail-incast-scheduling.md) - 中山大学等 — DeepEP 下 RailBalance + 循环置换波次；GLM-4.5-Air 回放 P50 通信 H800 2.02–5.84×、H20 1.74–4.36×
* [AFORE: AFD Expert Reconfiguration](afore-afd-expert-reconfiguration.md) - HKUST 等 — AFD 微批级专家重配 + NVLink 迁移重叠；吞吐 +10.1–17.6%、P95 ITL −7.1–9.5% vs 最强基线
* [EdgeAgent: UMA Multi-Agent Edge Inference](edgeagent-uma-multi-agent-edge-inference.md) - 中山大学+中国移动 ASPLOS'27 — M4 UMA 零拷贝 CPU–GPU TP + 动态草稿 + 工具停顿让出；1.29×/1.77×
* [MegaFlux: Skew-Resilient MoE Megakernels](megaflux-skew-resilient-moe-megakernels.md) - Princeton+NVIDIA — megakernel 内运行时热专家复制；8×B200 前向/反向几何均值 1.45×/1.28×（峰值 2.14×/2.64×）
* [GPU-Initiated Communication Dissected](gpu-initiated-communication-dissected.md) - Koç+fal — IBGDA vs CPU proxy；发起 0.7 µs/完成 4.0 µs；库额外最高 4.6 µs；~3000 连接 all-to-all 丢 59% 消息率
* [RapidMoE: Residual Offloading MoE Inference](rapidmoe-residual-offloading-moe-inference.md) - 清华 EuroSys'27 — 比特级 CPU–GPU 卸载；decode 最高 3.5×、prefill 最高 2.1×
* [Characterizing HBF for LLM Serving](characterizing-hbf-llm-serving.md) - Berkeley/Furiosa — HBM–HBF–host + buffered 调度；完成时间 −36.1–87.0%；能耗最高 −55.8%；寿命 4.77→14.82 年
* [ThunderEP: PCIe Consumer-GPU MoE EP](thunderep-pcie-consumer-gpu-moe.md) - 首尔大学 — dispatch/combine vs NCCL 2.00×/1.53×；prefill 最高 1.66×、decode 最高 1.26×
* [HAPMoE: Heterogeneity-Aware MoE Parallelism](hapmoe-heterogeneity-aware-moe-parallelism.md) - 异构集群 MoE 自动并行；e2e 吞吐最高 3.2×；非均匀 PP 再 +78%；搜索 <1 分钟

* [Mixture-of-Kittens: MoE Megakernel for NVL72s](mixture-of-kittens-moe-megakernel-nvl72.md) - Stanford/Cursor — NVL72；vs 最强公开基线最高 2.37×；512 GPU 生产 e2e 1.41×
* [Janus: Agentic Serving with SSD-Centric Sparse KV](janus-agentic-ssd-sparse-kv.md) - 上交大等 — TTFT 最高 1.57–3.69×（均值 1.22–1.85×）；关键路径 SSD I/O <6.5%
* [Purlin: Separating Orchestration from Collectives Datapath](purlin-collectives-orchestration-datapath.md) - Stanford/NVIDIA — 延迟最高 5.14×、带宽 4.50×；SGLang 离线均值 1.13×、在线最高 2.85×
* [SPLASH: Switching Parallel Layouts of Attention](splash-switching-parallel-layouts-attention.md) - 中科院计算所 — 热切换 TP/DP/CP/DOP；吞吐 1.3–1.73×；中位切换 <0.51% step（异文于 HBF-SPLASH）

* [SpecStream: Resource-Efficient Speculative Decoding with Streamed KV](specstream-resource-efficient-speculative-decoding.md) - 西交大 — A800；vs 卸荷基线吞吐 Qwen3 1.41× / InternLM2.5 1.32×；同 GPU 每 GPU 吞吐均值 +55.4%
* [SPIMOE: Hybrid Sparse Reasoning MoE on Heterogeneous PIM](spimoe-hybrid-sparsity-reasoning-moe-pim.md) - 北航 — ICCAD’26；vs A100 最高 8.35×；MoE FFN vs PIMoE 最高 3.33×
* [RR-Evict: Round-Robin Prefix Cache Eviction for Agentic Serving](rrevict-prefix-cache-eviction-agentic.md) - UCSD — vs LRU P99 TTFT 最高 −75.4%；P99 uncached token 最高 −65.7%

* [EAServe: Encode-Aware Disaggregated MLLM Serving](easerve-encode-aware-disaggregated-mllm.md) - UGA 等 — PACT’26；goodput vs Dynamo 最高 4.3×、vs vLLM 1.7×；A100 4.91 req/s
* [DynBranch: Speculative Subgraph Reuse for Agentic Serving](dynbranch-speculative-subgraph-agentic.md) - NUS — 32B@4×H200；vs 最强基线延迟最高 −32%；vs 无复用底 −46–66%
* [The KV Cache Is the New Memory Wall (SoK)](kv-cache-new-memory-wall-sok.md) - Singh — 五域 taxonomy；70B@128k +42 GB；H100 crossover b=32→13.4k

* [HBF-Sim: Extensible HBF Simulator for GPU Memory](hbfsim-extensible-hbf-simulator.md) - 华东师大/上海创智 — 媒体吞吐最高 15.94×；page-service 放大 −41.9%；条带化 kernel 最高 3.94×
* [HeteroReason: FPGA–GPU Speculative Reasoning](heteroreason-fpga-gpu-speculative-reasoning.md) - Imperial/清华/Bristol — MICRO’26；延迟 1.01–1.42×、能效 1.25–1.57×；回退最高 +4.2%
* [When Fancy Eviction Fails: Prefix-Cache Replacement](fancy-eviction-llm-prefix-cache.md) - Harvard — 14 算法；partial-node compute-aware vs LRU TTFT −19.9%、prefill +18.8%

* [Flux: OCS Optimal Scheduling for LLM Training](flux-ocs-scheduling-llm-training.md) - imec/Antwerp — vs RotorNet/BvN；iteration 最高 10×、峰值 NIC buffer >1000×
* [Co-Fabric: Unified xPU Interconnection](cofabric-unified-xpu-interconnection.md) - IEIT — 64-xPU 3D-Mesh vs RoCE；延迟 >50%↓、带宽 2–5×、R1 +30–80%、成本 −80%

* [Hot–Cold HBM/HBF for Agentic LLM](hotcold-hbm-hbf-agentic-llm.md) - 热集 HBM + 冷池 HBF；14 ms TBT、resume +≈0.1 ms、会话 24×；−7.6 kW/8-GPU
* [Crossflow: P/D Elasticity for Agentic Serving](crossflow-pd-elasticity-agentic.md) - Meta — decode 租约弹性 prefill；吞吐 geomean +16.2–17.4%，高负载最高 +43.4%
* [EMA: Elastic Memory Across GPUs](ema-elastic-memory-across-gpus.md) - 伯克利 — 机内互借 HBM；吞吐最高 +52%，达 2× 容量静态的 96%
* [Tessera: Dynamic Block-Sparse Attention Runtime](tessera-dynamic-block-sparse-attention.md) - NUS — 逻辑 mask↔物理 tile；BSA 最高 6.79×；720p 50-step 1.22–2.08×

* [SPECTRA: Speculative Decoding on Reconfigurable Tiles](spectra-speculative-decoding-tiled.md) - Columbia — 20-tile FPGA；tile 最高 2.09×、系统级再最高 1.25×
* [SPLASH: Sparse Attention × High-Bandwidth Flash](splash-sparse-attention-hbf.md) - NUS — HBM+HBF KV；100 ms TPOT 下 3.5–11.4× decode/GPU
* [Die Scaling Breaks GPU Fine-grained Scheduling](die-scaling-gpu-fine-grained-scheduling.md) - 上交/NUS/NVIDIA — 远端 HBM +67%；kernel 1.22×、LLM decode +14.3%
* [AHRR: Agents + HLS Abstraction for Chip Design](ahrr-agents-hls-chip-design.md) - UCLA — AHRR vs Direct RTL 2.6× geomean；ICCAD’26

* [CARDAN: Scratchpad MoE Multi-Engine Dataflow](cardan-moe-scratchpad-dataflow.md) - UC Merced/Yotta — Trainium3；HBM read −26–50%；batch-1 1.15–1.31×、batch-16 1.70×
* [Weave: Dynamic SM Scheduling for MoE Overlap](weave-dynamic-sm-moe-overlap.md) - 上交/NUS/阿里 — 4×H100 EP4；MoE layer 2.89×、端到端 1.33×（摘要汇总）
* [COMET: FPGA Packet Tracking for EC-RDMA WAN](comet-erasure-coded-rdma-packet-tracking.md) - 东北大学/Microsoft — Agilex 7 400 Gb/s；资源 <1%；连接数 vs SDR 6×
* [DeepSeek DSec: Agentic Sandbox Infrastructure](dsec-agentic-sandbox-infrastructure.md) - DeepSeek — 300 万 sandbox/日；>380K 并发；>5,000 创建/s

* [MeshKV: NoC KV Cache Fabric for Tiled Decode](meshkv-noc-kv-cache-fabric.md) - UCLA/Columbia — 片上 KV NoC；流量最高 −58%、KV 利用率 2.1×、多流吞吐 1.9×
* [HBFlex: Full-HBF Memory for Fine-Grained LLM KV](hbflex-flexible-memory-hbf-llm.md) - 北大/阿里 — 全 HBF；吞吐 vs FlashAccel 最高 1.58×、vs H3 最高 3.30×
* [Ask the Tool: Progress-Aware KV for Agentic Serving](ask-tool-progress-agent-kv-serving.md) - 清华/阿里云 — 工具 progress；p90 TTFT after tool vs LRU −20.7%/−20.8%
* [Fathom: Per-Query Bit-Plane Scan for Offloaded KV](fathom-sparse-decoding-offloaded-kv.md) - 独立 — host 卸荷；Qwen3-8B@1M vs 136-bit 扫 1.67×；同 time −18% 字节

* [PipeSwift: Pipeline Parallel Agentic Serving](pipeswift-pipeline-parallel-agentic-serving.md) - 清华等 — JCT-aware PP+MTP；vs SGLang EP 1.21–1.45×、vs vLLM PP2 1.60–2.33×、vs PD-disagg 1.14–1.54×（64 H800）
* [Nested Parallel von Neumann / Nested BSP](nested-parallel-von-neumann-nested-bsp.md) - Huawei 廖恒 — Nested BSP + UB 端到端 peer；与 τ Scaling law 配对
* [Budgeted Express-Mesh](budgeted-express-mesh-noc.md) - 清华 — traffic-aware express；高负载 Tornado Greedy vs Random +50.7%
* [World Model Hardware Accelerator (WMHA)](world-model-hardware-accelerator-wmha.md) - 独立研究 — DiT VLIW；MSE×23；sky130 68.4 mm²；调度 1.484×

* [Trillion-Parameter MoE in a Box: HBF Memory Provisioning](trillion-param-moe-hbf-memory-provisioning.md) - Huawei — 权重驻 HBF 后状态层 1.4–4.0 s⁻¹（vs HBM3e 33.3）；HBF×6 暴露 2.30 TB/s
* [BOOST: Concurrent Host+HBM Access for LLM Inference](boost-concurrent-host-hbm-llm-inference.md) - GT/NVIDIA/Stanford — Grace Hopper iso-batch TPOT +4.3%、高吞吐 +31%（vs prefetch +15%）
* [PDD: Cross-Datacenter Prefill-Decode Disaggregation](pdd-cross-datacenter-prefill-decode-disaggregation.md) - Infinigence/清华等 — Prefill+RLD+MD 跨 DC；H100×H200 BCR 最高 +37.5%
* [UNISON: Near-Memory Session KV Scheduler for LLM Agents](unison-near-memory-scheduler-llm-agents.md) - 复旦 — SPEAR+TIDE；hit +0.3–23.1%、AMAT −22–51%、TTFT −58–89%；28nm 0.169 mm²

* [Vortex: Extreme Compression for Efficient LLM Inference](vortex-extreme-compression-llm-inference.md) - Duke — 脉动 bi-flow VQ+稀疏；相对 SOTA 8.03×–23.7× 加速、5.68×–12.5× 能耗（仿真）
* [Dissecting GPU Utilization for LLM Inference on Hopper](dissecting-gpu-utilization-llm-inference-hopper.md) - KTH — H100 NVL vLLM/FA3；decode GMMA fill 1.6–12.5%，SOL 冷 92% vs decode 7.9%
* [RoofLang: AI-Driven Architecting of LLM Inference Systems](rooflang-ai-driven-llm-inference-architecting.md) - 行云智理/MSR — DSL+roofline 仿真；V4 系峰值 decode 3.5–39.5×；B300 agent +6.23–50.1%
* [Composable CXL Memory as K8s Shared Memory for LLM Serving](composable-cxl-memory-k8s-llm-serving.md) - Seagate — DRA+DAX 组合 CXL；Qwen2.5-7B 跨节点 prefix TTFT 5.5–36.6×，sharing gap 1–4%
* [Entwine: Tiled Computation and Fine-Grained GPU Communication](entwine-tiled-computation-fine-grained-gpu-comm.md) - 中科院 — tile×SM 通信预算；GEMM–RS vs NCCL geomean 1.232×（最高 1.433×）
* [Fengshui: Chiplet Ecosystem and Bespoke Accelerator Codesign](fengshui-chiplet-ecosystem-basic-codesign.md) - 密歇根 — 8 chiplet 池联合 BASIC；能量/EDP×$ 相对同构 −48.5–97.8%
* [SAGE: Semantic-Aware Geographic Error Recovery for AI Data Movement](sage-semantic-aware-geographic-error-recovery.md) - 城大香港 — 语义分级×地理检查点；Garnet vs 34-hop 延迟 −28% / Ψ_del −30.1%
* [WaferTrans: IOMMU-free VA Translation for Wafer-scale GPUs](wafertrans-iommu-free-wafer-scale-gpu.md) - 清华 — 片上 PPD 去掉 CPU-IOMMU；vs Trans-FW 平均 2.5×（Seq/Adj 3.1×）
* [HDA-MoE: Hybrid Parallelism for MoE on 3D NMP](hda-moe-3d-nmp-hybrid-parallel.md) - 北大/阿里 DAMO — 离线 hybrid 放置 + 在线调度；vs TP 1.1–3.4×、vs HD-MoE 1.1–1.3×
* [Sharing a Fabric with Collective Communication](sharing-fabric-collective-storage-penalties.md) - NTU/LLNL — 存储×集体同 fabric；Lustre 同 TC all-reduce 最高 145×；DYAD vs Lustre 7.4×
* [Hot Chips 2026 Handy HBM Tutorial](hc2026-handy-hbm-tutorial.md) - Objective Analysis — HBM 吃 3× DDR 晶圆面积；DRAM 产能十年未涨；PIM/base-die 被推理推上台
* [Hot Chips 2026 Samsung HBM Base Die](hc2026-samsung-hbm-base-die.md) - Samsung — HBM4/4E B-die 改 4 nm logic；cHBM→aHBM→zHBM（WoW+HCB 取消 2.5D interposer）
* [Hot Chips 2026 SK hynix HBM Packaging](hc2026-skhynix-hbm-advanced-packaging.md) - SK hynix — HBM4 12Hi 量产/16Hi Qual；HyB 才能 ≥20Hi、pitch <18 μm；i-HBM 热阻 >30% ↓
* [Hot Chips 2026 d-Matrix Raptor 3D-DRAM](hc2026-dmatrix-raptor-3d-dram.md) - d-Matrix — 1-Hi logic-on-top；自称 ≈20× BW/mm²、13.5× 更好 mW/GB/s vs HBM4；ISCA 2026 指针
* [Hot Chips 2026 OXMIQ HBF](hc2026-oxmiq-hbf.md) - OXMIQ — HBF 是低 α/低 β 容量点；72-GPU 机柜 ~14× 容量 / ~0.6× 带宽；HBM for the rack
* [Hot Chips 2026 NVIDIA NVLink Fusion](hc2026-nvidia-riscv-nvlink-fusion.md) - NVIDIA — NVL72 全铜 72 GPU；3.6 TB/s per GPU、900 GB/s C2C、28.8 TB/s/switch tray；CHI Fusion
* [Hot Chips 2026 Pistil 20-Chiplet SLM](hc2026-pistil-20-chiplet-slm.md) - Harvard/Google/Lockheed — 16 nm 2.5D flower；512 MB / 51.2 GB/s；vs Jetson Nano 最高 7.6× 吞吐
* [Hot Chips 2026 NVIDIA Rubin GPU](hc2026-nvidia-rubin.md) - NVIDIA — NVLink 6；72 GPU / 3.6 TB/s all-to-all；100 MW factory 2 ZFLOPS / 11 PB / 800 PB/s
* [Hot Chips 2026 AMD Instinct MI455X](hc2026-amd-instinct-mi455x.md) - AMD — 12× HBM4 432 GB / 23.3 TB/s；UALoE 3.6 TB/s bi-dir
* [Hot Chips 2026 AMD Helios UALoE](hc2026-amd-helios-ualoe.md) - AMD — 72-GPU rack；UALoE load-store / ESUN；1.8 TB/s/dir
* [Hot Chips 2026 Intel Crescent Island](hc2026-intel-crescent-island.md) - Intel — Xe3p；160 GB LPDDR5x；Memory Fabric，不是 packet NoC
* [Hot Chips 2026 NVIDIA Vera CPU](hc2026-nvidia-vera.md) - NVIDIA — C2C 1.8 TB/s；SCF 3.4 TB/s；1.5 TB SOCAMM
* [Hot Chips 2026 Cerebras CS-4](hc2026-cerebras-cs4.md) - Cerebras — 三片 WSE-3T；Direct Wafer Links + RoCE；CS-6 指向 3D DRAM
* [Hot Chips 2026 Meta MTIA 400](hc2026-meta-mtia-400.md) - Meta — 2D mesh + leaky-bucket；1.2 TB/s SU
* [Hot Chips 2026 Microsoft Maia 200](hc2026-microsoft-maia-200.md) - Microsoft — GNOC / Ethernet ATL；FCQ 4 卡；口号 chip→6k
* [Maia 200 SDLA 归档全文](maia-200-sdla.md) - Microsoft arXiv:2608.24664 — ATLv2 接收端驱动；Hamming Mesh 20+8 / 4 plane → 6144；8 芯 Allgather 78%/94% SoL
* [Hot Chips 2026 Google TPU 8](hc2026-google-tpu8.md) - Google — 8i Boardfly / 8t OCS torus
* [Hot Chips 2026 SambaNova SN50](hc2026-sambanova-sn50.md) - SambaNova — dataflow RDU；2 TB/s Ethernet SU
* [Hot Chips 2026 NVIDIA BlueField-4](hc2026-nvidia-bluefield-4.md) - NVIDIA — Astra 7.2 Tb/s；KV G1–G4
* [Hot Chips 2026 NVIDIA Groq 3 LPX](hc2026-nvidia-groq-3-lpx.md) - NVIDIA — 256 LPU / 128 GB SRAM / 350 ns C2C
* [Hot Chips 2026 NVIDIA Spectrum-X Multiplane](hc2026-nvidia-spectrum-x-multiplane.md) - NVIDIA — 8 plane × 4 rail；512k @ 1.6T
* [Hot Chips 2026 OpenAI Jalapeño](hc2026-openai-jalapeno.md) - OpenAI — 128 @ 600 GB/s / 2048 @ 200 GB/s Ethernet SU
* [Hot Chips 2026 Broadcom Thor Ultra](hc2026-broadcom-thor-ultra.md) - Broadcom — 800G eRoCE / MRC++ / RCCC

* [Synchronization Tax in GPU Scale-Up Domains](synchronization-tax-gpu-scale-up.md) - Cornell — 8-GPU 域集体通信 >50% 是 barrier 等待；最优带宽随域规模下降（512 vs 8 GPU 为 2.06×）
* [Thermal Tuning Overhead in Wafer-Scale Optical Interconnects for LLM MoE](wafer-scale-optical-interconnect-moe-thermal.md) - Georgia Tech — 晶圆级 DWDM MRR 热光 stall；铁电相对热光 Mixtral/Qwen-MoE/LLaMA-MoE 2.7×/3.8×/3.3×（四层 proxy）
* [HYDRA: Heterogeneous Chiplet DSE for Hybrid LLM Serving](hydra-heterogeneous-chiplet-dse-hybrid-llm.md) - UW–Madison/Ulsan — 2.5D 异构 chiplet 上 Hybrid LLM serving 的宏架构+运行时联合 DSE；平均 1.55× 吞吐、TTFT −43.7%，最高 2.3×
* [HCCL: Collective Communication for Meta MTIA 300](hccl-meta-mtia-300-collective-communication.md) - SC 2026 自称 — 包内 NIC chiplet + ME/NMC 卸载集体；机柜内最高 940 GB/s，重叠 GEMM 降幅 <0.5%；推理 PUT 集体 <6 μs
* [ReXpert: ReRAM Near-Memory FFN Pool for Disaggregated MoE](rexpert-reram-nmc-disaggregated-moe.md) - HKUST/阿里云 — 驻留 expert + core 内组播；occupancy 0.328→0.519；iso-compute vs H20 FFN 9.5×、权重搬运能 20×
* [DASH: Dual-Path HBF for MoE LLM Inference](dash-dual-path-hbf-moe-inference.md) - KAIST — GPU–HBF 直连 + HBM 基座中继；五模型几何均值吞吐 1.90× vs RelayOnly；代表负载 1.94× 吞吐 / 1.90× E2E
* [FLINT: Workload-Driven HBF Substrate for LLM Inference](flint-hbf-llm-inference.md) - Huawei/ETH — burst-buffer + phantom-plane + 只读 FTL；decode 吞吐 vs SSD/HBM-only/H3 为 1205×/2.2×/6.2×（仿真）
* [CHIPSMORE: CIM Chiplets for Multi-Mode Multi-Request LLM Inference](chipsmore-cim-chiplets-llm-inference.md) - NUS — RRAM-ACIM+SRAM-DCIM + IPCN DMAC；vs H100 Mistral-7B INT8 最高 2.38× 吞吐、27× 能效（仿真）
* [LEAP: IMC-NoC LLM Inference with Balanced Dataflow](leap-imc-noc-llm-inference.md) - NUS — IMC+NMC+INC；LEAP-D vs H100 1.52× 吞吐 / 24.91× 能效（仿真）
* [DynaNDE: Near-Data Expert Scheduling for Batched MoE](dynande-near-data-expert-scheduling.md) - IIT — NPU–NDP 分析模型调度；vs MoNDE prefill/decode 2.6×/2.2×（仿真）
* [Scaling Inference Prefill with High-Radix Photonic Interconnects](scaling-inference-prefill-photonic.md) - 3D 光子 scale-up；高 batch 2.1–3.2×、跨 pod 生产平台 2.2–4.5×（分析）
* [AInfer-PD: In-Place Prefill–Decode Multiplexing for MoE](ainfer-pd-inplace-prefill-decode-moe.md) - Ant — turnstile+DeepEP 相位隔离；vs Normal −7.1–22.5%、vs SGLang −24.8–32.9%
* [BASP: Batch-Aware Sequence Parallelism](basp-batch-aware-sequence-parallelism.md) - Clemson — Ulysses A2A 按 micro-batch 子组；Llama/Qwen 相对 Ulysses 1.17–1.32×（8×A100）
* [CREDIT: DSMEM Inter-CTA Tiling](credit-dsmem-inter-cta-tiling.md) - UW–Madison — DSMEM reduction-reuse + 成本模型 91.7%；5090/H100 几何均值 1.466×/1.318×
* [Einsummable: Automatic Multi-GPU Parallelism](einsummable-multi-gpu-parallelism.md) - Rice — join-agg 自动分解；LLaMA block 几何均值 8.97 ms vs PyTorch 13.65 / vLLM 14.87
* [CIERA: Cross-Iteration Exponent Reuse Allgather](ciera-cross-iteration-exponent-reuse-allgather.md) - UVA/Anyscale — MoE 无损指数复用 Allgather；OLMoE@16GPU vs ZeRO-3 3.70×、vs ZeRO++ 3.68×
* [REACT: Tuning Collective Patterns in Shared AI Clusters](react-tuning-collective-patterns-shared-clusters.md) - UIUC/Meta/IBM — NCCL shim 拥塞改写集体 pattern；算法带宽 +13–38%，ns-3 最高约 +75%
* [FlexPosit: Tunable Fractional Precision LLM Accelerator](flexposit-tunable-fractional-precision-llm.md) - UVA/SJTU — Posit+bit-serial；vs BitMoD 最高 1.8× 吞吐/1.2× 能，vs OliVe 1.5×/2.0×（16 nm）
* [Huawei τ Chip / LogicFolding](huawei-tau-chip-logicfolding-thermal.md) - Huawei — W2W HB LogicFolding；Kirin2026 密度 +55%，iso-perf NPU/GPU/CPU −66%/−58%/−41%


* [DICE: Detailed Inter-Chiplet End-to-End PHY Modeling](dice-detailed-inter-chiplet-end-to-end-phy-modeling.md) - Uppsala — gem5 运行时 QC-LDPC/PAM4 chiplet PHY；相对 HeteroGarnet IPC 平均偏移 6.8%、最高 27.6%；9454P 跨 die 最大 C2C RMSE 89.5 vs 141.2 cycle
* [C2C-Explorer: Chip-to-Chip Interconnect DSE for LLM Systems](c2c-explorer-chip-to-chip-interconnect-llm.md) - DAC 2026 — LLM 轨迹驱动的 scale-up C2C 仿真+贝叶斯 DSE；FPGA 时序误差 2.46–8.23%；DeepSeek combine goodput +44.1%、buffer −98.4%
* [Fovea: Physical-Implication-Aware Wafer-Scale DSE](fovea-physical-implication-aware-wafer-scale-dse.md) - 清华 — 物理可行域 + Decision Domain；70 对 LLM 训练全部找回参考最优，相对穷尽参考平均 4.13×、最高 7.80×
* [ThAME: 3D Memory-Enabled Heterogeneous Accelerator for LLM MoE](thame-3d-memory-enabled-heterogeneous-moe.md) - WSU ESWEEK-26 — FeFET-NAND PNM 存 expert、DRAM-PNM 做 attention、分层树 NoC；相对 H3D-T 最高 15.7× TBT、9.8× 能效

* [3DLS: A 3D Logic-Stacked Architecture for Disaggregated LLM Serving](3dls-3d-logic-stacked-disaggregated-llm-serving.md) - KAIST IEEE CAL 2026 — logic-on-logic 把 KVT 与 decode AllReduce 物理隔离；相对共享 D2D 最高 1.49× 吞吐、60.2% 更低 E2E
* [Mozart: Modularized and Efficient MoE Training on 3.5D Wafer-Scale Chiplet Architectures](mozart-35d-wafer-scale-moe-training.md) - UNC/UMN 3.5D 晶圆级 NoP-Tree + 专家共激活布局；Qwen3/OLMoE/DeepSeek post-training 1.92× / 2.37× / 2.17×
* [Network Design for Wafer-Scale Systems with Wafer-on-Wafer Hybrid Bonding](network-design-wafer-scale-wow-hybrid-bonding.md) - ETH Iff et al. — WoW 放置即拓扑；相对 mesh-like baseline 吞吐最高 +250%、延迟 -36%、每字节能量 -38%

* [22580: From GPT-2 to Kimi K3, Explained](ali-22580-from-gpt2-to-kimi3.md) - Ali (@waterloo_intern, Baseten) 2026-07-27 X 长文；从 GPT-2 attention 一路演化到 Kimi K3；核心论点"过去七年 LLM 真正的变化不是规模 22,580×，而是 attention 状态空间从 O(N) 到 O(1) 的选择/衰减/reset 范式"
* [MegaScale-Infer](megascale-infer-2504.02263.md) - MegaScale-Infer：MoE disaggregated attention/FFN serving，ping-pong pipeline + M2N 通信库，1.90× 吞吐提升
* [Resilient AI Supercomputer Networking using MRC and SRv6](resilient-ai-supercomputer-networking-mrc-srv6.md) - MRC+SRv6+multi-plane Clos：三管齐下的 100K+ GPU AI 训练网络容错方案，OpenAI/Microsoft 生产验证

# Summary

* [A Cloud-Scale Characterization of Remote Procedure Calls](cloud-scale-rpc-characterization.md) - SOSP 2023 Google — 700 天 fleet 级 RPC 剖析：>10K 方法、毫秒级延迟、RPC/CPU 比年增 30%；尾延迟由 RPC tax 主导
* [A Lightweight High-Throughput Collective-Capable NoC for Large-Scale ML Accelerators](collective-capable-noc-ml-accelerators.md) - FlooNoC 扩展：multicast/归约/barrier + DCA 借 Snitch FPU；router +16.9% 面积，4×4 mesh 上 multicast 5.3×、reduction 2.8×，SUMMA GEMM 最高 3.8×
* [A Preliminary Architecture for a Basic Data-Flow Processor](dennis-misunas-basic-data-flow-processor.md) - Dennis & Misunas (ISCA 1975) 基本数据流处理器：decider/T-gate/merge 条件迭代、Decision Units、Instruction Cell 两级存储作活跃指令 cache
* [AI Accelerators for Large Language Model Inference: Architecture Analysis and Scaling Strategies](ai-accelerators-llm-inference.md) - 首篇 LLM 推理加速器跨架构定量横评：五类（GPU/Systolic/SRAM-centric/WSE/Deterministic pipeline）六大操作域评估；expert parallelism 8.4× 参数-计算比但 2.1× 延迟方差
* [Alibaba HPN: A Data Center Network for Large Language Model Training](alibaba-hpn-datacenter-network-llm.md) - SIGCOMM 2024 阿里云 — LLM 训练专用 2-tier dual-plane DCN，15K GPU/Pod；+14.9% 训练吞吐，non-stacked dual-ToR 防单点
* [Aurelia: CXL Fabric with Tentacle](aurelia-cxl-fabric-tentacle.md) - WORDS 2023 — 将寻址/路由/传输层 networking 化扩展 CXL fabric；解决 PBR 单路径与 PCIe 拥塞（RDMA 延迟可 spike 3×）
* [Batude Monolithic 3D Review 2011](batude-monolithic-3d-review-2011.md) - Batude et al. ICCAD 2011 *Low-Temperature 3D Sequential Integration*；Monolithic vs TSV-based 路线对比 + port 假设与商业现实剖析
* [Balfour Tiled CMP NoC Tradeoffs](balfour-tiled-cmp-noc-tradeoffs.md) - Balfour & Dally MICRO 2006 — CMP NoC area/energy/delay Pareto；wormhole、2-stage、mesh sweet spot
* [Cache-Resident LLM Inference in GB-Scale LLCs](cache-resident-llm-inference-llc.md) - KAUST cache-resident CPU inference — weight/attention domain split + sub-operator sync; 2.04–11.51× TPOT vs llama.cpp on Llama-3.2-3B/2-7B
* [CODE PLAN: Scaling Code-Form Planning for LLM Reasoning](code-form-planning-llm-reasoning.md) - Wen et al. — code-form pseudocode plans auto-mined at scale; 2M-example training; 25.1% relative gain on 13 multi-step reasoning benchmarks
* [Constable: Safely Eliminating Load Instruction Execution](constable-load-elimination.md) - ISCA 2024 Best Paper：likely-stable load 识别 + RMT/AMT 监控；12.4 KB/core；+5.1% perf、-3.4% 动态功耗、SMT +8.8%；与 EVES LVP 正交至 8.5%
* [CosMoS: Architectural Support for Cost-Effective Data Movement in a Disaggregated Memory Systems](cosmos-disaggregated-memory-data-movement.md) - ACM JETCAS 2025 — 解耦内存系统硬件热页预测/调度迁移，+20% vs SOTA、+86% vs 基线；保护关键路径 cache miss
* [Dally Virtual-Channel Flow Control](dally-virtual-channel-flow-control.md) - Dally IEEE TPDS 1992 — VC 原典；物理通道时分复用破死锁环；吞吐 vs VC 数
* [DSpark: Confidence-Scheduled Speculative Decoding with Semi-Autoregressive Generation](dspark-speculative-decoding.md) - DeepSeek 半自回归 speculative decoding + 负载感知 confidence verify；离线 τ +16–31%，V4 生产 per-user +57–85% vs MTP-1，开源 DeepSpec
* [DynaX: Dynamic X:M Sparse Attention Acceleration](dynax-sparse-attention-acceleration.md) - ASPLOS '25 DynaX — dynamic X:M structured attention pruning + block scheduling; 89–92% sparsity at <1% accuracy loss; 1.99× speedup vs Sanger on BERT
* [Eyeriss: An Energy-Efficient Reconfigurable Accelerator for Deep Convolutional Neural Networks](eyeriss-energy-efficient-cnn-accelerator.md) - MIT 65nm 168-PE CNN 加速器：Row Stationary dataflow、四级存储、GIN 组播 NoC、RLC+data gating；AlexNet 35 frames/s @278mW、0.0029 DRAM access/MAC
* [FEATHER: A Reconfigurable Accelerator with Data Reordering Support for Low-Cost On-Chip Dataflow Switching](feather-reconfigurable-accelerator.md) - NEST+BIRRD 可重构加速器，RIR 在归约中做 arbitrary layout reorder；Layoutloop dataflow-layout 联合搜索，ResNet-50 1.27–2.89× 延迟、FPGA 2.65–3.91× 吞吐
* [Feero & Stan 3D Mesh NoC](feero-3d-mesh-noc-stan-2008.md) - Feero et al. Microelectronics J. 2008 — 3-D Mesh NoC 拓扑基线：直径短 1/3、port 7、面积 +40%、TSV pitch vs KOZ trade-off
* [FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning](flashattention-2-faster-attention.md) - IO-aware 精确 attention 第二代：减 non-matmul、seq 维并行、warp split-Q；相对 FlashAttention ~2×，A100 73% 峰值 TFLOPs/s、GPT 训练 225 TFLOPs/s
* [FlashAttention-3: Fast and Accurate Attention with Asynchrony and Low-precision](flashattention-3-asynchrony-low-precision.md) - Hopper H100：TMA/WGMMA producer-consumer、2-stage GEMM-softmax 流水线、FP8 block quant+incoherent processing；FP16 740 TFLOPs/s、相对 FA2 1.5–2×
* [FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness](flashattention-io-aware-exact-attention.md) - IO-aware tiling + online softmax + 反向重算；O(N) 内存、IO-optimal HBM 访问；GPT-2 attention 7.6×、BERT 15% 快于 MLPerf 纪录、Path-X 16K 61.4%
* [FlashDecoding++: Faster Large Language Model Inference on GPUs](flashdecoding-plus-plus-llm-gpu-inference.md) - 异步 unified-max softmax + M=8 flat GEMM 双缓冲 + FastGEMV/CUTLASS 启发式 dataflow；decode 相对 HF 最高 4.86×、FlashDecoding 平均 1.37×，NVIDIA/AMD 双平台
* [FlashMoE: Fast Distributed MoE in a Single Kernel](flashmoe-fast-distributed-moe-single-kernel.md) - NeurIPS 2025：单 persistent GPU kernel 融合 MoE 计算与 NVSHMEM RDMA；actor 调度 + payload-efficient dispatch；8×H100 最高 6× 延迟、5.7× 吞吐、93% SM（FP32 vs FP16 基线）
* [FlexInfer: Flexible On-Device LLM Offloading](flexinfer-on-device-llm-offloading.md) - FlexInfer — async prefetch + balanced memory locking + flexible tensor retention for budget-adaptive edge LLM inference; 10.6–12.5× vs prior offload on Llama2-70B
* [HCache: Fast State Restoration in LLM Serving](hcache-fast-state-restoration.md) - EuroSys '25 HCache — restore conversational state from hidden activations; 6× less compute than recompute, 2× less I/O than KV offload; up to 5.73× TTFT gain
* [Heterogeneous Computing for AI Agent Inference](heterogeneous-computing-ai-agent-inference.md) - Zhao & Liu — OI/CF framework beyond roofline for agent inference; snowballing contexts (300K–1M tokens) expose memory capacity wall and system heterogeneity need
* [Hoskote 5GHz Mesh Polaris](hoskote-5ghz-mesh-polaris.md) - Intel Polaris 80-core 5GHz Mesh NoC（ISSCC/JSSC 2007–08）— 工业频率、message class、fault-tolerant XOR 路由
* [Hybrid Bonding 3D Integration Recent](hybrid-bonding-3d-integration-recent.md) - 综述整合：Cu-Cu 直接键合 ~1 μm pitch，TSMC SoIC/Samsung X-Cube/Intel Foveros/SK hynix HBM4 已量产；3D NoC 设计假设被根本改写
* [HyperMR: Efficient Hypergraph-enhanced Matrix Storage on Compute-in-Memory Architecture](hypermr-hypergraph-matrix-storage-cim.md) - SIGMOD 2025 — CIM 矩阵存储超图建模 + 两阶段划分，优化通信/累加成本；100% 矩阵有效优化，合成查询 +29.65%
* [Katti TSV Technology Roadmap 2010](katti-tsv-technology-roadmap-2010.md) - Katti et al. IEEE Comm. Mag. 2010 — TSV 综述原典：via-first/middle/last 工艺、KOZ、寄生 R/C、热密度、良率模型；3D NoC 物理层标准参考
* [Kim Adaptive Routing High-Radix Clos](kim-adaptive-routing-high-radix-clos.md) - Kim/Dally/Abts SC 2006 — high-radix Clos + DisPERoute；负载均衡自适应 vs mesh+DOR
* [Large Language Model Inference Acceleration: A Comprehensive Hardware Perspective](llm-inference-acceleration-comprehensive-hardware-survey.md) - LLM 推理加速硬件最完整综述：HBM-assisted vs SRAM-based 双路线、Quantization/Sparse/Speculative/Paged 关键专题、典型 FPGA/SoC 数据点
* [LoopLynx: A Scalable Dataflow Architecture for Efficient LLM Inference](looplynx-scalable-dataflow-llm-inference.md) - FPGA hybrid spatial-temporal dataflow：Macro Dataflow Kernels + state-machine 调度 + multi-FPGA ring；解决"spatial dataflow 在 decode 串行依赖下利用率不足"；双节点 1.67× A100、四节点 2.52× A100
* [M5: Mastering Page Migration and Memory Management for CXL-based Tiered Memory Systems](m5-cxl-tiered-memory-page-migration.md) - ASPLOS 2025 — CXL 控制器内 HPT/HWT 硬件热页追踪平台，比 CPU 驱动 ANB/DAMON 识别更准（+47% 热度），内存密集型应用 +14% 性能
* [MAERI: Enabling Flexible Dataflow Mapping over DNN Accelerators via Reconfigurable Interconnects](maeri-flexible-dataflow-reconfigurable-interconnects.md) - ASPLOS 2018 首个 flexible interconnect DNN 加速器：ART + Distribution Tree + tiny switches；任何 layout/任意 dataflow 都能映射；8-459% 利用率提升
* [Mixed Precision Training](mixed-precision-training.md) - Micikevicius et al. (ICLR 2018) — FP16 training with FP32 master weights, loss scaling, and FP32 accumulation; ~2× memory savings, no hyperparameter change
* [MOCAP: Wafer-Scale Chunked Pipelining for Prefill-Only LLM Inference](mocap-wafer-scale-chunked-pipelining.md) - Tsinghua MOCAP — MBKR + LBCP chunked pipeline on wafer-scale chips for prefill-only workloads; 76.4% lower latency and 3.24× throughput vs GPipe
* [Multi-Branch Self-Drafting for LLM Inference Acceleration](multi-branch-self-drafting-llm-inference.md) - AAAI-25 Self-Draft — multi-branch in-model drafting without extra draft model; 2.0–3.2 tokens/step and ~2× throughput vs AR decode
* [Near-Optimal Wafer-Scale Reduce](near-optimal-wafer-scale-reduce.md) - WSE Reduce/AllReduce 首次系统研究：性能模型（<4% 误差）、5 种算法（Auto-Gen ≤1.4× 下界）、3.27× 快于 vendor
* [NVIDIA NVLink Hopper Blackwell](nvidia-nvlink-hopper-blackwell.md) - Hopper/Blackwell NVLink + NVSwitch — 固定 fat-tree、NVL72、每 GPU 带宽代际翻倍
* [Optimization of Collective Reduction Operations](rabenseifner-collective-reduction-operations.md) - Rabenseifner ICCS 2004：MPI Reduce/AllReduce 五算法（tree、doubling、RHD、binary blocks、ring）与 (p,n) 选择；占 MPI 时间 >40%；长向量相对 vendor 最高 100×
* [Optimizing the Parallelism of Communication and Computation in Distributed Training Platform](optimizing-comm-comp-parallelism-training.md) - ICA3PP 2023 — Torus-Ring 分层训练平台上重叠通信与计算，ResNet50 +23.8–25.6%，Transformer +11.7–12.8%
* [PANDA: Adaptive Prefetching and Decentralized Scheduling for Dataflow Architectures](panda-adaptive-prefetch-dataflow.md) - ACM TACO 2025 — 应用自适应 prefetch + PE 去中心化调度；相对 Plasticine 1.90×、REVEL 2.53× geomean 性能
* [pHost: Distributed Near-Optimal Datacenter Transport Over Commodity Network Fabric](phost-coflow-aware-packet-scheduling.md) - UC Berkeley CoNEXT 2015 — 主机端 RTS/token 分布式调度，商品交换机上接近 pFabric FCT（±4%），比 Fastpass 快 3.8×
* [Plasticine: A Reconfigurable Architecture For Parallel Patterns](plasticine-reconfigurable-parallel-patterns.md) - Stanford CGRA 直接支持 Map/FlatMap/Fold/HashReduce；64 PCU+64 PMU @28nm 112.8mm²、12.3 TFLOPS；相对 Stratix V 最高 76.9× Perf/W、DHDL 数分钟编译
* [PRESERVE: Prefetch Weights and KV-Cache in Distributed LLM Serving](preserve-prefetch-weights-kv-cache.md) - Huawei PRESERVE — overlap HBM→L2 weight/KV prefetch with collective comm; up to 1.6× E2E speedup; optimal L2 104 MB yields 1.25× perf/$
* [RDMA over Ethernet for Distributed AI Training at Meta Scale](rdma-over-ethernet-meta-training.md) - SIGCOMM 2024 Meta — 专用 backend RoCE 网络设计/运维：ECMP→流量工程，DCQCN→collective 库接收端准入；千级–32K GPU 集群
* [Route Packets, Not Wires](route-packets-not-wires.md) - Dally & Towles DAC 2001 — NoC 奠基；packet-switched on-chip vs dedicated wires；五决策话语体系
* [SambaNova SN40L: Scaling the AI Memory Wall with Dataflow and Composition of Experts](sambanova-sn40l-dataflow-coe.md) - SN40L RDU（TSMC 5nm, 1040 PCU+PMU, 638 BF16 TFLOPS, 520 MiB SRAM+64 GiB HBM+1.5 TiB DDR）+ Samba-CoE（150 个 8B expert, 1T 总参）；streaming dataflow 编译期融合数百 op；vs DGX H100 3.7× speedup
* [SIGMA: A Sparse and Irregular GEMM Accelerator with Flexible Interconnects for DNN Training](sigma-sparse-gemm-flexible-interconnects.md) - HPCA 2020 MAERI 团队的 sparse + training 延伸：Flex-DPE + FAN（Forwarding Adder Network）+ global NoC；任意 GEMM 形状 + 任意稀疏度；5.7× vs systolic、3× vs 稀疏加速器
* [SmartMem: Layout Transformation Elimination and Adaptation for Efficient DNN Execution on Mobile](smartmem-layout-transformation-elimination.md) - ASPLOS 2024 反向思路：编译期把 layout transformation 消除掉（不靠灵活 NoC）；4 类算子分类 + 2.5D 内存；2.8× vs DNNFusion、6.9× vs TVM、7.9× vs MNN
* [SpaDA: A Spatial Dataflow Architecture Programming Language](spada-spatial-dataflow-architecture.md) - 空间数据流语言 place/dataflow/compute + GT4Py→CSL 优化编译；WSE-2 14× 减码、collective 1.04× 手写 CSL、260 TFlop/s stencil、82× GEMV vs A100
* [SuperInfer: SLO-Aware Rotary Scheduling on Superchips](superinfer-slo-aware-rotary-scheduling.md) - UIUC SuperInfer — RotaSched + DuplexKV on GH200 NVLink-C2C; up to 74.7% higher TTFT SLO attainment under KV pressure vs PCIe offload stacks
* [TileLoom: Automatic Dataflow Planning for Tile-Based Languages](tileloom-automatic-dataflow-planning.md) - MLIR 编译框架：Triton/Helion → spatiotemporal dataflow planning + df 硬件模型；Tenstorrent Wormhole/Blackhole 上 FlashAttention ~2× TTNN、Mamba Scan 最高 27× unfused
* [TPU v4 Optically Reconfigurable](tpu-v4-optically-reconfigurable.md) - Jouppi et al. ISCA 2023 — TPU v4 pod OCS 可重构拓扑；4096-chip scale-up
* [Understanding Inference Scaling for LLMs](understanding-inference-scaling-for-llms.md) - Reasoning-centric LLM 推理系统瓶颈分析：Capacity Trap, Reasoning Cliff, DP→TP Transition, Prefill-Decode Divergence（8B-671B H200 实测）
* [Understanding Silent Data Corruptions in a Large Production CPU Population](silent-data-corruptions-production-cpu.md) - SOSP 2023 — 阿里云 >100 万 CPU、32 个月 SDC 实测：故障率 3.61‱；提出 Farron 优先测试 + 温控缓解
* [Venus: A Versatile Deep Neural Network Accelerator Architecture Design for Multiple Applications](venus-versatile-reconfigurable-accelerator.md) - DAC 2023 NoC fission/fusion 多 DNN 并行 serving：分布式 buffer + flexible NoC 按 workload 动态 morph；首个 runtime multi-tenancy 适配 layout 工作
* [Voxel: 3D-Stacked AI Chip Efficiency for LLM Inference](voxel-3d-stacked-ai-chip-llm-inference.md) - Voxel 编译器感知 3D AI 芯片仿真框架：LLM prefill/decode 软硬件协同探索，Graphcore IPU 验证误差 ≤6.8%
* [WaferLLM: Large Language Model Inference at Wafer Scale](waferllm-wafer-scale-llm-inference.md) - 首个晶圆级 LLM 推理系统：PLMR 设备模型 + MeshGEMM/MeshGEMV + KV shift；WSE-2 上 E2E 10–20× SGLang/A100 集群、MeshGEMV 606× 单 A100
* [Æthereal Network on Chip](aethereal-network-on-chip.md) - Philips Æthereal NoC（IEEE MDT 2005）— contention-free TDM 电路交换提供 GS；GS+BES 组合；分布式/集中编程；四种路由器面积对比
