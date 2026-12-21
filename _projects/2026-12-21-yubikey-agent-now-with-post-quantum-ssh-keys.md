---
layout: default
title: "Yubikey-Agent, Now with Post-Quantum SSH Keys"
date: 2026-12-21T01:59:29Z
slug: 2026-12-21-yubikey-agent-now-with-post-quantum-ssh-keys
source: hackernews
category: ai-community
ai_score: 8.0
tags: "post-quantum cryptography, Yubikey, SSH keys, security, cryptography"
---

# Yubikey-Agent, Now with Post-Quantum SSH Keys

**链接**: https://words.filippo.io/yubikey-agent-pqc/

**作者**: todsacerdoti

**发布时间**: 2026-12-21T01:59:29Z

**采集日期**: 2026-12-21


## AI 摘要

Yubikey-Agent now supports post-quantum SSH keys, enhancing security for future cryptographic challenges.

## AI 评价

The content introduces a significant development in post-quantum cryptography by integrating it with Yubikey, which is highly relevant for security and future-proofing systems. The discussion quality is high with 23 comments showing active engagement and diverse viewpoints.


## 原文内容


--- Top Comments ---

[jwr]: I have been using rsa4096 through the OpenPGP app on my Yubikeys for years (drduh&#x27;s guide). I use them for encrypting backups (to multiple keys), SSH&#x2F;mosh Auth, and other purposes. Well supported, safe for the foreseeable future. What am I missing?

[aborsy]: Does anyone know if openssh will support PQ keys bound to Yubikey, by having the ECC part in Yubikey as a FIDO SK key?

[Liskni_si]: Stock OpenSSH and its ssh-agent support Yubikeys out of the box. Presumably this yubikey-agent extends that to these post-quantum key types, but I&#x27;d love to see a discussion (a FAQ entry) explaining whether this will be upstreamed (and if not - why).

[rao-v]: It’s a bit unfortunate that despite us thinking about the whole post quantum hybrid problem for some years now, “new” hardware is still hamstrung like this: “For a fancy new YubiKey 6 we generate: an ssh-mldsa44-ed25519 key with the ML-DSA-44 part in hardware (since the Ed25519 part is perfunctory once ML-DSA is in hardware); and an ecdsa-sha2-nistp384 key in hardware” Surely new hardware should have expected needing to support ML-DSA-44 and P384 (fine ed25519) in hardware? Also given the ori...