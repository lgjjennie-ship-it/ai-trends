---
layout: default
title: "Show HN: Weavon, 99.93% Pandoc in 9.3 MB of Rust, 15-50x faster, PDF without TeX"
date: 2026-12-04T16:03:19Z
slug: 2026-12-05-show-hn-weavon-99-93-pandoc-in-9-3-mb-of-rust-15-50x-faster-pdf-without-tex
source: hackernews
category: ai-community
ai_score: 9.0
tags: "Rust, Pandoc, PDF, Performance"
---

# Show HN: Weavon, 99.93% Pandoc in 9.3 MB of Rust, 15-50x faster, PDF without TeX

**链接**: https://github.com/weavon/weavon

**作者**: deyvium

**发布时间**: 2026-12-04T16:03:19Z

**采集日期**: 2026-12-05


## AI 摘要

Weavon is a fast, lightweight Rust-based replacement for Pandoc that produces PDFs without requiring TeX Live.

## AI 评价

The content is highly significant due to its technical depth and potential impact on the field. The community discussion is insightful, with diverse viewpoints on the implications of the project.


## 原文内容

Hi HN, I built Weavon, a drop-in Pandoc 3.13 replacement written in safe Rust.<p>Pandoc ships as a 195 MB binary, and producing PDFs usually requires installing gigabytes of TeX Live. Weavon is a single 9.3 MB stripped binary on macOS ARM64 with no runtime dependencies beyond libSystem. It supports all 52 Pandoc 3.13 input formats and 77 output formats, including Lua 5.4.8, LPeg, citeproc, and 194 syntax highlighting languages. Across 65,937 Pandoc 3.13 baseline tests, Weavon matches 65,891 units, or 99.93%, and the remaining 46 differ on purpose. On 1 MB benchmarks on Apple Silicon, it runs 15.3x to 49.7x faster than Pandoc 3.13 with 5.6x to 19.2x lower peak memory.<p>Beyond drop-in Pandoc mode, v0.2.0 includes a pure-Rust embedded PDF engine with Unicode font subsetting, TeX math, SVG rendering, and PDF&#x2F;A and PDF&#x2F;UA tags so you don&#x27;t need TeX Live. It also adds lossless DOCX and PPTX round-trips, sandboxed WebAssembly filters, built-in LSP and MCP servers, live preview, a git diff driver for Office and PDF files, and Python and Node bindings.<p>You can test it locally in your browser at <a href="https:&#x2F;&#x2F;weavon.org&#x2F;playground" rel="nofollow">https:&#x2F;&#x2F;weavon.org&#x2F;playground</a> or install the CLI with `curl -fsSL <a href="https:&#x2F;&#x2F;weavon.org&#x2F;install.sh" rel="nofollow">https:&#x2F;&#x2F;weavon.org&#x2F;install.sh</a> | sh`. Benchmarks and docs are at <a href="https:&#x2F;&#x2F;weavon.org" rel="nofollow">https:&#x2F;&#x2F;weavon.org</a>.


--- Top Comments ---

[loufe]: Completely besides the point, but, man, the author&#x27;s personal website is one of the coolest personal website&#x27;s I&#x27;ve ever seen. This sort of thing can be tacky, but the implementation is clean and performant. Check the &quot;full site&quot; button if curious.  https:&#x2F;&#x2F;dvgyl.com&#x2F;

[zmmmmm]: It definitely seems like a huge challenge to the GPL that people can do this. It will raise some significant questions eventually I think. GPL seems to have been successful in an empirical sense in that a lot of GPL projects exist and are highly used. Did that happen  because  of the GPL?  If we believe that, are we losing something valuable by obviating it? To the extent that all GPL facilitated was protection of the intellectual effort in writing code, you can argue that we aren&#x27;t losi...

[hmokiguess]: Mixed feelings here, I think a faster pandoc in rust is probably a good idea but the pandoc author is such an incredible contributor and pandoc is maybe one of the few really amazing Haskell repos out there. I feel like I rather stick with the OG, support the maintainer, and enjoy a bit of Haskell in the wild!

[riedel]: While really impressive, useful, and fast, I wonder why you chose to remove GPL. Pandoc works IMHO perfectly in many systems because linking is hardly needed. I personally find &quot;clean-room&quot; rewrites of GPLed software ethically borderline—it basically shows the non-enforceability of software licenses in the age of LLMs. Still, making this point often seems plainly unnecessary to me, at least if one believes a tiny bit in the ideals of free software.

[kleinicke]: I know that latex is super slow and annoying. For a while now there is typst:  https:&#x2F;&#x2F;typst.app 
Which is basically a faster version of latex with an easier syntax.
Is your approach faster&#x2F;more convenient than typst?

--- From google_news ---
<a href="https://news.google.com/rss/articles/CBMiSEFVX3lxTE5rQnZSVGRRN2NjbThZbklleW9tUnEyaDg3a3Bnclg5c1EwcG5YckVtZWpQSjY2VGNlYVg3ZzhWelluTG44bkN0LQ?oc=5" target="_blank">Rust完蛋了？Claude 5行纯安全代码捅穿编译器，作者元老紧急下场辟谣</a>&nbsp;&nbsp;<font color="#6f6f6f">智源社区</font>