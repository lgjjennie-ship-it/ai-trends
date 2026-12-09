---
layout: default
title: "Anneal – Formal verification for Rust programs in Lean 4"
date: 2026-12-09T03:30:24Z
slug: 2026-12-09-anneal-formal-verification-for-rust-programs-in-lean-4
source: hackernews
category: ai-community
ai_score: 8.0
tags: "formal verification, Rust, Lean 4, software verification, programming tools"
---

# Anneal – Formal verification for Rust programs in Lean 4

**链接**: https://github.com/google/anneal

**作者**: droidjj

**发布时间**: 2026-12-09T03:30:24Z

**采集日期**: 2026-12-09


## AI 摘要

Anneal is a new tool for formal verification of Rust programs in Lean 4, with community interest in its potential applications and comparisons to other verification frameworks.

## AI 评价

The content discusses a significant tool for formal verification in Rust using Lean 4, with insightful community comments comparing it to other frameworks and discussing potential applications. The engagement and discussion quality are high.


## 原文内容


--- Top Comments ---

[joshlf_]: Hi, Anneal dev here! Thanks for all the love! This was earlier than we were planning on the grand reveal, but I guess the internet moves on its own schedule :)

[brandonpelfrey]: I&#x27;ve been exploring recently game decompilation not by byte matching (which is extremely difficult), but instead LLMs write programs which have provably equivalent return values, calls, and memory&#x2F;IO side effects. LLMs seem to be much more efficient in this space at producing matches. My procedure is to transform assembly instructions into &quot;C code&quot; which is ugly and matches one-to-one with the original assembly, which can be done automatically. Then there is a loop of edit...

[neprotivo]: That&#x27;s nice. I&#x27;m working on formal verification of SQL, and I currently have a sqlite proof-of-concept ( https:&#x2F;&#x2F;github.com&#x2F;vihren-dev&#x2F;belay ). It is also written in Lean 4. If you combine this with Anneal it means that one can write fully formally verified  stateful  Rust applications. Soon you will be able to write a formal specification of your business model and have your agent prove that the application implements this model. To get there we need formal mode...

[gr_norm]: I&#x27;ve been trying out Aeneas ( https:&#x2F;&#x2F;github.com&#x2F;AeneasVerif&#x2F;aeneas ), another Rust verification framework for Lean (and other proof assistants). Can anyone compare it to this project?

[Animats]: Nice. But &quot;In the current alpha, specifications live out-of-line in Lean modules (with an untrusted Rust-syntax lowering tool in tools&#x2F;anneal-spec&#x2F;); first-class inline Rust specification syntax is roadmap work.&quot;  I looked for the definition of the inline specification language, but can&#x27;t find one. That&#x27;s one of the key design issues. What does the programmer have to write? Entry and exit conditions? Loop invariants? Class invariants? (OK, struct invariants.) How...

--- From hackernews ---

--- Top Comments ---

[alibarber]: This is amazing work. But I am annoyed now. I did not know that &#x27;design and fabricate my own ASIC&#x27; would be a [maybe, still quite expensive] realistic achievement to add to my bucket list of &#x27;unnecessary technical hobby projects&#x27; until reading this excellent article.

[blutack]: This is amazing work. If anyone is looking for an open source (software) switch you can buy, RTLplayground has been for me a very reliable replacement for the firmware on cheap generic 2.5G switches available for very low cost from AliExpress&#x2F;Amazon. The Sodola&#x2F;KeepLinks etc. Even the unmanaged models can be flashed to managed (w&#x2F;web UI) if you have an spi eeprom programmer! 1:  https:&#x2F;&#x2F;github.com&#x2F;RTLPlayground&#x2F;firmware

[elevation]: This is exciting!  I wanted to make my own Ethernet switch once after observing VLAN isolation fail on a switch in my homelab after a few weeks of uptime.  Even though I would probably target a higher link speed for my own purposes, it is so neat to follow someone through the process!

[pocksuppet]: &gt; But unlike the dull black glob tops, wafer.space has opted for the rarer beautifully transparent epoxy, allowing you to directly see the chip bonded though the package. Is it susceptible to random resets caused by photo flashes? The Raspberry Pi 2 had this problem, and it was using properly packaged chips.