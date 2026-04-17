# Agent Action Approval Protocol (AAAP)

## Specification Version 1.0

**Status:** Draft
**Authors:** Ritam Kumar Kundu, AuthSec AI
**Date:** April 2026
**Website:** https://authsec.ai
**Repository:** https://github.com/authsec-ai/aaap

---

## Abstract

The Agent Action Approval Protocol (AAAP) defines a standard mechanism for AI agents to request, obtain, and verify human approval before executing high-risk actions. AAAP provides a framework-agnostic, language-agnostic, transport-agnostic protocol that enables human-in-the-loop governance for autonomous AI systems.

AAAP addresses a critical gap in the current AI agent ecosystem: while standards exist for agent identity (OAuth, SPIFFE), agent communication (MCP, A2A), and risk taxonomy (OWASP Agentic Top 10), no open standard exists for the runtime approval of agent actions by human authorities.

AAAP fills this gap by defining:
- A standardized action evaluation and approval lifecycle
- A risk scoring framework with configurable policies
- An asynchronous approval flow compatible with CIBA (RFC 9126) and device authorization (RFC 8628)
- An immutable audit log specification for compliance and accountability
- Multi-party approval for critical actions

---

## 1. Introduction

### 1.1 Problem Statement

AI agents are increasingly autonomous. They write code, manage infrastructure, query databases, send communications, and operate on behalf of users with broad permissions. Current security models authenticate the agent's identity but do not govern individual actions at runtime.

The OWASP Top 10 for Agentic Applications (2026) identifies "Excessive Agency" and "Uncontrolled Autonomy" as top risks. The NIST AI Agent Standards Initiative (February 2026) calls for "safeguards and risk management frameworks tailored to AI agents, including controls to mitigate misuse, compromise, privilege escalation and unintended autonomous actions."

Yet 97% of deployed AI agent systems have no mechanism for end-users to approve what the agent does on their behalf (OWASP State of Agentic AI Security, 2026).

AAAP solves this.

### 1.2 Design Goals

1. **Framework-agnostic** — works with any AI agent framework, language, or runtime
2. **Simple** — two HTTP calls for the common case (evaluate + poll)
3. **Asynchronous** — does not require the approver to be online at evaluation time
4. **Configurable** — risk scoring and thresholds are policy-driven, not hardcoded
5. **Auditable** — every action, score, decision, and approver is logged immutably
6. **Compatible** — builds on existing standards (OAuth 2.0, CIBA, JSON-RPC)
7. **Multi-party** — supports requiring multiple human approvals for critical actions

### 1.3 Relationship to Other Standards

| Standard | What it defines | AAAP relationship |
|----------|----------------|-------------------|
| OAuth 2.0 / OIDC | Agent identity and authentication | AAAP uses OAuth tokens for caller authentication |
| CIBA (RFC 9126) | Backchannel authentication via push notification | AAAP uses CIBA for asynchronous human notification |
| MCP | Tool discovery and invocation for AI agents | AAAP governs which MCP tool calls are permitted |
| A2A | Agent-to-agent communication | AAAP can govern actions in multi-agent systems |
| OWASP Agentic Top 10 | Risk taxonomy for AI agents | AAAP provides runtime mitigation for 8 of 10 risks |
| ACP (Agent Control Protocol) | Cryptographic admission control | AAAP is complementary — ACP for B2B, AAAP for human approval |

---

## 2. Terminology

**Action** — A discrete operation an AI agent intends to perform (e.g., DELETE rows, SEND email, DEPLOY service).

**Agent** — An autonomous AI system that performs actions on behalf of a user.

**Approver** — A human authorized to approve or deny agent actions.

**Evaluation** — The process of scoring an action's risk and determining the approval requirement.

**Risk Score** — An integer 0-100 representing the assessed risk of an action.

**Risk Level** — A categorical classification: `none`, `low`, `medium`, `high`, `critical`.

**Action Request** — A record of an agent's intent to perform an action, including its risk evaluation and approval status.

**Policy** — A configurable rule that maps action patterns to risk scores and modifiers.

**Approval Type** — The governance mode: `auto` (no human needed), `single` (one approver), `multi` (multiple approvers).

---

## 3. Protocol Overview

### 3.1 Lifecycle

```
                    ┌─────────┐
                    │  Agent   │
                    │ wants to │
                    │ act      │
                    └────┬─────┘
                         │
                    1. EVALUATE
                         │
                    ┌────▼─────┐
                    │   AAAP   │
                    │  Server  │
                    └────┬─────┘
                         │
              ┌──────────┼──────────┐
              │          │          │
         score ≤ T   T < score   score ≥ C
              │       < C           │
              │          │          │
         2a. AUTO   2b. SINGLE  2c. MULTI
         APPROVE    APPROVAL    APPROVAL
              │          │          │
              │     3. NOTIFY  3. NOTIFY
              │     (push to   (push to
              │      phone)    N phones)
              │          │          │
              │     4. DECIDE  4. DECIDE
              │     (approve/  (all must
              │      deny)     agree)
              │          │          │
              └──────────┼──────────┘
                         │
                    5. ENFORCE
                    (agent gets
                     decision)
                         │
                    6. AUDIT
                    (immutable
                     log entry)
```

Where:
- `T` = auto-approve threshold (default: 30)
- `C` = multi-party threshold (default: 81)

### 3.2 Action States

```
┌─────────┐     ┌──────────────┐     ┌──────────┐
│ pending  │────▶│  approved     │     │  denied  │
│         │     │  auto_approved│     │          │
└────┬────┘     └──────────────┘     └──────────┘
     │                                     ▲
     │          ┌──────────┐               │
     └─────────▶│ expired  │───────────────┘
                │ timed_out│
                └──────────┘
```

Valid state transitions:
- `pending` → `approved` (human approved)
- `pending` → `auto_approved` (score below threshold)
- `pending` → `denied` (human denied)
- `pending` → `expired` (approval timeout reached)
- `pending` → `timed_out` (no approver responded)

---

## 4. API Specification

### 4.1 Evaluate Action

The agent calls this endpoint to submit an action for evaluation.

**Request:**

```
POST /aaap/v1/actions/evaluate
Content-Type: application/json
Authorization: Bearer <agent-token>
```

```json
{
  "client_id": "string (REQUIRED)",
  "agent_id": "string (REQUIRED)",
  "agent_name": "string",
  "agent_framework": "string",
  "session_id": "string",
  "action": "string (REQUIRED)",
  "resource": "string (REQUIRED)",
  "detail": "string",
  "user_email": "string (REQUIRED)",
  "metadata": {
    "row_count": 1000000,
    "env": "production",
    "tags": ["pii", "financial"]
  }
}
```

**Fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `client_id` | string | Yes | OAuth client ID for tenant resolution |
| `agent_id` | string | Yes | Unique identifier for the agent |
| `agent_name` | string | No | Human-readable agent name |
| `agent_framework` | string | No | Framework: `langchain`, `crewai`, `mcp`, `claude-code`, `codex`, `custom` |
| `session_id` | string | No | Groups related actions in the same session |
| `action` | string | Yes | Action verb: `DELETE`, `CREATE`, `UPDATE`, `SEND`, `DEPLOY`, `EXEC`, etc. |
| `resource` | string | Yes | Target: `users`, `billing.invoices`, `production.namespace`, etc. |
| `detail` | string | No | Human-readable description of what the agent wants to do |
| `user_email` | string | Yes | Email of the human who owns this agent session |
| `metadata` | object | No | Arbitrary context for risk scoring |

**Response:**

```json
{
  "action_req_id": "act_7oB8pGEgYiBj...",
  "status": "pending",
  "risk_score": 85,
  "risk_level": "critical",
  "risk_factors": [
    {"factor": "base", "score": 70, "reason": "DELETE action on users"},
    {"factor": "bulk", "score": 30, "reason": "1M rows exceeds threshold"},
    {"factor": "pii", "score": 20, "reason": "Users table contains PII"}
  ],
  "approval_type": "multi",
  "required_approvals": 2,
  "expires_in": 300,
  "interval": 5,
  "message": "Action requires multi-party approval. Push notification sent."
}
```

**Status values:**

| Status | Meaning |
|--------|---------|
| `auto_approved` | Risk below threshold, no human needed |
| `pending` | Waiting for human approval |

### 4.2 Poll Action Status

The agent polls this endpoint to check for a decision.

**Request:**

```
GET /aaap/v1/actions/status?action_req_id=<id>
Authorization: Bearer <agent-token>
```

**Response:**

```json
{
  "action_req_id": "act_7oB8pGEgYiBj...",
  "status": "approved",
  "risk_score": 85,
  "risk_level": "critical",
  "decision": "approved",
  "decided_by": "admin@company.com",
  "decided_at": 1712400045
}
```

**Error responses (while pending):**

```json
{
  "error": "authorization_pending",
  "error_description": "Waiting for human approval"
}
```

### 4.3 Respond to Action

The human approver calls this endpoint (via mobile app, web UI, or API).

**Request:**

```
POST /aaap/v1/actions/respond
Content-Type: application/json
Authorization: Bearer <approver-token>
```

```json
{
  "action_req_id": "act_7oB8pGEgYiBj...",
  "approved": true,
  "reason": "Approved cleanup of inactive users",
  "biometric_verified": true
}
```

**Response:**

```json
{
  "success": true,
  "message": "Action approved (2/2 required approvals received)"
}
```

### 4.4 Error Codes

| Code | Meaning |
|------|---------|
| `authorization_pending` | Human hasn't responded yet |
| `access_denied` | Human denied the action |
| `expired_token` | Approval request expired |
| `user_not_found` | User email not found in tenant |
| `invalid_action` | Malformed request |
| `no_device_registered` | No push device for approver |

---

## 5. Risk Scoring Framework

### 5.1 Score Calculation

```
score = base_score
      + bulk_modifier      (if item count > bulk_threshold)
      + pii_modifier       (if resource contains PII)
      + financial_modifier (if resource is financial)
      + production_modifier(if environment is production)
      + off_hours_modifier (if outside business hours)
      + first_time_modifier(if agent has never done this)
```

Score is capped at 100.

### 5.2 Risk Levels

| Score | Level | Default Action |
|-------|-------|---------------|
| 0-10 | `none` | Pass silently, no log |
| 11-30 | `low` | Auto-approve, logged |
| 31-60 | `medium` | Single human approval |
| 61-80 | `high` | Single human approval |
| 81-100 | `critical` | Multi-party approval |

### 5.3 Default Base Scores

| Action Category | Base Score | Examples |
|----------------|-----------|----------|
| Read | 0-10 | `SELECT`, `GET`, `LIST`, `READ` |
| Create | 20-30 | `INSERT`, `CREATE`, `ADD` |
| Update | 40-50 | `UPDATE`, `MODIFY`, `EDIT` |
| Send | 50 | `SEND_EMAIL`, `NOTIFY`, `PUBLISH` |
| Execute | 50-60 | `EXEC`, `RUN`, `DEPLOY` |
| Delete | 60-70 | `DELETE`, `DROP`, `REMOVE`, `TRUNCATE` |
| Financial | 70-80 | `TRANSFER`, `PAY`, `CHARGE`, `REFUND` |
| Infrastructure | 60-75 | `DEPLOY`, `MIGRATE`, `SCALE`, `ROLLBACK` |

### 5.4 Policy Configuration

Organizations define risk policies that override default scoring:

```json
{
  "name": "Production database protection",
  "action_pattern": "DELETE",
  "resource_pattern": "*.database.*",
  "environment_pattern": "production",
  "base_score": 90,
  "pii_modifier": 20,
  "bulk_modifier": 30,
  "auto_approve_below": null,
  "require_multi_approval_above": 70
}
```

Policies are matched by priority (highest first). First match wins.

---

## 6. Notification Mechanism

### 6.1 Push Notification via CIBA

AAAP uses the Client Initiated Backchannel Authentication (CIBA) flow defined in RFC 9126 for asynchronous human notification.

When an action requires approval:

1. Server looks up the approver's registered push device
2. Sends a push notification containing:
   - Action description
   - Risk score and level
   - Resource being acted on
   - Agent identity
   - Approve/Deny buttons
3. Approver verifies with biometric (FaceID/TouchID)
4. Approval response is sent to the AAAP server
5. Agent polls and receives the decision

### 6.2 Fallback Mechanisms

If push notification is unavailable:
- Web dashboard approval (approver checks pending queue)
- API approval (CLI or script calls respond endpoint)
- Email notification with approval link (lower security)

### 6.3 Timeout Behavior

- Default timeout: 300 seconds (5 minutes)
- Configurable per organization
- On timeout: action is denied (fail-closed)
- Agent receives `expired_token` error

---

## 7. Multi-Party Approval

For critical actions (score ≥ multi-party threshold):

1. Server determines `required_approvals` count (default: 2)
2. Push notifications sent to all eligible approvers
3. Each approver independently approves or denies
4. Any single denial immediately denies the action
5. Action is approved only when `received_approvals >= required_approvals`
6. All individual decisions are recorded in the audit log

---

## 8. Audit Log

### 8.1 Log Entry Structure

Every action evaluation produces an immutable audit entry:

```json
{
  "id": "uuid",
  "tenant_id": "uuid",
  "action_request_id": "uuid",
  "agent_id": "cleanup-bot",
  "agent_name": "Cleanup Bot",
  "user_id": "uuid",
  "user_email": "admin@company.com",
  "action": "DELETE",
  "resource": "users",
  "detail": "Delete 1,000,000 inactive users",
  "metadata": {"row_count": 1000000, "env": "production"},
  "risk_score": 100,
  "risk_level": "critical",
  "final_status": "approved",
  "decided_by": [
    {"user_id": "uuid", "email": "cto@company.com", "decision": "approved", "timestamp": 1712400040},
    {"user_id": "uuid", "email": "vp-eng@company.com", "decision": "approved", "timestamp": 1712400045}
  ],
  "requested_at": 1712400000,
  "decided_at": 1712400045,
  "execution_duration_ms": 45000
}
```

### 8.2 Retention and Compliance

- Audit entries are immutable — they cannot be modified or deleted
- Minimum retention: configurable per organization (default: 1 year)
- Entries include full context snapshots independent of the action request lifecycle
- Supports export for SOC2, ISO 27001, HIPAA compliance audits

---

## 9. Client-Side Enforcement (Agent Shield)

### 9.1 Overview

For environments where agents cannot be modified to call the AAAP API (e.g., third-party AI tools like Claude Code, Codex, Cursor), AAAP defines a client-side enforcement layer:

**Agent Shield** — a system-level binary that intercepts risky operations at the OS level and enforces AAAP approval before execution.

### 9.2 Interception Layers

| Layer | Mechanism | What it catches |
|-------|-----------|----------------|
| Binary shims | Replace system binaries (rm, git, docker, kubectl) with shield shims | All command invocations of dangerous tools |
| Shell hooks | Preexec hooks in bash/zsh/PowerShell | Commands run through interactive and non-interactive shells |
| MCP proxy | Transparent JSON-RPC proxy between AI client and MCP server | Structured tool calls from Claude Desktop, Codex, Cursor |
| Filesystem protection | OS-native write protection (NTFS ACL, POSIX immutable, fanotify) | File writes, deletes, and modifications to protected paths |

### 9.3 Local Risk Scoring

The shield performs risk scoring locally (no network call) for instant evaluation. Only actions exceeding the risk threshold trigger a network call to the AAAP server for human approval.

### 9.4 Pause/Resume

Users can temporarily suspend enforcement for their own manual work:

```
authsec-shield pause 1h     # Suspend for 1 hour
authsec-shield enable       # Re-activate immediately
```

---

## 10. Security Considerations

### 10.1 Fail-Closed

If the AAAP server is unreachable, the agent MUST NOT proceed with the action. AAAP is fail-closed by default.

### 10.2 Token Security

- Agent tokens SHOULD be short-lived and scoped to specific tenants
- Approver tokens MUST require fresh authentication (biometric or MFA)
- Action request IDs are cryptographically random and single-use

### 10.3 Replay Protection

- Each `action_req_id` can only be approved once
- After approval, the request transitions to `consumed` and cannot be reused
- Polling with an already-consumed request ID returns an error

### 10.4 Privilege Escalation Prevention

- The approver MUST NOT be the same entity as the agent
- Multi-party approval requires distinct human approvers
- Audit log records all approver identities for accountability

---

## 11. Conformance

### 11.1 Server Requirements

An AAAP-conformant server MUST:
1. Implement the Evaluate, Status, and Respond endpoints as specified
2. Score actions using the risk scoring framework (or a compatible alternative)
3. Support at least one notification mechanism (push, web, or email)
4. Maintain an immutable audit log
5. Enforce fail-closed on server unavailability
6. Support configurable risk policies per tenant

### 11.2 Client Requirements

An AAAP-conformant client (agent) MUST:
1. Call the Evaluate endpoint before executing any action classified as risky
2. Respect the returned status (auto_approved, pending, denied, expired)
3. Poll the Status endpoint at the specified interval (not faster)
4. NOT execute the action if the status is anything other than `approved` or `auto_approved`

### 11.3 Shield Requirements

An AAAP-conformant shield (client-side enforcement) MUST:
1. Intercept risky operations at the OS level
2. Perform local risk scoring before network calls
3. Block execution pending approval for actions above the threshold
4. Provide a user-facing pause/resume mechanism
5. Support uninstallation that fully restores the original system state

---

## 12. Reference Implementation

The reference implementation is provided by AuthSec AI:

- **Server:** AuthSec user-flow service (`/uflow/agent/actions/*` endpoints)
- **Client SDK:** Python (`authsec-agent-sdk`), available for JS and Go
- **Shield:** `authsec-agent-shield` (Go binary, cross-platform)
- **Mobile Approver:** AuthSec Mobile (iOS/Android, biometric approval)

GitHub: https://github.com/authsec-ai

---

## 13. IANA Considerations

This specification defines the following:
- AAAP error codes (Section 4.4) — to be registered in a future AAAP Error Code Registry
- AAAP risk levels (Section 5.2) — `none`, `low`, `medium`, `high`, `critical`
- AAAP action states (Section 3.2) — `pending`, `auto_approved`, `approved`, `denied`, `expired`, `timed_out`

---

## 14. References

- RFC 9126 — Client Initiated Backchannel Authentication (CIBA)
- RFC 8628 — Device Authorization Grant
- RFC 6749 — OAuth 2.0 Authorization Framework
- OWASP Top 10 for Agentic Applications (2026)
- NIST AI Agent Standards Initiative (2026)
- NIST SP 800-53 — Security and Privacy Controls
- Agent Control Protocol (ACP) — arxiv:2603.18829

---

**AuthSec AI**
https://authsec.ai
ritam@authsec.ai
