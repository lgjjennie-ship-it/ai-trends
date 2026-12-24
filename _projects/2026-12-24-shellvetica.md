---
layout: default
title: "Shellvetica"
date: 2026-12-23T17:13:48Z
slug: 2026-12-24-shellvetica
source: hackernews
category: ai-community
ai_score: 8.0
tags: "shell scripting, reactive programming, innovation, community feedback, technical deep-dive"
---

# Shellvetica

**链接**: https://eieio.games/shellvetica/

**作者**: samwho

**发布时间**: 2026-12-23T17:13:48Z

**采集日期**: 2026-12-24


## AI 摘要

Shellvetica is a unique project that merges shell scripting with a reactive data model, receiving positive feedback and in-depth analysis from the community.

## AI 评价

The content discusses an innovative project that combines shell scripting with a reactive data model, generating significant community interest and insightful comments. The discussion highlights the project's technical depth and potential impact.


## 原文内容


--- Top Comments ---

[xg15]: You can write     $ ls \echo foo &gt; bla.txt \ls \cat bla.txt
  
Which outputs &quot;foo&quot; on the last line. Then you can go back up and change the foo (in echo foo) to foooo and the last line will immediately update as well. You can also go back and change &gt; bla.txt to &gt; blaaaa.txt and the ls output will immediately update. It&#x27;s a functional, reactive data model that pretends to be a shell. That&#x27;s pretty cool!  Edit:  The commands list says it supports python. If you&#x2...

[drayfield]: Unhinged project. I love it.

[pimlottc]: I was wondering how it tracked state in the demo video when it wrote to example.txt, but it doesn&#x27;t seem to work in the interactive browser demo:       $ echo hi &gt; example.txt
    
    $ cat example.txt
    cat: example.txt: No such file or directory
  
EDIT: ah, I missed the note about not using normal newlines.  One liners work fine.  Impressive!       $ echo hi &gt; art&#x2F;example.txt; cd art; cat example.txt

[ilaksh]: Really impressive that they pulled this off without using harfbuzz and web assembly. But if you are interested in executing web assembly in a font and doing things like running an LLM, see for example llama.ttf  https:&#x2F;&#x2F;fuglede.github.io&#x2F;llama.ttf&#x2F;

[Hello_2D_World]: Here&#x27;s an interesting phenomenom I&#x27;ve noticed while playing with it: I first &quot;echo&quot;ed &quot;1&quot; into example.txt:     $ echo 1&gt;example.txt \
  
Then:     $ cat example.txt \
  1
  
Works! Then I did:     $ echo hi example.txt \ (1)
  
  $ cat example.txt \ (2)
  hi
  
Works! Then, I edited (1) into:     $ echo h1 example.txt \
  
which (2) now outputs:     h1
  
Works! Then I edited (1) into and this happened:     $ echo h2&gt;example.txt \
  h
  $ cat example.txt \...