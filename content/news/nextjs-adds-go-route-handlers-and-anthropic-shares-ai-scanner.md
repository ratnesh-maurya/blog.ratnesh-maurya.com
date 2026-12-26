---
title: Next.js Adds Go Route Handlers and Anthropic Shares AI Scanner
description: >-
  Next.js 16.5 introduces experimental Go route handlers, Debian patches an
  anacron backdoor, and Anthropic details AI-driven OSS security findings.
date: '2026-12-26'
tags:
  - Next.js
  - Go
  - Anacron
  - Debian
  - Anthropic
  - OSS Scanner
source: tavily
stories: 4
sources:
  - The Hacker News
  - DEV Community
---

The intersection of systems programming and AI tools is shifting development paradigms, highlighted by native multi-language support in frameworks and massive automated vulnerability disclosures. While AI tools accelerate bug detection and patch generation, human oversight remains critical to prevent overloaded backlogs and ensure correct implementations.

## TL;DR

- **Linux anacron package backdoored in Debian and Ubuntu repositories** — A backdoor was uncovered in Debian and Ubuntu anacron packages versions 2.3-46 through 2.3-53, allowing root command execution.
- **Next.js 16.5 ships experimental Go support for route handlers** — Next.js 16.5 introduces an experimental route.go file convention to let engineers write CPU-heavy endpoints in Go.
- **Anthropic OSS Scanner reports 85,077 vulnerabilities with a 25 percent fix rate** — Anthropic's OSS Scanner found over 85,000 potential security issues, highlighting the challenge open-source maintainers face with review backlogs.
- **Anthropic updates OSS Scanner details and reports a 6.6-day median patch time** — Anthropic reported a median patch time of 6.6 days for OSS Scanner findings and introduced new controls to reduce maintainer noise.

---

## Linux anacron package backdoored in Debian and Ubuntu repositories

*Top story · Security · The Hacker News · 2026-12-25*

![Google Uncovers Linux Backdoor Hidden in Anacron Package Shipped with Ubuntu and Debian](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjVK0zyY9GSDqx0bid0-4NSPt2RghJwRvOMjOyKQDOVYkIV0TxUvc86dydg7N-4ajv0mY07FpYtom6bqPoMBZIJBHWmtka2HTD3Zryk8FkUkYhkI7qI4P_hzhqga-Dbe00-zRa8nRqo9w822VEDTu334nC9v29QrFyfen0s19VVGQ-L6iK-ZMqOPOD8VjBp/s1700-nu-rw-lo-l85-e365/linux-backdoor.jpg)

Security researchers disclosed a backdoor inserted into Debian's anacron scheduler that enables an attacker to run a preselected payload with root privileges. The issue affects versions 2.3-46 through 2.3-53 and was introduced via a commit on December 16, 2025, which ostensibly added file hashing checks to readtab.c.

The backdoor checks if a specific /tmp/anacron file exists, matches an exact size of 4 KB, and shares a specific SHA-256 hash. If validated, it executes the contents as a root-level command. Assigned CVE-2026-159651 with a CVSS score of 7.0, the issue has been reverted in version 2.3-53.1.

**Key facts**

- Affects anacron versions 2.3-46 through 2.3-53
- Assigned CVE-2026-159651 with a CVSS score of 7.0
- Reverted in version 2.3-53.1

**Why it matters:** Systems engineers operating Debian or Ubuntu distributions containing the affected anacron versions must patch immediately to prevent local code execution vulnerabilities running as root.

> An anacron supply chain backdoor allowed root execution on vulnerable Debian and Ubuntu systems until it was reverted in version 2.3-53.1.

[🔗 Read more at The Hacker News](https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html)

---

## Next.js 16.5 ships experimental Go support for route handlers

*Developer Tools · DEV Community · 2026-12-25*

![Next.js 16.5 Lets You Write Route Handlers in Go: Should You? - DEV Community](https://media2.dev.to/dynamic/image/width=1200,height=627,fit=cover,gravity=auto,format=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2Fvev0nrbfls4da6cb4lto.png)

Vercel released Next.js 16.5, featuring an experimental route.go file convention that allows developers to write endpoints in Go inside a Next.js application. This addition targets CPU-heavy tasks, running alongside existing React rendering, Server Actions, and TypeScript/JavaScript routes on Node.js.

To use the feature, developers enable experimental.goRoutes in next.config.ts, install Go 1.24 or newer, and add handler files such as app/api/hello/route.go. The Go conventions mirror route.ts by supporting top-level HTTP methods, dynamic path values, streaming via http.Flusher, and static duration parsing through Turbopack.

> ⚠️ **Heads up:** The feature is experimental, so engineers should review support details carefully before touching a production repository.

**Key facts**

- Released on December 2, 2026
- Requires Go 1.24 or newer
- Enabled via experimental.goRoutes in next.config.ts

**Why it matters:** Enabling Go route handlers removes the infrastructure hurdle of running a separate secondary service for CPU-heavy tasks, allowing backend teams to consolidate high-throughput logic directly into a Next.js app.

> Next.js 16.5 allows native Go route handlers inside applications, removing the need to manage a separate service for heavy workloads.

[🔗 Read more at DEV Community](https://dev.to/mango7777/nextjs-165-lets-you-write-route-handlers-in-go-should-you-3nj1)

---

## Anthropic OSS Scanner reports 85,077 vulnerabilities with a 25 percent fix rate

*Security · DEV Community · 2026-12-24*

![AI Found 85,077 Security Issues in Open Source. Why Are Humans Still Needed? - DEV Community](https://media2.dev.to/dynamic/image/width=1200,height=627,fit=cover,gravity=auto,format=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2Fq2b230i55sboc8pgw7un.png)

Anthropic's OSS Scanner data shows that open-source maintainers patched 21,337 out of 85,077 potential security issues reported across 594 projects as of December 15, 2026, marking an overall fix rate of 25 percent. High and critical severity issues achieved a higher fix rate of 36 percent.

When handling AI-generated patches, only 17 percent of maintainers used the suggestions without changes, while 49 percent made small modifications and 34 percent completely reworked or replaced the patch. This indicates that while AI lowers the cost of vulnerability detection, human code review and prioritization remain essential to prevent overloaded maintainer backlogs.

**Key facts**

- 85,077 potential security issues reported as of December 15, 2026
- 21,337 issues patched by maintainers with a 25 percent overall fix rate
- 17 percent of AI patches used without changes

**Why it matters:** While automated AI scanners dramatically increase bug detection speed, engineering teams must still allocate sufficient human review capacity to validate patches and manage triage backlogs.

> AI security scanners can surface tens of thousands of flaws, but human review remains required for the vast majority of suggested fixes.

[🔗 Read more at DEV Community](https://dev.to/divyesh5981/ai-found-85077-security-issues-in-open-source-why-are-humans-still-needed-45ik)

---

## Anthropic updates OSS Scanner details and reports a 6.6-day median patch time

*Security · The Hacker News · 2026-12-24*

![Anthropic Says Open-Source Maintainers Patched 21,337 Flaws Found by Its AI Scanner](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjuZv_Vw8WsU21XLRTAXnt8GLdDb3j9ln9Qs5GCPPuLR2wQWbeRxhoyMh9rBhqYz65Md_gPVHucgVeeCgk-zmyV2f3aWXd6cd2XbALPIe5xa-CTbdMsBfVwjAebkU_x4l451Xwm03CeONGPzUY24OkNqdkDg2zpxyCLm-6e-v1h_NC9WdolKsmvAiDN3l-A/s1700-nu-rw-lo-l85-e365/oss-scanner.jpg)

Anthropic released an updated version of its opt-in OSS Scanner tool, noting that maintainers achieved a median patch time of 6.6 days across all findings and 4.7 days for high and critical severity issues. The scanner's throughput has increased, finding 734 vulnerabilities compared to 369 in October, driven by improved models and prompting.

To address maintainer feedback, Anthropic introduced new controls including minimum severity thresholds, private security advisory options, dependency notifications, and the ability to pause scanning when a project has too many unresolved findings.

**Key facts**

- Median time to fix was 6.6 days overall and 4.7 days for high-severity issues
- Over 1,800 open-source projects enrolled or requested addition
- New controls added for minimum severity thresholds and private advisories

**Why it matters:** Engineering maintainers utilizing automated vulnerability scanners should configure minimum severity thresholds and private advisory settings to avoid alert fatigue.

> Anthropic updated its OSS Scanner with noise-reduction controls as adoption scales past 1,800 enrolled open-source projects.

[🔗 Read more at The Hacker News](https://thehackernews.com/2026/12/anthropic-says-open-source-maintainers.html)

---

## What to watch

- Adoption rates of experimental Go route handlers in production Next.js deployments
- Downstream distribution updates and cleanup following the CVE-2026-159651 anacron disclosure
- The impact of new noise-reduction controls on open-source maintainer adoption of AI vulnerability scanners

---

## Sources

- [Linux anacron package backdoored in Debian and Ubuntu repositories](https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html) — The Hacker News, 2026-12-25
- [Next.js 16.5 ships experimental Go support for route handlers](https://dev.to/mango7777/nextjs-165-lets-you-write-route-handlers-in-go-should-you-3nj1) — DEV Community, 2026-12-25
- [Anthropic OSS Scanner reports 85,077 vulnerabilities with a 25 percent fix rate](https://dev.to/divyesh5981/ai-found-85077-security-issues-in-open-source-why-are-humans-still-needed-45ik) — DEV Community, 2026-12-24
- [Anthropic updates OSS Scanner details and reports a 6.6-day median patch time](https://thehackernews.com/2026/12/anthropic-says-open-source-maintainers.html) — The Hacker News, 2026-12-24
