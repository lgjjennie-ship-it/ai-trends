---
layout: default
title: "Tell HN: Opus 5.5 refuses to work on any “biology-adjacent” code"
date: 2026-12-19T18:29:30Z
slug: 2026-12-20-tell-hn-opus-5-5-refuses-to-work-on-any-biology-adjacent-code
source: hackernews
category: ai-community
ai_score: 7.0
tags: "AI, biomedical research, OpenAI, safeguards, deep learning"
---

# Tell HN: Opus 5.5 refuses to work on any “biology-adjacent” code

**链接**: https://news.ycombinator.com/item?id=50968353

**作者**: f6v

**发布时间**: 2026-12-19T18:29:30Z

**采集日期**: 2026-12-20


## AI 摘要

A user reports that OpenAI's Opus 5.5 refuses to work on 'biology-adjacent' code, sparking a discussion on model safeguards and their impact on research.

## AI 评价

The content discusses a significant issue affecting biomedical researchers using AI tools, with insightful community comments on the implications and potential business models. The discussion quality is high with diverse viewpoints.


## 原文内容

I&#x27;m a postdoc and work in biomedical research. Our group focuses on computational analysis of human blood cells and we routinely train deep learning models on our data.<p>I&#x27;ve been using OpenAI and OpenCode for most of my code for some time now. Recently, we got a Claude For Science where scientific teams get a 100$ pro sub with a massive discount. It&#x27;s a very good deal and it worked great for about two months. Many people in our institute signed up for the same package as well.<p>The quality deteriorated massively couple days ago though. Opus 5.5 just refuses to touch any of my code with a stick. I only get a message saying the safeguards flagged my session and:<p>&gt; Details: [bio]<p>There&#x27;s no reason to flag the work from the biosafety perspective, of course. I&#x27;m simply analyzing steady-state data from healthy donors. I&#x27;ve also seen Opus 5.5 fail trying to research a grant proposal for me where I was asking for compute resources for developing a very generic bioinformatics tool.<p>What&#x27;s surprising is that Fable 5.2 continues to work (for now).<p>There&#x27;s no moral of the story, I&#x27;ve got zero loyalty to any of the AI providers and know they can stop working at any time.<p>tl;dr Opus 5.5 refuses to work on any of my &quot;machine learning for biology&quot; code.


--- Top Comments ---

[galenptacek]: Anthropic is testing a business model where they continue to offer you access to &quot;frontier models,&quot; but lock specific valuable capabilities (training deep learning models for biopharma, designing microfluidic devices, cybersecurity work) behind model safeguards. The keys to get past safeguards will be included in enterprise contracts that bring in revenue for Anthropic. Why would they give you free access to a machine that prints $100M pharma contracts for them? To add to the bio an...

[rcr-anti]: I work AI IT at an R1 and help our researchers with AI tooling. Claude has been unusable for our bio or chem folks since Fable 5. It&#x27;s random, sometimes it works sometimes it doesn&#x27;t, and depends on the field, but the unreliability is the real issue. Technically there&#x27;s a certified researcher thing that&#x27;s supposed to lift bio&#x2F;chem safeguards, but it&#x27;s for show and is practically a black hole. OpenAI mostly works unless it&#x27;s literally CBRN weapon related. Som...

[jo_in_europe]: For me I&#x27;d say it&#x27;s simply too dangerous. Bio capabilities can be granted to trusted entities. Can&#x27;t imagine much worse than handing the power of a frontier model to every dude wanting to run a basement bioweapons program. You&#x27;d get what&#x27;s now happening in cyber, in the biological world; relentless, novel, layered, undefensible attacks.

[KasianFranks]: Same here as we are a group of scientists with a Scientific Advisory Board (SAB) that spans multiple international groups including Lawrence Berkeley National Lab to IFO Rome. We work on extracting hidden relationships between genes, proteins, plant compounds, micronutrients, enzymes, metabolites, microbiota, drug compounds, pathways and clinical trials to produce engineered recipes and nutrition plans designed to fight disease. Here&#x27;s a raw prompt that induces Opus 5.5&#x27;s &quot;I&#x...

[eu-tech-tak]: My friend with a PhD and who works as a biology researcher showed me a screenshot of him asking Claude to help him find if any of the grants or topics in the recent conjectures ( https:&#x2F;&#x2F;www.anthropic.com&#x2F;conjectures ) from Anthropic would be relevant for him. Claude literally gave him a &quot;I can&#x27;t let you do that Dave&quot; response and told him his request was blocked and downgraded to a worse model for safety reasons. Insane. Even the research topics they explicitly ...

--- From hackernews ---

--- Top Comments ---

[cmovq]: 512 threads and 1,600GB&#x2F;s of memory bandwidth, sounds like it would get close to GPU territory for inference?

[forrestthewoods]: lord how I lust after the 9996 and 256 threads.