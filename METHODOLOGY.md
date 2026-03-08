# Proof of Production (PoP) — Architecture Decision Skill

**Version:** 1.0.0
**Author:** Samson Aligba
**Date:** March 8, 2026
**Classification:** Methodology Framework — Distributable
**License:** Proprietary — All Rights Reserved

---

> *"You've proven the concept. Now prove the production."*

---

## Table of Contents

1. [What Is Proof of Production?](#1-what-is-proof-of-production)
2. [The Problem This Solves](#2-the-problem-this-solves)
3. [The Mental Model: Five Layers of Production Truth](#3-the-mental-model-five-layers-of-production-truth)
4. [The PoP Process: Eight Phases](#4-the-pop-process-eight-phases)
5. [The PoP Score: Quantified Assessment](#5-the-pop-score-quantified-assessment)
6. [The PoP Decision Package: Output Artifacts](#6-the-pop-decision-package-output-artifacts)
7. [Phase Playbooks](#7-phase-playbooks)
8. [The PoP Checklist](#8-the-pop-checklist)
9. [Anti-Patterns & Failure Modes](#9-anti-patterns--failure-modes)
10. [Calibration Guide](#10-calibration-guide)
11. [AI Skill Instructions](#11-ai-skill-instructions)
12. [Glossary](#12-glossary)

---

## 1. What Is Proof of Production?

**Proof of Production (PoP)** is a structured methodology for evaluating whether a software platform is ready to serve real users, handle real money, and scale under real conditions — or whether a different path (stabilize, rebuild, pivot) is the better investment.

It is NOT a code review. It is NOT a security scan. It is NOT an architecture diagram exercise.

It is a **verification protocol** that answers one question:

> **"If we deploy this today, what happens to the first real user?"**

Most audits answer: *"The code is structured like X and uses pattern Y."*
PoP answers: *"The user clicks 'Book Now' and the system does... nothing. Because the payment webhook is blocked by auth middleware that requires a JWT, but Stripe doesn't send JWTs."*

The difference between those two answers is the difference between an audit report that sits in a drawer and a decision that saves a company.

### Who This Is For

| Audience | How They Use PoP |
|----------|-----------------|
| **Solutions Architects** | Execute the full 8-phase process to produce a Decision Package for leadership |
| **Product Managers** | Use the PoP Score and Gap Analysis to prioritize roadmap work |
| **Engineering Leads** | Use Phase 3 (Functional Verification) to build a remediation plan |
| **Founders / Executives** | Read the Decision Package to make an informed build/buy/rebuild decision |
| **Investors / Advisors** | Use the PoP Score as a due diligence input during technical evaluation |
| **AI Assistants** | Follow the AI Skill Instructions (§11) to execute PoP autonomously |

### When to Use PoP

- Before a **major architectural decision** (rewrite vs refactor, monolith vs microservices)
- Before a **business model pivot** (B2C to B2B2C, marketplace to SaaS)
- During **technical due diligence** (acquisition, investment, partnership)
- When **inheriting a codebase** (new CTO, new engineering lead, contractor handoff)
- When a product **"works in demo but not in production"**
- Before committing to a **timeline or roadmap** that depends on existing code

---

## 2. The Problem This Solves

### The Inspection Trap

Most technical assessments are **inspection audits** — they describe what exists:

- "The backend uses Rust with Actix-Web"
- "There are 422 unit tests"
- "The database schema has 42 migrations"
- "RBAC is implemented with three roles"

These statements are all true and all useless for the actual decision. They tell you what the code *is*, not what the code *does*. The gap between "code exists" and "code works" is where companies lose months of runway, miss market windows, and ship broken products to paying customers.

### The False Confidence Problem

Test suites, type systems, and architectural patterns create **false confidence**:

- "We have 422 tests" → but they test utility functions, not business logic
- "We use Rust" → type safety doesn't prevent logic bugs (a function that always returns zero is type-safe)
- "We have RBAC" → but the auth middleware is disabled in production configuration
- "We have 42 database migrations" → but the audit trail table has a column name mismatch and records zero entries

PoP cuts through this by **tracing actual user journeys through the code** and verifying that they produce correct results.

### The Missing Layer

```
Traditional Audit Depth vs PoP Depth

Traditional:  ████████░░░░░░░░░░░░  (Structure + Security)
PoP:          ████████████████████  (Structure + Security + Function + Path + Decision)
```

Most audits cover Layers 1-2. PoP covers all five layers (see §3). The missing layers — Functional Truth, Architectural Truth, and Decision Truth — are where the actual business value lives.

---

## 3. The Mental Model: Five Layers of Production Truth

```
┌─────────────────────────────────────────────────────────┐
│  LAYER 5: DECISION TRUTH                                │
│  Can leadership make an informed build/buy/rebuild       │
│  decision with quantified trade-offs?                    │
├─────────────────────────────────────────────────────────┤
│  LAYER 4: ARCHITECTURAL TRUTH                           │
│  Can this system evolve to meet the next business       │
│  requirement without a rewrite?                          │
├─────────────────────────────────────────────────────────┤
│  LAYER 3: FUNCTIONAL TRUTH                              │
│  Do the core user journeys actually produce correct      │
│  results end-to-end?                                     │
├─────────────────────────────────────────────────────────┤
│  LAYER 2: SECURITY TRUTH                                │
│  Is it safe to put real user data and real money          │
│  through this system?                                    │
├─────────────────────────────────────────────────────────┤
│  LAYER 1: STRUCTURAL TRUTH                              │
│  What exists? What languages, frameworks, services,      │
│  databases, and integration points are present?          │
└─────────────────────────────────────────────────────────┘
```

### Layer Dependency Rule

**Each layer depends on the layers below it.** You cannot assess architectural evolution (Layer 4) without knowing if the product works (Layer 3). You cannot determine if it's safe to scale (Layer 2) without knowing what exists (Layer 1). And you cannot make a decision (Layer 5) without all four lower layers.

**The critical insight:** Most "rewrite vs refactor" debates are unresolvable because neither side has Layer 3 data. Once you verify functional truth — and discover that the core product doesn't work — the debate resolves itself. The decision becomes obvious.

### Layer Definitions

| Layer | Question | Output | Common Failure |
|-------|----------|--------|----------------|
| **L1: Structural** | What exists? | Service inventory, tech stack map, dependency graph, LoC counts | Mistaking "exists" for "works" |
| **L2: Security** | Is it safe? | Vulnerability list, secrets audit, auth/authz review, data handling assessment | Checking configuration but not runtime behavior |
| **L3: Functional** | Does it work? | User journey verification, business logic trace, integration point validation | Trusting test counts instead of tracing real flows |
| **L4: Architectural** | Can it evolve? | Gap analysis, effort estimates, retrofit feasibility, isolation assessment | Assuming "good architecture" means "adaptable architecture" |
| **L5: Decision** | What should we do? | Path analysis, risk assessment, timeline comparison, recommendation with rationale | Presenting findings without a recommendation |

---

## 4. The PoP Process: Eight Phases

```
Phase 0          Phase 1          Phase 2          Phase 3
SCOPE &    ───▶  STRUCTURAL  ───▶  SECURITY   ───▶  FUNCTIONAL
INTAKE           INVENTORY        POSTURE          VERIFICATION
                 (Layer 1)        (Layer 2)        (Layer 3)
    │                                                  │
    │                                                  ▼
Phase 7          Phase 6          Phase 5          Phase 4
DECISION   ◀───  GAP         ◀───  SEMANTIC    ◀───  CROSS-
PACKAGE          ANALYSIS         AUTHORITY        REFERENCE
(Layer 5)        (Layer 4)        (Constraint       (Triangulate)
                                   System)
```

### Phase Overview

| Phase | Name | Duration (typical) | Layer | Key Output |
|-------|------|-------------------|-------|------------|
| 0 | Scope & Intake | 0.5–1 day | Pre-work | Context brief, repo access, existing docs |
| 1 | Structural Inventory | 1–2 days | L1 | Service inventory table, architecture map |
| 2 | Security Posture | 1–2 days | L2 | Vulnerability registry, secrets audit |
| 3 | Functional Verification | 2–3 days | L3 | User journey verification matrix, bug registry |
| 4 | Cross-Reference | 0.5–1 day | L3+ | Blind spot analysis, combined findings |
| 5 | Semantic Authority | 1–2 days | — | Constraint document (SAD/YAML) |
| 6 | Gap Analysis | 1–2 days | L4 | Requirements coverage matrix, effort estimates |
| 7 | Path Analysis & Decision Package | 1–2 days | L5 | Comparative analysis, recommendation, decision brief |

**Total typical engagement: 8–15 days** depending on codebase size and complexity.

---

## 5. The PoP Score: Quantified Assessment

### Service-Level Scoring (1–10)

Each service receives a **PoP Score** based on weighted criteria:

| Criterion | Weight | Description |
|-----------|--------|-------------|
| **Functional Correctness** | 30% | Do the core features produce correct results? |
| **Security Posture** | 25% | Are there critical vulnerabilities? Is data handled safely? |
| **Operational Readiness** | 15% | CI/CD, monitoring, logging, deployment automation |
| **Test Coverage Quality** | 15% | Do tests cover business logic (not just utilities)? |
| **Architecture Quality** | 15% | Patterns, modularity, extensibility, code organization |

### Score Interpretation

| PoP Score | Meaning | Action |
|-----------|---------|--------|
| 8–10 | **Production-Ready** — Ship with confidence | Monitor and iterate |
| 6–7 | **Production-Capable** — Works, needs hardening | Address P1/P2 items, then ship |
| 4–5 | **Demo-Ready** — Works in controlled conditions | Significant work before production |
| 2–3 | **Structurally Present** — Code exists, features don't work | Remediation or rebuild decision required |
| 0–1 | **Non-Functional** — Core user journeys fail | Rebuild recommended |

### Platform-Level Score

The **Platform PoP Score** is the weighted average of all service scores, normalized to a 5-point scale:

```
Platform PoP = (Σ service_score × service_weight) / (Σ service_weight) / 2
```

Service weights are assigned based on criticality to the core product (e.g., the booking engine is weighted higher than a batch ETL pipeline).

| Platform PoP | Meaning |
|-------------|---------|
| 4.0–5.0 | Production-ready platform |
| 3.0–3.9 | Production-capable with gaps |
| 2.0–2.9 | Significant remediation required |
| 1.0–1.9 | Core product non-functional |
| 0.0–0.9 | Platform is non-operational |

### Bug Classification

| Severity | Definition | SLA |
|----------|-----------|-----|
| **P0 — Critical** | Core user journey fails, security breach possible, data loss/corruption, financial calculation error | Must fix before production |
| **P1 — High** | Feature degraded, workaround exists, security hardening needed, incorrect but non-critical behavior | Fix within first sprint |
| **P2 — Medium** | Quality improvement, missing automation, incomplete feature, performance concern | Plan for next quarter |
| **P3 — Low** | Code quality, documentation, minor UX, optimization opportunity | Address opportunistically |

---

## 6. The PoP Decision Package: Output Artifacts

A complete PoP engagement produces a **Decision Package** — a set of artifacts designed to give leadership everything they need to make an informed technical decision.

### Required Artifacts

| # | Artifact | Purpose | Audience |
|---|----------|---------|----------|
| 1 | **Executive Brief & Readiness Report** | Detailed findings — per-service assessments, vulnerability registry, functional defects, remediation plan | Engineering leads, CTO |
| 2 | **Product Solution Recommendation** | Path analysis (e.g., stabilize vs rebuild), comparative matrix, timeline estimates, risk assessment, recommended path with rationale | Decision makers (CEO, CTO, investors) |
| 3 | **Semantic Authority Document** | Enforceable constraints derived from findings — every bug becomes a constraint for the next build | Engineering team (current or future) |

### Optional Artifacts (Produced When a Rebuild Is Recommended)

| # | Artifact | Purpose | Audience |
|---|----------|---------|----------|
| 4 | **Engineering Requirements Document** | Full technical specification for the recommended path — architecture, schema, API design, workplan | Engineering team |
| 5 | **Semantic Authority Summary** | Human-readable summary of constraints and trade-offs from the SAD | Product managers, stakeholders |
| 6 | **Entity Relationship Diagram** | Database schema design for the new build | Engineering team |

### Artifact Flow

```
┌───────────────────┐     ┌────────────────────────┐     ┌──────────────────────┐
│  Executive Brief  │────▶│  Product Solution       │────▶│  Engineering Req Doc │
│  & Readiness      │     │  Recommendation         │     │  (if rebuild)        │
│  Report           │     │                          │     │                      │
│  (Where we are)   │     │  (What we should do)     │     │  (How to do it)      │
└────────┬──────────┘     └──────────┬───────────────┘     └──────────────────────┘
         │                           │
         └───────────┬───────────────┘
                     ▼
         ┌───────────────────────┐
         │  Semantic Authority   │
         │  Document             │
         │  (Quality gates for   │
         │   whatever we build)  │
         └───────────────────────┘
```

---

## 7. Phase Playbooks

### Phase 0: Scope & Intake

**Duration:** 0.5–1 day
**Goal:** Understand the business context and gather all inputs before touching code.

**Activities:**

1. **Business context interview:**
   - What is the product? Who are the users?
   - What is the current business model? Is it changing?
   - What is the go-to-market timeline?
   - What decision is being made? (ship, pivot, rebuild, acquire?)

2. **Gather existing documentation:**
   - Architecture diagrams, API docs, data models
   - Previous audit reports, engineering handoff docs
   - Product roadmap, feature requirements
   - Incident reports, postmortems

3. **Secure repo access:**
   - Clone all repositories
   - Verify build instructions
   - Identify all data stores (databases, caches, queues, object stores)

4. **Define core user journeys:**
   - Identify 5–8 end-to-end flows that define the product
   - These become the verification targets for Phase 3
   - Examples: "User searches → selects → pays → receives confirmation"

**Output:** Context brief documenting business situation, decision being made, repos available, and core user journeys to verify.

---

### Phase 1: Structural Inventory

**Duration:** 1–2 days
**Goal:** Build a complete map of what exists. No judgments — just facts.

**Activities:**

1. **Enumerate services:**
   - Service name, language, framework, lines of code
   - Entry points (HTTP handlers, CLI commands, queue consumers)
   - Data stores (which databases, caches, queues does each service use?)

2. **Map dependencies:**
   - Internal service-to-service calls
   - External API integrations (payment providers, data sources, SaaS tools)
   - Shared libraries or common code

3. **Assess architecture patterns:**
   - Monolith vs microservices vs modular monolith
   - Framework consistency (one framework or many?)
   - Configuration management approach
   - Error handling patterns

4. **Count and categorize tests:**
   - Total test count per service
   - Unit vs integration vs e2e breakdown
   - Test-to-source ratio

5. **Check operational infrastructure:**
   - CI/CD pipelines (present or absent)
   - Deployment process (automated or manual)
   - Monitoring, logging, alerting
   - Environment management (dev, staging, production)

**Output:** Service inventory table with scores, architecture map, dependency graph.

**Quality Gate:** You should be able to answer: *"If I needed to deploy this today, what would I run and where would I run it?"* If you can't answer that, the structural inventory is incomplete.

---

### Phase 2: Security Posture

**Duration:** 1–2 days
**Goal:** Determine if it's safe to put real user data and real money through this system.

**Activities:**

1. **Secrets audit:**
   - Grep for hardcoded API keys, tokens, passwords, connection strings
   - Check environment variable usage (are secrets in code or in config?)
   - Review git history for committed secrets (they persist even after removal)
   - Check for .env files committed to repos

2. **Authentication review:**
   - JWT configuration (secret source, algorithm, expiry, fallback behavior)
   - Session management (storage, expiry, invalidation)
   - API key handling (hashed storage vs plaintext, rotation support)
   - Multi-factor authentication (if applicable)

3. **Authorization review:**
   - RBAC implementation (role definitions, permission checks)
   - Resource-level access control (can User A access User B's data?)
   - Middleware coverage (are all endpoints behind auth? Check for gaps)
   - Admin endpoint protection

4. **Data handling:**
   - PCI compliance (credit card data: stored? logged? transmitted in plaintext?)
   - PII handling (encryption at rest, data retention, GDPR considerations)
   - Input validation (SQL injection, XSS, command injection vectors)
   - Output sanitization (what's included in error messages, logs, API responses?)

5. **Network security:**
   - CORS configuration (wildcard? properly scoped?)
   - TLS/HTTPS enforcement
   - Rate limiting (configured? actually enforced?)
   - Webhook signature verification

**Output:** Vulnerability registry with severity classifications (P0–P3), remediation estimates.

**Quality Gate:** You should be able to answer: *"Would I enter my own credit card number into this system?"* If the answer is no, document why.

---

### Phase 3: Functional Verification

**Duration:** 2–3 days
**Goal:** Trace each core user journey through the code and verify it produces correct results. This is the phase that separates PoP from every other audit methodology.

**This is the hardest and most valuable phase.** It requires reading code as a product, not as engineering. You're not asking "is this well-written?" — you're asking "does this do what the user expects?"

**Activities:**

1. **Journey tracing:**
   For each core user journey identified in Phase 0:
   - Start at the HTTP handler / entry point
   - Follow the data through every function call, database query, and external API call
   - Verify each transformation produces the expected output
   - Check error handling at every step
   - Verify the response to the user is correct

2. **Business logic verification:**
   - Financial calculations: Are they correct? Do they handle edge cases (zero, negative, overflow)?
   - State machines: Do transitions follow the documented rules? Can you reach invalid states?
   - Data flow: Does data from step N actually arrive at step N+1? Are there mapping gaps?
   - Integration points: Do webhook handlers actually process the payload correctly?

3. **Test suite evaluation:**
   - Do existing tests cover the core user journeys, or just utility functions?
   - Are there tests that test the wrong thing (e.g., mocking away the logic being tested)?
   - What is the effective coverage of business logic (not just line coverage)?
   - Are there tests that pass but shouldn't (testing dead code, testing defaults)?

4. **Integration point verification:**
   - Payment webhook handlers: Can the payment provider actually reach them? (Auth middleware blocking?)
   - External API calls: Are responses parsed correctly? What happens on error?
   - Event handlers: Are events actually emitted and consumed?
   - SSE/WebSocket connections: Do they actually stream, or is it fake streaming?

5. **Data integrity checks:**
   - Audit trails: Do they actually record entries? (Check for column mismatches, silent errors)
   - Cache consistency: Are cache keys correctly scoped? Can stale data be served?
   - Transaction boundaries: Are multi-step operations atomic? What happens on partial failure?
   - Multi-tenancy: Is data properly scoped? Can Org A see Org B's data?

**Output:** User journey verification matrix (pass/fail per journey per step), functional bug registry.

**Quality Gate:** For each core user journey, you should be able to state either *"This journey works correctly end-to-end"* or *"This journey fails at step X because Y."* If you can't make either statement, the verification is incomplete.

---

### Phase 4: Cross-Reference & Triangulation

**Duration:** 0.5–1 day
**Goal:** Compare your findings with any existing reports to find blind spots in both.

**Activities:**

1. **Gather independent sources:**
   - Previous audit reports
   - Engineering handoff documents
   - Team retrospectives
   - Bug trackers and incident reports
   - Customer support tickets

2. **Cross-reference findings:**
   - What did they find that you missed?
   - What did you find that they missed?
   - Where do findings agree? (High confidence)
   - Where do findings disagree? (Investigate)

3. **Reconcile assessments:**
   - If previous audit said "5/10" and you found critical functional bugs, explain the discrepancy
   - Update your own assessments based on new information
   - Document the combined picture

**Output:** Blind spot analysis, reconciled severity assessments, combined bug registry.

**Quality Gate:** You should be able to explain *"Our assessment differs from [source] because..."* for any significant discrepancy.

---

### Phase 5: Semantic Authority Codification

**Duration:** 1–2 days
**Goal:** Convert every finding into an enforceable constraint for the next build (whether that's a fix or a rebuild).

**Activities:**

1. **Derive constraints from findings:**
   - Every P0 bug → a BLOCK-level constraint (system cannot ship without satisfying this)
   - Every P1 bug → a WARN-level constraint (system should satisfy this before production)
   - Pattern-level failures → architectural constraints

2. **Structure the authority document:**
   - Goal: What the system is supposed to do (1–2 sentences)
   - Constraints: Enforceable rules grouped by domain (security, financial, data, API, etc.)
   - Trade-offs: Explicit decisions with rationale (what we chose and why)
   - Non-goals: What we're deliberately not doing (prevents scope creep)
   - Drift policy: How to detect if the system drifts from these constraints

3. **Format for enforcement:**
   - Each constraint gets an ID (e.g., C-SEC-NO-SECRETS-IN-CODE-003)
   - Each constraint is testable (can be verified by code review, automated test, or linter)
   - Each constraint links back to the finding that motivated it

**Output:** Semantic Authority Document (YAML or Markdown), optionally with a human-readable summary.

**Quality Gate:** For each P0 finding, there should be a corresponding constraint. If a P0 finding has no constraint, the authority document is incomplete.

---

### Phase 6: Gap Analysis

**Duration:** 1–2 days
**Goal:** Map what exists to what's needed and quantify the distance.

**Activities:**

1. **Define target requirements:**
   - What does the product need to do in its next incarnation?
   - What does the business model require that doesn't exist?
   - What does the next paying customer expect?

2. **Map existing assets to requirements:**
   - For each requirement: what exists, what's missing, and how much effort to bridge
   - Categorize gaps: "feature addition" vs "architectural change" vs "missing entirely"

3. **Quantify coverage:**
   - By category (e.g., User Management: 80%, Core Product: 25%, Security: 0%)
   - Overall (e.g., 12 of 40 requirements covered = 30%)

4. **Assess the isolation problem:**
   - Do the existing services talk to each other? Is there shared auth?
   - If a multi-tenant layer exists in one service but not others, quantify the integration gap
   - Estimate the effort to bridge isolated components

**Output:** Requirements coverage matrix with effort estimates, gap summary table.

**Quality Gate:** Every requirement should be mapped to one of: ✅ Covered, ⚠️ Partially covered (with gap description), or ❌ Not covered.

---

### Phase 7: Path Analysis & Decision Package

**Duration:** 1–2 days
**Goal:** Define 2–3 viable paths forward, compare them systematically, and recommend one.

**Activities:**

1. **Define paths:**
   - Typically: Path A (Stabilize & extend existing), Path B (Greenfield rebuild), sometimes Path C (Hybrid)
   - For each path: description, timeline, advantages (table), disadvantages (table)

2. **Head-to-head comparison:**
   - Dimension-by-dimension table (time, cost, risk, team, etc.)
   - Each dimension gets a verdict

3. **Identify decisive factors:**
   - What makes this decision asymmetric? (Usually 2–4 factors)
   - These are the factors where one path is dramatically better, not marginally better

4. **Risk assessment:**
   - Per-path risk table (risk, likelihood, impact, mitigation)
   - Risk comparison summary

5. **Write the recommendation:**
   - Recommended path with weighted rationale
   - What carries forward (even if rebuilding, what knowledge/designs transfer?)
   - What this recommendation does NOT say (intellectual honesty)
   - Immediate actions (regardless of path chosen)
   - Decision deadline

**Output:** Product Solution Recommendation document.

**Quality Gate:** A non-technical executive should be able to read the recommendation and understand (a) what the options are, (b) which is recommended, (c) why, and (d) what happens next.

---

## 8. The PoP Checklist

### Pre-Engagement

- [ ] Business context documented (product, users, business model, decision being made)
- [ ] All repositories cloned and buildable
- [ ] Existing documentation gathered (audits, handoffs, roadmaps, postmortems)
- [ ] Core user journeys identified (5–8 end-to-end flows)
- [ ] Stakeholder expectations set (timeline, deliverables, decision format)

### Phase 1: Structural Inventory

- [ ] Every service enumerated (name, language, framework, LoC, data stores)
- [ ] Dependencies mapped (internal service calls, external APIs, shared libraries)
- [ ] Architecture patterns identified (monolith, microservices, framework consistency)
- [ ] Tests counted and categorized (unit, integration, e2e, test-to-source ratio)
- [ ] Operational infrastructure assessed (CI/CD, deployment, monitoring, logging)
- [ ] Service inventory table produced with initial scores

### Phase 2: Security Posture

- [ ] Secrets audit complete (code, config, git history, .env files)
- [ ] Authentication mechanisms reviewed (JWT config, session handling, API keys)
- [ ] Authorization patterns checked (RBAC, resource-level access, middleware gaps)
- [ ] Data handling assessed (PCI, PII, input validation, output sanitization)
- [ ] Network security reviewed (CORS, TLS, rate limiting, webhook verification)
- [ ] Vulnerability registry produced with severity classifications

### Phase 3: Functional Verification

- [ ] Each core user journey traced through code end-to-end
- [ ] Financial calculations verified for correctness and edge cases
- [ ] State machines validated (transitions, unreachable states, persistence)
- [ ] Integration points verified (webhooks can actually be reached, payloads parsed correctly)
- [ ] Test suite evaluated (business logic coverage vs utility coverage)
- [ ] Data integrity checked (audit trails, cache consistency, transaction boundaries)
- [ ] User journey verification matrix produced (pass/fail per journey per step)
- [ ] Functional bug registry produced

### Phase 4: Cross-Reference

- [ ] All existing reports/docs gathered and reviewed
- [ ] Findings compared (what they found that we missed, what we found that they missed)
- [ ] Discrepancies investigated and explained
- [ ] Assessments reconciled and updated
- [ ] Combined bug registry produced

### Phase 5: Semantic Authority

- [ ] Every P0 finding has a corresponding constraint
- [ ] Constraints grouped by domain (security, financial, data, API, performance)
- [ ] Trade-offs documented with rationale
- [ ] Non-goals defined (prevents scope creep)
- [ ] Drift policy defined
- [ ] Each constraint is testable/verifiable

### Phase 6: Gap Analysis

- [ ] Target requirements defined (next version, next customer, next business model)
- [ ] Every requirement mapped to: ✅ Covered, ⚠️ Partial, or ❌ Not covered
- [ ] Effort estimates per gap (days, not weeks — be specific)
- [ ] Gaps categorized (feature addition vs architectural change vs new)
- [ ] Isolation problems identified and quantified
- [ ] Coverage summary produced (X of Y requirements covered = Z%)

### Phase 7: Decision Package

- [ ] 2–3 viable paths defined with timelines, advantages, and disadvantages
- [ ] Head-to-head comparison table produced
- [ ] Decisive factors identified (asymmetric advantages, not marginal ones)
- [ ] Per-path risk assessment complete
- [ ] Recommendation stated with weighted rationale
- [ ] "What carries forward" section written (salvage value)
- [ ] "What this does NOT say" section written (intellectual honesty)
- [ ] Immediate actions listed (regardless of path)
- [ ] Decision deadline set
- [ ] A non-technical executive can read the recommendation and make a decision

### Post-Engagement

- [ ] All artifacts delivered and organized
- [ ] Artifact relationships documented (which document feeds which)
- [ ] Stakeholder walkthrough completed
- [ ] Decision timeline communicated

---

## 9. Anti-Patterns & Failure Modes

### Anti-Pattern 1: The Test Count Fallacy

**Symptom:** "The service has 400+ tests, so it's well-tested."
**Reality:** Test count is meaningless without test quality. A service can have hundreds of tests covering utility functions (string parsing, date formatting) while every core business logic path is untested.
**PoP Fix:** Phase 3 evaluates *what* tests cover, not *how many* tests exist. The question is: "If I break the core pricing calculation, does any test fail?"

### Anti-Pattern 2: The Architecture Admiration Trap

**Symptom:** "The code uses clean architecture with hexagonal ports and adapters — it must be production-ready."
**Reality:** Elegant architecture does not guarantee correct behavior. A beautifully abstracted provider plugin system is worthless if the plugin drops geographic coordinates from search results.
**PoP Fix:** Phase 3 traces data through the architecture to verify it arrives correctly, regardless of how clean the abstraction looks.

### Anti-Pattern 3: The Security-Only Audit

**Symptom:** "We ran a security scan and found 12 vulnerabilities. We'll fix those and ship."
**Reality:** Security is necessary but not sufficient. Fixing all 12 vulnerabilities doesn't help if the payment webhook can't actually process payments.
**PoP Fix:** PoP includes security (Phase 2) but doesn't stop there. Phase 3 catches the functional failures that security scans cannot detect.

### Anti-Pattern 4: The Sunk Cost Bias

**Symptom:** "We can't throw away 90K lines of code and 18 months of work."
**Reality:** The value of existing code is the *decisions* it embodies (schema design, domain knowledge, integration learnings), not the *implementation*. If a 3-day TypeScript rewrite can capture the same decisions, the implementation cost is sunk.
**PoP Fix:** Phase 7 explicitly separates "what carries forward" (knowledge, schemas, patterns) from "what must be preserved" (actual code). The salvage value is always knowledge, not lines of code.

### Anti-Pattern 5: The Missing Recommendation

**Symptom:** "Here are the findings. We leave the decision to the team."
**Reality:** A findings report without a recommendation is an abdication of the architect's role. The team hired you for your judgment, not just your observation skills.
**PoP Fix:** Phase 7 requires a recommendation with weighted rationale. The architect puts their credibility behind a specific path and explains why.

### Anti-Pattern 6: The Cherry-Pick Demo

**Symptom:** "Let me show you the three features that work great."
**Reality:** Demos are curated. Production is not. The features that work in a demo may represent 10% of the codebase while the other 90% fails silently.
**PoP Fix:** Phase 3 traces ALL core user journeys, not just the ones that demo well. The verification matrix shows pass/fail for every flow.

---

## 10. Calibration Guide

### How to Score Functional Correctness (30% of PoP Score)

| Score | Criteria |
|-------|----------|
| 9–10 | All core user journeys pass end-to-end. Edge cases handled. Error paths graceful. |
| 7–8 | Most journeys pass. 1–2 minor issues in non-critical paths. |
| 5–6 | Primary happy path works. Error handling incomplete. Some edge cases fail. |
| 3–4 | Some journeys work partially. Core calculations or state transitions have bugs. |
| 1–2 | Most journeys fail. Core business logic produces incorrect results. |
| 0 | No user journey completes successfully. |

### How to Score Security Posture (25% of PoP Score)

| Score | Criteria |
|-------|----------|
| 9–10 | No P0/P1 vulnerabilities. Secrets managed properly. Auth/authz comprehensive. Data handling meets compliance requirements. |
| 7–8 | No P0 vulnerabilities. 1–2 P1 items. Minor gaps in auth coverage. |
| 5–6 | 1–2 P0 vulnerabilities (fixable in days). Several P1 items. Auth exists but has gaps. |
| 3–4 | Multiple P0 vulnerabilities. Significant auth/authz gaps. Data handling concerns. |
| 1–2 | Critical secrets exposed. No auth on major endpoints. Sensitive data (cards, PII) stored insecurely. |
| 0 | System is actively dangerous to operate. |

### How to Score Operational Readiness (15% of PoP Score)

| Score | Criteria |
|-------|----------|
| 9–10 | Automated CI/CD. Monitoring and alerting. Automated scaling. Runbooks documented. |
| 7–8 | CI/CD present. Basic monitoring. Manual scaling but documented process. |
| 5–6 | CI present, CD manual. Some logging. No alerting. |
| 3–4 | No CI/CD. Manual deployment. Basic logging exists. |
| 1–2 | No CI/CD. No deployment process. No logging. |
| 0 | Cannot be deployed. |

### How to Score Test Quality (15% of PoP Score)

| Score | Criteria |
|-------|----------|
| 9–10 | Business logic comprehensively tested. Integration tests for critical paths. E2E tests for core journeys. |
| 7–8 | Most business logic tested. Some integration tests. Test failures accurately indicate regressions. |
| 5–6 | Moderate coverage. Tests exist but focus on utilities. Some false confidence. |
| 3–4 | Low coverage. Tests exist but don't cover business logic. Critical paths untested. |
| 1–2 | Minimal tests. No integration/e2e tests. Tests provide false confidence. |
| 0 | No tests or tests are all broken/skipped. |

### How to Score Architecture Quality (15% of PoP Score)

| Score | Criteria |
|-------|----------|
| 9–10 | Clear separation of concerns. Consistent patterns. Well-defined interfaces. Easy to extend. |
| 7–8 | Good patterns in most areas. Minor inconsistencies. Extension requires some refactoring. |
| 5–6 | Patterns exist but inconsistently applied. Extension is possible but risky. |
| 3–4 | Mixed patterns. Multiple frameworks. Extension requires significant work. |
| 1–2 | No consistent patterns. Tight coupling. Extension requires rewriting adjacent components. |
| 0 | Unmaintainable. No discernible architecture. |

---

## 11. AI Skill Instructions

This section provides instructions for AI assistants (Claude Code, GPT-4, etc.) to execute the PoP methodology autonomously.

### Activation

When a user asks you to perform a "Proof of Production" review, a "PoP audit", a "production readiness assessment", or any variation of "is this code ready to ship?", follow the PoP methodology.

### Execution Protocol

```
1. SCOPE (Phase 0)
   - Ask the user: What decision is being made?
   - Ask the user: What are the core user journeys (5-8 flows)?
   - Gather repo locations and any existing documentation.

2. INVENTORY (Phase 1)
   - Enumerate all services: ls each repo, count files, identify frameworks.
   - Read config files (Cargo.toml, package.json, go.mod, etc.)
   - Map entry points (HTTP handlers, CLI commands).
   - Read test directories. Count test files and test functions.
   - Produce: Service inventory table.

3. SECURITY (Phase 2)
   - Grep for hardcoded secrets (API keys, tokens, passwords, connection strings).
   - Review auth middleware and JWT configuration.
   - Check CORS configuration.
   - Look for raw sensitive data in logs or responses.
   - Produce: Vulnerability registry.

4. FUNCTIONAL VERIFICATION (Phase 3) — THE CRITICAL PHASE
   - For each core user journey:
     a. Find the HTTP handler / entry point.
     b. Read every function in the call chain.
     c. Verify each business logic calculation produces correct results.
     d. Check if database queries return the right data.
     e. Verify integration points (webhooks, external APIs) actually work.
     f. Check if tests cover the journey or just utilities.
   - Produce: Journey verification matrix (pass/fail), bug registry.

5. CROSS-REFERENCE (Phase 4)
   - If existing docs/reports provided, compare findings.
   - Document blind spots (what each source missed).
   - Produce: Reconciled assessment.

6. SEMANTIC AUTHORITY (Phase 5)
   - For each P0 bug, create a named constraint (C-DOMAIN-DESCRIPTION-NNN).
   - Group by domain (security, financial, data, API).
   - Document trade-offs and non-goals.
   - Produce: Constraint list (YAML or table format).

7. GAP ANALYSIS (Phase 6)
   - List target requirements (what the product needs to do next).
   - Map each requirement to existing code (covered/partial/missing).
   - Estimate effort per gap in days.
   - Produce: Coverage matrix.

8. DECISION PACKAGE (Phase 7)
   - Define Path A (stabilize/extend) and Path B (rebuild).
   - Create head-to-head comparison table.
   - Identify 2-4 decisive factors.
   - Write recommendation with rationale.
   - List what carries forward.
   - Produce: Decision brief.
```

### Key Behaviors

- **Be specific.** Don't say "the code has issues." Say "the `calculate_total_discount` function on line 147 of `pricing_engine.rs` always returns zero because `base_cost` is never initialized from `margin_config`."
- **Trace, don't scan.** Don't just look for patterns. Follow data through the system from HTTP request to database to response.
- **Score honestly.** A service with 400+ tests that don't cover business logic is 2/10, not 7/10.
- **Acknowledge strengths.** The methodology requires intellectual honesty in both directions. If a service has a well-designed schema, say so — then note that the schema doesn't help if the queries using it are wrong.
- **Recommend.** Always make a recommendation. Never end with "it depends" or "the team should decide." The team hired you for your judgment.

---

## 12. Glossary

| Term | Definition |
|------|-----------|
| **PoP** | Proof of Production — this methodology |
| **PoP Score** | Quantified readiness assessment (1–10 per service, 0–5 for platform) |
| **Decision Package** | The set of artifacts produced by a PoP engagement |
| **SAD** | Semantic Authority Document — enforceable constraint system derived from findings |
| **Production Truth** | Verified (not assumed) state of a system's readiness for real users and real money |
| **Functional Verification** | The process of tracing user journeys through code to verify correct behavior (Phase 3) |
| **Journey Tracing** | Following a user action from HTTP handler through business logic to database and back |
| **Isolation Problem** | When one service has multi-tenancy but others don't, creating a gap that can't be bridged by fixing either service alone |
| **False Confidence** | When metrics (test count, type safety, architecture diagrams) create an inaccurate impression of readiness |
| **Salvage Value** | The knowledge, schemas, and decisions from existing code that transfer to a new build — distinct from the code itself |
| **Decisive Factor** | A dimension where one path is dramatically (not marginally) better than the other — these resolve the decision |
| **The Inspection Trap** | The failure mode of describing what code *is* without verifying what code *does* |

---

## Appendix A: The PoP Origin Story

This methodology was developed during the architectural review of a travel technology platform — a multi-service, 90K-line codebase undergoing a B2C to B2B2C business model pivot.

The initial structural audit assessed the platform at 2.5/5 with 39 remediation items. A subsequent deep functional audit, cross-referenced with an independent engineering handoff report, revealed that the platform's core user journeys failed end-to-end. The revised assessment: 1.9/5 with 86 bugs (31 P0, 27 P1) and 67 remediation items.

The gap between "2.5/5 — needs work" and "1.9/5 — core product doesn't function" is the gap that PoP was designed to close. It was that experience — discovering that a codebase with 400+ tests, elegant architecture patterns, and a well-designed schema was fundamentally non-functional — that motivated formalizing the methodology.

Every phase, every checklist item, and every anti-pattern in this document was learned from that engagement.

---

*Proof of Production™ — Methodology Framework v1.0.0*
*© 2026 Samson Aligba. All rights reserved.*
