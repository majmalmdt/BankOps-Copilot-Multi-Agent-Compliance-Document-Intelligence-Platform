# Config: Tenant Policy — Vendor Onboarding (BankOps Copilot)

---

## 1. Purpose

Defines tenant-specific policy configuration used by:

- Workflow Service
- Agent Orchestrator
- Risk scoring logic
- Review routing
- Approval routing
- Mandatory document validation

This policy is stored in **Postgres**, not in code.

---

## 2. Why Tenant Policy Exists

Different bank entities or departments may have different country risk lists, approval thresholds, document requirements, and review routing rules. Instead of changing code, the system reads policy from the database.

---

## 3. Tenant Policy Tables *(Conceptual design)*

### 3.1 `tenant_policies`

Top-level policy settings per tenant.

| Field | Notes |
|---|---|
| `tenant_id` | string |
| `policy_version` | integer |
| `is_active` | bool |
| `created_at` | ISO timestamp |
| `updated_at` | ISO timestamp |

---

### 3.2 `tenant_high_risk_countries`

High-risk countries per tenant. If `vendor_country` matches an active record, `country_risk_flag = true`.

| Field | Notes |
|---|---|
| `tenant_id` | string |
| `country_code` | ISO code |
| `is_active` | bool |
| `reason` | string (optional) |

**Example entries:** `IR`, `KP`, `SY`, `AF`

---

### 3.3 `tenant_risk_weights`

Scoring weights used by the risk engine.

| Field | Notes |
|---|---|
| `tenant_id` | string |
| `factor_name` | string |
| `factor_value` | string |
| `weight` | integer (positive adds risk, negative reduces) |
| `is_active` | bool |

**Example records:**

| `factor_name` | `factor_value` | `weight` |
|---|---|---|
| `data_access_level` | `CUSTOMER_PII` | +40 |
| `criticality` | `CRITICAL` | +40 |
| `connects_to_bank_network` | `YES` | +15 |
| `stores_bank_data_outside_uae` | `YES` | +20 |
| `uses_subcontractors` | `YES` | +10 |
| `security_certifications` | `ISO27001` | −10 |

---

### 3.4 `tenant_review_rules`

Which review types are required, based on case field conditions.

| Field | Notes |
|---|---|
| `tenant_id` | string |
| `review_type` | `COMPLIANCE \| INFOSEC \| PROCUREMENT` |
| `condition_key` | Case field name |
| `condition_operator` | `IN \| EQ \| GT` |
| `condition_value` | string or comma-separated list |
| `is_active` | bool |

**Example records:**

| `review_type` | `condition_key` | `operator` | `condition_value` |
|---|---|---|---|
| `INFOSEC` | `data_access_level` | `IN` | `INTERNAL, CUSTOMER_PII` |
| `INFOSEC` | `vendor_category` | `IN` | `IT/SaaS/Cloud, Cybersecurity` |
| `COMPLIANCE` | `risk_band` | `IN` | `MEDIUM, HIGH` |
| `PROCUREMENT` | `contract_value_estimate` | `GT` | `0` |

---

### 3.5 `tenant_approval_rules`

Approval routing rules per tenant.

| Field | Notes |
|---|---|
| `tenant_id` | string |
| `approver_role` | `APPROVER_L1 \| APPROVER_L2 \| APPROVER_RISK \| APPROVER_INFOSEC` |
| `condition_key` | Case field name |
| `condition_operator` | `EQ \| IN` |
| `condition_value` | string or comma-separated list |
| `priority_order` | integer |
| `is_active` | bool |

**Example records:**

| `approver_role` | `condition_key` | `operator` | `condition_value` |
|---|---|---|---|
| `APPROVER_L1` | `always` | `EQ` | `true` |
| `APPROVER_L2` | `risk_band` | `IN` | `MEDIUM, HIGH` |
| `APPROVER_RISK` | `data_access_level` | `EQ` | `CUSTOMER_PII` |
| `APPROVER_INFOSEC` | `connects_to_bank_network` | `EQ` | `true` |

---

### 3.6 `tenant_required_documents`

Mandatory documents by category, risk band, or data access level.

| Field | Notes |
|---|---|
| `tenant_id` | string |
| `doc_type` | enum (see `vendor-case-spec.md`) |
| `applies_when_key` | Case field name |
| `applies_when_operator` | `EQ \| IN` |
| `applies_when_value` | string or comma-separated list |
| `is_active` | bool |

**Example records:**

| `doc_type` | `applies_when_key` | `operator` | `applies_when_value` |
|---|---|---|---|
| `TRADE_LICENSE` | `always` | `EQ` | `true` |
| `NDA` | `always` | `EQ` | `true` |
| `SECURITY_QUESTIONNAIRE` | `vendor_category` | `IN` | `IT/SaaS/Cloud, Cybersecurity` |
| `SECURITY_QUESTIONNAIRE` | `data_access_level` | `IN` | `INTERNAL, CUSTOMER_PII` |
| `ISO27001_CERT` | `data_access_level` | `EQ` | `CUSTOMER_PII` |
| `DATA_RESIDENCY_STATEMENT` | `stores_bank_data_outside_uae` | `EQ` | `true` |

---

## 4. Policy Evaluation Order

Executed at submission time in strict sequence:

| Step | Action |
|---|---|
| 1 | Load active tenant policy by `tenant_id` |
| 2 | Check `vendor_country` against `tenant_high_risk_countries` |
| 3 | Compute `risk_score` using `tenant_risk_weights` |
| 4 | Derive `risk_band` from score |
| 5 | Evaluate `tenant_review_rules` → compute `required_reviews` |
| 6 | Evaluate `tenant_approval_rules` → compute `approver_chain` |
| 7 | Evaluate `tenant_required_documents` → validate submission |

---

## 5. Example Tenant Policy (v1)

**Tenant:** `bank_uae_main`

**High-risk countries:** `IR`, `KP`, `SY`, `AF`

**Risk weights:**

| Factor | Value | Weight |
|---|---|---|
| `data_access_level` | `CUSTOMER_PII` | +40 |
| `criticality` | `CRITICAL` | +40 |
| `connects_to_bank_network` | `YES` | +15 |
| `stores_bank_data_outside_uae` | `YES` | +20 |
| `uses_subcontractors` | `YES` | +10 |
| `security_certifications` | `ISO27001` | −10 |
| `security_certifications` | `SOC2` | −10 |

**Review rules:**

| Trigger | Review required |
|---|---|
| `risk_band` is `MEDIUM` or `HIGH` | `COMPLIANCE` |
| `vendor_category` is `IT/SaaS/Cloud` or `Cybersecurity`, or `data_access_level` is `INTERNAL` / `CUSTOMER_PII` | `INFOSEC` |
| `contract_value_estimate > 0` | `PROCUREMENT` |

**Approval rules:**

| Condition | Approver added |
|---|---|
| Always | `APPROVER_L1` |
| `risk_band` is `MEDIUM` or `HIGH` | `APPROVER_L2` |
| `data_access_level = CUSTOMER_PII` or `risk_band = HIGH` | `APPROVER_RISK` |
| `connects_to_bank_network = true` | `APPROVER_INFOSEC` |

**Required documents:**

| Document | Condition |
|---|---|
| `TRADE_LICENSE` | Always |
| `NDA` | Always |
| `SECURITY_QUESTIONNAIRE` | `IT/SaaS/Cloud`, `Cybersecurity`, or `INTERNAL` / `CUSTOMER_PII` |
| `ISO27001_CERT` or `SOC2_REPORT` evidence | `data_access_level = CUSTOMER_PII` |
| `DATA_RESIDENCY_STATEMENT` | `stores_bank_data_outside_uae = true` |

---

## 6. Versioning Rules

- Only **one active policy version** per tenant at a time.
- New policy changes create a **new version record** — the previous version is not deleted.
- Existing cases retain the `policy_version` used at submission time.

> This prevents future policy changes from retroactively altering past decisions.

---

## 7. Audit Requirements

When policy is evaluated, the system records:

| Field | Notes |
|---|---|
| `tenant_id` | string |
| `policy_version` | integer snapshot at submission |
| Rules matched | Which review and approval rules fired |
| Documents required | List derived from `tenant_required_documents` |
| Approvers selected | Ordered `approver_chain` |

This record becomes part of the case evidence and audit trail.

----