---
layout: default
title: "NoModem – LTE on a $5 ESP32-S3: no modem chip, no SIM card"
date: 2026-12-18T05:40:48Z
slug: 2026-12-18-nomodem-lte-on-a-5-esp32-s3-no-modem-chip-no-sim-card
source: hackernews
category: ai-community
ai_score: 8.0
tags: "IoT, LTE, ESP32-S3, Signal Processing, Innovation"
---

# NoModem – LTE on a $5 ESP32-S3: no modem chip, no SIM card

**链接**: https://github.com/jonathanmuller/NoModem

**作者**: goodburb

**发布时间**: 2026-12-18T05:40:48Z

**采集日期**: 2026-12-18


## AI 摘要

A project to implement LTE on an ESP32-S3 without a modem chip, showcasing innovative signal processing capabilities.

## AI 评价

The content discusses a groundbreaking project of implementing LTE on an ESP32-S3 without a dedicated modem chip, which has high technical depth and potential impact. The community discussion is insightful with diverse viewpoints, further increasing the content's value.


## 原文内容


--- Top Comments ---

[userbinator]: This is actually not too surprising, as the low-end have always done most of their signal processing in firmware, so as long as the radio can transmit and receive on the appropriate frequencies (no chance of getting the 850&#x2F;900MHz bands with this) and the CPU is fast enough, this is theoretically possible. Of course, now we have AI to easily turn that theory into practice. Here&#x27;s an ultra-cheap complete 2G GSM phone from 13 years ago; its core SoC costs $2:  https:&#x2F;&#x2F;news.y...

[devsda]: Even in passive listening mode, you can get a rough location estimate based on cell tower information. With both WiFi &amp; Bluetooth in the same chip, by adding a cheap GPS module one can probably build a rough location database covering WiFi+Bluetooth+cell cheaply.

[emj]: Are you allowed to use this in production? There&#x27;s lots of warning that you need to use this in a lab. A 4g lab seems to be a bit expensive [1] ($2k up). I guess a lab with multiple cells is 10x that. 2s to send a small packet is impressive, but it also makes me vary of using this. It seems rather disruptive to the networks... [1]  https:&#x2F;&#x2F;www.ettus.com&#x2F;all-products&#x2F;ub210-kit&#x2F;

[nandgator]: It absolutely has a modem, which is required for radio communication.

[throwaway63467]: That’s a cool project. Didn’t realize you can read the quadrature data directly.