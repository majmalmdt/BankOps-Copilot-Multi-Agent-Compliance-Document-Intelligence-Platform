# Agents: Tools — Vendor Onboarding Copilot

---

## 1. Tooling Principles

- Tools are wrappers around internal service APIs.
- Every tool enforces:
  - `tenant_id` match
  - RBAC permission check
  - Input validation
- All tool results are logged.

---

## 2. Tool List (v1)

### `tool_query_policy_rag`

| | |
|---|---|
| **Calls** | RAG Service `POST /v1/policies/query` |
| **Required permission** | `rag:query` |
| **Inputs** | `tenant_id`, `question`, optional filters |
| **Output** | `answer`, `citations`, `chunks` |

---

### `tool_create_vendor_case_draft`

| | |
|---|---|
| **Calls** | Workflow Service `POST /v1/vendors/cases` |
| **Required permission** | `case:create` |
| **Inputs** | `tenant_id`, `case_draft` |
| **Output** | `case_id`, `status=DRAFT` |

---

### `tool_attach_evidence`

| | |
|---|---|
| **Calls** | Workflow Service evidence endpoint |
| **Required permission** | `case:update` (or `case:submit` depending on RBAC config) |
| **Inputs** | `case_id`, `evidence_type`, `evidence_refs`, `summary` |
| **Output** | `evidence_record_id` |

---

### `tool_submit_case`

| | |
|---|---|
| **Calls** | Workflow Service `POST /v1/vendors/cases/{id}/submit` |
| **Required permission** | `case:submit` |
| **Inputs** | `case_id`, `required_reviews`, `approver_chain` |
| **Output** | `status=IN_REVIEW` |

---

### `tool_enqueue_notification_task`

| | |
|---|---|
| **Calls** | Notifications Service internal endpoint, or publishes directly to RabbitMQ |
| **Required permission** | Internal only |
| **Inputs** | Task payload (no PII) |
| **Output** | `task_id` |

---

### `tool_trigger_decision_packet_job`

| | |
|---|---|
| **Calls** | Jobs Service |
| **Required permission** | Internal only |
| **Inputs** | `case_id`, `artifact_type` |
| **Output** | `job_run_id` |

---

## 3. Forbidden Tools / Actions

- No tool exists for `approve` or `reject` — these are **human-only** actions.
- No tool exists to bypass tenant isolation or role checks.

---
