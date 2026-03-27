# [Platform Name] — Product Solution Recommendation

**Date:** [Date]
**Prepared by:** [Author / Team]
**Classification:** Working Draft — Adapt for your context
**Status:** Final Recommendation
**Context:** [Brief description of what exercises informed this recommendation]

---

## 1. Purpose & Context

This document presents a recommendation on the technical path forward for [Platform Name], informed by:

1. **[Exercise 1]** — [Description of first exercise, e.g., code-level audit]. Findings documented in [link to Executive Brief].
2. **[Exercise 2]** — [Description of second exercise, e.g., product engineering sessions]. Output captured in [link to ERD or requirements doc].
3. **[Exercise 3 if applicable]** — [Description].

The question before the team: **[State the decision question clearly, e.g., "Given what we have and what we need to build, what is the fastest, safest path to a production-deployed platform?"]**

---

## 2. What We Have Today

### 2.1 Service Inventory

| Service | Language | PoP Score | Role |
|---------|----------|-----------|------|
| **[Service A]** | [Lang / Framework] | [X/10] | [Description] |
| **[Service B]** | [Lang / Framework] | [X/10] | [Description] |

**Platform PoP Score: [X/5]**

[Summary of critical findings — what actually works and what doesn't?]

### 2.2 What Actually Exists (Strengths)

[Table of genuine existing capabilities. Be honest about what's good.]

| Capability | Implementation | Quality |
|------------|---------------|---------|
| [Capability 1] | [How it's implemented] | [Solid / Functional / Partial] |

### 2.3 What Does NOT Exist (Gaps)

| Requirement | Status Across All Services |
|-------------|---------------------------|
| [Requirement 1] | [Present / Partial / Not present] |

### 2.4 The Isolation Problem (if applicable)

[Describe any architectural isolation between services — e.g., one service is multi-tenant but others are not.]

---

## 3. What We Need to Ship

[Describe the target product / MVP — what does the next paying customer need?]

### Phase 1 — [Phase Name] (Target: [X weeks])

| Deliverable | Description |
|-------------|-------------|
| [Feature 1] | [What it does] |
| [Feature 2] | [What it does] |

### Phase 2 — [Phase Name] (Target: [X weeks])

| Deliverable | Description |
|-------------|-------------|
| [Feature 3] | [What it does] |

---

## 4. Gap Analysis

### 4.1 Mapping Existing Assets to Requirements

| Requirement | Existing Asset | Gap | Effort to Bridge (Path A) |
|-------------|---------------|-----|--------------------------|
| [Requirement 1] | [What exists] | [What's missing] | [X days] |
| [Requirement 2] | [Nothing] | [Everything] | [X days] |

### 4.2 Gap Summary

| Category | Covered | New Work Needed | Coverage |
|----------|---------|-----------------|----------|
| [Category 1] | [X of Y] | [Y-X items] | [Z%] |
| **Overall** | **[X of Y]** | **[Y-X]** | **[Z%]** |

---

## 5. Path A: [Stabilize & Extend / Keep Existing]

### 5.1 Description

[What does this path involve?]

### 5.2 Timeline Estimate

| Phase | Work | Duration |
|-------|------|----------|
| [Phase 1] | [Description] | [X weeks] |
| [Phase 2] | [Description] | [X weeks] |
| **Total** | | **[X weeks]** |

### 5.3 Advantages

| # | Advantage |
|---|-----------|
| 1 | [Advantage with honest assessment of current state] |

### 5.4 Disadvantages

| # | Disadvantage |
|---|--------------|
| 1 | [Disadvantage with specific data from the audit] |

---

## 6. Path B: [Rebuild / Greenfield / Alternative]

### 6.1 Description

[What does this path involve?]

### 6.2 Timeline Estimate

| Phase | Work | Duration |
|-------|------|----------|
| [Phase 1] | [Description] | [X weeks] |
| **Total** | | **[X weeks]** |

### 6.3 Advantages

| # | Advantage |
|---|-----------|
| 1 | [Advantage] |

### 6.4 Disadvantages

| # | Disadvantage |
|---|--------------|
| 1 | [Disadvantage] |

---

## 7. Comparative Analysis

### 7.1 Head-to-Head

| Dimension | Path A | Path B | Verdict |
|-----------|--------|--------|---------|
| **Time to launch** | [X weeks] | [Y weeks] | **Path [X]** — [why] |
| **Security posture** | [Assessment] | [Assessment] | **Path [X]** — [why] |
| **Core functionality** | [Assessment] | [Assessment] | **Path [X]** — [why] |
| **Operational complexity** | [Assessment] | [Assessment] | **Path [X]** — [why] |
| **Team requirements** | [Assessment] | [Assessment] | **Path [X]** — [why] |
| **Risk of regression** | [Assessment] | [Assessment] | **Path [X]** — [why] |

### 7.2 The Decisive Factors

[Identify 2-4 factors that make the decision asymmetric — where one path is dramatically (not marginally) better.]

**Factor 1: [Name]**
[Explanation with specific data from the audit]

**Factor 2: [Name]**
[Explanation with specific data]

---

## 8. Risk Assessment

### 8.1 Path A Risks

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| [Risk] | High / Medium / Low | Critical / High / Medium | [Mitigation or lack thereof] |

### 8.2 Path B Risks

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| [Risk] | High / Medium / Low | Critical / High / Medium | [Mitigation] |

---

## 9. Recommendation

### Recommended Path: [A / B] — [Name]

[1-2 sentence summary of the recommendation.]

### Rationale (Ordered by Weight)

**1. [Most important reason]**
[Explanation]

**2. [Second reason]**
[Explanation]

### What This Recommendation Does NOT Say

- It does NOT say [common misinterpretation]
- It does NOT say [another common misinterpretation]

---

## 10. What Carries Forward

[Even if rebuilding, what knowledge, schemas, designs, and lessons transfer?]

| Source | Asset | Use in New Build |
|--------|-------|-----------------|
| [Service/Source] | [What carries forward] | [How it's used] |

---

## 11. Immediate Actions

| # | Action | Priority | Owner |
|---|--------|----------|-------|
| 1 | [Action regardless of path chosen] | P0 | [Owner] |

---

**Decision Required:** [State the decision clearly]

**Decision Makers:** [Who needs to decide]

**Decision Deadline:** [Date and rationale for deadline]

---

*Prepared using the [Proof of Production (PoP)](https://github.com/ai-native-pm-stack/proof-of-production) methodology.*
