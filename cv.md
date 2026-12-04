# Theo Windebank

London, UK &nbsp;·&nbsp; [theowindebank.co.uk](https://theowindebank.co.uk) &nbsp;·&nbsp; [github/twindebank](https://github.com/twindebank) &nbsp;·&nbsp; [linkedin/theowindebank](https://linkedin.com/in/theowindebank)

Platform and backend engineer who builds the infrastructure and tooling that make other engineers fast: agent sandboxes, developer environments, durable workflows and data platforms. Go and Python, on Kubernetes, GCP and Terraform.

---

## Experience

### Gradient Labs

#### Senior Backend Engineer
Jul 2024 – Present · London, UK

- Most tenured engineer and one of the most prolific, working across infrastructure, developer tooling, backend and frontend. Over 1,000 PRs merged between October and early December 2026.
- Designed and led the platform for running AI coding agents unattended. Each job gets a disposable sandbox, credentials stay behind a gateway outside it, and an MCP proxy exposes only the tools the job is allowed. Each session reports its spend, timings and cache versions. It took a colleague's auto-resolver off her laptop and into production. Its first production sessions ran scheduled jobs and booted the full platform to test a change and open a PR with screenshots.
- Rebuilt the local development loop on our Go/Temporal/Encore monorepo, where slow builds and crashing laptops had pushed engineers to test in staging. Ran a fork of Encore with matched benchmarks, staged releases and a rollback plan. Team telemetry showed the median test run falling from 84s to about 20s, and idle memory from 5.3 GB to under 0.9 GB.
- Redesigned our Temporal wrappers across about 1,900 workflows and activities. The binary shrank from 475 to 299 MB and a full link fell from 75s to 22s. Rolled it out service by service, with a CI check so the cost cannot creep back.
- After an outage left about 700 events dead-lettered, audited the 27 consumers for replay safety. Then made each one declare a recovery policy (enforced at compile time and in CI) and built operator tooling to inspect and dry-run a replay. Replayed 689 messages without duplicate side effects.
- Owned Terraform, Grafana/Prometheus monitoring and alerting, and CI/CD. Added queue-age metrics, fixed queue-depth measurement across shards, and root-caused noisy pages such as a secret-read alert firing on legitimate cache builds.
- Early Claude Code adopter. Built the worktree, review and terminal tooling the team uses to run many agents in parallel, plus agent-driven browser tests that exercise user journeys before merge (the first run caught a real bug). Presented this work at company all-hands, and onboard colleagues inside and outside engineering.
- Built the GitHub integration behind [Collaborate](https://gradient-labs.ai/blog/introducing-collaborate-improve-your-ai-agent-like-code), which versions every customer's agent in git and ships each change as a reviewed PR. Migrated every production customer, rebuilding 47,625 historical versions as commits, and cut GitHub API calls per push by about 90%.
- Built the core of how the agent uses customer data and systems: the resources, tools and shared skills systems, and MCP connectors and servers with OAuth. Also built async tool execution for [human-in-the-loop](https://gradient-labs.ai/blog/ask-a-human) flows. In a week these handle over a million resource attachments and 160,000 tool calls.
- Built the batch system behind [outbound conversations](https://gradient-labs.ai/product/outbound) (that's me in the video!), real-time streaming of agent reasoning to the timeline, and major parts of the Freshworks and Zendesk integrations (with work on Intercom too). These integrations carried about 300,000 AI-answered conversations in November 2026.
- Kept the public API, its reference docs and five client libraries in sync, with a contract check that flags any that fall behind.

### Monzo Bank

#### Senior Backend Engineer
May 2024 – Jul 2024 · London, UK

#### Backend Engineer
Jun 2022 – May 2024 · London, UK

- Founding backend engineer on the squad that rebuilt Monzo's Home screen - one of the most central surfaces in the app, serving both customers and internal teams building on top of it.
- Built the ['Overview' framework](https://monzo.com/blog/how-we-built-the-new-home-screen) with backend and mobile engineers: a server-driven, extensible platform that let other squads across Monzo build, contribute to, and customise Home - internal tooling that effectively turned the squad into a platform team.
- Became deeply fluent in Go, taking on complex backend work across a high-traffic, cross-team surface.

#### Senior Data Engineer, Analytics
Aug 2020 – Jun 2022 · London, UK

- Key contributor to [Monzo's data stack](https://monzo.com/blog/2021/10/14/an-introduction-to-monzos-data-stack) - a centralised BigQuery/dbt/Airflow platform serving ~150 data contributors across the company.
- Designed and built an [extension framework for dbt](https://monzo.com/blog/2022/12/15/building-an-extension-framework-for-dbt) that replaced a hard-to-maintain internal fork, enabling faster upgrades and modular customisation across ~6,900 models.
- Led data governance work including access control patterns and tooling for managing sensitive data at scale.

#### Data Engineer, Analytics
Apr 2019 – Aug 2020 · London, UK

- Rolled out dbt across the company; designed supporting infrastructure and onboarding docs used by over 100 engineers.
- Designed and led development of a distributed access control system written in Go for sensitive user data.

### BBC

#### Interim Lead Data Engineer
Dec 2018 – Mar 2019 · London, UK

- Assumed lead engineer role during a 4-month rotation while the team restructured from one team of 15 into two smaller squads, introduced OKRs, and pivoted to new objectives.
- Led recruitment of a principal engineer: wrote interview questions, evaluated candidates, and assessed team fit.

#### Data Engineer
Nov 2017 – Mar 2019 · London, UK

- Part of BBC Datalab from its early formation - helped build BBC+, the first BBC app to serve fully automated ML recommendations, built from scratch on a Kubernetes/GCP microservice architecture.
- Worked on the follow-on internal ML platform for data scientists: deployed JupyterHub on Kubernetes with audited access to user and content data, and built tooling to version data and graph pipeline dependencies so experiments were reproducible.
- [Spoke at PyData London 2018](https://pydata.org/london2018/speaker/profile/140/).

### Cue Sense Ltd.

#### Software Engineer
Jun 2017 – Nov 2017 · London, UK

- Built software to help visually impaired people interpret non-verbal cues using computer vision and machine learning.

### Oxford Machine Learning Research Group

#### Software Developer Intern
Jul 2016 – Sep 2016 · Oxford, UK

- Developed ML techniques to detect mosquito presence, species, and gender from audio recordings; built upon in [my fourth year project](https://github.com/twindebank/4YP-Report), graded 83.
- Built a fully-featured Python package as a test-bed for detection algorithms, aimed at open source release.
- Ranked in the top 5% of students who have worked with the Oxford-Man Institute.

---

## Education

### University of Oxford - MEng Engineering Science
Sep 2013 – Jun 2017 · St. Catherine's College · 2.i (68)

- Awarded the Gibbs Prize for best third year team project.
- Co-authored *[Mosquito Detection with Neural Networks: The Buzz of Deep Learning](https://arxiv.org/pdf/1705.05180)*.
- Key modules: Machine Vision & Robotics, Machine Learning, Medical Imaging & Informatics, Software Engineering.

---

## Interests

**Running**

> Hackney Half *Sep '21* · Royal Parks Half *Oct '24* · Kingston Half *Oct '24* · TTP Cambridge Half *Mar '25* · Brighton Marathon *Apr '25* · Oxford Half *Oct '25* · TCS Amsterdam Marathon *Oct '25* · EDP Lisbon Half *Mar '26* · Camino Lea Valley 50km Ultra *Mar '26*

**[Tour Aotearoa](https://www.touraotearoa.nz/p/home.html)**

> Cycled the length of New Zealand - a 3,000km bikepacking route from Cape Reinga to Bluff - self-supported and camping throughout, completed in 5 weeks, Jan–Feb 2024.

**Smart home**

> Local Home Assistant deployment; interested in home automation and keeping things off the cloud.

---

## Skills

Go · Python · Kubernetes · GCP · Terraform · Docker · Grafana · Prometheus · CI/CD · Temporal · Distributed Systems · AI agents (Claude Code, Codex, MCP) · Developer tooling · Kafka · SQL · BigQuery · dbt · Airflow · ElasticSearch · Encore · TypeScript / React · Machine Learning · Public Speaking
