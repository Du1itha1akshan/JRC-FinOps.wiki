# Remote Work & Endpoint Security Policy

**Document Code:** POL-RWK-009  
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

This policy sets security requirements for company-issued endpoints and for staff working in a hybrid model (office and remote) across JRC Software's Dehiwala and Melbourne locations.

## 2. Scope

Applies to all company-issued laptops and mobile devices. JRC operates a company-issued-device-only model: personal devices (BYOD) may not access company email, client systems, or source code.

## 3. Endpoint Security Baseline

- All company laptops are enrolled in mobile device management (e.g. Microsoft Intune) prior to issue, enforcing disk encryption (BitLocker/FileVault), a locked screen timeout, and up-to-date OS patching.
- Endpoint detection and response (EDR) / anti-malware is installed and centrally monitored on all company devices.
- Local administrator rights are restricted; software installation outside the approved catalogue requires IT approval.
- Devices must connect via company VPN or Zero Trust access when accessing internal or client production systems from outside the office network.

## 4. Remote Work Requirements

- Staff working remotely must use a private, password-protected network connection; use of unsecured public Wi-Fi for client work is prohibited without VPN.
- Screens must be positioned and secured to prevent shoulder-surfing of confidential/client data in shared or public spaces.
- Printed material containing Confidential or Restricted data must not be taken to or produced in non-office locations without a documented business need and secure disposal plan.

## 5. Physical Security (Offices)

- Office access to the Dehiwala and Melbourne sites is controlled by badge/access-card, with visitor sign-in and escort.
- Server/network equipment rooms, where present, are locked and access-logged.
- Clean-desk practice is expected for any printed Confidential/Restricted material at the end of each working day.

## 6. Loss or Theft

Loss or theft of a company device must be reported to IT immediately so the device can be remotely locked/wiped and associated credentials rotated.

## 7. Related Documents

- POL-AUP-002 — Acceptable Use Policy
- POL-ACC-003 — Access Control & Identity Management Policy
