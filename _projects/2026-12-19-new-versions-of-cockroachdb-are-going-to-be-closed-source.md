---
layout: default
title: "New versions of CockroachDB are going to be closed source"
date: 2026-12-18T20:50:26Z
slug: 2026-12-19-new-versions-of-cockroachdb-are-going-to-be-closed-source
source: hackernews
category: ai-community
ai_score: 8.0
tags: "CockroachDB, Open Source, Database, Licensing, Cloudflare"
---

# New versions of CockroachDB are going to be closed source

**链接**: https://www.cockroachlabs.com/blog/source-code-protection/

**作者**: aghuang

**发布时间**: 2026-12-18T20:50:26Z

**采集日期**: 2026-12-19


## AI 摘要

CockroachDB is planning to release new versions as closed source, prompting community discussion and analysis.

## AI 评价

The content discusses a significant change in CockroachDB's licensing, which is important for the open-source community and businesses using the database. The discussion on Hacker News is active with 211 comments, indicating high community interest and engagement.


## 原文内容


--- Top Comments ---

[captn3m0]: 23.1.28[-1]  was the last Business Source release, that was re-licensed[1] as Apache-v2 in April 2026. Oxide&#x27;s fork is maintaining 22.1[2]. CloudFlare also maintains a private(?) fork[3,4]. Are there any others? [0]:  https:&#x2F;&#x2F;github.com&#x2F;cockroachdb&#x2F;cockroach&#x2F;releases&#x2F;tag&#x2F;v23.1....  [1]:  https:&#x2F;&#x2F;github.com&#x2F;cockroachdb&#x2F;cockroach&#x2F;blob&#x2F;v23.1.28&#x2F;licen...  [2]:  https:&#x2F;&#x2F;github.com&#x2F;oxidecomputer&#x2F;cockroach...

[knuckleheads]: What interesting timing! &quot;I am hiring engineers to work on Cloudflare’s fork of CockroachDB. This is a foundational service depended on by many products, including Durable Objects.&quot; Josh Howard, Engineering Manager for Cloudflare&#x27;s Durable Objects
 https:&#x2F;&#x2F;x.com&#x2F;ajoshhoward&#x2F;status&#x2F;2132900888310120794

[shin_lao]: Don&#x27;t overthink it: they are doing this because it&#x27;s better for their business.

[rednb]: For those looking for an open-source postgresql compatible distributed database, look into ydb (website ydb.tech). What i find very cool is that they feature  independently scalable storage and compute layers by just adding more nodes. The business model looks very sustainable as its championed by Yandex using an open-core business model. the paid layer is about enterprise features and support as far as i understand. They&#x27;ve built their whole business with it before open-sourcing it a co...

[kazinator]: AI can be used in the activity of reverse engineering compiled code (with goals like finding security bugs, how it works, or cloning it or whatever). This aspect of the calculus has no changed: closed source is a flavor of security through obscurity: praying that the system is effectively secure because it is blob of compiled code that is difficult to inspect for flaws. Under AI, security through obscurity is a weaker obstacle to bad actors than previously.