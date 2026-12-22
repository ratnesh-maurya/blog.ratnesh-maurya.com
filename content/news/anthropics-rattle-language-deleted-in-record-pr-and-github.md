---
title: 'Anthropic''s Rattle language deleted in record PR, and GitHub'
description: >-
  Daily engineering digest covering Anthropic's deleted Rattle language pull
  request, GitHub milestone deadline metrics, and open-source security trends.
date: '2026-12-22'
tags:
  - PostgreSQL
  - React
  - Kubernetes
  - Rust
  - Anthropic
  - Rattle
  - GitHub
  - Alpine Linux
source: tavily
stories: 3
sources:
  - DEV Community
  - The Register
---

Today's engineering signal centers on code trust, from Anthropic's controversial verified programming language experiment to how major open-source projects manage milestones and security. While automated proofs and strict contracts point to future code review workflows, real-world execution reveals critical gaps in unreviewed toolchains and unkept delivery dates.

## TL;DR

- **Anthropic's experimental Rattle programming language deleted via record-breaking GitHub pull request** — Anthropic's new Rattle programming language was met with a record-setting deletion pull request after security holes and unreviewed AI-generated code were found.
- **Study shows major open source projects avoid GitHub milestone due dates while dated projects meet 20 percent median** — Projects like React, Kubernetes, and Rust avoid GitHub milestone due dates, while a study of 71 dated projects found a median 20% completion rate.
- **PostgreSQL core team member highlights open source advantage for vulnerability detection** — A PostgreSQL core team member emphasized that open source remains a major advantage for vulnerability detection.

---

## Anthropic's experimental Rattle programming language deleted via record-breaking GitHub pull request

*Top story · AI Models · DEV Community · 2026-12-21*

![12,000 Reactions to Deleting It: What Went Wrong With Anthropic's New Language - DEV Community](https://media2.dev.to/dynamic/image/width=1200,height=627,fit=cover,gravity=auto,format=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2F0o0bk1iaxyowwo9umkln.png)

Anthropic released Rattle, an experimental programming language featuring built-in function promises and a new proof assistant called AnTT designed to check paths from compiler intermediate code to x86 binaries. While the repository demonstrated strong preliminary benchmarks, including a verified zlib and a Linux-booting x86 model, it faced immediate controversy.

Just days after release, researchers found bugs in the verified parser where correct proofs were checked against unintended grammars. Furthermore, the threat model revealed that AI agents wrote the AnTT kernel with no human reviewing it line by line, and the source-to-intermediate translation step was left unproved. Anthropic shipped the project unmaintained, with known holes and no security audits, prompting pull request #27 titled 'No Thanks' to gather over 12,000 reactions and delete all 59,151 files.

> ⚠️ **Heads up:** Reports are based on public repository documentation and community findings following the sudden release and deletion.

**Key facts**

- Pull request #27 deleted 59,151 files and 13,271,239 lines with zero additions.
- PR achieved over 12,000 reactions on GitHub.
- AnTT kernel was written by AI agents this month with no line-by-line human review.
- Three bugs found in the verified parser two days after release.

**Why it matters:** Engineers exploring automated formal verification must verify the entire toolchain, as bugs in unreviewed kernels or front-end parsers invalidate downstream machine-checked guarantees.

> Verified code is only as secure as its unverified front door and the human oversight reviewing its toolchain.

[🔗 Read more at DEV Community](https://dev.to/varshithvhegde/12000-reactions-to-deleting-it-what-went-wrong-with-anthropics-new-language-54h)

---

## Study shows major open source projects avoid GitHub milestone due dates while dated projects meet 20 percent median

*Developer Tools · DEV Community · 2026-12-21*

![React, Kubernetes and Rust put no due dates on their GitHub milestones. The 71 projects that do met a median 20%. - DEV Community](https://media2.dev.to/dynamic/image/width=1200,height=627,fit=cover,gravity=auto,format=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2Fu9f07s7ssd6ffqgmoeg9.png)

An analysis of public GitHub API data from milestones dated since January 1, 2023, examined how open-source projects track schedules. Well-known projects including React, Kubernetes, TypeScript, Go, Rust, Node.js, and PyTorch do not use scorable due dates on their GitHub milestones, treating them instead as version buckets.

Among the 71 projects that did set scorable due dates, the median project closed 20% of its milestones by the due day. Across 17,790 total milestones studied, 16.4% were met on time. For 25 of the 71 projects, the median late milestone was closed within a day or less of the deadline, indicating that late status often reflects administrative cleanup rather than major delays.

**Key facts**

- Data read from GitHub public API on December 14, 2026.
- 71 projects had enough dated milestones to rank.
- 24 famous projects had no scorable due dates.
- Median project closed 20% of milestones by due day.
- Across 17,790 milestones, 16.4% were met.

**Why it matters:** Engineering teams should recognize that missing GitHub milestone deadlines is standard industry behavior and that milestones work better as scope buckets than rigid calendar promises.

> Milestones are effective version buckets, but calendar due dates on them are rarely met.

[🔗 Read more at DEV Community](https://dev.to/zavqera/react-kubernetes-and-rust-put-no-due-dates-on-their-github-milestones-the-71-projects-that-do-met-5d)

---

## PostgreSQL core team member highlights open source advantage for vulnerability detection

*Security · The Register · 2026-12-22*

![Open source is a big advantage for vuln detection, PostgreSQL core team member says](https://image.theregister.com/240906.jpg?imageId=240906&x=0&y=0&cropw=100&croph=100&panox=0&panoy=0&panow=100&panoh=100&width=1200&height=683)

In a special feature discussing database solutions and software transparency, a PostgreSQL core team member discussed the security benefits inherent in open source software. The commentary contrasted open collaboration with closed security-through-obscurity approaches.

The discussion sits alongside broader industry reports concerning AI hardware security incidents, memory corruption exploitation models, and supply chain updates across Linux distributions.

**Key facts**

- Mentioned in a special feature published on December 22, 2026.

**Why it matters:** Engineers evaluating database and infrastructure components should factor in how open source visibility aids internal threat modeling and independent auditing.

> Open-source codebases provide clearer visibility for vulnerability detection than closed alternatives.

[🔗 Read more at The Register](https://www.theregister.com/ai-and-ml/2026/12/22/open-source-is-a-big-advantage-for-vuln-detection-postgresql-core-team-member-says/5317930)

---

## What to watch

- How open-source communities handle AI-assisted code contributions and chatbot credits in commit policies following Alpine Linux guidelines.
- Whether Anthropic or external fork maintainers address the unproved front door and parser bugs identified in the Rattle language experiment.
- Updates to project scheduling practices as teams evaluate whether to abandon or retain calendar due dates on GitHub milestones.

---

## Sources

- [Anthropic's experimental Rattle programming language deleted via record-breaking GitHub pull request](https://dev.to/varshithvhegde/12000-reactions-to-deleting-it-what-went-wrong-with-anthropics-new-language-54h) — DEV Community, 2026-12-21
- [Study shows major open source projects avoid GitHub milestone due dates while dated projects meet 20 percent median](https://dev.to/zavqera/react-kubernetes-and-rust-put-no-due-dates-on-their-github-milestones-the-71-projects-that-do-met-5d) — DEV Community, 2026-12-21
- [PostgreSQL core team member highlights open source advantage for vulnerability detection](https://www.theregister.com/ai-and-ml/2026/12/22/open-source-is-a-big-advantage-for-vuln-detection-postgresql-core-team-member-says/5317930) — The Register, 2026-12-22
