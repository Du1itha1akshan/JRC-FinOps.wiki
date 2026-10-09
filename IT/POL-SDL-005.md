# Secure Software Development Lifecycle Policy

**Document Code:** POL-SDL-005  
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

This policy embeds security into JRC Software's software delivery lifecycle, consistent with our secure-by-design and DevSecOps positioning, and protects client source code and intellectual property throughout engagements.

## 2. Scope

Applies to all custom software, AI/ML, data engineering, and mobile app engagements delivered by JRC Software, across design, build, test, deployment, and support phases.

## 3. Source Code and Repository Management

- All code is stored in approved, access-controlled repositories (e.g. GitHub/GitLab/Azure Repos) with branch protection on main/release branches.
- Repository access follows least privilege and is scoped to the assigned engagement team.
- Commits and pull requests require at least one independent peer review before merge to a protected branch.
- Secrets, API keys, and credentials must never be committed to source control; a secrets manager (e.g. AWS Secrets Manager, Azure Key Vault) or vault must be used instead.
- Client repositories and code must not be cloned to personal devices or forked to personal accounts.

## 4. Secure Design and Coding

- Threat modelling is performed for new services and major architecture changes.
- Development follows OWASP secure coding guidelines applicable to the language/framework in use.
- Static Application Security Testing (SAST) and dependency/software-composition-analysis (SCA) scanning run in CI/CD pipelines; critical/high findings are remediated before release.
- Open-source and third-party components are vetted for licence compatibility and known vulnerabilities before adoption.

## 5. Testing and Quality Assurance

- Security-relevant test cases (authz, authn, input validation) are included in the QA/automation suite per the Quality Engineering practice.
- Dynamic Application Security Testing (DAST) or penetration testing is performed prior to production release for internet-facing applications, and at least annually thereafter.

## 6. CI/CD and Deployment

- Pipelines run under least-privilege service identities with no standing production credentials on developer workstations.
- Infrastructure-as-code is used for environment provisioning where feasible, and reviewed like application code.
- Production deployments follow the Change & Vulnerability Management Policy approval process.

## 7. Client IP and Confidentiality

Client source code, designs, and data remain the confidential property of the client per the governing contract. Engagement teams must not reuse client-specific code, credentials, or proprietary algorithms on other engagements without explicit written client consent.

## 8. Related Documents

- POL-ACC-003 — Access Control & Identity Management Policy
- POL-CLD-006 — Cloud & Infrastructure Security Policy
- POL-CHG-007 — Change & Vulnerability Management Policy
