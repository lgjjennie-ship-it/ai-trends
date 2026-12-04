---
layout: default
title: "Unmodified 748B DeepSeek-v4.1-Flash on one RTX 4090"
date: 2026-12-03T20:30:54Z
slug: 2026-12-04-unmodified-748b-deepseek-v4-1-flash-on-one-rtx-4090
source: hackernews
category: ai-community
ai_score: 8.0
tags: "DeepSeek, RTX 4090, AI, Inference Engine, Technical Achievement"
---

# Unmodified 748B DeepSeek-v4.1-Flash on one RTX 4090

**链接**: https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090

**作者**: bobbitybobob

**发布时间**: 2026-12-03T20:30:54Z

**采集日期**: 2026-12-04


## AI 摘要

A detailed report on running DeepSeek-v4.1-Flash on a single RTX 4090 with high community engagement and discussions on related optimizations.

## AI 评价

The content discusses a significant technical achievement in running DeepSeek-v4.1-Flash on a single RTX 4090, with high community engagement indicating its importance. The discussion includes insightful comments on optimizations and related projects.


## 原文内容


--- Top Comments ---

[proxysna]: RAM offloading pushed to the max via a 500G of ram? It&#x27;s cool sure, but would be cool to see some serious optimizations to NVMe offloading. It is much more likely scenario IMO. A more traditional setup i am running since a few weeks ago deepseek 4.1 at around 300 tok&#x2F;s with this. Exceptional stuff for medium sized teams.
 https:&#x2F;&#x2F;github.com&#x2F;sybil-solutions&#x2F;deepseek-v4.1-flash-4x-rt...

[PcChip]: I have a 32-core Epyc and 512GB DDR4 RAM, with two 3090&#x27;s and two 4090&#x27;s using a quantized deepseek 4.1 flash with project maya I&#x27;m only getting 40 Tok&#x2F;s decode very interested in trying their inference engine

[bz_bz_bz]: on one RTX 4090 and ~$20k worth of RAM*

[ngl999]: Somewhat related, there&#x27;s a PR sitting in the Maya repo that reportedly ran quantized DeepSeek on a single 7900XTX and a bunch of scrap Tesla T10s, with 64GB of DDR4, got 40 tps decode. Adding another 7900XTX bumped prefill apparently.  https:&#x2F;&#x2F;github.com&#x2F;mw00&#x2F;project-maya&#x2F;pull&#x2F;1468  EDIT: add link

[127]: Something like full fat Deepseek v4.1 Flash quality on RTX 4090 AND ONLY 128GB of RAM would be revolutionary.