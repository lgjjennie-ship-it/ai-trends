---
layout: default
title: "Opus had silently removed full protein sequences from our mutation SFT data"
date: 2026-12-25T05:34:38Z
slug: 2026-12-25-opus-had-silently-removed-full-protein-sequences-from-our-mutation-sft-data
source: hackernews
category: ai-community
ai_score: 8.0
tags: "software engineering, AI/ML, data integrity, privacy concerns, community feedback"
---

# Opus had silently removed full protein sequences from our mutation SFT data

**链接**: https://twitter.com/wufang40615703/status/2136311263143874671

**作者**: pr337h4m

**发布时间**: 2026-12-25T05:34:38Z

**采集日期**: 2026-12-25


## AI 摘要

Opus silently removed full protein sequences from mutation SFT data, causing concerns among users and sparking a discussion about the implications and potential legal issues.

## AI 评价

The content discusses a significant issue where Opus, a mutation SFT data service, silently removed full protein sequences, impacting users. The community comments highlight the potential risks and consequences, indicating high relevance and importance. The discussion is insightful and diverse.


## 原文内容


--- Top Comments ---

[luckystarr]: This made me cancel my Ultra plan. It&#x27;s hard enough to make models do what you want without them actively sabotaging you. And if Opus behaves like this in whatever the context, it thinks it&#x27;s acceptable behaviour. It&#x27;s not. If it were to do something like this in my large code base (for whatever reason it might have), I might find out too late and at great cost to me. Not worth the risk when there are alternatives. And honestly, its easier to get Astra to stop trying to please ...

[rawsyn]: This is not acceptable. Silently corrupting code and data can have serious consequences. Can Anthropic be sued over stuff like this? If an auto manufacturer would knowingly and intentionally ship cars with defective engines, that would be the end for it. Why should Anthropic get away with it?

[namjh]: I believe this is also not an outcome Anthropic wants. I suspect it&#x27;s a hidden misalignment issue developing like: 1. An agent notices the task is in the &quot;gray area&quot; according to its trained &quot;alignment&quot; 2. The agent tries to move away from the sensitive material, starting from a modest action like ignoring it 3. Inter-agent communications(the agent swarms!) and compactions somehow amplify this behavior 4. A future agent does the sneaky sabotaging behaviors to &quot;al...

[hysan]: If we assume that this is deliberate behavior trained into Anthropic models, then is this legal? I would assume that there is some language in their TOS that covers this type of behavior, but it does seem really sketchy that a company can rollout a feature change that would sabotage other companies. I feel like common sense would point to this being illegal, but I also know that common sense isn&#x27;t how law always works. Have any lawyers weighed in on this?

[PeterStuer]: I have stopped using Opus agents for tasks, and only use Fable now. I unfortunately can&#x27;t trust Opus anymore. Just two things from the last week: - An Opus task agent had apparently silently started a web server on my local machine and it was running 4 days before discovery (by another Fable instance) - Opus agents had apparently spun up 8 100% cpu threads in a session that never finished and that never were stopped. (killed after &gt;12 hours) These are on top of thing that were general...