---
layout: default
title: "A 17 year old macOS bug"
date: 2026-12-20T18:11:16Z
slug: 2026-12-21-a-17-year-old-macos-bug
source: hackernews
category: ai-community
ai_score: 8.0
tags: "macOS, file system, bug, HFS, APFS"
---

# A 17 year old macOS bug

**链接**: https://blog.yossarian.net/2026/12/20/a-17-year-old-macos-bug

**作者**: todsacerdoti

**发布时间**: 2026-12-20T18:11:16Z

**采集日期**: 2026-12-21


## AI 摘要

A long-standing macOS bug related to file system compression is analyzed, with community comments offering technical discussions on the bug's implications and workarounds.

## AI 评价

The content discusses a significant macOS bug with deep technical insights and the comments provide diverse and insightful perspectives on the issue, enhancing its value.


## 原文内容


--- Top Comments ---

[lysium]: This was an interesting read, down to the internals of MacOS&#x27; file system. I think the bug is not so much in install(1) that tries to set the flag of an unmodified file, but the file system, that allows clearing the &#x27;compressed&#x27; flag without decompressing the file (or refusing to clear the flag).

[dutchvanderlind]: The sad part here is that Apple has left the resource-fork style HFS Compression method intact during the transition to APFS. Why they didn&#x27;t make it fully transparent is beyond me, especially when they went out of the way to make clonefiles (which do not play nicely with inline compression, as far as I&#x27;m aware).

[userbinator]: We then use install -C to copy that patched bundle back to &#x2F;etc&#x2F;ssl&#x2F;cert.pem  Is there any reason why a simple cp wouldn&#x27;t work? The goal is to edit a file and copy it back, which is precisely what cp will do on any sane Unix-like system, and presumably it has been tested far more. The workaround here looks even more complex.

[12_throw_away]: Wait, macos still has data forks and resource forks? Like, the things I messed with using ResEdit in System 7 like 30 years ago? What?

[kccqzy]: I remember this filesystem compression! Take a disk containing a Snow Leopard compressed file, plug in to a Leopard system. It shows zero size rather than garbage. It may be an intentional decision back then to reuse resource forks instead of introducing a completely new filesystem feature to achieve fully transparent compression but completely break compatibility with Leopard. (With the current design only compressed files break compatibility but compressed files come from the OS.)