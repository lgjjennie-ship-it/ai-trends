---
layout: default
title: "NSA advises immediate transition to post-quantum cryptography"
date: 2026-12-02T15:52:27Z
slug: 2026-12-03-nsa-advises-immediate-transition-to-post-quantum-cryptography
source: hackernews
category: ai-community
ai_score: 9.0
tags: "cryptography, quantum computing, cybersecurity, NSA, digital infrastructure"
---

# NSA advises immediate transition to post-quantum cryptography

**链接**: https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/

**作者**: intunderflow

**发布时间**: 2026-12-02T15:52:27Z

**采集日期**: 2026-12-03


## AI 摘要

The NSA advises immediate transition to post-quantum cryptography to protect against future quantum computing threats.

## AI 评价

The content is highly significant as it involves a major government agency advising an immediate transition to post-quantum cryptography, indicating a potential paradigm shift in cybersecurity. The community discussion is insightful and relevant, with diverse viewpoints on the implications and urgency of the transition.


## 原文内容


--- Top Comments ---

[RobinL]: From a separate press release, also dated today: &gt; Our current assessment, in consultation with these technology companies, is that recent SI advances do not present an immediate and widespread threat to that cryptography. However, with the rapid evolution of SI and the tremendous capabilities being developed, it is incumbent upon industry and the government to work together to expeditiously upgrade our digital infrastructure and cybersecurity capabilities, with the interests of the Americ...

[6thbit]: I believe it&#x27;s best treating this as a where there&#x27;s smoke there&#x27;s fire situation. At the same time I don&#x27;t think they are ringing the bell on an RSA&#x2F;ECDSA  breakage. Their language is &quot;transition&quot; and &quot;must prioritize implementation&quot;. Another situation would call for language involving &quot;must immediately stop&quot; using non-PQC, and that&#x27;s not here. NSA pushing for PQC will help in increasing adoption, and will move up the timeline, espe...

[bananaquant]: &gt; Adversaries are already collecting encrypted information to decrypt once the capabilities become available. Given the lack of any technical details, the above seems to be the main rationale for the current advice. Not that the algorithms currently in use are broken, but there might be a foreseeable path to them being broken in the future.

[bux93]: The UK&#x27;s NCSC statement [1] is a lot less urgent: &quot;Today&#x27;s advisory from our US counterparts, NSA [..] reflects the importance of our advice that organisations [..] should be working towards the NCSC&#x27;s advised timelines [..] completing the highest priority actions by 1st January 2031.&quot; [1]  https:&#x2F;&#x2F;www.ncsc.gov.uk&#x2F;news&#x2F;ncsc-advises-urgent-action-on-m...

[adrian_b]: TIL: Previously I had not read completely the specification of the &quot;Commercial National Security Algorithm Suite 2&quot;, which is promoted by NSA, and mandatory for &quot;National Security Systems&quot;. While the post-quantum algorithms endorsed by NSA were frequently discussed, I did not pay attention to which of the traditional algorithms are still allowed by CNSA 2.0. The permitted classic algorithms are AES-256, SHA-384 and SHA-512. All other older or weaker algorithms are deprecat...

--- From hackernews ---

--- Top Comments ---

[djhworld]: The version of openSSH on macOS 27 is OpenSSH_10.5p1 Which lets you generate a &quot;mldsa44-ed25519&quot;  key (ssh-keygen -t mldsa44-ed25519) but I can&#x27;t seem to get it to work with my servers running openSSH 10.6 I installed openSSH (10.6) and regenerated my key using the same command and everything just worked so not really sure what&#x27;s going on there, other than hoping Apple updates to 10.6 some day

[wicket]: (2025)  https:&#x2F;&#x2F;web.archive.org&#x2F;web&#x2F;20251101000000*&#x2F;https:&#x2F;&#x2F;www.open...

[dapperdrake]: Oldie but Goldie:  https:&#x2F;&#x2F;blog.g3rt.nl&#x2F;upgrade-your-ssh-keys.html

[chasil]: I previously relied on Tinyssh to defend a legacy VAX&#x2F;VMS system. I left NTRU Prime active there, but the active terminal emulators in our plant were Reflections and Rocket Bluezone, neither of which implemented NTRU Prime. Maybe they will get motivated. Tinyssh doesn&#x27;t implement any Kyber&#x2F;Dilithium post-quantum, just DJB.  https:&#x2F;&#x2F;tinyssh.org&#x2F;