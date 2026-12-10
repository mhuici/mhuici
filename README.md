# Hi, I'm Mariano 👋

**Senior full-stack engineer · AI-native development** · Argentina (remote, UTC-3)

I build multi-tenant SaaS products end to end with TypeScript, Next.js, Vue and PostgreSQL, and I ship most of my code through AI coding assistants (Claude Code and Claude agents), gated by tests I trust.

## 🔓 Open source

- **[agent-harness](https://github.com/mhuici/agent-harness)**: Claude Code plugin for agent-first development. Role-separated subagents (planner, test-writer, implementer, reviewer, security auditor), guard hooks that block test tampering and secret reads, and a replay eval scored by acceptance checks the agent never sees. Zero dependencies.
- **[job-radar](https://github.com/mhuici/job-radar)**: scheduled agent that screens remote engineering jobs for several people. Deterministic rules first, Claude only on the survivors (forced tool call), every decision audited, precision measured from user verdicts. TypeScript, Supabase, GitHub Actions.
- **[agro-mrv-satellite](https://github.com/mhuici/agro-mrv-satellite)**: Sentinel-1/2 time series on Google Earth Engine turned into PDF evidence reports for regenerative agriculture, validated against field records. Python.
- **[tamarindo-reports](https://github.com/mhuici/tamarindo-reports)**: multi-tenant marketing analytics SaaS with ad-platform integrations and AI-written report narratives. Nuxt 3, TypeScript.

## 🔒 Product work (private repositories)

### 🧾 Adam — SaaS for accounting firms · *2026, co-founder & sole engineer*
Multi-tenant platform for Argentine accounting firms and their clients. Live MVP.
- Next.js + Supabase/PostgreSQL, Row-Level Security across 70+ migrations, 45 SQL test suites for tenant isolation
- SOAP integration with ARCA (Argentina's tax agency): signed WSAA tickets, registry lookups, tax notifications
- Fiscal deadline engine (business days, holidays, provincial jurisdictions, extensions)
- Client portal (PWA) with real-time messaging and secure document exchange

### ⚖️ MiResguardo — LegalTech SaaS · *2026, founder*
- RAG assistant over Argentine labor law: chunking, OpenAI embeddings, pgvector, Claude
- Multi-tenant Next.js 14 + Supabase, signed URLs, access auditing, PKI e-signatures

### 🤖 MCP for TuRecibo · *Visma LATAM*
Contributed to the Model Context Protocol server that connects the TuRecibo payslip product to the Lara AI assistant.

### 🧪 Clinical trial study designer · *Avenga / Nurocor*
Vue 3 + Pinia + Vue Flow canvas for designing clinical trial protocols, CDISC-conformant.

---

**Stack:** TypeScript · Next.js · React · Vue 3 · Nuxt · Node.js · PostgreSQL · Supabase · Python · OpenAI & Anthropic APIs · MCP · Vercel

**AI-assisted workflow:** project instructions (CLAUDE.md), parallel agents, test-gated generated code · Anthropic certified in Claude Code, Agent Skills and Subagents

📫 [LinkedIn](https://www.linkedin.com/in/marianohuici/) · mhuici95@gmail.com
