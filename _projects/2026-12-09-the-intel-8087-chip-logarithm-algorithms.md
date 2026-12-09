---
layout: default
title: "The Intel 8087 chip: logarithm algorithms"
date: 2026-12-09T06:28:47Z
slug: 2026-12-09-the-intel-8087-chip-logarithm-algorithms
source: hackernews
category: ai-community
ai_score: 8.0
tags: "Intel 8087, microcode, logarithm algorithms, hardware history, computing"
---

# The Intel 8087 chip: logarithm algorithms

**链接**: http://www.righto.com/2026/12/intel-8087-logarithm-microcode.html

**作者**: signa11

**发布时间**: 2026-12-09T06:28:47Z

**采集日期**: 2026-12-09


## AI 摘要

An analysis of the Intel 8087 chip's logarithm algorithms and its historical significance.

## AI 评价

The content discusses a historically significant chip and its algorithms, which is of high interest to those in the field. The community comments provide additional context and insights, enhancing the value of the post.


## 原文内容


--- Top Comments ---

[JdeBP]: If the Wikipedia people try to put it back in, M. Shirriff, wave Knuth at them.  TACP volume 1 chapter 1 presents the algorithm in an exercise and says that the idea &quot;goes back in essence to Henry Briggs&quot;. See also Linhardt and Miller&#x27;s paper in the June 1969  RCA Review : *  https:&#x2F;&#x2F;worldradiohistory.com&#x2F;ARCHIVE-RCA&#x2F;RCA-Review&#x2F;RCA-Rev...

[OliviaRotherham]: Love this. How long does one of these take you, from the die photos to the finished write-up? It&#x27;s hard to imagine tracing microcode by eye.

[kens]: Author here for your 8087 questions...

[librasteve]: I’m very impressed with this series of teardowns. It brings back memories of my time at Weitek, on the 3032 I don’t think we bothered with transcendentals (we let the compiler folk do that), but despite that being focused on single cycle deep pipeline mac operations, there was iirc a microcode path for divide. The main use case was 3d rendering and fast divide is important for that.

[georgiecasey]: I was curious how you decompiled (disassembled? seen?!) the ROM to the microcode. Gemini tells me it&#x27;s from visually inspecting the transistors themselves. My God