# Change & Vulnerability Management Policy

**Document Code:** POL-CHG-007  
**Version:** 1.0  |  **Effective Date:** 2026-07-23  |  **Owner:** Chinthaka Dissanayake, Chief Technology Officer (CTO)  
**Classification:** Internal – Confidential

## Document Control

| Version | Date | Author | Description of Changes |
|---|---|---|---|
| 1.0 | 2026-07-23 | CTO Office | Initial issue |

## Approval

| Role | Name | Approval Date |
|---|---|---|
| Chief Technology Officer | Chinthaka Dissanayake | |
| Chief Executive Officer | | |

[← Back to IT](Policies-&-Standards) · [Home](Home)

---
## 1. Purpose

This policy ensures that changes to production systems and identified vulnerabilities are managed through a controlled, risk-based process, minimising the risk of unplanned outages or exploitable weaknesses.

## 2. Scope

Applies to all changes to production infrastructure, application code, and configuration for both internal JRC systems and client-delivered solutions under active support.

## 3. Change Management

### 3.1 Change Categories

- Standard change — pre-approved, low-risk, repeatable (e.g. routine dependency patch via CI/CD).
- Normal change — requires review and approval before deployment (e.g. new feature release, infra change).
- Emergency change — required to resolve an active incident; implemented immediately with approval obtained retrospectively within 24 hours.

### 3.2 Process

- All normal and emergency changes are recorded (ticket/PR) with a description, risk assessment, rollback plan, and approver.
- Production changes require sign-off from the Engineering/Delivery Lead (or CTO for infrastructure-wide changes).
- Changes are tested in a non-production environment before promotion, where feasible.
- A post-implementation review is performed for changes that cause a production incident.

## 4. Vulnerability Management

- Automated dependency and container image scanning runs in CI/CD pipelines and against production infrastructure at least weekly.
- Critical vulnerabilities are remediated within 7 days, High within 30 days, Medium within 90 days, based on discovery date.
- Operating systems and endpoint software are patched via managed update policies (e.g. Intune) within the same SLA windows.
- External penetration testing or vulnerability assessment is performed at least annually for internet-facing production systems.

## 5. Exceptions

Where remediation within SLA is not feasible (e.g. vendor patch unavailable), the CTO approves a documented risk acceptance with compensating controls and a review date.

## 6. Related Documents

- POL-SDL-005 — Secure Software Development Lifecycle Policy
- POL-CLD-006 — Cloud & Infrastructure Security Policy
- POL-IRP-010 — Incident Response Plan
