---
layout: default
title: "I built an LLM where Gemini 4 wrote the initial weights as code (97% of bytes)"
date: 2026-11-30T13:00:19Z
slug: 2026-11-30-i-built-an-llm-where-gemini-4-wrote-the-initial-weights-as-code-97-of-bytes
source: hackernews
category: ai-community
ai_score: 8.0
tags: "LLM, AI, Machine Learning, Code Generation, Neural Networks"
---

# I built an LLM where Gemini 4 wrote the initial weights as code (97% of bytes)

**链接**: https://weights-as-code.pages.dev/

**作者**: umjunsik132

**发布时间**: 2026-11-30T13:00:19Z

**采集日期**: 2026-11-30


## AI 摘要

An LLM is created where Gemini 4 writes the initial weights as code, achieving 97% of the bytes.

## AI 评价

The content discusses a groundbreaking approach to initializing LLM weights using code, which is highly relevant to AI/ML and has sparked insightful community discussion. The engagement and quality of comments add to its importance.


## 原文内容


--- Top Comments ---

[riverdweller]: I tried using Fable 5.1 a few weeks ago to craft a neural network (that simulated a much more expensive financial risk calculation engine that executes large numbers of Monte Carlo simulations). It came up with a network that agreed with the simulation around 98% of the time. But the resulting network couldn&#x27;t then be used as a starting point for further &quot;traditional&quot; training through gradient descent; it was far too sensitive. It turned out that instead of using weights with s...

[manbitesdog]: This is called a Gödel Machine: a program that rewritews itself whenever it can prove the rewrite will do better. I remember reading about this on 2017 with the name Hypernetworks, a network that outputs the weights of another. With the current generation, it seems like a good timing for this approach to work.

[djoldman]: At inference, you need 8GB of table data in addition to the ~103 million parameter model.

[benob]: I don&#x27;t see how this relates to WSP. The agent wrote a program to extract statistics and trained a model on top of it. Besides, the comparison at same number of trainable parameters forgets the many non-trainable parameters. Equal memory&#x2F;disk space would be more appropriate.

[mycall]: Somehow reminds me of code = data in a lispy way.