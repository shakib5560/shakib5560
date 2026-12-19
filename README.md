# Shamiul Shakib

**Full-Stack Software Engineer** · Nearly 3 Years of Production Experience  
`TypeScript` · `Python` · `Django` · `React.js` · `NestJS` · `FastAPI` · `PostgreSQL` · `Redis`

<sub>Dhaka, Bangladesh (UTC+6) &nbsp;·&nbsp; <a href="https://shamiulshakib.me/"><b>Portfolio</b></a> &nbsp;·&nbsp; <a href="https://pypi.org/project/nestapi-framework/"><b>PyPI</b></a> &nbsp;·&nbsp; <a href="https://www.linkedin.com/in/sheikh-shamiul-834878206/"><b>LinkedIn</b></a> &nbsp;·&nbsp; <a href="https://drive.google.com/file/d/16rhrTsx7aD3B_GllBm7evYdN1gjmeQP2/view"><b>Resume</b></a> &nbsp;·&nbsp; <a href="mailto:dev.shakib@outlook.com"><b>dev.shakib@outlook.com</b></a></sub>

<br/>

<table>
  <tr>
    <td align="center" width="25%">
      <b>200K+</b><br/>
      <sub>Daily API Requests<br/>8+ Production Services</sub>
    </td>
    <td align="center" width="25%">
      <b>−79% p95</b><br/>
      <sub>API Latency Cut<br/>850ms → 180ms</sub>
    </td>
    <td align="center" width="25%">
      <b>138 / 138</b><br/>
      <sub>Passing Strict Tests<br/>NestAPI v3.0.1 (PyPI)</sub>
    </td>
    <td align="center" width="25%">
      <b>10,000+</b><br/>
      <sub>Monthly Active Users<br/>Full-Stack Production</sub>
    </td>
  </tr>
</table>

> **Engineering philosophy:** Correctness and clear boundaries come before features. Money-handling paths get auditability first, distributed workflows get failure-tolerant state before real-time polish, and specs get a single source of truth before code gets written.

---

<sub><code>01</code> &nbsp; OPEN SOURCE & FRAMEWORK AUTHORSHIP</sub>
### [NestAPI](https://github.com/shakib5560/NestAPI) &nbsp;<sub>`nestapi-framework` · v3.0.1 on [PyPI](https://pypi.org/project/nestapi-framework/)</sub>

An open-source, production-grade Python backend framework combining the speed of **FastAPI** with the modular architecture of **NestJS** and **Django**. Built to eliminate ad-hoc structuring in large Python codebases without sacrificing runtime performance.

```mermaid
flowchart LR
    REQ(["ASGI Request"]) --> RT["O(1) Radix-Trie Router"]
    RT --> DI["AOT-Compiled IoC / DI"]
    DI --> AOP["Guards & AOP Interceptors"]
    AOP --> DTO["Strict Pydantic v2 DTOs"]
    DTO --> TX["@Transactional() Prisma"]
    TX --> RES(["Typed Response"])
```

| Architectural Pillar | Implementation Details |
| :--- | :--- |
| **Dependency Injection** | Ahead-of-Time (AOT) compiled IoC container supporting Singleton, Request, and Transient scopes |
| **Request Pipeline** | Pure-ASGI `O(1)` Radix-Trie routing with AOP hooks (Guards, Interceptors) and `asyncio.TaskGroup` concurrency |
| **Data & Transactions** | Prisma ORM integration with `contextvars`-scoped `@Transactional()` boundaries and JWT/Scrypt auth |
| **Verification** | **138 passing `pytest` tests**, `mypy --strict` static verification, `ruff` linting, and a Typer CLI |

[`GitHub`](https://github.com/shakib5560/NestAPI) &nbsp;·&nbsp; [`PyPI Package`](https://pypi.org/project/nestapi-framework/)

---

<sub><code>02</code> &nbsp; FEATURED PRODUCTION SYSTEMS</sub>
### Problem → Decision → Outcome

| System | Problem & Architectural Decision | Measured Outcome | Links |
| :--- | :--- | :--- | :--- |
| **AutoTaskX**<br/><sub>`Next.js` `FastAPI` `TimescaleDB` `Redis` `AWS`</sub> | Industrial IoT platform unifying dye-color formulation, defect grading, and machine telemetry. Built a Kubelka-Munk/NNLS engine with Redis Pub/Sub. | **<25ms** real-time broadcast; **−60%** lab dye trials | [`Case Study`](https://shamiulshakib.me/projects/autotaskx) |
| **GitRabbit.co**<br/><sub>`NestJS` `FastAPI` `PostgreSQL` `Redis` `Docker`</sub> | Line-level AI diff reviewers miss architectural drift. Built an AI code-review & spec-verification SaaS using async FastAPI LLM pipelines and isolated databases. | **2,000+ beta users** validated v1 MVP; drives v2 architecture | [`Live`](https://www.gitrabbit.co/) · [`Source`](https://github.com/shakib5560/gitrabbit2.0) · [`Case Study`](https://shamiulshakib.me/projects/gitrabbit) |
| **ToyGalaxy**<br/><sub>`Django` `JavaScript` `Tailwind CSS`</sub> | Production e-commerce platform experiencing latency spikes under peak load. Eliminated N+1 ORM queries and added composite schema indexes. | Stable response times across **2,500+ DAUs** | [`Live`](https://www.toygalaxy.com.au/) · [`Source`](https://github.com/shakib5560/ToyGalaxy) · [`Case Study`](https://shamiulshakib.me/projects/toygalaxy) |
| **Rinors**<br/><sub>`Next.js` `T3 Stack` `TypeScript` `Prisma`</sub> | Multi-vendor marketplace prone to frontend/backend contract regressions. Standardized on end-to-end type-safe tRPC APIs and modular schemas. | **10,000+ MAUs** with low integration regression rate | [`Live`](https://www.rinors.com/) · [`Case Study`](https://shamiulshakib.me/projects/rinors) |
| **Idea2System**<br/><sub>`NestJS` `Docker` `PostgreSQL` `Redis` `Prisma`</sub> | LLM-generated architecture specs drift across layers. Built multi-stage NestJS chains with automated schema cross-validation. | Consistent ERDs, API contracts & Dockerized REST specs | [`Source`](https://github.com/shakib5560/Idea2System) · [`API`](https://github.com/shakib5560/Idea2System-API-V2.0) · [`Case Study`](https://shamiulshakib.me/projects/idea2system) |
| **AINOS**<br/><sub>`NestJS` `React` `PostgreSQL` `Prisma`</sub> | Payment-bearing AI platform needing future horizontal scale. Built audit-first transaction paths with a decoupled data-access layer. | Zero business-logic coupling on storage scaling | [`Live`](https://ainos-premium.netlify.app/) · [`API`](https://github.com/shakib5560/AINOS_API) · [`Case Study`](https://shamiulshakib.me/projects/ainos) |

<br/>

<sub><b>GitRabbit.co v2 — Isolated-Database Service Architecture</b></sub>

```mermaid
flowchart LR
    PR["GitHub PR / Repo Context"] --> GW["Nginx / API Gateway"]
    GW --> CORE["NestJS Core Service"]
    CORE --> DB1[("Core PostgreSQL")]
    CORE --> Q[("Redis Queue / Cache")]
    Q --> AI["Async FastAPI AI Pipeline"]
    AI --> LLM["OpenAI / Anthropic"]
    AI --> DB2[("Isolated Analysis DB")]
    AI --> OUT["Spec Alignment & Risk Report"]
```

<details>
<summary><sub><b>Additional Open-Source & Experiments</b> &nbsp;(6 repositories)</sub></summary>
<br/>

| Repository | Stack | Focus |
| :--- | :--- | :--- |
| [`GyaanBD`](https://github.com/shakib5560/gyaanbd.com) · [`API`](https://github.com/shakib5560/gyaanbd_API-) | `Next.js` `NestJS` `i18n` `JWT` | Multi-language knowledge platform with localization and auth built as core primitives |
| [`tubeX`](https://github.com/shakib5560/tubeX) | `Node.js` `MongoDB` | Scalable REST API backend for video sharing |
| [`ServicoBD`](https://github.com/shakib5560/servicoBD_frontend) | `Full-Stack` `AI` | AI-powered local service discovery platform |
| [`List-Live`](https://github.com/shakib5560/List-Live) | `React` `Node.js` | Real-estate listing and search application |
| [`FoodSvaly`](https://github.com/shakib5560/FoodSvaly) | `React` | Food delivery UI and ordering workflow |
| [`career_z`](https://github.com/shakib5560/career_z) | `C++` `LLM` | CLI career-recommendation engine with LLM integration |

</details>

---

<sub><code>03</code> &nbsp; EXPERIENCE</sub>
### Engineering Timeline

| Period | Role & Organization | Scope & Impact |
| :--- | :--- | :--- |
| **Jun 2026 – Present** | **Software Engineer L2**<br/><sub>RajTech BD · Dhaka</sub> | Translate client requirements into scoped technical roadmaps, delegate engineering tasks, and orchestrate full-stack delivery workflows. |
| **Jan – Jun 2026** | **Software Engineer L1**<br/><sub>RajTech BD · Dhaka</sub> | Architected **20+ backend modules** and FastAPI/NestJS microservices (TypeScript, PostgreSQL, Prisma, JWT/RBAC) serving **200K+ daily requests across 8+ services**. Cut **p95 latency by 79%** (850ms → 180ms) via N+1 elimination, composite indexing, and Redis caching. |
| **Feb – Dec 2025** | **Full-Stack Developer (Contract)**<br/><sub>DevNest · Remote</sub> | Shipped full-stack features, REST APIs, and checkout flows (Django, NestJS, React) for ToyGalaxy and Off-White (**2,500+ DAUs**); tuned ORM queries and validation for peak load. |
| **Apr – Sep 2024** | **Full-Stack / Web Dev Intern**<br/><sub>Techonfy IT · Dhaka</sub> | Built TypeScript, Django, and DRF client features, relational schemas, API integrations, and authentication flows in an Agile environment. |

---

<sub><code>04</code> &nbsp; TECHNICAL CAPABILITIES</sub>
### Stack & Architecture

| Layer | Production Tools & Patterns |
| :--- | :--- |
| **Languages** | `TypeScript` `Python` `JavaScript` `C` `C++` `Dart` |
| **Frontend** | `Next.js` `React` `Redux` `Tailwind CSS` `tRPC` `i18n` |
| **Backend & APIs** | `NestJS` `FastAPI` `Django / DRF` `Node.js` `Express` `Fastify` `GraphQL` `JWT & RBAC` |
| **Data & Messaging** | `PostgreSQL` `Prisma` `Redis (Cache & Pub/Sub)` `TimescaleDB` `MongoDB` `MySQL` `Vector DBs` |
| **AI Engineering** | `Multi-Agent Workflows` `Context Engineering` `RAG` `OpenAI & Anthropic APIs` |
| **Infrastructure** | `AWS` `Docker` `Nginx` `Cloudflare` `GitHub Actions` `Linux` |

---

<sub><code>05</code> &nbsp; EDUCATION & RECOGNITION</sub>
### Background

<table>
  <tr>
    <td width="54%" valign="top">
      <b>B.Sc. in Computer Science & Engineering</b><br/>
      <sub>Bangladesh University of Business & Technology (BUBT) · 2023 – 2026 · CGPA 3.43/4.00</sub><br/>
      <sub><i>DSA · System Design · DBMS · OS · Networking · OOP</i></sub>
      <br/><br/>
      <b>Diploma in Engineering — Graphic Design & S.T.</b><br/>
      <sub>Government Graphic Arts Institute · 2020 – 2023 · CGPA 3.60/4.00</sub><br/>
      <sub><i>Product Design · UI/UX · Web Engineering</i></sub>
    </td>
    <td width="46%" valign="top">
      <b>1st Place — Regional Business Innovation Challenge (2023)</b><br/>
      <sub>Algorithmic approach to controlling chemical reactions</sub>
      <br/><br/>
      <b>Three Minute Thesis (3MT) Presenter</b><br/>
      <sub>Presented <i>FacePass</i>, a facial-authentication model for secure web login</sub>
      <br/><br/>
      <b>HackerRank</b><br/>
      <sub>Gold Badge (Problem Solving) · <a href="https://www.hackerrank.com/certificates/iframe/e073e1e4f0ee">Python Certified</a></sub>
    </td>
  </tr>
</table>

---

<sub>Open to full-stack, backend, and AI-engineering roles — <a href="mailto:dev.shakib@outlook.com"><b>dev.shakib@outlook.com</b></a></sub>
