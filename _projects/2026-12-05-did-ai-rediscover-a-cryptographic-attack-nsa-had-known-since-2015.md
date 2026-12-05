---
layout: default
title: "Did AI rediscover a cryptographic attack NSA had known since 2015?"
date: 2026-12-04T16:00:11Z
slug: 2026-12-05-did-ai-rediscover-a-cryptographic-attack-nsa-had-known-since-2015
source: hackernews
category: ai-community
ai_score: 8.0
tags: "cryptography, AI, NSA, elliptic curve cryptography, security"
---

# Did AI rediscover a cryptographic attack NSA had known since 2015?

**链接**: https://an.dywa.ng/ecc.html

**作者**: cbeuw

**发布时间**: 2026-12-04T16:00:11Z

**采集日期**: 2026-12-05


## AI 摘要

AI may have rediscovered a cryptographic attack that the NSA was aware of since 2015, potentially impacting elliptic curve cryptography.

## AI 评价

The content discusses a significant cryptographic discovery that has the potential to impact widely-used encryption methods. The discussion quality is high, with comments from experts and insightful analysis.


## 原文内容


--- Top Comments ---

[mlmonkey]: I took a course in Cryptography in grad school. Our professor was an old coot with decades of experience in the field. He had several interesting stories to tell involving the NSA and Cryptography. (Now, this is from memory, as the course was decades ago and grad school is a blur now, and memories from the course have been garbge collected decades ago). This is from the time when DES was Da Bomb. It was supposed to be unbreakable. It had 16 rounds of these &quot;shuffle&quot; and &quot;exchan...

[adrian_b]: In TFA there is a link to a comment from Alfred Menezes, a well-known expert in elliptic curve cryptography, who makes a plausible supposition that would explain this. Perhaps NSA has found an algorithm that can break elliptic curves with an effort proportional to (2^N)^(1&#x2F;3). Then the 256-bit curves could be broken by rich countries, like USA or China, but 384-bit curves would still be safe. As mentioned by Menezes, DJ Bernstein and Lange had already published such a (2^N)^(1&#x2F;3) al...

[dathinab]: I&#x27;m not sure I&#x27;m buying into it. Like their requirements for &quot;secret&quot; information was &quot;the current industry recommendations (AES-128, P256, etc.)&quot; and their standard for &quot;top secret&quot; is in most places &quot;one step&quot; up of what the wider industry things is good enough. That seems like a very natural approach. Similar for quantum stuff it&#x27;s since years a situation of &quot;we might have a major breakthrough any moment&quot; but then get &quot;s...

[Kotlopou]: TFA: &quot;I believe as of November 2026  an LLM is capable of producing all maths results humans have ever discovered &quot; How true is this? It might depend on whether LLMs still need (or at least are helped by) methods in the public literature, or whether the main gains are from Lean self-play. I could see the claim being true for fields where everything is out in the open, and I could see it still not being true for fields where frontier results might be hidden away in secrecy  en masse ...

[sigmar]: This post seems like speculation from a non-cryptographer based on almost nothing. The only linked source (for the claim that &quot;NSA had known of a weakness in ECC since 2015 at the latest&quot;) is a linkedin post that says: &gt;I wouldn&#x27;t be surprised if the attack that AI found was already known to the NSA in 2015. This is just speculation, of course, but it matches very well what Neal Koblitz and I wrote in our 2015 paper &quot;A Riddle Wrapped in an Enigma&quot;

--- From hackernews ---

--- Top Comments ---

[nrvn]: The most embarrassing side of this whole story that started this week is &quot;the mist&quot; of ambiguity that has created a rich soil for rumors to grow. NSA&#x27;s message and call for action is crystal clear and if boiled down to single sentence it looks like that: &quot;Frontier AI&#x2F;SI companies have responsibly disclosed newly discovered weaknesses in some cryptographic systems currently in use. Proceed and prioritize implementation of CNSA 2.0 as soon as you can&quot;. Honestly, th...

[thrownawaysz]: This comment from reddit seems to be the best guess? &gt;My bet is a n1&#x2F;3 algorithm for computing the discret logarithm in elliptic curves over the integers modulo p. This brings down the security of p-256 (as well as curve25519&#x2F;x25519&#x2F;ed25519), this would drop the security level of such curves from 2128 to something around 285. Way below than what it would be considered cryptographicaly secure, but way beyond any thing a common person would have access to. This is a nation sta...

[root_axis]: Bruce is a fairly sober character, so I don&#x27;t take his claims lightly, but we need to stop this pattern of leaking vague rumors from unofficial sources.

[rdtsc]: A good observation from Bruce. From NSA release:  https:&#x2F;&#x2F;media.defense.gov&#x2F;2026&#x2F;Dec&#x2F;01&#x2F;2004039413&#x2F;-1&#x2F;-1&#x2F;0&#x2F;CSA...  &gt; algorithms not approved in CNSA 2.0 or CNSA 1.0 (e.g., DSA, elliptic curves other than P-384 or P-521 for ECDH or ECDSA, EdDSA, ...) Bruce points out: &gt; This implicates X25519&#x2F;Curve25519&#x2F;Ed25519 along with P-256. &gt; They are not calling out RSA.

[tezza]: Wow, the vague posters on twitter had it right! So Bluetooth Devices use ECC P-256 apparently (asked DuckDuckGo AI) I joked that WarDriving would make a comeback as people with the compromise hardware drive around pwning people’s headphones and keyboards and well, everything. All your Bass are belong to us. (for Beats Headphones)