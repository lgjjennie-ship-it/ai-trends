---
layout: default
title: "Tapping Don't Allow did not stop an app from accessing camera in iOS"
date: 2026-12-16T19:19:40Z
slug: 2026-12-17-tapping-don-t-allow-did-not-stop-an-app-from-accessing-camera-in-ios
source: hackernews
category: ai-community
ai_score: 8.0
tags: "iOS security, CVE-2026-86990, camera permission bypass, software engineering, security research"
---

# Tapping Don't Allow did not stop an app from accessing camera in iOS

**链接**: https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/

**作者**: MrFinch

**发布时间**: 2026-12-16T19:19:40Z

**采集日期**: 2026-12-17


## AI 摘要

A security vulnerability in iOS allows apps to bypass camera permission checks, as demonstrated by a new CVE.

## AI 评价

The content discusses a significant security vulnerability in iOS that allows apps to bypass camera permission checks, which is highly relevant for software engineering and security research. The community comments provide insightful analysis and additional details, enhancing the value of the content.


## 原文内容


--- Top Comments ---

[neuralkoi]: If you ever put a Time Limit on the Camera app, you&#x27;ll see that regardless of whether that limit is up, the green dot on the upper right hand corner still appears. When I worked at Apple on the FaceTime team, that privilege or whatever was required to show the green dot, was at the control and helm of whatever app was using the camera. Any process at that level of access (like FaceTime processes) could access the camera, green dot be dammed. I&#x27;m sure things have changed, but it migh...

[hnburnsy]: Floored that the camera indicator is not hardware driven, apparently only the iPhone 18 and Duo enforce it...  https:&#x2F;&#x2F;security.apple.com&#x2F;blog&#x2F;secure-exclaves

[jrmg]: I feel like this should be more up-front in the article: &gt; Apple fixed CVE-2026-86990 on 26 October 2026 in iOS and iPadOS 27.2, 26.7.2 and 18.7.11, macOS 27.2 and 26.7.2, and visionOS 27.2.

[ricardobeat]: The actual hack, since it’s buried under slop: - app requests a `sourceToken` - app opens the measure app, which gets a `sourceToken` for camera access - when returning to app, it requests another `sourceToken`, then walks back the range from the first (they are sequential) and finds the working one (the system doesn’t verify ownership) Note that this requires the user to manually return to the attacking app, as it cant pull itself to the foreground or read the camera while backgrounded.

[pythonRon]: I have a small strip of masking tape that stops my laptop camera dead in its tracks. I also have a 3.5mm jack with no wires attached that do the same for the microphone.