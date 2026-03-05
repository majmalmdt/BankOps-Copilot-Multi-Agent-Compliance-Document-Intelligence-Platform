# Workflow: Vendor Case Spec — Vendor Onboarding (BankOps Copilot)

---

## 1. Purpose

A Vendor Case tracks the complete onboarding lifecycle of a vendor, including:

- Submitted information and documents
- Dynamic review requirements
- Approval chain decisions
- Evidence and audit trail

---

## 2. Vendor Case Fields (v1)

### 2.1 Identity & Tenancy

| Field | Type | Notes |
|---|---|---|
| `case_id` | UUID | System-generated |
| `tenant_id` | string | **Required** |
| `created_by` | user_id | **Required** |
| `created_at` | ISO timestamp | System-managed |
| `updated_at` | ISO timestamp | System-managed |

### 2.2 Vendor Details

| Field | Type | Notes |
|---|---|---|
| `vendor_legal_name` | string | **Required** |
| `vendor_country` | ISO code | **Required** |
| `vendor_category` | enum | **Required** — see allowed values below |
| `vendor_contact_ref` | string | Reference ID only — not raw PII |

**Allowed `vendor_category` values:** `IT/SaaS/Cloud`, `Cybersecurity`, `Consulting`, `Facilities`, `Logistics`, `Marketing`, `BPO`

### 2.3 Risk Inputs *(Structured)*

| Field | Type | Default | Values |
|---|---|---|---|
| `data_access_level` | enum | — | **Required** — `NONE \| INTERNAL \| CUSTOMER_PII` |
| `criticality` | enum | — | **Required** — `LOW \| MEDIUM \| HIGH \| CRITICAL` |
| `connects_to_bank_network` | bool | `false` | |
| `stores_bank_data_outside_uae` | bool | `false` | |
| `uses_subcontractors` | bool | `false` | |
| `security_certifications` | enum | `NONE` | `NONE \| ISO27001 \| SOC2 \| OTHER` |

### 2.4 Computed Outputs *(System-managed)*

| Field | Type | Notes |
|---|---|---|
| `risk_score` | integer 0–100 | See `approval-and-risk.md` |
| `risk_band` | `LOW \| MEDIUM \| HIGH` | Derived from `risk_score` |
| `country_risk_flag` | bool | Derived from tenant config list |
| `required_reviews` | array | System-generated at submission |
| `approver_chain` | array | System-generated at submission |

### 2.5 Status & Workflow

| Field | Values |
|---|---|
| `status` | `DRAFT \| NEEDS_INFO \| IN_REVIEW \| APPROVED \| REJECTED \| ARCHIVED` |
| `status_reason` | string — required for `NEEDS_INFO` and `REJECTED` |

---

## 3. Documents & Evidence Model

### 3.1 Document Types *(Metadata only)*

Allowed `doc_type` values: `TRADE_LICENSE`, `COMPANY_PROFILE`, `NDA`, `SECURITY_QUESTIONNAIRE`, `ISO27001_CERT`, `SOC2_REPORT`, `DATA_RESIDENCY_STATEMENT`, `SUBCONTRACTOR_LIST`, `RISK_MITIGATION_PLAN`

Each document record stores:

| Field | Notes |
|---|---|
| `document_id` | UUID |
| `tenant_id` | string |
| `case_id` | string |
| `doc_type` | enum above |
| `storage_ref` | Location reference |
| `uploaded_by` | user_id |
| `uploaded_at` | ISO timestamp |
| `status` | `RECEIVED \| VALIDATED \| EXPIRED \| REJECTED` |

### 3.2 Evidence Records *(For auditability)*

Allowed `evidence_type` values: `POLICY_CITATION`, `CHECKLIST`, `RISK_REPORT`, `ROUTING_DECISION`, `AGENT_PLAN`, `REVIEW_FINDINGS`

Each evidence record stores:

| Field | Notes |
|---|---|
| `evidence_id` | UUID |
| `case_id` | string |
| `tenant_id` | string |
| `evidence_type` | enum above |
| `summary` | Short text description |
| `refs` | Array of `chunk_ids` / `doc_ids` |

---

## 4. Review Types *(Dynamic)*

| Type | Scope |
|---|---|
| `COMPLIANCE` | Policy, regulatory, third-party risk |
| `INFOSEC` | Security questionnaire, network/data controls |
| `PROCUREMENT` | Commercial checks, contracts, vendor master |

> Rules for computing required reviews are defined in `approval-and-risk.md`.

---

## 5. Approval Roles *(Routing targets)*

| Role | Description |
|---|---|
| `APPROVER_L1` | Business manager |
| `APPROVER_L2` | Department head |
| `APPROVER_RISK` | Risk / compliance head |
| `APPROVER_INFOSEC` | CISO delegate |

> The Identity Service maps users to these roles.

---

## 6. Workflow Transitions & Rules

### 6.1 Allowed Transitions

```
DRAFT        -> IN_REVIEW     (submit)
DRAFT        -> NEEDS_INFO    (optional - validation fails)
NEEDS_INFO   -> DRAFT         (owner updates and re-submits)
IN_REVIEW    -> NEEDS_INFO    (reviewer requests documents)
IN_REVIEW    -> APPROVED
IN_REVIEW    -> REJECTED
APPROVED     -> ARCHIVED
REJECTED     -> ARCHIVED
```

### 6.2 Hard Rules *(Bank-style)*

| Rule | Detail |
|---|---|
| Tenant isolation | Case can only be accessed by matching `tenant_id` |
| No self-approval | Creator cannot approve their own case |
| Decision reason required | `REJECTED` and `NEEDS_INFO` must include `status_reason` |
| Evidence required for approval | `MEDIUM` / `HIGH` band must have checklist + risk report + citations attached |
| CRITICAL + CUSTOMER_PII | Must include InfoSec review and `APPROVER_INFOSEC` in chain |

---

## 7. API Endpoints *(Workflow Service)*

### 7.1 Case Endpoints

| Method | Path | Description |
|---|---|---|
| `POST` | `/v1/vendors/cases` | Create `DRAFT` |
| `PATCH` | `/v1/vendors/cases/{case_id}` | Update `DRAFT` or `NEEDS_INFO` only |
| `GET` | `/v1/vendors/cases` | List with pagination + filters |
| `GET` | `/v1/vendors/cases/{case_id}` | Case details |

### 7.2 Transition Endpoints

| Method | Path |
|---|---|
| `POST` | `/v1/vendors/cases/{case_id}/submit` |
| `POST` | `/v1/vendors/cases/{case_id}/needs-info` |
| `POST` | `/v1/vendors/cases/{case_id}/approve` |
| `POST` | `/v1/vendors/cases/{case_id}/reject` |
| `POST` | `/v1/vendors/cases/{case_id}/archive` |

### 7.3 Review Endpoints

| Method | Path | Body fields |
|---|---|---|
| `POST` | `/v1/vendors/cases/{case_id}/reviews` | `review_type`, `outcome`, `findings`, `missing_items` |

### 7.4 Documents & Evidence Endpoints

| Method | Path | Description |
|---|---|---|
| `POST` | `/v1/vendors/cases/{case_id}/documents` | Metadata + `storage_ref` |
| `POST` | `/v1/vendors/cases/{case_id}/evidence` | Evidence record |

---

## 8. Validation Checklist *(Submission-time hard rejects)*

Submission fails if any of the following are true:

- Missing required core fields (`vendor_legal_name`, `vendor_country`, `vendor_category`)
- Missing `data_access_level` or `criticality`
- `required_reviews` cannot be computed
- Mandatory documents missing for computed band / category
- `approver_chain` is empty
- SoD violation detected

---

## 9. Events Emitted

On status transitions, the Workflow Service emits Kafka events as defined in `docs/contracts/events.md`.

---
