---
layout: default
title: "FP64 Is All You Want, INT8 Is All You Need, FP4/6/8 Is All You Have"
date: 2026-11-29T06:58:25Z
slug: 2026-11-29-fp64-is-all-you-want-int8-is-all-you-need-fp4-6-8-is-all-you-have
source: hackernews
category: ai-community
ai_score: 8.0
tags: "computational efficiency, data types, GPU performance, AI optimization, deep learning"
---

# FP64 Is All You Want, INT8 Is All You Need, FP4/6/8 Is All You Have

**链接**: https://arxiv.org/abs/2609.37693

**作者**: peter_d_sherman

**发布时间**: 2026-11-29T06:58:25Z

**采集日期**: 2026-11-29


## AI 摘要

The paper explores the efficiency of using FP64, INT8, and FP4/6/8 data types in computations, with community comments providing additional insights and discussions on GPU performance and optimization.

## AI 评价

The content discusses significant advancements in computational efficiency using different data types, with insightful community comments that add value by discussing technical details and potential optimizations.


## 原文内容


--- Top Comments ---

[nukanse]: It should be possible to replace a small tree of neurons with a smaller set of functions that back propagate more efficiently and are cheaper to calculate meanwhile using less ram&#x2F;cpu per computation. It&#x27;s not probable that our first shoot in the dark with neurons got the optimal math structure. Why would multiplication and addition be the only needed math, and not xor gates. Ai should be used to find that set of functions.

[adrian_b]: On modern NVIDIA GPUs, both consumer and datacenter, any software implementation of FP64 computations will be much faster than the hardware FP64, because the hardware has 1:64 FP64:FP32 throughput. Simple implementations of the FP64 operations with FP32 will result in a speed of up to 4 times greater than that of the hardware, for correct implementations that also implement the FP64 exponent range and the behaviors for special FP values. By using the GPU &quot;tensor&quot; units, higher speed...

[MWil]: B300 has worse INT8 performance than my RTX Pro 6000.  CUDA 13.4 cuBLAS already has Ozaki-II at 29.9 TFLOPS benchmark (just ran it personally).  However, that is clearly not optimized.  Should be able to do twice that since INT8 GEMM benchmarking shows me 59.1 TFLOPS. So would it make more sense for me to target the paper&#x27;s FP4&#x2F;FP6&#x2F;FP8 (maybe even the NVIDIA specific implementations) or would it make more sense for me to optimize the INT8 performance?  I&#x27;m not sure the ext...

[lucamark]: TL;DR: The problem is that modern AI GPUs  -e.g., NVIDIA&#x27;s Blackwell series - are fast at low-precision math (FP4, FP6, FP8, INT8) used for AI, but terrible at high-precision math (FP64) needed for scientific computing. So, they formulated a combinatorial optimization method to unify tricks that break down a single, high-precision FP64 matrix multiplication into many small, low-precision ones using modular arithmetic (the Chinese Remainder Theorem) and then reassemble the exact result. C...