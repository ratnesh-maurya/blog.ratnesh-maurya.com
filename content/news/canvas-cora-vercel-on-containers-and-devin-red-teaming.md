---
title: 'Canva''s Cora, Vercel on Containers, and Devin Red Teaming'
description: >-
  Daily engineering digest covering Canva's Cora AI assistant, Vercel CTO on
  containers and CVEs, Inco AI inference, and Devin Red Teaming.
date: '2026-12-09'
tags:
  - Canva
  - Cora
  - Vercel
  - Devin
  - Inco AI
  - Claude Code
  - Anything
source: tavily
stories: 6
sources:
  - The New Stack
  - TechCrunch
  - Anthropic
---

The intersection of autonomous tooling and infrastructure cost reduction defines today's updates, led by Canva's new multi-tool AI assistant architecture and a provocative stance on container security. While agentic workflows expand into penetration testing and data analysis, underlying infrastructure economics remain under intense scrutiny.

## TL;DR

- **Vercel CTO says containers are dying due to automated AI dependency updates** — Vercel CTO Malte Ubl argues containers are declining as platforms shift toward directly patching application dependencies.
- **Cognition launches Devin Red Teaming for autonomous security testing** — Cognition launched Devin Red Teaming, a managed service using AI agents to find, exploit, and fix vulnerabilities in production.
- **Canva launches Cora AI assistant aiming for 90 percent cost reduction** — Canva released Cora, an AI assistant built to coordinate across tools, reduce AI costs by 90%, and streamline design generation.
- **Inco AI raises 45 million dollars for agent-driven speculative decoding** — Inco AI raised $45M in a seed round to optimize AI inference throughput using specialized agents and speculative decoding.
- **Anthropic study tracks coding agent impact on social science productivity** — Anthropic published a study showing quantitative social scientists given Claude Code started 14% more projects.
- **Vibe-coding startup Anything shuts down AI app builder and Skydive platform** — Anything is shutting down its AI-powered app builder and Skydive agent platform, advising users to migrate to Replit.

---

## Vercel CTO says containers are dying due to automated AI dependency updates

*Top story · Security · The New Stack · 2026-12-08*

![The container is dying, says Vercel's CTO. Blame the flood of AI-found CVEs. - The New Stack](https://cdn.thenewstack.io/media/2026/12/383bf3b4-vercel_triangle.png)

Vercel CTO Malte Ubl claims that containers are on their way out as platforms move toward taking direct responsibility for open source application dependencies. According to Ubl, automatic dependency updates require treating the application as less of a black box than standard containerization allows.

While Vercel continues to run containers and recently launched its own container registry and container image support for functions, Ubl states the company is shifting toward managing the entire bill of materials for customer apps. Vercel already patches Node.js runtimes directly because applications run without traditional container wrappers.

Ubl notes that while layering mechanisms exist to handle similar updates inside containers, such as Google Cloud Run's base image updates, they remain limited to system runtimes rather than custom application dependencies.

**Key facts**

- Malte Ubl is the CTO of Vercel.
- Vercel launched a container registry in June.
- Container image support for Vercel Functions is currently in beta.

**Why it matters:** Platform engineers must prepare for a shift where serverless and managed hosts take over dependency patching, forcing a reassessment of traditional black-box container workflows.

> The rise of automated vulnerability patching is pushing cloud platforms to handle application dependencies directly, challenging traditional container boundaries.

[🔗 Read more at The New Stack](https://thenewstack.io/the-container-is-dying-says-vercels-cto-blame-the-flood-of-ai-found-cves)

---

## Cognition launches Devin Red Teaming for autonomous security testing

*Security · The New Stack · 2026-12-08*

![Devin is no longer just a coding agent — now it hacks software, too - The New Stack](https://cdn.thenewstack.io/media/2026/12/c4964e39-getty-images-ltpb_winc3y-unsplash-scaled.jpg)

Cognition has launched Devin Red Teaming, a managed penetration testing service powered by swarms of autonomous coding agents. Supervised by security researchers, the agents map exposed hosts, exploit vulnerabilities in authorized environments, and trace issues to source code before generating pull requests with fixes.

The service utilizes Anthropic's Claude Mythos, a proprietary cybersecurity model, and SWE-2.1 Cyber. Pylon, Parallel, and Gumloop participated in the private beta, during which hundreds of high-severity vulnerabilities were disclosed. Cognition recently raised over $3 billion at a $78 billion valuation, disclosing that roughly 20% of Devin sessions involve security work.

Cognition is offering one free comprehensive assessment per organization through January 2027 as part of a $100 million free security scan commitment.

**Key facts**

- Devin Red Teaming launched by Cognition on Monday.
- Powered by Claude Mythos and SWE-2.1 Cyber.
- Cognition raised over $3 billion at a $78 billion valuation.
- Offers one free comprehensive assessment per organization through January 2027.

**Why it matters:** Security and platform teams can use autonomous agentic pen-testing to continuously audit production attack surfaces and accelerate pull-request remediation for infrastructure bugs.

> Autonomous red teaming agents can validate production vulnerabilities and generate targeted patches within hours instead of weeks.

[🔗 Read more at The New Stack](https://thenewstack.io/cognition-devin-red-teaming)

---

## Canva launches Cora AI assistant aiming for 90 percent cost reduction

*AI Agents & Tooling · TechCrunch · 2026-12-08*

![Canva launches Cora, a new AI assistant, after layoffs and slowing growth - TechCrunch](https://techcrunch.com/wp-content/uploads/2026/12/Cora.jpeg?w=1024)

Canva has launched Cora, a new AI assistant designed to operate across its platform to build posters, websites, spreadsheets, presentations, and charts. The release follows massive layoffs and lowered growth projections as the company manages surging AI infrastructure costs. Cora runs on Canva's proprietary image generation, design editing, and comprehension models.

According to Canva, this custom approach will reduce AI running costs by 90% compared to using general frontier models. The assistant is built to coordinate between multiple tools and adhere closely to design guidelines while staying off to the side of the user interface. Canva started building Cora eight months ago to replace a previous mid-intelligence architecture that proved too expensive at scale.

The assistant is rolling out starting this week to free and paid users across Standard, Premium, and Ultra tiers. Canva reports that over 80 million people have used its AI features to date.

**Key facts**

- Cora reduces AI costs by 90% compared to frontier models.
- Built over eight months by Canva's AI team.
- Rolls out starting this week across Standard, Premium, and Ultra tiers.
- Over 80 million users have used Canva AI features.

**Why it matters:** Engineering teams evaluating internal AI assistants should note Canva's architectural shift away from costly third-party frontier models toward specialized, lower-cost internal routing layers to achieve unit-economic viability at scale.

> Specialized internal model routing can drastically cut operating costs for high-volume platform features compared to generic frontier models.

[🔗 Read more at TechCrunch](https://techcrunch.com/2026/12/08/canva-launches-cora-a-new-ai-assistant-after-layoffs-and-slowing-growth/)

---

## Inco AI raises 45 million dollars for agent-driven speculative decoding

*AI Agents & Tooling · TechCrunch · 2026-12-08*

![The picture shows two men sitting on a yellow-browng couch, with Inco's logo on a gray wall behind them.](https://techcrunch.com/wp-content/uploads/2026/12/inco-ai-e1796669383802.jpg?w=1024)

Palo Alto-based startup Inco AI has raised $45 million in a seed funding round led by B Capital, E14, and Tectonic. Founded by MIT alumni Lucas Liebenwein and Zhijian Liu, the company builds its optimization platform on DFlash, an open-source framework from UC San Diego.

Inco uses AI agents to continuously analyze workloads between chips, kernels, memory, and models in real time. The platform implements speculative decoding, where a smaller model guesses token sequences and a larger model verifies them to reduce computational overhead.

The startup charges smaller customers per token, offers volume discounts, and sells dedicated inference capacity to large enterprises. Inco reports serving about 4 trillion tokens a day.

**Key facts**

- $45 million raised in a seed funding round.
- Led by B Capital, E14, and Tectonic.
- Serves approximately 4 trillion tokens a day.
- Founded by Lucas Liebenwein and Zhijian Liu.

**Why it matters:** Engineering teams scaling high-volume LLM applications should evaluate speculative decoding frameworks and specialized infrastructure providers to optimize latency and compute costs.

> Dynamic workload analysis and speculative decoding can yield massive throughput gains for production inference pipelines.

[🔗 Read more at TechCrunch](https://techcrunch.com/2026/12/08/inco-ai-wants-to-speed-up-ai-inference-using-you-guessed-it-ai-agents/)

---

## Anthropic study tracks coding agent impact on social science productivity

*AI Agents & Tooling · Anthropic · 2026-12-07*

![Can coding agents accelerate social science?](https://assets.claude.com/f3c2d160aca624141f45c66ddaa66ebbd685fac6.jpg?w=2560&q=70&fm=webp&fit=max)

Anthropic published a working paper studying the impact of coding agents on social science productivity through a randomized controlled trial launched in March 2026. Researchers provided 400 quantitative social scientists with free access to Claude Code for two months and tracked them alongside a control group and a group of early adopters.

Regular coding agent use among surveyed scientists grew from 20% in March 2026 to 40% in October 2026. Participants with Claude Code access utilized AI more frequently for data cleaning, analysis, and robustness checks, and started 14% more empirical research projects than the control group.

However, the study found null results regarding research quality and papers submitted or posted after six months. Participants noted that data availability and writing remained the primary bottlenecks rather than coding tasks.

**Key facts**

- Study tracked 1,208 qualified respondents over six months.
- Coding agent adoption among surveyed scientists rose from 20% to 40%.
- Treated researchers started 14% more empirical research projects.

**Why it matters:** Engineering leaders evaluating AI productivity tools should note that while coding agents accelerate specific execution tasks like data cleaning, overall workflow bottlenecks often remain tied to upstream data availability and human review.

> Coding agents successfully accelerate technical implementation tasks, but organizational and data bottlenecks still limit end-to-end output.

[🔗 Read more at Anthropic](https://www.anthropic.com/research/social-science-rct)

---

## Vibe-coding startup Anything shuts down AI app builder and Skydive platform

*Industry · TechCrunch · 2026-12-07*

![Anything](https://techcrunch.com/wp-content/uploads/2026/12/anything-ai.jpg?w=1024)

San Francisco-based vibe-coding startup Anything is shutting down its AI-powered app builder platform just over a year after raising funding at a $100 million valuation. Users were notified via email that the app editor will be disabled on December 11, with hosting services discontinued on January 4, 2027.

Users have until March 4 to export code, databases, and assets. Anything recommends migrating applications to rival platform Replit. The startup previously raised $11 million from investors including Footwork, Uncork Capital, and Bessemer Venture Partners.

Additionally, Anything's agent platform Skydive is winding down its existing operations by January 4, with data permanently deleted by April 4. The shutdown follows recent contractions in the vibe-coding market, including the closure of Indian startup Rocket.

**Key facts**

- App editor disables on December 11; hosting ends January 4, 2027.
- Users have until March 4 to export projects.
- Raised $11 million at a $100 million valuation last year.
- Recommended migration target for users is Replit.

**Why it matters:** Engineering teams relying on early-stage vibe-coding platforms for production or prototyping must account for vendor shutdown risks and secure data export pathways.

> The consolidation and shutdown of early-stage AI app builders underscores the operational risk of depending on niche platform-as-a-service startups.

[🔗 Read more at TechCrunch](https://techcrunch.com/2026/12/06/vibe-coding-startup-anything-shuts-down-its-ai-app-builder-a-year-after-reaching-100m-valuation/)

---

## What to watch

- Enterprise adoption rates of Devin Red Teaming during Cognition's free scan promotion through January 2027.
- Real-world customer cost and latency metrics for Canva's newly deployed Cora assistant architecture.
- Migration patterns of former Anything users transitioning applications to Replit and other platforms.

---

## Sources

- [Vercel CTO says containers are dying due to automated AI dependency updates](https://thenewstack.io/the-container-is-dying-says-vercels-cto-blame-the-flood-of-ai-found-cves) — The New Stack, 2026-12-08
- [Cognition launches Devin Red Teaming for autonomous security testing](https://thenewstack.io/cognition-devin-red-teaming) — The New Stack, 2026-12-08
- [Canva launches Cora AI assistant aiming for 90 percent cost reduction](https://techcrunch.com/2026/12/08/canva-launches-cora-a-new-ai-assistant-after-layoffs-and-slowing-growth/) — TechCrunch, 2026-12-08
- [Inco AI raises 45 million dollars for agent-driven speculative decoding](https://techcrunch.com/2026/12/08/inco-ai-wants-to-speed-up-ai-inference-using-you-guessed-it-ai-agents/) — TechCrunch, 2026-12-08
- [Anthropic study tracks coding agent impact on social science productivity](https://www.anthropic.com/research/social-science-rct) — Anthropic, 2026-12-07
- [Vibe-coding startup Anything shuts down AI app builder and Skydive platform](https://techcrunch.com/2026/12/06/vibe-coding-startup-anything-shuts-down-its-ai-app-builder-a-year-after-reaching-100m-valuation/) — TechCrunch, 2026-12-07
