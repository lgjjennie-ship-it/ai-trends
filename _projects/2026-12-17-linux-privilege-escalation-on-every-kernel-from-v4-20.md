---
layout: default
title: "Linux privilege escalation on every kernel from v4.20"
date: 2026-12-17T00:04:32Z
slug: 2026-12-17-linux-privilege-escalation-on-every-kernel-from-v4-20
source: hackernews
category: ai-community
ai_score: 8.0
tags: "Linux, kernel security, privilege escalation, vulnerability, networking"
---

# Linux privilege escalation on every kernel from v4.20

**链接**: https://seclists.org/oss-sec/2026/q4/1214

**作者**: MarcScott

**发布时间**: 2026-12-17T00:04:32Z

**采集日期**: 2026-12-17


## AI 摘要

A serious Linux privilege escalation vulnerability affecting multiple kernel versions is discussed, with community comments exploring its implications and potential solutions.

## AI 评价

The content discusses a significant Linux privilege escalation vulnerability affecting multiple kernel versions, with active community discussion providing insights and raising important questions about kernel security. The engagement level is high, indicating the content's importance.


## 原文内容

<a href="https:&#x2F;&#x2F;agus.red&#x2F;DirtyWrap" rel="nofollow">https:&#x2F;&#x2F;agus.red&#x2F;DirtyWrap</a>


--- Top Comments ---

[unixfox]: Author says he was able to escape a docker container through this vulnerability. &quot;I used it to escape a default Docker container, with no mounts and no added capabilities, to root on the host, on Ubuntu 22.04 and 24.04.&quot; But I fail to understand how. You can&#x27;t reach the suid binaries of the host from a docker container. Does someone has an hint on this?

[pkoiralap]: Majority of these exploits have happened via the network stack. It is high time someone does something to separate out the network stack from kernel space to the user space. Like why does the tls module need or even get to change the write permission on a read-only page cache? One can argue that, it is the very bug thats being exploited, but my question is why even allow that possibility?

[_ache_]: The credit timeline is a little odd. But it&#x27;s a pretty serious LPE. :&#x2F; 
poc works out of the box. No kernel release yet, virtually every recent Linux is affected (not android, no information about BSD systems yet, it&#x27;s a little more complicated there)

[Retr0id]: If anyone else was wondering, Android does not typically enable kTLS

[neerajsi]: The Linux networking stack and filesystem are amazingly fast. But they also seem to play fast and loose with the guts of virtual memory in ways that are so unsafe. It&#x27;s like juggling knives.