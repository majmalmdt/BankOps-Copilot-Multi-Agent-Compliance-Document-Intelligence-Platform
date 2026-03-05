# Contracts: Queues — Vendor Onboarding (BankOps Copilot)

---

## 1. Naming Convention

| Type | Pattern | Example |
|---|---|---|
| Exchange | `ex.<domain>.<purpose>` | `ex.notify` |
| Queue | `q.<domain>.<purpose>` | `q.notify.email.approver` |
| Retry queue | `q.<domain>.<purpose>.retry.<n>` | `q.notify.email.approver.retry.1` |
| Dead-letter queue | `q.<domain>.<purpose>.dlq` | `q.notify.email.approver.dlq` |

---

## 2. Exchanges

### 2.1 `ex.notify` (direct)

**Purpose:** Notification task routing.

| Routing Key |
|---|
| `notify.email.approver` |
| `notify.email.owner` |
| `notify.webhook.vendor_mgmt` |

### 2.2 `ex.ops` (direct)

**Purpose:** Operational tasks (non-notification).

| Routing Key |
|---|
| `ops.request.security_questionnaire` |
| `ops.request.additional_documents` |
| `ops.schedule.review_meeting` |

### 2.3 `ex.dlx` (direct)

**Purpose:** Dead-letter exchange for failed messages. Use one shared DLX; routing keys separate individual DLQs.

| Routing Key |
|---|
| `dlq.notify.email.approver` |
| `dlq.ops.request.security_questionnaire` |

---

## 3. Queues and Bindings

### 3.1 Notification Queues

| Queue | Exchange | Routing Key |
|---|---|---|
| `q.notify.email.approver` | `ex.notify` | `notify.email.approver` |
| `q.notify.email.owner` | `ex.notify` | `notify.email.owner` |
| `q.notify.webhook.vendor_mgmt` | `ex.notify` | `notify.webhook.vendor_mgmt` |

### 3.2 Operational Queues

| Queue | Exchange | Routing Key |
|---|---|---|
| `q.ops.request.security_questionnaire` | `ex.ops` | `ops.request.security_questionnaire` |
| `q.ops.request.additional_documents` | `ex.ops` | `ops.request.additional_documents` |
| `q.ops.schedule.review_meeting` | `ex.ops` | `ops.schedule.review_meeting` |

---

## 4. Retry Strategy *(Bank-grade)*

Pattern: **delayed retry via TTL queues + dead-letter routing.**

### 4.1 Retry Policy

| Attempt | Delay | Action |
|---|---|---|
| Retry 1 | 30 seconds | Publish to `.retry.1` |
| Retry 2 | 2 minutes | Publish to `.retry.2` |
| Retry 3 | 10 minutes | Publish to `.retry.3` |
| After max retries | — | Publish to DLQ via `ex.dlx` |

### 4.2 Retry Queue Pattern

Example for `q.notify.email.approver`:

```
q.notify.email.approver             ← main queue
q.notify.email.approver.retry.1     ← TTL 30s, dead-letters back to main
q.notify.email.approver.retry.2     ← TTL 2m,  dead-letters back to main
q.notify.email.approver.retry.3     ← TTL 10m, dead-letters back to main
q.notify.email.approver.dlq         ← terminal failure
```

Repeat the same pattern per queue, or standardize with headers and shared retry queues (advanced). Start with per-queue retry for clarity.

### 4.3 Mechanism

On failure in consumer: increment `attempt`, publish to next retry queue. Each retry queue is configured to dead-letter back to the main queue after its TTL expires. Once `attempt` exceeds `max_attempts`, publish to the DLQ via `ex.dlx`.

---

## 5. Standard Task Envelope

Applies to all RabbitMQ messages.

| Field | Type | Description |
|---|---|---|
| `task_id` | UUID | Unique per task; used for idempotency |
| `task_type` | string | Matches routing key |
| `schema_version` | integer | Starts at 1 |
| `created_at` | ISO timestamp (UTC) | |
| `tenant_id` | string | Mandatory |
| `case_id` | string | |
| `attempt` | integer | Starts at 0 |
| `max_attempts` | integer | |
| `trace_id` | string | Correlation ID |
| `payload` | object | Task-specific data |

**Rules:**
- Consumers must be idempotent using `task_id`.
- Never include secrets or PII — use references only.

---

## 6. Payload Definitions (v1)

### 6.1 `notify.email.approver`

| Field | Notes |
|---|---|
| `to` | Email or internal user ID reference |
| `subject` | string |
| `template_id` | string |
| `template_vars` | `case_id`, `vendor_name`, `action_url` |
| `priority` | `LOW \| NORMAL \| HIGH` |

### 6.2 `notify.email.owner`

| Field | Notes |
|---|---|
| `to` | Email or internal user ID reference |
| `subject` | string |
| `template_id` | string |
| `template_vars` | Status change, missing docs, reviewer notes |

### 6.3 `notify.webhook.vendor_mgmt`

| Field | Notes |
|---|---|
| `endpoint_ref` | Reference ID to stored endpoint config |
| `event_type` | e.g. `vendor.case.approved` |
| `signature_ref` | Reference to secret — never send the secret itself |
| `body_ref` | Preferred over inline `body` |

### 6.4 `ops.request.security_questionnaire`

| Field | Notes |
|---|---|
| `vendor_contact_ref` | Reference only — not raw PII |
| `questionnaire_version` | string |
| `due_date` | ISO date |
| `instructions` | string |

### 6.5 `ops.request.additional_documents`

| Field | Notes |
|---|---|
| `required_docs` | Array of strings |
| `due_date` | ISO date |
| `notes` | string |

### 6.6 `ops.schedule.review_meeting`

| Field | Notes |
|---|---|
| `participants_refs` | Array of reference IDs |
| `suggested_slots` | Array of time slots |
| `agenda` | string |

---

## 7. Producers and Consumers

| Role | Service | Publishes |
|---|---|---|
| Producer | Notifications Service | `notify.*` tasks |
| Producer | Agent Orchestrator (optional) | `ops.*` tasks |
| Consumer | Notifications workers | `notify.*` |
| Consumer | Ops workers | `ops.*` |

> **Note:** Workflow Service should **not** publish to RabbitMQ directly — keep it event-driven via Kafka. Notifications and Ops workers may live in the same service but must remain logically separate.

---

## 8. DLQ Runbook

When a message reaches a DLQ:

1. **Inspect** the message and error log using `task_id`.
2. **Classify** the failure:
   - Permanent data issue? (e.g. bad `endpoint_ref`)
   - Transient dependency failure? (e.g. SMTP down)
3. **Fix** the root cause.
4. **Replay** by requeueing the message to the main queue with `attempt=0`.
5. **Document** an incident reference in the audit log (optional).

---
