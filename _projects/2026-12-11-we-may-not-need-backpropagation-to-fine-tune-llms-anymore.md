---
layout: default
title: "We May Not Need Backpropagation to Fine-Tune LLMs Anymore"
date: 2026-12-11T17:12:56Z
slug: 2026-12-11-we-may-not-need-backpropagation-to-fine-tune-llms-anymore
source: hackernews
category: ai-community
ai_score: 8.0
tags: "LLMs, Machine Learning, Deep Learning, AI Research, Backpropagation"
---

# We May Not Need Backpropagation to Fine-Tune LLMs Anymore

**链接**: https://arxiv.org/abs/2509.24372

**作者**: mrkn1

**发布时间**: 2026-12-11T17:12:56Z

**采集日期**: 2026-12-11


## AI 摘要

A new method for fine-tuning LLMs without backpropagation is proposed, sparking discussion on its potential impact and feasibility.

## AI 评价

The content discusses a significant potential breakthrough in fine-tuning large language models without backpropagation, with insightful community comments that explore the implications and challenges of this approach.


## 原文内容


--- Top Comments ---

[itkovian_]: This seems very logical in agentic RL where the construction of the gradient is done via sampling anyway. The perturbation dimentionality is not a problem since you already have a model that has converged to ‘good idea space’. And it can explore there. Have always felt rl just doesn’t feel right way it’s currently done.

[Animats]: Interesting. They didn&#x27;t give the hardware requirements for their training runs, though. That would have been nice. If this works, the data center needs a lot less interconnect than back propagation training. There&#x27;s much less non-local data transfer. The ordinary interconnections of a data center would be enough. Distribution across multiple sites might work. Maybe even distribution over hundreds of thousands of consumer GPUs, running in background on desktops.

[anon291]: We&#x27;ve never needed it!

[janalsncm]: Neat idea. This probably won’t work for pretraining, but for fine tuning, the weights are already very close to the final values already. So just wiggle them around and hill  climb directly. From what I can see, this might actually require significantly less VRAM than back propagation, since you’re not storing an optimizer. If you can do f16 inference, you can fine tune, which has previously not been the case. The authors didn’t really explore the minimum number of parallel perturbations. See...

[anonymousd3vil]: Even if we take ML training setup with a RL and ES algorithm,  the RL algorithm need more cycles to reach the convergence. ES setup is just compute heavy but you can parallelise it.