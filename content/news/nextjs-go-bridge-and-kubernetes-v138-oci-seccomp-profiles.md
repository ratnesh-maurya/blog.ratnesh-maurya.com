---
title: Next.js Go Bridge and Kubernetes v1.38 OCI Seccomp Profiles
description: >-
  Daily digest covering Next.js Go Bridge, OpenAI pricing and Codex updates,
  OWASP Top 10, HashiCorp CI credential theft, and Kubernetes v1.38.
date: '2026-12-28'
tags:
  - Next.js
  - Go
  - OpenAI
  - Kubernetes
  - HashiCorp
  - OWASP
  - Codex
source: tavily
stories: 10
sources:
  - InfoQ
  - DEV Community
  - OpenAI
  - Kubernetes
  - Vercel
  - The Register
---

Systems and security engineering take center stage today as teams navigate supply chain exposures, shifting API pricing, and new isolation boundaries. The release of Kubernetes v1.38 and OpenAI's expanded Codex tooling highlight a continued push toward native container security and agentic automation.

## TL;DR

- **HashiCorp suspends HCP Terraform following CI credential theft incident** — Compromised automation accounts exposed HashiCorp release-signing keys and cloud secrets, prompting service suspensions.
- **Two-tier prompt routing and preflight checks mitigate coding agent token burn and risks** — A proposed engineering playbook limits expensive pre-call token usage and stops autonomous agents from installing deprecated MCP servers.
- **OWASP releases the 2025 Top 10 web application security risks guide** — The eighth edition of the OWASP Top 10 ranks critical web vulnerabilities using data from 2.8 million applications and community surveys.
- **Studies highlight open source vulnerability growth, dependency churn, and Java4Shell** — Research reveals surging open source downloads, malicious packages, dependency conflicts, and a critical OpenJDK memory corruption bug.
- **OpenAI launches Codex Security application security agent in research preview** — Codex Security combines agentic frontier models with sandboxed validation to build project threat models and surface high-confidence vulnerabilities.
- **Kubernetes v1.38 adds alpha support for pulling seccomp profiles from OCI registries** — Kubernetes v1.38 introduces an alpha feature to pull container seccomp profiles directly from OCI registries using image credentials.
- **next-go-bridge lets developers call Go and TypeScript Route Handlers as typed functions** — An open source beta library reads response types from Go and TypeScript handlers to bridge them safely to Next.js Client Components.
- **OpenAI releases updated API pricing for GPT-6 flagship models and caching** — OpenAI details pricing tiers, prompt caching costs, and completion window discounts for gpt-6.3-astra, gpt-6.2-sol, and other models.
- **OpenAI introduces GPT-5-Codex and unifies developer workflow experiences** — GPT-5-Codex is optimized for agentic software engineering tasks, featuring improved steerability and integration across terminal and IDE tools.
- **Industry events highlight agent governance, language contracts, and tooling trends** — Recent industry coverage features playbooks for AI agent guardrails, Anthropic's Rattle language, and Go versus Rust comparisons.

---

## HashiCorp suspends HCP Terraform following CI credential theft incident

*Top story · Security · InfoQ · 2026-12-23*

![HashiCorp Suspends HCP Terraform After CI Credential Theft - InfoQ](https://res.infoq.com/news/2026/12/hashicorp-ci-credential-theft/en/headerimage/generatedHeaderImage-1797815119809.jpg)

Compromised HashiCorp automation accounts were utilized to run credential-stealing code across multiple repositories, exposing release-signing keys, cloud credentials, and secrets for Terraform, Vault, Packer, and Consul.

According to Aikido Security, two bot accounts pushed malicious workflows and Go test files that collected CI/CD job environments and transmitted them to external endpoints. Although no malicious code has been detected in published releases, the exposure of software-signing materials led HashiCorp to restrict releases, rotate credentials, and suspend its HCP Terraform hosted service for an extended period.

**Key facts**

- The incident began on December 5, 2026 at 13:59 UTC
- Exposed material includes production and staging release keys, Signore signing service credentials, and GitHub tokens
- Attackers utilized bot accounts including hc-github-team-secure-vault-core and hashibot-web

**Why it matters:** Platform and security engineers using Terraform, Vault, Packer, or Consul must monitor advisories, verify release checksums, and audit CI/CD pipeline secrets for potential compromise.

> HashiCorp suspended HCP Terraform and rotated credentials after compromised automation accounts exposed software release keys.

[🔗 Read more at InfoQ](https://www.infoq.com/news/2026/12/hashicorp-ci-credential-theft)

---

## Two-tier prompt routing and preflight checks mitigate coding agent token burn and risks

*AI Agents & Tooling · DEV Community · 2026-12-24*

![Stop letting your coding agent search every MCP server on every task - DEV Community](https://media2.dev.to/dynamic/image/width=1200,height=627,fit=cover,gravity=auto,format=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2Fhg9aws0el8qwslzfajuw.png)

Coding agents often burn tens of thousands of tokens on pre-call tool schemas and instructions before writing code, risking context compaction and the dropping of hard rules. A published engineering playbook proposes mitigating this through a two-tier routing structure and preflight checks.

Tier 1 routes boilerplate, formatting, and simple tasks to lower-cost local or Flash-class models, while Tier 2 reserves expensive reasoning models for complex architectural decisions and debugging race conditions. Additionally, enforcing a scoped Markdown spec and a shell script preflight gate prevents agents from pulling archived or deprecated Model Context Protocol servers from training memory.

**Key facts**

- Benchmarks across 12 public MCP servers measured 546 to 27,317 tokens in pre-call instructions alone
- Connecting multiple large MCP servers consumes 50K to 70K tokens per turn

**Why it matters:** Engineering teams deploying coding agents should implement strict prompt tiering and preflight installation scripts to drastically cut down monthly token burn and prevent unauthorized dependency installations.

> Routing tasks to cheaper models by default and gating MCP installations prevents excessive token costs and rogue agent behavior.

[🔗 Read more at DEV Community](https://dev.to/dekita/stop-letting-your-coding-agent-search-every-mcp-server-on-every-task-4ppc)

---

## OWASP releases the 2025 Top 10 web application security risks guide

*Security · DEV Community · 2026-12-24*

![The OWASP Top 10 (2025) Explained: A Web Developer's Practical Guide to Web Security - DEV Community](https://media2.dev.to/dynamic/image/width=1200,height=627,fit=cover,gravity=auto,format=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2F3288n987cr89vl24zmi8.png)

OWASP released its eighth installment of the Top 10 web application security risks, incorporating data from over 2.8 million applications and 175,000 vulnerability records alongside community survey responses.

Broken Access Control remains ranked at number one, with Server-Side Request Forgery folded into the category. Software Supply Chain Failures was elevated to the list via community voting to account for modern threat vectors not yet fully captured by automated data lags.

**Key facts**

- The 2025 release groups 248 CWEs into ten root-cause categories
- Broken Access Control stays at position A01
- Software Supply Chain Failures is designated as category A03

**Why it matters:** Security and backend developers should use the 2025 baseline to audit authorization boundaries and secure software supply chain dependencies against modern exploit patterns.

> Broken Access Control retains the top spot in the 2025 OWASP guide, which adds supply chain failures via front-line practitioner consensus.

[🔗 Read more at DEV Community](https://dev.to/appexuk/the-owasp-top-10-2025-explained-a-web-developers-practical-guide-to-web-security-124d)

---

## Studies highlight open source vulnerability growth, dependency churn, and Java4Shell

*Security · DEV Community · 2026-12-23*

![Open source, AI and the rising cost of code we didn't write - DEV Community](https://media2.dev.to/dynamic/image/width=1200,height=627,fit=cover,gravity=auto,format=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2F3dg1qdwuvw4htedkmbk8.png)

Recent studies underscore operational risks tied to open-source software and dependency management. TU Delft researchers analyzing Stack Overflow questions found that roughly 22 percent of issues builders face with LLM applications involve installation and dependency conflicts, frequently driven by shifting SDK APIs.

Meanwhile, Black Duck and Sonatype reports show massive increases in component counts, known vulnerabilities, and malicious packages across registries. Additionally, Java4Shell (CVE-2026-114938) emerged as a memory corruption vulnerability within OpenJDK's Base64 decoder affecting Java release lines 17, 21, 25, and 27.

**Key facts**

- Malicious packages rose 75 percent to over 1.23 million according to Sonatype
- Vulnerable Log4j versions were downloaded 42 million times in 2025
- Java4Shell affects Java 17, 21, 25, and 27

**Why it matters:** Infrastructure and security teams must patch affected JDK installations for Java4Shell and implement rigorous dependency scanning to counter rising malicious package injection.

> Rising open-source consumption and transitive vulnerabilities continue to present systemic risks, compounded by core JDK flaws like Java4Shell.

[🔗 Read more at DEV Community](https://dev.to/srijithunni7182/open-source-ai-and-the-rising-cost-of-code-we-didnt-write-3p49)

---

## OpenAI launches Codex Security application security agent in research preview

*Security · OpenAI · 2026-12-23*

![Codex Security: now in research preview | OpenAI](https://images.ctfassets.net/kftzwdyauwt9/4QZG2snhmXd89vmtR2bRNf/c1bffbdf458cada105f3c0780de583e2/oai_Blog_Codex_Security_SEO_Open_Graph_16x9.png?w=1600&h=900&fit=fill)

OpenAI introduced Codex Security (formerly known as Aardvark), an application security agent designed to identify complex vulnerabilities with reduced false positive rates. The tool analyzes codebases to generate an editable project threat model, mapping system trust boundaries and exposures.

Using sandboxed validation environments, Codex Security pressure-tests potential findings before reporting them to security teams. It is rolling out in research preview for ChatGPT Pro, Enterprise, Business, and Edu customers via Codex web.

**Key facts**

- Rolled out in research preview with free usage for the next month
- Designed to validate issues via sandboxed environments against running systems

**Why it matters:** AppSec and security teams can evaluate Codex Security to automate threat modeling and cut down triage noise from false positive vulnerability alerts.

> Codex Security uses frontier model reasoning and sandboxed validation to prioritize high-confidence security findings.

[🔗 Read more at OpenAI](https://press@openai.com/index/codex-security-now-in-research-preview)

---

## Kubernetes v1.38 adds alpha support for pulling seccomp profiles from OCI registries

*Cloud & Infrastructure · Kubernetes · 2026-12-23*

Kubernetes v1.38 introduced an alpha feature, gated by `SecurityProfileOCI`, allowing Pods to pull seccomp profiles directly from OCI registries in the same manner as container images. The container runtime merges the downloaded profile with a base node profile to ensure workloads become stricter rather than looser.

The feature requires container runtime support, with CRI-O supporting it as of v1.38 and containerd support underway. The kubelet handles profile fetching through a dedicated `PullSecurityProfile` CRI call using standard image pull credentials and queues.

> ⚠️ **Heads up:** The feature is currently in alpha and depends on container runtime implementation.

**Key facts**

- Controlled by the `SecurityProfileOCI` feature gate
- Requires `oci.ref` to be pinned by a `sha256`, `sha384`, or `sha512` digest
- Supported by CRI-O v1.38 and in progress for containerd

**Why it matters:** Platform and cluster operators can eliminate the need to distribute seccomp profile files via DaemonSets or node images by versioning and distributing them alongside container images.

> Kubernetes v1.38 alpha enables OCI registry-backed seccomp profiles, unifying container and security policy distribution.

[🔗 Read more at Kubernetes](https://kubernetes.io/blog/2026/12/22/kubernetes-v1-38-seccomp-profiles-from-oci-registries-alpha)

---

## next-go-bridge lets developers call Go and TypeScript Route Handlers as typed functions

*Developer Tools · Vercel · 2026-12-26*

![next-go-bridge: call Go and TypeScript Route Handlers as typed functions - Open Source - Vercel Community](https://community.vercel.com/events/open-graph/topic/1000001306)

An open source library named next-go-bridge has been released in beta to allow developers to call Next.js Route Handlers as typed functions. The library addresses Next.js 16.5 experimental support for Go routes by automatically reading types from handlers, preventing the need to write response types twice in TypeScript.

The library supports struct validation in Go alongside Standard Schema libraries like Zod or Valibot in TypeScript. It also handles typed error codes, streaming, file uploads, downloads, authentication guards, React Query, SWR, and OpenAPI documents.

Testing has been performed on `next start`, standalone builds, and containers, though Windows and Vercel environments remain untested by the author.

**Key facts**

- Requires Next.js 16.5 or later (before 17)
- Requires Node.js 22.12 or later
- Requires Go 1.26 or later for Go routes

**Why it matters:** Backend and full-stack engineers experimenting with experimental Next.js Go routes can evaluate this library to maintain end-to-end type safety between backend handlers and TypeScript clients without manual duplication.

> next-go-bridge brings automatic type synchronization between Go route handlers and TypeScript clients, though it is currently in beta.

[🔗 Read more at Vercel](https://community.vercel.com/t/next-go-bridge-call-go-and-typescript-route-handlers-as-typed-functions/1000001306)

---

## OpenAI releases updated API pricing for GPT-6 flagship models and caching

*AI Agents & Tooling · OpenAI · 2026-12-24*

![Pricing | OpenAI API](https://developers.openai.com/og/api/docs/pricing.png)

OpenAI published updated API pricing structures for its flagship models, separating rates into Short and Long tiers based on input token counts. The threshold separating Short and Long rates is set at 272,000 input tokens, including cached input.

The pricing covers models including gpt-6.3-astra, gpt-6.2-sol, gpt-6.1-terra, and gpt-6-luna. Eligible background requests offer discounts of 30 percent for a 2-hour completion window and 40 percent for an 8-hour completion window below Standard rates.

**Key facts**

- Long rates apply to all input and output tokens for requests exceeding 272,000 input tokens
- Priority processing was renamed Fast mode on July 30, 2026
- Promotional Ultrafast pricing for GPT-6.2 Astra and Sol ends February 28, 2027

**Why it matters:** AI engineers and architects managing high-volume LLM pipelines must audit input lengths against the 272k token threshold and factor new caching write rates into cloud cost projections.

> OpenAI's updated tiering introduces distinct cost scaling for long-context requests exceeding 272,000 tokens.

[🔗 Read more at OpenAI](https://developers.openai.com/api/docs/pricing)

---

## OpenAI introduces GPT-5-Codex and unifies developer workflow experiences

*AI Agents & Tooling · OpenAI · 2026-12-23*

![Introducing upgrades to Codex | OpenAI](https://images.ctfassets.net/kftzwdyauwt9/128kENspr4S1MJF0W63MFc/23ad72e043f5688bc7e8dc8f93894397/Codex_Hero_Car_Art_16.9.png?w=1600&h=900&fit=fill)

OpenAI released GPT-5-Codex, a model version optimized specifically for agentic software engineering within Codex. Trained on real-world engineering workloads such as full project generation, large-scale refactoring, debugging, and code reviews, the model is designed to be more steerable and adhere strictly to AGENTS.md guidelines.

The release accompanies a unified product experience connecting Codex across the terminal, IDE extensions, the web interface, GitHub, and the ChatGPT iOS app.

**Key facts**

- GPT-5-Codex is the default for cloud tasks and code reviews
- Refactoring evaluations include tests across Python, Go, and OCaml repositories

**Why it matters:** Software engineers evaluating AI coding assistants can test GPT-5-Codex for multi-file refactoring tasks and terminal-based agentic workflows.

> GPT-5-Codex expands OpenAI's specialized agentic coding capabilities across unified local and cloud development environments.

[🔗 Read more at OpenAI](https://openai.com/index/introducing-upgrades-to-codex)

---

## Quick hits

- **[Industry events highlight agent governance, language contracts, and tooling trends](https://www.theregister.com/tag/devops)** (The Register) — Recent industry coverage features playbooks for AI agent guardrails, Anthropic's Rattle language, and Go versus Rust comparisons.

---

## What to watch

- Adoption rates of the new OCI seccomp profile feature in Kubernetes v1.38 across container runtimes like containerd.
- Upstream security advisories regarding the HashiCorp CI credential theft and subsequent Terraform release verifications.
- Developer feedback on the beta release of next-go-bridge and its integration with Next.js Go route handlers.

---

## Sources

- [HashiCorp suspends HCP Terraform following CI credential theft incident](https://www.infoq.com/news/2026/12/hashicorp-ci-credential-theft) — InfoQ, 2026-12-23
- [Two-tier prompt routing and preflight checks mitigate coding agent token burn and risks](https://dev.to/dekita/stop-letting-your-coding-agent-search-every-mcp-server-on-every-task-4ppc) — DEV Community, 2026-12-24
- [OWASP releases the 2025 Top 10 web application security risks guide](https://dev.to/appexuk/the-owasp-top-10-2025-explained-a-web-developers-practical-guide-to-web-security-124d) — DEV Community, 2026-12-24
- [Studies highlight open source vulnerability growth, dependency churn, and Java4Shell](https://dev.to/srijithunni7182/open-source-ai-and-the-rising-cost-of-code-we-didnt-write-3p49) — DEV Community, 2026-12-23
- [OpenAI launches Codex Security application security agent in research preview](https://press@openai.com/index/codex-security-now-in-research-preview) — OpenAI, 2026-12-23
- [Kubernetes v1.38 adds alpha support for pulling seccomp profiles from OCI registries](https://kubernetes.io/blog/2026/12/22/kubernetes-v1-38-seccomp-profiles-from-oci-registries-alpha) — Kubernetes, 2026-12-23
- [next-go-bridge lets developers call Go and TypeScript Route Handlers as typed functions](https://community.vercel.com/t/next-go-bridge-call-go-and-typescript-route-handlers-as-typed-functions/1000001306) — Vercel, 2026-12-26
- [OpenAI releases updated API pricing for GPT-6 flagship models and caching](https://developers.openai.com/api/docs/pricing) — OpenAI, 2026-12-24
- [OpenAI introduces GPT-5-Codex and unifies developer workflow experiences](https://openai.com/index/introducing-upgrades-to-codex) — OpenAI, 2026-12-23
- [Industry events highlight agent governance, language contracts, and tooling trends](https://www.theregister.com/tag/devops) — The Register, 2026-12-24
