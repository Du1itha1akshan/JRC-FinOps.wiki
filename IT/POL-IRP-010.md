# Incident Response Plan

**Document Code:** POL-IRP-010  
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

This plan defines how JRC Software detects, responds to, and recovers from information security incidents, minimising impact to the business and to clients, and meeting contractual and regulatory notification obligations.

## 2. Scope

Applies to any suspected or confirmed security incident affecting JRC Software systems, accounts, or data — including client source code, business data, or personal data processed on a client's behalf.

## 3. Incident Severity Classification

- SEV-1 (Critical) — confirmed data breach involving client/Restricted data, ransomware, or complete loss of a production system.
- SEV-2 (High) — suspected unauthorised access, malware on a production system, compromised credentials with privileged access.
- SEV-3 (Moderate) — phishing click-through without confirmed compromise, isolated malware on a single endpoint, policy violation with limited exposure.
- SEV-4 (Low) — suspicious activity requiring investigation with no confirmed impact.

## 4. Incident Response Team

- Incident Commander: CTO (or delegate).
- Technical Lead: relevant Engineering/DevOps Lead for the affected system.
- Communications Lead: designated by the CTO for client and internal communications.
- Legal/HR support: engaged for incidents involving personal data breaches or staff misconduct.

## 5. Response Process

### 5.1 Identify & Report

Any staff member who suspects an incident reports it immediately via the designated channel. All reports are logged with timestamp and initial details.

### 5.2 Triage & Contain

- Incident Commander assigns severity within 30 minutes of report for SEV-1/SEV-2.
- Containment actions (isolate host, revoke credentials, disable account) are taken immediately to limit spread.
- Evidence (logs, memory/disk images where relevant) is preserved before remediation destroys it.

### 5.3 Eradicate & Recover

- Root cause is identified and the vulnerability/malware/access is removed.
- Systems are restored from clean backups or rebuilt images per the Backup, BC & DR Policy.
- Affected credentials and keys are rotated.

### 5.4 Notify

- Clients are notified of incidents affecting their data or systems per the timelines in the governing contract/DPA (absent a specific contractual timeline, notification target is within 24–72 hours of confirmation).
- Regulatory notification (e.g. under the Australian Notifiable Data Breaches scheme, or Sri Lanka's PDPA) is assessed by the CTO with legal counsel for every confirmed personal-data breach.

### 5.5 Post-Incident Review

A post-incident review is conducted within 10 business days of resolution for SEV-1/SEV-2 incidents, documenting root cause, timeline, and corrective actions, reported to the CTO.

## 6. Related Documents

- POL-ISP-001 — Information Security Policy
- POL-DAT-004 — Data Classification, Handling & Privacy Policy
- POL-BCP-008 — Backup, Business Continuity & Disaster Recovery Policy
