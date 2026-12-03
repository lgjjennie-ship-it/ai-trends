---
layout: default
title: "Amber Eye: a Slay the Spire engine approaching top-level play"
date: 2026-12-02T18:38:35Z
slug: 2026-12-03-amber-eye-a-slay-the-spire-engine-approaching-top-level-play
source: hackernews
category: ai-community
ai_score: 8.0
tags: "Slay the Spire, game engine, game development, AI in gaming, strategy games"
---

# Amber Eye: a Slay the Spire engine approaching top-level play

**链接**: https://8e9f.github.io/amber_eye/

**作者**: gcmeplz

**发布时间**: 2026-12-02T18:38:35Z

**采集日期**: 2026-12-03


## AI 摘要

An analysis of a new engine for Slay the Spire that aims to improve gameplay and understanding of the game's mechanics.

## AI 评价

The content discusses a new engine for Slay the Spire, which is a significant development for the game community. The discussion quality is high with insightful comments on the game mechanics and the approach of the engine.


## 原文内容


--- Top Comments ---

[b450]: A lot to take in here. One interesting random observation: The model rates Searing Blow as the worst card. The key with Searing Blow is that each upgrade gives it a larger marginal improvement than the last one. So the best strategy is generally to path towards upgrades and put them all on Searing Blow, avoiding too many dangerous elite encounters while scaling it up, and ending up with a card that can kill nearly everything short of the heart in 1 or 2 hits. Without maxing it out, Searing Bl...

[0cf8612b2e1e]: the model aims to learn to play “ideal Spire”, an abstract version of the game where random outcomes are drawn truly at random, instead of from a seeded RNG. This is the version that players generally agree is more interesting (optimally solving “real Spire” would involve reverse engineering the seed)
  
Is this different from how the real game works? I thought cards games had some thumbs on the scale: instead of truly random, you might get a random sort of N items, which gets shuffled  after...

[wincy]: Slay the Spire and Slay the Spire 2 are such cool games because the .NET code is just sitting there. I play the early access beta branch of StS2 and have over 400 hours played and wanted it on the go, it took Codex Astra about one hour to get a rough port then 1.5 hours of me QA testing to get it totally playable on iPhone Duo

[yfontana]: Super interesting read! I only played STS a little bit years ago, so the discussion of various choices went over my head. But it&#x27;s quite interesting that, as far as I understand, the engine&#x27;s main strength is its macro strategy, and it is strong enough at it to compensate for weaknesses in the micro. Intuitively it seems like the micro should be easier to learn (as at least some of the consequences are more direct: you lose more HP). I also find it pleasantly surprising that this co...

[Buttons840]: I tried to do the same years ago, but had a setup playing games in real-time. It would play through 40 games or so, and then do a round of reinforcement learning on the data (I tried SAC and PPO, and creative alterations). My bot could block and attack with basic cards, and regularly beat the act 1 boss, but never got better than that. I realized I needed more games and more data, but wasn&#x27;t interested enough to further mod the game for more speed. My take away was that any game could be...