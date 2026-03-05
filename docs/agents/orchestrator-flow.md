# Agents: Orchestrator Flow — Vendor Onboarding Copilot

---

## 1. Graph Objective

Safely produce a vendor onboarding plan and optionally execute it with human confirmation, ensuring:

- Policy citations are retrieved and attached
- Risk scoring is computed using defined model
- Correct review and approval routing is determined
- Evidence is attached to the case record
- Audit narrative is produced

---

## 2. Graph State *(Shared memory fields)*

| Field | Description |
|---|---|
| `tenant_id` | Tenant identifier |
| `actor_id` | User triggering the flow |
| `trace_id` | Correlation ID for distributed tracing |
| `raw_request_text` | Original user input |
| `case_draft` | Structured case fields from Intake Agent |
| `controls_checklist` | Items with `pass / fail / unknown` status |
| `citations` | Policy citations (`doc_id`, `chunk_id`, section/page) |
| `required_documents` | List of required docs from policy check |
| `risk_score` | Integer 0–100 |
| `risk_band` | `LOW / MEDIUM / HIGH` |
| `risk_report` | Score, reasons, and mitigations |
| `required_reviews` | Array of review types |
| `approver_chain` | Ordered list of approver roles / user refs |
| `sod_checks` | SoD pass/fail results |
| `action_plan` | Ordered tool calls with required permissions |
| `human_confirmed` | `bool` — gate for execution |
| `tool_results` | Results of executed tool calls |
| `audit_summary` | Final narrative from Audit Writer Agent |

---

## 3. Nodes *(LangGraph steps)*

| # | Node | Action |
|---|---|---|
| 1 | `INTAKE` | Runs Intake Agent |
| 2 | `POLICY_CHECK` | Runs Policy & Controls Agent (calls RAG tool) |
| 3 | `RISK_SCORE` | Runs Risk Agent |
| 4 | `REVIEW_ROUTING` | Runs Review Routing Agent |
| 5 | `APPROVAL_ROUTING` | Runs Approval Routing Agent |
| 6 | `PLAN_ACTIONS` | Runs Execution Planner Agent |
| 7 | `HUMAN_GATE` | Pauses — asks user to confirm execution |
| 8 | `EXECUTE` | Tool calls in order: create case → attach evidence → submit → enqueue notifications → trigger job |
| 9 | `AUDIT_WRITE` | Runs Audit Writer Agent |
| 10 | `DONE` | Terminal node |

---

## 4. Edges / Transitions

**Normal path:**

```
INTAKE → POLICY_CHECK → RISK_SCORE → REVIEW_ROUTING → APPROVAL_ROUTING → PLAN_ACTIONS → HUMAN_GATE
```

**If `human_confirmed = true`:**

```
HUMAN_GATE → EXECUTE → AUDIT_WRITE → DONE
```

**If `human_confirmed = false`:**

```
HUMAN_GATE → DONE  (returns plan only, no execution)
```

---

## 5. Failure Handling

| Failure | Behaviour |
|---|---|
| RAG retrieval fails | Set `manual_compliance_required = true` flag; continue with reduced confidence |
| Tool execution fails | Stop execution; write audit note `"execution failed"`; return actionable error to caller |
| Any agent failure | Always log agent outputs before halting |

---

## 6. Audit Evidence Strategy

The following evidence types are attached to the case record upon execution:

| Evidence Type | Contents |
|---|---|
| `POLICY_CITATION` | Full citations list from Policy & Controls Agent |
| `CHECKLIST` | Controls checklist with pass / fail / unknown per item |
| `RISK_REPORT` | Risk score, band, reasons, and mitigations |
| `ROUTING_DECISION` | Required reviews and approver chain |
| `AGENT_PLAN` | Action plan summary from Execution Planner Agent |

---
