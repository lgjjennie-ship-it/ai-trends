---
layout: default
title: "Nvdriver is a clean-room, open-source Rust Linux kernel driver for Nvidia GPUs"
date: 2026-11-30T12:24:47Z
slug: 2026-11-30-nvdriver-is-a-clean-room-open-source-rust-linux-kernel-driver-for-nvidia-gpus
source: hackernews
category: ai-community
ai_score: 8.0
tags: "GPU drivers, open-source, Rust, Linux kernel, Nvidia"
---

# Nvdriver is a clean-room, open-source Rust Linux kernel driver for Nvidia GPUs

**链接**: https://github.com/QuixiAI/nvdriver

**作者**: rreyes1979

**发布时间**: 2026-11-30T12:24:47Z

**采集日期**: 2026-11-30


## AI 摘要

Nvdriver is an open-source Rust Linux kernel driver for Nvidia GPUs, aiming to provide a clean-room re-implementation.

## AI 评价

The content is highly relevant to the field of software engineering, particularly for those interested in GPU drivers and open-source projects. The community discussion is insightful, with questions and comments that delve into the technical aspects and implications of the project.


## 原文内容


--- Top Comments ---

[diydsp]: Having worked briefly on GPU drivers (amd ex-ati) I&#x27;m curious how this can be done.  There were myriad details inside that code that related directly to particular controls deep in the basics (micro cache enables, chicken bits, N-1 toggles, memory access radices, etc).  Many of them were set once, not dynamically.  And clearly not documented anywhere outside HQ.  And almost none had a visible effect...until a long chain of operations caused a fantastic crash, or trivial one.  Experienced...

[mattr03]: Genuine question: how can you claim your code is a clean-room re-implementation when you&#x27;re using LLMs?

[mootothemax]: All of my Christmases have come at once! A while back I built up a 4u supermicro system with 8x GV100 32GB cards in it, plus a bunch of power, RAM and disk. It is the single noisiest server I&#x27;ve ever encountered. Even by server standards, it sounds  monsterous , and I feel sorry for my neighbours sitting inside  other buildings  when it&#x27;s first starting up. Noise aside, it&#x27;s been an absolute blast to test and experiment with, but the GV100 limitations have been extremely painfu...

[faldore]: Eric Hartford (QuixiAI) here, author of nvdriver.  Happy to answer any questions.

[ttul]: Frontier LLMs are extremely good at hill-climbing tasks like this, where the outcome is fully measurable (e.g. full parity with an existing kernel module’s behavior and interface). For the last week, I’ve had a swarm of agents working on a new Rust back-end for T3 Code. It reached full parity quite rapidly and the last ten days have been spent finishing off the edge cases that are encountered rarely in real use. The Rust version loads 22x faster, uses 11x less RAM, and blows away the Typescri...