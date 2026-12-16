<p align="center">
  <a href="https://sharpsir.group">
    <img src="https://raw.githubusercontent.com/sharpsir-group/.github/main/brand/logo-blue.png" alt="Sharp Sotheby's International Realty" width="400" />
  </a>
</p>

<h3 align="center">Matrix Platform Knowledge Base</h3>

<p align="center">
  LLM-readable knowledge base for the Sharp Matrix digital platform — architecture, data models,<br />
  business processes, and RESO DD mapping for luxury real estate brokerage.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/RESO_DD_2.0-1A1A2E?style=flat&logoColor=white" alt="RESO" />
  <img src="https://img.shields.io/badge/OData_4.0-0078D4?style=flat&logo=odata&logoColor=white" alt="OData" />
  <img src="https://img.shields.io/badge/Supabase-3FCF8E?style=flat&logo=supabase&logoColor=white" alt="Supabase" />
  <img src="https://img.shields.io/badge/Databricks-FF3621?style=flat&logo=databricks&logoColor=white" alt="Databricks" />
  <img src="https://img.shields.io/badge/React_18-61DAFB?style=flat&logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Lovable-FF6B6B?style=flat&logo=heart&logoColor=white" alt="Lovable" />
  <img src="https://img.shields.io/badge/shadcn/ui-000000?style=flat&logo=shadcnui&logoColor=white" alt="shadcn/ui" />
  <img src="https://img.shields.io/badge/OAuth_2.0_+_PKCE-EB5424?style=flat&logo=auth0&logoColor=white" alt="OAuth" />
  <img src="https://img.shields.io/badge/Delta_Lake-003366?style=flat&logo=delta&logoColor=white" alt="Delta Lake" />
</p>

---

> **© 2024–2026 Sharp Sotheby's International Realty and GCA Global. All rights reserved.**
> This is a **proprietary corporate knowledge base**. It is made technically available so authorized AI agents (Cursor, Lovable, and similar) acting for Sharp or GCA Global can read it. It may **not** be reproduced or used in any form by anyone unaffiliated with Sharp or GCA Global — even if they have technical access. All contents are proprietary and protected by applicable intellectual property laws. See [LICENSE](LICENSE).

### What Is This?

This repository is the **agent harness** for the Sharp Matrix platform — the structured, LLM-readable knowledge base that enables AI agents to build, extend, and operate a 24-app digital ecosystem for luxury real estate brokerage.

Following the principles of [harness engineering](https://openai.com/index/harness-engineering/), we treat this repo as the system of record that makes agent work possible. Humans steer — agents execute. Instead of writing one big instruction manual, we maintain a structured `docs/` directory where every document is designed for progressive disclosure: agents start with a small, stable entry point ([AGENTS.md](AGENTS.md)) and navigate deeper as needed. Architecture decisions, data models, business processes, and product specs are all versioned, indexed, and co-located — because from the agent's point of view, anything it can't access in-context effectively doesn't exist.

This is how Sharp Matrix ships 24 apps across three countries with AI-native development: the knowledge base *is* the scaffolding.

### For AI Agents (Lovable, Cursor, Copilot)

Start with **[AGENTS.md](AGENTS.md)** — the entry point and navigation map for building and extending Matrix Apps.

#### Quick Reading Order

1. [AGENTS.md](AGENTS.md) — master navigation
2. [docs/platform/app-template.md](docs/platform/app-template.md) — how to build Matrix Apps
3. [docs/data-models/dash-data-model.md](docs/data-models/dash-data-model.md) — practical field reference
4. [docs/index.md](docs/index.md) — full chapter index

#### Raw URL Pattern

```
https://raw.githubusercontent.com/sharpsir-group/matrix-platform-kb/main/{path}
```

### For Zoe — Our First AI Employee

**Zoe** is Sharp Matrix's AI-powered assistant — not a chatbot, but a full-time digital colleague who fills multiple roles across the organization:

| Role | What Zoe Does |
|---|---|
| **1st Line Tech Support** | Helps brokers, managers, and staff troubleshoot platform issues, guides incident reporting |
| **Onboarding Assistant** | Walks new employees through Sharp Matrix apps, explains workflows, answers "how do I…?" questions |
| **Sales Coach** | Provides brokers with next-best-action suggestions, lead qualification tips, and deal pipeline insights |
| **Operations Guide** | Explains cross-app workflows — client lifecycle, daily routines by role, data flow between apps |
| **Platform Expert** | Knows every app, every field, every business process — from Client Connect to Financial Management |

Zoe's knowledge base lives in [`docs/zoe-ai-assistant-kb/`](docs/zoe-ai-assistant-kb/) — structured documents covering all platform apps, designed for RAG retrieval:

| Document | Covers |
|---|---|
| [platform-overview.md](docs/zoe-ai-assistant-kb/platform-overview.md) | All apps at a glance, getting started, cross-app troubleshooting |
| [client-connect.md](docs/zoe-ai-assistant-kb/client-connect.md) | New seller registration, verification, MLS duplicates, approval workflow |
| [pipeline.md](docs/zoe-ai-assistant-kb/pipeline.md) | Leads, deal pipeline, contacts, MLS data, M365 email/calendar |
| [comms.md](docs/zoe-ai-assistant-kb/comms.md) | WhatsApp messaging, templates, campaigns, AI replies |
| [hrms.md](docs/zoe-ai-assistant-kb/hrms.md) | Employee directory, vacations, onboarding/offboarding, performance |
| [itsm.md](docs/zoe-ai-assistant-kb/itsm.md) | IT service desk, assets, software licenses, vendors |
| [financial-management.md](docs/zoe-ai-assistant-kb/financial-management.md) | Monthly/annual reporting, budgeting, planning, CORE allocation |
| [cross-app-workflows.md](docs/zoe-ai-assistant-kb/cross-app-workflows.md) | Client lifecycle, daily routines by role, data flow between apps |
| [incident-reporting.md](docs/zoe-ai-assistant-kb/incident-reporting.md) | How to report an incident — severity guide, escalation path |
| [second-line-tech-reference.md](docs/zoe-ai-assistant-kb/second-line-tech-reference.md) | Architecture deep-dive for 2nd line support analysts |
| [kb-generation-guide.md](docs/zoe-ai-assistant-kb/kb-generation-guide.md) | How to generate a KB article for any new Matrix app |
| [ai-chat-webhook-spec.md](docs/zoe-ai-assistant-kb/ai-chat-webhook-spec.md) | Website AI chat lead-webhook contract |

### Platform Overview

```
Matrix Apps ── built from a shared App Template (React + Vite + shadcn/ui)
  │
  ├── CDL-Connected Apps ─── Pipeline, Contact Mgmt, Broker Dashboard
  │      read/write shared RESO DD 2.0 data layer
  │
  ├── Domain-Specific Apps ── HRMS, Financial Mgmt, ITSM
  │      own Supabase databases, shared SSO auth
  │
  └── AI Services ── Zoe Assistant, AI Web Chat, Blog Generator
         context-aware copilots for brokers, managers, and visitors
  │
  ▼
Supabase (CDL + Auth)  ◄──►  Databricks (DWH + ETL)  ◄──►  MLS / Portals
```

**24 apps** in the ecosystem — 11 live, 7 in progress, 6 planned.

### What's Inside

| Section | Contents |
|---|---|
| **[Platform](docs/platform/)** | App template, tech stack, dual-Supabase architecture, MLS datamart |
| **[Data Models](docs/data-models/)** | Dash field reference, Dash↔RESO mapping, CDL schema, ETL pipeline, `x_*` extension governance — and **[canonical RESO DD 2.0](docs/data-models/reso-dd-kb/)** (41 resources, 1,745 fields, 222 lookups, DBML schema, agent-facing per-resource markdown). All RESO DD lookups for the platform start at [`docs/data-models/reso-dd-kb/USAGE.md`](docs/data-models/reso-dd-kb/USAGE.md). |
| **[Business Processes](docs/business-processes/)** | Canonical RESO state machines (10 processes) — vendor-neutral |
| **[Product Specs](docs/product-specs/)** | `matrix-pipeline/` (CRM single-source-of-truth) + Portal / Marketing / Listing-Forms / Personalization specs |
| **[Vision](docs/vision/)** | Digital strategy 2026–2028, AI sales model |
| **[References](docs/references/)** | API catalogs, integration endpoints |
| **[Zoe AI KB](docs/zoe-ai-assistant-kb/)** | Zoe's RAG knowledge base — docs covering all apps, workflows, troubleshooting |

### Repository Structure

Three top-level buckets: `docs/` (KB knowledge layer), `raw/` (hand-supplied source artifacts), `scripts/` (mechanical KB validation).

```
AGENTS.md                          ← Entry point for LLMs (TOC)
README.md                          ← This file
LICENSE                            ← Proprietary copyright; restricted to Sharp & GCA Global
docs/                              ← KB knowledge layer (system of record)
  index.md                         ← Master index with chapter summaries
  platform/                        ← App template, security, ops, compliance, app-catalog, ecosystem, golden-principles
  architecture/                    ← overview.md, intelligence layer, ADRs, data distribution
  data-models/                     ← Dash data model, RESO interop, ETL pipeline
    reso-dd-kb/                    ← Canonical RESO DD 2.0 model (mirror, CSVs, DBML, agent-docs)
      AGENTS.md                    ← Subsystem rules (phase boundaries, file ownership)
      USAGE.md                     ← LLM consumption guide — start here for any RESO question
      wiki/dbml/canonical.dbml     ← 41-table DBML schema with FKs
      wiki/agent-docs/             ← Per-resource markdown reference
  business-processes/              ← Canonical RESO state machines (10 processes, vendor-neutral)
  integration/                     ← Layer-5 cross-cutting per-resource views (generated) + overview.md
  exec-plans/                      ← index.md, quality-score.md, tech-debt-tracker, active/completed
  product-specs/                   ← matrix-pipeline/ (CRM SOT) + Portal / Marketing / Listing-Forms / Personalization
  vision/                          ← Digital strategy 2026-2028, AI sales model
  references/                      ← API catalogs, field summaries
  zoe-ai-assistant-kb/             ← Zoe RAG support KB + ai-chat-webhook-spec.md
raw/                               ← Hand-supplied source artifacts
  dash/                            ← SIR/Anywhere.com listing forms (DOCX)
  qobrix/                          ← Qobrix OpenAPI spec (YAML)
  vision/                          ← Strategy PDFs and architecture diagrams
  current-business-practice/       ← Operational checklists (XLSX)
scripts/
  validate-kb.sh                   ← Mechanical KB validation (links, refs, freshness)
```

### Key Concepts

| Concept | Role |
|---|---|
| **Dash/Anywhere.com** | Practical core data model — field names apps use day-to-day |
| **RESO DD 2.0** | Interoperability standard — syndication, external APIs, MLS |
| **Supabase** | Common Data Layer — system of record for all apps |
| **Databricks** | DWH & ETL engine — Bronze/Silver/Gold medallion architecture |
| **Lovable** | AI app builder — all Matrix Apps are generated and maintained here |
| **SSO** | 5-level scope, CRUD permissions, dual-Supabase architecture |
| **CDL** | Common Data Layer — shared RESO-standard tables across CDL-Connected apps |

### Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18, Vite, TypeScript, shadcn/ui, Tailwind CSS, Radix UI |
| Auth & IAM | OAuth 2.0 + PKCE, custom JWT, ES256 (ECDSA P-256), 5-level RBAC |
| Backend | Supabase Edge Functions (Deno), PostgreSQL 15, Row-Level Security |
| Data Standard | RESO DD 2.0 — canonical data layer, OData 4.0 Web API |
| Data Pipeline | Databricks — Medallion ETL (Bronze → Silver → Gold), CDC, Delta Lake |
| AI/ML | LangChain, RAG, semantic search, lead scoring, GPT-4, Claude, Gemini, Qwen3 |
| Channels | WhatsApp (Twilio), Microsoft Graph, SMTP/IMAP |
| Infra | Self-hosted Linux, Apache, PM2, Node.js, Python 3.13 |

### External Resources

- [RESO Data Dictionary 2.0](https://ddwiki.reso.org/display/DDW20/)
- [OData 4.0 Specification](https://www.odata.org/documentation/)
- [Supabase Documentation](https://supabase.com/docs)
- [Databricks Documentation](https://docs.databricks.com/)
- [Lovable Documentation](https://docs.lovable.dev/)

---

### License

This repository is **proprietary**. See [LICENSE](LICENSE).

© 2024–2026 Sharp Sotheby's International Realty and GCA Global. All rights reserved.

Authorized readers: employees, contractors, and officers of Sharp and of GCA Global, and AI agents (Cursor, Lovable, and similar) they invoke for Sharp Matrix work. Anyone else is **not authorized** to read, reproduce, or use this knowledge base in any form, even if they have technical access.

<p align="center">
  <sub>Part of the <a href="https://github.com/sharpsir-group"><strong>Sharp Matrix</strong></a> platform · <a href="https://sharpsir.group">sharpsir.group</a></sub>
</p>
