---
layout: default
title: "Redis confirms GitHub breach: Hijacked accounts hit signing key"
date: 2026-12-18T20:56:56Z
slug: 2026-12-19-redis-confirms-github-breach-hijacked-accounts-hit-signing-key
source: hackernews
category: ai-community
ai_score: 8.0
tags: "security, GitHub, Redis, CI/CD, software supply chain"
---

# Redis confirms GitHub breach: Hijacked accounts hit signing key

**链接**: https://knoxcall.com/blog/article/redis-github-breach-package-signing-key

**作者**: MadrasThorn

**发布时间**: 2026-12-18T20:56:56Z

**采集日期**: 2026-12-19


## AI 摘要

Redis confirms GitHub breach affecting package signing keys, sparking discussion on improved security measures for CI/CD pipelines.

## AI 评价

The content discusses a significant security breach involving Redis and GitHub, impacting package signing keys, which is highly relevant for software security. The discussion quality is strong with insightful comments on industry practices and potential solutions.


## 原文内容


--- Top Comments ---

[wilkystyle]: It&#x27;s always the secrets in CI&#x2F;CD. Curious what the new pattern will be for our industry, going forward. It seems like a second factor for secrets will need to become a standard practice, at least for anything with sensitive read&#x2F;write (and especially for things like publishing packages, or deploying infrastructure).

[raphinou]: I&#x27;m working on an open source multisig solution that would help in these cases. Here&#x27;s a short overview of the solution:
 https:&#x2F;&#x2F;asfaload.com&#x2F;blog&#x2F;asfaload-intro&#x2F;  Current state requires to trust the backend, but I&#x27;m working on a solution to reach theupdateframework.io level of security. From an earlier comment I wrote on hn: Asfaload takes different technical decisions than sigstore.io: - multisig approach: you can require multiple signers to sign a r...

[gnabgib]: Discussion (428 points, 2 days ago, 104 comments)  https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=50923985

[colek42]: Don&#x27;t mix CI and CD.  This is step #1 in Software supply chain security.  Create a separate cd-{env}.yml for each deployment env.  we are building a verifier, cdlock.dev, that you can run against your pipelines to check for best practices

[NetMageSCW]: Why does my personal account for Github have more security than corporate accounts?