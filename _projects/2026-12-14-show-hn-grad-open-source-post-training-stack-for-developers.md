---
layout: default
title: "Show HN: Grad – open-source post-training stack for developers"
date: 2026-12-14T17:25:06Z
slug: 2026-12-14-show-hn-grad-open-source-post-training-stack-for-developers
source: hackernews
category: ai-community
ai_score: 8.0
tags: "AI/ML, Open Source, Post-Training, Machine Learning, Development Tools"
---

# Show HN: Grad – open-source post-training stack for developers

**链接**: https://github.com/gradiated/grad

**作者**: james_impliu

**发布时间**: 2026-12-14T17:25:06Z

**采集日期**: 2026-12-14


## AI 摘要

A new open-source post-training stack called Grad, developed for developers, shows promising results in anonymized LLM traces and sparks insightful community discussion.

## AI 评价

The content is highly relevant and interesting for developers working in AI/ML, showcasing a novel open-source post-training stack with promising results and engaging community discussion on its potential and challenges.


## 原文内容

for the last six months we&#x27;ve been training small open-weight models on anonymized llm traces from production environments, and they&#x27;ve been beating astra and fable on most narrowly scoped tasks we worked with.<p>we&#x27;d already been reviewing traces every week for the last 2 years to improve ai features that we built, but it felt odd that the models we were using in production weren&#x27;t learning from that experience and the whole process of training them felt awkward.<p>we had the data we needed to train a model, but when we actually tried to do it there were tons of papers we needed to read to get up to speed on post-training and a lot of the papers had great training results, but they just didn&#x27;t work at all on real production data.<p>personally, it also didn&#x27;t feel great that &lt;large model provider&gt; had all our traces, given they like to ship entire vertical products to replace their customers. we also wanted to reduce how much data is getting sent to frontier labs.<p>so we started building something to make that loop easier and our repo, Grad, is what came out of that. the idea is to make it as easy as possible for developers to train your own small models on production traces by using pre-configured training recipes that are tested on production data for things like model routers or custom decision models.<p>we were heavy users of decision models and started using them in production, but found untrained decision models didn&#x27;t perform better than random on some of our evals, because it&#x27;s hard to decide a task&#x27;s difficulty level without product specific context.<p>at first we were surprised by how well 500M–4B models did against frontier models on narrow tasks, but it makes sense: a model trained on thousands of previous production traces learns from experience, so it can do better with a lot less general intelligence.<p>this repo will let you post train your own models based on pre-existing imported trace data. it hasn&#x27;t got anything around data cleaning and evals yet (tell us if you need these, we&#x27;re curious!), but we felt it was already useful enough we should share here. there are plenty of rough edges, but it&#x27;s fully open-source and self-hostable if you want to try it on your own traces.


--- Top Comments ---

[zealous1]: This looks good, definitely going to be comparing it to what we are running internally where we have been getting some crazy speedups and perf gains recently (our internal stack works really well right now but it&#x27;s an absolute mess, so cool to see some open-source architectures here). What are your thoughts on mitigating post-training traps? Eval leakage and noisy judges nonobviously cook us a lot. It&#x27;s pretty easy to set these things up but hard to catch reward hacking...

[k11kirky]: How many traces do I need for this to be useful?

[alec2435]: what kind of infra is this meant for training on? given the models are so small could you train this on a local gpu then roll out to runpod&#x2F;vertex&#x2F;neocloud?

[Alexander9]: Looks very cool. Do you mean to compete with the likes of Tinker (training as a service, charged by GPU hours at markup) Or some new category entirely?

[nitishr]: I&#x27;m going to try this for our next run - so timely, thanks!