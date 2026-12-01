---
type: Raw Source
title: "Tree Speculative Decoding with In-Call KV Repair on a Commercial Static-Graph NPU"
source_url: https://arxiv.org/abs/2611.35587
pdf: Tree_Speculative_Decoding_Static_Graph_NPU_2026.pdf
retrieved: 2026-12-01
ingested: 2026-12-01
org: Korea University
venue: preprint
---

# Abstract (verbatim gist, arXiv:2611.35587)

Tree speculative decoding verifies many draft branches in one target call, but common implementations assume dynamic query shapes and direct control over the KV cache. Static-graph NPUs offer neither: each compiled graph fixes its query length, and the runtime owns the physical KV layout. We propose a tree verifier for this setting that packs repair rows and tree rows into one fixed 32-row call. Per-token rotary tables and an ancestor mask express the tree, and an exact-watermark rule re-scores accepted tokens whose KV is out of canonical order inside the next call, so no separate cache-movement call is needed. On the Rebellions ATOM+ NPU with the DFlash drafter, removing chunk-boundary replay first raises the linear baseline from 59.3 to 92.3 tokens/s. In a pre-specified study on 120 GSM8K questions, the tree verifier with a grouped 32-row projection head beats the fastest linear baseline by 12.2% on Qwen3-4B (95% CI 10.7–13.8%) and by 13.2% on Qwen3-8B (CI 12.1–14.4%), and it cuts board energy per token by 10.0% and 11.1%. Changing the compiled verification shape also changes floating-point outputs on 55 of 120 questions for 4B and 9 for 8B, and a matched-prefix diagnostic traces the one lost 4B answer to the query-shape change alone.

# Excerpts / key facts

- Authors: Sungwon Woo、Seyeon Kim。高丽大学。arXiv:2611.35587，cs.DC，v1 2026-11-26，preprint。ATOM+（RBLN-CA22），SDK 0.10.2；产品简介 32 TFLOPS FP16、256 GB/s。
- 去回放：R16 59.31 → D16 92.29 token/s（+55.6%），同一编译图、60 条提示上输出相同。
- 确认（120 GSM8K × 3 进程）：4B T32-H32 106.24 vs D16-H16 94.71 token/s（+12.2%），0.531 vs 0.590 J/token（−10.0%），正确 103 vs 104；8B 89.56 vs 79.11（+13.2%），1.507 vs 1.694 J（−11.1%），正确 105 vs 104。
- 输出变化 55/120（4B）与 9/120（8B）。编译 16/32 行图需绕过研究封装中的形状检查，不是开箱配置。
