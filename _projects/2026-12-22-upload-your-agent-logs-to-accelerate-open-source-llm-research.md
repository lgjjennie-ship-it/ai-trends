---
layout: default
title: "Upload your agent logs to accelerate open-source LLM research"
date: 2026-12-21T19:52:37Z
slug: 2026-12-22-upload-your-agent-logs-to-accelerate-open-source-llm-research
source: hackernews
category: ai-community
ai_score: 8.0
tags: "open-source LLM, agent logs, research, community discussion, AI/ML"
---

# Upload your agent logs to accelerate open-source LLM research

**链接**: https://commontraces.org/

**作者**: MonLiH

**发布时间**: 2026-12-21T19:52:37Z

**采集日期**: 2026-12-22


## AI 摘要

The article encourages sharing agent logs to accelerate open-source LLM research, with community comments discussing the benefits and challenges of this approach.

## AI 评价

The content is highly relevant to open-source LLM research and includes insightful community comments that discuss the value and challenges of sharing agent logs. The engagement signals indicate significant community interest.


## 原文内容

See also <a href="https:&#x2F;&#x2F;www.jonat.li&#x2F;writing&#x2F;share-your-traces" rel="nofollow">https:&#x2F;&#x2F;www.jonat.li&#x2F;writing&#x2F;share-your-traces</a>


--- Top Comments ---

[jrflo]: I don&#x27;t think closed models actually show you the &quot;real&quot; reasoning traces anymore. They&#x27;ll occasionally summarize for you what their thought process is on a long running task, but to my understanding the real advantage from distillation comes from using the literal token-by-token output.

[gekoxyz]: I see two problems with this, that in the end boils down to just one problem: - most of user data is worthless (I don&#x27;t think the training could benefit from me asking stupid questions) - if the data isn&#x27;t worthless probably it&#x27;s sensitive data (if I don&#x27;t ask stupid questions I&#x27;m doing something for my job or for other things that probably I don&#x27;t want or I can&#x27;t make public)

[woctordho]: As in the neighbor post, one thing I&#x27;d add: Preserve all the encrypted thinking traces. Even without hypothetical cryptology groundbreak in near future, there are plenty of ways to replay and decrypt them today. Even without decrypting them, the length of encrypted thinking trace is a useful signal in RL.

[lxe]: I&#x27;ve been doing a lot of inference optimization hill climbing lately along with a massive enthusiast and professional community, And what I&#x27;ve noticed is that pretty much everybody is repeating the same exact steps. Even when traces only contain reasoning summaries, you can still post-process them and derive methods and conclusions that would allow a model to quickly use that post-processed corpus to essentially bootstrap and shortcut its own reasoning. I started collecting these an...

[joeyagreco]: &gt; I don&#x27;t think Anthropic is obligated to allow every use Do you think Google Chrome should load any website that could lead to users utilizing their competition? Downloading Firefox, browsing Instagram or Facebook, or using another search engine?