---
layout: default
title: "What to Make of the NSA Advisory"
date: 2026-12-02T19:24:41Z
slug: 2026-12-03-what-to-make-of-the-nsa-advisory
source: hackernews
category: ai-community
ai_score: 8.0
tags: "crypto, NSA, quantum-resistance, security, advisory"
---

# What to Make of the NSA Advisory

**链接**: https://words.filippo.io/nsa-advisory/

**作者**: jvdheyden

**发布时间**: 2026-12-02T19:24:41Z

**采集日期**: 2026-12-03


## AI 摘要

The NSA advisory on cryptographic algorithms highlights the need for quantum-resistant solutions and discusses current practices and future recommendations.

## AI 评价

The content discusses a significant NSA advisory on cryptographic algorithms, which is highly relevant for security and systems research. The community comments provide insightful discussions on the implications and practical considerations, enhancing the value of the content.


## 原文内容


--- Top Comments ---

[adrian_b]: &gt; They are not calling out RSA. This is not true. RSA is still allowed temporarily, but only with a size of at least 3072-bit. Moreover, &quot;starting in 2027, no new product for NSS should have a burned-in root of trust relying on a non-quantum-resistant primitive&quot;. Also: &quot;by the end of 2030, all available devices should fully support quantum-resistant algorithms&quot;. Therefore, after the New Year new products should not use RSA in root certificates, and by the end of 2030 th...

[leishman]: It&#x27;s worth noting that the NSA has been recommending 384 bits as the baseline for Elliptic curves since 2015  https:&#x2F;&#x2F;en.wikipedia.org&#x2F;wiki&#x2F;Commercial_National_Security_A...

[ramblurr]: But for normal ops engineers there&#x27;s little we can do right now. We touch crypto every day in two places: 1. TLS
2. Hardware ssh keys TLS -&gt; we can configure X25519MLKEM768 for key exchange, but Let&#x27;s Encrypt doesn&#x27;t offer PQ auth yet. Should we switch to RSA 4096? SSH -&gt; there aren&#x27;t any commercially available hardware keys that support ML-DSA or a hybrid Seems kind of like shouting fire in a crowded room with no fire escapes, fire alarm pulls, or sprinklers. We jus...

[BoppreH]: Isn&#x27;t the list of classical algorithms the same since 2016 [1]? They&#x27;ve been consistent in recommending RSA-3k and avoiding 256-bit curves for a decade now. If there was a 384-bit version of Curve25519 that was excluded, or if RSA-2048 was back on the menu I would agree that there&#x27;s something to worry about, but this analysis might have been too clever for its own good. [1] &quot;CNSSP 15&quot; from  https:&#x2F;&#x2F;www.cnss.gov&#x2F;CNSS&#x2F;issuances&#x2F;Policies.cfm

[quaz4r]: My baseless guess, as someone in quantum computing and has worked in quantum cryptography, is that there were additional results not publicly disclosed which point to a reduction of resources required for quantum attacks of ecc or discrete log (which is not unprecedented over the past few years even without AI), and thus more pressure to migrate PQC

--- From google_news ---
<a href="https://news.google.com/rss/articles/CBMijAFBVV95cUxNa1FKeWdRbk1QYWNzakNSdFpqd2NtejRUVTRzTDJ0MmVHYlBZLWtZX3A2LWpNRjhLWWw2M0VGU1Y5WGM2eDNzUG1BeHBFUUVfVkMyU0VlVVFjbVEwZFF1NlpTNi05ckJWNVY1QVhqdTRKcGhDYVBIbVh3aVZfcVZJSjZrV0ViZFA4NEx5aw?oc=5" target="_blank">NSA 发布安全提示，AI 与量子双重风险需要重视</a>&nbsp;&nbsp;<font color="#6f6f6f">Sohu</font>