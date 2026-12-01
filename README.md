<h1 align="center">Md. Huzaifa Islam</h1>

<p align="center">
  <b>Full-Stack Software Engineer</b> · Next.js · TypeScript · Node.js · PostgreSQL · AI integrations & automation
</p>

<p align="center">
  <a href="https://huzaifaswe.com"><img src="https://img.shields.io/badge/Portfolio-huzaifaswe.com-0A66C2?style=flat-square&logo=googlechrome&logoColor=white" alt="Portfolio"></a>
  <a href="https://www.upwork.com/freelancers/~017981c3db97bd561c"><img src="https://img.shields.io/badge/Upwork-Hire%20me-14A800?style=flat-square&logo=upwork&logoColor=white" alt="Upwork"></a>
  <a href="https://www.linkedin.com/in/huzaifaswe/"><img src="https://img.shields.io/badge/LinkedIn-huzaifaswe-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:huzaifaswe@gmail.com"><img src="https://img.shields.io/badge/Email-huzaifaswe%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
</p>

---

I build SaaS products end to end: the database schema, the API, the queues and workers, the UI, and the CI/CD that ships it. I have 3+ years of full-stack experience and work remotely on a B2B sales-automation SaaS product (CRM, outreach and lead enrichment). I'm also a Computer Science & Engineering student at CUET in Bangladesh.

I care most about the parts that break under real use, like concurrency, tenant isolation, idempotency and security. I test those parts with load tests and attack cases instead of assuming they work.

## Featured projects

Each project below has a separate backend and frontend repo, CI, a test suite, architecture docs and a live demo that I deploy and run myself (Docker, Caddy, GitHub Actions → VPS). Each one runs locally with `docker compose up`, with no paid API keys required.

| Project | What it does | Evidence | Links |
|---|---|---|---|
| **TenantKit** | Multi-tenant SaaS starter: workspaces, roles, billing, audit log | Postgres row-level security · 53 cross-tenant attack tests · 181 backend tests | [Demo](https://tenantkit.huzaifaswe.com) · [API](https://github.com/Md-Huzaifa-Islam/tenantkit-backend) · [Web](https://github.com/Md-Huzaifa-Islam/tenantkit-frontend) |
| **LeadFlow** | AI lead scoring, enrichment and transactional lead routing CRM | 10,000 leads at 50-way concurrency: 0 double assignments, 0 lost leads | [Demo](https://leadflow.huzaifaswe.com) · [API](https://github.com/Md-Huzaifa-Islam/leadflow-backend) · [Web](https://github.com/Md-Huzaifa-Islam/leadflow-frontend) |
| **DocMind** | RAG knowledge assistant with validated citations and an eval harness | hit@6 100% · faithfulness 100% · refusal accuracy 100% (mock LLM benchmark) | [Demo](https://docmind.huzaifaswe.com) · [API](https://github.com/Md-Huzaifa-Islam/docmind-backend) · [Web](https://github.com/Md-Huzaifa-Islam/docmind-frontend) |
| **MissedCall AI** | Missed-call SMS recovery with a tool-calling booking agent | 10 concurrent bookings → exactly 1 · 10/10 agent scenarios · guardrail tests | [Demo](https://missedcall.huzaifaswe.com) · [API](https://github.com/Md-Huzaifa-Islam/missedcall-backend) · [Web](https://github.com/Md-Huzaifa-Islam/missedcall-frontend) |
| **ReachQueue** | Cold-email sequence engine with per-mailbox rate limits | 11,556 sends/hour · senders killed mid-send: 0 duplicates | [Demo](https://reachqueue.huzaifaswe.com) · [API](https://github.com/Md-Huzaifa-Islam/reachqueue-backend) · [Web](https://github.com/Md-Huzaifa-Islam/reachqueue-frontend) |
| **InvoicePilot** | n8n-orchestrated invoice extraction (OCR + LLM) with human review | 72% straight-through · 100% of seeded fraud and duplicates caught | [Demo](https://invoicepilot.huzaifaswe.com) · [API](https://github.com/Md-Huzaifa-Islam/invoicepilot-backend) · [Web](https://github.com/Md-Huzaifa-Islam/invoicepilot-frontend) |
| **ClinicDesk** | Patient portal and clinic admin built with HIPAA-aligned practices | Field encryption · hash-chained audit log · 342 access-control tests | [Demo](https://clinicdesk.huzaifaswe.com) · [API](https://github.com/Md-Huzaifa-Islam/clinicdesk-backend) · [Web](https://github.com/Md-Huzaifa-Islam/clinicdesk-frontend) |

These are self-directed portfolio projects, not client work. Demo data is seeded.

## Tech I work with

**Frontend:** Next.js · React · TypeScript · Tailwind CSS · TanStack Query · Playwright<br>
**Backend:** Node.js · NestJS · Fastify · Hono · Express · Python · FastAPI<br>
**Data:** PostgreSQL (RLS, pgvector) · Prisma · Drizzle · Supabase · Redis · MongoDB<br>
**Async & AI:** BullMQ · Celery · n8n · OpenAI / Anthropic / Gemini APIs · RAG · tool-calling agents<br>
**Ops:** Docker · GitHub Actions · Caddy · Linux VPS · Stripe

<p>
  <img src="https://skillicons.dev/icons?i=nextjs,react,ts,tailwind,nodejs,nestjs,python,fastapi,postgres,prisma,supabase,redis,mongodb,docker,githubactions,linux" alt="Tech stack icons">
</p>

## Get in touch

I'm open to freelance and contract work on SaaS products, internal tools, AI features and automation. The quickest way to reach me is [Upwork](https://www.upwork.com/freelancers/~017981c3db97bd561c) or [huzaifaswe@gmail.com](mailto:huzaifaswe@gmail.com).
