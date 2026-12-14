# Cloud SaaS Information Security Risk Register

An end-to-end Governance, Risk, and Compliance (GRC) risk assessment built for **CloudPulse Analytics**, a fictional 45-person remote-first B2B SaaS startup operating on AWS, GitHub, Google Workspace, Slack, and Stripe.

## Project Objectives
* Establish a repeatable **5x5 Qualitative Risk Assessment Methodology** with defined Likelihood, Impact, and Risk Appetite thresholds.
* Identify **15 technical, operational, human, and third-party risks** across cloud infrastructure, endpoints, application security, and data governance.
* Map realistic technical and administrative controls to reduce **Inherent Risk** into acceptable **Residual Risk** tolerances.

---

## Executive Summary of Findings

| Risk Severity | Inherent Risk Count | Residual Risk Count (Post-Control) |
| :--- | :---: | :---: |
| **Critical (15–25)** | 4 | 0 |
| **High (10–14)** | 6 | 0 |
| **Medium (5–9)** | 4 | 6 |
| **Low (1–4)** | 1 | 9 |
| **Total Risks Assessed** | **15** | **15** |

### Top 3 Priority Risks & Immediate Actions (7–14 Day SLA)
1. **RSK-01 — Privileged Cloud IAM Exposure (Inherent: 20 / Critical → Residual: 8 / Medium):** Enforce MFA on all IAM accounts, lock the AWS root account, transition to least-privilege RBAC roles, and enable CloudTrail alerting.
2. **RSK-03 — Unpatched Web & Container Vulnerabilities (Inherent: 16 / Critical → Residual: 6 / Medium):** Implement weekly automated vulnerability scanning with a mandatory 7-day patch SLA for critical CVEs.
3. **RSK-04 — Remote Workforce Phishing & Credential Theft (Inherent: 16 / Critical → Residual: 6 / Medium):** Roll out phishing-resistant MFA, strict email authentication (`SPF/DKIM/DMARC`), DNS filtering, and recurring phishing simulations.

---

## Repository Structure
* [`METHODOLOGY.md`](./METHODOLOGY.md) — 5x5 Likelihood and Impact scoring scales, risk matrix, risk appetite thresholds, and treatment definitions.
* [`risk-register.csv`](./risk-register.csv) — Complete 15-item risk register detailing assets, threats/vulnerabilities, inherent/residual scores, control mappings, and risk owners.
