# Cloud & Infrastructure Security Policy

**Document Code:** POL-CLD-006  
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

This policy sets baseline security requirements for cloud environments (AWS, Azure, GCP) used by JRC Software to build, host, and operate solutions for itself and its clients.

## 2. Scope

Applies to all JRC-managed and client-delegated cloud accounts, subscriptions, and projects.

## 3. Account and Tenant Governance

- Cloud accounts are organised using a landing-zone/account-per-environment model (e.g. separate dev, staging, production) to contain blast radius.
- Root/owner-level credentials are protected with MFA, used only for break-glass scenarios, and not used for day-to-day administration.
- Federated sign-in via Microsoft Entra ID is used for cloud console access wherever the provider supports it, avoiding local IAM users where possible.
- Billing alerts and budgets are configured on every account to detect anomalous usage (supporting FinOps practice).

## 4. Network Security

- Production workloads are deployed in private subnets/VPCs with security groups and network ACLs restricting inbound traffic to required ports only.
- Administrative access (SSH/RDP) is via bastion host, VPN, or provider-native session manager — never directly exposed to the public internet.
- Web-facing services sit behind a WAF/CDN where the threat profile warrants it.

## 5. Data Protection in the Cloud

- Storage (S3/Blob/Cloud Storage) and databases encrypt data at rest by default; public bucket/container access is disabled unless explicitly required and reviewed.
- TLS is enforced for all data in transit between services and to end users.
- Client data residency requirements specified in contracts (e.g. Australia-only region) are enforced at the resource/region level.

## 6. Logging and Monitoring

- Cloud-native audit logging (CloudTrail, Azure Activity Log, Cloud Audit Logs) is enabled on all accounts and retained for a minimum of 12 months.
- Centralised alerting is configured for high-risk events: root/owner sign-in, IAM policy changes, security group changes, disabled logging.

## 7. Configuration and Patch Baseline

Cloud resources are provisioned from approved, hardened templates/images where practical. Vulnerability scanning and patching follow the Change & Vulnerability Management Policy.

## 8. Related Documents

- POL-SDL-005 — Secure Software Development Lifecycle Policy
- POL-CHG-007 — Change & Vulnerability Management Policy
- POL-BCP-008 — Backup, Business Continuity & Disaster Recovery Policy
