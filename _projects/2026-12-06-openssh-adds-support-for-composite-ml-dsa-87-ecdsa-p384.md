---
layout: default
title: "OpenSSH adds support for composite ML-DSA 87 / ECDSA p384"
date: 2026-12-06T05:37:18Z
slug: 2026-12-06-openssh-adds-support-for-composite-ml-dsa-87-ecdsa-p384
source: hackernews
category: ai-community
ai_score: 8.0
tags: "OpenSSH, PQC, Encryption, Security, SSH"
---

# OpenSSH adds support for composite ML-DSA 87 / ECDSA p384

**链接**: https://github.com/openssh/openssh-portable/commit/fc6f265302adcbf88c5b4273e9cc9f4e5f81ab94

**作者**: weeha

**发布时间**: 2026-12-06T05:37:18Z

**采集日期**: 2026-12-06


## AI 摘要

OpenSSH has added support for composite ML-DSA 87 and ECDSA p384, enhancing security with post-quantum cryptography.

## AI 评价

The content introduces significant advancements in encryption technology with PQC support, and the community discussion is insightful and diverse, indicating high relevance and importance.


## 原文内容


--- Top Comments ---

[YesThatTom2]: I wish there was a utility that would rewrite my (rather complicated) ssh config with all the latest PQC stuff or whatever is available until it’s ready. Ideally it would ssh to my known hosts and configure my ssh to the best it can do considering what’s available at the far end.

[jchook]: There is a strong historical precedent for distrusting hastily foisted encryption technology. For example: SIMON, SPECK, and Dual_EC_DRBG.

[bitanarch]: For those who&#x27;d been using Yubikey for doing their SSH authentication - there&#x27;s a related PQC Beta Program at Yubikey, which is also adding support for ML-DSA.  https:&#x2F;&#x2F;www.yubico.com&#x2F;pqc-beta-program&#x2F;

[imrehg]: While these changes are long time coming, welcome, and long term beneficial, what are the chances for booboos to happen when so many projects change so many things all at once? (I&#x27;d place it to a non-trivial probability)

[dannyw]: Composite MLDSA87_P384 is excellent. Maybe we’ll eventually figure out why the NSA (and therefore NIST) was so strongly against hybrid&#x2F;composite for so long; but for now, nobody can really complain.

--- From hackernews ---

--- Top Comments ---

[flawn]: Hey! One of the authors here. We just put out our NeurIPS paper looking at whether off-the-shelf LLM agents already have the pieces to automate crime like running a business into bankruptcy to buying cocaine and other illegal goods in a simulated storefront. We also just added a rerun on 16 newer models, and we&#x27;d love to hear your thoughts, critiques, or ideas on it! X:  https:&#x2F;&#x2F;x.com&#x2F;gaborhollbeck&#x2F;status&#x2F;2128920442702590252

[joshfraser]: Agents should do what I ask but I should still be held accountable if my software breaks the law at my request.

[mr_roboto]: I wonder if you could Ender&#x27;s Game an LLM with an interface that by all accounts pretends to be an actual game.

[dwohnitmok]: Did you check for eval awareness in the most recent models? A lot of models these days will do otherwise illegal activities because they can figure out that they are in an artificial environment. EDIT: Oh never mind. These are really old and weak models that you&#x27;re testing! GPT-4.1 mini? Haiku and Sonnet 4.5? Why are these models so out of date and so weak to begin with (even when they were new)? It makes it really hard to understand how relevant this research is today.

[MisterMunchkin]: Having one of each business with the rules they used is a flawed model. It’s so flawed that it’s utterly meaningless. In the real world there is competition and they purchase on credit. The retailer doesn’t have to bankrupt themselves because they get the product before they pay for it. Factories don’t go bankrupt because they don’t instantly scale up supply. That’s why the chip companies aren’t making more factories, they’ve been through this before.