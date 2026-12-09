---
layout: default
title: "Theta. The first foundation model of neural networks"
date: 2026-12-09T14:59:58Z
slug: 2026-12-09-theta-the-first-foundation-model-of-neural-networks
source: hackernews
category: ai-community
ai_score: 8.0
tags: "foundation model, variational autoencoder, neural networks, AI research, deep learning"
---

# Theta. The first foundation model of neural networks

**链接**: https://weightspacelabs.ai/theta/

**作者**: goatley

**发布时间**: 2026-12-09T14:59:58Z

**采集日期**: 2026-12-09


## AI 摘要

Theta is introduced as a new foundation model based on variational autoencoders, sparking technical discussions in the community.

## AI 评价

The content discusses a significant new foundation model, Theta, which is a variational autoencoder. The community comments are insightful and show a high level of engagement, discussing the technical implications and comparing it to other models like LLMs. This indicates the content is highly valuable and relevant.


## 原文内容


--- Top Comments ---

[daemonk]: It&#x27;s a VAE. So it allows you to generate a model from the corpus of models and fine tune the generated model based on properties that may be observed in the latent space of the corpus? For example, if we see that models in the top right quadrant tend to cluster into audio models, we can generate a model from the top right quadrant and it should be good at audio? Does this allow us to bootstrap generate models and evaluate them using a standardized criteria to find the optimal model inste...

[orbis-tertius]: Why are they calling it a foundation model if it&#x27;s an autoencoder? Shouldn&#x27;t it just say &quot;A trained variational autoencoder for nn weights&quot;? Foundation model usually means an LLM pretrained on a large thematic corpus, doesn&#x27;t it? &gt; As Theta is a variational autoencoder, sampling functional networks from the latent may make training of neural networks practically obsolete. Hmm does this pass the smell test? A variational autoencoder learns an approximation of a dist...

[Orochikaku]: This reminded me of Geoffrey Hinton&#x27;s talk &quot;Are we Creating Alien Beings?&quot; [0]. Where he talked about how LLMs may be capable of communicating in the order of 1e12 bits of information whereas a human sentance communicates on average a mere 1e2 bits of information. [0]  https:&#x2F;&#x2F;youtu.be&#x2F;JVuSYB9iqwo?t=1099  relevant portion being from 18:19 - 20:17

[vaibhavarduino]: Same issue with this release , they haven&#x27;t tested the technique on &gt; 3B models. I tried weight space programming (asked astra) to reduce excessive thinking (oververification) on the quantised deepseek  , I am running locally but since the parameter count was so large , astra was unable to make a significant difference.
Similarly , it yielded little difference  on a 35B ,  compared to the 0.8B model that RikiyaT(who published paper for wsp) used. In contrast , using steering vectors t...

[swingboy]: How many of the 50,000 models are just Qwen fine-tunes?

--- From hackernews ---

--- Top Comments ---

[sd9]: I am quite confident that if models reach the point that they can routinely produce world changing results, normal people will never get their hands on them ever again. I&#x27;m also skeptical of the government&#x27;s ability or desire to intervene, depending on the scale of a potential breakthrough within a private lab. If the current rate of progress continues I expect a radical concentration of power to the detriment of almost all people. We can only hope that capabilities plateau. Sorry, ...

[AlanYx]: This likely extends, at least in part, to much of pure math (number theory, factoring, discrete logs, agebraic geometry, elliptic curves, pairings, isogenies, algebra &amp; geometry of numbers, lattices, finite fields, coding theory, combinatorics, and complexity theory) because of its inevitable nexus with cryptography. We&#x27;re rapidly heading into a future where not only are mathematicians sidelined by lab researchers with early access to internal models, but potentially cut off from maj...

[mr_roboto]: To me this means something is being hidden.  That they retroactively locked prime number research on Fable and even Opus 5.5, but not Opus 4.8, shows that they found something and proved even the lesser models could arrive at the same conclusion.  Something has been found.

[drnick1]: &gt; Whether such restrictions are legally or practically feasible is a separate question. They are not practically feasible, since anyone can rent or buy GPUs, and run an abliterated model and do crypto research. Open models only lag the best commercial models by months.

[gwbas1c]: A lot of this (restricting open access to cryptographic research) smells like when nuclear research suddenly became highly restricted: The international nuclear community realized that a bomb could be built, governments were preparing for war, and there was a sudden scramble to make sure that Germany couldn&#x27;t make a nuclear bomb. (Apologies that I only skimmed this article quickly.) &gt; We should understand the NSA&#x27;s reported proposals for what they represent: the beginnings of a n...