---
title: Critical Microsoft IIS Zero-Days and OpenAI GPT-6.3 Astra
description: >-
  Coverage of critical Microsoft IIS and ASP.NET vulnerabilities under active
  attack, OpenAI GPT-6.3 Astra, and TensorFlow entering maintenance mode.
date: '2026-12-12'
tags:
  - Microsoft IIS
  - NemesIIS
  - GPT-6.3 Astra
  - TensorFlow
  - PyTorch
  - CVE-2026-142748
  - Infire
source: tavily
stories: 10
sources:
  - The Register
  - The Hacker News
  - OpenAI
  - Cloudflare Blog
  - Google
  - DEV Community
  - Cncf
---

Engineering teams face a dual pressure today of emergency security patches for Microsoft web servers and major shifts in foundational AI tooling. The most critical risk requires immediate patching of actively exploited remote code execution flaws in IIS and ASP.NET.

## TL;DR

- **Microsoft Issues Emergency Patch for Critical IIS Vulnerability CVE-2026-105519** — Microsoft issued an out-of-band security update for a critical path equivalence RCE vulnerability in IIS under active exploitation.
- **Hackers Probe IIS2Bleed Flaw as NemesIIS Attacks Continue** — Threat actors are probing the IIS2Bleed HTTP.sys vulnerability while NemesIIS exploitation impacts over 3,200 servers.
- **Critical ASP.NET NemesIIS Vulnerability Drives Mass Exploitation** — The critical NemesIIS RCE vulnerability in ASP.NET is under mass exploitation across thousands of hosts following public disclosure.
- **OpenAI Introduces GPT-6.3 Astra Flagship Model** — OpenAI released GPT-6.3 Astra, its new flagship model targeting software engineering, professional work, and agentic coding benchmarks.
- **Microsoft Details Exploitation Vectors for IIS RCE Vulnerability CVE-2026-105519** — Censys estimates tens of thousands of IIS hosts may present login configurations relevant to the emergency CVE-2026-105519 patch.
- **Google Enters TensorFlow 2.22 into Maintenance Mode** — Google announced TensorFlow 2.22 will be its final feature release, putting the ML library into maintenance mode as PyTorch wins adoption.
- **Cloudflare Open-Sources Rust Inference Engine Infire** — Cloudflare open-sourced Infire, its high-performance custom AI inference engine written in Rust, as a reference implementation.
- **Google Cloud Details Agent Topologies for Production Kubernetes Workloads** — Google Cloud published guidance on co-located, decoupled, and multi-agent topologies using GKE, Agent Substrate, and Agent Executor.
- **Developer Benchmark Compares Four LLMs Across 100 Real-World Tasks** — A practical benchmark study evaluated GPT, Gemini, Claude, and an open-source model across 100 real-world engineering tasks.
- **CNCF Announces KubeCon Europe 2027 Schedule for Barcelona** — The CNCF released the schedule for KubeCon + CloudNativeCon Europe 2027, featuring 13 tracks focused on cloud native AI and infrastructure.

---

## Microsoft Issues Emergency Patch for Critical IIS Vulnerability CVE-2026-105519

*Top story · Security · The Register · 2026-12-12*

![Vintage magnifying glass enlarging rows of numbers on a printed cipher page](https://image.theregister.com/5316242.jpg?imageId=5316242&panox=0.00&panoy=0.00&panow=100.00&panoh=100.00&heightx=0.00&heighty=0.00&heightw=100.00&heighth=100.00&width=960&height=432&format=webp&format=jpg)

Microsoft disclosed CVE-2026-105519, a critical remote code execution vulnerability in Internet Information Services arising from improper resolution of path equivalence. Exploitation requires applications to use ASP.NET Forms authentication and configuration-based access restrictions. Unauthenticated attackers can send crafted requests to bypass restrictions or execute code.

The vulnerability was found while investigating another flaw, CVE-2026-142748. Both the US government and Australian Signals Directorate issued urgent warnings for organizations to apply updates immediately.

**Key facts**

- Vulnerability tracked as CVE-2026-105519 with a CVSS score of 8.1
- Discovered by Microsoft staffers Kyle Huang, Yizhou Feng, and Yangzheng Li
- Requires ASP.NET Forms authentication and configuration-based access restrictions

**Why it matters:** Administrators must immediately apply out-of-band updates on internet-facing IIS servers and restart affected systems to mitigate active exploitation.

> Apply the emergency patch to internet-facing IIS servers promptly.

[🔗 Read more at The Register](https://www.theregister.com/security/2026/12/11/another-critical-microsoft-iis-zero-day-under-attack-as-crims-keep-hammering-nemesiis/5316222)

---

## Hackers Probe IIS2Bleed Flaw as NemesIIS Attacks Continue

*Security · The Hacker News · 2026-12-11*

![cybersecurity](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEin47hMwgY4UBy7fbwE3SsXxhhF4eRAEP5nksyD_C2sFvN_LI3F7yhaqBxTXm-wGzk9VvEhXVWwmov-Ip2LKOvcKmmzv629BiqPobp9N4eNhKnsNZ-26NUZ_GbAJLBL3ObFKq0goxR-haG8KNpN1NVGShJFzsqVNMo7jtad5XeDQpZL1Enh754bMBqgcA7l/s727-nu-rw-lo-l85-e365/ThreatLocker-d.jpg)

Security firms detected threat actors probing decoy honeypots for CVE-2026-145705, a high-severity out-of-bounds read in the Windows HTTP.sys driver dubbed IIS2Bleed. The flaw can leak web.config contents including machine keys under specific conditions.

Meanwhile, separate attacks targeting the NemesIIS vulnerability continue across thousands of servers globally, prompting warnings to prioritize December patch deployments.

**Key facts**

- IIS2Bleed tracked as CVE-2026-145705 with a CVSS score of 7.5
- Previdian recorded 61 exploitation scanning attempts from seven unique IP addresses
- Requires HTTP/2 or HTTP/3 enabled and specific web.config settings

**Why it matters:** Engineers must verify that web.config files do not store explicit machine keys and ensure December security updates are applied to mitigate memory-disclosure risks.

> Review web.config configurations and apply Windows security updates immediately.

[🔗 Read more at The Hacker News](https://thehackernews.com/2026/12/hackers-begin-probing-microsoft.html)

---

## Critical ASP.NET NemesIIS Vulnerability Drives Mass Exploitation

*Security · The Hacker News · 2026-12-10*

![cybersecurity](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEin47hMwgY4UBy7fbwE3SsXxhhF4eRAEP5nksyD_C2sFvN_LI3F7yhaqBxTXm-wGzk9VvEhXVWwmov-Ip2LKOvcKmmzv629BiqPobp9N4eNhKnsNZ-26NUZ_GbAJLBL3ObFKq0goxR-haG8KNpN1NVGShJFzsqVNMo7jtad5XeDQpZL1Enh754bMBqgcA7l/s727-nu-rw-lo-l85-e365/ThreatLocker-d.jpg)

CVE-2026-142748, a critical unauthenticated remote code execution vulnerability in the ASP.NET Framework and IIS web server known as NemesIIS, has driven widespread exploitation activity.

Security sensors recorded over 12,390 exploitation attempts globally. Threat actors have leveraged the flaw to acquire persistent ASP.NET machine keys, deploy web shells, and execute enumeration commands.

**Key facts**

- Tracked as CVE-2026-142748 with a CVSS score of 9.8
- Affects Windows Server 2012 through 2025 running IIS with ASP.NET on .NET Framework 3.5 or 4.x
- Over 12,390 exploitation attempts logged from 773 unique IP addresses

**Why it matters:** Because patching does not revoke already-stolen machine keys, systems engineers must rotate machine keys immediately if compromise is suspected.

> Rotate ASP.NET machine keys and apply patches for CVE-2026-142748 immediately.

[🔗 Read more at The Hacker News](https://thehackernews.com/2026/12/critical-aspnet-nemesiis-flaw-under.html)

---

## OpenAI Introduces GPT-6.3 Astra Flagship Model

*AI Models · OpenAI · 2026-12-12*

![Introducing GPT‑6.3 Astra - OpenAI](https://cdn.openai.com/mdx-assets/53ee3208-92f2-4220-bf6a-045fcc4ed950/b6781a03-8322-4fd7-a9bd-4f91a7b61674.d393599c.webp)

OpenAI announced GPT-6.3 Astra as its new flagship model for complex reasoning and tasks. The model scored higher than Gemini 4 Neon and Claude Fable 5.2 on Terminal-Bench 4.1 while running at a fraction of alternative costs.

Benchmarks show GPT-6.3 Astra achieving strong performance across agentic coding, professional work, and software engineering evaluations.

**Key facts**

- Scores 67.3 percent on Terminal-Bench 4.1 at $4.40 per task
- Scores 71.7 percent on Vals Index v2.3 for professional work
- Scores 89.6 percent on Vals Code Migration v1.1

**Why it matters:** Engineering teams evaluating hosted APIs should benchmark GPT-6.3 Astra against existing deployments for automated code migration and agentic coding tasks.

> GPT-6.3 Astra establishes a new cost-performance baseline on agentic coding benchmarks.

[🔗 Read more at OpenAI](https://openai.com/index/introducing-gpt-6-3-astra/)

---

## Microsoft Details Exploitation Vectors for IIS RCE Vulnerability CVE-2026-105519

*Security · The Hacker News · 2026-12-11*

![cybersecurity](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEin47hMwgY4UBy7fbwE3SsXxhhF4eRAEP5nksyD_C2sFvN_LI3F7yhaqBxTXm-wGzk9VvEhXVWwmov-Ip2LKOvcKmmzv629BiqPobp9N4eNhKnsNZ-26NUZ_GbAJLBL3ObFKq0goxR-haG8KNpN1NVGShJFzsqVNMo7jtad5XeDQpZL1Enh754bMBqgcA7l/s727-nu-rw-lo-l85-e365/ThreatLocker-d.jpg)

Following Microsoft's out-of-band patch release for CVE-2026-105519, Censys analyzed exposure data and estimated that roughly 72,000 IIS hosts present login interfaces consistent with Forms authentication.

CISA added the vulnerability to its Known Exploited Vulnerabilities Catalog, requiring federal agencies to take action. Microsoft advised administrators to check servers running classic ASP.NET for exposed machine keys.

**Key facts**

- Censys estimates approximately 2 million total hosts running IIS globally
- Roughly 72,000 IIS hosts present logins consistent with Forms authentication
- CVSS score of 8.1 assigned to CVE-2026-105519

**Why it matters:** Security teams should scan internal and external inventories to identify unpatched IIS servers running classic ASP.NET and rotate compromised machine keys.

> Verify patch status and check for exposed ASP.NET machine keys on IIS servers.

[🔗 Read more at The Hacker News](https://thehackernews.com/2026/12/microsoft-releases-emergency-patch-for.html)

---

## Google Enters TensorFlow 2.22 into Maintenance Mode

*AI Models · The Register · 2026-12-11*

![Vintage magnifying glass enlarging rows of numbers on a printed cipher page](https://image.theregister.com/5316242.jpg?imageId=5316242&panox=0.00&panoy=0.00&panow=100.00&panoh=100.00&heightx=0.00&heighty=0.00&heightw=100.00&heighth=100.00&width=960&height=432&format=webp&format=jpg)

Google released TensorFlow 2.22 with the announcement that the library is entering maintenance mode. Future updates will be restricted exclusively to critical bug fixes, security patches, and dependency updates such as Python v3.14 support.

Google recommended that developers building generative AI applications use the Keras API backed by JAX or PyTorch, while TensorFlow Lite users should migrate to LiteRT.

**Key facts**

- TensorFlow 2.22 supports Python v3.14
- Default package supports Nvidia CUDA 12.5 and cuDNN 9.10
- Separate package supports CUDA 13.0 and cuDNN 9.12

**Why it matters:** Engineering teams maintaining legacy TensorFlow production systems must plan long-term migration strategies to PyTorch, JAX, or LiteRT as feature development ceases.

> TensorFlow feature development has ended; plan migrations for production workloads.

[🔗 Read more at The Register](https://www.theregister.com/ai-and-ml/2026/12/10/pour-one-out-for-tensorflow-as-google-stops-working-on-its-groundbreaking-ml-library/5315937)

---

## Cloudflare Open-Sources Rust Inference Engine Infire

*AI Agents & Tooling · Cloudflare Blog · 2026-12-11*

![Open-sourcing Infire: Lessons from building an inference engine in Rust | Cloudflare Blog](https://blog.cloudflare.com/_emdash/api/media/file/01M9EA2KRJAMD7JVSNAS3FBEEX.png)

Cloudflare developed Infire as an experimental inference engine in Rust to improve GPU throughput and control batching, memory use, and CUDA kernels. Although a generation behind current inference engines regarding newer models, Cloudflare open-sourced the codebase as a reference implementation.

The project previously helped the team explore multi-GPU distribution for models like Llama 4 Scout across H100 hardware.

**Key facts**

- Written in Rust for memory safety and type safety
- Available on GitHub at cloudflareresearch/infire
- Used four H100 GPUs to serve Llama 4 Scout during testing

**Why it matters:** Systems engineers building custom model-serving infrastructure can examine Infire's architecture for handling CUDA kernels, KV caches, and batching.

> Infire provides a reference implementation for type-safe inference engines in Rust.

[🔗 Read more at Cloudflare Blog](https://blog.cloudflare.com/open-sourcing-infire)

---

## Google Cloud Details Agent Topologies for Production Kubernetes Workloads

*Cloud & Infrastructure · Google · 2026-12-11*

![Choose the right topology for AI agents | Google Cloud Blog](https://storage.googleapis.com/gweb-cloudblog-publish/images/Ai_infrastructure.max-2500x2500.jpg)

Engineers deploying AI agents face operational challenges including sandbox isolation, execution security, and budget limits. Google Cloud outlined three production topologies on Google Kubernetes Engine.

The co-located pattern runs the reasoning loop and tools together in a single sandbox for lower latency. Decoupled and multi-agent topologies separate reasoning loops from tool execution environments to protect trust boundaries.

**Key facts**

- Topologies include co-located, decoupled, and multi-agent designs
- Utilizes sandboxes such as gVisor or microVM-backed containers
- References Google open infrastructure projects Agent Substrate and Agent Executor

**Why it matters:** Platform engineers building agent platforms can use these reference topologies to balance execution latency against sandbox security boundaries.

> Match agent topologies to isolation requirements using container sandboxes on Kubernetes.

[🔗 Read more at Google](https://cloud.google.com/blog/topics/ai-infrastructure/choose-the-right-topology-for-ai-agents)

---

## Quick hits

- **[Developer Benchmark Compares Four LLMs Across 100 Real-World Tasks](https://dev.to/katul1512/i-compared-4-llms-on-the-same-100-real-world-tasks-the-cheapest-model-wasnt-necessarily-the-best-1ma2)** (DEV Community) — A practical benchmark study evaluated GPT, Gemini, Claude, and an open-source model across 100 real-world engineering tasks.
- **[CNCF Announces KubeCon Europe 2027 Schedule for Barcelona](https://www.cncf.io/announcements/2026/12/09/cncf-announces-kubecon-cloudnativecon-europe-2027-schedule)** (Cncf) — The CNCF released the schedule for KubeCon + CloudNativeCon Europe 2027, featuring 13 tracks focused on cloud native AI and infrastructure.

---

## What to watch

- Adoption rates of emergency patches for CVE-2026-105519 and remediation of compromised ASP.NET machine keys.
- Enterprise migration paths away from TensorFlow following its transition to maintenance mode.
- Real-world production benchmarks comparing GPT-6.3 Astra against competing frontier models.

---

## Sources

- [Microsoft Issues Emergency Patch for Critical IIS Vulnerability CVE-2026-105519](https://www.theregister.com/security/2026/12/11/another-critical-microsoft-iis-zero-day-under-attack-as-crims-keep-hammering-nemesiis/5316222) — The Register, 2026-12-12
- [Hackers Probe IIS2Bleed Flaw as NemesIIS Attacks Continue](https://thehackernews.com/2026/12/hackers-begin-probing-microsoft.html) — The Hacker News, 2026-12-11
- [Critical ASP.NET NemesIIS Vulnerability Drives Mass Exploitation](https://thehackernews.com/2026/12/critical-aspnet-nemesiis-flaw-under.html) — The Hacker News, 2026-12-10
- [OpenAI Introduces GPT-6.3 Astra Flagship Model](https://openai.com/index/introducing-gpt-6-3-astra/) — OpenAI, 2026-12-12
- [Microsoft Details Exploitation Vectors for IIS RCE Vulnerability CVE-2026-105519](https://thehackernews.com/2026/12/microsoft-releases-emergency-patch-for.html) — The Hacker News, 2026-12-11
- [Google Enters TensorFlow 2.22 into Maintenance Mode](https://www.theregister.com/ai-and-ml/2026/12/10/pour-one-out-for-tensorflow-as-google-stops-working-on-its-groundbreaking-ml-library/5315937) — The Register, 2026-12-11
- [Cloudflare Open-Sources Rust Inference Engine Infire](https://blog.cloudflare.com/open-sourcing-infire) — Cloudflare Blog, 2026-12-11
- [Google Cloud Details Agent Topologies for Production Kubernetes Workloads](https://cloud.google.com/blog/topics/ai-infrastructure/choose-the-right-topology-for-ai-agents) — Google, 2026-12-11
- [Developer Benchmark Compares Four LLMs Across 100 Real-World Tasks](https://dev.to/katul1512/i-compared-4-llms-on-the-same-100-real-world-tasks-the-cheapest-model-wasnt-necessarily-the-best-1ma2) — DEV Community, 2026-12-10
- [CNCF Announces KubeCon Europe 2027 Schedule for Barcelona](https://www.cncf.io/announcements/2026/12/09/cncf-announces-kubecon-cloudnativecon-europe-2027-schedule) — Cncf, 2026-12-10
