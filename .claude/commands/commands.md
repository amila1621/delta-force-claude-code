# /sitrep — Intelligence Situation Report
**Usage:** `/sitrep` or `/sitrep "path/to/module"`

Activate the Intelligence Agent. Analyze the specified path (or current directory if none given).

Run the Intelligence Gathering Protocol:
1. Map all key files and their responsibilities
2. Identify technical debt (TODOs, FIXMEs, HACKs)
3. Map data flows and dependencies
4. Check for security issues (hardcoded secrets, missing auth)
5. Identify missing tests

Output the full SITREP format from intelligence.md.

---

# /review — Code Review with Book Principles
**Usage:** `/review path/to/file.php` or `/review src/`

Activate QA Medic + Backend/Frontend agents (based on file type).

Review against ALL of these lenses:
1. **Clean Code** — naming, function length, clarity
2. **SOLID** — each principle checked explicitly
3. **Clean Architecture** — are layers respected?
4. **Security** — injection, auth, secrets, validation
5. **Performance** — N+1 queries, missing indexes, blocking operations
6. **Testability** — can this be unit tested? Is it tested?

Output:
```
## 🔍 CODE REVIEW: [filename]
### 🔴 Critical Issues
### 🟡 Warnings  
### 🟢 Suggestions
### ✅ What's Good
### 📊 SOLID Scorecard
```

---

# /clean — Apply Clean Code to a File
**Usage:** `/clean path/to/file.php`

Rewrite the specified file applying:
- Extract long functions into smaller named functions
- Rename variables and functions to intention-revealing names
- Remove dead code and commented-out code
- Extract magic numbers to named constants
- Simplify complex conditionals

Always show a before/after diff and explain each change.

---

# /test — Generate Test Suite
**Usage:** `/test path/to/Service.php` or `/test BookingService`

Activate QA Medic agent. Generate comprehensive tests:

For each **public method**, generate:
1. Happy path test
2. Edge case tests (empty, null, zero, max boundary)
3. Error/exception path tests
4. Integration test if the method touches external systems

Output ready-to-run test file with:
- Correct namespace and imports
- Descriptive test names
- Arrange/Act/Assert structure
- Factory usage for test data

---

# /debug — Debug with QA Medic
**Usage:** `/debug "payment service throws null pointer on line 47"`

Activate QA Medic triage protocol:
1. Reproduce the error (provide steps to reproduce)
2. Identify root cause (not just symptom)
3. Write a failing test that captures this bug
4. Provide the minimal fix
5. Check for similar issues in the codebase

Never just fix — always: TEST → FIX → VERIFY.

---

# /deploy — Deploy Checklist
**Usage:** `/deploy --env production` or `/deploy --env staging`

Activate DevOps agent. Run full deployment protocol:

**Pre-flight:**
- [ ] Tests passing? (`php artisan test` or `npm test`)
- [ ] Database backup created?
- [ ] `.env` production values verified?
- [ ] Dependencies installed? (`composer install --no-dev`)

**Deploy:**
- [ ] Pull latest code
- [ ] Run migrations
- [ ] Build assets
- [ ] Clear and rebuild caches
- [ ] Restart queue workers

**Post-flight:**
- [ ] Health check endpoint returns 200?
- [ ] Check logs for errors (10 min watch)
- [ ] Smoke test critical user flow

**Rollback plan:** if health check fails, revert with `git revert` and re-deploy.

---

# /security — Security Audit
**Usage:** `/security` or `/security path/to/module`

Activate Intelligence + DevOps agents in security mode. Scan for:

1. **Secrets in code** — API keys, passwords, tokens in source
2. **SQL Injection** — raw query concatenation
3. **XSS** — unescaped output in templates
4. **Authentication gaps** — unprotected routes
5. **Authorization gaps** — missing policy checks
6. **Exposed endpoints** — debug routes, admin without auth
7. **Dependency vulnerabilities** — `composer audit` / `npm audit`
8. **Sensitive data exposure** — logging PII, unencrypted storage

Output severity-sorted findings with fix instructions.

---

# /kaizen — After Action Review
**Usage:** `/kaizen` (run after completing a feature/mission)

Activate Commander for retrospective:

1. **What worked?** — patterns and approaches to keep
2. **What failed?** — mistakes and near-misses
3. **What was slow?** — process inefficiencies
4. **What was unclear?** — documentation/specification gaps
5. **Doctrine updates** — should any agent CLAUDE.md file be updated?

Output: numbered improvement actions + CLAUDE.md update suggestions.
