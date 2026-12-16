---
layout: default
title: "Fibmalloc, the new fastest general-purpose memory allocator"
date: 2026-12-15T17:26:23Z
slug: 2026-12-16-fibmalloc-the-new-fastest-general-purpose-memory-allocator
source: hackernews
category: ai-community
ai_score: 8.0
tags: "memory allocator, performance, C, computing, systems research"
---

# Fibmalloc, the new fastest general-purpose memory allocator

**链接**: https://github.com/rfgplk/fibmalloc

**作者**: rfgplk

**发布时间**: 2026-12-15T17:26:23Z

**采集日期**: 2026-12-16


## AI 摘要

Fibmalloc is introduced as a new, fast general-purpose memory allocator with community interest in its performance and comparisons to existing allocators.

## AI 评价

The content announces a new memory allocator with potential high performance, and the community comments provide insightful discussions on its implications and comparisons with other allocators, indicating significant relevance and engagement.


## 原文内容


--- Top Comments ---

[gopalv]: &quot;fast&quot; always comes at the cost of fragmentation, when you split a block you found quickly instead of looking for a better sized block elsewhere. But on the other hand, fragmentation is not an issue for short-lived alloc&#x2F;free cycles, which is where you need a fast alloc. For the author, what would be great would be to publish a wastage % at a block size and run it past a distribution of alloc sizes you&#x27;re optimized to. There&#x27;s a particular shape each allocator does re...

[herf]: TCMalloc benchmark is faster 13&#x2F;18 times - explain what you mean by 50-90% faster?

[mahboi]: &quot;for game engines, servers and compute workers with predictable memory demand&quot; This reminds me of the time we had some research project&#x27;s C code with such bad malloc patterns that I wrote a custom malloc specifically optimized for that use case. But this one is way more general.

[adzm]: Was just benchmarking some things with various allocators, and mimalloc kept coming on top, especially for long-running service that needs minimal extra memory overhead. Will be interesting to give this a shot.

[oxxoxoxooo]: Very nice!
PS: Perhaps you could also try to compare it against rpmalloc [1]. [1]  https:&#x2F;&#x2F;github.com&#x2F;mjansson&#x2F;rpmalloc