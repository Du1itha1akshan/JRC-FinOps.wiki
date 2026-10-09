# Data Classification, Handling & Privacy Policy

**Document Code:** POL-DAT-004  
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

This policy defines how JRC Software classifies, handles, retains, and disposes of information, including client source code, business data, and personal data (PII) encountered while delivering software, data, and cloud engineering services.

## 2. Scope

Applies to all information created, received, or processed by JRC Software, whether stored in company systems, client-provided environments, or third-party SaaS tools.

## 3. Classification Levels

- Public — approved for external release (marketing material, published job ads).
- Internal — general business information not intended for external release (internal wikis, non-sensitive project plans).
- Confidential — client source code, architecture documents, credentials, contracts, financial data; access restricted to those with a business need.
- Restricted — personal data (PII) such as client-tenant or customer records processed on behalf of clients, and any data subject to specific regulatory or contractual protection; access restricted, encrypted, and logged.

## 4. Handling Requirements by Classification

### 4.1 Confidential and Restricted data

- Must be encrypted in transit (TLS 1.2+) and at rest (AES-256 or provider-equivalent).
- Must not be stored on personal devices, personal cloud storage, or transmitted via personal email/messaging apps.
- Must not be pasted into public or non-approved AI/LLM tools.
- Access is logged and limited to individuals named on the relevant engagement.

### 4.2 Personal Data (PII)

- Processed only for the purpose defined in the applicable client contract or Data Processing Agreement (DPA).
- Not copied outside the environment/region specified by the client without written authorisation.
- Subject-access, correction, and deletion requests received by JRC staff are forwarded to the CTO and the client's designated contact within 2 business days.

## 5. Retention and Disposal

- Client data is retained only for the duration specified in the applicable contract, and securely deleted or returned at engagement end per the contract terms.
- Internal business records (HR, finance, contracts) are retained per statutory requirements in Sri Lanka and Australia respectively.
- Media and devices are securely wiped (or destroyed, if end-of-life) before disposal or re-issue, using a documented sanitisation method.

## 6. Privacy Compliance

Where JRC processes personal data on behalf of Australian clients, it does so consistently with the Australian Privacy Principles (Privacy Act 1988). Where JRC processes personal data of Sri Lankan data subjects, it does so consistently with the Personal Data Protection Act No. 9 of 2022. Client-specific privacy or data-residency requirements set out in the contract or Statement of Work take precedence over this general policy.

## 7. Data Breach Handling

Any suspected loss, theft, or unauthorised disclosure of Confidential or Restricted data is treated as a security incident and managed under the Incident Response Plan, including timely notification to affected clients per contractual and regulatory obligations.
