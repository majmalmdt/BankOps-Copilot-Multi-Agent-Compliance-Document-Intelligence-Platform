# Agents: Vendor Onboarding Copilot

---

## 1. Purpose

Defines the agent roster for the Vendor Onboarding Copilot and how agents are used in the orchestrator.

---

## 2. Global Rules *(Bank-grade)*

- Agents **cannot** approve or reject vendor cases.
- Agents **cannot** write to the DB directly.
- Agents **only act via tools** (service APIs).
- Every agent output is stored as an evidence record or agent run log.
- All retrieval uses tenant filters — no cross-tenant access.

---

## 3. Agent Roster (v1)

### 3.1 Intake Agent

**Goal:** Convert user input into a structured Vendor Case Draft.

| | |
|---|---|
| **Inputs** | `tenant_id`, `actor_id`, `raw_request_text`, `known_vendor_profile` (optional) |
| **Outputs** | `case_draft` (structured fields), `missing_fields` (list), `assumptions` (list) |
| **Stops when** | Draft is minimally complete, OR `missing_fields` cannot be inferred |

---

### 3.2 Policy & Controls Agent *(RAG Agent)*

**Goal:** Retrieve relevant onboarding policies and produce a control checklist with citations.

| | |
|---|---|
| **Inputs** | `tenant_id`, `case_draft`, `policy_questions` (generated internally) |
| **Outputs** | `controls_checklist` (items: `pass / fail / unknown`), `citations` (`doc_id`, `chunk_id`, section/page), `required_documents` (list) |
| **Stops when** | Citations exist for each major requirement |

---

### 3.3 Risk Agent

**Goal:** Compute risk inputs and produce a risk report using the defined scoring model.

| | |
|---|---|
| **Inputs** | `case_draft`, `controls_checklist` |
| **Outputs** | `risk_score` (0–100), `risk_band` (`LOW / MEDIUM / HIGH`), `risk_reasons` (bullets), `mitigations` (bullets), `requires_human_review` (bool) |
| **Stops when** | Risk score and band are computed and reasons are listed |

---

### 3.4 Review Routing Agent

**Goal:** Determine required review types (Compliance / InfoSec / Procurement).

| | |
|---|---|
| **Inputs** | `case_draft`, `risk_score`, `risk_band` |
| **Outputs** | `required_reviews` (array), `review_reasons` (mapping: `review_type → reasons`) |
| **Stops when** | `required_reviews` is finalized |

---

### 3.5 Approval Routing Agent

**Goal:** Determine the approver chain using threshold + risk + data access rules.

| | |
|---|---|
| **Inputs** | `case_draft`, `risk_band`, `required_reviews` |
| **Outputs** | `approver_chain` (ordered list of roles or user refs), `sod_checks` (`pass / fail` + reason) |
| **Stops when** | Chain is determined and SoD checks are evaluated |

---

### 3.6 Execution Planner Agent

**Goal:** Produce an action plan of tool calls to create/submit the case and attach evidence.

| | |
|---|---|
| **Inputs** | `case_draft`, `controls_checklist`, `citations`, `risk_report`, `required_reviews`, `approver_chain` |
| **Outputs** | `action_plan` (ordered actions with required permissions), `human_confirmation_required` (always `true` for submit/execute) |
| **Stops when** | Plan is complete and safe |

---

### 3.7 Audit Writer Agent

**Goal:** Write an audit-friendly narrative for the decision packet and case record.

| | |
|---|---|
| **Inputs** | Outputs of all agents, tool call results (post-execution) |
| **Outputs** | `audit_summary`, `evidence_index` (list of attached evidence) |
| **Stops when** | Summary references evidence IDs and citations |

---

## 4. Agent Output Storage Rules

Every agent run saves the following:

| Field | Notes |
|---|---|
| `agent_name` | string |
| Input summary | No sensitive or raw data |
| Output JSON | Full structured output |
| `timestamp` | ISO timestamp UTC |
| `actor` | User ID |
| `tenant_id` | string |
| `trace_id` | Correlation ID |

---
