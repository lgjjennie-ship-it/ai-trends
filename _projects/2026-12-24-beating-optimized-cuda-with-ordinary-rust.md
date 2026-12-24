---
layout: default
title: "Beating optimized CUDA with ordinary Rust"
date: 2026-12-23T16:29:20Z
slug: 2026-12-24-beating-optimized-cuda-with-ordinary-rust
source: hackernews
category: ai-community
ai_score: 8.0
tags: "Rust, CUDA, GPU Programming, Performance Optimization, Technical Deep-Dive"
---

# Beating optimized CUDA with ordinary Rust

**链接**: https://www.vectorware.com/blog/beating-cuda-with-ordinary-rust/

**作者**: solaarphunk

**发布时间**: 2026-12-23T16:29:20Z

**采集日期**: 2026-12-24


## AI 摘要

A blog post on how Rust code can outperform optimized CUDA, with community comments offering deep insights into the technical aspects and optimizations.

## AI 评价

The content discusses a significant technical achievement where Rust code surpasses optimized CUDA, indicating a high level of technical depth and potential impact. The community comments provide insightful discussions on the topic, further increasing the content's value.


## 原文内容


--- Top Comments ---

[JonChesterfield]: Main thing here is that they&#x27;re one of the few people to have noticed that a GPU warp _is_ a CPU vector unit, at which point all the programming makes way more sense than with the cuda &#x27;thread is a simt lane&#x27; model.

[shihab]: A high level rust code beating low-level CUDA piqued my interest. I don&#x27;t have access to author&#x27;s code, but to see how optimized the baseline cuda really is, I let Fable 5.2 loose on the codebase for 2-3 hours. It improved performance of CUDASW++ by 30% on the benchmark, matching and then surpassing the claimed advantage of the rust code. As an example, one optimization reduced the shared memory bank conflict by copying an accumulator array 4 times. It consistently improved perf by ...

[shermantanktop]: &gt;The advice for making a program fast on a modern CPU is well known: &gt; Use as many threads as possible. A modern CPU has dozens of cores. A program with fewer threads than cores leaves the rest idle. Fast programs split their work into enough independent pieces to keep every core busy. In my experience there&#x27;s a huge difference between having enough threads and &quot;as many threads as possible.&quot;  Too many and you get context switch thrash. Newbies often add threads at the sli...

[npalli]: From Claude, tried to see where C++ is --- I ported it to standard C++26 std::simd and ran both versions. They gave the same checksum (66468411924) and about the same speed: 5.0–5.2 s for C++ and 5.2–5.8 s for Rust. On SIMD, C++ is ahead on standardization. The Rust version needs #![feature(portable_simd)], so it&#x27;s nightly-only, while std::simd is in the C++26 standard.

[tikimcfee]: I can confirm this is quite true! I spent a lot of time writing CPU &lt;-&gt; GPU behavior verifications for highly parallel text layout and precise font behavior, and having both sides proved (a) the correctness of one to the other, and (b) gave you that &#x27;oracle&#x27; behavior where bad float math on say, an Apple Metal chipset, gave you results not reproducible on an NVidia card. Mojo, interestingly, was a big part of this, and I highly recommend it, as well as the incredibly useful Ra...