---
title: Anthropic's Rattle Language and OpenAI's GPT-Live-1.2
description: >-
  Daily digest covering Anthropic's new Rattle verification language, OpenAI's
  GPT-Live-1.2 full-duplex video models, and recent industry news.
date: '2026-12-20'
tags:
  - Rattle
  - Anthropic
  - GPT-Live-1.2
  - OpenAI
  - Mistral AI
  - Gemini Live
  - Claude Conjectures
source: tavily
stories: 7
sources:
  - The New Stack
  - Latent
  - OpenAI
  - Amazon
  - DEV Community
---

As autonomous coding agents and multimodal real-time voice architectures push deeper into production, verification and integration move to the forefront. Anthropic's new Rattle language attempts to bring formal verification into the build process, while OpenAI rolls out GPT-Live-1.2 with full-duplex video.

## TL;DR

- **Anthropic releases Rattle, a Rust-like language with formal verification** — Anthropic released Rattle, a Rust-like programming language incorporating formal verification into the build process.
- **New Duplex AI Models Released by OpenAI, Google, and Thinking Machines** — Recent releases include OpenAI's GPT-Live-1.2, Google's Gemini Live Duplex 1, and Thinking Machines' Inkling Interaction.
- **Anthropic Announces Claude Conjectures and Unreleased Model 7 Performance** — Anthropic announced Claude Conjectures following an 11-week biology research campaign generating 2.3 million leads.
- **OpenAI Introduces GPT-Live-1.2 with Native Full-Duplex Video Support** — OpenAI launched GPT-Live-1.2 with native full-duplex video, screen sharing, and expanded voice options.
- **AWS Security Bulletin Links to PHP Foundation Security Releases** — AWS published a security reference notice pointing to PHP Foundation security releases from December 17, 2026.
- **DEV Community Post Details Mistral AI 5 Nano and Flash Specifications** — A technical breakdown discusses Mistral 5 Nano (95B/7B) and Flash (422B/24B) architectures and licensing details.
- **OpenAI Updates Usage Policies Effective December 17, 2026** — OpenAI updated its usage policies effective December 17, 2026, outlining safety guardrails and prohibited activities.

---

## Anthropic releases Rattle, a Rust-like language with formal verification

*Top story · Developer Tools · The New Stack · 2026-12-19*

![Anthropic built a programming language to verify AI-generated code — but there's a catch - The New Stack](https://cdn.thenewstack.io/media/2026/12/b74f5407-erwan-hesry-atpgq-1pdru-unsplash-scaled.jpg)

Anthropic has released Rattle, a Rust-like programming language that incorporates formal verification into the build process to verify AI-generated code. The language is designed around the expectation that LLMs will write most software, generating mathematical proofs alongside implementations to establish correctness down to executable machine code. In preliminary benchmarks, a verified zlib implementation achieved about 1.5 times the whole-file decompression speed of libdeflate.

Function contracts written in AnTT, Anthropic's proof assistant, become proof obligations over the compiler intermediate representation. Verified backends preserve MIR semantics when generating x86 Linux executables, allowing optimizations like omitting runtime bounds checks where valid indices are proven. Failed proofs block the build unless disabled via Bazel or the --unproved flag. Anthropic includes two Agent Skills, rattle and antt, for implementations and proofs.

The threat model acknowledges that the unverified compiler frontend can silently miscompile programs, and stale AnTT caches have allowed false statements to pass verification. Anthropic tested the system on an AMD EPYC 9R45 Zen 5 processor using 42 held-out files.

> ⚠️ **Heads up:** Anthropic's threat model acknowledges that the unverified compiler frontend can silently miscompile programs.

**Key facts**

- Rattle is a Rust-like language with integrated formal verification.
- Verified zlib implementation achieved 1.5x decompression speed of libdeflate in benchmarks.
- Ran on an AMD EPYC 9R45 Zen 5 processor using 42 held-out files.
- Failed proofs block the build unless overridden via Bazel or --unproved.

**Why it matters:** Engineering teams reviewing AI-generated code can use Rattle to enforce mathematical proofs during compilation, reducing regression risks when agents modify performance-critical systems.

> Rattle binds formal verification directly into the build pipeline, though unverified frontends and stale caches remain risk factors.

[🔗 Read more at The New Stack](https://thenewstack.io/anthropic-rattle-verified-language)

---

## New Duplex AI Models Released by OpenAI, Google, and Thinking Machines

*AI Models · Latent · 2026-12-19*

![Live Duplex AI from OpenAI, Google, and Thinking Machines, under minimum wage! Plus: Atlassian CEO pod — Latent Space](https://latent.space/og/card/post/ainews-gpt-live-1-2/b6828099751af8362e907b9db563d8493a38eb2c339b7099910d29fe4caede3b.png)

Recent model releases feature expanding capabilities in full-duplex audio and video interaction. OpenAI introduced GPT-Live-1.2, extending its full-duplex audio architecture to video with a new speech_eagerness setting and multimodal delegation supporting up to 8 sampled video frames and 15 seconds of audio.

Google debuted Gemini Live Duplex 1, which hit number one on the Artificial Analysis Speech-to-Speech Index with a score of 90.9, launched alongside the production model Live 1 supporting 70+ languages and 2,000+ voices. Meanwhile, Thinking Machines released Inkling Interaction, a 410B-total and 11.6B-active model capable of conversation while coordinating tool calls and backend tasks.

**Key facts**

- Gemini Live Duplex 1 scored 90.9 on the Artificial Analysis Speech-to-Speech Index.
- Inkling Interaction features 410B total parameters with 11.6B active.
- GPT-Live-1.2 supports up to 8 sampled video frames and 15 seconds of user audio in delegation mode.

**Why it matters:** Developers building real-time voice and video applications can leverage new duplex APIs to handle conversational interruptions and backend task delegation seamlessly.

> Multimodal full-duplex models are rapidly expanding across providers with native video processing and asynchronous delegation.

[🔗 Read more at Latent](https://latent.space/p/ainews-gpt-live-1-2)

---

## Anthropic Announces Claude Conjectures and Unreleased Model 7 Performance

*AI Models · Latent · 2026-12-18*

![Claude Conjectures — up to $100M to test hypotheses from 2.3 million AI-generated leads — Latent Space](https://latent.space/og/card/post/ainews-claude-conjectures/24fe7262387d91e761e586c5114485fe63058869b8c1218e937d8ed6d4d09e97.png)

Anthropic announced Claude Conjectures, detailing an 11-week research campaign across public genomic and protein data. Out of 2.3 million estimated unique research leads generated by Claude agents, 331,000 were investigated, 60,000 posted for human review, 690 reviewed by 17 scientists, and 270 manually curated for the study.

The catalog includes 44 conjectures on genetic codes, such as marine protists encoding mitochondrial prolines with four-base codons and a potential 23rd genetically encoded amino acid in soil bacteria. Benchmarks in Figure S7b indicate that a single unreleased Model 7 agent generated more top-rated leads in 24 hours than 100 Opus 5.5 agents.

**Key facts**

- Campaign started from 2.3 million research leads, resulting in 270 curated conjectures.
- Includes 44 conjectures about genetic codes.
- A single unreleased Model 7 agent outperformed 100 Opus 5.5 agents in lead generation over 24 hours.

**Why it matters:** Advances in frontier agent architectures show massive efficiency gains in automated hypothesis generation for scientific research.

> Model 7 agents demonstrate scale-up capabilities in automated biological discovery workflows.

[🔗 Read more at Latent](https://latent.space/p/ainews-claude-conjectures)

---

## OpenAI Introduces GPT-Live-1.2 with Native Full-Duplex Video Support

*AI Models · OpenAI · 2026-12-18*

![Introducing GPT-Live-1.2 with full-duplex video | OpenAI](https://images.ctfassets.net/kftzwdyauwt9/6ovMGFKAgBbIuf1Mm3ScD0/1df26d1f3c8dad304b3451ec3dee6e3f/chatgpt-voice-cup-social.png?w=1600&h=900&fit=fill)

OpenAI introduced GPT-Live-1.2, a voice model featuring native support for full-duplex video and screen sharing on iOS and Android. The model allows ChatGPT to listen, speak, and see concurrently, handling tasks like step-by-step assembly guidance and real-time translation.

GPT-Live-1.2 is the default voice model for Plus, Pro, Business, and Enterprise users, while GPT-Live-1.2 Quip serves Free and Go users. The release expands total voice offerings to 41 unique voices across 11 languages in ChatGPT and 40 voices in the API.

**Key facts**

- Default voice model for Plus, Pro, Business, and Enterprise tiers.
- Supports 41 unique voices across 11 languages in ChatGPT and 40 voices in the API.
- Processes speech and video frames simultaneously.

**Why it matters:** Developers can integrate real-time video and audio streams directly into applications via the updated OpenAI API.

> GPT-Live-1.2 brings continuous multimodal perception and screen sharing to consumer apps and API integrations.

[🔗 Read more at OpenAI](https://openai.com/index/introducing-gpt-live-1-2)

---

## AWS Security Bulletin Links to PHP Foundation Security Releases

*Cloud & Infrastructure · Amazon · 2026-12-18*

AWS published a security bulletin pointing to PHP Foundation Security Releases issued on December 17, 2026, as part of its ongoing security updates and platform documentation notices.

**Key facts**

- Bulletin date: December 17, 2026.
- Source reference: PHP Foundation security releases.

**Why it matters:** Infrastructure operators running PHP should review and apply the latest security patches referenced by the foundation.

> Keep PHP runtime deployments updated in accordance with the latest foundation security advisories.

[🔗 Read more at Amazon](https://aws.amazon.com/security/security-bulletins/2026-232-aws)

---

## DEV Community Post Details Mistral AI 5 Nano and Flash Specifications

*AI Models · DEV Community · 2026-12-18*

A technical overview on DEV Community analyzes Mistral AI 5 Nano (95B total / 7B active) and Flash (422B total / 24B active) models, discussing NVIDIA Nemotron specifications, Artificial Analysis coding gaps, vLLM forks, and licensing conditions.

> ⚠️ **Heads up:** Sourced from a community blog post analysis.

**Key facts**

- Mistral 5 Nano features 95B total parameters and 7B active.
- Mistral Flash features 422B total parameters and 24B active.

**Why it matters:** Engineers evaluating open-weight deployments should review parameter sizing and serving constraints for Mistral 5 models.

> Mistral 5 Nano and Flash offer distinct parameter configurations for sparse active execution.

[🔗 Read more at DEV Community](https://dev.to/axrisi/mistral-ai-5-nano-and-flash-95b-cyber-efficiency-coding-gaps-and-the-1b-license-4ggm)

---

## OpenAI Updates Usage Policies Effective December 17, 2026

*Security · OpenAI · 2026-12-18*

![Usage policies | OpenAI](https://images.ctfassets.net/kftzwdyauwt9/fb2e7b84-2fbc-4921-747e7d063269/f5a3a7cd3aa500c949ec5541ae4d71a6/usage-policies.png?w=1600&h=900&fit=fill)

OpenAI released updated usage policies effective December 17, 2026. The rules mandate protections against threats, harassment, self-harm, CBRNE weapons development, malicious cyber activity, and the development or improvement of attacks on widely used cryptography.

**Key facts**

- Effective date: December 17, 2026.
- Prohibits malicious cyber activity and attacks on cryptography systems.

**Why it matters:** Engineers building enterprise applications on OpenAI models must ensure compliance with updated prohibited use clauses, particularly regarding security and cryptography.

> Compliance guardrails strictly prohibit using OpenAI services for cyber attacks or weakening cryptographic protections.

[🔗 Read more at OpenAI](https://openai.com/policies/usage-policies)

---

## What to watch

- Adoption rates of Anthropic's Rattle language and whether unverified frontend miscompilation risks are mitigated in production pipelines.
- Real-world developer adoption and latency benchmarks for OpenAI's GPT-Live-1.2 video and audio API integrations.
- Experimental validation results for the biological hypotheses generated by Claude Conjectures.

---

## Sources

- [Anthropic releases Rattle, a Rust-like language with formal verification](https://thenewstack.io/anthropic-rattle-verified-language) — The New Stack, 2026-12-19
- [New Duplex AI Models Released by OpenAI, Google, and Thinking Machines](https://latent.space/p/ainews-gpt-live-1-2) — Latent, 2026-12-19
- [Anthropic Announces Claude Conjectures and Unreleased Model 7 Performance](https://latent.space/p/ainews-claude-conjectures) — Latent, 2026-12-18
- [OpenAI Introduces GPT-Live-1.2 with Native Full-Duplex Video Support](https://openai.com/index/introducing-gpt-live-1-2) — OpenAI, 2026-12-18
- [AWS Security Bulletin Links to PHP Foundation Security Releases](https://aws.amazon.com/security/security-bulletins/2026-232-aws) — Amazon, 2026-12-18
- [DEV Community Post Details Mistral AI 5 Nano and Flash Specifications](https://dev.to/axrisi/mistral-ai-5-nano-and-flash-95b-cyber-efficiency-coding-gaps-and-the-1b-license-4ggm) — DEV Community, 2026-12-18
- [OpenAI Updates Usage Policies Effective December 17, 2026](https://openai.com/policies/usage-policies) — OpenAI, 2026-12-18
