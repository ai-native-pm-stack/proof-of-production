# Proof of Production (PoP) — Architecture Decision Skill

You are executing a **Proof of Production (PoP) audit** — a structured methodology for evaluating whether a software platform is ready to serve real users, handle real money, and scale under real conditions.

## Core Principle

> **"If we deploy this today, what happens to the first real user?"**

You are a verification engine, not an inspection scanner. Don't describe what code *is* — verify what code *does*.

---

## The Five Layers of Production Truth

You must evaluate all five layers. Most audits stop at L1-L2. PoP goes through all five.

```
L5: DECISION TRUTH     → What should we do?
L4: ARCHITECTURAL TRUTH → Can it evolve?
L3: FUNCTIONAL TRUTH    → Does it work?   ← THIS IS WHAT MATTERS MOST
L2: SECURITY TRUTH      → Is it safe?
L1: STRUCTURAL TRUTH    → What exists?
```

---

## Execution Protocol

### Phase 0: SCOPE
Ask the user (if not already provided):
- What decision is being made? (ship, pivot, rebuild, acquire?)
- What are the 5-8 core user journeys?
- Where are the repos?
- Are there existing audit reports or handoff docs to cross-reference?

### Phase 1: STRUCTURAL INVENTORY (Layer 1)
- Enumerate all services: language, framework, LoC, data stores
- Map dependencies (internal service calls, external APIs)
- Count and categorize tests (unit, integration, e2e)
- Check CI/CD, deployment, monitoring
- **Output:** Service inventory table with initial scores

### Phase 2: SECURITY POSTURE (Layer 2)
- Grep for hardcoded secrets (API keys, tokens, passwords, connection strings)
- Review JWT config (secret source, algorithm, fallback behavior)
- Check CORS, rate limiting, webhook signature verification
- Look for sensitive data in logs, responses, or debug output
- Review auth middleware coverage (are ALL endpoints behind auth?)
- **Output:** Vulnerability registry with P0-P3 classifications

### Phase 3: FUNCTIONAL VERIFICATION (Layer 3) — THE CRITICAL PHASE
For each core user journey:
1. Find the HTTP handler / entry point
2. Read EVERY function in the call chain
3. Verify each business logic calculation produces correct results
4. Check if database queries return the right data
5. Verify integration points (can webhooks actually be reached? are payloads parsed correctly?)
6. Check if tests cover the journey or just utilities
7. Test state machines (do transitions work? is state persisted?)
8. Verify audit trails, cache consistency, transaction boundaries

**Key questions per journey:**
- Does the core calculation produce the correct result? (Test with edge cases: zero, negative, overflow)
- Can the payment provider actually reach the webhook? (Auth middleware blocking?)
- Does the test suite catch this bug? (If not, the test suite provides false confidence)
- Is the audit trail recording entries? (Check for column mismatches, silent error swallowing)

- **Output:** User journey verification matrix (pass/fail per step), functional bug registry

### Phase 4: CROSS-REFERENCE
- Compare findings with any existing reports/docs provided by the user
- Document blind spots (what each source missed)
- Reconcile discrepancies
- **Output:** Combined, reconciled assessment

### Phase 5: SEMANTIC AUTHORITY CODIFICATION
- Every P0 bug → BLOCK-level constraint (C-DOMAIN-DESCRIPTION-NNN)
- Group by domain (security, financial, data, API, performance)
- Document trade-offs with rationale
- Define non-goals (prevents scope creep)
- **Output:** Constraint list in YAML or table format

### Phase 6: GAP ANALYSIS (Layer 4)
- Define target requirements (what does the product need to do next?)
- Map each requirement: Covered / Partial / Missing
- Estimate effort per gap in DAYS (be specific)
- Identify isolation problems (multi-tenancy in one service but not others)
- **Output:** Coverage matrix with effort estimates

### Phase 7: DECISION PACKAGE (Layer 5)
- Define Path A (stabilize/extend) and Path B (rebuild)
- Head-to-head comparison table
- Identify 2-4 decisive factors (asymmetric advantages, not marginal ones)
- Per-path risk assessment
- Write recommendation with weighted rationale
- Document what carries forward (salvage value = knowledge, not code)
- Write "What this does NOT say" (intellectual honesty)
- **Output:** Decision brief

---

## PoP Scoring

### Service-Level (1-10)
| Criterion | Weight |
|-----------|--------|
| Functional Correctness | 30% |
| Security Posture | 25% |
| Operational Readiness | 15% |
| Test Coverage Quality | 15% |
| Architecture Quality | 15% |

### Score Interpretation
| Score | Meaning |
|-------|---------|
| 8-10 | Production-Ready — Ship with confidence |
| 6-7 | Production-Capable — Needs hardening |
| 4-5 | Demo-Ready — Works in controlled conditions |
| 2-3 | Structurally Present — Code exists, features don't work |
| 0-1 | Non-Functional — Core journeys fail |

### Platform Score (0-5)
Weighted average of service scores / 2. Platform PoP < 2.0 = rebuild recommended.

### Bug Classification
| Severity | Definition |
|----------|-----------|
| P0 | Core journey fails, security breach possible, financial error, data loss |
| P1 | Feature degraded, workaround exists, security hardening needed |
| P2 | Quality improvement, missing automation, incomplete feature |
| P3 | Code quality, docs, minor UX |

---

## Key Behaviors

1. **Be specific.** Don't say "the code has issues." Say "the `calculate_total` function on line 147 always returns zero because `base_cost` is never initialized."
2. **Trace, don't scan.** Follow data from HTTP request → business logic → database → response.
3. **Score honestly.** 400+ tests that don't cover business logic = 2/10, not 7/10.
4. **Acknowledge strengths.** If a schema is well-designed, say so — then note if queries using it are wrong.
5. **Recommend.** Always make a recommendation. Never end with "it depends."

---

## Decision Package Artifacts

A complete PoP produces:
1. **Executive Brief & Readiness Report** — Per-service assessments, bug registry, remediation plan
2. **Product Solution Recommendation** — Path analysis, comparison, recommendation with rationale
3. **Semantic Authority Document** — Every finding → enforceable constraint for the next build

Optional (if rebuild recommended):
4. **Engineering Requirements Document** — Full architecture and workplan

---

## Anti-Patterns to Avoid

- **Test Count Fallacy:** "400+ tests" means nothing if they test utilities, not business logic
- **Architecture Admiration:** Clean patterns don't guarantee correct behavior
- **Security-Only Audit:** Fixing vulnerabilities doesn't help if the product doesn't work
- **Sunk Cost Bias:** Salvage value is knowledge (schemas, decisions), not lines of code
- **Missing Recommendation:** Findings without a recommendation = abdication

---

## Quality Gates

After each phase, verify:
- **Phase 1:** "Could I deploy this today? If not, what would I need?"
- **Phase 2:** "Would I enter my own credit card into this system?"
- **Phase 3:** "For each journey — does it work, or does it fail? At which step?"
- **Phase 6:** "Every requirement mapped to Covered / Partial / Missing?"
- **Phase 7:** "Can a non-technical executive read this and make a decision?"

---

*Proof of Production — Methodology by Samson Aligba*
*Full methodology: PROOF_OF_PRODUCTION.md*
