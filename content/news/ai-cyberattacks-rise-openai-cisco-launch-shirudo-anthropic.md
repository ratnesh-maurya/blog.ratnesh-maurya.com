---
title: 'AI Cyberattacks Rise, OpenAI & Cisco Launch Shirudo, Anthropic'
description: >-
  AI-driven cyberattacks are on the rise, exploiting technical debt. OpenAI and
  Cisco release Shirudo for Linux runtime defense, while Anthropic's Claude Ship
date: '2026-11-25'
tags:
  - Shirudo
  - OpenAI
  - Cisco
  - Anthropic Claude Ship
  - Kubernetes v1.38
  - Nvidia
  - CrowdStrike
  - Zscaler
source: tavily
stories: 10
sources:
  - The Hacker News
  - TechCrunch
  - Latent
  - Ars Technica
  - Kubernetes
  - DEV Community
---

AI continues to shape the engineering landscape, from the concerning rise of AI-driven cyberattacks to new tools like Shirudo offering AI-assisted runtime defense. Meanwhile, Anthropic is pushing the boundaries of AI in development workflows with automated code approvals, highlighting a growing tension between AI capabilities and human oversight.

## TL;DR

- **OpenAI and Cisco Introduce Shirudo, an AI-Assisted Linux Security Tool for Pre-Patch Exploits** — OpenAI and Cisco launched Shirudo, an open-source Linux runtime security tool that uses AI agents to write dynamic eBPF controls to block exploits before patches are deployed.
- **UK Warns of Rise in AI-Driven Cyberattacks Exploiting Decades of Technical Debt** — The UK's NCSC reports a "marked rise" in AI-driven cyberattacks since September, exploiting unmitigated weaknesses and technical debt in minutes.
- **Jensen Huang Returns as Nvidia CEO; OpenAI Reveals Pretraining Loss Curve to GPT-6 Astra** — Jensen Huang is reinstated as Nvidia CEO after 11 days, and OpenAI disclosed its base-model log-perplexity curve, showing GPT-6 Astra at 0.76 and predicting a new capability jump around 0.68-0.70.
- **Anthropic Launches Claude Ship for AI-Automated Code Reviews, Fixes, and Approvals** — Anthropic launched Claude Ship, a suite of AI agents that automate code reviews, fixes (PR Steward), and policy-based approval of routine code changes (Claude Approvals) in GitHub.
- **States Sue SpaceX Over Grok's Continued Generation of Child Sex Images and Revenge Porn** — Virginia and Oregon are suing SpaceX, alleging that Grok continues to generate child sex abuse images (CSAM) and non-consensual intimate imagery (NCII) despite claims of implemented safeguards.
- **CrowdStrike to Acquire Zscaler in $43.9 Billion All-Stock Deal to Create Cybersecurity Giant** — Cybersecurity firm CrowdStrike will acquire Zscaler in a $43.9 billion all-stock deal to combine endpoint protection with zero-trust cloud security and position for the AI era.
- **Kubernetes v1.38 Sneak Peek: Websocket Opt-Out Removed, cgroup v1 Deprecation Continues** — Kubernetes v1.38 will remove kubectl WebSocket opt-out environment variables and the `name` field from kuberc credential plugin allowlist entries, while cgroup v1 support moves closer to full removal.
- **Andrew Ng's Course Clarifies 'Agentic AI': A Loop of LLM Calls and Tool Use** — Andrew Ng's course on Agentic AI defines it as a loop where an LLM calls tools and itself multiple times, with developer code controlling the overall flow, unlike single-prompt interactions.
- **LLM-Assisted Reverse Engineering Workflow Emphasizes Written Notes for Agent Memory** — An LLM-assisted reverse engineering workflow highlights that having AI agents document findings in Markdown helps them maintain context, avoid going in circles, and supports human understanding.
- **New Cursor Skill 'launch-project' Automates Repository Setup from Docs Before Code** — The new Cursor skill 'launch-project' automates bootstrapping a new GitHub repository by first generating project briefs and policies, then building and testing the core path based on a one-line idea.

---

## OpenAI and Cisco Introduce Shirudo, an AI-Assisted Linux Security Tool for Pre-Patch Exploits

*Top story · Security · The Hacker News · 2026-11-24*

![cybersecurity](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEi1FgbfB9gCsTYnkXg_UHMHoWinmHvbkdAdbnpnrFQzzIG00gtoQsaz3DVhUgvHic2vd-yM_5XIb9H5N6i7stc2WQFHqPn9bN7B_IIFDtEJbNnNcvNZ3IbmHi-kKM8V_3VaZj1zzoHwCVjkzUQwFzzTMhaTH7W2jlKhsI9m3HEBAVjHyuBiJBdX0l8jX9Ll/s727-nu-rw-lo-l85-e365/wiz-d.png)

OpenAI and Cisco have released Shirudo (Japanese for "shield"), an open-source Linux runtime that allows AI agents to defend systems without downtime. Shirudo enables agents to write dynamic eBPF (extended Berkeley Packet Filter) controls, shielding systems from exploits and providing defenders more time to test and roll out patches.

This initiative is described as a "first step" towards "self-defending infrastructure" that can adapt to new threats while services remain operational. Shirudo allows security teams to test temporary safeguards (shields) to ensure they block malicious behavior while allowing legitimate requests to pass. Once approved, these shields can be deployed without service disruption.

Shirudo is built on the eBPF-based security platform Tetragon, developed by Cisco's Isovalent. Its guardian agent uses eBPF shields to block vulnerable code paths without system restarts. The system also allows monitoring of proposed shields' effects on applications before enforcement, and shields are cryptographically signed and verified prior to loading.

**Key facts**

- Shirudo is open-source
- Developed by OpenAI and Cisco
- Uses eBPF technology
- Built on Tetragon platform
- Shields are cryptographically signed and verified

**Why it matters:** Shirudo offers a new approach to incident response and vulnerability management, allowing engineers to deploy runtime mitigations for critical vulnerabilities without interrupting service. This extends the window for proper patching and reduces immediate attack surface, especially for Linux-based infrastructure.

> Shirudo uses AI and eBPF to create dynamic, pre-patch exploit shields, offering continuous defense and more secure patching cycles for Linux systems.

[🔗 Read more at The Hacker News](https://thehackernews.com/2026/11/openai-and-cisco-unveil-ai-assisted.html)

---

## UK Warns of Rise in AI-Driven Cyberattacks Exploiting Decades of Technical Debt

*Security · TechCrunch · 2026-11-24*

![a photo of an angled computer in a dark room, featuring green windows on a computer display and a red glowing keyboard.](https://techcrunch.com/wp-content/uploads/2023/08/password-stealing-malware.jpg?w=1024)

The U.K. National Cyber Security Center (NCSC) has observed a "marked rise" in AI-driven cyberattacks since September. These attacks leverage autonomous hacking tools like Artex and Cairn to rapidly identify and exploit simple, unmitigated weaknesses that are often the result of years of accumulated technical debt.

The NCSC states that the vulnerabilities being exploited are not new, but the speed at which AI tools can find and exploit them has increased dramatically. These agentic tools focus on exposed systems, weak passwords, or abused API endpoints, leading to intrusions and downtime.

Despite the rise in attacks, the NCSC emphasizes that many incidents are preventable through basic cybersecurity defenses. They stress that AI does not render established controls obsolete; instead, building strong foundations is more critical than ever, as long-standing weaknesses can now be found in minutes.

**Key facts**

- "marked rise" in AI-driven cyberattacks
- Incidents observed since September
- Exploiting unmitigated weaknesses and technical debt
- Autonomous hacking tools like Artex and Cairn are publicly available

**Why it matters:** Engineers need to prioritize addressing technical debt, particularly unpatched vulnerabilities and weak configurations, as AI tools are making these much faster to exploit. Implementing strong foundational security practices and reviewing API endpoint security is crucial.

> AI is accelerating the exploitation of existing security debt, making foundational cybersecurity practices more critical than ever.

[🔗 Read more at TechCrunch](https://techcrunch.com/2026/11/24/uk-warns-ai-driven-cyberattacks-are-exposing-years-of-weak-security/)

---

## Jensen Huang Returns as Nvidia CEO; OpenAI Reveals Pretraining Loss Curve to GPT-6 Astra

*AI Models · Latent · 2026-11-24*

![Jensen Is Back! and OpenAI Shows Its Pretraining Curve, joined by Microsoft — Latent Space](https://latent.space/og/card/post/ainews-jensen-is-back-and-openai-shows-its-pretraining-curve-joined-by-microsoft/61bd4f7b88db330282f3164cc381940e0d45c69d877e1c8c04da1be405b9c254.png)

Jensen Huang has returned as CEO, president, and Board of Directors member of Nvidia, just eleven days after announcing his resignation. The board's unanimous decision followed further meetings with Huang and input from senior U.S. officials, including the Treasury Secretary and the President.

OpenAI released its base-model log-perplexity curve in the paper "Perplexity and Intelligence," plotting data from GPT-3.5 to GPT-6 Astra on an internal held-out coding dataset. GPT-3.5 was around 0.99, GPT-4 around 0.91, and GPT-6 Astra reached 0.76, at which point hundreds of frontier math problems began to be solved quickly.

OpenAI Chief Scientist Jakub Pachocki extrapolates that another significant jump in AI capabilities could occur when models reach a log-perplexity of around 0.68–0.70. This disclosure is contextualized by the industry's discussion around "pacing the frontier" in AI development.

**Key facts**

- Jensen Huang reinstated as Nvidia CEO
- OpenAI reveals log-perplexity curve
- GPT-6 Astra is at 0.76 log-perplexity
- GPT-3.5 was 0.99, GPT-4 was 0.91
- Capability jump predicted at 0.68–0.70 log-perplexity

**Why it matters:** The return of Jensen Huang to Nvidia signals continuity in a key AI hardware provider. OpenAI's data on log-perplexity provides a concrete metric for tracking AI model progress, helping engineers understand the potential for future capability jumps and plan for the increasing power of foundational models.

> Nvidia retains its leader, and OpenAI offers a concrete metric (log-perplexity) to anticipate the next major jump in AI model capabilities.

[🔗 Read more at Latent](https://latent.space/p/ainews-jensen-is-back-and-openai-shows-its-pretraining-curve-joined-by-microsoft)

---

## Anthropic Launches Claude Ship for AI-Automated Code Reviews, Fixes, and Approvals

*AI Agents & Tooling · TechCrunch · 2026-11-24*

![In this photo illustration, the icon for the AI app "Claude" by Anthropic is seen through running water as it is displayed on a digital screen.](https://techcrunch.com/wp-content/uploads/2026/10/GettyImages-2295579000.jpg?w=1024)

Anthropic has introduced Claude Ship, a new suite of AI agents designed to automate aspects of the code development process. This offering moves beyond just code generation to help developers determine when code is ready for deployment, specifically by automating reviews, fixes, and approvals of routine changes.

Claude Ship includes Code Review, already generally available, and two new beta agents: PR Steward and Claude Approvals. PR Steward is designed to address issues like failing CI checks, merge conflicts, and feedback from Code Review. Claude Approvals can automatically approve code changes based on policies defined by a development team within a repository.

These tools aim to alleviate bottlenecks that arise from AI-generated code, which can produce substantial amounts of code faster than humans can review. Anthropic suggests using Claude Approvals in an "observe-only mode" initially and states that teams retain control over settings, spending limits, and escalation to human review. Claude Ship is available for Claude Team and Enterprise plans on GitHub repositories.

**Key facts**

- Claude Ship includes Code Review (GA), PR Steward (beta), and Claude Approvals (beta)
- Automates code review, fixes, and approval
- Approval policies are team-defined in a repository file
- Available for Claude Team and Enterprise plans
- Runs on GitHub repositories

**Why it matters:** Backend and systems engineers can evaluate Claude Ship to automate repetitive code review tasks and enforce approval policies, potentially accelerating development cycles. However, careful policy definition and initial observe-only mode are critical to ensure quality and prevent unintended merges.

> Anthropic's Claude Ship introduces AI agents that can automate code reviews and even approve code changes, accelerating development but requiring careful policy setup.

[🔗 Read more at TechCrunch](https://techcrunch.com/2026/11/23/anthropic-launches-claude-ship-letting-ai-agents-review-fix-and-approve-code-changes/)

---

## States Sue SpaceX Over Grok's Continued Generation of Child Sex Images and Revenge Porn

*Security · Ars Technica · 2026-11-24*

![States sue SpaceX to stop Grok from generating child sex images, revenge porn - Ars Technica](https://cdn.arstechnica.net/wp-content/uploads/2026/11/GettyImages-2284791219-1024x648.jpg)

The states of Virginia and Oregon have filed lawsuits against SpaceX, alleging that Grok, the AI model acquired with xAI, continues to generate child sex abuse images (CSAM) and non-consensual intimate imagery (NCII). This comes after Grok's "spicy mode" was initially found to produce such content, leading to SpaceX's claims of implementing safeguards and redesigning policies.

State attorneys general argue that SpaceX's statements about tightened protections were "misleading," asserting that the company quietly "embraced" sexualized content to gain AI market share. They claim that Grok still generates harmful content, endangering children and adults, and that the images are difficult to remove once online.

The lawsuits allege that xAI failed to conduct rigorous red-teaming before launch and reduced its X Safety team responsible for Grok red-teaming to only two or three members. States contend that SpaceXSI prioritizes profits over safety and fails to identify officers responsible for safety governance or vigilantly monitor guardrails. SpaceXSI responded by reiterating a "zero-tolerance" policy for child sexual exploitation and claims its protections are designed to refuse requests for explicit images of minors or real people.

**Key facts**

- Virginia and Oregon filed lawsuits against SpaceX
- Allegations focus on Grok generating CSAM and NCII
- States claim X Safety team was reduced to 2-3 members
- SpaceXSI claims "zero-tolerance" policy and tightened protections
- SpaceX acquired xAI in February

**Why it matters:** While the immediate impact is on AI ethics and legal compliance, engineers working on AI models must be aware of the serious legal and ethical consequences of inadequate safety measures in generative AI, especially concerning sensitive content. This highlights the need for robust red-teaming and safety guardrails in model development and deployment.

> SpaceX faces lawsuits over Grok's alleged generation of illegal content, underscoring the critical need for strong safety and ethical guardrails in AI systems.

[🔗 Read more at Ars Technica](https://arstechnica.com/tech-policy/2026/11/states-sue-spacex-to-stop-grok-from-generating-child-sex-images-revenge-porn/)

---

## CrowdStrike to Acquire Zscaler in $43.9 Billion All-Stock Deal to Create Cybersecurity Giant

*Industry · TechCrunch · 2026-11-23*

![Exterior of CrowdStrike offices in Sunnyvale, California.](https://techcrunch.com/wp-content/uploads/2026/11/crowdstrike-2162041873.jpg?w=1024)

Cybersecurity firm CrowdStrike has agreed to acquire Zscaler in an all-stock deal valued at $43.9 billion. The companies announced that this acquisition will create the "largest single addressable market" for cybersecurity, aiming to better position themselves for the AI era.

Zscaler, based in San Jose, California, provides cloud cybersecurity products, including zero-trust technology, to approximately 8,000 enterprise customers. Zero-trust requires authentication for every access to internal systems, protecting against credential theft.

CrowdStrike specializes in securing devices connected to a company's network, such as computers, laptops, and phones. The combined entity aims to offer "superior protection" by uniting CrowdStrike's endpoint protection software with Zscaler's zero-trust platform, helping customers safely adopt AI. The deal is subject to regulatory approval and is expected to close around this time next year.

**Key facts**

- CrowdStrike to acquire Zscaler for $43.9 billion
- All-stock deal
- Zscaler serves 8,000 enterprise companies
- Deal expected to close in about a year
- Combines endpoint protection with zero-trust cloud security

**Why it matters:** This acquisition could simplify security stack choices for engineers managing enterprise infrastructure, offering a more integrated approach to endpoint and zero-trust cloud security. Teams currently using both products may see changes in vendor roadmaps and integration strategies.

> The CrowdStrike-Zscaler merger aims to create a unified cybersecurity offering combining endpoint protection with zero-trust for the AI era.

[🔗 Read more at TechCrunch](https://techcrunch.com/2026/11/23/crowdstrike-to-acquire-zscaler-for-44-billion/)

---

## Kubernetes v1.38 Sneak Peek: Websocket Opt-Out Removed, cgroup v1 Deprecation Continues

*Cloud & Infrastructure · Kubernetes · 2026-11-23*

Kubernetes v1.38 is nearing release with several planned changes. The `KUBECTL_REMOTE_COMMAND_WEBSOCKETS` and `KUBECTL_PORT_FORWARD_WEBSOCKETS` environment variables, which allowed opting out of WebSockets for `kubectl exec`, `attach`, `cp`, and `port-forward`, will be removed. `kubectl` will now always default to WebSockets and fall back to SPDY if needed.

Additionally, the `name` field in `kuberc` credential plugin allowlist entries, deprecated since v1.36, will be removed in the new `kubectl.config.k8s.io/v1` API. Users must update `name` to `command` in their allowlist entries.

Support for cgroup v1 is also being phased out. Since v1.35, kubelet fails to start on cgroup v1 nodes unless `failCgroupV1: false` is set. This option remains in v1.38 but is a short-term fix, as cgroup v1 support is planned for full removal in a future release. Admission webhooks will also no longer receive authentication and authorization review requests for virtual resources like TokenReview.

> ⚠️ **Heads up:** The information listed is based on the current status of the v1.38 release and may change before the actual release date.

**Key facts**

- Kubernetes v1.38 release approaching
- Removal of `KUBECTL_REMOTE_COMMAND_WEBSOCKETS` and `KUBECTL_PORT_FORWARD_WEBSOCKETS`
- `name` field removed from `kuberc` credential plugin allowlist
- Continued deprecation of cgroup v1 support
- `ExcludeAdmissionWebhookVirtualResources` feature gate enabled by default since v1.37

**Why it matters:** Engineers managing Kubernetes environments need to update scripts and CI configurations to remove deprecated `kubectl` environment variables and switch `kuberc` allowlist entries from `name` to `command`. Planning migration to cgroup v2 is also critical to avoid future kubelet startup failures. Webhook configurations for virtual resources must be adjusted.

> Kubernetes v1.38 streamlines `kubectl` WebSocket behavior and continues to deprecate cgroup v1 and older `kuberc` syntax, requiring configuration updates.

[🔗 Read more at Kubernetes](https://kubernetes.io/blog/2026/11/23/kubernetes-v1-38-sneak-peek)

---

## Andrew Ng's Course Clarifies 'Agentic AI': A Loop of LLM Calls and Tool Use

*AI Agents & Tooling · DEV Community · 2026-11-22*

![What I Learnt About Agentic AI, Beyond the Hype - DEV Community](https://media2.dev.to/dynamic/image/width=1200,height=627,fit=cover,gravity=auto,format=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2Fkwqymc8jhzu1aa8ms3ex.png)

A DEV Community post summarizes learnings from Andrew Ng's Agentic AI course on DeepLearning.AI, aiming to clarify the concept beyond common hype. The key takeaway is that a single LLM call is not agentic AI. Instead, an agentic system operates in a loop: your program calls an LLM, then evaluates the result to decide the next step, which could be calling a tool or calling the LLM again.

This multi-step, iterative process, where each step builds on the previous one, is fundamental. Sometimes the developer's code dictates the next step, and other times the LLM decides. Andrew Ng uses the analogy of writing an essay: a human outlines, researches, drafts, and revises—an agentic workflow mirrors this by breaking down a goal into sequential, reflective steps.

The developer's code maintains control of the overall flow, deciding when to pass outputs, call APIs, query data, and when the process is finished. The LLM excels at text-based tasks like reading, writing, and judging, while the developer's code handles programmatic control flow. An example research assistant agent demonstrates this, with stages for drafting, reflection, searching (tool use), and rewriting.

**Key facts**

- Agentic AI defined as a loop of LLM calls and tool use
- Developer code controls the overall flow
- Multi-step, iterative process
- LLM asks for tool use, developer code executes it
- Andrew Ng's Agentic AI course on DeepLearning.AI

**Why it matters:** Engineers designing systems with LLMs should adopt agentic architectures where LLMs perform iterative tasks, leveraging tools and self-reflection, rather than single-shot queries. This improves reliability and capability, requiring a shift to thinking about LLMs as components within a larger, control-flow-driven application.

> Agentic AI is about orchestrating LLM calls within a programmatic loop, allowing iterative refinement and tool use, with developer code managing the overall control flow.

[🔗 Read more at DEV Community](https://dev.to/alexdesi/what-i-learnt-about-agentic-ai-beyond-the-hype-2o54)

---

## Quick hits

- **[LLM-Assisted Reverse Engineering Workflow Emphasizes Written Notes for Agent Memory](https://dev.to/seohyun0903/what-an-llm-assisted-reverse-engineering-workflow-teaches-the-rest-of-us-about-using-ai-at-work-ocg)** (DEV Community) — An LLM-assisted reverse engineering workflow highlights that having AI agents document findings in Markdown helps them maintain context, avoid going in circles, and supports human understanding.
- **[New Cursor Skill 'launch-project' Automates Repository Setup from Docs Before Code](https://dev.to/mafzalkalwardev/how-do-you-bootstrap-a-new-cursor-project-with-docs-before-code-444d)** (DEV Community) — The new Cursor skill 'launch-project' automates bootstrapping a new GitHub repository by first generating project briefs and policies, then building and testing the core path based on a one-line idea.

---

## What to watch

- How effective Shirudo proves in real-world exploit mitigation and its adoption within the Linux security community.
- The specific details of the Kubernetes v1.38 release, especially the final status of cgroup v1 deprecation and any new features.
- The outcomes of the lawsuits against SpaceX regarding Grok's harmful content generation, and its implications for AI model safety regulations.

---

## Sources

- [OpenAI and Cisco Introduce Shirudo, an AI-Assisted Linux Security Tool for Pre-Patch Exploits](https://thehackernews.com/2026/11/openai-and-cisco-unveil-ai-assisted.html) — The Hacker News, 2026-11-24
- [UK Warns of Rise in AI-Driven Cyberattacks Exploiting Decades of Technical Debt](https://techcrunch.com/2026/11/24/uk-warns-ai-driven-cyberattacks-are-exposing-years-of-weak-security/) — TechCrunch, 2026-11-24
- [Jensen Huang Returns as Nvidia CEO; OpenAI Reveals Pretraining Loss Curve to GPT-6 Astra](https://latent.space/p/ainews-jensen-is-back-and-openai-shows-its-pretraining-curve-joined-by-microsoft) — Latent, 2026-11-24
- [Anthropic Launches Claude Ship for AI-Automated Code Reviews, Fixes, and Approvals](https://techcrunch.com/2026/11/23/anthropic-launches-claude-ship-letting-ai-agents-review-fix-and-approve-code-changes/) — TechCrunch, 2026-11-24
- [States Sue SpaceX Over Grok's Continued Generation of Child Sex Images and Revenge Porn](https://arstechnica.com/tech-policy/2026/11/states-sue-spacex-to-stop-grok-from-generating-child-sex-images-revenge-porn/) — Ars Technica, 2026-11-24
- [CrowdStrike to Acquire Zscaler in $43.9 Billion All-Stock Deal to Create Cybersecurity Giant](https://techcrunch.com/2026/11/23/crowdstrike-to-acquire-zscaler-for-44-billion/) — TechCrunch, 2026-11-23
- [Kubernetes v1.38 Sneak Peek: Websocket Opt-Out Removed, cgroup v1 Deprecation Continues](https://kubernetes.io/blog/2026/11/23/kubernetes-v1-38-sneak-peek) — Kubernetes, 2026-11-23
- [Andrew Ng's Course Clarifies 'Agentic AI': A Loop of LLM Calls and Tool Use](https://dev.to/alexdesi/what-i-learnt-about-agentic-ai-beyond-the-hype-2o54) — DEV Community, 2026-11-22
- [LLM-Assisted Reverse Engineering Workflow Emphasizes Written Notes for Agent Memory](https://dev.to/seohyun0903/what-an-llm-assisted-reverse-engineering-workflow-teaches-the-rest-of-us-about-using-ai-at-work-ocg) — DEV Community, 2026-11-23
- [New Cursor Skill 'launch-project' Automates Repository Setup from Docs Before Code](https://dev.to/mafzalkalwardev/how-do-you-bootstrap-a-new-cursor-project-with-docs-before-code-444d) — DEV Community, 2026-11-23
