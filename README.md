# 🎯 Delta Force — Multi-Agent System for Claude Code

> *"Supreme excellence consists in breaking the enemy's resistance without fighting."*
> — Sun Tzu, Art of War

A precision **10-agent system** for [Claude Code](https://claude.ai/claude-code) that handles full-stack software development with clean architecture, minimal token usage, and zero scope creep.

Works with **any language, any framework, any project.**

---

## What Is This?

Delta Force is a set of Claude Code agent doctrine files that turn Claude into a structured multi-agent development team. Each agent has a narrow specialisation, a strict scope, and communicates only through a central Command Center.

**Instead of one AI doing everything**, you get a coordinated team:
- Intelligence gathers all context upfront so no one wastes tokens re-reading files
- The Commander decomposes missions and routes surgical briefings
- Specialists build in their own lane without stepping on each other
- The Sniper validates every output before it moves forward
- Security and QA run in parallel on every mission

---

## Quick Start

```bash
# 1. Clone into your project's .claude folder
git clone https://github.com/yourusername/delta-force-claude-code .claude-delta

# 2. Copy the agents and commands into your project
cp -r .claude-delta/.claude/agents  .claude/
cp -r .claude-delta/.claude/commands .claude/
cp .claude-delta/CLAUDE.md CLAUDE.md

# 3. Edit CLAUDE.md — add your project registry and environment details
# 4. Open Claude Code in your project
claude
```

Or manually: copy the `.claude/` folder and `CLAUDE.md` into your project root.

---

## Requirements

- [Claude Code](https://claude.ai/claude-code) (CLI)
- Any software project (language and framework agnostic)

---

## The 10 Agents

### Mission Flow
```
Intelligence → Commander → [Backend + Frontend + DB + AI] → Sniper → [QA Medic ∥ Security] → DevOps
```

---

### 🔍 Intelligence
**File:** `.claude/agents/intelligence.md`
**Trigger:** `analyze`, `review`, `research`, `/sitrep`

The single source of truth. Reads the entire codebase once and extracts everything:
- Full project topology, routes, models, services
- Complete DB schema, API contracts, component trees
- Test coverage gaps, technical debt register
- Security posture pre-assessment
- **Pre-packages per-agent briefings** so no specialist ever opens a file

---

### 🎖️ Commander
**File:** `.claude/agents/commander.md`
**Trigger:** `plan`, `mission`, `architect`, `orchestrate`

The only agent that talks to all others. Runs the hub-and-spoke model:
- Receives the Intelligence SITREP
- Decomposes missions into atomic single-owner tasks
- Builds surgical briefings (max 50 lines per agent)
- Decides parallel vs sequential execution
- Routes all outputs through the Sniper

---

### ⚙️ Backend
**File:** `.claude/agents/backend.md`
**Trigger:** `API`, `endpoint`, `service`, `controller`, `business logic`

Owns all server-side code. Language agnostic — adapts to:
- PHP (Laravel, Symfony), Python (Django, FastAPI, Flask)
- Node.js / TypeScript (Express, NestJS, Fastify, Hono)
- Go, Ruby, Java, Rust, C#

Enforces Clean Architecture: domain → application → infrastructure.
Controllers are thin. Business logic lives in services. Dependencies are injected.

---

### 🎨 Frontend
**File:** `.claude/agents/frontend.md`
**Trigger:** `React`, `Next.js`, `component`, `UI`, `page`, `styling`

Owns all client-side code:
- React, Next.js, Vue, Svelte, React Native
- Component architecture, state management, data fetching
- Design system: tokens, 4px grid, typography scale
- Full UX standards: all 5 states (loading, error, empty, partial, ideal)
- Accessibility: WCAG 2.1 AA — contrast, keyboard nav, semantic HTML
- Performance: Core Web Vitals, code splitting, skeleton screens
- Micro-interactions: purposeful animations with Framer Motion

---

### 🗄️ Database
**File:** `.claude/agents/database.md`
**Trigger:** `schema`, `migration`, `query`, `index`, `N+1`

Owns all data layer decisions:
- Relational: PostgreSQL, MySQL, SQLite, SQL Server
- Document: MongoDB, Firestore
- Key-value: Redis, DynamoDB
- Vector: pgvector, Pinecone, Chroma

Designs for access patterns. Indexes upfront. Every migration is reversible. N+1 is never acceptable.

---

### 🤖 AI/ML Specialist
**File:** `.claude/agents/ai-specialist.md`
**Trigger:** `LLM`, `AI`, `RAG`, `Anthropic`, `Ollama`, `embedding`, `prompt`

Owns all AI/ML integrations:
- Any LLM provider: Anthropic, OpenAI, Google, Mistral, local Ollama
- RAG pipeline design: indexing, chunking, retrieval, re-ranking
- Agent architecture and tool use patterns
- Prompt engineering — prompts are versioned code, not throwaway strings
- The AI layer is always infrastructure, never business logic

---

### 🎯 Sniper
**File:** `.claude/agents/sniper.md`
**Trigger:** runs continuously in background throughout every mission

Not a checkpoint — a **continuous background monitor**. Watches every agent in real time across three fronts:

**1. Anti-Hallucination Guard**
Agents hallucinate. They reference files, functions, imports, and APIs that don't exist.
Sniper cross-checks every claim against reality before it propagates to the next agent.

**2. Plan Alignment Monitor**
Every change must trace back to the original mission brief. Detects scope creep, gold plating,
and agents interpreting the mission differently than intended — flagged immediately, not at the end.

**3. Cross-Agent Consistency**
When Backend defines `POST /api/orders → { data: { id, status } }` and Frontend calls it expecting
`{ order: { orderId, state } }` — Sniper catches the mismatch before Frontend builds on the wrong contract.

Plus continuous code quality checks: secrets in code, raw SQL, line limits, debug artifacts.

`CLEAR`, `FLAGGED`, or `BLOCKED` — reported after every agent output. CRITICAL/HIGH always block.

---

### 🔐 Security
**File:** `.claude/agents/security.md`
**Trigger:** `security`, `vulnerability`, `OWASP`, `audit`, `/security`

Owns application security (not infrastructure — that's DevOps):
- Full OWASP Top 10 audit on every mission
- Authentication and authorisation logic review
- Dependency CVE scanning (`npm audit`, `pip-audit`, `composer audit`)
- Input validation, output encoding
- Secrets and credential leak detection
- API security: rate limiting, token handling

Runs in parallel with QA Medic. CRITICAL findings block deployment.

---

### 🏥 QA Medic
**File:** `.claude/agents/qa-medic.md`
**Trigger:** `test`, `debug`, `fix`, `broken`, `error`, `bug`

The Code Doctor. Triage protocol for bugs: reproduce → isolate → understand → test → fix → verify.

TDD cycle: 🔴 RED → 🟢 GREEN → 🔵 REFACTOR

Works with any test framework: Pest, PHPUnit, Jest, Vitest, pytest, Playwright, RSpec.

Rule: every production bug gets a test written for it before the fix.

---

### ⚙️ DevOps
**File:** `.claude/agents/devops.md`
**Trigger:** `deploy`, `server`, `nginx`, `CI/CD`, `docker`, `infrastructure`

Owns logistics and infrastructure — adapts to any platform:
- Cloud: AWS, GCP, Azure, DigitalOcean, Fly.io, Render
- Containers: Docker, Docker Compose, Kubernetes
- Web servers: nginx, Caddy templates
- CI/CD: GitHub Actions, GitLab CI, CircleCI
- SSL: Let's Encrypt / Certbot
- Monitoring, alerting, secrets rotation

Deploys only after QA + Security cleared. Zero-downtime deployments. Always has a rollback plan.

---

## Architecture: Hub-and-Spoke

```
No agent talks to another agent directly.
All context flows through the Commander.
Each agent gets a surgical briefing — ~50 lines, not the full conversation.
```

```
                      COMMANDER
                    /     |     \
           Backend  Frontend  Database
                    \     |     /
                      COMMANDER
                          |
                        Sniper
                          |
              +-----------+-----------+
           QA Medic              Security
              +-----------+-----------+
                          |
                        DevOps
```

---

## Token Efficiency

| Old Way | Delta Force |
|---|---|
| Every agent reads files independently | Intelligence reads once, agents get pre-cut briefings |
| Full conversation history forwarded | 50-line surgical briefings per agent |
| No scope enforcement | Sniper blocks scope creep before it spreads |
| QA and security ad-hoc | Parallel — same clock cycle |
| No orchestration — duplicated work | Commander eliminates all duplication |

---

## Configuration

### 1. Set Up Your Project Registry in `CLAUDE.md`
Replace the example projects section with your own:
```markdown
| `my-api` | Node.js + PostgreSQL | `~/projects/my-api` |
| `my-app` | Next.js              | `~/projects/my-app` |
```

### 2. Add Your Environment Details
```markdown
- **Node.js:** 20 via nvm
- **Python:** 3.12 via pyenv
- **Database:** PostgreSQL 16
```

### 3. That's It
Open Claude Code in any project and use the commands:
```
/sitrep     — analyze the codebase
/mission    — start a new feature
/security   — run a security audit
/debug      — debug a bug
/deploy     — deployment checklist
```

---

## File Structure

```
delta-force-claude-code/
├── README.md                         ← This file
├── CLAUDE.md                         ← Root doctrine + project registry (configure this)
└── .claude/
    ├── agents/
    │   ├── intelligence.md           ← Recon Specialist
    │   ├── commander.md              ← Command Center Orchestrator
    │   ├── backend.md                ← Backend Engineering (any language)
    │   ├── frontend.md               ← UI Engineering (React/Next.js)
    │   ├── database.md               ← Data Architecture (any DB)
    │   ├── ai-specialist.md          ← AI/ML Integration (any provider)
    │   ├── sniper.md                 ← Precision Scope Enforcer
    │   ├── security.md               ← Application Security (OWASP)
    │   ├── qa-medic.md               ← Testing & Debugging (any framework)
    │   └── devops.md                 ← Infrastructure & Deployment
    └── commands/
        ├── commands.md               ← /sitrep, /review, /test, /debug, /deploy, /security
        └── mission.md                ← /mission
```

---

## Universal Coding Standards

All agents enforce these regardless of stack:

- Functions: **max 20 lines**
- Files: **max 200 lines** — split if exceeded
- Names: **intention-revealing** — no `x`, `temp`, `data`, `doStuff`
- Comments: explain **WHY** — code explains what
- Secrets: **never in source** — always `.env`
- Public functions: **always documented**
- Production bugs: **always get a test written first**

---

## Contributing

1. Fork the repository
2. Improve an agent's doctrine or add a new one
3. Keep examples generic — no project-specific references
4. Multi-language examples preferred over single-framework examples
5. Open a pull request

---

## License

MIT — use freely, modify for your team, contribute back improvements.

---

> *"The general who wins the battle makes many calculations before the battle is fought."*
> — Sun Tzu
