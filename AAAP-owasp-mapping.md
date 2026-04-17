# AAAP Coverage of OWASP Top 10 for Agentic Applications (2026)

## Overview

The OWASP Top 10 for Agentic Applications (December 2025) identifies the most critical security risks for autonomous AI systems. This document maps each risk to specific AAAP controls and demonstrates how the Agent Action Approval Protocol provides runtime mitigation.

**Coverage: 8 out of 10 risks directly addressed by AAAP.**

---

## Risk-by-Risk Mapping

### 1. Excessive Agency

**OWASP Description:** Agents taking high-impact actions without appropriate human oversight. Agents granted excessive permissions or autonomy beyond what is needed.

**AAAP Coverage: FULL**

AAAP is specifically designed to solve this. Every agent action is evaluated against risk policies. High-risk actions require explicit human approval before execution.

| AAAP Control | How it mitigates |
|---|---|
| Risk scoring (Section 5) | Every action receives a 0-100 risk score |
| Approval thresholds (Section 5.2) | Score > threshold requires human approval |
| Multi-party approval (Section 7) | Critical actions need 2+ humans to agree |
| Agent Shield (Section 9) | System-level enforcement for unmodified AI tools |

---

### 2. Prompt Injection / Goal Hijacking

**OWASP Description:** Attackers manipulate agent objectives through malicious prompts, causing the agent to perform unintended actions.

**AAAP Coverage: PARTIAL (detection + containment)**

AAAP doesn't prevent prompt injection, but it prevents the injected action from executing:

| AAAP Control | How it mitigates |
|---|---|
| Action-level evaluation | Even hijacked goals must pass risk scoring |
| Human approval | Hijacked agent says "delete database" → human sees and denies |
| Audit log (Section 8) | Hijacking attempts are logged with full context |
| First-time modifier (Section 5.1) | Novel actions from known agents score higher |

**Example:** An agent is prompt-injected to "delete all user data." AAAP scores this as critical (100), sends push notification. Human sees the unexpected action, denies it. Attack contained.

---

### 3. Tool Misuse

**OWASP Description:** Agents using tools in unintended or harmful ways, calling tools with malicious parameters, or accessing tools beyond their scope.

**AAAP Coverage: FULL**

| AAAP Control | How it mitigates |
|---|---|
| MCP Proxy (Section 9.2) | Intercepts every tool call, evaluates risk before forwarding |
| Action + resource evaluation | Both the tool name AND parameters are scored |
| Policy-based restrictions | Admins define which action+resource combos are allowed |
| Binary shims (Section 9.2) | System-level tools (rm, kubectl, docker) intercepted |

---

### 4. Uncontrolled Autonomy

**OWASP Description:** Agents operating without sufficient guardrails, making decisions that should require human judgment.

**AAAP Coverage: FULL**

This is AAAP's primary purpose.

| AAAP Control | How it mitigates |
|---|---|
| Configurable thresholds | Organization defines what requires human judgment |
| Asynchronous approval | Agent pauses until human decides |
| Fail-closed (Section 10.1) | If approval service unavailable, action is blocked |
| Pause/resume (Section 9.4) | Human-controlled override for legitimate autonomy windows |

---

### 5. Improper Output Handling / Cascading Hallucinations

**OWASP Description:** Agent outputs or decisions propagating errors through multi-agent systems.

**AAAP Coverage: PARTIAL**

AAAP doesn't validate output correctness but prevents cascading damage:

| AAAP Control | How it mitigates |
|---|---|
| Per-action evaluation | Each agent in a chain independently needs approval for risky actions |
| Session tracking | `session_id` groups related actions for correlated review |
| Audit trail | Full execution trace shows which agent caused which action |

---

### 6. Insecure Identity and Access Management

**OWASP Description:** Agents with weak or shared identities, insufficient access controls, or lack of accountability.

**AAAP Coverage: FULL**

| AAAP Control | How it mitigates |
|---|---|
| OAuth 2.0 authentication | Every API call requires a valid JWT |
| Client ID tenant resolution | Actions scoped to specific organizational tenants |
| Agent ID tracking | Each agent has a unique, auditable identity |
| Approver identity | Human approvers authenticated with biometric verification |
| Privilege escalation prevention (Section 10.4) | Approver cannot be the same entity as the agent |

---

### 7. Insufficient Logging and Monitoring

**OWASP Description:** Inadequate audit trails of agent decisions and actions, making it impossible to detect or investigate security incidents.

**AAAP Coverage: FULL**

| AAAP Control | How it mitigates |
|---|---|
| Immutable audit log (Section 8) | Every action logged with full context |
| Risk score recorded | Every entry includes score, level, and risk factors |
| Decision chain | Who approved, when, with what verification method |
| Timing data | Request time, decision time, execution duration |
| Compliance export | SOC2, ISO 27001, HIPAA compatible |

**Audit entry includes:** agent ID, user, action, resource, metadata, risk score, risk factors, final status, approver chain, timestamps.

---

### 8. Supply Chain and Tool Poisoning

**OWASP Description:** Compromised tools or dependencies that agents rely on.

**AAAP Coverage: PARTIAL (containment)**

AAAP doesn't validate tool integrity but limits damage from compromised tools:

| AAAP Control | How it mitigates |
|---|---|
| Action-level gating | Even compromised tools must pass risk scoring |
| MCP Proxy (Section 9.2) | All tool calls inspected before execution |
| Anomaly detection via audit | Unusual patterns from known tools visible in logs |

---

### 9. Memory Poisoning

**OWASP Description:** Attackers corrupting an agent's persistent memory or context to influence future decisions.

**AAAP Coverage: INDIRECT**

AAAP doesn't protect memory directly, but:

| AAAP Control | How it mitigates |
|---|---|
| Action-level evaluation | Poisoned memory leading to risky actions still triggers approval |
| Audit trail | Memory-influenced actions are logged for forensic analysis |

---

### 10. Multi-Agent Trust Exploitation

**OWASP Description:** Compromised agents in multi-agent systems exploiting trust relationships to propagate attacks.

**AAAP Coverage: FULL**

| AAAP Control | How it mitigates |
|---|---|
| Per-agent evaluation | Each agent independently evaluated — trust is not transitive |
| Unique agent IDs | Compromised agent identifiable in audit log |
| Session correlation | Cross-agent attack chains visible via session_id |
| Multi-party approval | Critical actions from any agent require human agreement |

---

## Summary Matrix

| # | OWASP Risk | AAAP Coverage | Key Controls |
|---|-----------|--------------|-------------|
| 1 | Excessive Agency | **FULL** | Risk scoring, approval thresholds, multi-party |
| 2 | Prompt Injection / Goal Hijacking | **PARTIAL** | Action gating, human review, audit |
| 3 | Tool Misuse | **FULL** | MCP proxy, action+resource eval, shims |
| 4 | Uncontrolled Autonomy | **FULL** | Configurable thresholds, fail-closed |
| 5 | Cascading Hallucinations | **PARTIAL** | Per-action eval, session tracking |
| 6 | Insecure Identity / Access | **FULL** | OAuth, tenant scoping, biometric approval |
| 7 | Insufficient Logging | **FULL** | Immutable audit log, compliance export |
| 8 | Supply Chain / Tool Poisoning | **PARTIAL** | Action gating, MCP proxy, anomaly detection |
| 9 | Memory Poisoning | **INDIRECT** | Action-level gating for resulting actions |
| 10 | Multi-Agent Trust Exploitation | **FULL** | Per-agent eval, no transitive trust |

**FULL: 6 | PARTIAL: 3 | INDIRECT: 1**

---

## Conclusion

AAAP provides comprehensive runtime mitigation for the OWASP Agentic Top 10. While some risks (prompt injection, memory poisoning) require prevention at the model or framework level, AAAP ensures that the *consequences* of these attacks — the actual risky actions — are caught and require human approval before execution.

No other open standard provides this level of action-level governance for AI agents.

---

*AuthSec AI — https://authsec.ai*
