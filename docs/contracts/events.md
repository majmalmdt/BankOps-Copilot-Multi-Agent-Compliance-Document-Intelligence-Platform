# Contracts: Events — Vendor Onboarding (BankOps Copilot)

---

## 1. Topic Naming Convention

**Format:** `vendor.<entity>.<action>`

**Examples:**
- `vendor.case.created`
- `vendor.case.submitted`

All events use a standard envelope (see below).

---

## 2. Standard Event Envelope

Applies to all topics.

### Envelope Fields

| Field | Type | Description |
|---|---|---|
| `event_id` | UUID | Unique per event |
| `event_type` | string | Equals topic name |
| `schema_version` | integer | Starts at 1 |
| `occurred_at` | ISO timestamp (UTC) | When the event occurred |
| `tenant_id` | string | Mandatory, never null |
| `entity_type` | string | e.g. `vendor_case` |
| `entity_id` | string | e.g. `case_id` |
| `producer` | string | Service name, e.g. `workflow` |
| `trace_id` | string | Correlation ID for distributed tracing |
| `payload` | object | Event-specific data |

### Rules

- `event_id` must be globally unique.
- `tenant_id` is mandatory and must never be null.
- `schema_version` only changes when the payload schema changes.

---

## 3. Event List (v1)

### 3.1 `vendor.case.created` (v1)

**When emitted:** Vendor case draft created.  
**Producer:** Workflow Service.  
**Consumers:** Notifications (optional), Analytics (optional).

| Field | Type / Values |
|---|---|
| `case_id` | string |
| `owner_user_id` | string |
| `vendor_name` | string |
| `vendor_country` | string |
| `category` | `IT \| Consulting \| Logistics \| ...` |
| `data_access_level` | `NONE \| INTERNAL \| CUSTOMER_PII` |
| `risk_level_initial` | `LOW \| MEDIUM \| HIGH` |
| `status` | `DRAFT` |

---

### 3.2 `vendor.case.submitted` (v1)

**When emitted:** Case moved from `DRAFT` → `IN_REVIEW`.  
**Producer:** Workflow Service.  
**Consumers:** Notifications, Jobs (optional).

| Field | Type / Values |
|---|---|
| `case_id` | string |
| `submitted_by_user_id` | string |
| `status_from` | `DRAFT` |
| `status_to` | `IN_REVIEW` |
| `submission_notes` | string (optional) |
| `required_reviews` | array: `COMPLIANCE \| INFOSEC \| PROCUREMENT` |
| `risk_level_current` | `LOW \| MEDIUM \| HIGH` |

---

### 3.3 `vendor.case.reviewed` (v1)

**When emitted:** A reviewer adds findings (compliance / infosec / procurement).  
**Producer:** Workflow Service.  
**Consumers:** Notifications.

| Field | Type / Values |
|---|---|
| `case_id` | string |
| `review_type` | `COMPLIANCE \| INFOSEC \| PROCUREMENT` |
| `reviewed_by_user_id` | string |
| `review_outcome` | `PASS \| FAIL \| NEEDS_INFO` |
| `findings_summary` | string (short text) |
| `missing_items` | array of strings |
| `risk_delta` | `-1 \| 0 \| +1` (optional) |

---

### 3.4 `vendor.evidence.attached` (v1)

**When emitted:** Evidence packet updated (policy citations, checklist outputs).  
**Producer:** Workflow Service OR Agent Orchestrator (via Workflow API).  
**Consumers:** Jobs (to regenerate packet), Audit tools.

| Field | Type / Values |
|---|---|
| `case_id` | string |
| `attached_by_user_id` | string |
| `evidence_type` | `POLICY_CITATION \| CHECKLIST \| RISK_REPORT \| OTHER` |
| `evidence_refs` | array of refs: chunk_ids / doc_ids / URLs |
| `summary` | string (short text) |

---

### 3.5 `vendor.case.approved` (v1)

**When emitted:** Case approved (`IN_REVIEW` → `APPROVED`).  
**Producer:** Workflow Service.  
**Consumers:** Notifications, Jobs.

| Field | Type / Values |
|---|---|
| `case_id` | string |
| `approved_by_user_id` | string |
| `status_from` | `IN_REVIEW` |
| `status_to` | `APPROVED` |
| `approval_reason` | string (required) |
| `final_risk_level` | `LOW \| MEDIUM \| HIGH` |
| `approver_chain` | array of user_ids / roles |
| `effective_date` | ISO date (optional) |

---

### 3.6 `vendor.case.rejected` (v1)

**When emitted:** Case rejected (`IN_REVIEW` → `REJECTED`).  
**Producer:** Workflow Service.  
**Consumers:** Notifications.

| Field | Type / Values |
|---|---|
| `case_id` | string |
| `rejected_by_user_id` | string |
| `status_from` | `IN_REVIEW` |
| `status_to` | `REJECTED` |
| `rejection_reason` | string (required) |
| `final_risk_level` | `LOW \| MEDIUM \| HIGH` |

---

## 4. Consumer Requirements *(Bank-grade reliability)*

### 4.1 Idempotency

All consumers **must** be idempotent:
- Store `event_id` in a processed events store.
- If `event_id` already processed → ignore safely.

### 4.2 Error Handling

- **Transient errors:** retry with backoff.
- **Permanent errors:** log + alert; move to DLQ-equivalent (RabbitMQ) or parking lot topic (optional).

---

## 5. Schema Versioning Rules

| Change type | Action |
|---|---|
| Backward compatible (add optional fields) | Keep same `schema_version` |
| Breaking change (rename / remove / change meaning) | Increment `schema_version` |
| Migration window | Support at least N-1 versions in consumers |

---

## 6. Security & Data Minimization

- Never publish secrets, credentials, full documents, or PII.
- Only publish what consumers need.
- If a sensitive field is needed, publish a **reference ID** — not raw data.

---
