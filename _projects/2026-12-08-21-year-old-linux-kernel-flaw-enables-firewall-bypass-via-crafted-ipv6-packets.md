---
layout: default
title: "21-year-old Linux kernel flaw enables firewall bypass via crafted IPv6 packets"
date: 2026-12-07T21:20:41Z
slug: 2026-12-08-21-year-old-linux-kernel-flaw-enables-firewall-bypass-via-crafted-ipv6-packets
source: hackernews
category: ai-community
ai_score: 8.0
tags: "Linux kernel, IPv6, firewall bypass, security vulnerability, networking"
---

# 21-year-old Linux kernel flaw enables firewall bypass via crafted IPv6 packets

**链接**: https://orca.security/resources/blog/21-year-old-linux-kernel-flaw-enables-firewall-bypass-via-crafted-ipv6-packets/

**作者**: talboren

**发布时间**: 2026-12-07T21:20:41Z

**采集日期**: 2026-12-08


## AI 摘要

A 21-year-old Linux kernel flaw allows firewall bypass via IPv6 packet manipulation.

## AI 评价

The content discusses a significant vulnerability in the Linux kernel that can be exploited to bypass firewalls using crafted IPv6 packets. The discussion quality is high with insightful comments and diverse viewpoints on the technical implications and history of the issue.


## 原文内容


--- Top Comments ---

[CaliforniaKarl]: Was also covered 3 days ago in  https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=50762116

[sleepy_keita]: I thought IPv6 didn&#x27;t support fragmentation, but I see that it only supports fragmentation at the sending host, not routers. I think we should just get rid of fragmentation across the board. Wonder what the justification was for keeping fragmentation at the sending host was.

[captainkrtek]: IP fragments continue to be a source of eternal bugs in networking. I used to work on an embedded network device and frequently v4 and v6 fragments were causes of packets-of-death and other various bugs.. so tricky to handle

[peanut-walrus]: Huh...I thought IPv6 fragmentation headers are effectively deprecated and it is almost impossible to find an actual internet path which would allow this? I remember more than 10 years ago abusing fragmentation headers to bypass Cisco first-hop security and some stateful firewalls. But this technique has been basically dead for quite some time.

[landgenoot]: So basically any router that runs an outdated kernel (all of them?) has their management interface exposed over ipv6? I think it&#x27;s safe to assume that any device is compromised at this point.