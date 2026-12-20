---
layout: default
title: "SSHush – a policy-aware SSH agent"
date: 2026-12-19T22:27:57Z
slug: 2026-12-20-sshush-a-policy-aware-ssh-agent
source: hackernews
category: ai-community
ai_score: 8.0
tags: "SSH, Security, Access Control, Policy, Hacker News"
---

# SSHush – a policy-aware SSH agent

**链接**: https://sshu.sh/

**作者**: bpierre

**发布时间**: 2026-12-19T22:27:57Z

**采集日期**: 2026-12-20


## AI 摘要

SSHush is a new policy-aware SSH agent designed to enhance security and control over SSH access.

## AI 评价

The content discusses SSHush, a policy-aware SSH agent, which is a significant development in access control for SSH. The discussion on Hacker News is highly engaged with insightful comments, indicating the content's relevance and potential impact on the field.


## 原文内容


--- Top Comments ---

[Daviey]: I built something in a similar space recently for kerberos&#x2F;ADFS&#x2F;SAML, to give AI agents in a sandbox access to the hosts users identity - subject to user consent and approval policy.  My next goal is to stop the agent having access to the real tickets (they see dummy data) and inject it at a L7 proxy, subject to the same policy. I think having an ssh broker doing something similar with keys would also be a good idea?

[eximius]: If anyone at 1password is reading, this is basically what I want from the 1P ssh agent.

[rlt]: There&#x27;s a ton of space for innovation in access controls for agents. This is a nice example of what can be done. It would be great to extend it to other things like API tokens, which can be hidden from agents and injected by intercepting HTTP requests, like Docker sbx does. However, I run most of my (coding) agents in VMs and&#x2F;or on remote hosts. I&#x27;m not sure how well this works with SSH agent forwarding. Unless there&#x27;s a similar agent running on the remote host I don&#x27;...

[antoniomika]: I built lend [0] to do the same thing, using a JSON policy instead. How are you ensuring process information is accurate in the request view? Also, what happens when forwarding the agent to a new host? [0]  https:&#x2F;&#x2F;lend.antonio.cx&#x2F;ssh-keys.html

[amluto]: This does not, and cannot, actually do what it says on the tin with strong security. (It’s an ssh agent.  Think for moment about what an ssh agent does. How does it know what git repo is being accessed?   How can it enforce it?  If you ask a current AI agent to write one that does it, it will do as it was trained to do and “succeed”, and the result won’t be pretty.)

--- From hackernews ---

--- Top Comments ---

[someNameIG]: I was surprised that the false positive rate for bug detection was 50%. I wonder how many people are just blindly trusting what the LLMs say when they find a bug, fixing something that doesn&#x27;t need to be, potentially putting more bugs in.

[ipunchghosts]: I live this kind of content. I wish there was more content like this. The AI generated stuff is okay sometimes but I find the topics they cover benal.

[jagrsw]: To be blunt - GKH and LT are giants, but most of this misses the real picture. The Linux kernel hasn&#x27;t been treated as a hard security boundary(*) by major hyperscalers for years - it&#x27;s best-effort. Between its massive syscall&#x2F;driver attack surface and CPU transient-execution flaws, they rely on trust-domain isolation instead - co-locating workloads of equal sensitivity, disabling SMT &#x2F; using core scheduling for side channels, and putting untrusted code behind smaller-TCB ...

[impure]: Every time he says not to worry I worry more. And part of me wonders if newer models change things. Well, at least Debian is on his list of (2) rapidly patched distros.