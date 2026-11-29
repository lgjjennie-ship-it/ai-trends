---
layout: default
title: "AI 风向: 2026-11-29 (ZH)"
date: 2026-11-29
lang: zh
---

> 从 101 条内容中筛选出 9 条重要资讯。

---

1. [AI 攻破密码学核心难题](#item-1) ⭐️ 9.0/10
2. [FP64、INT8 和 FP4/6/8 数据类型计算效率研究](#item-2) ⭐️ 8.0/10
3. [PHP 终止支持风险影响 WordPress 网站](#item-3) ⭐️ 8.0/10
4. [Lua 作为查询语言](#item-4) ⭐️ 8.0/10
5. [Archive95：早期网络的手工策展存档](#item-5) ⭐️ 8.0/10
6. [Clojure 在运行时重新编程原生应用](#item-6) ⭐️ 8.0/10
7. [2026 开源鸿蒙技术大会宣布举办](#item-7) ⭐️ 8.0/10
8. [鸿蒙 7 推出高性能 AI 大模型](#item-8) ⭐️ 8.0/10
9. [北摩高科 CEO 谈 AI 在高端装备中的应用](#item-9) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [AI 攻破密码学核心难题](https://news.google.com/rss/articles/CBMiYEFVX3lxTE42WWhKdFQ2eGtfMEpYZ3JLTXQ0ZW5UbEtlZjJLWEFMUGo4clBXOWVKQVo3cHJNQkxpeFZXTVhNTng1SHRlNWFmSHRzRWdmclJVNVItYnpidUh1NTZ2WnAzUQ?oc=5) ⭐️ 9.0/10

AI 可能已攻破密码学核心难题，可能对全球金融和政府加密体系产生重大影响。 这一突破可能削弱金融机构和政府使用的加密系统的安全性，导致潜在漏洞。 这一突破的具体性质尚未详细说明，但它涉及 AI 在解决复杂密码学挑战方面取得的进步。

google\_news · ThePaper.cn · 11月29日 12:13

**背景**: Shor 算法是一种量子算法，可以高效地分解整数，可能打破许多当前加密方法。AI 在解决复杂问题方面的能力日益增强，现在可能已扩展到密码学领域。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Shor&#x27;s_algorithm">Shor&#x27;s algorithm</a></li>
<li><a href="https://www.linkedin.com/posts/the-decoder-en_two-teams-solved-the-same-quantum-crypto-activity-7489996620931964928--LZ0">Two teams solved the same quantum crypto problem using...</a></li>
<li><a href="https://www.scientificamerican.com/article/ai-helped-produce-two-proofs-for-the-same-cryptography-problem/">AI helped produce two proofs for the same cryptography problem</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#AI`, `#security`, `#financial systems`, `#government encryption`

---

<a id="item-2"></a>
## [FP64、INT8 和 FP4/6/8 数据类型计算效率研究](https://arxiv.org/abs/2609.37693) ⭐️ 8.0/10

该论文探讨了使用 FP64、INT8 和 FP4/6/8 数据类型进行计算的效率，社区评论提供了额外的见解和关于 GPU 性能与优化的讨论。 这项研究具有重要意义，因为它解决了计算任务中精度与性能之间的平衡问题，影响了 AI 优化以及消费级和数据中心的 GPU 利用率。 研究强调现代 GPU 在低精度数学（FP4、FP6、FP8、INT8）方面表现出色，但在高精度数学（FP64）方面表现不佳，暗示通过模运算可能进行优化。

hackernews · peter\_d\_sherman · 11月29日 06:58 · [社区讨论](https://news.ycombinator.com/item?id=50685643)

**背景**: FP64（双精度）在主流浮点格式中提供最高精度，而 INT8 和 FP4/6/8 是用于高效 AI 计算的较低精度类型。现代 GPU 针对后者进行了优化，导致在 FP64 任务中存在性能差距。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Double-precision_floating-point_format">Double-precision floating-point format - Wikipedia</a></li>
<li><a href="https://www.exxactcorp.com/blog/hpc/what-is-fp64-fp32-fp16">Defining Floating Point Precision - What is FP64, FP32, FP16?</a></li>
<li><a href="https://www.exxactcorp.com/blog/hpc/what-is-fp8-fp6-fp4">What is FP8, FP6, FP4? | Exxact Blog - exxactcorp.com</a></li>

</ul>
</details>

**社区讨论**: 社区评论讨论了 AI 优化神经元函数的潜力，以及 NVIDIA GPU 上软件和硬件 FP64 实现的性能差异。

**标签**: `#computational efficiency`, `#data types`, `#GPU performance`, `#AI optimization`, `#deep learning`

---

<a id="item-3"></a>
## [PHP 终止支持风险影响 WordPress 网站](https://adamgreenough.net/blog/wordpress-php-versions/) ⭐️ 8.0/10

超过 50% 的 WordPress 网站正在运行将在 1 月终止支持的 PHP 版本，这带来了重大的安全风险。 这种情况突显了一个关键的安全漏洞，影响大量网站，可能使它们暴露于攻击和数据泄露的风险中。 1 月将终止支持的 PHP 版本不再接收安全更新，使网站容易受到已知漏洞和攻击的影响。

hackernews · xadz · 11月29日 01:14 · [社区讨论](https://news.ycombinator.com/item?id=50683972)

**背景**: EOL（终止支持）软件是指不再接收更新或支持的版本，这会带来安全风险。托管平台即使在官方弃用后也常常滞后更新 PHP 版本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://nhimg.org/glossary/end-of-life-software/">What Is End-of-life software? Definition &amp; Examples</a></li>
<li><a href="https://www.computerhope.com/jargon/e/eol.htm">What Is EOL? - Computer Hope What is EOL (End-of-Life) Software? Risks &amp; Mitigation Strategies What is end-of-life (EOL) software? Meaning &amp; security risk ... What Does EOL Mean? EOL Full Form and Meaning in Software End-of-Life Software: Definition, Management, &amp; Best ... What Does “End of Life” Mean for Software and Windows 10 ...</a></li>

</ul>
</details>

**社区讨论**: 评论指出，由于插件和主题的兼容性问题，更新旧 PHP 版本存在挑战，托管提供商的更新速度也较慢。

**标签**: `#PHP`, `#WordPress`, `#Security`, `#WebDevelopment`, `#Deprecation`

---

<a id="item-4"></a>
## [Lua 作为查询语言](https://remy.wang/blog/lua-ql.html) ⭐️ 8.0/10

这篇博客探讨了 Lua 作为查询语言的使用，讨论了它的功能，并将其与其他语言和 DSL 进行了比较。 这很重要，因为 Lua 的灵活性和可嵌入性使其成为查询语言的独特选择，可能会影响开发人员如何处理数据操作。 值得注意的是，Lua 缺乏对&lt;和==等比较运算符的内置重载功能，这突出了它与更传统查询语言的差异。

hackernews · remywang · 11月29日 00:09 · [社区讨论](https://news.ycombinator.com/item?id=50683565)

**背景**: Lua 是一种轻量级、高性能的脚本语言，专为嵌入式使用而设计，以其简单性和与其他系统的易于集成而闻名。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Lua">Lua - Wikipedia</a></li>
<li><a href="https://www.lua.org/about.html">About - Lua The Programming Language Lua What Is Lua Programming and What Is It Used For? - Coursera What is Lua Used For? - GeeksforGeeks What Is Lua? - Computer Hope Lua in 100 Seconds - YouTube</a></li>

</ul>
</details>

**社区讨论**: 社区成员讨论了 Lua 作为查询语言的优缺点，将其与 Janet、Tarantool 和 Prolog 进行比较，并分享了个人经验。

**标签**: `#Lua`, `#query language`, `#programming`, `#DSL`, `#community discussion`

---

<a id="item-5"></a>
## [Archive95：早期网络的手工策展存档](https://archive95.net/) ⭐️ 8.0/10

Archive95 是一个手工策展的网页存档，保存了约 270,000 个早期网页和文件，提供了与自动化抓取不同的视角。 它提供了一个独特且精心策展的早期网络视角，补充了现有的资源如 Wayback Machine，并提供了对网络形成年份的见解。 存档具有全文搜索工具、存档域的目录浏览器，并支持像 Cello 这样的极早期浏览器的连接。

hackernews · WumboSpasm · 11月28日 21:17 · [社区讨论](https://news.ycombinator.com/item?id=50682132)

**背景**: 早期网络缺乏全面的保存工作，许多页面和文件被自动化爬虫丢失或忽视。Archive95 通过从 CD-ROM、浏览器缓存和其他罕见来源手动策展数据来填补这一空白。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Cello_%28web_browser%29">Cello (web browser) - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/WorldWideWeb">WorldWideWeb - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 社区评论强调了 Archive95 与互联网存档之间的区别，讨论了对早期网络的怀旧反思，并指出了现有存档中的空白。

**标签**: `#web archive`, `#early web`, `#Internet history`, `#digital preservation`

---

<a id="item-6"></a>
## [Clojure 在运行时重新编程原生应用](https://github.com/RiccardoSottini/AffrescoUI) ⭐️ 8.0/10

一种新的方法允许在 Clojure 中重新编程正在运行的原生应用，能够在不重新启动应用程序的情况下进行动态修改和更新。 这项创新对软件工程和人工智能具有重要意义，因为它提供了一种灵活高效的方法来实时增强和维护应用程序，有可能彻底改变软件的开发和部署方式。 该技术利用 Clojure 的动态特性，并与人工智能集成，以在运行时修改应用程序，尽管它在未类型化、宏密集型代码和 TypeScript 集成方面面临挑战。

hackernews · RiccardoSottini · 11月28日 14:09 · [社区讨论](https://news.ycombinator.com/item?id=50677861)

**背景**: Clojure 是一种在 JVM 上运行的功能型编程语言，以其简单性和强大的功能而闻名。传统上重新编程原生应用需要重启，但这种方法旨在通过动态、实时更新来改变这一点。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://clojure.org/">Clojure</a></li>
<li><a href="https://www.theknowledgeacademy.com/blog/what-is-clojure/">What is Clojure ? All You Need To Know</a></li>

</ul>
</details>

**社区讨论**: 社区评论强调了像 Smalltalk 这样的自修改系统的潜力，并讨论了使用 Clojure 进行动态应用重新编程的可行性和好处，有些人指出了未类型化代码和 TypeScript 集成方面的挑战。

**标签**: `#Clojure`, `#AI`, `#Reprogramming`, `#Native Apps`, `#Software Engineering`

---

<a id="item-7"></a>
## [2026 开源鸿蒙技术大会宣布举办](https://news.google.com/rss/articles/CBMicEFVX3lxTE8tRGFvNkp3aXJXNTVUem9oekFjYk1TS0RVR2hJSXNPV3R2SGI4M05kYW5hdmp0VjhyWV9aR25RUW9OLWtpNmg3ZFNERGxkLU1rVFhRRWpVLWU0clZPUGd1ZzN1anVPb2J1WmVLTGR5NVY?oc=5) ⭐️ 8.0/10

2026 开源鸿蒙技术大会将是一个重点关注推进 AI 操作系统的重要活动。 这次大会意义重大，旨在汇聚行业领袖和研究人员，推动 AI 操作系统的创新。 这次大会可能会展示开源鸿蒙的最新发展及其在 AI 中的应用。

google\_news · 中国科技网 · 11月29日 08:19

**背景**: 开源鸿蒙是由开放原子基金会开发的一个开源分布式操作系统框架，专为具有分布式功能的智能设备设计。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/OpenHarmony">OpenHarmony</a></li>
<li><a href="https://grokipedia.com/page/OpenHarmony">OpenHarmony</a></li>

</ul>
</details>

**标签**: `#AI`, `#OpenHarmony`, `#Operating Systems`, `#Technology Conference`, `#China`

---

<a id="item-8"></a>
## [鸿蒙 7 推出高性能 AI 大模型](https://news.google.com/rss/articles/CBMicEFVX3lxTE5oS3ZUZjBjNUJ3dkljdTluUHRtUW5LeENnYWtUSVBIbVhNRWFfT3N5VFpybFVLNUVLb1Via0JBTTVTYkNUb21DSGtza1hrN3Y2MndmOEVyS05ELThKdHRmUFo0SUdFc2lFZ3o5LWs0NUg?oc=5) ⭐️ 8.0/10

鸿蒙 7 推出了一款高性能 AI 大模型，该模型已基于超过 30 亿个场景进行训练。 这一发展标志着 AI 能力的重要进步，可能影响依赖先进 AI 解决方案的各个行业和用户。 该模型在大量场景上的训练表明其在处理多样化任务方面的多功能性和鲁棒性。

google\_news · www.zqrb.cn · 11月29日 11:19

**背景**: AI 大模型（或 LLM）是先进的计算系统，旨在基于大量训练数据理解和生成类人文本。它们被用于从聊天机器人到复杂数据分析等各种应用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.wayeasoft.com/blog/ai-for-manager-system/01-what-llms-really-are/">大 模 型 到底 是 什 么 ：它不 是 搜索引擎，也不只 是 聊天机器人 - 唯易科技</a></li>

</ul>
</details>

**标签**: `#HarmonyOS`, `#AI`, `#Large Model`, `#Technology`, `#Innovation`

---

<a id="item-9"></a>
## [北摩高科 CEO 谈 AI 在高端装备中的应用](https://news.google.com/rss/articles/CBMiZkFVX3lxTE5FYk9PbGFVcGtPUlVhTnZLMmpFMHNwd2xRMno2UWtELTRhdUNDNDI5ZlRILUpfaHFBeTlkcHFGNHAycFo5S2ZyREVEVHFjcG52clR4dkthY2JwcXU4NHBUTl9LWWl1Zw?oc=5) ⭐️ 8.0/10

北摩高科董事长、总经理张天闯强调‘可信、可用’的 AI 在重塑高端装备研发中的重要作用。 对可靠、实用 AI 的关注对技术和工程行业具有重要意义，将影响未来的创新和应用。 ‘可信、可用’AI 的概念强调了 AI 系统既需要可靠也需要适用于实际应用的需求。

google\_news · 东方财富 · 11月29日 11:22

**背景**: 可信 AI 指的是可靠、透明和安全的系统，而可用 AI 则侧重于实际场景中的实用性和效率。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://zh.wikipedia.org/wiki/%E4%BA%BA%E5%B7%A5%E6%99%BA%E8%83%BD">人工智能 - 维基百科，自由的百科全书</a></li>
<li><a href="https://www.ibm.com/cn-zh/think/topics/artificial-intelligence">什么是人工智能 (AI)？| IBM</a></li>

</ul>
</details>

**标签**: `#AI`, `#high-end equipment`, `#innovation`, `#technology`, `#engineering`

---