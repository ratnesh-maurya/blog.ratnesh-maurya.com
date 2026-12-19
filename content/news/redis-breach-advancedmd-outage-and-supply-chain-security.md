---
title: 'Redis Breach, AdvancedMD Outage, and Supply Chain Security'
description: >-
  Daily engineering digest covering the Redis security breach, AdvancedMD
  offline status, AWS vulnerability management guidance, and developer tools.
date: '2026-12-19'
tags:
  - Redis
  - AdvancedMD
  - AWS
  - Spanner
  - Mercor
  - Pool
  - Hostile Harbor
source: tavily
stories: 7
sources:
  - BleepingComputer
  - TechCrunch
  - Amazon
  - The Hacker News
  - Google
---

Today's news is dominated by a wave of security incidents and infrastructure outages affecting major platforms like Redis and AdvancedMD. At the same time, regulatory pressures and new guidelines from bodies like CISA and CERT-EU are forcing a renewed focus on software supply chain security and holiday attack surface reduction.

## TL;DR

- **Redis Discloses Development Breach and Theft of Customer Database Backups** — Redis suffered a security breach where attackers compromised GitHub tokens, exposed credentials, and stole 26 database backups.
- **AdvancedMD Healthcare Software Offline for Second Day Over Security Concern** — AdvancedMD took its electronic health records platform offline following an investigation into a security concern.
- **AWS Highlights Vulnerability Management Guidance After NSPM-19** — AWS outlines vulnerability management practices following recent government directives like NSPM-19 and CISA BOD 26-04.
- **Mercor Confirms Customer Project Pauses Following Security Incident** — AI startup Mercor acknowledged that a security incident prompted some customers to temporarily pause projects.
- **Huntress Reports 18-Second Account Takeover Kit and CERT-EU Urges Shutdowns** — Huntress details an 18-second scripted phishing kit, while CERT-EU recommends powering down unused systems for the holidays.
- **Google Cloud Promotes Spanner Code Graphs to Cut AI Agent Token Costs** — Google Cloud highlights code graphs on Spanner to help reduce token costs for AI coding agents.
- **Pool Launches Sign in with Photos Toolkit for Granular Camera Roll Access** — Pool introduced a developer SDK called Sign in with Photos to let applications process local device camera rolls securely.

---

## Redis Discloses Development Breach and Theft of Customer Database Backups

*Top story · Security · BleepingComputer · 2026-12-18*

![Redis suffers security breach exposing customer database backups](https://www.bleepstatic.com/content/hl-images/2026/12/16/redis.jpg)

Redis disclosed a security breach originating on December 13, 2026, in which threat actors compromised GitHub tokens to inject malicious workflows into public and internal repositories. The attack exposed credentials and leaked 8.4 MB of backup data from 26 entry-level Redis databases managed via third-party services.

StepSecurity reported that the attack also targeted the private signing key used for Redis's APT repository on Debian and Ubuntu systems. Redis has replaced its package signing key and instructed users to update their trusted keys, though no container image or distributed package tampering has been detected yet.

**Key facts**

- Initial compromise occurred on December 13, 2026
- 8.4 MB of backup data stolen from 26 databases
- Malicious workflows found in 9 public repositories
- APT package signing key compromised

**Why it matters:** Engineers using Debian or Ubuntu repositories for Redis must immediately verify and replace their APT package signing keys, and audit CI/CD pipeline token permissions.

> Compromised CI workflows and development credentials can directly jeopardize software supply chain distribution channels.

[🔗 Read more at BleepingComputer](https://www.bleepingcomputer.com/news/security/redis-suffers-security-breach-exposing-customer-database-backups)

---

## AdvancedMD Healthcare Software Offline for Second Day Over Security Concern

*Cloud & Infrastructure · TechCrunch · 2026-12-18*

![AdvancedMD takes healthcare software used by 65,000 providers offline over a 'security concern' - TechCrunch](https://techcrunch.com/wp-content/uploads/2024/01/GettyImages-1424868032.jpg?w=1024)

Cloud-based healthcare software provider AdvancedMD entered its second day of an outage affecting electronic health records, e-prescribing, telehealth, and scheduling systems used by approximately 65,000 practitioners across over 14,000 medical practices. The incident began when users encountered errors running reports on Wednesday, December 16, prompting AdvancedMD to take sign-ins and systems offline as a security precaution.

Integration partners like Redox temporarily disabled their connections to AdvancedMD as a precautionary measure.

**Key facts**

- Affects 65,000 practitioners across 14,000 practices
- Outage began around December 16, 2026
- Systems offline until at least December 18, 2026

**Why it matters:** Platform shutdowns highlight the operational risks of sudden cloud infrastructure outages and third-party API dependencies in critical sectors.

> Proactive infrastructure shutdowns during security investigations can create cascading disruptions for downstream enterprise integrations.

[🔗 Read more at TechCrunch](https://techcrunch.com/2026/12/18/advancedmd-takes-healthcare-software-used-by-65000-providers-offline-over-a-security-concern/)

---

## AWS Highlights Vulnerability Management Guidance After NSPM-19

*Security · Amazon · 2026-12-19*

![Managing vulnerabilities across the software lifecycle on AWS | AWS Security Blog](https://d2908q01vomqb2.cloudfront.net/827bfc458708f0b442009c9c9836f7e4b65557fb/2020/06/03/Blog-Post_thumbnail.png)

Following the White House's National Security Presidential Memorandum 19 (NSPM-19) issued on December 11, 2026, federal civilian agencies are directed to inventory internet-facing systems, remove unnecessary exposure, and employ advanced AI models to locate and rank vulnerabilities. CISA's Binding Operational Directive 26-04 and UK NCSC guidance likewise emphasize risk-based patching and defence-in-depth.

In response, AWS outlines how organizations can implement these practices across the software development lifecycle to address the changing threat landscape.

**Key facts**

- NSPM-19 issued on December 11, 2026
- CISA BOD 26-04 released in June 2026
- UK NCSC recommends patching within hours rather than days

**Why it matters:** Engineering teams building on cloud infrastructure should review their internet-facing exposure and align vulnerability management and patching procedures with recent federal and agency directives.

> Regulatory guidance increasingly pushes for rapid patching and the minimization of unnecessary internet exposure.

[🔗 Read more at Amazon](https://aws.amazon.com/blogs/security/managing-vulnerabilities-across-the-software-lifecycle-on-aws)

---

## Mercor Confirms Customer Project Pauses Following Security Incident

*Cloud & Infrastructure · TechCrunch · 2026-12-18*

![Mercor](https://techcrunch.com/wp-content/uploads/2026/12/mercor.jpg?w=1024)

AI data-labeling startup Mercor confirmed that a security incident affecting limited parts of its infrastructure led a few customers to temporarily pause a small subset of projects. CEO Brendan Foody stated the incident was contained within 24 hours. Reports from Forbes had previously indicated that companies like Google, Anthropic, and OpenAI paused work following the incident.

Additionally, Mercor addressed and dismissed anonymous allegations regarding model distillation for Chinese labs, though the startup confirmed it is proceeding with its decision to end sales to China this month.

**Key facts**

- Incident contained within 24 hours
- Sales to China accounted for less than 1% of revenue

**Why it matters:** Supply chain security assessments by enterprise clients can lead to immediate halts in vendor data pipelines and integrations following an incident.

> Downstream enterprise clients are tightening security vetting and will pause data vendor access upon signs of infrastructure compromise.

[🔗 Read more at TechCrunch](https://techcrunch.com/2026/12/17/mercor-acknowledges-customers-paused-projects-after-security-incident/)

---

## Huntress Reports 18-Second Account Takeover Kit and CERT-EU Urges Shutdowns

*Cloud & Infrastructure · The Hacker News · 2026-12-18*

![cybersecurity](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEin47hMwgY4UBy7fbwE3SsXxhhF4eRAEP5nksyD_C2sFvN_LI3F7yhaqBxTXm-wGzk9VvEhXVWwmov-Ip2LKOvcKmmzv629BiqPobp9N4eNhKnsNZ-26NUZ_GbAJLBL3ObFKq0goxR-haG8KNpN1NVGShJFzsqVNMo7jtad5XeDQpZL1Enh754bMBqgcA7l/s727-nu-rw-lo-l85-e365/ThreatLocker-d.jpg)

Huntress identified a phishing kit named Hostile Harbor that executes scripted account takeovers within approximately 18 seconds of a successful sign-in by enrolling an attacker-controlled authenticator. The kit has been linked to over 2,890 successful logins across 286 identities.

Separately, CERT-EU issued guidance urging organizations to turn off or disconnect unneeded systems from the internet ahead of the year-end break to reduce attack surfaces.

**Key facts**

- Hostile Harbor kit responsible for 2,890 successful logins
- Account takeover completed in roughly 18 seconds

**Why it matters:** Fast adversary-in-the-middle phishing kits bypass traditional user intervention windows, making hardware-bound or phishing-resistant multi-factor authentication critical.

> Attackers are automating post-login enrollment phases, reducing account takeover windows to seconds.

[🔗 Read more at The Hacker News](https://thehackernews.com/2026/12/threatsday-18-second-account-hijack-ai.html)

---

## Google Cloud Promotes Spanner Code Graphs to Cut AI Agent Token Costs

*AI Agents & Tooling · Google · 2026-12-19*

Google Cloud published guidance on using code graphs stored on Spanner to reduce token costs for AI coding agents. By structuring repository data effectively, agents can retrieve context with fewer tokens.

**Key facts**

- Published on December 19, 2026

**Why it matters:** Teams deploying internal coding agents should evaluate structured database representations like code graphs to optimize context retrieval windows and lower LLM operational overhead.

> Structured repository metadata can curb token consumption for AI coding assistants.

[🔗 Read more at Google](https://cloud.google.com/blog/products/databases/cut-ai-coding-agent-token-costs-with-code-graphs-on-spanner)

---

## Pool Launches Sign in with Photos Toolkit for Granular Camera Roll Access

*Developer Tools · TechCrunch · 2026-12-17*

![Pool introduces ‘Sign in with Photos’ to give apps smarter access to your camera roll - TechCrunch](https://techcrunch.com/wp-content/uploads/2026/12/7pool-sign-in-with-photos.png?w=1024)

The team behind Pool launched a new developer toolkit called Sign in with Photos, powered by PoolKit written in Swift. The SDK allows applications to request access to specific subsets of a user's camera roll rather than the entire library, utilizing local on-device AI models and search indexing to parse screenshots and photos.

**Key facts**

- PoolKit written in Swift
- Processes and indexes photos entirely on-device
- Offered to developers for free

**Why it matters:** Mobile and client application developers can utilize local indexing SDKs to fetch structured visual context without requesting broad, indiscriminate photo library permissions.

> On-device indexing toolkits offer an alternative to blanket file permissions for mobile app context gathering.

[🔗 Read more at TechCrunch](https://techcrunch.com/2026/12/17/pool-introduces-sign-in-with-photos-to-give-apps-smarter-access-to-your-camera-roll/)

---

## What to watch

- Whether Redis issues further updates regarding package integrity across its broader repository ecosystem
- Restoration timelines and post-incident disclosures from AdvancedMD following its multi-day offline status
- Customer resumption timelines for Mercor's data labeling projects

---

## Sources

- [Redis Discloses Development Breach and Theft of Customer Database Backups](https://www.bleepingcomputer.com/news/security/redis-suffers-security-breach-exposing-customer-database-backups) — BleepingComputer, 2026-12-18
- [AdvancedMD Healthcare Software Offline for Second Day Over Security Concern](https://techcrunch.com/2026/12/18/advancedmd-takes-healthcare-software-used-by-65000-providers-offline-over-a-security-concern/) — TechCrunch, 2026-12-18
- [AWS Highlights Vulnerability Management Guidance After NSPM-19](https://aws.amazon.com/blogs/security/managing-vulnerabilities-across-the-software-lifecycle-on-aws) — Amazon, 2026-12-19
- [Mercor Confirms Customer Project Pauses Following Security Incident](https://techcrunch.com/2026/12/17/mercor-acknowledges-customers-paused-projects-after-security-incident/) — TechCrunch, 2026-12-18
- [Huntress Reports 18-Second Account Takeover Kit and CERT-EU Urges Shutdowns](https://thehackernews.com/2026/12/threatsday-18-second-account-hijack-ai.html) — The Hacker News, 2026-12-18
- [Google Cloud Promotes Spanner Code Graphs to Cut AI Agent Token Costs](https://cloud.google.com/blog/products/databases/cut-ai-coding-agent-token-costs-with-code-graphs-on-spanner) — Google, 2026-12-19
- [Pool Launches Sign in with Photos Toolkit for Granular Camera Roll Access](https://techcrunch.com/2026/12/17/pool-introduces-sign-in-with-photos-to-give-apps-smarter-access-to-your-camera-roll/) — TechCrunch, 2026-12-17
