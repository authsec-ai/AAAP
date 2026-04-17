# Response to NIST AI Agent Standards Initiative

## Submission: Agent Action Approval Protocol (AAAP) — A Standard for Human-in-the-Loop Governance of AI Agent Actions

**Submitted by:** AuthSec AI (https://authsec.ai)
**Contact:** Ritam Kumar Kundu (ritam@authse.com)
**Date:** April 2026
**In response to:** NIST CAISI AI Agent Standards Initiative (February 17, 2026) and NCCoE Concept Paper "Accelerating the Adoption of Software and AI Agent Identity and Authorization" (February 5, 2026)

---

## 1. Executive Summary

AuthSec AI proposes the **Agent Action Approval Protocol (AAAP)** as a foundational standard for the NIST AI Agent Standards Initiative. AAAP addresses a critical gap identified in the NCCoE concept paper: while frameworks exist for agent identity and authentication, **no standard governs the runtime authorization of individual agent actions by human authorities**.

AAAP defines:
- A protocol for AI agents to request human approval before executing risky actions
- A risk scoring framework with configurable, policy-driven evaluation
- An asynchronous approval mechanism built on existing standards (CIBA/RFC 9126, OAuth 2.0)
- An immutable audit log specification for compliance and accountability
- Client-side enforcement for third-party AI tools that cannot be modified

AAAP is designed to be framework-agnostic, language-agnostic, and compatible with the emerging AI agent ecosystem (MCP, A2A, SPIFFE/WIMSE).

---

## 2. Gap Analysis

### 2.1 What NIST Has Identified

The NCCoE concept paper states:

> *"AI agents are commonly treated as generic service accounts with no dedicated identity, authorization, or accountability controls."*

The AI Agent Standards Initiative identifies key focus areas including:

> *"Development of safeguards and risk management frameworks tailored to AI agents, including controls to mitigate misuse, compromise, privilege escalation and unintended autonomous actions."*

### 2.2 What Exists Today

| Standard | Scope | Gap |
|----------|-------|-----|
| OAuth 2.0 / OIDC | Authentication (who is the agent?) | Does not govern what actions are permitted |
| MCP (Anthropic) | Tool discovery and invocation | No action-level authorization or approval |
| A2A (Google) | Agent-to-agent communication | No human-in-the-loop governance |
| ACP (arxiv) | Cryptographic admission control | No human approval, B2B-only, 38-document complexity |
| IETF draft-klrc-aiagent-auth-00 | Agent identity via WIMSE/SPIFFE/OAuth | Identity only, not action authorization |
| OWASP Agentic Top 10 | Risk taxonomy | Identifies risks but provides no enforcement protocol |
| SP 800-53 / COSAiS | Security control overlays | Policy-level, not runtime protocol-level |

### 2.3 The Missing Layer

**No standard defines how an AI agent requests and obtains human approval for a specific action at runtime.**

This is the gap AAAP fills:

```
OAuth/OIDC:     "Who is this agent?"
MCP:            "What tools can this agent use?"
A2A:            "How do agents communicate?"
ACP:            "Is this action cryptographically authorized?"
  ↓
AAAP:           "Should this specific action be allowed,
                 and which human said so?"
```

---

## 3. Proposed Standard: AAAP

### 3.1 Protocol Summary

AAAP defines a six-step lifecycle for agent action governance:

1. **EVALUATE** — Agent submits action details to AAAP server
2. **SCORE** — Server evaluates risk using configurable policies (0-100 scale)
3. **NOTIFY** — If score exceeds threshold, push notification sent to human approver
4. **DECIDE** — Human approves or denies, optionally with biometric verification
5. **ENFORCE** — Agent receives decision and proceeds or aborts
6. **AUDIT** — Immutable log entry created with full context

### 3.2 Key Design Decisions

| Decision | Rationale |
|----------|-----------|
| HTTP-based API | Maximum interoperability — any language, framework, or runtime |
| Asynchronous approval via CIBA | Approver doesn't need to be online at evaluation time |
| Local risk scoring | No latency for low-risk actions, network call only for high-risk |
| Policy-driven thresholds | Organizations define their own risk tolerance |
| Fail-closed | If approval service unavailable, action is blocked |
| Framework-agnostic | Works with LangChain, CrewAI, MCP, custom agents, and unmodified third-party tools |

### 3.3 Compliance Alignment

AAAP maps to existing NIST frameworks:

| NIST Framework | AAAP Alignment |
|---------------|---------------|
| SP 800-53 AC (Access Control) | Action-level authorization beyond identity-based access |
| SP 800-53 AU (Audit) | Immutable audit log with full action context |
| SP 800-53 CM (Configuration Management) | Configurable risk policies per organization |
| SP 800-53 IR (Incident Response) | Audit trail enables forensic investigation of agent actions |
| AI RMF (Risk Management Framework) | Risk scoring provides quantitative risk assessment for agent actions |
| COSAiS Agent Overlays | AAAP provides the runtime protocol for SP 800-53 agent controls |

---

## 4. OWASP Agentic Top 10 Coverage

AAAP provides runtime mitigation for 8 of 10 OWASP Agentic Top 10 risks:

| # | Risk | Coverage |
|---|------|----------|
| 1 | Excessive Agency | **Full** — Risk scoring + approval thresholds |
| 2 | Prompt Injection | **Partial** — Action gating catches injected actions |
| 3 | Tool Misuse | **Full** — MCP proxy + action evaluation |
| 4 | Uncontrolled Autonomy | **Full** — Configurable human-in-the-loop |
| 5 | Cascading Failures | **Partial** — Per-agent evaluation in chains |
| 6 | Insecure Identity | **Full** — OAuth + tenant scoping + biometric |
| 7 | Insufficient Logging | **Full** — Immutable audit log |
| 8 | Supply Chain Attacks | **Partial** — Action gating contains damage |
| 9 | Memory Poisoning | **Indirect** — Resulting actions still gated |
| 10 | Multi-Agent Trust | **Full** — No transitive trust, per-agent eval |

Detailed mapping available in the AAAP-OWASP Mapping Document.

---

## 5. Reference Implementation

AuthSec AI provides a complete, working reference implementation:

### 5.1 Server (Agent Guard)

- Go-based API server implementing all AAAP endpoints
- Multi-tenant architecture with per-tenant risk policies
- CIBA push notification for mobile approval
- PostgreSQL-backed with tenant database isolation
- Production-deployed at https://prod.api.authsec.ai

### 5.2 Client (Agent Shield)

- Single Go binary, cross-platform (Windows, macOS, Linux)
- OS-level binary replacement (system commands replaced with shield shims)
- Shell hooks for bash, zsh, PowerShell
- MCP proxy for Claude Desktop, Codex, Cursor
- Local risk scoring with no-latency pass-through for safe actions
- Pause/resume for human override

### 5.3 Mobile Approver

- iOS and Android app (AuthSec Mobile)
- Push notification with action details and risk score
- Biometric verification (FaceID/TouchID) for approvals
- Built on Expo Push Service with CIBA integration

### 5.4 SDK

- Python SDK for custom agent integration
- Compatible with LangChain, CrewAI, AutoGPT, and any framework

All components are available at: https://github.com/authsec-ai

---

## 6. Deployment Evidence

AAAP has been tested in production with:

- **Claude Code** (Anthropic) — OS-level interception of all shell commands
- **OpenClaw** — Authenticated AI gateway with action approval
- **Custom agents** — Python SDK integration with LangChain
- **Infrastructure tools** — kubectl, docker, terraform, git, aws, gcloud, az

Tested action interceptions:
- `rm -rf /` → Blocked (score: 100, critical)
- `git push --force` → Blocked (score: 100, critical)
- `kubectl delete namespace production` → Blocked (score: 100, critical)
- `docker rm` → Blocked (score: 50, medium)
- `git status` → Passed instantly (score: 0, safe)
- `ls -la` → Passed instantly (score: 0, safe)

---

## 7. Recommendations for the Initiative

### 7.1 Adopt AAAP as a Foundational Protocol

We recommend NIST include AAAP (or a standard based on its principles) in the AI Agent Standards Initiative as the **action-level governance layer** complementing the identity and authentication frameworks already under development.

### 7.2 Define Risk Scoring Standards

The AAAP risk scoring framework provides a starting point, but NIST should develop standardized risk categories and baseline scores for common AI agent actions across industries.

### 7.3 Mandate Audit Logging

All AI agent deployments in federal systems should be required to maintain AAAP-compatible audit logs of agent actions, risk assessments, and human approval decisions.

### 7.4 Integrate with COSAiS

The COSAiS SP 800-53 control overlays for AI systems should reference AAAP as the runtime protocol for implementing access control (AC) and audit (AU) controls in agentic deployments.

### 7.5 Collaborate on Client-Side Enforcement

The Agent Shield model — OS-level interception of third-party AI tool actions — represents a new security paradigm. We invite NIST to collaborate on standardizing client-side enforcement mechanisms for AI agent governance.

---

## 8. About AuthSec AI

AuthSec AI is an enterprise identity and access management platform for AI applications. Our platform provides:

- Multi-tenant SSO (built on Ory Hydra)
- RBAC with per-tool and per-resource permissions
- CIBA push notification authentication
- AI agent governance (AAAP implementation)
- MCP SDK with role-based tool restriction

**Website:** https://authsec.ai
**GitHub:** https://github.com/authsec-ai
**Contact:** ritam@authsec.com

---

## 9. References

1. NIST. "Announcing the AI Agent Standards Initiative." February 17, 2026.
2. NIST NCCoE. "Accelerating the Adoption of Software and AI Agent Identity and Authorization." February 5, 2026.
3. OWASP. "Top 10 for Agentic Applications 2026." December 2025.
4. OWASP. "State of Agentic AI Security and Governance 1.0." 2026.
5. RFC 9126. "Client Initiated Backchannel Authentication (CIBA)."
6. RFC 8628. "Device Authorization Grant."
7. Agent Control Protocol (ACP). arxiv:2603.18829. March 2026.
8. IETF. "draft-klrc-aiagent-auth-00." March 2026.
9. Google. "Agent2Agent (A2A) Protocol Specification." 2025-2026.
10. Anthropic. "Model Context Protocol (MCP) Authorization Specification." 2026.
