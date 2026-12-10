---
layout: default
title: "Unpatched Critical Vulnerabilities in Orjson"
date: 2026-12-10T12:32:16Z
slug: 2026-12-10-unpatched-critical-vulnerabilities-in-orjson
source: hackernews
category: ai-community
ai_score: 9.0
tags: "JSON security, Or, critical vulnerabilities, software security, community discussion"
---

# Unpatched Critical Vulnerabilities in Orjson

**链接**: https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/

**作者**: ingve

**发布时间**: 2026-12-10T12:32:16Z

**采集日期**: 2026-12-10


## AI 摘要

A report on unpatched critical vulnerabilities in Or, a widely-used JSON library, with community comments emphasizing the importance of immediate action.

## AI 评价

The content discusses critical vulnerabilities in a widely-used JSON library, which is highly important for software security. The community discussion is insightful and highlights the urgency of the issue.


## 原文内容


--- Top Comments ---

[dguido]: For anyone asking why the maintainer won&#x27;t patch it: we don&#x27;t know. You can check the disclosure timeline at the bottom of the blog. MANY attempts were made. We always show up with comprehensive guidance, including patches, for all the bugs we find to make it easy. This project is directly used by 3,000 Python projects and indirectly by 17,000 more. It&#x27;s crucially important that this bug is fixed, which is why we&#x27;re recommending abandoning the library altogether for better...

[pelcg]: I feel like these security issues are going to get worse and it is non-stop patching.

[woodruffw]: These vulnerabilities are pretty bad, and I think their position (in a quotidian format like JSON) is unfortunately going to make a lot of people glaze over them. But this would be a mistake: if you run any kind of service that accepts any amount of untrusted JSON and parses it via `orjson`, you’re going to want to patch it ASAP. (FD: both a former employer and my current employer were involved in the reporting process here.)

[simonw]: https:&#x2F;&#x2F;github.com&#x2F;ijl&#x2F;orjson&#x2F;network&#x2F;dependents?dependent_t...  lists 229,846 Repositories and 5,217 Packages as known dependents according to GitHub&#x27;s data. That&#x27;s a lot.  https:&#x2F;&#x2F;gitranks.com&#x2F;package&#x2F;pypi&#x2F;orjson  shows the direct dependents with the most GitHub stars - AutoGPT and vLLM are on there.

[incognito124]: This happened a couple years ago:  https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=40591644

--- From hackernews ---

--- Top Comments ---

[neom]: This is the 4th (CVE-2025-20393, CVE-2026-76461, CVE-2026-76519) root level issue in the Cisco email products in less than a year.

[tmn007]: I visited Ironport back in the day prior to the Cisco acquisition. They had over a hundred people coding. Was a good product then - compared to alternatives. When I visited Cisco many years after the acquisition - they had 2-3 nominally assigned people working on it.

[cowlevel]: How do people find these big-ticket vulns? Are people scanning all software that exists? Or is the state of software so bad that no matter what you look at you&#x27;ll probably find a vuln? Even then how do they decide what to look at, I&#x27;ve never heard of most of these enterprise products. Are they using AI or fuzzing to speed up the process?