# Shamiul Shakib

**Full-Stack Software Engineer** · Nearly 3 Years of Production Experience  
`TypeScript` · `Python` · `Next.js` · `NestJS` · `FastAPI` · `PostgreSQL` · `Redis`

<sub>Dhaka, Bangladesh (UTC+6) &nbsp;·&nbsp; <a href="https://shamiulshakib.me/"><b>Portfolio</b></a> &nbsp;·&nbsp; <a href="https://pypi.org/project/nestapi-framework/"><b>PyPI</b></a> &nbsp;·&nbsp; <a href="https://www.linkedin.com/in/sheikh-shamiul-834878206/"><b>LinkedIn</b></a> &nbsp;·&nbsp; <a href="https://drive.google.com/file/d/1XyG6o6adoV7iJwtvkcGyG-0zfJs8aOf0/view"><b>Resume</b></a> &nbsp;·&nbsp; <a href="mailto:dev.shakib@outlook.com"><b>dev.shakib@outlook.com</b></a></sub>

<br/>

<table>
  <tr>
    <td align="center" width="25%">
      <h3><code>200K+</code></h3>
      <sub>Daily API Requests<br/>8+ Production Services</sub>
    </td>
    <td align="center" width="25%">
      <h3><code>−79%</code></h3>
      <sub>p95 Latency Reduction<br/>850ms → 180ms</sub>
    </td>
    <td align="center" width="25%">
      <h3><code>138/138</code></h3>
      <sub>Passing Strict Tests<br/>NestAPI v3.0.1 (PyPI)</sub>
    </td>
    <td align="center" width="25%">
      <h3><code>10K+</code></h3>
      <sub>Monthly Active Users<br/>Full-Stack Production</sub>
    </td>
  </tr>
</table>

> **Engineering philosophy:** Correctness and clear boundaries come before features. Whether designing a full-stack product, an open-source framework, or an AI pipeline, I optimize for predictable state, strict typing, and systems that stay maintainable under scale.

---

<sub><code>01</code> &nbsp; OPEN SOURCE & FRAMEWORK AUTHORSHIP</sub>
### [NestAPI](https://github.com/shakib5560/NestAPI) &nbsp;<sub>`nestapi-framework` · v3.0.1 on [PyPI](https://pypi.org/project/nestapi-framework/)</sub>

An open-source, production-grade Python backend framework combining the ergonomics of **FastAPI** with the modular architecture of **NestJS** and **Django**. Built to solve ad-hoc structuring in large Python codebases without sacrificing runtime speed.

```mermaid
flowchart LR
    REQ([ASGI Request]) --> RT[O&#40;1&#41; Radix-Trie Router]
    RT --> DI[AOT-Compiled IoC / DI]
    DI --> AOP[Guards & AOP Interceptors]
    AOP --> DTO[Strict Pydantic v2 DTOs]
    DTO --> TX["@Transactional() Prisma"]
    TX --> RES([Typed Response])
```

| Architectural Pillar | Implementation Details |
| :--- | :--- |
| **Dependency Injection** | Ahead-of-Time (AOT) compiled IoC container supporting Singleton, Request, and Transient scopes |
| **Request Pipeline** | Pure-ASGI $O(1)$ Radix-Trie routing with AOP hooks (Guards, Interceptors) and `asyncio.TaskGroup` concurrency |
| **Data & Transactions** | Prisma ORM integration with `contextvars`-scoped `@Transactional()` boundaries and JWT/Scrypt auth |
| **Verification** | **138 passing `pytest` tests**, `mypy --strict` static verification, `ruff` linting, and a Typer CLI |

[`GitHub`](https://github.com/shakib5560/NestAPI) &nbsp;·&nbsp; [`PyPI Package`](https://pypi.org/project/nestapi-framework/)

---

<sub><code>02</code> &nbsp; SELECTED PRODUCTION SYSTEMS</sub>
### Full-Stack & AI Engineering

| System | Role & Stack | Architecture & Measured Outcome | Links |
| :--- | :--- | :--- | :--- |
| **GitRabbit.co** | Technical Founder<br/><sub>`NestJS` `FastAPI` `PostgreSQL` `Redis` `Docker`</sub> | AI code-review & spec-verification SaaS. Async FastAPI LLM pipelines with isolated databases verify AI-generated code against project specs. **v1 validated by 2,000+ users.** | [`Live`](https://www.gitrabbit.co/) · [`Source`](https://github.com/shakib5560/gitrabbit2.0) · [`Case Study`](https://shamiulshakib.me/projects/gitrabbit) |
| **AutoTaskX** | Full-Stack Engineer<br/><sub>`Next.js` `FastAPI` `TimescaleDB` `Redis` `AWS`</sub> | Industrial IoT platform for dye formulation and machine telemetry. Kubelka-Munk/NNLS engine + Redis Pub/Sub achieved **<25ms broadcasts** and **−60% lab trials**. | [`Case Study`](https://shamiulshakib.me/projects/autotaskx) |
| **Rinors** | Full-Stack Engineer<br/><sub>`Next.js` `T3 Stack` `TypeScript` `Prisma`</sub> | Multi-vendor marketplace serving **10,000+ MAUs**. Standardized on end-to-end type-safe tRPC APIs and modular schemas to keep integration regressions low at scale. | [`Live`](https://www.rinors.com/) · [`Case Study`](https://shamiulshakib.me/projects/rinors) |
| **Idea2System** | Full-Stack Engineer<br/><sub>`NestJS` `Docker` `PostgreSQL` `Redis` `Prisma`</sub> | Multi-stage LLM orchestration backend that generates ERDs, system architectures, and API contracts with automated schema cross-validation. | [`Source`](https://github.com/shakib5560/Idea2System) · [`API`](https://github.com/shakib5560/Idea2System-API-V2.0) · [`Case Study`](https://shamiulshakib.me/projects/idea2system) |
| **AINOS** | Full-Stack Engineer<br/><sub>`NestJS` `React` `PostgreSQL` `Prisma`</sub> | AI platform with payment processing. Designed money-handling paths for auditability first, with a decoupled data-access layer for horizontal scaling. | [`Live`](https://ainos-premium.netlify.app/) · [`API`](https://github.com/shakib5560/AINOS_API) · [`Case Study`](https://shamiulshakib.me/projects/ainos) |
| **ToyGalaxy** | Full-Stack Engineer<br/><sub>`Django` `JavaScript` `Tailwind CSS`</sub> | Production e-commerce platform serving **2,500+ DAUs**. Eliminated ORM bottlenecks and added composite indexes for stability under peak traffic. | [`Live`](https://www.toygalaxy.com.au/) · [`Source`](https://github.com/shakib5560/ToyGalaxy) · [`Case Study`](https://shamiulshakib.me/projects/toygalaxy) |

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

| Period | Role & Organization | Key Contributions |
| :--- | :--- | :--- |
| **Jun 2026 – Present** | **Software Engineer L2**<br/><sub>RajTech BD · Dhaka</sub> | Translate client requirements into scoped technical roadmaps, delegate engineering tasks, and orchestrate full-stack delivery workflows. |
| **Jan – Jun 2026** | **Software Engineer L1**<br/><sub>RajTech BD · Dhaka</sub> | Architected **20+ backend modules** and FastAPI/NestJS microservices (TypeScript, PostgreSQL, Prisma, JWT/RBAC) serving **200K+ daily requests across 8+ services**. Cut **p95 latency by 79%** (850ms → 180ms) via N+1 elimination, composite indexing, and Redis caching. |
| **Feb – Dec 2025** | **Full-Stack Developer (Contract)**<br/><sub>DevNest · Remote</sub> | Shipped full-stack features, REST APIs, and checkout flows (Django, NestJS, React) for ToyGalaxy and Off-White (**2,500+ DAUs**); tuned ORM queries and validation for peak load. |
| **Apr – Sep 2024** | **Full-Stack / Web Dev Intern**<br/><sub>Techonfy IT · Dhaka</sub> | Built TypeScript, Django, and DRF client features, relational schemas, API integrations, and authentication flows in an Agile environment. |

---

<sub><code>04</code> &nbsp; TECHNICAL CAPABILITIES</sub>
### Stack & Architecture

| Layer | Technologies & Practices |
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
