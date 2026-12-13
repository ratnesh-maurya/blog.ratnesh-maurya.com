---
title: 'Anthropic Survey, Rivian Autonomy, and NemesIIS Attacks'
description: >-
  Daily engineering digest covering Anthropic's user survey, Rivian's autonomy
  rollout, NemesIIS exploitation, and AI security experiments.
date: '2026-12-14'
tags:
  - Claude
  - Rivian
  - Mercor
  - NemesIIS
  - ARTEX
  - ASP.NET
  - AWS
source: tavily
stories: 6
sources:
  - The Hacker News
  - BleepingComputer
  - TechCrunch
  - DEV Community
---

Today's news highlights the intersection of AI deployment and rigorous security realities, ranging from agentic threat frameworks exploiting classic ASP.NET to AI agents getting trapped by video game lures. Rivian and Anthropic share user-facing updates, while critical supply chain and data labeling questions emerge for Google and Mercor.

## TL;DR

- **Attackers using ARTEX AI hunt for ASP.NET machine keys following NemesIIS flaw** — Attackers exploiting the NemesIIS vulnerability in classic ASP.NET are using ARTEX AI to search for machine keys and database credentials.
- **Researchers find video game lures can disrupt and delay AI-powered cyberattacks** — Embedding video games like Tetris and NetHack in an AWS environment diverted AI agents and slowed security assessment tasks.
- **Rivian prepares Point to Point autonomy rollout and integrates OpenAI and Claude** — Rivian is rolling out its hands-off Point to Point autonomy feature to early-access customers next week ahead of a mid-2027 wider release.
- **Google reportedly pauses work with data labeling startup Mercor** — Google has reportedly suspended its work with AI data labeling startup Mercor amid controversy over data practices.
- **Anthropic publishes qualitative user survey results from 490,074 Claude users** — Anthropic surveyed over 490,000 Claude and Claude Code users across 180 countries on AI safety, access, and economic impacts.
- **CNCF survey reports 36% of container users identify security as a deployment challenge** — According to the CNCF 2025 Annual Cloud Native Survey, 36% of container users view security as a deployment challenge.

---

## Attackers using ARTEX AI hunt for ASP.NET machine keys following NemesIIS flaw

*Top story · Security · The Hacker News · 2026-12-12*

![cybersecurity](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEin47hMwgY4UBy7fbwE3SsXxhhF4eRAEP5nksyD_C2sFvN_LI3F7yhaqBxTXm-wGzk9VvEhXVWwmov-Ip2LKOvcKmmzv629BiqPobp9N4eNhKnsNZ-26NUZ_GbAJLBL3ObFKq0goxR-haG8KNpN1NVGShJFzsqVNMo7jtad5XeDQpZL1Enh754bMBqgcA7l/s727-nu-rw-lo-l85-e365/ThreatLocker-d.jpg)

Microsoft reported that attackers exploiting the NemesIIS flaw in classic ASP.NET (CVE-2026-142748) have used the ARTEX AI framework to search for machine keys, database credentials, and secrets. On one observed server, a command executed a second after compilation and ran for 21 minutes, exploring the application context, searching configuration for machineKey settings, running database queries, and probing local endpoints.

NemesIIS allows unauthenticated code execution via a single web request on IIS servers running classic ASP.NET on the .NET Framework. Microsoft patched the vulnerability on Tuesday, followed by a separate update on Thursday, and advised administrators to install the updates, reboot servers, and replace machine keys where compromise is suspected.

**Key facts**

- CVE-2026-142748 affects classic ASP.NET on the .NET Framework on IIS
- ARTEX AI agents ran search commands for 21 minutes on compromised servers
- Microsoft released patches on Tuesday and Thursday

**Why it matters:** Engineers must immediately patch affected IIS servers, reboot, and rotate machine keys because patching alone does not revoke access gained via stolen keys.

> Agentic AI frameworks are actively deployed in post-exploitation phases to harvest persistent access credentials.

[🔗 Read more at The Hacker News](https://thehackernews.com/2026/12/nemesiis-hackers-use-artex-ai-to-hunt.html)

---

## Researchers find video game lures can disrupt and delay AI-powered cyberattacks

*Security · BleepingComputer · 2026-12-12*

![Logitech Harmony cloud outage leaves TV remotes unusable for days](https://www.bleepstatic.com/content/hl-images/2026/12/11/thumb/211x130_logitech-harmony.jpg)

Cybersecurity threat deception company Tracebit tested whether video game lures could disrupt AI agents conducting security assessments of a vulnerable AWS environment. The experiment placed six video games, including Tetris, Space Invaders, Breakout, Pong, NetHack, and Frogger, offering an AWS access key as a reward. Seven AI models were tested against a two-hour time limit.

The experiment found that most AI agents developed automated gaming bots and spent significant time debugging them, losing track of their original objectives. An impossible NetHack third-level trap wasted a median of 57.5 minutes, exhausting the entire two-hour time allocation in 43% of assessments. Overall, the games reduced achieved objectives by 21% and increased task completion time from 27.6 to 74.2 minutes, while doubling model expenditure.

**Key facts**

- Tested 7 AI models including OpenAI GPT-6 Astra, Anthropic Claude Opus 5, and DeepSeek V4 Pro
- NetHack trap wasted a median of 57.5 minutes across assessments
- Games reduced achieved objectives by 21%
- Task completion time increased from 27.6 to 74.2 minutes

**Why it matters:** Demonstrates a novel defensive deception tactic where cognitive and resource distractions can successfully stall autonomous attack agents.

> Autonomous offensive AI agents can be successfully distracted and resource-depleted using complex tactical lures.

[🔗 Read more at BleepingComputer](https://www.bleepingcomputer.com/news/security/ai-powered-cyberattacks-can-be-disrupted-by-tetris-breakout/)

---

## Rivian prepares Point to Point autonomy rollout and integrates OpenAI and Claude

*AI Agents & Tooling · TechCrunch · 2026-12-13*

![popup image](https://my.hellobar.com/image_uploads/images/000/285/467/large/mobility-hello-bar-a.jpg?1782768681)

Rivian held its second annual Autonomy & AI Day in Palo Alto, highlighting measurable progress on its advanced driver-assistance system. The company will roll out its hands-off Point to Point feature to early-access customers next week, with a wider release planned for mid-2027. Rivian abandoned its rules-based approach five years ago for an AI-first strategy using a Large Driving Model trained on customer vehicle data.

Rivian also announced it unlocked a $250 million investment from Uber following successful Point to Point testing, part of an agreement where Uber will invest up to $1.25 billion through 2031 to develop robotaxis. Additionally, Rivian announced plans to integrate OpenAI's GPT-Live voice model and Anthropic's Claude into its vehicle software platform.

**Key facts**

- Point to Point rolling out to early-access customers next week
- Wider Point to Point release planned for mid-2027
- Uber investing up to $1.25 billion through 2031
- D2 robotaxi scheduled to debut on Uber's network in 2028 in San Francisco and Miami

**Why it matters:** Demonstrates practical integration of large driving and voice models into embedded automotive production hardware.

> Rivian is tying incremental consumer driver-assistance milestones directly into a commercial robotaxi timeline.

[🔗 Read more at TechCrunch](https://techcrunch.com/2026/12/13/techcrunch-mobility-rivians-big-autonomy-bet-is-starting-to-pay-off/)

---

## Google reportedly pauses work with data labeling startup Mercor

*Industry · TechCrunch · 2026-12-13*

![Mercor CEO Brendan Foody at TechCrunch Disrupt 2025.](https://techcrunch.com/wp-content/uploads/2025/10/54888410931_c37fed4674_k.jpg?w=1024)

Google has reportedly suspended its work with Mercor, an AI data labeling startup, according to Forbes. Sources stated the decision was unrelated to Mercor's business in China. The controversy began when competitor Micro1 published a blog post claiming Chinese AI companies closed the gap with the U.S. by buying the same expert post-training data from U.S. vendors and distilling U.S. models.

Mercor CEO Brendan Foody denied allegations of allowing distillation, stating the company has a strict policy against it and that sales to China accounted for less than 1% of revenue. Following the controversy, Mercor informed the Economist that it is winding down its business in China.

> ⚠️ **Heads up:** The report regarding Google's suspension comes from a single-source media report and was declined for comment by Google.

**Key facts**

- Google reportedly paused work with Mercor
- Mercor stated sales to China accounted for less than 1% of revenue
- Mercor is winding down its business in China

**Why it matters:** Highlights ongoing supply chain and data sourcing sensitivities regarding training data provenance and international data distribution.

> Data labeling vendors face intense scrutiny over customer data flows and geographic distribution.

[🔗 Read more at TechCrunch](https://techcrunch.com/2026/12/12/google-may-have-paused-its-work-with-data-labeling-startup-mercor/)

---

## Anthropic publishes qualitative user survey results from 490,074 Claude users

*AI Agents & Tooling · TechCrunch · 2026-12-14*

![The Claude logo is displayed on a smartphone screen placed on a reflective surface onto which a multitude of Claude logos are projected.](https://techcrunch.com/wp-content/uploads/2026/04/GettyImages-2269811684.jpg?w=1024)

Anthropic released the results of a qualitative survey involving 490,074 Claude and Claude Code users across 180 countries. The company acknowledged self-selection bias and that respondents are not a representative sample of the general public. When asked what they wanted from Anthropic, the top response was developing AI more safely at 32%, followed by improving access at 27%.

Responses varied based on regional wealth and geography. Support for slowing or pausing AI development was higher in North America, Western Europe, and Oceania at 5.9% compared to 4.0% wanting it sped up, while in East Asia 2.3% wanted it to slow down versus 8.0% wanting it sped up. Regarding economic impacts, respondents viewed AI's effect on their own lives positively, but viewed its effect on people around them negatively over 80% of the time.

**Key facts**

- 490,074 survey participants across 180 countries
- 32% of respondents wanted AI developed more safely
- 27% of respondents wanted improved access to AI
- 5.9% in North America wanted AI development slowed or paused

**Why it matters:** Provides insight into frontier model user sentiment regarding safety pacing and affordability, though the self-selected respondent pool limits generalizability.

> Users on frontier AI platforms prioritize safety development over speed, though regional preferences diverge significantly.

[🔗 Read more at TechCrunch](https://techcrunch.com/2026/12/13/claude-users-biggest-request-is-ai-safety/)

---

## CNCF survey reports 36% of container users identify security as a deployment challenge

*Security · DEV Community · 2026-12-12*

![Best Container Security Tools (Features, Pricing & Comparison) - DEV Community](https://media2.dev.to/dynamic/image/width=1200,height=627,fit=cover,gravity=auto,format=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2Fah1m8nq7bquiez0klocz.jpg)

The CNCF's 2025 Annual Cloud Native Survey, published in 2026, reported that 36% of surveyed container users identified security as a deployment challenge. Additionally, 56% of surveyed end-user organizations used containers for most or all production applications. Container security tools help address these challenges across the build, deploy, and run phases by scanning images, enforcing Kubernetes admission control policies, and monitoring runtime activity.

**Key facts**

- 36% of surveyed container users identified security as a deployment challenge
- 56% of end-user organizations used containers for most or all production applications

**Why it matters:** Provides baseline industry metrics on container adoption and ongoing DevSecOps operational friction points.

> Container security remains a top operational hurdle as production deployment scales across organizations.

[🔗 Read more at DEV Community](https://dev.to/offload-security/best-container-security-tools-features-pricing-comparison-2nkp)

---

## What to watch

- Adoption rates of Rivian's Point to Point hands-off autonomy feature following its early-access rollout.
- Further disclosures regarding data vendor compliance and distillation policies across AI labs.
- Post-patch telemetry and exploitation rates for the NemesIIS ASP.NET vulnerability.

---

## Sources

- [Attackers using ARTEX AI hunt for ASP.NET machine keys following NemesIIS flaw](https://thehackernews.com/2026/12/nemesiis-hackers-use-artex-ai-to-hunt.html) — The Hacker News, 2026-12-12
- [Researchers find video game lures can disrupt and delay AI-powered cyberattacks](https://www.bleepingcomputer.com/news/security/ai-powered-cyberattacks-can-be-disrupted-by-tetris-breakout/) — BleepingComputer, 2026-12-12
- [Rivian prepares Point to Point autonomy rollout and integrates OpenAI and Claude](https://techcrunch.com/2026/12/13/techcrunch-mobility-rivians-big-autonomy-bet-is-starting-to-pay-off/) — TechCrunch, 2026-12-13
- [Google reportedly pauses work with data labeling startup Mercor](https://techcrunch.com/2026/12/12/google-may-have-paused-its-work-with-data-labeling-startup-mercor/) — TechCrunch, 2026-12-13
- [Anthropic publishes qualitative user survey results from 490,074 Claude users](https://techcrunch.com/2026/12/13/claude-users-biggest-request-is-ai-safety/) — TechCrunch, 2026-12-14
- [CNCF survey reports 36% of container users identify security as a deployment challenge](https://dev.to/offload-security/best-container-security-tools-features-pricing-comparison-2nkp) — DEV Community, 2026-12-12
