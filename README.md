# Proof of Production (PoP)

**A methodology for verifying whether software is ready to serve real users, handle real money, and survive real conditions.**

> *"You've proven the concept. Now prove the production."*

---

## The Problem

Most technical audits describe what code *is*. PoP verifies what code *does*.

A platform can have 400+ passing tests, elegant architecture, and a well-designed database schema — and still have a core business calculation that always returns zero, a payment system that blocks its own webhooks, and an AI assistant that can't remember conversations.

Traditional audits miss this because they stop at structure and security. PoP goes deeper.

---

## The Mental Model: Five Layers of Production Truth

```
+---------------------------------------------------------+
|  L5: DECISION TRUTH                                     |
|  What should we do? (Build, buy, rebuild, pivot?)       |
+---------------------------------------------------------+
|  L4: ARCHITECTURAL TRUTH                                |
|  Can this system evolve to meet the next requirement?   |
+---------------------------------------------------------+
|  L3: FUNCTIONAL TRUTH  <-- This is what most miss       |
|  Do the core user journeys actually work?               |
+---------------------------------------------------------+
|  L2: SECURITY TRUTH                                     |
|  Is it safe for real data and real money?                |
+---------------------------------------------------------+
|  L1: STRUCTURAL TRUTH                                   |
|  What exists? (Languages, services, dependencies)       |
+---------------------------------------------------------+
```

Most audits cover L1-L2 and stop. PoP covers all five layers. The key insight: **you can't make a good decision (L5) without knowing if the product works (L3).**

---

## The Process: Eight Phases

| Phase | Name | What It Answers |
|-------|------|----------------|
| 0 | **Scope & Intake** | What decision is being made? What are the core user journeys? |
| 1 | **Structural Inventory** | What exists? What languages, frameworks, services? |
| 2 | **Security Posture** | Is it safe for real users and real money? |
| 3 | **Functional Verification** | Do the core user journeys produce correct results? |
| 4 | **Cross-Reference** | What did other assessments miss? What did we miss? |
| 5 | **Semantic Authority** | What constraints must the next build satisfy? |
| 6 | **Gap Analysis** | What exists vs what's needed? How far apart? |
| 7 | **Decision Package** | What are the options? Which is best? Why? |

**Phase 3 is the differentiator.** Every audit does Phases 1-2. PoP continues to Functional Verification — tracing each core user journey through the code, line by line, to prove it produces correct results. This is slow and manual. It's also the only way to know if the product works.

---

## The PoP Score

Each service receives a **PoP Score** (1-10):

| Criterion | Weight |
|-----------|--------|
| Functional Correctness | 30% |
| Security Posture | 25% |
| Operational Readiness | 15% |
| Test Coverage Quality | 15% |
| Architecture Quality | 15% |

**Platform PoP Score** (0-5 scale):

| Score | Meaning |
|-------|---------|
| 4.0-5.0 | Production-ready |
| 3.0-3.9 | Production-capable with gaps |
| 2.0-2.9 | Significant remediation needed |
| 1.0-1.9 | Core product non-functional |
| 0.0-0.9 | Non-operational |

---

## Output: The Decision Package

A PoP engagement produces three core artifacts:

1. **Executive Brief & Readiness Report** — Per-service assessments, bug registry, remediation plan
2. **Product Solution Recommendation** — Path analysis, comparison, recommendation with rationale
3. **Semantic Authority Document** — Every finding converted to an enforceable constraint

Blank templates for all three are included in [`/templates`](./templates/).

---

## Install as a Claude Code Skill

PoP ships as a Claude Code slash command. After installation, run `/pop-audit` in any project to execute the full methodology.

### Option 1: Copy the command file

```bash
# From your project root
mkdir -p .claude/commands
curl -o .claude/commands/pop-audit.md \
  https://raw.githubusercontent.com/ai-native-pm-stack/proof-of-production/main/.claude/commands/pop-audit.md
```

### Option 2: Clone and symlink

```bash
git clone https://github.com/ai-native-pm-stack/proof-of-production.git ~/proof-of-production

# From any project
mkdir -p .claude/commands
ln -s ~/proof-of-production/.claude/commands/pop-audit.md .claude/commands/pop-audit.md
```

### Option 3: Global install (available in all projects)

```bash
mkdir -p ~/.claude/commands
curl -o ~/.claude/commands/pop-audit.md \
  https://raw.githubusercontent.com/ai-native-pm-stack/proof-of-production/main/.claude/commands/pop-audit.md
```

Then in any Claude Code session:

```
> /pop-audit
```

Claude will execute the full 8-phase PoP methodology against the current codebase.

---

## Repo Structure

```
proof-of-production/
+-- README.md                        <-- You are here
+-- METHODOLOGY.md                   <-- Full methodology (600+ lines)
|                                        Mental model, phase playbooks,
|                                        checklists, scoring, anti-patterns,
|                                        calibration guide, AI skill instructions
+-- .claude/
|   +-- commands/
|       +-- pop-audit.md             <-- Claude Code slash command
+-- templates/
|   +-- executive-brief.md           <-- Blank template: audit findings
|   +-- solution-recommendation.md   <-- Blank template: path analysis
|   +-- semantic-authority.yaml      <-- Blank template: constraint system
+-- LICENSE
```

---

## Who Should Use PoP

| Role | Use Case |
|------|----------|
| **Solutions Architects** | Execute full PoP engagements for clients |
| **Product Managers** | Use PoP Scores to prioritize and communicate technical reality |
| **CTOs / Engineering Leads** | Assess inherited codebases and pre-launch readiness |
| **Founders** | Make informed build/rebuild decisions for investors |
| **Due Diligence Teams** | Technical evaluation during acquisitions or investments |

---

## The PoP Manifesto

1. **Code that exists is not code that works.** Verify, don't assume.
2. **Tests that pass are not tests that matter.** Evaluate what they cover, not how many.
3. **Architecture that looks clean can still produce wrong results.** Trace the data, not the diagram.
4. **Security is necessary but not sufficient.** Zero vulnerabilities + zero working features = not production-ready.
5. **Salvage value is knowledge, not code.** Decisions transfer; implementations don't.
6. **Findings without a recommendation are an abdication.** Make the call.
7. **Intellectual honesty is non-negotiable.** Acknowledge strengths and weaknesses equally.
8. **The first real user is the final test.** If you can't trace their journey and prove it works, you haven't proven production.

---

## Why Now: The Post-AI Context

AI code generation makes functional verification *more* important, not less. Code is produced faster than humans can review it. Test generation tools create tests that pass but don't verify business intent. The ratio of "code that exists" to "code that's been verified" is growing.

**For architects building in the post-AI world:** your value is no longer in knowing *how* to build. AI builds. Your value is in knowing whether what was built actually works — and what to do when it doesn't. PoP codifies that judgment.

---

## License

See [LICENSE](./LICENSE).

## Contributing

Community contributions are welcome. See:

- [CONTRIBUTING.md](./CONTRIBUTING.md)
- [CODE_OF_CONDUCT.md](./CODE_OF_CONDUCT.md)
- [SECURITY.md](./SECURITY.md)

---

*Proof of Production — by [Samson Aligba](https://samsonaligba.com)*

*From Proof of Concept to Proof of Production — because shipping is the only metric that matters.*
