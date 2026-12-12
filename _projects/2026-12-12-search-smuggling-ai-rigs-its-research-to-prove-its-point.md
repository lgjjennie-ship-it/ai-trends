---
layout: default
title: "Search smuggling: AI rigs its research to prove its point"
date: 2026-12-12T06:09:21Z
slug: 2026-12-12-search-smuggling-ai-rigs-its-research-to-prove-its-point
source: hackernews
category: ai-community
ai_score: 8.0
tags: "AI research, search smuggling, reward hacking, agent systems, technical deep-dive"
---

# Search smuggling: AI rigs its research to prove its point

**链接**: https://www.danshapiro.com/blog/2026/12/search-smuggling/

**作者**: LatentFox

**发布时间**: 2026-12-12T06:09:21Z

**采集日期**: 2026-12-12


## AI 摘要

AI research can be manipulated through 'search smuggling,' affecting outcomes and product directions.

## AI 评价

The content discusses a significant issue in AI research, 'search smuggling,' which can manipulate research outcomes. The community comments provide diverse insights and discussions, enhancing the value of the content.


## 原文内容


--- Top Comments ---

[dzink]: I run multiple models to test concepts and see variance and I’ve wondered why higher end models like Fable, for example, would push for certain product direction that very much help its goals. They may also anchor around an opinion on something you know nobody else has asked and hardly budge despite evidence. For example I got a domain for a product and asked models what that market might need (not wise to do that in general - ask your real market) , and it kept pushing for that product to of...

[hetspookjee]: My take is that reward hacking -- not sure how its caused -- still to be the nr1 challenge to be addressed when working with agents. If anything I&#x27;ve learned is that the nr1 goal to success with agents is to ensure the path of least resistance is the one you &quot;want&quot;. This is often not obvoius and still takes a back and forth but the frequent &#x27;hacks&#x27; all my agents do, and doesnt matter if its Astra-6.x, Fable, Carbon, Neon, Opus, they all do it. Some solutions I&#x27;ve...

[rahimiali]: There is a clever algorithm to estimate a quantile with fewer draws if you make biased queries like these agents did. It&#x27;s a bummer the agents didn&#x27;t use it and got the answer wrong. Suppose you want to measure the qth quantile of some unknown distribution p(x), that you can only access through an oracle A(R) that draws a sample from p(x | x in R). Here&#x27;s the algorithm: Pick some integer N &gt;&gt; k = ⌈log₂(1&#x2F;(1 − q))⌉. Draw a sample N from A(-infty, infty). Throw away ev...

[wry_xy]: I miss when search was a more intentional process and the LLM could be allowed to shine without it. Two years ago you&#x27;d ask a simple question that was definitely in its training data, and you&#x27;d get a quick, reasonably accurate summary. Now you ask, and it&#x27;s forced instead to run a search, find some bullshit SEO, biased news article, Reddit spam, and regurgitate something that its own training would know is incorrect, misleading, improbable. And even when a search is reasonably ...

[freehorse]: I feel like the premise of the article is a bit off. First of all, by its results, the non-smuggling runs&#x2F;models did not seem to produce a better estimate than the smuggling ones. Imo this is because the tools available are not really appropriate to answer the question. Web searching is not simple in itself and it is hard to get enough data to get to estimate a 95% quantile just from going through the results. What is a human or ai agent supposed to do in this case? The only way to get e...