---
layout: default
title: "Show HN: 107.9 tok/s on one RTX 3090 with Mistral 5 Nano (95B)"
date: 2026-12-18T19:57:18Z
slug: 2026-12-19-show-hn-107-9-tok-s-on-one-rtx-3090-with-mistral-5-nano-95b
source: hackernews
category: ai-community
ai_score: 8.0
tags: "Mistral 5 Nano, RTX 3090, AI performance, token generation, community benchmarks"
---

# Show HN: 107.9 tok/s on one RTX 3090 with Mistral 5 Nano (95B)

**链接**: https://github.com/V3sr/chonk.cpp

**作者**: V3sr

**发布时间**: 2026-12-18T19:57:18Z

**采集日期**: 2026-12-19


## AI 摘要

A user shares a benchmark of Mistral 5 Nano achieving 107.9 tokens per second on an RTX 3090, sparking community discussion on its performance and usability.

## AI 评价

The content discusses a significant performance improvement on an RTX 3090 using Mistral 5 Nano, with insightful community comments on the model's potential and limitations. The high engagement and quality of discussion further validate its importance.


## 原文内容


--- Top Comments ---

[V3sr]: I pushed v1.1. At 32K on my 3090, prefill went from 412.51 to 1,625.37 tok&#x2F;s and decode from 67.63 to 79.33 tok&#x2F;s.
Both runs used Q8_0 and MTP-2. The prompt repeats a paragraph and a Python function with changing record numbers.
On Q6_K I got 1,605 tok&#x2F;s for 4K of mixed prose cycling through 12 paragraphs.
 https:&#x2F;&#x2F;github.com&#x2F;V3sr&#x2F;chonk.cpp

[kouunji]: This model has made the Strix halo suddenly shine - massive context, 2k prefill and 70-140 generation…it’s an actually useful and usable option. Token speed drops like crazy with multiple slots, but if you’re not doing much parallel it’s quite good.

[Tepix]: Note that this isn’t running the unmodified weights. It’s using a version by the author. Be careful out there. It’s trivial to backdoor models.

[matsz]: I wonder if this would work on Linux as well. Great achievement though. UPDATE: Got it to run on my 4090, getting 70 tokens&#x2F;sec; need to tweak it more probably.

[xrd]: I&#x27;ve been using Qwen3.8 and Inkling-2-Mini(Q4) and feeling like they offer good coding experience within my 24GB VRAM budget. But, they definitely get far fewer tg&#x2F;s than this! Is Mistral 5 Nano worth trying? According to benchmarks it offers vision multimedia projection support and offloading MoE to system RAM, so this looks really interesting, but I wonder what real world experience is like?