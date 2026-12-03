## Hi, I'm Andre 👋

Full-stack developer from Brazil. I build web applications end to end — database, integrations, API and the interface people actually use — and I'm moving toward **data engineering**.

### Projects

| Project | What it is | Stack | Links |
|---|---|---|---|
| **Estante Digital** | Store for digital products with Pix and card payments through the Pagsmile gateway (sandbox). Catalog, JWT login with refresh-token rotation, checkout, real-time payment status, transaction history with a per-payment event timeline, signed webhook, Swagger docs, Docker, CI and automated tests. | React, Express, Prisma, PostgreSQL, Jest | [Live app](https://estante-digital.onrender.com) · [API docs](https://estante-digital.onrender.com/api/docs) · [Code](https://github.com/andreluizruffo/estante-digital) |
| **DevFlow** *(in progress)* | SaaS for freelancers and small teams: clients, projects, Kanban tasks and an AI assistant. Multi-tenant, JWT auth. | React, Express, Prisma, PostgreSQL | [Code](https://github.com/andreluizruffo/devflow) |
| **Indicadores BR** | Data pipeline that collects Brazilian Central Bank indicators (USD, Selic, CDI, IPCA, IGP-M), loads them incrementally into PostgreSQL and serves them through an API with a chart dashboard. Scheduled daily ingestion on GitHub Actions, 22 pytest tests, Docker Compose, CI. | Python, FastAPI, PostgreSQL, Docker | [Live dashboard](https://indicadores-br.onrender.com) · [API docs](https://indicadores-br.onrender.com/docs) · [Code](https://github.com/andreluizruffo/indicadores-br) |
| **Tumble Gems** | Cascade slot game for the browser. Game rules as pure functions tested with Vitest; math calibrated by simulating 1 million rounds; auto-deploy to GitHub Pages. | TypeScript, React 19, PixiJS 8 | [Play](https://andreluizruffo.github.io/tumble-gems/) · [Code](https://github.com/andreluizruffo/tumble-gems) |
| **Empório da Música agent** | Customer-service agent for a fictional instrument store. Uses function calling to search products, read the policy manual and hand complex cases to a human. | Python, LLM API | [Code](https://github.com/andreluizruffo/emporio-musica-agent) |

> The live apps on Render sleep when idle: the first load can take about a minute.

### Production experience

**Members platform for an education company (2025–2026)** — built from zero to production, **1,400+ registered students**.

- **Front end:** React + TypeScript, installable on mobile as a PWA
- **Back end:** PostgreSQL on Supabase, with row-level security and Edge Functions
- **Payments:** checkout integration via webhooks — a purchase creates the student's account, a refund blocks access
- **Automation:** a database trigger starts an n8n workflow that sends the access link over WhatsApp (38 of 38 invites delivered), with protection against duplicate sends
- **Email:** transactional email on a verified domain (SPF and DKIM)
- **Operations:** deploy, caching and monitoring; debugging from logs and real data

The code belongs to the client, so that repository is private. Happy to walk through the architecture in an interview.

**AI agents (prototypes):** customer-support agents built with the OpenAI API in n8n, answering over WhatsApp and keeping per-user conversation history in the database. Tested, not launched.

### Tech

`TypeScript` `JavaScript` `React` `Node.js` `Express` `Python` `FastAPI` `PostgreSQL` `SQL` `Prisma` `Supabase` `REST APIs` `Webhooks` `n8n` `Docker` `GitHub Actions` `Jest` `pytest` `Vitest` `Git`

### How I work

I use AI tools (Claude Code) every day: I ask for a plan before code, review every change, test in a staging environment before production, and check the real result — data, logs, behavior on screen — not just the "done" message.

### Background

- Technologist Degree in Systems Analysis and Development (Universidade Cruzeiro do Sul, 2023)
- 7+ years reviewing and publishing educational content for one of Brazil's largest exam-prep platforms

### Contact

[LinkedIn](https://www.linkedin.com/in/andreluizruffo)
