# Workflow: Approval & Risk — Vendor Onboarding (BankOps Copilot)

---

## 1. Purpose

Defines how the system determines:

- Risk score (0–100) and risk band (`LOW / MEDIUM / HIGH`)
- Required review types (Compliance / InfoSec / Procurement)
- Approval chain rules (thresholds + risk + data access)
- Mandatory evidence checklist per band and category

---

## 2. Inputs to Risk Scoring

Risk scoring uses **structured case fields only** — no free-text guessing.

| Field | Values |
|---|---|
| `vendor_country` | string |
| `category` | `IT \| Consulting \| Logistics \| ...` |
| `data_access_level` | `NONE \| INTERNAL \| CUSTOMER_PII` |
| `criticality` | `LOW \| MEDIUM \| HIGH` |
| `service_type` | `outsourced ops \| software \| consulting \| ...` |
| `contract_value_estimate` | number (optional) |
| `uses_subcontractors` | `YES \| NO` |
| `connects_to_bank_network` | `YES \| NO` |
| `stores_bank_data_outside_uae` | `YES \| NO` |
| `security_certifications` | `NONE \| ISO27001 \| SOC2 \| OTHER` |

---

## 3. Risk Score Model (0–100)

Start with `risk_score = 0` and add/subtract points per factor.

### 3.1 Scoring Factors

**A) Data Access Level**

| Value | Points |
|---|---|
| `NONE` | +0 |
| `INTERNAL` | +20 |
| `CUSTOMER_PII` | +40 |

**B) Criticality**

| Value | Points |
|---|---|
| `LOW` | +5 |
| `MEDIUM` | +15 |
| `HIGH` | +30 |

**C) Category**

| Value | Points |
|---|---|
| IT / SaaS / Cloud | +20 |
| Consulting | +10 |
| Logistics | +5 |
| Facilities | +5 |

**D) Network Connectivity**

| Condition | Points |
|---|---|
| `connects_to_bank_network = YES` | +15 |

**E) Data Residency**

| Condition | Points |
|---|---|
| `stores_bank_data_outside_uae = YES` | +20 |

**F) Subcontractors**

| Condition | Points |
|---|---|
| `uses_subcontractors = YES` | +10 |

**G) Certifications**

| Value | Points |
|---|---|
| `ISO27001` or `SOC2` | −10 |
| `NONE` | +0 |

### 3.2 Clamp Rule

- If `score < 0` → set to `0`
- If `score > 100` → set to `100`

---

## 4. Risk Bands

| Band | Score Range |
|---|---|
| `LOW` | 0 – 29 |
| `MEDIUM` | 30 – 69 |
| `HIGH` | 70 – 100 |

---

## 5. Dynamic Reviews Required

Computed at submission time and stored in `required_reviews`.

### 5.1 Review Type Definitions

| Review | Scope |
|---|---|
| `COMPLIANCE` | Policy + regulatory + third-party risk checks |
| `INFOSEC` | Security questionnaire + network/data controls |
| `PROCUREMENT` | Commercial checks (contract, pricing, vendor master setup) |

### 5.2 Review Rules

**COMPLIANCE required if:**
- `risk_band` is `MEDIUM` or `HIGH`, OR
- `vendor_country` is flagged high-risk, OR
- `uses_subcontractors = YES`

**INFOSEC required if:**
- `data_access_level` is `INTERNAL` or `CUSTOMER_PII`, OR
- `connects_to_bank_network = YES`, OR
- `category` is IT / SaaS / Cloud

**PROCUREMENT required if:**
- `contract_value_estimate` exists and is `> 0`, OR
- any contract document is required (NDA / MSA)

---

## 6. Approval Chain Rules

### 6.1 Approver Roles

| Role | Description |
|---|---|
| `Approver_Level_1` | Business manager |
| `Approver_Level_2` | Department head |
| `Approver_Risk` | Risk / compliance head |
| `Approver_InfoSec` | CISO delegate |

### 6.2 Approval Rules

**Always required:**
- `Approver_Level_1` for all cases

**Add `Approver_Level_2` if:**
- `risk_band` is `MEDIUM` or `HIGH`, OR
- `criticality` is `HIGH`

**Add `Approver_Risk` if:**
- `risk_band` is `HIGH`, OR
- `data_access_level = CUSTOMER_PII`

**Add `Approver_InfoSec` if:**
- `connects_to_bank_network = YES`, OR
- `category` is IT / SaaS / Cloud and `data_access_level != NONE`

### 6.3 Segregation of Duties (SoD)

- Case owner **cannot** approve their own case.
- A reviewer **cannot** be the final approver (optional but strongly recommended).
- Approval action requires permission `case:approve`.

---

## 7. Mandatory Evidence Checklist

### 7.1 Evidence Types

| Type | Description |
|---|---|
| Trade license validation | Document reference |
| NDA / MSA contract reference | Contract document ref |
| Security questionnaire | Version + completed status |
| Data classification confirmation | Structured field or doc ref |
| Policy citations | From RAG, with chunk references |
| Risk report summary | Generated or attached |

### 7.2 LOW Band — Minimum Evidence

- Trade license
- Policy citation summary

### 7.3 MEDIUM Band — Minimum Evidence

All LOW requirements, plus:
- NDA / MSA reference
- Security questionnaire (if InfoSec review required)
- Reviewer findings logged

### 7.4 HIGH Band — Minimum Evidence

All MEDIUM requirements, plus:
- Explicit risk mitigation plan
- Senior approvals (Risk / InfoSec per rules above)
- Decision packet PDF generated

---

## 8. Audit Requirements *(Bank-grade)*

Every major action must produce an audit record: submission, each review submission, and approval/rejection.

| Audit Field | Description |
|---|---|
| `actor` | User ID |
| `role` | Role at time of action |
| `tenant_id` | string |
| `action_type` | e.g. `submitted`, `reviewed`, `approved` |
| `status_before` | Prior case status |
| `status_after` | Resulting case status |
| `timestamp` | ISO timestamp UTC |
| `evidence_refs` | IDs only — never raw documents |

---

## 9. Validation Rules *(Hard rejects)*

Submission must **fail** if any of the following are true:

- `tenant_id` is missing
- `vendor_name` is missing
- `data_access_level` is missing
- Required documents are missing for `MEDIUM` or `HIGH` band
- No `required_reviews` could be computed
- SoD violation detected

---
