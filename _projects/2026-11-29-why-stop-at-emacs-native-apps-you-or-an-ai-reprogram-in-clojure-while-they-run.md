---
layout: default
title: "Why stop at Emacs? Native apps you or an AI reprogram in Clojure while they run"
date: 2026-11-28T14:09:39Z
slug: 2026-11-29-why-stop-at-emacs-native-apps-you-or-an-ai-reprogram-in-clojure-while-they-run
source: hackernews
category: ai-community
ai_score: 8.0
tags: "Clojure, AI, Reprogramming, Native Apps, Software Engineering"
---

# Why stop at Emacs? Native apps you or an AI reprogram in Clojure while they run

**链接**: https://github.com/RiccardoSottini/AffrescoUI

**作者**: RiccardoSottini

**发布时间**: 2026-11-28T14:09:39Z

**采集日期**: 2026-11-29


## AI 摘要

A discussion on reprogramming native apps in Clojure while they run, with community insights on the feasibility and potential applications of this approach.

## AI 评价

The content discusses a novel approach to reprogramming native apps in Clojure while they run, which is highly relevant to software engineering and AI. The community comments are insightful and show diverse viewpoints, further increasing the content's value.


## 原文内容


--- Top Comments ---

[gavinray]: We&#x27;ve come full circle back to Smalltalk Application environments like Smalltalk that can modify themselves on the fly while running always seemed uniquely suited to AI, I&#x27;ve thought

[whacked_new]: I&#x27;m a clojure fan so you have my attention. I also use bb ( https:&#x2F;&#x2F;getbb.app&#x2F; ) for almost the exact same use case. I tried glamorous toolkit (smalltalk) and found bb to just give a smoother experience. No data, but I suspect the mere fact that it uses TypeScript makes agents more effective working with bb. The untyped, macro-full code like  https:&#x2F;&#x2F;github.com&#x2F;RiccardoSottini&#x2F;AffrescoUI&#x2F;blob&#x2F;master&#x2F;ex...  gives me pause. It seems like it...

[jm4]: Super cool! I&#x27;ve been working on something similar - at least the part where an agent modifies a running system. Mine is a web-based data platform and reporting tool. It allows for pages, forms, reports, and charts and you get to see a live draft of what the agent builds before it becomes part of the application. There&#x27;s version history and rollbacks on everything the agent does. Like your system, it all happens without a restart. The big difference is my system doesn&#x27;t allow t...

[koe123]: Has anyone made a AI coding harness that uses lisp to essentially morph into any software under the sun? Quite a compelling idea I feel

[kamk3]: Shoutout to Sema Lisp for a similar concept:  https:&#x2F;&#x2F;sema-lang.com&#x2F;  Not entirely similar, more of a &quot;language you use LLMs in&quot; rather than &quot;a language LLMs use&quot;, but it does have a WIP MCP server for letting LLMs modify a running program. I love this project, I&#x27;m using it in my custom harness. And even then, I&#x27;m probably going to keep embedding this in any Rust project I make now just because it&#x27;s genuinely just the best embeddable Lisp for ...