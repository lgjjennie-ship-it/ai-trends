---
layout: default
title: "Happy Eyeballs v3 in Firefox"
date: 2026-12-26T06:49:32Z
slug: 2026-12-26-happy-eyeballs-v3-in-firefox
source: hackernews
category: ai-community
ai_score: 8.0
tags: "Firefox, Networking, IPv6, Performance, IETF"
---

# Happy Eyeballs v3 in Firefox

**链接**: https://datatracker.ietf.org/meeting/125/materials/slides-125-happy-hev3-in-firefox-00

**作者**: doodlesdev

**发布时间**: 2026-12-26T06:49:32Z

**采集日期**: 2026-12-26


## AI 摘要

Firefox has enabled Happy Eyeballs v3, improving performance and robustness by attempting all connection options starting with the fastest.

## AI 评价

The content discusses a significant update to Firefox's networking stack with Happy Eyeballs v3, which improves performance and robustness. The discussion includes insightful comments from the author and other experts, enhancing the value of the information.


## 原文内容


--- Top Comments ---

[ericpruitt]: This is my first time hearing of &quot;Happy Eyeballs,&quot; so here&#x27;s Wikipedia snippet ( https:&#x2F;&#x2F;en.wikipedia.org&#x2F;wiki&#x2F;Happy_Eyeballs ) for anyone else in the same boat: &gt; Happy Eyeballs (also called Fast Fallback) is an algorithm published by the IETF that makes dual-stack applications (those that understand both IPv4 and IPv6) more responsive to users by attempting to connect using both IPv4 and IPv6 at the same time (preferring IPv6), thus minimizing IPv6 brok...

[mxinden]: Max here, author of the above, networking engineer at Mozilla working on Firefox&#x27;s networking stack. Since IETF 125 (March 2026) we have enabled Happy Eyeballs v3 on all of Firefox Desktop Release. Based on A&#x2F;B experiments, the feature improves First Contentful Paint at every percentile (-2.4% (-16 ms) at the median, -2.6% (-231 ms) at P99). But more importantly, Happy Eyeballs v3 makes Firefox more robust, now trying every connection option it knows of, starting with the fastest. E...

[mimasama]: The &quot;Connection Attempt Delay Test&quot; in the Happy Eyeballs Webtester link doesn&#x27;t seem to work properly. The IPv4 has an expired TLS cert.  https:&#x2F;&#x2F;www.happy-eyeballs.net&#x2F;tests&#x2F;connection-attempt-dela...

[megamasterbloc]: My  network.http.happy_eyeballs_enabled  string is true by default, is that due to a recent nightly update ?

[bordercontrol]: I made a library implementing Happy Eyeballs for Node.js. It&#x27;s a really well-designed specification. Pure beauty.  https:&#x2F;&#x2F;github.com&#x2F;ArminShupuk&#x2F;compliant-eyeballs  Node.js, on the other hand, implemented some patchy workaround to support multiple IP families. Instead of starting another connection attempt after 250 ms, it would kill the previous one. This caused issues across quite a few projects. They eventually raised the default timeout to 500 ms. Which is rather...