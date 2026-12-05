# Theo Windebank

London, UK &nbsp;·&nbsp; [theowindebank.co.uk](https://theowindebank.co.uk) &nbsp;·&nbsp; [github/twindebank](https://github.com/twindebank) &nbsp;·&nbsp; [linkedin/theowindebank](https://linkedin.com/in/theowindebank)

This is the long version of my CV, with more detail on each project than [theowindebank.co.uk](https://theowindebank.co.uk) shows. The short version is at [cv.md](https://theowindebank.co.uk/cv.md).

---

## Experience

### Gradient Labs

#### Senior Backend Engineer
Jul 2024 – Present · London, UK

Gradient Labs builds AI agents that handle customer support and operations for regulated companies such as banks and fintechs. I'm its longest-serving engineer and have worked across backend, infrastructure, frontend and tooling.

- Led a programme to close the **shipping loop** - so any signal that needs a product change, from a customer complaint to a Sentry error to a slow user journey, can be fixed, tested and shipped end to end, with the aim of needing no human in the loop. Three connected projects (Oct-Dec 2026):
  - **Fast development environments** - made the whole platform quick to run for development, so developers and remote agents alike can change and test it in seconds.
    - Maintained a fork of [Encore](https://encore.dev), our Go backend framework, with matched benchmarks, staged releases and a rollback plan, and sent the general fixes upstream ([18 PRs merged](https://github.com/encoredev/encore/pulls?q=is%3Apr+is%3Amerged+author%3Atwindebank)).
    - Re-architected our Temporal workflow and activity wrappers across about 1,900 definitions: the application binary shrank from 475 MB to 299 MB and a full link from 75s to 22s, with a CI check so the cost cannot creep back.
    - Across the team, median `encore test` runs fell from 84s to about 20s and idle memory from about 5 GB to under 1 GB. On a benchmark machine, a clean start of the whole platform fell from 237s to under 31s.
  - **Agent-driven QA** - user journeys written as versioned files next to the product code, which agents click through in the web app before merge.
    - Test companies are seeded with tools, procedures and branches, and expire on their own.
    - Each step is marked pass or fail, with screenshots and timings, and the coding agent fixes what fails. The first run caught a real bug.
  - **Remote agents platform** - sandboxed cloud environments where agents run unattended on a schedule.
    - Each job gets a disposable sandbox. Credentials stay behind a gateway outside it, and an MCP proxy exposes only the tools the job is allowed.
    - Session spend, timings and cache versions are recorded, and owners can watch and steer sessions.
    - Its first workload was an auto-resolver that fixes the errors Sentry reports, moved off an engineer's laptop into production. Sessions can also boot the full platform, test a change and open a PR with screenshots.
- Built and led delivery of the platform-wide **GitHub integration** behind [Collaborate](https://gradient-labs.ai/blog/introducing-collaborate-improve-your-ai-agent-like-code) - the feature that lets teams improve their AI agent like code, with the agent's procedures, tools and tests versioned in a git repository and every behaviour change shipped as a reviewed pull request.
  - Migrated every production customer onto it, rebuilding 47,625 historical procedure versions as git commits and keeping people's drafts on their own branches.
  - Cut GitHub API calls per branch push by about 90% with a blob cache and batched reads.
- Built the **shared skills system** that most of the company now operates on - a common foundation for defining and reusing agent capabilities across teams.
- Built **MCP infrastructure** end-to-end: connectors allowing companies to expose their own tools to the agent via MCP, and servers exposing Gradient's APIs to customers - including OAuth flows, connection state management and frontend management UI.
- Built the core of how the agent accesses and acts on customer data:
  - The **resources system** - how customers deterministically provide data to the agent.
  - The **tools system** - how the agent fetches data and interacts with customer systems on demand.
  - Foundations for [human-in-the-loop](https://gradient-labs.ai/blog/ask-a-human) flows, including general asynchronous tool execution.
- Significant contributor to [outbound conversations](https://gradient-labs.ai/product/outbound) (that's me in the video!); designed and built the **batch system** enabling the agent to initiate and manage large volumes of customer conversations at scale.
- Built **real-time streaming** infrastructure for the conversation timeline, giving full visibility into agent reasoning, tool calls and knowledge retrieval as they happen.
- Major contributor to third-party support platform integrations: built much of Freshdesk, Freshchat and Zendesk, and contributed to Intercom.
- Kept the public API, its generated reference docs and five client libraries (Go, Python, Java, .NET, Node.js) in sync, with a contract check that flags any that fall behind.
- Extensive **Temporal** experience - used throughout the platform for durable execution: async tool calls, resource refresh pipelines, outbound batch orchestration, conversation lifecycle management and more.
- Owned **infrastructure** across the board: Terraform, Grafana/Prometheus monitoring, alerting and CI/CD - while regularly shipping product changes as a fully cross-stack engineer.
- Early Claude Code adopter; built the worktree, review and terminal tooling the team uses to run AI-assisted development in parallel.

### Monzo Bank

#### Senior Backend Engineer
May 2024 – Jul 2024 · London, UK

#### Backend Engineer
Jun 2022 – May 2024 · London, UK

- Founding backend engineer on the squad that rebuilt **Monzo's Home screen** - one of the most central surfaces in the app, serving both customers and internal teams building on top of it.
- Built the ['Overview' framework](https://monzo.com/blog/how-we-built-the-new-home-screen) with backend and mobile engineers: a server-driven, extensible platform that let other squads across Monzo build, contribute to, and customise Home - internal tooling that effectively turned the squad into a platform team.
- Became deeply fluent in Go, taking on complex backend work across a high-traffic, cross-team surface.

#### Senior Data Engineer, Analytics
Aug 2020 – Jun 2022 · London, UK

- Key contributor to [Monzo's data stack](https://monzo.com/blog/2021/10/14/an-introduction-to-monzos-data-stack) - a centralised BigQuery/dbt/Airflow platform serving ~150 data contributors across the company.
- Designed and built an [extension framework for dbt](https://monzo.com/blog/2022/12/15/building-an-extension-framework-for-dbt) that replaced a hard-to-maintain internal fork, enabling faster upgrades and modular customisation across ~6,900 models.
- Led **data governance** work including access control patterns and tooling for managing sensitive data at scale.

#### Data Engineer, Analytics
Apr 2019 – Aug 2020 · London, UK

- Rolled out **dbt** across the company; designed supporting infrastructure and onboarding docs used by over 100 engineers.
- Designed and led development of a **distributed access control system** written in Go for sensitive user data.

### BBC

#### Interim Lead Data Engineer
Dec 2018 – Mar 2019 · London, UK

- Assumed **lead engineer** role during a 4-month rotation while the team restructured from one team of 15 into two smaller squads, introduced OKRs, and pivoted to new objectives.
- Led recruitment of a principal engineer: wrote interview questions, evaluated candidates, and assessed team fit.

#### Data Engineer
Nov 2017 – Mar 2019 · London, UK

- Part of BBC Datalab from its early formation - helped build **BBC+**, the first BBC app to serve fully automated ML recommendations, built from scratch on a Kubernetes/GCP microservice architecture.
- Worked on a subsequent **internal ML platform**, including deploying JupyterHub with audited access to user and content data, and building tooling to version data and graph pipeline dependencies for full reproducibility.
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

> Hackney Half *Sep '21* · Royal Parks Half *Oct '24* · Kingston Half *Oct '24* · TTP Cambridge Half *Mar '25* · Brighton Marathon *Apr '25* · Oxford Half *Oct '25* · TCS Amsterdam Marathon *Oct '25* · RunThrough London Half *Mar '26* · EDP Lisbon Half *Mar '26* · Camino Lea Valley 50km Ultra *Mar '26* · Hackney Half *May '26* · Cardiff Half *Oct '26* · Maverick Jurassic Coast 54km Ultra *Oct '26* · Malta Half *Nov '26*

**[Tour Aotearoa](https://www.touraotearoa.nz/p/home.html)**

> Cycled the length of New Zealand - a 3,000km bikepacking route from Cape Reinga to Bluff - self-supported and camping throughout, completed in 5 weeks, Jan–Feb 2024.

**Smart home**

> Local Home Assistant deployment; interested in home automation and keeping things off the cloud.

---

## Skills

Go · Python · MCP · Claude Code · Temporal · Distributed Systems · Kubernetes · Terraform · GCP · Docker · Grafana · Prometheus · Kafka · SQL · dbt · Airflow · BigQuery · ElasticSearch · TypeScript / React / Next.js *(Claude Code assisted)* · Machine Learning · Encore · Public Speaking
