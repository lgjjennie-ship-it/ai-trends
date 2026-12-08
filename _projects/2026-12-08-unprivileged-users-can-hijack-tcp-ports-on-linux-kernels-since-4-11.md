---
layout: default
title: "Unprivileged users can hijack TCP ports on Linux kernels since 4.11"
date: 2026-12-07T21:06:26Z
slug: 2026-12-08-unprivileged-users-can-hijack-tcp-ports-on-linux-kernels-since-4-11
source: hackernews
category: ai-community
ai_score: 8.0
tags: "Linux, Security, TCP, Kernel, Vulnerability"
---

# Unprivileged users can hijack TCP ports on Linux kernels since 4.11

**链接**: https://www.openwall.com/lists/oss-security/2026/12/07/3

**作者**: acossta

**发布时间**: 2026-12-07T21:06:26Z

**采集日期**: 2026-12-08


## AI 摘要

A security vulnerability in Linux kernels since version 4.11 allows unprivileged users to hijack TCP ports, with community discussion providing analysis and mitigation strategies.

## AI 评价

The content discusses a significant security vulnerability in Linux kernels, which could allow unprivileged users to hijack TCP ports. The community comments provide insightful analysis and practical advice, enhancing the value of the information.


## 原文内容

<a href="https:&#x2F;&#x2F;agus.red&#x2F;writeups&#x2F;tcp-port-hijack&#x2F;" rel="nofollow">https:&#x2F;&#x2F;agus.red&#x2F;writeups&#x2F;tcp-port-hijack&#x2F;</a>


--- Top Comments ---

[Bender]: I could see this being an issue on a shared system like a bastion or jump box.  I updated my kernel to the fixed one not even realizing the bug existed.  The changelog regarding this is very terse. [1]  I do not foresee this affecting most people as an initial attack vector but I could see it being a problem for a handful of people once someone has a shell.  Auditd should be able to catch someone playing this game.  Maybe something like:       vi &#x2F;etc&#x2F;audit&#x2F;rules.d&#x2F;cve-202...

[dash2]: &gt; 
An attacker first binds a socket that does not conflict with the victim,
for example an IPv6-only socket on the same port as a service listening
on 0.0.0.0. The kernel accepts it and remembers it. The attacker then
binds a second socket that does conflict with the victim, and the kernel
accepts it without checking because it resembles the first one. The
attacker is now listening on the victim&#x27;s address and port. This seems like... low-hanging fruit? Normally I see these exploits an...

[x86a]: Author&#x27;s writeup:  https:&#x2F;&#x2F;agus.red&#x2F;writeups&#x2F;tcp-port-hijack&#x2F;

[josephcsible]: This one doesn&#x27;t seem  that  bad, since you&#x27;re not vulnerable if the legitimate service supports IPv6, and you&#x27;re not vulnerable if there&#x27;s any reasons the attacker couldn&#x27;t bind to the port besides it already being in use, in particular, the privilege check for ports &lt; 1024.

[gumbo]: Based on the code, it seems that the reverse also works. If victim is listening on IPv6 only at [::]:port, the attacker can seed with AF_INET 0.0.0.0:port and then bind dual stack [::]:port to exploit this.