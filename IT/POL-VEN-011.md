# Vendor & Third-Party Risk Management Policy

**Document Code:** POL-VEN-011  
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

This policy ensures third-party vendors, SaaS tools, and sub-processors engaged by JRC Software meet an appropriate security and privacy standard before handling JRC or client data.

## 2. Scope

Applies to all vendors, cloud providers, SaaS tools, contractors, and sub-processors used in delivering JRC Software's services, including AI/LLM tools used in engineering workflows.

## 3. Vendor Onboarding

- New vendors handling Confidential or Restricted data are risk-assessed before onboarding: security certifications (SOC 2/ISO 27001), data hosting location, sub-processor list, and breach history are reviewed.
- A Data Processing Agreement (DPA) is executed with any vendor processing personal data on JRC's or a client's behalf.
- AI/LLM tools are only approved for use with Confidential/Restricted data where the provider contractually commits not to train models on submitted data and meets JRC's data-handling requirements.

## 4. Ongoing Management

- Critical vendors (those with access to production systems or Restricted data) are reviewed annually for continued compliance.
- Vendor access is provisioned per the Access Control & Identity Management Policy and removed promptly at contract end.
- Vendor security incidents affecting JRC or client data are managed under the Incident Response Plan.

## 5. Client Sub-Processor Transparency

Where JRC acts as a processor for a client, an up-to-date list of sub-processors (cloud providers, SaaS tools with data access) is maintained and made available to the client on request, consistent with the governing contract.

## 6. Related Documents

- POL-DAT-004 — Data Classification, Handling & Privacy Policy
- POL-IRP-010 — Incident Response Plan
