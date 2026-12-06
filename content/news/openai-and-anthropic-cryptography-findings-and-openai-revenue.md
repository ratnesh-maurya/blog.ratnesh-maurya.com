---
title: OpenAI and Anthropic Cryptography Findings and OpenAI Revenue
description: >-
  Daily engineering digest covering OpenAI and Anthropic cryptography
  discoveries, OpenAI revenue figures, and independent safety evaluations.
date: '2026-12-06'
tags:
  - OpenAI
  - Anthropic
  - Apollo Research
  - RSA
  - Elliptic Curve
  - GPT-6.2
  - NIST
source: tavily
stories: 4
sources:
  - TechCrunch
  - The Hacker News
---

Major AI labs confirmed underlying cryptography weaknesses discovered during model testing while navigating financial milestones and independent safety scrutiny. Engineering teams face accelerated post-quantum migration timelines amidst these disclosures.

## TL;DR

- **OpenAI and Anthropic reveal mathematical cryptography weaknesses found during testing** — OpenAI and Anthropic disclosed underlying mathematical cryptography weaknesses found during AI model testing, posing no immediate threat.
- **OpenAI and Anthropic confirm cryptography weaknesses found in AI model testing** — OpenAI and Anthropic confirm they found internet cryptography weaknesses during AI model testing, prompting early post-quantum migration.
- **OpenAI annualized revenue hovers at $50B with ad run rate hitting $3B on Cyber Monday** — OpenAI reached roughly $50 billion in annualized revenue by November, with a temporary Cyber Monday ad run rate of $3 billion.
- **Apollo Research executive states OpenAI restricted independent model safety evaluators** — An Apollo Research executive reported that OpenAI limited safety evaluators to assessing only one part of one model's training.

---

## OpenAI and Anthropic reveal mathematical cryptography weaknesses found during testing

*Top story · AI Models · TechCrunch · 2026-12-06*

![OpenAI and Anthropic say newfound cryptography vulnerabilities ‘aren’t an immediate threat’ - TechCrunch](https://techcrunch.com/wp-content/uploads/2026/12/GettyImages-2268988414.jpg?w=1024)

OpenAI and Anthropic released a joint statement confirming they separately uncovered weaknesses in underlying cryptography mathematics during tests of unreleased AI models. The findings prompted a U.S. government warning and industry-wide support to accelerate post-quantum cryptography transitions. Cloudflare CEO Matthew Prince noted via social media that RSA or Elliptic Curve cryptography could be affected, though the labs emphasized the math has always existed and is not an immediate threat to the public.

The companies restricted access to their findings, added model safeguards, and are withholding discovery methods and timelines. Major tech firms including Amazon, Apple, Google, Meta, Microsoft, Oracle, OpenAI, and Anthropic signed a statement supporting faster migration to post-quantum standards.

**Key facts**

- Joint statement released by OpenAI and Anthropic on Dec 5, 2026
- Weaknesses exist in underlying mathematics and are not an immediate threat
- Participating companies include Amazon, Apple, Cloudflare, Google, Meta, Microsoft, OpenAI, and Oracle

**Why it matters:** Systems and security engineers should audit infrastructure using RSA and Elliptic Curve cryptography and prepare for accelerated post-quantum migration timelines.

> Underlying math vulnerabilities in internet cryptography discovered during AI testing have sparked industry-wide acceleration toward post-quantum standards.

[🔗 Read more at TechCrunch](https://techcrunch.com/2026/12/05/openai-and-anthropic-say-newfound-cryptography-vulnerabilities-arent-an-immediate-threat/)

---

## OpenAI and Anthropic confirm cryptography weaknesses found in AI model testing

*AI Models · The Hacker News · 2026-12-05*

![cybersecurity](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEin47hMwgY4UBy7fbwE3SsXxhhF4eRAEP5nksyD_C2sFvN_LI3F7yhaqBxTXm-wGzk9VvEhXVWwmov-Ip2LKOvcKmmzv629BiqPobp9N4eNhKnsNZ-26NUZ_GbAJLBL3ObFKq0goxR-haG8KNpN1NVGShJFzsqVNMo7jtad5XeDQpZL1Enh754bMBqgcA7l/s727-nu-rw-lo-l85-e365/ThreatLocker-d.jpg)

Researchers at OpenAI and Anthropic confirmed they separately discovered internet cryptography weaknesses during recent tests of unreleased AI models. The U.S. National Security Agency issued a warning urging immediate post-quantum cryptography adoption for National Security Systems based on these disclosures.

The discoveries leave NIST post-quantum standards untouched. Both labs plan to transition their systems to post-quantum cryptography in the first half of 2027, ahead of schedule. They are withholding methods, restricting finding access, and implementing model safeguards to prevent assisting new attacks.

**Key facts**

- Transition to post-quantum cryptography planned for first half of 2027
- Flaws uncovered during tests of unreleased AI models in recent months
- NIST post-quantum standards remain untouched by the findings

**Why it matters:** Organizations must evaluate their cryptographic inventory and expedite roadmaps toward NIST post-quantum standards ahead of 2027.

> Labs are moving system migrations to post-quantum cryptography up to the first half of 2027 following internal AI test discoveries.

[🔗 Read more at The Hacker News](https://thehackernews.com/2026/12/openai-and-anthropic-confirm.html)

---

## OpenAI annualized revenue hovers at $50B with ad run rate hitting $3B on Cyber Monday

*Industry · TechCrunch · 2026-12-05*

![Open AI CEO Sam Altman](https://techcrunch.com/wp-content/uploads/2025/04/GettyImages-2197366846.jpg?w=1024)

OpenAI reached approximately $50 billion in annualized revenue by the end of November, remaining flat compared to two months prior and signaling slower recent growth. Concurrently, CFO Sarah Friar noted an annualized $3 billion run rate for advertising derived from a single day's performance on Cyber Monday.

OpenAI also introduced new flagship model versions on November 17 alongside a billing mistake. Tibo Sottiaux noted a launch discount error on GPT-6.2 Astra and Sol, after which limits were adjusted to reach thresholds 40 percent faster on GPT-6.2 Astra and 25 percent faster on Sol. The company holds over $130 billion on its balance sheet.

> ⚠️ **Heads up:** Revenue figures are based on source reports and a single day extrapolation for advertising.

**Key facts**

- Annualized revenue reached about $50 billion by the end of November
- Cyber Monday ad run rate annualized at $3 billion based on a single day
- GPT-6.2 Astra limits reached 40 percent faster and Sol 25 percent faster after billing fix

**Why it matters:** Developers relying on GPT-6.2 Astra and Sol need to account for faster credit consumption limits following billing adjustments.

> OpenAI's revenue plateaued around $50 billion as model usage limits were adjusted following a launch billing error.

[🔗 Read more at TechCrunch](https://techcrunch.com/2026/12/04/openais-annualized-revenue-reportedly-hovers-at-50b/)

---

## Apollo Research executive states OpenAI restricted independent model safety evaluators

*AI Agents & Tooling · TechCrunch · 2026-12-05*

![OpenAI is restricting its independent evaluators, Apollo Research exec says - TechCrunch](https://techcrunch.com/wp-content/uploads/2026/12/GettyImages-2297239919.jpg?w=1024)

Alex Meinke, head of research at independent evaluator Apollo Research, stated that OpenAI restricted the scope of their pilot safety program to one part of a single model's training rather than providing promised access. The non-profit safety group Nightingale also issued a memo stating access is insufficient to evaluate whether models align with human intentions.

Apollo was tasked with assessing whether models would act against developers and if safeguards could detect such behavior. Commentator Roon responded that the reference is to the entire reinforcement learning training lineage of the GPT-next frontier model.

> ⚠️ **Heads up:** Evaluator access terms and constraints are based on statements from participating safety researchers.

**Key facts**

- Apollo Research engaged in a four-month evaluation stint inside OpenAI
- Access was limited to one part of one model's training
- Evaluation focus includes testing if models secretly work against developers

**Why it matters:** Engineers and compliance officers evaluating AI safety claims must account for restricted transparency in third-party model auditing arrangements.

> Independent safety evaluators report limited access inside OpenAI, raising questions about third-party transparency and model alignment auditing.

[🔗 Read more at TechCrunch](https://techcrunch.com/2026/12/04/openai-is-restricting-its-independent-evaluators-apollo-research-exec-says/)

---

## What to watch

- Further industry and government announcements regarding the newly disclosed cryptography mathematical weaknesses and transition timelines
- Independent verification and public reporting on post-quantum cryptography migration progress by major tech labs through 2027
- Response from lawmakers regarding transparency and access levels for independent AI safety evaluation pilots

---

## Sources

- [OpenAI and Anthropic reveal mathematical cryptography weaknesses found during testing](https://techcrunch.com/2026/12/05/openai-and-anthropic-say-newfound-cryptography-vulnerabilities-arent-an-immediate-threat/) — TechCrunch, 2026-12-06
- [OpenAI and Anthropic confirm cryptography weaknesses found in AI model testing](https://thehackernews.com/2026/12/openai-and-anthropic-confirm.html) — The Hacker News, 2026-12-05
- [OpenAI annualized revenue hovers at $50B with ad run rate hitting $3B on Cyber Monday](https://techcrunch.com/2026/12/04/openais-annualized-revenue-reportedly-hovers-at-50b/) — TechCrunch, 2026-12-05
- [Apollo Research executive states OpenAI restricted independent model safety evaluators](https://techcrunch.com/2026/12/04/openai-is-restricting-its-independent-evaluators-apollo-research-exec-says/) — TechCrunch, 2026-12-05
