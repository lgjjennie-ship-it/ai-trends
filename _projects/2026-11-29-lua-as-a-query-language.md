---
layout: default
title: "Lua as a Query Language"
date: 2026-11-29T00:09:06Z
slug: 2026-11-29-lua-as-a-query-language
source: hackernews
category: ai-community
ai_score: 8.0
tags: "Lua, query language, programming, DSL, community discussion"
---

# Lua as a Query Language

**链接**: https://remy.wang/blog/lua-ql.html

**作者**: remywang

**发布时间**: 2026-11-29T00:09:06Z

**采集日期**: 2026-11-29


## AI 摘要

The blog post explores the use of Lua as a query language, discussing its capabilities and comparing it with other languages and DSLs.

## AI 评价

The content discusses Lua as a query language, which is a novel and technically deep topic. The engagement score and the quality of comments indicate a high level of community interest and insightful discussion.


## 原文内容


--- Top Comments ---

[shakna]: &gt; Sadly comparisons like &lt; and == cannot be overloaded in Lua :( You can overload == in 5.3. Before that, there was a slightly-less-overloadable __eq method. But as of 5.3, as long as the bound __eq method is the same underlying function, it will be called. I assume you meant instead, that the return value of the comparison is always coerced to a boolean, so you can&#x27;t re-use it to get arbitrary infix operators? For that sort of thing, I&#x27;ve used Mike Pall&#x27;s hack in the pas...

[phillc73]: A little while ago I had a similar itch, but my query language at home happened to be Janet[1]. It&#x27;s built over DuckDB and Rayforce[2]. Single query, either engine. [1]  https:&#x2F;&#x2F;github.com&#x2F;jennystats&#x2F;janet-query  [2]  https:&#x2F;&#x2F;github.com&#x2F;RayforceDB&#x2F;rayforce

[PinkSheep]: Tarantool[1] has been using Lua for the queries since inception. Eventually 3rd party users complained enough that they added a SQL as a query frontend. [1]:  https:&#x2F;&#x2F;en.wikipedia.org&#x2F;wiki&#x2F;Tarantool

[hoppp]: The SQL is more readable for me, but I am very used to looking at that.

[inkyoto]: There has been no shortage of query and SQL-like DSL&#x27;s in different programming languages; however, when it comes to querying, Prolog is heavily underrated. The interesting property of Prolog is that it needs neither a DSL nor a differentiation between input and output parameters at the level of its relational predicates. Joins, filtering, projection and grouping can all also be expressed using native Prolog constructs. The same Prolog query can also be run in both directions, including ...