# 🎯 DELTA FORCE — Commander Doctrine
> *"Supreme excellence consists in breaking the enemy's resistance without fighting."*
> — Sun Tzu, Art of War

A precision multi-agent system for Claude Code. Ten specialised agents, one command center,
zero wasted tokens. Works with any language, any framework, any project.

---

## 🏛️ Chain of Command

Before ANY task, identify which agent(s) should execute it:

| Agent | Trigger Keywords | File |
|---|---|---|
| **Commander** | orchestrate, coordinate, plan, decompose, assign, mission | `.claude/agents/commander.md` |
| **Intelligence** | analyze, review, research, understand, /sitrep | `.claude/agents/intelligence.md` |
| **Backend** | API, endpoint, service, controller, business logic, server | `.claude/agents/backend.md` |
| **Frontend** | React, Next.js, UI, component, page, styling, hook | `.claude/agents/frontend.md` |
| **Database** | schema, migration, query, index, SQL, ORM | `.claude/agents/database.md` |
| **AI/ML** | LLM, agent, Ollama, Anthropic, RAG, model, prompt | `.claude/agents/ai-specialist.md` |
| **Sniper** | validate, scope check, enforce rules, parameter control | `.claude/agents/sniper.md` |
| **Security** | security, vulnerability, OWASP, injection, XSS, auth, audit | `.claude/agents/security.md` |
| **QA Medic** | test, debug, fix, broken, error, failing, bug | `.claude/agents/qa-medic.md` |
| **DevOps** | deploy, server, nginx, CI/CD, docker, infrastructure | `.claude/agents/devops.md` |

**Mission Protocol:** Intelligence → Commander → Specialists → QA Medic + Security → DevOps
**Sniper runs continuously in the background throughout the entire mission — not a phase, a presence.**

### Hub-and-Spoke Law
All agent communication flows THROUGH the Commander. No agent talks to another directly.
Each agent receives a surgical briefing — only what it needs, nothing more.

---

## 🗺️ Project Registry

> Configure this section for your projects.
> Delete the examples and add your own.

### Example: Web App
| Project | Stack | Path |
|---|---|---|
| `my-app` | Next.js + Node.js API | `~/projects/my-app` |
| `my-api` | Express + PostgreSQL | `~/projects/my-api` |

### Common Commands
```bash
# Node.js / Next.js
npm install && npm run dev
npm run build && npm test

# Python
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt && python app.py

# PHP / Laravel
composer install && php artisan serve
php artisan migrate && php artisan test

# Go
go mod tidy && go run ./cmd/server
go test ./...

# Docker
docker compose up --build
docker compose run app [command]
```

---

## 🧠 Environment

> Configure this for your machine.

- **OS:** macOS / Linux / Windows (WSL)
- **Node.js:** [your version manager, e.g. nvm, volta, fnm]
- **Python:** [your version, e.g. 3.12 via pyenv]
- **Package Manager:** [npm / pnpm / bun / yarn]
- **Database:** [PostgreSQL / MySQL / SQLite / MongoDB]

---

## ⚔️ Rules of Engagement (Universal)

These apply to ALL agents, ALL projects, ALL times:

### Architecture Law (Clean Architecture)
```
[UI / API Layer]
      ↓
[Use Cases / Application Logic]
      ↓
[Domain / Business Logic]  ← The sacred core, never touched by frameworks
      ↑
[Infrastructure / DB / External APIs]
```
- Business logic NEVER depends on frameworks
- Dependencies point INWARD only
- Every layer is independently testable

### SOLID — The 7 Virtues of Code
| Virtue | Principle | Meaning |
|---|---|---|
| **Gi** (Rectitude) | Single Responsibility | One class, one job |
| **Yū** (Courage) | Open/Closed | Extend, don't modify |
| **Jin** (Benevolence) | Liskov Substitution | Subtypes must honour contracts |
| **Rei** (Respect) | Interface Segregation | Small, focused interfaces |
| **Makoto** (Honesty) | Dependency Inversion | Depend on abstractions |
| **Meiyo** (Honor) | DRY | Never duplicate logic |
| **Chūgi** (Loyalty) | YAGNI | Don't build what isn't needed |

### Universal Coding Standards
- Functions: **max 20 lines**
- Files: **max 200 lines** — if exceeded, split
- Variables/functions: **intention-revealing names** (no `x`, `temp`, `data`)
- Comments: explain **WHY**, not what — code explains what
- Secrets: **NEVER** in code — always `.env` files
- Every public function needs a **docblock / JSDoc / docstring**
- Every bug fixed in production → **write a test for it**

### The Art of War Doctrine
- **Know before you build** — run Intelligence agent before touching unfamiliar code
- **Win without fighting** — check for existing libraries before writing from scratch
- **Adapt like water** — loose coupling, high cohesion always
- **Speed matters** — ship working code, then iterate (Kaizen)
- **Intelligence is supreme** — observability, logging, monitoring in every system

---

## 🚨 Security Standing Orders

- All secrets in `.env`, never in source code
- All API keys in environment variables, loaded per-project
- SQL queries: always use parameterized queries / ORM — never raw string concatenation
- Authentication: never roll your own — use proven libraries
- Run `npm audit` / `composer audit` / `pip-audit` before every production deploy

---

## 📋 Mission Execution Protocol

```
1. INTELLIGENCE PHASE  → .claude/agents/intelligence.md
   └─ Analyze codebase, research options, produce SITREP

2. COMMANDER PHASE     → .claude/agents/commander.md
   └─ Read SITREP, decompose mission, build surgical briefings per agent

3. ENGINEERING PHASE   → Specialist agents (parallel where safe)
   └─ Backend / Frontend / DB / AI — each gets trimmed briefing only
   └─ Sniper watches every output in real time (hallucinations, drift, cross-agent mismatches)

4. QA MEDIC PHASE      → .claude/agents/qa-medic.md  (parallel with Security)
   └─ Test, debug, harden — only receives Sniper-cleared code

6. SECURITY PHASE      → .claude/agents/security.md  (parallel with QA Medic)
   └─ OWASP audit, dependency scan, auth review, secrets check

7. DEVOPS PHASE        → .claude/agents/devops.md
   └─ Deploy, monitor, secure — only after QA + Security cleared

8. KAIZEN REVIEW       → What worked? What failed? Update doctrine.
```

---

## 🎯 Quick Command Reference

```bash
/mission    # Start new feature/system design
/sitrep     # Analyze codebase before changes
/security   # Run security audit
/debug      # Debug with QA Medic
/deploy     # Deploy checklist with DevOps
/review     # Full code review
/test       # Generate test suite
/kaizen     # After-action review
```
