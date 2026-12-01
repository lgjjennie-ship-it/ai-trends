---
layout: default
title: "Amazon Ergo: A fast, cost-effective open-weights model"
date: 2026-12-01T17:52:30Z
slug: 2026-12-01-amazon-ergo-a-fast-cost-effective-open-weights-model
source: hackernews
category: ai-community
ai_score: 8.0
tags: "open-weights, Amazon, AI-model, enterprise, performance"
---

# Amazon Ergo: A fast, cost-effective open-weights model

**链接**: https://www.aboutamazon.com/amazon-ergo

**作者**: mtw14

**发布时间**: 2026-12-01T17:52:30Z

**采集日期**: 2026-12-01


## AI 摘要

Amazon releases Amazon Ergo, a fast and cost-effective open-weights model designed for enterprise use.

## AI 评价

The content announces Amazon's release of an open-weights model, Amazon Ergo, which is fast and cost-effective, with high community engagement and insightful comments discussing its architecture, performance, and potential impact.


## 原文内容

<a href="https:&#x2F;&#x2F;techcrunch.com&#x2F;2026&#x2F;12&#x2F;01&#x2F;amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust&#x2F;" rel="nofollow">https:&#x2F;&#x2F;techcrunch.com&#x2F;2026&#x2F;12&#x2F;01&#x2F;amazon-releases-its-first-...</a><p><a href="https:&#x2F;&#x2F;huggingface.co&#x2F;Amazon-FMR&#x2F;Ergo" rel="nofollow">https:&#x2F;&#x2F;huggingface.co&#x2F;Amazon-FMR&#x2F;Ergo</a>, <a href="https:&#x2F;&#x2F;huggingface.co&#x2F;collections&#x2F;Amazon-FMR&#x2F;amazon-ergo" rel="nofollow">https:&#x2F;&#x2F;huggingface.co&#x2F;collections&#x2F;Amazon-FMR&#x2F;amazon-ergo</a>


--- Top Comments ---

[charm137]: Looking at its architecture on Huggingface, it&#x27;s such a...vanilla model! 8192 hidden dimensions, 262k vocab size, standard MoE and vanilla attention (iiuc). It&#x27;s like a Toyota Corolla! But given the performance, they must have done something great with the pre-training and post-training RL.

[A_D_E_P_T]: Very cheap.  Benchmarks look excellent (beating GLM 5.3 just about everywhere).  And the kicker: &gt;  Ergo runs at over 400 output tokens per second on Amazon Bedrock, where it is served on AWS Trainium3. That’s more than twice as fast as comparable models.  If it holds up, this could be very very useful.  I wonder when it&#x27;ll hit OpenCode.

[KronisLV]: Here’s hoping there will eventually be a Flash version too or something in the 35-125B range to compete with Qwen for local&#x2F;edge use cases too.

[simonw]: Pelicans for reasoning levels low, medium, high, xhigh, max:  https:&#x2F;&#x2F;tools.simonwillison.net&#x2F;markdown-svg-renderer?url=ht...  The reasoning effort doesn&#x27;t appear to map cleanly to how much time was taken and how many tokens were used:     reasoning_effort: low
  77 input, 12,689 output, reasoning_tokens 9,520
  Duration: 43s
  
  reasoning_effort: medium
  77 input, 14,386 output, reasoning_tokens 10,848
  Duration: 1m 38s
  
  reasoning_effort: high
  77 input, 14,308 ou...

[rpdillon]: &gt; Ergo is available on Amazon Bedrock at $1 per million input tokens, $0.03 per million cached input tokens, and $3 per million output tokens, at over 400 output tokens per second. Zero data retention: Amazon does not store your prompts or outputs, and never uses them to train models. Ergo runs on the AWS Nitro System with zero operator access. Deepseek v4.1 is 0.14&#x2F;0.28 at 1&#x2F;4 the speed and not nearly the strength. This is going to be useful!