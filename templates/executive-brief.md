# [Platform Name] — Executive Brief & Readiness Report

**Date:** [Date]
**Prepared by:** [Author / Team]
**Classification:** Working Draft — Adapt for your context

---

## 1. Executive Summary

**[Platform Name]** is a [brief description of what the platform does, who it serves, and its core value proposition].

### Overall Verdict: **[Production-Ready / Production-Capable / Demo-Ready / NOT Production-Ready]**

[2-3 paragraph summary of key findings. What is the platform's actual state? What are the most critical issues? What is the gap between perception and reality?]

**Platform PoP Score: [X/5]**

**Estimated effort to reach production-ready state:** [X–Y weeks] with [team size/composition].

### Risk Summary

| Severity | Count | Description |
|----------|-------|-------------|
| **CRITICAL (P0)** | [N] | [Brief description of P0 categories] |
| **HIGH (P1)** | [N] | [Brief description of P1 categories] |
| **MEDIUM (P2)** | [N] | [Brief description of P2 categories] |
| **LOW (P3)** | [N] | [Brief description of P3 categories] |

---

## 2. Platform Overview

### What Is [Platform Name]?

[Description of the platform, its features, target users, and business model.]

### Architecture Summary

[High-level architecture description — monolith, microservices, serverless, etc.]

---

## 3. Architecture Map & Service Inventory

| Service | Language / Framework | PoP Score | Role | Lines of Code |
|---------|---------------------|-----------|------|---------------|
| **[Service A]** | [e.g., TypeScript / Next.js] | [X/10] | [What this service does] | [N]K |
| **[Service B]** | [e.g., Python / FastAPI] | [X/10] | [What this service does] | [N]K |
| **[Service C]** | [e.g., Go / Chi] | [X/10] | [What this service does] | [N]K |

---

## 4. Per-Service Assessment

### 4.1 [Service A] — PoP Score: [X/10]

**Summary:** [2-3 sentences on what this service does and its overall state.]

**Scoring Breakdown:**

| Criterion | Score | Notes |
|-----------|-------|-------|
| Functional Correctness (30%) | [X/10] | [Key findings] |
| Security Posture (25%) | [X/10] | [Key findings] |
| Operational Readiness (15%) | [X/10] | [Key findings] |
| Test Coverage Quality (15%) | [X/10] | [Key findings] |
| Architecture Quality (15%) | [X/10] | [Key findings] |

**Critical Bugs Found:**

| ID | Bug | File / Location | Impact | Severity |
|----|-----|-----------------|--------|----------|
| [S]-1 | [Description] | [file:line] | [Impact on users] | P0 |
| [S]-2 | [Description] | [file:line] | [Impact on users] | P0 |
| [S]-3 | [Description] | [file:line] | [Impact on users] | P1 |

[Repeat §4.X for each service]

---

## 5. Cross-Cutting Security Vulnerabilities

| ID | Vulnerability | Affected Services | Severity | Remediation |
|----|--------------|-------------------|----------|-------------|
| SEC-1 | [Description] | [Service A, Service B] | P0 | [Fix description] |
| SEC-2 | [Description] | [Service C] | P0 | [Fix description] |

---

## 6. Cross-Cutting Functional Defects

### 6.1 Core User Journey Failures

[For each core user journey identified in Phase 0, document whether it passes or fails end-to-end.]

| Journey | Status | Failure Point | Root Cause |
|---------|--------|--------------|------------|
| [User searches and finds results] | PASS / FAIL | [Step where it breaks] | [Why] |
| [User completes a purchase] | PASS / FAIL | [Step where it breaks] | [Why] |
| [User receives confirmation] | PASS / FAIL | [Step where it breaks] | [Why] |

---

## 7. Failure Modes & Reliability Risks

| Failure Mode | Likelihood | Impact | Current Mitigation |
|-------------|-----------|--------|-------------------|
| [Description] | High / Medium / Low | [Impact] | [None / Partial / Complete] |

---

## 8. Production Readiness Scorecard

| Dimension | Score | Status |
|-----------|-------|--------|
| Functional Correctness | [X/5] | [RED / YELLOW / GREEN] |
| Security | [X/5] | [RED / YELLOW / GREEN] |
| Reliability | [X/5] | [RED / YELLOW / GREEN] |
| Operability | [X/5] | [RED / YELLOW / GREEN] |
| Test Coverage | [X/5] | [RED / YELLOW / GREEN] |
| **Overall** | **[X/5]** | **[RED / YELLOW / GREEN]** |

---

## 9. Prioritized Remediation Plan

### P0 — Must Fix Before Production

| # | Item | Service | Effort | Owner |
|---|------|---------|--------|-------|
| 1 | [Description] | [Service] | [X days] | [Assignee] |
| 2 | [Description] | [Service] | [X days] | [Assignee] |

### P1 — Fix Within First Sprint

| # | Item | Service | Effort | Owner |
|---|------|---------|--------|-------|
| 1 | [Description] | [Service] | [X days] | [Assignee] |

### P2 — Plan for Next Quarter

| # | Item | Service | Effort |
|---|------|---------|--------|
| 1 | [Description] | [Service] | [X days] |

---

## 10. Strategic Recommendations

[2-3 high-level recommendations based on findings. This section bridges to the Product Solution Recommendation document if one is being produced.]

---

## 11. Conclusion

[Final summary — what is the honest assessment? What is the single most important thing leadership needs to understand?]

---

*Prepared using the [Proof of Production (PoP)](https://github.com/ai-native-pm-stack/proof-of-production) methodology.*
