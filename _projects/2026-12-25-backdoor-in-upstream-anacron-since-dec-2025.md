---
layout: default
title: "Backdoor in upstream anacron since Dec 2025"
date: 2026-12-24T19:48:05Z
slug: 2026-12-25-backdoor-in-upstream-anacron-since-dec-2025
source: hackernews
category: ai-community
ai_score: 8.0
tags: "security, anacron, backdoor, Linux, Debian"
---

# Backdoor in upstream anacron since Dec 2025

**链接**: https://www.openwall.com/lists/oss-security/2026/12/24/12

**作者**: amlweems

**发布时间**: 2026-12-24T19:48:05Z

**采集日期**: 2026-12-25


## AI 摘要

A backdoor was discovered in the upstream anacron package, affecting versions 2.3-46 through 2.3-53.

## AI 评价

The discovery of a backdoor in anacron is a significant security issue, and the discussion provides technical insights and context. The comments are insightful and diverse, indicating high community engagement.


## 原文内容


--- Top Comments ---

[dathery]: Note that this only affects versions 2.3-46 through 2.3-53, which are newer than in any Debian stable release (trixie has only 2.3-43). So for Debian users, if you&#x27;re not on Debian testing or sid, you&#x27;re unaffected. Ubuntu 26.10 and Kali Linux did both ship the affected package, however. Sources: -  https:&#x2F;&#x2F;packages.debian.org&#x2F;search?suite=all&amp;searchon=names&amp;... 
-  https:&#x2F;&#x2F;packages.ubuntu.com&#x2F;search?keywords=anacron&amp;searchon... 
-  https:&#...

[mzajc]: I&#x27;d be curious to know what the target here was, given the unusual circumstances: - The compromised package is anacron, which is cron with workarounds for suspend-to-ram. It has several dependents, but most are only relevant for desktop and laptop computers (notably task-desktop and task-laptop, which are installed by default). - The payload is read from &#x2F;tmp, so an attacker needs to be able to write files at minimum. - The backdoor has several moving parts and must necessarily plac...

[eikenberry]: I don&#x27;t get why was this merged, it was a giant change to an old and stable package that added no real value. Did it just get rubber stamped? If so, that is troubling.

[everybodyknows]: Debian is not the original upstream point for anacron.  Apparently after original upstream was abandoned, Debian took a fork itself.  Other distros e.g. Fedora depend on this:  https:&#x2F;&#x2F;github.com&#x2F;cronie-crond&#x2F;cronie

[shmulc]: Looking for 4096 byte files in &#x2F;tmp won&#x27;t find it if it already ran. Tried it in a VM with a harmless payload, anacron adds mail headers to the file and it ends up ~4300 bytes. This should catch the real one: sudo grep -laF &#x27;Message-ID:1_LbOyJPOl_kNlU008ZLv4k_Uym-q9aY08ZfuTlk0B0=&#x27; &#x2F;tmp&#x2F;anacron-* (unless they deleted it) Also, Ubuntu 26.10 desktop has anacron installed by default, and so do the 27.04 dailies and the Debian testing live images.

--- From hackernews ---

--- Top Comments ---

[BaronSamedi]: The author of the post seems to be hesitant in recommending an LLM security review. I found that surprising because I assumed that LLM code reviews were now standard in pipelines. In my experience at least, adding LLM reviews of various types to my existing static and dynamic tests has improved code quality.

[baggers27]: I’m currently studying attacks like this as part of my PhD research. I’m actually looking for open-source maintainers or security professionals who may be interested in being interviewed about issues of trust and decision-making in relation to open-source attacks, in exchange for a small contribution of £10 to an OSS project of choice. If this is something that is relevant&#x2F;interesting to you and you are happy to be interviewed at some point, please reach out to me at Emily.bagwell@myport...

[i2talics]: &gt; How do we best benefit our users and free software? Maybe I’m wrong and we can fix this at the social level, but if not then What I&#x27;ve been thinking about that this kind of phrasing leaves out, is that integrating LLMs in the suggested way already requires a change at the social level. Currently, maintainers view patches as a sign of good will and are open to trust them if they look helpful. Installing a bunch of antivirus checks into every step of the pipeline implies switching to ...

[orbital-decay]: &gt;So here’s a heretical question [...] I put the patch into a mid-tier LLM and it immediately flagged it as suspicious. And then I put the binary into the lowest tier model the same vendor offers and it found the backdoor without looking at the source code at all.  This particular backdoor could have been found with simple static analysis by any secret leak scanner because the commit contained an out-of-the-blue high entropy string.

[usr1106]: Hmm, is the author the same Matthew Garrett that used to blog as mjg59? Edit: Stupid phone browser, stupid question. I believe the domain has changed, but the &quot;user name&quot; my browser was hiding is still the same. Edit2: Old domain:  https:&#x2F;&#x2F;mjg59.dreamwidth.org&#x2F;