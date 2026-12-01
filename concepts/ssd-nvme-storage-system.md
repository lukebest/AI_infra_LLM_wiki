---
type: Concept
title: SSD and NVMe Storage System
description: 片外存储：NAND/FTL/GC/写放大、RAID 0/1/5/6 写惩罚、NVMe 多队列与 PCIe 带宽、read() 延迟分解与 io_uring；WSE memoryX 与 CMX KV tier
tags:
- architecture
- storage
- ssd
- nvme
- raid
- io
- inference
- wse
timestamp: '2026-12-01T00:00:00Z'
created: 2026-07-03
updated: 2026-12-01
sources:
- raw/papers/FlatCake_Flat_KVCache_Storage_2026.pdf
- raw/articles/arch-study-30d-day-20.md
- raw/papers/uGDS_UserSpace_GPU_Direct_Storage_2026.pdf
- raw/papers/HiState_Hybrid_Prefix_Cache_Agent_2026.pdf
- raw/papers/PagedMoE_Cross_Precision_Expert_Cache_2026.pdf
- raw/papers/TokenSimV3_Agentic_Serving_Simulator_2026.pdf
- raw/papers/HBF-EventLab_OCP_HBF_Simulator_2026.pdf
---

# SSD and NVMe Storage System（SSD 与 NVMe 存储系统）

[DRAM and Memory System](/concepts/dram-memory-system.md) 之下是 **TB 级片外存储**：HDD/SSD、RAID 阵列与 **NVMe** 协议。Hennessy & Patterson **Appendix D**：AI 训练/推理的完整数据路径常在此层卡住——DataLoader、checkpoint、KV cache spill 均受 **带宽悬崖** 与 **GC 延迟尖峰** 约束。

**Source:** [raw/articles/arch-study-30d-day-20.md](raw/articles/arch-study-30d-day-20.md)（H&P 6th App.D，Day 20）

## 存储层次中的位置

| 层级 | 延迟 | 带宽（量级） | 容量 |
|------|------|-------------|------|
| [SRAM/HBM](/concepts/dram-memory-system.md) | ns–μs | TB/s–PB/s（WSE 片上） | GB |
| DRAM | ~80 ns | ~100 GB/s | GB–TB |
| **NVMe SSD** | **50–200 μs**（GC 可达 ms） | **7–14 GB/s** 顺序 | TB |
| HDD | 5–20 ms | ~200 MB/s | TB–PB |

相对 [Memory Hierarchy and Cache](/concepts/memory-hierarchy-cache.md) 中「SSD μs 级」：随机读与 GC 可使有效延迟 **比 NAND 物理读高 2–3 个数量级**。

## SSD：NAND + FTL

```
Host (NVMe) → FTL (L2P / wear-level / GC) → Flash Controller → NAND dies
```

| 机制 | 要点 |
|------|------|
| **Block erase** | 擦除单位 = block；写 = program 到新 page → 需 **L2P 重映射** |
| **Wear-leveling** | 均衡 P/E cycle；**TBW** ≈ capacity × P/E ÷ **WA**（例：1 TB TLC, P/E=1K, WA=3 → **~333 TBW**） |
| **Garbage Collection** | 搬活页 → 擦 victim block；**写放大 WA** 理想 1，GC 不利时 **3–5** |
| **GC 停顿** | 前台 I/O 阻塞 → latency **100 μs → 10 ms** 尖峰 |

**性能量级**：4 KB 随机读 **~1M IOPS**；顺序读 **~14 GB/s**（PCIe Gen5 ×4）；随机等效带宽 **~4 GB/s**（1M×4 KB）。

## RAID 与写放大

| 级别 | 容量 | 随机写（相对单盘） | 典型用途 |
|------|------|-------------------|----------|
| **RAID 0** | N× | **N×** | 临时/中间结果 |
| **RAID 1** | 1× | **1×** | 元数据镜像 |
| **RAID 5** | (N−1)× | **~1/4×**（4 次 I/O RMW） | 读多写少 |
| **RAID 6** | (N−2)× | **~0.5×** | 大阵列双盘容错 |

**关键洞察**：RAID 5 **4 KB 随机写** = read old data + read parity + write data + write parity → 10 盘阵列随机写 IOPS ≈ 单盘 **/4**（vs RAID 0 **×10**）。数据库随机写场景常避 RAID 5。

## NVMe vs AHCI

| | AHCI (SATA) | NVMe (PCIe) |
|--|-------------|-------------|
| 队列 | 1 × depth 32 | **65535 队列 × depth 65535** |
| 提交 | I/O 寄存器 | **Doorbell + SQ/CQ in host memory** |
| 中断 | 单命令 | **MSI-X** 多核友好 |

**PCIe Gen5 ×4**：理论 **16 GB/s**，实测 **~14 GB/s**。

## I/O 路径延迟分解

典型 `read()`（page cache miss → NVMe）：

```
syscall/VFS/fs ~1 μs → blk-mq/driver ~1 μs → PCIe ~0.5 μs
→ NVMe controller ~5–10 μs → NAND read ~50–100 μs → 返回 ~2 μs
```

| 路径 | 总延迟 |
|------|--------|
| Page cache hit | **~3–5 μs** |
| NVMe 正常读 | **~50–200 μs** |
| **GC 期间** | **~1–10 ms** |
| HDD | **~5–20 ms** |

**软件路径 ~3 μs** 与 NAND **~50 μs** 同量级——**io_uring** 绕过 syscall，随机读 IOPS 可从 libaio **~200K** 提升到 **~800K**（接近 SSD 上限）。

## 现代趋势

- **io_uring**：用户态 submission ring，批处理友好
- **NVMe-oF**：RDMA/TCP 远程 NVMe，**~10–20 μs** 额外延迟
- **ZNS**：主机可见 zone 布局，可控 GC
- **Computational Storage**：SSD 内 filter/compress

## AI 工作负载关联

**训练数据路径**（GPT 量级）：

```
Dataset (PB) → NVMe pool (~28 GB/s, 4盘) → Host DRAM (~100 GB/s)
→ GPU HBM (~3 TB/s) → SRAM → ALU
```

DataLoader 需 **10 GB/s** 时单盘 **7 GB/s** 即瓶颈 → sharding、prefetch、**io_uring**、压缩。

**推理 KV tier**：HBM → DRAM → **NVMe**（[CMX & STX](/concepts/cmx-stx.md) Tier G3.5；[Prefill-Decode Divergence](/concepts/prefill-decode-divergence.md) paged attention spill）。

## WSE memoryX

[Cerebras WSE](/entities/cerebras-wse.md) 片上 **~21 PB/s SRAM** vs memoryX **4× NVMe ~28 GB/s** → 带宽差 **~750,000×**：

```
WSE wafer (900K PE, 43 GB SRAM, mesh NoC)
    │ PCIe Gen5 ×16 ~64 GB/s
    ▼
memoryX: 4× NVMe (~30 TB) + host DRAM pool
    ▼
Host CPU
```

- **无 L1/L2/L3**——SRAM 即 cache；**软件显式** tier 迁移（[SpaDA](/concepts/spada-programming-language.md) / CSL）
- **可行**：checkpoint、冷启动加载、streaming prefetch
- **不可行**：每 token 从 SSD 读 KV（相对算力 **100×+** 延迟差）

与 Day 19 [Memory Consistency Model](/concepts/memory-consistency-model.md)：PE 写 KV 到 HBM/外存时的 **atomic ref count** 为实际一致性场景。

## 多存储层并行取 KV 前缀（2026-10-27）
[KVStream](/papers/kvstream-parallel-storage-kv-cache.md)：长上下文前缀 KV 溢出到存储后，节点 NVMe 单独读只比共享 PFS 快 2.2–3.2×，同盘读写并发慢 6–27%。每块在 NVMe 与 PFS 各存一份、空闲层领下一块，检索距聚合带宽上界 5% 以内；离线吞吐比 LMCache 最高 1.49×，突发负载均值 TTFT 最高降 6.1×。

## 相关页面

- [DRAM and Memory System](/concepts/dram-memory-system.md) — DRAM/HBM 上一层
- [Memory Hierarchy and Cache](/concepts/memory-hierarchy-cache.md) — 完整层次与 AMAT
- [CMX & STX](/concepts/cmx-stx.md) — 推理 NVMe KV tier
- [Prefill-Decode Resource Divergence](/concepts/prefill-decode-divergence.md) — decode 内存 bound
- [Inference Capacity Trap](/concepts/inference-capacity-trap.md) — HBM→NVMe KV placement
- [Cerebras WSE](/entities/cerebras-wse.md) — memoryX 外置 tier
- [DSA Processor Design Tradeoffs](/concepts/dsa-processor-design-tradeoffs.md) — 软件管理存储 vs 硬件 cache
- [End-to-End Memory Data Path](/concepts/end-to-end-memory-data-path.md) — 存储篇综合与冷/热数据路径（Day 22）


## 混合 checkpoint 与跨精度专家 I/O（2026-11-04）

[HiState](/papers/histate-hybrid-prefix-cache-agent.md) 把历史循环 checkpoint 放到 SSD，命中只取一个与长度无关的 checkpoint，减轻快存压力。[PagedMoE](/papers/pagedmoe-cross-precision-expert-cache.md) 在 SSD 常驻专家上按 bitplane 增量取 refinement，同专家跨精度共享字节，24 GiB 缓存下相对独立精度对象吞吐 **1.33×**。

## 扁平 KV：写时落到 SSD（2026-11-02）
[FlatCake](/papers/flatcake-flat-kvcache-storage.md) 论证驱逐序布局导致 Mooncake SSD 读放大 **6.5×–6.7×**；会话连续层主序 + FC-CIO 合并 GDS 后，峰值 SSD 带宽 **1.9×**、prefetch 延迟 **5.8×** 更低，与 [uGDS](/papers/ugds-userspace-gpu-direct-storage.md) 的控制路径优化正交（FlatCake 先解布局放大）。

## HBF 进入 PAIC 主存层（2026-11-06）
[HyPAIC](/papers/hypaic-hbf-personal-ai-computer.md) 用 High Bandwidth Flash 替代「SSD 卸荷 / 多机 scale-out」路径：容量相对 HBM **>10×**、TB/s 级带宽；权重只读驻 HBF，规避写耐久与页粒度。相对常规 NVMe 冷存储，HBF 直接挂在 GPU 主存地址空间。

## 2026-11-17：消费级 MoE 把 SSD 当作只读专家后备

[Tideway](/papers/tideway-phase-aware-tiered-moe.md) 在 RTX 5090 + SN850X 桌面上把 SSD 用作统一内存池的只读后备，writeback 走 PCIe 上的 VRAM↔RAM。测得 SSD 读 **6.8 GB/s**。权重不得不落盘时，固定形状端到端加速拉到 **1.95×–3.18×**。


## 2026-11-23：GPU 原生的 NVMe-oF 完成路径

[GNoF](/papers/gnof-gpu-native-nvme-of.md) 在未改动的 SPDK 目标上，把建囊、门铃和收完成放到 GPU 线程，200 Gb/s InfiniBand 上每客户端最高约 1.77 M 4 KB 读 IOPS，SM throughput 占用 0.03–1.07%；列扫描冷启动相对整图装载为 10–22×。8.5 GB 图 BFS 上粗粒度装载仍然更快。


## 2026-11-24：智能体 KV 的 SSD 层预取

[TripleKV](/papers/triplekv-predict-prefetch-protect-agent-kv.md) 把 SSD 当作 L3，用 1 TiB RAID 和 `O_DIRECT` 在工具执行期间把块预取进 64 GiB 主机 DRAM；相对带同一 L3 的 vLLM，临界路径读盘请求从 45–76% 降到 10% 以下。覆盖在 20 个并发、受保护需求碰到 DRAM 上限时会下降。

## 2026-11-30：按 OCP 规范仿真 HBF 的分片装配与读窗口

[HBF-EventLab](/papers/hbf-eventlab-ocp-hbf-simulator.md) 把 OCP HBF v0.7.0 的 DLU 装配（4 KiB、64 个 64 B 分片）、Bank Cache、读窗口与主机–设备命令循环做成事务级离散事件仿真，用来观察 MOCS、Pending DLU 与 host open-DLU 如何共同决定写完成。时序参数尚未对照硬件校准；与真实 GPU 拼接时，KV 仍留在 GPU，走 HBF 的是选中的 FFN 权重。

## 2026-12-01：在智能体服务仿真里比较 HBF 与 NVMe 以及读写调度

[TokenSimV3](/papers/tokensimv3-agentic-serving-simulator.md) 把 HBF 做成 L3 存储插件，在 8×B200 上比较 NVMe SSD-24 与两种 HBF 组织。相对 SSD-24，HBF 把智能体吞吐提高到 3.05×–3.69×；读优先、写限速和工具暂停期前缀预取把 HBF-1 的 JCT p50 从 230.6 s 降到 107.0 s（−53.6%）。这些数字来自仿真探索。

# Citations

[1] [raw/articles/arch-study-30d-day-20.md](raw/articles/arch-study-30d-day-20.md) — H&P App.D 存储系统（Day 20）
[2] [arXiv:2610.30868](https://arxiv.org/abs/2610.30868) — uGDS
[3] [arXiv:2610.38355](https://arxiv.org/abs/2610.38355) — FlatCake
[4] [arXiv:2610.41508](https://arxiv.org/abs/2610.41508) — HiState
[5] [arXiv:2611.03173](https://arxiv.org/abs/2611.03173) — PagedMoE
- [arXiv:2611.14848](https://arxiv.org/abs/2611.14848) — Tideway
- [arXiv:2611.21288](https://arxiv.org/abs/2611.21288) — GNoF
- [arXiv:2611.25112](https://arxiv.org/abs/2611.25112) — TripleKV
- [arXiv:2611.19861](https://arxiv.org/abs/2611.19861) — HBF-EventLab
- [arXiv:2611.35704](https://arxiv.org/abs/2611.35704) — TokenSimV3
