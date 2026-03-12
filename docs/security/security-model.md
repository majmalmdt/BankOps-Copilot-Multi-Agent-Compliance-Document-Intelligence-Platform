# Security: Security Model — Vendor Onboarding (BankOps Copilot)

---

## 1. Purpose

Defines the security model for the Vendor Onboarding platform, including:

- User authentication
- Authorization and RBAC
- Tenant isolation
- Service-to-service trust
- Agent and tool security
- External LLM safety controls
- Audit and traceability requirements

---

## 2. Security Principles

| Principle | Description |
|---|---|
| **Least privilege** | Every user, service, and tool gets only the minimum permissions required |
| **Tenant isolation by default** | Every request, query, retrieval, and event is scoped to `tenant_id` |
| **No implicit trust** | Internal services must verify signed service tokens — internal network alone is not trusted |
| **Human-in-the-loop for decisions** | Agents may assist, but final approval/rejection is always a human action |
| **Auditability** | Every important action is traceable to actor, time, tenant, reason, and evidence used |

---

## 3. Authentication Model

### 3.1 User Authentication

Users authenticate through the Identity Service using OAuth2-based login, receiving a short-lived access token (JWT) and a rotated refresh token.

### 3.2 Access Token Claims

| Claim | Value |
|---|---|
| `sub` | `user_id` |
| `tenant_id` | string |
| `roles` | array |
| `permissions` | array |
| `token_type` | `access` |
| `iat` | issued-at timestamp |
| `exp` | expiry timestamp |
| `jti` | optional — JWT ID |

### 3.3 Refresh Token Rules

- Refresh tokens are stored server-side.
- Refresh tokens are rotated on every use.
- Revoked refresh tokens cannot be reused.
- Suspicious reuse must be logged as a security event.

---

## 4. Authorization Model (RBAC)

### 4.1 RBAC Structure

Authorization uses roles, permissions, and role-permission mappings.

**Example permissions:**

`case:create`, `case:submit`, `case:approve`, `case:reject`, `rag:query`, `doc:ingest`, `audit:read`

### 4.2 Enforcement Points

Authorization is enforced at **two layers** — both are required.

| Layer | Responsibility |
|---|---|
| **API Gateway** | Validates token; performs basic route access control |
| **Service layer** | Each service re-enforces permission checks independently |

> **Important:** Gateway authorization is not sufficient on its own. Every business service must enforce its own permission checks (e.g. Workflow checks `case:approve` before allowing approval; RAG checks `rag:query` before retrieval).

---

## 5. Tenant Isolation Model

### 5.1 Mandatory Tenant Propagation

Every request must carry `tenant_id` derived from the validated JWT or internal service token.

### 5.2 Database Isolation

- Every business table includes a `tenant_id` column.
- All queries must filter by `tenant_id`.
- Access must be rejected if the requested record belongs to a different tenant.

### 5.3 Event Isolation

Kafka events include `tenant_id` in the standard envelope.

### 5.4 Queue Isolation

RabbitMQ task messages include `tenant_id` in the standard task envelope.

### 5.5 RAG Isolation

All Qdrant vector retrievals must be filtered by `tenant_id` (and optionally `document_type = policy`). No agent or user can retrieve chunks belonging to another tenant.

---

## 6. Service-to-Service Authentication

### 6.1 Model

Internal services authenticate using **signed service JWTs**.

### 6.2 Service Token Claims

| Claim | Value |
|---|---|
| `sub` | Service identity, e.g. `agent-orchestrator` |
| `service_name` | string |
| `tenant_scope` | string (if applicable) |
| `permissions` / `service_scopes` | array |
| `iat` | issued-at timestamp |
| `exp` | expiry timestamp |
| `token_type` | `service` |

### 6.3 Verification Rules

Every internal service must verify:

- Token signature
- Token expiry
- `token_type = service`
- Caller has required service scope

### 6.4 Example

The Agent Orchestrator calls the Workflow Service using a signed service token. Workflow verifies the caller is `agent-orchestrator` and still enforces the original user action constraints where applicable.

---

## 7. User Context vs Service Context

When the Agent Orchestrator calls another service, it carries both contexts simultaneously:

| Context | Meaning |
|---|---|
| **Service identity** | Which service is making the call |
| **Original actor context** | Which user initiated the flow |

This allows audit logs to record: *action executed by service `agent-orchestrator`, on behalf of user `user_123`, within tenant `bank_uae_main`.*

---

## 8. Agent and Tool Security

### 8.1 Tool Rules

Agents can only perform actions via approved tools. Each tool must enforce:

- Tenant check
- Permission check
- Input validation
- Audit logging

### 8.2 Forbidden Capabilities

Agents cannot:

- Approve or reject vendor cases
- Bypass workflow transitions
- Bypass tenant isolation
- Access raw secrets
- Directly query databases

### 8.3 Human Approval Gate

Any action that significantly changes business state must pass a human gate:

- Submit case
- Approve case
- Reject case
- Override policy result

---

## 9. External LLM Safety Model

### 9.1 Usage Policy

External LLM calls are permitted only after: redaction of unnecessary sensitive content, minimization of data sent, and classification of content as allowed for external processing.

### 9.2 Redaction Rules

Before calling an external LLM:

- Remove raw PII where not required
- Replace sensitive identifiers with references or placeholders
- Do not send raw documents unless explicitly permitted by policy
- Prefer structured summaries over originals

### 9.3 Allowed Prompt Content

| Allowed | Not Allowed |
|---|---|
| Policy questions | Credentials or secrets |
| Structured vendor attributes | Raw sensitive customer data |
| Sanitized case summaries | Full confidential documents without redaction policy approval |

### 9.4 Prompt Logging Rule

Prompt and response logs must **not** store raw sensitive data. Store only:

`prompt summary`, `model used`, `timestamp`, `trace_id`, `response summary`

---

## 10. Secrets Management

**Secrets include:** JWT signing keys, service signing keys, DB credentials, RabbitMQ credentials, Kafka credentials, LLM API keys.

| Rule | Detail |
|---|---|
| No secrets in source code | Always use environment variables or secret stores |
| Local development | Environment variables |
| Kubernetes | Kubernetes Secrets |
| Key rotation | Rotate periodically |
| Key separation | Use separate signing keys for user JWTs and service JWTs if possible |

---

## 11. Audit & Traceability Requirements

Every sensitive or important action must record:

| Field | Notes |
|---|---|
| `actor_id` | string |
| `actor_type` | `user` or `service` |
| `service_name` | string |
| `tenant_id` | string |
| `permission_used` | string |
| `action_name` | string |
| `target_entity` | e.g. `case_id` |
| `trace_id` | Correlation ID |
| `result` | `success` or `failure` |
| `reason` / `summary` | string |
| `evidence_refs` | IDs only, if applicable |

**Applies to:** case submission, review submission, approval/rejection, evidence attachment, tool execution, and policy retrieval requests.

---

## 12. Security Events to Log

The following events are security-relevant and must be easily searchable:

- Failed login attempts
- Refresh token reuse detected
- Invalid service token presented
- Cross-tenant access attempt
- Forbidden action attempt
- LLM redaction policy violation
- Approval SoD violation

---

## 13. Minimum Security Validation Checklist *(Pre-demo)*

- [ ] JWT validation works end-to-end
- [ ] RBAC enforced in every service (not just gateway)
- [ ] Tenant filtering enforced in DB queries and RAG retrieval
- [ ] Service tokens verified by all internal services
- [ ] No self-approval possible
- [ ] External LLM redaction rules documented and applied
- [ ] Audit logs generated for all major actions

----