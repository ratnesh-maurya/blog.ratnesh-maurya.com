---
title: Parcel 3 Alpha Rust Rewrite and Critical Vite Dev Server Bug
description: >-
  Daily engineering digest covering Parcel 3 in Rust, active exploitation of
  Vite and Citrix flaws, and enterprise AI agent adoption trends.
date: '2026-12-31'
tags:
  - Parcel
  - Vite
  - Citrix
  - Apache Axis
  - Rust
  - CISA KEV
source: tavily
stories: 7
sources:
  - DEV Community
  - InfoQ
  - Stackoverflow
  - OpenAI
  - The New Stack
---

Today's engineering news is dominated by a major shift toward high-performance tooling in Rust alongside urgent security disclosures involving unauthenticated remote code execution bugs in core developer infrastructure. While Parcel 3 delivers massive speedups through a native rewrite, teams must urgently audit network exposures following active exploitation of Vite and Citrix endpoints.

## TL;DR

- **Citrix Cloud Breach Exploits Apache Axis Vulnerability CVE-2026-90436** — An attacker exploited CVE-2026-90436 in Citrix Endpoint Management cloud, prompting mandatory secret rotation.
- **Vite Dev Server Flaw CVE-2026-140097 Exploited Weeks Before Disclosure** — Vite dev server flaw CVE-2026-140097 was actively exploited for weeks before disclosure, leading to credential theft and C2 deployment.
- **Parcel 3 Alpha Released with Full Rust Rewrite and Native Plugins** — Parcel 3 alpha drops Node.js core for a single Rust binary, achieving up to 100x cold build speedups.
- **CISA Adds SonicWall and Movable Type Flaws to KEV Catalog** — CISA added SonicWall SMA1000 and Movable Type flaws to the KEV catalog with a federal patching deadline of December 31.
- **Stack Overflow Pulse Survey Shows AI Agent Adoption at 59% with Human Oversight** — Stack Overflow pulse survey reports AI agent usage at 59%, though 63% of developers restrict agents from running on autopilot.
- **Developer Discussion Examines Transition from Ready-Made AI Agents to Custom Code** — OpenAI community discussion explores the operational thresholds where teams abandon ready-made agent frameworks for custom development.
- **Software factories in 2027 will be dim** — An opinion piece discusses the concept of automated, lights-out software factories for 2027.

---

## Citrix Cloud Breach Exploits Apache Axis Vulnerability CVE-2026-90436

*Top story · Security · DEV Community · 2026-12-30*

![Citrix cloud breach (CVE-2026-90436): who must rotate secrets - DEV Community](https://media2.dev.to/dynamic/image/width=1200,height=627,fit=cover,gravity=auto,format=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2F1jcx6pc8l1u5qyg6506s.png)

An attacker utilized an Apache Axis 1.4 flaw tracked as CVE-2026-90436 with a CVSS score of 9.8 to compromise a Citrix Endpoint Management cloud server on December 24, 2026, copying customer data. The vulnerability allows unauthenticated remote class loading via crafted SOAP error messages.

Citrix fixed the cloud service and rotated managed secrets, but customers must manually rotate credentials configured within the service, including API keys, access tokens, APNs certificates, and Active Directory credentials. Self-hosted XenMobile Server instances require immediate application of the 10.15 RP15 or 10.16 RP10 hotfixes.

**Key facts**

- CVE: CVE-2026-90436 (CVSS 9.8)
- Breach date: December 24, 2026
- Required hotfixes for self-hosted: 10.15 RP15 or 10.16 RP10

**Why it matters:** All Citrix Endpoint Management cloud customers must immediately rotate API keys, access tokens, and certificates, and self-hosted users must apply the specific hotfix.

> An unpatched SOAP library vulnerability led to a Citrix cloud data breach, requiring extensive credential rotation across affected environments.

[🔗 Read more at DEV Community](https://dev.to/ahmedeleuch/citrix-cloud-breach-cve-2026-90436-who-must-rotate-secrets-i6a)

---

## Vite Dev Server Flaw CVE-2026-140097 Exploited Weeks Before Disclosure

*Security · DEV Community · 2026-12-29*

![CVE-2026-140097: attackers were inside Vite dev servers before anyone named the bug - DEV Community](https://media2.dev.to/dynamic/image/width=1200,height=627,fit=cover,gravity=auto,format=auto/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F7c1c9b14-2b80-4568-b963-95e78ee70a28_1280x900.png)

Vite's dev server was actively exploited by threat actors weeks before CVE-2026-140097 (CWE-116, CVSS 9.8 Critical) received its identifier and was added to CISA's KEV catalog on December 11, 2026. The vulnerability stems from improper escaping of virtual module name suffixes derived from incoming request URLs, allowing unauthenticated remote file reads and code execution.

Documented campaigns included the LILITH_VITE_V3 campaign and a Rust binary named cellbudget.exe that concealed shellcode inside battery-chemistry data tables to deploy a Havoc C2 implant and steal AI coding tool credentials. Affected ranges include Vite 4 through 8, with 4.x and 5.x receiving no patches, requiring migrations to supported branches like 6.4.6, 7.3.8, 8.1.7, 8.2.5, or 8.3.7.

**Key facts**

- CVE: CVE-2026-140097 (CVSS 9.8)
- CISA KEV date: December 11, 2026
- Fixed versions: 6.4.6, 7.3.8, 8.1.7, 8.2.5, 8.3.7

**Why it matters:** Immediately upgrade vulnerable Vite installations and assume that any exposed dev server prior to patching experienced credential compromise, particularly for AI coding tools and environment variables.

> Unauthenticated file read vulnerabilities in Vite dev servers were actively exploited in the wild to exfiltrate credentials and deploy command-and-control implants.

[🔗 Read more at DEV Community](https://dev.to/jamesperenchio/cve-2026-140097-attackers-were-inside-vite-dev-servers-before-anyone-named-the-bug-3ffp)

---

## Parcel 3 Alpha Released with Full Rust Rewrite and Native Plugins

*Developer Tools · InfoQ · 2026-12-30*

![Parcel 3 Alpha: Full Rust Rewrite, Native Plugins, and 100x Cold Build Speedup - InfoQ](https://res.infoq.com/news/2026/12/parcel-3-alpha-rust/en/headerimage/generatedHeaderImage-1798044942573.jpg)

The Parcel team released the first alpha of Parcel 3 on 4 November 2026, completely rewriting the zero-configuration bundler in Rust. It runs as a self-contained native binary with zero npm dependencies and an install footprint under 30 MB. Cold build speeds on React Spectrum increased significantly, with a 340-page documentation site building in 810 ms compared to 87.59 s on Parcel 2.

The release introduces support for native plugins written in Rust, Go, Swift, or C, while JavaScript plugins run on an embedded QuickJS runtime. Scope hoisting has been removed, and configuration is now centralized in .parcelrc. Migration paths include installing parcel@next or running parcel3 side-by-side using @parcel/paxrcel3 alongside v2.

**Key facts**

- Alpha released: 4 November 2026
- Install footprint: Under 30 MB
- Docs build time: 810 ms vs 87.59 s on Parcel 2
- Supported plugin languages: Rust, Go, Swift, C

**Why it matters:** Evaluate Parcel 3 for greenfield projects or migration testing using the side-by-side package to benefit from dramatically reduced build times and lower peak memory usage.

> Parcel 3 eliminates its Node.js core in favor of a Rust binary that drastically cuts cold build times and memory consumption.

[🔗 Read more at InfoQ](https://www.infoq.com/news/2026/12/parcel-3-alpha-rust)

---

## CISA Adds SonicWall and Movable Type Flaws to KEV Catalog

*Security · DEV Community · 2026-12-29*

![AXEC Cyber Security Weekly #7: Active Exploitation Is Moving From Edge Devices Into AI Control Planes - DEV Community](https://media2.dev.to/dynamic/image/width=1200,height=627,fit=cover,gravity=auto,format=auto/https%3A%2F%2Flh3.googleusercontent.com%2Fd%2F1-92EFpT8kKLY6iuGryDvzBNwzI5CCaJq)

CISA updated its Known Exploited Vulnerabilities catalog on 28 December 2026 to include SonicWall SMA1000 authentication bypass CVE-2026-152654, Movable Type command injection flaws including CVE-2026-125615 and CVE-2026-139968, and a Rocket Terminal Emulator WebSocket proxy flaw tracked as CVE-2026-155261. Federal agencies face a remediation deadline of 31 December 2026.

Attackers are actively targeting exposed management consoles, cloud integration credentials, and software supply chains. Security advisories urge organizations to patch immediately, isolate administrative interfaces, and review server logs for anomalous activity.

> ⚠️ **Heads up:** Reports regarding ByteDance UI-TARS agent exploitation require validation against project advisories.

**Key facts**

- CISA KEV update date: 28 December 2026
- Federal remediation deadline: 31 December 2026
- Included CVEs: CVE-2026-152654, CVE-2026-125615, CVE-2026-139968, CVE-2026-155261

**Why it matters:** Patch SonicWall, Movable Type, and Rocket Terminal Emulator instances immediately and verify that management consoles are not exposed to untrusted networks.

> Active exploitation is heavily targeting internet-facing management planes and integration credentials across enterprise systems.

[🔗 Read more at DEV Community](https://dev.to/axec/axec-cyber-security-weekly-7-active-exploitation-is-moving-from-edge-devices-into-ai-control-3oh3)

---

## Stack Overflow Pulse Survey Shows AI Agent Adoption at 59% with Human Oversight

*AI Agents & Tooling · Stackoverflow*

![Agents on a leash: Agentic AI remains mostly single-agent and monitored at work - Stack Overflow](https://cdn.stackoverflow.co/images/jo7n4k8s/production/7b0a0d225d84c8f46d24e1c8719b7f6b50948f8e-2400x1260.png?w=1200&h=630&auto=format)

Stack Overflow's latest pulse survey indicates that AI agent usage among developers has nearly doubled from 31% to 59% compared to the annual Developer Survey. Despite enterprise enthusiasm, 63% of technologists rarely or never let agents run entirely on autopilot, and 60% block agents from making unapproved system changes.

The industry is favoring predictable, single-agent workflows, with 68% of respondents avoiding complex multi-agent setups. Popular single-agent tools include GitHub Copilot at 65% and Claude Code at 50%. Developers utilizing multi-agent orchestrations daily reported heavy reliance on Claude Code at 70%, alongside DIY frameworks and vector databases.

**Key facts**

- Survey sample: 1,100 developers and professionals
- Agent usage jump: 31% to 59%
- Autopilot restriction: 63% of developers
- Top single agents: GitHub Copilot (65%), Claude Code (50%)

**Why it matters:** Align AI rollout strategies with developer preference for single-agent workflows backed by strict human oversight rather than full autonomy.

> While developer adoption of AI agents has doubled, engineering teams continue to enforce strict single-agent boundaries and human review.

[🔗 Read more at Stackoverflow](https://stackoverflow.blog/2026/12/24/agents-on-a-leash-agentic-ai-remains-mostly-monitored-at-work)

---

## Developer Discussion Examines Transition from Ready-Made AI Agents to Custom Code

*AI Agents & Tooling · OpenAI · 2026-12-29*

![When did you outgrow a ready- made agent setup and go custom? - Use cases and examples - OpenAI Developer Community](https://us1.discourse-cdn.com/openai1/original/4X/0/4/c/04c8546833f0824a49d21f50e2b08dd44bfd3d05.png)

A discussion thread in the OpenAI Developer Community explores the inflection points where engineering teams outgrow pre-built AI agent templates and frameworks. Contributors examine the motivations for moving to custom API implementations, focusing on the need for granular control over tool invocations, retry logic, high-volume cost and latency management, and specialized logging and tracing capabilities.

**Key facts**

- Platform: OpenAI Developer Community
- Topic: Transitioning from templates to custom agent APIs

**Why it matters:** Use this peer discussion to benchmark your own agent architecture decisions against common production scaling bottlenecks.

> Teams eventually outgrow ready-made agent frameworks when they require tighter control over tool retries, tracing, and high-volume cost optimization.

[🔗 Read more at OpenAI](https://community.openai.com/t/1450925)

---

## Software factories in 2027 will be dim

*Industry · The New Stack · 2026-12-30*

The article discusses the concept that successful software factories in 2027 will operate in a dim or headless manner, relying heavily on automation rather than manual human intervention. The piece serves as an introductory commentary on automated development pipelines.

> ⚠️ **Heads up:** The source content provided is largely boilerplate cookie notice text with no substantive technical body.

**Key facts**

- Target year: 2027
- Theme: Dim software factories

**Why it matters:** No direct engineering action required, as the article contains high-level commentary rather than concrete operational guidance.

> Automated software production pipelines continue to trend toward fully headless operation.

[🔗 Read more at The New Stack](https://thenewstack.io/dim-software-factories-2027)

---

## What to watch

- Adoption rates of Parcel 3 in production as teams evaluate native plugin stability and migration paths from Parcel 2.
- Post-breach credential exposure reports and remediation verification following the Citrix CEM and Vite dev server exploitation campaigns.
- Evolution of enterprise AI agent architectures as teams weigh single-agent human-in-the-loop controls against multi-agent orchestration frameworks.

---

## Sources

- [Citrix Cloud Breach Exploits Apache Axis Vulnerability CVE-2026-90436](https://dev.to/ahmedeleuch/citrix-cloud-breach-cve-2026-90436-who-must-rotate-secrets-i6a) — DEV Community, 2026-12-30
- [Vite Dev Server Flaw CVE-2026-140097 Exploited Weeks Before Disclosure](https://dev.to/jamesperenchio/cve-2026-140097-attackers-were-inside-vite-dev-servers-before-anyone-named-the-bug-3ffp) — DEV Community, 2026-12-29
- [Parcel 3 Alpha Released with Full Rust Rewrite and Native Plugins](https://www.infoq.com/news/2026/12/parcel-3-alpha-rust) — InfoQ, 2026-12-30
- [CISA Adds SonicWall and Movable Type Flaws to KEV Catalog](https://dev.to/axec/axec-cyber-security-weekly-7-active-exploitation-is-moving-from-edge-devices-into-ai-control-3oh3) — DEV Community, 2026-12-29
- [Stack Overflow Pulse Survey Shows AI Agent Adoption at 59% with Human Oversight](https://stackoverflow.blog/2026/12/24/agents-on-a-leash-agentic-ai-remains-mostly-monitored-at-work) — Stackoverflow
- [Developer Discussion Examines Transition from Ready-Made AI Agents to Custom Code](https://community.openai.com/t/1450925) — OpenAI, 2026-12-29
- [Software factories in 2027 will be dim](https://thenewstack.io/dim-software-factories-2027) — The New Stack, 2026-12-30
