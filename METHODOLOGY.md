# Risk Assessment Methodology

## 1. Scope & Organization Profile
* **Organization:** CloudPulse Analytics (Fictional 45-person remote-first B2B SaaS startup)
* **Technical Environment:** AWS cloud infrastructure (EC2, S3, RDS, IAM), GitHub source control, Google Workspace, Slack, and Stripe payment processing.
* **Objective:** Identify, evaluate, and prioritize technical, operational, and third-party information security risks, establishing clear treatment plans to bring residual exposure within organizational risk appetite.

---

## 2. Qualitative 5x5 Scoring Scales

### Likelihood Scale (1–5)
| Score | Rating | Definition |
| :---: | :--- | :--- |
| **1** | **Rare** | May occur only in exceptional circumstances (less than once in 5+ years); requires advanced insider privileges. |
| **2** | **Unlikely** | Could occur every 2–5 years; baseline preventive controls already reduce exposure. |
| **3** | **Possible** | Might occur within 1–2 years; represents a common industry attack pattern. |
| **4** | **Likely** | Expected to occur within 12 months; exposed attack surface or incomplete control coverage. |
| **5** | **Almost Certain** | Actively targeted in the wild or currently missing foundational safeguards. |

### Impact Scale (1–5)
| Score | Rating | Operational, Financial & Regulatory Impact |
| :---: | :--- | :--- |
| **1** | **Negligible** | Minor internal inconvenience; no customer impact or data exposure. |
| **2** | **Minor** | Brief non-critical disruption (< 2 hours); minimal financial or productivity loss. |
| **3** | **Moderate** | Service degradation (2–12 hours) or limited exposure of non-sensitive internal data. |
| **4** | **Major** | Customer PII exposure, regulatory notification triggered (e.g., DPDP/GDPR), or >24-hour outage. |
| **5** | **Catastrophic** | Full production breach, severe statutory penalties, prolonged downtime, or loss of customer trust. |

---

## 3. Risk Matrix & Risk Appetite Thresholds
Inherent and Residual Risk Scores are calculated as:
$$\text{Risk Score} = \text{Likelihood} \times \text{Impact}$$

| Score Range | Risk Level | Risk Appetite & Required Action SLA |
| :---: | :--- | :--- |
| **15 – 25** | **Critical** | **Unacceptable.** Immediate executive escalation; mandatory mitigation within **7–14 days**. |
| **10 – 14** | **High** | **Above Risk Appetite.** Formal remediation plan required within **30–60 days**. |
| **5 – 9** | **Medium** | **Tolerable Short-Term.** Schedule control implementation within **90 days**. |
| **1 – 4** | **Low** | **Within Risk Appetite.** Eligible for formal **Risk Acceptance** with annual review. |

---

## 4. Risk Treatment Options
* **Mitigate:** Implement technical, administrative, or physical controls to reduce Likelihood and/or Impact.
* **Accept:** Formally acknowledge a Low-level risk when the cost of mitigation exceeds potential business impact.
* **Transfer:** Shift financial or operational liability to a third party (e.g., cyber insurance, contractual SLAs, PCI-compliant payment processors).
* **Avoid:** Eliminate the risk entirely by discontinuing the high-risk system, feature, or business activity.
