---
layout: default
title: "Elephant in the Server Room: >50% of WordPress Sites Run PHP That's EOL by Jan"
date: 2026-11-29T01:14:32Z
slug: 2026-11-29-elephant-in-the-server-room-50-of-wordpress-sites-run-php-that-s-eol-by-jan
source: hackernews
category: ai-community
ai_score: 8.0
tags: "PHP, WordPress, Security, WebDevelopment, Deprecation"
---

# Elephant in the Server Room: >50% of WordPress Sites Run PHP That's EOL by Jan

**链接**: https://adamgreenough.net/blog/wordpress-php-versions/

**作者**: xadz

**发布时间**: 2026-11-29T01:14:32Z

**采集日期**: 2026-11-29


## AI 摘要

Over 50% of WordPress sites are running PHP versions that will be EOL by January, posing a security risk.

## AI 评价

The content highlights a significant issue affecting a large portion of WordPress sites, with insightful community comments that add depth to the discussion. The high engagement and quality of comments validate the importance of the topic.


## 原文内容


--- Top Comments ---

[jeroenhd]: The real elephant in the room is that hosting platforms and normal server operating systems support and maintain versions of PHP for years after the PHP project stops doing so. It doesn&#x27;t really matter what the PHP project does or doesn&#x27;t support. RHEL&#x2F;Ubuntu will get you updates for five to ten years even if PHP drops support after a week, as can the repositories that are derived from them. If you&#x27;re running PHP 7.4 on Rocky 8.4, you have nothing to worry about for a coup...

[chantepierre]: What WordPress has sold for years, that a website totally does not need someone remotely technical, was just a lie and is starting to really crumble down. Two Wordpress websites I built for neighbors in 2014 have always self-updated to the last version and nothing ever broke. I just bump the PHP version on their shared hosting panel. Of course strictly no third-party plugins nor themes, only slim themes I wrote at the time. The one thing Wordpress has for it is backwards compatibility, but it...

[dofm]: A lot of people on old servers with old PHP are only ever going to risk the smallest upgrade they can, to avoid deprecation issues. There&#x27;s a deprecation in PHP 8.0 to do with the order of parameters with default values that will bite a lot of code. In PHP 8.2, they deprecated creation of dynamic properties on classes without #[AllowDynamicProperties] pragmas or __get&#x2F;__set accessors. That one also messes with a fair bit of code, though it&#x27;s an easy enough thing for an LLM to j...

[LytraX]: I have about 50 old clients with Wordpress websites on a server.
Some of them I created more than a decade ago. Wordpress may do auto updates, but compatibility with plugins and old themes is not there. I am always trying to patch small things to make a site work with a newer PHP version; if it needs more time or even a big refactor&#x2F;replace of plugins&#x2F;theme, then I contact the clients and offer them an upgrade path with a price to pay unless they are paying for continues support. Th...

[TheTrueAres]: Every year we get posts about this. Every year, we need to point out that bug fixes get back ported by others. It seems like many in the open source community forget how open source works. The official release is EOL but very few use the official release instead get their binaries from a third party provider.

--- From hackernews ---

--- Top Comments ---

[Routine8502]: I agree with the responses to him, in that it&#x27;s also fraud. I paid for a certain product. Silently giving me a worse product is, literally, fraud. You would not accept this in any other industry. Can you imagine if you went to buy a high trim current year Camry, and Toyota looked at you and went &quot;hmmm, I don&#x27;t think he&#x27;s a good enough driver to deserve that kind of Camry, I&#x27;m going to give him a beater from ten years ago&quot;?

[matheusmoreira]: It&#x27;s crazy to me that people are actually saying otherwise. I mean, we all discussed this extensively here on HN when Fable first came out. I thought it was public knowledge.  https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=48464732

[827a]: In theory I agree, but in practice there&#x27;s very fine, gray lines between &quot;the model is bad at X&quot;, &quot;the model was made to be bad at X&quot;, and &quot;the model misrepresents its capabilities to deceive you into thinking its good at X when it isn&#x27;t&quot;. Anthropic is probably in category 2; I would believe that they&#x27;re actively sabotaging Public Claude&#x27;s ability to be good at things like AI research in ways that are both obvious and ways that look more like ...

[dowakin]: I was not happy with the &quot;refusal&quot; but at least I knew the reasons and could do something about it... But sabotage is totally different. I spent hours waiting, thinking it was a hard problem and the model seriously didn&#x27;t know how to solve it. Then another LLM, a much &quot;stupider&quot; one, solved the problem in 5 minutes.

[jsemrau]: I am using Claude to participate in Kaggle championships and based on the actual game results, I am starting to think that everything after January 2026 is the same model just repackaged.