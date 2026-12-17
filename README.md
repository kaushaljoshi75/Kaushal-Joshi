<!-- Hero Section -->
<p align="center">
  <img src="./assets/avatar.gif" alt="Kaushal Joshi" width="260" />
</p>

<h1 align="center">Kaushal Joshi</h1>

<p align="center">
  <strong>Senior Full Stack &amp; Backend Engineer</strong><br />
  PHP &bull; Laravel &bull; Node.js / Express &bull; TypeScript &bull; React / Next.js &bull; PostgreSQL &amp; MySQL<br />
  <sub>Ahmedabad, India &bull; 8+ Years (2018 – Present) &bull; Backend, Full-Stack &amp; AI Systems</sub>
</p>

<p align="center">
  <a href="https://github.com/kaushaljoshi75">
    <img src="https://img.shields.io/badge/GitHub-kaushaljoshi75-ffffff?style=flat&labelColor=f4f4f5&logo=github&logoColor=000000" height="24" alt="GitHub Kaushal Joshi" />
  </a>
  &nbsp;
  <a href="https://x.com/kaushaljoshi75">
    <img src="https://img.shields.io/badge/X-@kaushaljoshi75-ffffff?style=flat&labelColor=f4f4f5&logo=x&logoColor=000000" height="24" alt="X (Twitter) Kaushal Joshi" />
  </a>
  &nbsp;
  <a href="https://www.linkedin.com/in/kaushaljoshi75">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-ffffff?style=flat&labelColor=f4f4f5&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iIzAwMDAwMCI%2BPHBhdGggZD0iTTE5IDNhMiAyIDAgMCAxIDIgMnYxNGEyIDIgMCAwIDEtMiAySDVhMiAyIDAgMCAxLTItMlY1YTIgMiAwIDAgMSAyLTJoMTRtLS41IDE1LjV2LTUuM2EzLjI2IDMuMjYgMCAwIDAtMy4yNi0zLjI2Yy0uODUgMC0xLjg0LjUyLTIuMjggMS4zdi0xLjExaC0yLjc5djguMzdoMi43OXYtNC45M2MwLS43Ny42Mi0xLjQgMS4zOS0xLjRhMS40IDEuNCAwIDAgMSAxLjQgMS40djQuOTNoMi43NU02Ljg4IDguNTZhMS42OCAxLjY4IDAgMCAwIDEuNjgtMS42OGMwLS45My0uNzUtMS42OS0xLjY4LTEuNjlhMS42OSAxLjY5IDAgMCAwLTEuNjkgMS42OWMwIC45My43NiAxLjY4IDEuNjkgMS42OG0xLjM5IDkuOTR2LTguMzdINS41djguMzdoMi43N3oiLz48L3N2Zz4%3D" height="24" alt="LinkedIn" />
  </a>
  &nbsp;
  <a href="https://kaushaljoshi.in/">
    <img src="https://img.shields.io/badge/Portfolio-kaushaljoshi.in-ffffff?style=flat&labelColor=f4f4f5&logo=vercel&logoColor=000000" height="24" alt="Portfolio" />
  </a>
</p>

---

## Executive Profile · 8+ Years of Production Engineering

Senior Full Stack & Backend Engineer with **8+ years of hands-on experience (2018 – Present)** building production APIs, relational databases, and web applications using **PHP / Laravel**, **Node.js / Express**, **TypeScript**, **React / Next.js**, and **PostgreSQL / MySQL**. Delivered enterprise knowledge platforms, LMS systems, **300+ web & mobile REST APIs**, and B2B commerce applications — improving SQL retrieval by **35%** and reducing cross-service latency by **20%** — while building **KARA AI** _(coming soon)_ with **PERN + Laravel**.

<p align="center">
  <img src="./assets/impact-metrics.svg" alt="Impact Metrics: 8+ Years Production Engineering, 35% Faster SQL & Page Retrieval, 300+ APIs Delivered, 8+ Production Platforms" width="100%" />
</p>

| Engineering Focus           | Practical Experience Across 8+ Years                                                                                                    |
| :-------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------- |
| **Modular Backend Design**  | Build maintainable Laravel and Express/TypeScript APIs with clean module boundaries, RBAC, background jobs, and OpenAPI/Zod contracts   |
| **SQL & Query Tuning**      | Diagnose slow endpoints at the schema, index, and query level — achieving **30–35%** faster response times in production systems        |
| **Full-Stack Delivery**     | Ship end-to-end features across REST backends, Stripe/OAuth integrations, admin consoles, and Next.js / React storefronts               |
| **AI Service Integration**  | Connect Laravel backends with Node.js AI chat services (**20% lower latency**) and build RAG workflows with `pgvector` and tool calling |

---

## Flagship Systems & Architecture

### 01 · B2B Dairy, Fruit Box & Pantry Commerce Platform

A full-stack B2B corporate grocery, fresh milk, fruit box, and pantry delivery platform enabling workplace accounts to place one-off or recurring orders while giving vendor staff a unified operations console.

<p align="center">
  <img src="./assets/delivery-platform-architecture.svg" alt="B2B Dairy & Pantry Delivery Platform — Modular Monolith Architecture" width="100%" />
</p>

| Dimension           | Architecture & Implementation                                                                                                                                   |
| :------------------ | :-------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Stack**           | TypeScript, Next.js 16, React 19, Vite, Tailwind CSS v4, Express.js, Prisma ORM, PostgreSQL, Stripe, `pnpm` Workspaces                                          |
| **Architecture**    | Right-sized **modular monolith** monorepo (Next.js Storefront, Vite Admin Console, Express REST API, shared UI & schema packages) with **16+ isolated modules** |
| **Commerce Engine** | Business accounts, searchable catalog, interactive custom Fruit Box builder, recurring daily/weekly/monthly subscriptions, Stripe & COD checkout, quote flows   |
| **Admin & Ops**     | Daily delivery sheets, order-issue tracking, TipTap CMS & Recharts analytics, Zod-to-OpenAPI (`/api/v1/docs`), JWT + RBAC, `node-cron`, Nodemailer, Sharp, PM2  |

<br />

### 02 · [TokenGuard](https://github.com/kaushaljoshi75/tokenguard) — Distributed API Rate Limiter (Open Source, `v1.0.0`)

A production-grade distributed API rate limiter featuring a framework-agnostic **SOLID** core engine (`RateLimiterEngine`) with drop-in adapters for **Fastify 5** and **Express 5**, backed by **Redis 7** and an atomic **Lua Token Bucket**.

<p align="center">
  <img src="./assets/tokenguard-architecture.svg" alt="TokenGuard Distributed Rate Limiter Architecture" width="100%" />
</p>

| Dimension        | Architecture & Measured Benchmarks                                                                                                                         |
| :--------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Stack**        | TypeScript 5.7, Node.js 22, Fastify 5, Express 5, Redis 7 (`ioredis`), Atomic Lua (`EVALSHA`), Docker Compose, Nginx                                       |
| **Architecture** | SOLID `RateLimiterEngine` + `IRateLimiterRegistry` (`TokenBucket`, `SlidingWindow`, `Naive`), `5 ms` fail-fast circuit breaker, `fail-open`/`fail-closed`  |
| **Throughput**   | **15,625.4 req/s** (Fastify, **0.3575 ms p99** limiter overhead) across **1,000,000 requests** with **0** bypasses; **9,771.2 req/s** (Express, `0.7786 ms p99`) |
| **Memory & Ops** | **3.89x lower Redis memory** (`104 B/key` `HASH` vs `296 B/key` `ZSET`, saving **198.31 MiB** for 1M users); `NOSCRIPT` self-healing & chaos-verified      |

<br />

### 03 · KARA AI — Multi-Channel RAG & Agent Platform _(Coming Soon)_

> **Coming Soon:** Currently in active development using **PERN** (PostgreSQL, Express.js, React.js, Node.js) + **Laravel** — full architecture diagram and release details launching soon.

<!-- Full KARA AI section temporarily commented out (re-enable after 20 days)
<p align="center">
  <img src="./assets/kara-ai-architecture.svg" alt="KARA AI Production System and PERN + Laravel RAG Architecture" width="100%" />
</p>

| Dimension        | Architecture & Implementation                                                                                                                                  |
| :--------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Stack**        | **PERN** (PostgreSQL, Express.js, React.js, Node.js) + **Laravel** (PHP), TypeScript, `pgvector`, Redis, Docker                                                |
| **Architecture** | Hybrid **Laravel + Express.js/Node.js** backend pairing Laravel core auth/tenant APIs with a Node.js AI & RAG service and React.js/TypeScript UI |
| **RAG Pipeline** | PostgreSQL + `pgvector` hybrid vector + keyword retrieval with contextual reranking, grounded citations, and Redis async indexing queues        |
| **Integrations** | Multi-channel inbound/outbound webhooks (**WhatsApp**, **Slack**), embeddable custom-branded web widgets, and a visual prompt-tuning UI for model parameters  |
-->

---

## Core Technology Matrix

<p align="center">
  <img src="https://skillicons.dev/icons?i=php,laravel,nodejs,express,ts,js,react,nextjs,vite,tailwind,postgres,mysql,redis,prisma,docker,aws,nginx,git&perline=9&theme=light" alt="Core Technology Matrix Icons" />
</p>

| Domain                  | Production Stack & Capabilities                                                                               |
| :---------------------- | :------------------------------------------------------------------------------------------------------------ |
| **Backend & APIs**      | PHP, Laravel, Node.js, Fastify, Express.js, TypeScript, Modular Monoliths, REST APIs, Zod, OpenAPI/Swagger, Queues     |
| **Frontend & UI**       | Next.js, React, Vite, TypeScript, Tailwind CSS, Zustand, TanStack Query, React Hook Form, TipTap, Recharts             |
| **Data & Performance**  | PostgreSQL, `pgvector`, MySQL, Prisma ORM, Redis, Redis Lua (`EVALSHA`), Schema Design, Indexing, SQL Query Tuning     |
| **AI & RAG Systems**    | LLM Routing, Hybrid RAG, Embeddings, Semantic Search, Contextual Reranking, Tool Calling, Agent Workflows, MCP         |
| **Cloud, Testing & Ops**| AWS S3, Docker, Nginx, PM2, Stripe, OAuth, Circuit Breakers, `node-cron`, Nodemailer, Sharp, PestPHP, `node:test`, Git |

---

## Career Progression · 8+ Years (2018 – Present)

| Period              | Role                      | Organization               | Core Focus & Scale                                                        |
| :------------------ | :------------------------ | :------------------------- | :------------------------------------------------------------------------ |
| **2023 – Present**  | Senior Backend Engineer   | **IndiaNIC Infotech LTD**  | Enterprise knowledge platform (**1,500+ users**), SQL tuning & AI bridge  |
| **2020 – 2023**     | PHP / Laravel Developer   | **Crenspire**              | LMS backend architecture (**2,000+ active learners**) & reliability       |
| **2018 – 2020**     | PHP Developer             | **Webclues**               | **8 web apps** & **300+ REST APIs** for mobile, payments & marketplaces   |

### **IndiaNIC Infotech LTD** — Senior Backend Engineer _(April 2023 – Present)_

- **Enterprise Architecture:** Engineered Knowledge Base and Custom Application modules, REST APIs, and Swagger/Markdown documentation for enterprise knowledge management software serving **1,500+ active business users**.
- **Database Optimization:** Improved core page retrieval speed by **35%** through targeted SQL query refactoring and relational schema optimization.
- **Cross-Service AI Integration:** Integrated the core Laravel platform with an external Node.js AI chat service, cutting cross-service latency by **20%**.
- **Technical Leadership:** Collaborated across Python and Node.js teams and conducted architectural code reviews spanning **React.js** and **Go** microservices.

### **Crenspire** — PHP / Laravel Developer _(October 2020 – March 2023)_

- **Platform Scale:** Architected backend modules and internal RESTful services for a web-based Learning Management System (LMS) supporting **2,000 active learners**.
- **Query & Runtime Reliability:** Refactored relational tables and introduced targeted indexes to cut average query response times by **30%**, while hardening error handling to lower production runtime errors by **15%**.

### **Webclues** — PHP Developer _(April 2018 – September 2020)_

- **Multi-Product Delivery:** Delivered backend services for **8 Core PHP and Laravel** web applications and designed **300+ REST APIs** powering iOS, Android, and cross-platform mobile apps.
- **Integrations & Payments:** Implemented authentication, rewards, subscriptions, bookings, and marketplace workflows, including **Stripe** payments and **LinkedIn OAuth**.

---

## Education

**B.E. Computer Science** — Ahmedabad Institute of Technology _(2014 – 2018)_

---

## GitHub Activity & Contribution Heatmap

<p align="center">
  <img src="https://ghchart.rshah.org/kaushaljoshi75?20261217" alt="Kaushal Joshi GitHub Commit Heatmap" width="100%" />
</p>

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=kaushaljoshi75&theme=graywhite&v=20261217" alt="Kaushal Joshi GitHub Commit Activity Graph" width="100%" />
</p>

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=kaushaljoshi75&show_icons=true&include_all_commits=true&count_private=true&cache_seconds=1800&bg_color=ffffff&title_color=000000&icon_color=000000&text_color=111111&border_color=d4d4d8" alt="Kaushal Joshi GitHub Stats" height="175" />
  &nbsp;
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=kaushaljoshi75&layout=compact&langs_count=8&cache_seconds=1800&bg_color=ffffff&title_color=000000&text_color=111111&border_color=d4d4d8" alt="Kaushal Joshi Top Languages" height="175" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=kaushaljoshi75&cache_seconds=1800&background=ffffff&ring=111111&fire=111111&currStreakLabel=000000&sideLabels=111111&currStreakNum=000000&sideNums=000000&dates=444444&border=d4d4d8" alt="Kaushal Joshi GitHub Contribution Streak" height="175" />
</p>

<!-- Support / Ko-fi section temporarily commented out (re-enable once Ko-fi URL and KARA AI are live)
If you find my open-source work or Laravel tools helpful and would like to support ongoing development, you can contribute by buying me a coffee.

<p>
  <a href="[Your Ko-fi URL]">
    <img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="Support me on Ko-fi" />
  </a>
</p>
-->
