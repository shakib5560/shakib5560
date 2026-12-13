### Shamiul Shakib

**Backend-Leaning Software Engineer** — Distributed Systems, High-Throughput APIs & AI Pipelines  
`Dhaka, Bangladesh (UTC+6)` · `Open to Global Remote`

[Portfolio](https://shamiulshakib.me/) · [LinkedIn](https://www.linkedin.com/in/sheikh-shamiul-834878206/) · [Resume (PDF)](https://drive.google.com/file/d/1XyG6o6adoV7iJwtvkcGyG-0zfJs8aOf0/view) · [dev.shakib@outlook.com](mailto:dev.shakib@outlook.com)

---

<table>
  <tr>
    <td align="center" width="25%">
      <b>200K+</b><br/>
      <sub>Daily API Requests<br/>(8+ Microservices)</sub>
    </td>
    <td align="center" width="25%">
      <b>−79% p95</b><br/>
      <sub>API Latency Cut<br/>(850ms → 180ms)</sub>
    </td>
    <td align="center" width="25%">
      <b>2,000+</b><br/>
      <sub>Beta Users Validated<br/>(GitRabbit.co v1)</sub>
    </td>
    <td align="center" width="25%">
      <b>10,000+</b><br/>
      <sub>Monthly Active Users<br/>(Marketplace Scale)</sub>
    </td>
  </tr>
</table>

> **How I engineer:** Money-handling paths get correctness and auditability before features. Distributed workflows get failure-tolerant state before real-time polish. Specs get a single source of truth before code gets written.

---

### Currently Building — [GitRabbit.co](https://www.gitrabbit.co/)

**Technical Founder** · AI code review & spec-verification SaaS (`NestJS` · `FastAPI` · `Fastify` · `PostgreSQL` · `Redis` · `Docker` · `Nginx`)

Line-level AI diff reviewers miss architectural drift. GitRabbit parses client requirements and repo context to verify whether AI-agent-written code aligns with intended specs, surfacing dependency conflicts and high-impact risks across repositories. **v1 MVP was validated by 2,000+ users**, informing the isolated-database v2 architecture below:

```mermaid
flowchart LR
    PR[GitHub PR / Repo Context] --> GW[Nginx / API Gateway]
    GW --> CORE[NestJS Core Service]
    CORE --> DB1[(Core PostgreSQL)]
    CORE --> Q[(Redis Queue / Cache)]
    Q --> AI[Async FastAPI AI Pipeline]
    AI --> LLM[OpenAI / Anthropic]
    AI --> DB2[(Isolated Analysis DB)]
    AI --> OUT[Spec Alignment & Risk Report]
```

[`Live`](https://www.gitrabbit.co/) · [`Source (v2)`](https://github.com/shakib5560/gitrabbit2.0) · [`Case Study`](https://shamiulshakib.me/projects/gitrabbit)

---

### Production Systems & Architectural Trade-Offs

| System | Problem & Architectural Decision | Measured Outcome | Links |
| :--- | :--- | :--- | :--- |
| **AutoTaskX** | Industrial IoT dye-formulation & machine telemetry. Built a Kubelka-Munk/NNLS engine with Redis Pub/Sub and TimescaleDB. | **<25ms** real-time broadcast; **−60%** lab dye trials | [`Case Study`](https://shamiulshakib.me/projects/autotaskx) |
| **Idea2System** | LLM-generated architecture specs drift across layers. Built multi-stage NestJS chains with schema cross-validation. | Consistent ERDs, API contracts & Dockerized REST specs | [`Source`](https://github.com/shakib5560/Idea2System) · [`API`](https://github.com/shakib5560/Idea2System-API-V2.0) · [`Case Study`](https://shamiulshakib.me/projects/idea2system) |
| **AINOS** | Payment-bearing AI platform needing future horizontal scale. Decoupled data-access layer with audit-first transaction paths. | Zero business-logic coupling on storage scaling | [`Live`](https://ainos-premium.netlify.app/) · [`API`](https://github.com/shakib5560/AINOS_API) · [`Case Study`](https://shamiulshakib.me/projects/ainos) |
| **Rinors** | Multi-vendor marketplace prone to frontend/backend contract bugs. Standardized on T3 Stack + end-to-end type-safe tRPC. | **10,000+ MAUs** with low integration regression rate | [`Live`](https://www.rinors.com/) · [`Case Study`](https://shamiulshakib.me/projects/rinors) |
| **ToyGalaxy** | E-commerce latency spikes under peak load. Eliminated N+1 Django ORM queries and added composite schema indexes. | Stable response times across **2,500+ DAUs** | [`Live`](https://www.toygalaxy.com.au/) · [`Source`](https://github.com/shakib5560/ToyGalaxy) · [`Case Study`](https://shamiulshakib.me/projects/toygalaxy) |
| **GyaanBD** | Multi-language knowledge platform. Architected i18n and JWT auth as core primitives in Next.js + NestJS from day one. | Clean localization & role boundaries without retrofits | [`Live`](https://gyaanbd.vercel.app) · [`Source`](https://github.com/shakib5560/gyaanbd.com) · [`API`](https://github.com/shakib5560/gyaanbd_API-) |

<details>
<summary><sub><b>Additional Experiments & Open-Source Work</b> (5 repositories)</sub></summary>
<br/>

| Project | Stack | Summary |
| :--- | :--- | :--- |
| [`tubeX`](https://github.com/shakib5560/tubeX) | Node.js · MongoDB | Scalable REST API backend for a video-sharing platform |
| [`ServicoBD`](https://github.com/shakib5560/servicoBD_frontend) | Full-Stack · AI | AI-powered local service discovery platform |
| [`List-Live`](https://github.com/shakib5560/List-Live) | React · Node.js | Real-estate listing and search platform |
| [`FoodSvaly`](https://github.com/shakib5560/FoodSvaly) | React | Food delivery application UI and ordering logic |
| [`career_z`](https://github.com/shakib5560/career_z) | C++ · LLM | CLI career-recommendation engine with LLM integration |

</details>

---

### Experience

| Period | Role | Scope & Impact |
| :--- | :--- | :--- |
| **Jun 2026 – Present** | **Software Engineer L2**<br/>RajTech BD · *Dhaka* | Scope client requirements into technical roadmaps, delegate engineering tasks, and orchestrate delivery workflows across teams. |
| **Jan – Jun 2026** | **Software Engineer L1**<br/>RajTech BD · *Dhaka* | Architected **20+ backend modules** and FastAPI/NestJS microservices (TypeScript, PostgreSQL, Prisma, JWT/RBAC) handling **200K+ daily requests across 8+ services**. Cut **p95 latency by 79%** (850ms → 180ms) via N+1 elimination, composite indexing, and Redis caching. |
| **Feb – Dec 2025** | **Full-Stack Developer (Contract)**<br/>DevNest · *Remote* | Shipped REST APIs and checkout flows (Django, NestJS, React) for ToyGalaxy and Off-White serving **2,500+ DAUs**; tuned ORM queries and validation for peak traffic stability. |
| **Apr – Sep 2024** | **Full-Stack / Web Dev Intern**<br/>Techonfy IT · *Dhaka* | Built TypeScript/Django/DRF client features, relational schemas, and auth flows in an Agile delivery cycle. |

---

### Technical Stack

| Domain | Production Tools & Patterns |
| :--- | :--- |
| **Languages** | TypeScript, Python, JavaScript, C, C++, Dart |
| **Backend & APIs** | NestJS, FastAPI, Django / DRF, Node.js, Express, Fastify, GraphQL, tRPC, JWT & RBAC |
| **Data & Caching** | PostgreSQL, Prisma, Redis (Caching & Pub/Sub), TimescaleDB, MongoDB, MySQL, Vector DBs |
| **AI & Pipelines** | Multi-Agent Workflows, Context Engineering, RAG, OpenAI & Anthropic APIs |
| **Frontend** | Next.js, React, Redux, Tailwind CSS |
| **Infrastructure** | AWS, Docker, Nginx, Cloudflare, GitHub Actions, Linux |

---

### Education & Recognition

<table>
  <tr>
    <td width="55%" valign="top">
      <b>B.Sc. in Computer Science & Engineering</b><br/>
      Bangladesh University of Business & Technology (BUBT)<br/>
      <sub>2023 – 2026 · CGPA 3.43/4.00 · DSA, System Design, DBMS, OS, Networking</sub><br/><br/>
      <b>Diploma in Engineering — Graphic Design & S.T.</b><br/>
      Government Graphic Arts Institute<br/>
      <sub>2020 – 2023 · CGPA 3.60/4.00 · Product Design, UI/UX, Web Engineering</sub>
    </td>
    <td width="45%" valign="top">
      <b>1st Place — Regional Business Innovation Challenge (2023)</b><br/>
      <sub>Algorithmic approach to controlling chemical reactions</sub><br/><br/>
      <b>Three Minute Thesis (3MT) Presenter</b><br/>
      <sub>Presented <i>FacePass</i>, a facial-authentication model for web login</sub><br/><br/>
      <b>HackerRank</b><br/>
      <sub>Gold Badge (Problem Solving) · <a href="https://www.hackerrank.com/certificates/iframe/e073e1e4f0ee">Python Certified</a></sub>
    </td>
  </tr>
</table>

---

<sub>Open to backend, distributed systems, and AI-engineering roles — <a href="mailto:dev.shakib@outlook.com"><b>dev.shakib@outlook.com</b></a></sub>
