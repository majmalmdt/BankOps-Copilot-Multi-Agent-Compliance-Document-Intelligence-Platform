# Architecture: Services — Vendor Onboarding (BankOps Copilot)

---

## 1. API Gateway Service

**Purpose:** Single entry point; API security guard.

**Owns:** No business data.

**Exposes:**
- `/v1/*` public API routes
- `/health`, `/ready`

**Does:**
- Validates JWT (signature, expiry)
- Extracts `tenant_id`, `sub`, `roles/permissions`
- Rate limiting & request size limits
- Correlation ID + access logs

**Does NOT:**
- Apply business rules
- Talk to databases directly

**Security:**
- Rejects requests without valid token (except auth endpoints proxied to Identity)

---

## 2. Identity & Access Service

**Purpose:** OAuth2, JWT issuing, RBAC, refresh tokens.

**Owns data (Postgres):**
- `users`, `tenants`
- `roles`, `permissions`, `role_permissions`
- `refresh_tokens` (rotation)

**Exposes:**
- `POST /v1/auth/login`
- `POST /v1/auth/refresh`
- `POST /v1/auth/logout`
- Admin endpoints for roles/permissions (optional)

**Publishes/Consumes:** None (keep it simple)

**Does NOT:**
- Manage vendor onboarding cases
- Evaluate vendor risk/policy

**Security:**
- Password hashing, brute-force mitigation policy (documented)
- Token claims include `tenant_id` and `roles/permissions`

---

## 3. Vendor Workflow Service *(Core Business)*

**Purpose:** Owns Vendor Case lifecycle + approvals + audit.

**Owns data (Postgres):**
- `vendor_cases`
- `approvals`
- `audit_logs`
- `evidence_records` (references to policy citations, checklist outcomes, attachment metadata)
- `outbox_events` for reliable Kafka publishing (optional)

**Exposes:**
- `POST /v1/vendors/cases` — create draft
- `POST /v1/vendors/cases/{id}/submit`
- `POST /v1/vendors/cases/{id}/review` — record reviewer findings
- `POST /v1/vendors/cases/{id}/approve`
- `POST /v1/vendors/cases/{id}/reject`
- `GET /v1/vendors/cases` — list with pagination
- `GET /v1/vendors/cases/{id}`

**Publishes to Kafka:**
- `vendor.case.created`
- `vendor.case.submitted`
- `vendor.case.reviewed`
- `vendor.case.approved`
- `vendor.case.rejected`
- `vendor.evidence.attached`

**Consumes:** None (or optional later)

**Does NOT:**
- Send emails directly
- Call external LLM directly
- Store vectors / do retrieval

**Security:**
- Enforces RBAC per endpoint (permission checks)
- Enforces tenant isolation on every query
- Enforces SoD: no self-approval

---

## 4. Agent Orchestrator Service *(Multi-Agent Controller)*

**Purpose:** Runs multi-agent workflow; never directly mutates DB — acts via tools calling other services.

**Owns data (Postgres/Redis):**
- `agent_sessions` (conversation state, step tracking)
- `agent_runs` (trace of agent outputs & tool calls)
- Optional cache for intermediate results

**Exposes:**
- `POST /v1/agent/vendor-onboarding/draft` — turn user input into structured case draft
- `POST /v1/agent/vendor-onboarding/plan` — policy + risks + routing plan
- `POST /v1/agent/vendor-onboarding/execute` — create/submit/attach evidence via tools
- `POST /v1/agent/vendor-onboarding/ask` — policy Q&A with citations

**Tools it calls (internal):**
- Identity — read user claims if needed
- Workflow — create draft / attach evidence / submit
- RAG Service — policy retrieval with citations
- Notifications — enqueue tasks
- Jobs — trigger PDF pack generation

**Does NOT:**
- Approve/reject cases automatically (human-in-loop)
- Bypass RBAC (tools enforce it)

**Security:**
- Requires JWT and permissions like `case:create`, `rag:query`
- Logs every tool call for auditability

---

## 5. RAG Service *(Policy Knowledge)*

**Purpose:** Policy ingestion + retrieval + citations.

**Owns data:**
- Qdrant collections for vectors (namespaced by tenant)
- Postgres metadata store: `policy_documents`, `policy_chunks`, `chunk_sources`

**Exposes:**
- `POST /v1/policies/ingest`
- `POST /v1/policies/query`
- `POST /v1/policies/reindex`

**Does NOT:**
- Decide approvals
- Store workflow state

**Security:**
- Always filters retrieval by `tenant_id`
- Implements prompt-injection guardrails policy

**LLM Policy:**
- Redaction layer before sending to external LLM (document types/fields)

---

## 6. Notifications Service

**Purpose:** Reliable notifications + webhooks using RabbitMQ patterns.

**Owns data:**
- Optional small DB table: `notification_attempts`

**Consumes:**
- Kafka events: `vendor.case.*`

**Publishes to RabbitMQ:**
- `notify.email.approver`
- `notify.email.owner`
- `notify.webhook.vendor_mgmt` (optional)
- DLQ queues: `dlq.*`

**Does NOT:**
- Contain business rules — it reacts to events

**Security:**
- Internal service only (not publicly exposed)
- Sanitizes outputs, logs delivery status

---

## 7. Jobs Service *(Celery + Redis)*

**Purpose:** Heavy/background jobs — PDF decision packet, exports.

**Owns data:**
- `job_runs` (status, started/finished, error)
- Storage for artifacts (local/S3 later)

**Triggered by:**
- Kafka event `vendor.case.approved`, OR
- Tool call from Orchestrator

**Does NOT:**
- Handle approvals
- Talk to external clients directly unless necessary

**Security:**
- Internal only, scoped permissions
- Stores minimal data needed for artifacts

---
