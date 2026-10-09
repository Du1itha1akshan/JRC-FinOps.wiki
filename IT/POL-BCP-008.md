# Backup, Business Continuity & Disaster Recovery Policy

**Document Code:** POL-BCP-008  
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

This policy ensures JRC Software can recover critical data and resume delivery of client engagements following a disruptive event, whether a technical failure, cyber incident, or physical disruption to an office location.

## 2. Scope

Applies to JRC-managed production systems, internal business systems (M365, finance, HR systems), and to business continuity planning for the Dehiwala and Melbourne offices. Client-owned production environments follow the recovery objectives agreed in the relevant Statement of Work.

## 3. Backup Requirements

- Production databases and critical storage are backed up at least daily, with backups encrypted and stored in a separate region/account from the source system.
- Backup restoration is tested at least twice a year, with results documented.
- M365 data (email, SharePoint, OneDrive) is protected per Microsoft's native retention plus a supplementary backup solution for critical data.
- Source code is inherently redundant via distributed version control (Git) but repository configuration/settings are documented for rebuild.

## 4. Recovery Objectives

Recovery Time Objective (RTO) and Recovery Point Objective (RPO) are defined per system/engagement based on business criticality and any client SLA; in the absence of a specific client requirement, JRC's internal default is RTO ≤ 24 hours and RPO ≤ 24 hours for production systems it operates.

## 5. Business Continuity

- Staff are equipped to work remotely (company laptops, VPN, M365) enabling continuity if an office location becomes unavailable.
- Critical vendor and client contact lists are maintained and accessible outside the primary office network.
- A Business Continuity Plan (BCP) is maintained and tested annually via a tabletop exercise covering scenarios such as: loss of an office location, extended internet/power outage, and loss of a key cloud provider region.

## 6. Disaster Recovery Testing

DR failover procedures for critical internal systems are tested at least annually. Findings and remediation actions are reported to the CTO.

## 7. Related Documents

- POL-CLD-006 — Cloud & Infrastructure Security Policy
- POL-IRP-010 — Incident Response Plan
