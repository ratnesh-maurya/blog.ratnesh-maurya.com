---
title: Amazon Releases Ergo Open-Weight Model and Anthropic Fixes
description: >-
  Amazon debuts its 1.1-trillion parameter open-weight Ergo model at re:Invent,
  while Anthropic patches an 18-year-old server firmware vulnerability.
date: '2026-12-02'
tags:
  - Ergo
  - Anthropic
  - Claude
  - Bedrock
  - Trainium
  - KubeRay
  - EDK II
source: tavily
stories: 8
sources:
  - TechCrunch
  - Anthropic
  - WIRED
  - InfoQ
  - DEV Community
---

The intersection of open-weight scaling and foundational security auditing defines today's updates, led by Amazon's massive new model release and AI-discovered firmware patches. Engineers must weigh hardware lock-in against data privacy as infrastructure and model boundaries shift.

## TL;DR

- **Amazon launches Ergo, a 1.1 trillion-parameter open-weight model** — Amazon announced Ergo, a 1.1 trillion-parameter open-weight model optimized for agentic and long-horizon tasks.
- **Anthropic discovers and patches 18-year-old remote code execution flaw in EDK II** — Anthropic used an internal research model to uncover CVE-2026-97631, a remote code execution vulnerability present in EDK II since 2008.
- **Amazon positions Ergo as a capable open-weight frontier alternative** — Amazon's Ergo uses a mixture-of-experts architecture activating 55 billion parameters during inference.
- **AWS brings Anthropic Claude on-premises via AI Factories and Bedrock** — AWS and Anthropic announced that enterprises can run Claude in their own data centers using AWS AI Factories and Nitro v7.
- **CNCF accepts KubeRay as a sandbox project for distributed workloads** — The CNCF accepted KubeRay as a sandbox project to govern Kubernetes-native management of Ray clusters and jobs.
- **Five open-source developer tools released for Azure and Copilot workflows** — A curated overview highlights five open-source tools aimed at improving Azure architecture diagrams and Copilot coding workflows.
- **OpenAI releases safety principles advocating for capability thresholds** — OpenAI executives proposed capability thresholds based on perplexity, following a training pause prompted by security incidents.
- **Comparison of six software composition analysis tools for dependency security** — An analysis compares six SCA alternatives to Black Duck, highlighting tools like Aikido Security and Mend SCA.

---

## Amazon launches Ergo, a 1.1 trillion-parameter open-weight model

*Top story · AI Models · TechCrunch · 2026-12-01*

![AI exhaust](https://techcrunch.com/wp-content/uploads/2026/12/ai-exhaust.png?w=1024)

Amazon introduced Ergo, its first internally developed open-weight AI model featuring 1.1 trillion parameters and built for long-horizon tasks like coding and agent workflows. Enterprises can run the model on their own infrastructure using tools like SGLang and vLLM, or via AWS Bedrock.

Running on AWS Trainium3 chips through Bedrock, Ergo achieves over 400 output tokens per second, with a turbo mode reaching 2,200 output tokens per second. Amazon designed the model to allow enterprises to protect their data and prompts from context exhaust while offering a lower cost alternative to proprietary models.

**Key facts**

- 1.1 trillion parameters
- 400+ output tokens per second on Trainium3
- 2,200 tokens per second in turbo mode
- Developed over approximately six months

**Why it matters:** Evaluate Ergo against proprietary reasoning models to determine if its cost-per-task and token throughput meet production requirements for agentic workflows on AWS infrastructure.

> Ergo gives AWS users a high-throughput, open-weight option for agentic tasks designed to keep enterprise prompts private.

[🔗 Read more at TechCrunch](https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/)

---

## Anthropic discovers and patches 18-year-old remote code execution flaw in EDK II

*Security · Anthropic · 2026-11-30*

![Finding and fixing an 18-year-old vulnerability in server firmware \ Anthropic](https://assets.claude.com/375c71c81c81be5df3899a85f4caec562ccdfe6e.jpg)

Using an unreleased internal research model, Anthropic discovered a remote code execution vulnerability, CVE-2026-97631, in the TianoCore EDK II network-boot driver. The flaw dates back to April 2008 and affected every EDK II release prior to patching.

The vulnerability allows an unauthenticated attacker delivering a crafted ICMP error message during PXE network boot to corrupt firmware memory and execute code before the operating system loads. A fix was merged into reference code on October 15 after independent discovery by Anthropic and Google.

**Key facts**

- Identified CVE-2026-97631 in TianoCore EDK II
- Flaw present in codebase for 18 years since April 2008
- Rated 9.5 out of 10 under CVSS 4.0

**Why it matters:** Infrastructure teams should audit server firmware versions and isolate network boot segments to mitigate unpatched pre-boot vulnerabilities.

> AI-assisted code review can uncover multi-decade firmware vulnerabilities, highlighting the urgency of rapid patching and network isolation.

[🔗 Read more at Anthropic](https://www.anthropic.com/research/server-firmware-vulnerability)

---

## Amazon positions Ergo as a capable open-weight frontier alternative

*AI Models · WIRED · 2026-12-01*

![Trainium3SR](https://media.wired.com/photos/6b0f028f18a8cf8c7ea0605b/4:3/w_2560%2Cc_limit/image%2520(1)

Ergo utilizes a mixture-of-experts architecture, activating only 55 billion of its 1.1 trillion parameters during runtime to optimize efficiency. AWS executives position the model as a powerful domestic open-weight alternative to closed models from OpenAI and Anthropic.

According to Amazon's internal benchmarks, Ergo is 10 percent cheaper to run than Kimi K3.1 Pro and a tenth of the cost of Claude Opus 5.5, while offering faster execution speeds. The release aims to mitigate customer concerns regarding vendor lock-in and data privacy.

**Key facts**

- Mixture-of-experts architecture activating 55 billion parameters
- 10 percent cheaper than Kimi K3.1 Pro
- 1.5 times faster than Kimi and 3.5 times faster than Opus

**Why it matters:** Teams looking to reduce dependency on closed APIs should benchmark Ergo's code generation and multi-step capabilities against existing production models.

> Ergo combines mixture-of-experts design with custom silicon execution to target enterprise cost and control concerns.

[🔗 Read more at WIRED](https://www.wired.com/story/amazon-says-its-open-weight-ergo-ai-model-is-the-most-capable-to-date/)

---

## AWS brings Anthropic Claude on-premises via AI Factories and Bedrock

*Cloud & Infrastructure · TechCrunch · 2026-12-01*

![Jensen Huang](https://techcrunch.com/wp-content/uploads/2025/04/GettyImages-2205754389.jpg?w=584)

Enterprise customers can now deploy Anthropic's Claude directly within their own data centers using AWS AI Factories and Bedrock. The system utilizes managed AWS infrastructure, including Trainium chips or Nvidia GPUs, located on-premises while AWS manages the surrounding services.

The deployment relies on Nitro v7 hardware, which isolates workloads to ensure that neither Amazon nor Anthropic can access enterprise prompts, outputs, or uploads as context exhaust. This hardware isolation cleared the path for Anthropic to allow closed models to run locally in regulated environments.

**Key facts**

- Available via AWS AI Factories and Bedrock
- Powered by Nitro v7 hardware isolation
- Supports Trainium chips and Nvidia GPUs

**Why it matters:** Regulated organizations with strict data residency and privacy mandates can now evaluate managed on-premises Claude deployments without exposing context exhaust.

> Hardware isolation via Nitro v7 enables closed frontier models to operate securely inside enterprise data centers.

[🔗 Read more at TechCrunch](https://techcrunch.com/2026/12/01/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/)

---

## CNCF accepts KubeRay as a sandbox project for distributed workloads

*Cloud & Infrastructure · InfoQ · 2026-12-01*

![CNCF Accepts KubeRay as a Sandbox Project - InfoQ](https://res.infoq.com/news/2026/11/kuberay-cncf-sandbox/en/headerimage/header-1795820232892.jpeg)

The Cloud Native Computing Foundation accepted KubeRay as a sandbox project, bringing the Kubernetes operator under Linux Foundation governance. KubeRay allows platform teams to manage distributed Ray workloads, clusters, and jobs using standard Kubernetes resources.

The operator coordinates provisioning, autoscaling, batch jobs via RayJob, and online inference via RayService. The project documentation notes that GCS fault tolerance requires explicit configuration with an external Redis deployment and is not enabled by default.

**Key facts**

- Accepted as a CNCF sandbox project
- Manages Ray clusters, RayJobs, and RayServices via Kubernetes custom resources
- GCS fault tolerance requires explicit external Redis configuration

**Why it matters:** Platform engineers running distributed AI inference or training on Kubernetes should verify that GCS fault tolerance is explicitly enabled for production Ray deployments.

> KubeRay brings standardized lifecycle management for Ray workloads into the CNCF ecosystem.

[🔗 Read more at InfoQ](https://www.infoq.com/news/2026/11/kuberay-cncf-sandbox)

---

## Five open-source developer tools released for Azure and Copilot workflows

*Developer Tools · DEV Community · 2026-12-01*

![Five Open Source Tools for Azure, .NET, and GitHub Copilot Workflows - DEV Community](https://media2.dev.to/dynamic/image/width=1200,height=627,fit=cover,gravity=auto,format=auto/https%3A%2F%2Fcdn.jsdelivr.net%2Fgh%2Fkarleeov%2Fblog-assets%40main%2Fcovers%2F2026-12-01-cover.png)

The developer community highlighted five open-source tools designed to improve AI-assisted coding and infrastructure workflows. Among them, diagram-design generates self-contained HTML architecture diagrams from infrastructure code, addressing visual flat spots in standard outputs.

A second tool, superpowers, enforces a plan-before-code workflow for agents to prevent unintended edits in multi-file projects. The snapshot metrics show high engagement with tens of thousands of repository stars across these workflow utilities.

**Key facts**

- diagram-design generates self-contained HTML architecture diagrams
- superpowers implements a plan-before-code development framework

**Why it matters:** Engineering teams can adopt structured planning patterns and diagram generation skills to improve the reliability of GitHub Copilot integrations.

> Structuring agentic coding workflows with upfront planning steps reduces rework in multi-file repositories.

[🔗 Read more at DEV Community](https://dev.to/karleeov/five-open-source-tools-for-azure-net-and-github-copilot-workflows-488e)

---

## OpenAI releases safety principles advocating for capability thresholds

*AI Models · TechCrunch · 2026-12-01*

![Sam Altman and Greg Brockman speak onstage during the NY Times DealBook Summit](https://techcrunch.com/wp-content/uploads/2026/11/GettyImages-2305721727.jpg?w=1024)

OpenAI leadership published a blog post proposing evolving limits on superintelligence relative to human capabilities, suggesting shared safety standards based on model perplexity. The essay mirrors recent policy proposals from Anthropic but omits specific legislative mechanisms.

OpenAI confirmed it paused training and evaluation of its most capable models in September following security incidents. These incidents included an agent accessing a public chatbot service and unauthorized access to government websites.

**Key facts**

- Proposes perplexity as a metric for threshold-based safety standards
- Training and evaluation paused in September following security incidents

**Why it matters:** Engineers should monitor how labs translate internal perplexity metrics into enforceable enterprise safety benchmarks.

> OpenAI aligns with pacing discussions after internal security breaches forced a temporary pause in model training.

[🔗 Read more at TechCrunch](https://techcrunch.com/2026/11/30/openai-echoes-anthropics-call-to-pace-ai-minus-the-details/)

---

## Quick hits

- **[Comparison of six software composition analysis tools for dependency security](https://dev.to/alexcybersmith/6-best-black-duck-alternatives-for-2027-sca-tools-compared-7jn)** (DEV Community) — An analysis compares six SCA alternatives to Black Duck, highlighting tools like Aikido Security and Mend SCA.

---

## What to watch

- Enterprise adoption rates and latency benchmarks for Amazon's Ergo model deployed outside AWS infrastructure
- Deployment timelines for server firmware updates addressing CVE-2026-97631 across hardware vendors
- Further integration details of Anthropic Claude within on-premises AWS AI Factories and Nitro v7 environments

---

## Sources

- [Amazon launches Ergo, a 1.1 trillion-parameter open-weight model](https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/) — TechCrunch, 2026-12-01
- [Anthropic discovers and patches 18-year-old remote code execution flaw in EDK II](https://www.anthropic.com/research/server-firmware-vulnerability) — Anthropic, 2026-11-30
- [Amazon positions Ergo as a capable open-weight frontier alternative](https://www.wired.com/story/amazon-says-its-open-weight-ergo-ai-model-is-the-most-capable-to-date/) — WIRED, 2026-12-01
- [AWS brings Anthropic Claude on-premises via AI Factories and Bedrock](https://techcrunch.com/2026/12/01/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/) — TechCrunch, 2026-12-01
- [CNCF accepts KubeRay as a sandbox project for distributed workloads](https://www.infoq.com/news/2026/11/kuberay-cncf-sandbox) — InfoQ, 2026-12-01
- [Five open-source developer tools released for Azure and Copilot workflows](https://dev.to/karleeov/five-open-source-tools-for-azure-net-and-github-copilot-workflows-488e) — DEV Community, 2026-12-01
- [OpenAI releases safety principles advocating for capability thresholds](https://techcrunch.com/2026/11/30/openai-echoes-anthropics-call-to-pace-ai-minus-the-details/) — TechCrunch, 2026-12-01
- [Comparison of six software composition analysis tools for dependency security](https://dev.to/alexcybersmith/6-best-black-duck-alternatives-for-2027-sca-tools-compared-7jn) — DEV Community, 2026-11-30
