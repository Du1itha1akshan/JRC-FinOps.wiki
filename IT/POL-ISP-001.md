# Information Security Policy

**Document Code:** POL-ISP-001  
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

This Information Security Policy is the master policy for JRC Software's information security program. It establishes the framework by which JRC Software protects the confidentiality, integrity, and availability of its own information assets and those of its clients, including source code, business data, and personal data processed on clients' behalf.

## 2. Scope

This policy applies to all employees, contractors, interns, and third parties who access JRC Software systems, data, or facilities, across the Dehiwala (Sri Lanka) and Melbourne (Australia) offices, and to all cloud environments (AWS, Azure, GCP) and SaaS tools used to deliver client engagements. It sits above, and is supported by, the sub-policies listed in Section 6.

## 3. Information Security Objectives

- Protect client source code, credentials, and business data as strictly as JRC's own IP.
- Prevent unauthorised access, disclosure, alteration, or destruction of information.
- Ensure continuity of client-facing systems and internal operations.
- Meet applicable legal and contractual obligations, including the Australian Privacy Act 1988 and Sri Lanka's Personal Data Protection Act No. 9 of 2022.
- Build toward recognised frameworks (ISO/IEC 27001, SOC 2) as the company matures, even without formal certification today.

## 4. Roles and Responsibilities

### 4.1 Chief Technology Officer (CTO)

- Owns this policy and the overall information security program.
- Approves the annual security roadmap, budget, and risk acceptance decisions.
- Chairs quarterly security review meetings and reports risk posture to the CEO/Board.

### 4.2 IT / DevOps / Platform Engineering Leads

- Implement technical controls defined in the Cloud & Infrastructure Security Policy.
- Maintain the asset register, identity directory (Entra ID), and logging/monitoring tooling.
- Escalate control gaps and incidents to the CTO.

### 4.3 Engineering / Delivery Leads

- Ensure their teams follow the Secure Software Development Lifecycle Policy on every client engagement.
- Enforce access reviews for client environments and repositories under their ownership.

### 4.4 All Staff

- Complete security awareness training at onboarding and annually thereafter.
- Report suspected incidents to security@jrcsoftware.com (or the designated channel) within 1 hour of discovery.
- Comply with all sub-policies referenced in Section 6.

## 5. Policy Statements

1. Information assets must be classified and handled per the Data Classification, Handling & Privacy Policy.
2. Access to systems and client data is granted on a least-privilege, need-to-know basis via Microsoft Entra ID, per the Access Control & Identity Management Policy.
3. All cloud infrastructure must follow baseline configurations in the Cloud & Infrastructure Security Policy.
4. All software delivered to clients must follow the Secure Software Development Lifecycle Policy.
5. Security incidents must be managed per the Incident Response Plan, including client notification obligations where contractually required.
6. Third parties and sub-processors engaged by JRC are subject to the Vendor & Third-Party Risk Management Policy.
7. Non-compliance with this policy or its sub-policies may result in disciplinary action up to and including termination, and may be reported to affected clients where contractually required.

## 6. Related Documents (Policy Suite)

- POL-AUP-002 — Acceptable Use Policy
- POL-ACC-003 — Access Control & Identity Management Policy
- POL-DAT-004 — Data Classification, Handling & Privacy Policy
- POL-SDL-005 — Secure Software Development Lifecycle Policy
- POL-CLD-006 — Cloud & Infrastructure Security Policy
- POL-CHG-007 — Change & Vulnerability Management Policy
- POL-BCP-008 — Backup, Business Continuity & Disaster Recovery Policy
- POL-RWK-009 — Remote Work & Endpoint Security Policy
- POL-IRP-010 — Incident Response Plan
- POL-VEN-011 — Vendor & Third-Party Risk Management Policy
- POL-HRS-012 — HR Security & Security Awareness Policy

## 7. Review

This policy and its sub-policies are reviewed at least annually by the CTO, or sooner following a material change in business operations, technology stack, client contractual requirements, or the regulatory environment.
