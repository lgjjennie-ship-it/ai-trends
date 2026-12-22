---
layout: default
title: "\"I can't give you that tokenizer\""
date: 2026-12-21T23:34:20Z
slug: 2026-12-22-i-can-t-give-you-that-tokenizer
source: hackernews
category: ai-community
ai_score: 8.0
tags: "AI/ML, Tokenization, Anthropic, LLMs, Research"
---

# "I can't give you that tokenizer"

**链接**: https://claude.ai/share/0d902ed2-54a7-4197-9558-4317fb8ca8b1

**作者**: ubutler

**发布时间**: 2026-12-21T23:34:20Z

**采集日期**: 2026-12-22


## AI 摘要

Anthropic announces plans to block work on LLM pretraining data, tokenizers, and other components, sparking discussions in the community.

## AI 评价

The content discusses a significant announcement from Anthropic about blocking work on LLM pretraining data, tokenizers, and other critical components, which is highly relevant to the AI/ML field. The community comments provide insightful discussions on the implications and current state of tokenization research, adding value to the content.


## 原文内容


--- Top Comments ---

[dantillberg]: Putting aside morals or whatever: as a software engineer I need tools that are reliable, but these stunts from Anthropic make it unreliable. For a long time, a popular complaint about LLMs was that they&#x27;re not deterministic (or I&#x27;d say: chaotic). That&#x27;s certainly a challenge to work with, but with time we can and have figured it out. Yes, the saw doesn&#x27;t make exactly the same cut every time, but we learn what sort of cut we can expect, and we adapt. We become one with the ...

[cschmidt]: I work on tokenization research as part of my job. I think the most interesting part of this announcement is that most tokenization research (mine included) hasn&#x27;t improved much over the BPE tokenizers everyone uses.  I wouldn&#x27;t say tokenization is a big compute multiplier they need to defend.  (We&#x27;re working on it, of course.) The one exception has been the Claude tokenizer, which isn&#x27;t open source like the rest. It isn&#x27;t BPE and is pretty non-standard.  Sander Land ...

[keybrd-intrrpt]: Yes, they said this outright &quot;Blocks with fallback. Starting with our next Opus model, we’ll block work on LLM pretraining data, tokenizers, model architectures, optimizers, and scaling, at all model sizes.&quot;  https:&#x2F;&#x2F;www.anthropic.com&#x2F;news&#x2F;expanding-safeguards-ai-resea...  Published Dec 18, 2026

[victor9000]: I posted this in a previous thread, but I hit similar problems working on a RAG app.  It&#x27;s completely ridiculous that a service provider is trying to tell you what you can and can&#x27;t code.

[jacquesm]: There was an SF story that was about a guy that could feel when he was discouraged. He figured out it was aliens steering humanity away from gaining more power. So he started to lean into the discouragement and found one invention after another. Eventually he succumbed under the pressure but not before delivering some kind of holy grail. Anthropic is giving you  very  strong hints here about where you may find real progress in LLM research and I can&#x27;t imagine that collectively they and t...