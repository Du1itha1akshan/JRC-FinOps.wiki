# Access Control & Identity Management Policy

**Document Code:** POL-ACC-003  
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

This policy governs how identities are provisioned, authenticated, authorised, and de-provisioned across JRC Software and client systems, to ensure access is granted strictly on a least-privilege, need-to-know basis.

## 2. Scope

Covers Microsoft Entra ID (Azure AD) as the primary identity provider, all SaaS applications federated to it, cloud provider consoles (AWS, Azure, GCP), source code repositories, and client-provided environments/VPNs.

## 3. Identity and Authentication

- Every staff member and contractor has a unique, individually attributable account in Microsoft Entra ID; shared or generic accounts are prohibited except for documented service accounts.
- Multi-factor authentication (MFA) is mandatory for all Entra ID accounts, all cloud provider consoles, and all VPN/remote access.
- Passwords must meet a minimum of 12 characters, and Conditional Access policies should favour passwordless/phishing-resistant methods (e.g. FIDO2, Authenticator app) over SMS where feasible.
- Conditional Access is configured to block legacy authentication and to require compliant, company-managed devices for access to core systems.

## 4. Authorisation and Least Privilege

- Access is assigned based on role (RBAC) and the specific client engagement a staff member is resourced to.
- Privileged access (Global Admin in Entra ID, cloud account root/owner roles, production database access) is restricted to named individuals, logged, and reviewed quarterly.
- Standing privileged access should be minimised in favour of just-in-time elevation (e.g. Entra Privileged Identity Management) where tooling supports it.
- Client environment access is scoped strictly to the engagement team and removed at engagement end or role change.

## 5. Joiners, Movers, Leavers (JML)

### 5.1 Joiners

- Access requests are approved by the hiring manager and provisioned by IT against a documented role-access matrix.
- New hires complete security awareness training before receiving access to client systems.

### 5.2 Movers

- Access is reviewed and adjusted within 5 business days of a role or engagement change; access no longer required is removed, not merely supplemented.

### 5.3 Leavers

- HR notifies IT of the last working day in advance; Entra ID account, VPN, and cloud/client access are disabled on the last working day (same-day for involuntary terminations).
- Company devices and access badges are returned; local admin credentials and API keys held by the leaver are rotated.

## 6. Access Reviews

IT, together with Engineering Leads, performs a quarterly access certification of privileged accounts, client environment access, and production system access, with findings reported to the CTO.

## 7. Related Documents

- POL-ISP-001 — Information Security Policy
- POL-CLD-006 — Cloud & Infrastructure Security Policy
- POL-HRS-012 — HR Security & Security Awareness Policy
