---
layout: default
title: "Mixture-of-Loops Transformer"
date: 2026-12-20T22:37:03Z
slug: 2026-12-21-mixture-of-loops-transformer
source: hackernews
category: ai-community
ai_score: 8.0
tags: "transformer models, AI/ML, efficiency improvements, MoE transformers, arxiv research"
---

# Mixture-of-Loops Transformer

**链接**: https://arxiv.org/abs/2611.34923

**作者**: frozenseven

**发布时间**: 2026-12-20T22:37:03Z

**采集日期**: 2026-12-21


## AI 摘要

A new transformer model architecture, Mixture-of-Loops Transformer, achieves superior performance and efficiency over existing models like OLMo3.

## AI 评价

The content discusses a novel approach in transformer models with a mixture of loops, showing significant performance improvements and efficiency gains. The community discussion is insightful, with comments raising valid points about the methodology and implications.


## 原文内容


--- Top Comments ---

[augment_me]: Odd things IMO: 1) How is validation CE token efficiency (1.7x) a useful metric here? The whole premise of any looping is that you trade memory for compute, you loop the same memory and increase the amount of transforms on your token. Of course you will have more information&#x2F;learning&#x2F;token compared to a single pass. If you count in the extra FLOPS&#x2F;token we land closer to 1.13x 2) The perf comparison against OLMo3 is running decode at 1000ms (15ms&#x2F;token). With the model siz...

[frozenseven]: Code:  https:&#x2F;&#x2F;github.com&#x2F;hustvl&#x2F;MoLT

[SubiculumCode]: Is this just like the obvious? I mean, loop a transformer. Now loop a MoE transformer.
Or are there details that made such loops impractical a few years ago?

[taneq]: Please, sir, may I have a crumb of context? I mean yeah, looped + MoE, but could you maybe tell me  why  this is important and what the result was? Edit: From the second link you posted: In 400B-token pretraining, U-MoLT outperforms OLMo3 across 700M&#x2F;1.5B dense and 3B MoE models, achieving 1.7× validation cross-entropy (CE) token efficiency at 700M while improving 3B MoE 10-domain perplexity by 0.75 and 10-task accuracy by 2.1 percentage points. In 100B-token continued pretraining of Qwe...