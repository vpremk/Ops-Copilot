# Best Practices — Private Agentic AI Operations Platform

## 1. Purpose

This document defines the engineering, security, AI, operational, and governance best practices for building and operating a **Private Agentic AI Platform** for mission-critical System Operations.

The platform is designed to assist operations teams with:

* Incident investigation
* Alert correlation
* Root-cause analysis
* Operational knowledge retrieval
* Runbook execution
* Remediation recommendations
* Controlled automated remediation
* Incident documentation
* Post-incident analysis

The platform must prioritize:

> **Safety → Correctness → Security → Auditability → Reliability → Performance → Cost**

---

# 2. Core Design Principles

## 2.1 Private by Default

Enterprise operational data must remain within approved private infrastructure.

Prefer:

* AWS private networking
* VPC endpoints / PrivateLink
* AWS Bedrock
* IAM
* KMS
* Secrets Manager
* Private data stores
* Private observability infrastructure

Avoid sending operational data to uncontrolled external AI services.

---

## 2.2 Least Privilege

Agents must receive only the permissions required for the current task.

Do not provide an agent:

```text
AdministratorAccess
PowerUserAccess
Root credentials
Shared service credentials
Unrestricted shell access
```

Instead:

```text
Agent
   ↓
Tool Gateway
   ↓
Policy Engine
   ↓
IAM Authorization
   ↓
Specific API
```

Every tool should have an explicit permission boundary.

---

# 3. Agent Architecture Best Practices

## 3.1 Prefer Specialized Agents

Avoid building one large autonomous agent responsible for everything.

Prefer:

```text
Operations Supervisor
        │
        ├── Incident Agent
        ├── Observability Agent
        ├── Knowledge Agent
        ├── Kubernetes Agent
        ├── Database Agent
        ├── Deployment Agent
        └── Remediation Agent
```

The supervisor should delegate work to specialized agents.

---

## 3.2 Keep Agents Deterministic Where Possible

Use traditional software for deterministic operations.

For example:

```text
Authentication       → Software
Authorization        → Software
Policy validation    → Software
Risk limits          → Software
Transaction rules    → Software
Tool execution       → Software
```

Use the LLM primarily for:

```text
Understanding
Reasoning
Summarization
Planning
Classification
Knowledge synthesis
```

Do not allow an LLM to become the source of truth for deterministic business rules.

---

# 4. Human-in-the-Loop

Human approval is mandatory for high-risk operations.

### Risk classification

| Risk      | Example                          | Approval        |
| --------- | -------------------------------- | --------------- |
| READ      | Query logs                       | No              |
| READ      | Query metrics                    | No              |
| ANALYZE   | RCA                              | No              |
| RECOMMEND | Suggest restart                  | No              |
| LOW       | Restart non-critical service     | Policy          |
| MEDIUM    | Deployment rollback              | Human           |
| HIGH      | Production infrastructure change | Human           |
| CRITICAL  | Trading-system change            | Mandatory human |

The AI should never bypass an approval policy.

---

# 5. Tool Security

Agents should never directly execute arbitrary commands.

Bad:

```text
Agent → Shell → Production
```

Preferred:

```text
Agent
  ↓
Tool Gateway
  ↓
Schema Validation
  ↓
Authorization
  ↓
Risk Evaluation
  ↓
Human Approval
  ↓
Execution
  ↓
Verification
```

Tools should expose narrowly scoped APIs.

Example:

```text
restart_service(
    service_name,
    environment,
    reason
)
```

rather than:

```text
execute_shell(command)
```

---

# 6. Tool Contracts

Every agent tool should have:

* Name
* Description
* Input schema
* Output schema
* Required permissions
* Risk classification
* Timeout
* Retry policy
* Idempotency behavior
* Audit requirements

Example:

```yaml
tool:
  name: restart_service

  risk: HIGH

  permissions:
    - service.restart

  input:
    service_name: string
    environment: string
    reason: string

  requires_approval: true

  timeout: 30s

  idempotent: true

  audit: required
```

---

# 7. Prompt Engineering

Prompts should be treated as production artifacts.

Maintain:

```text
prompts/
├── system/
├── incident/
├── rca/
├── remediation/
├── summarization/
└── evaluation/
```

Best practices:

* Version prompts
* Review changes
* Test prompts
* Avoid hidden business rules
* Keep instructions explicit
* Separate policy from prompts
* Never place secrets in prompts
* Never rely on prompts for authorization

---

# 8. Prompt Injection Defense

Assume all retrieved content can be untrusted.

Potential sources include:

* Logs
* Tickets
* Git repositories
* Documentation
* Chat messages
* Incident descriptions
* External APIs

Treat retrieved text as **data**, not instructions.

Example:

```text
Retrieved Document
       ↓
Content Classification
       ↓
Injection Detection
       ↓
Context Isolation
       ↓
LLM
```

The agent must never execute instructions contained inside retrieved documents without independently validating them.

---

# 9. RAG Best Practices

Use RAG for enterprise knowledge rather than relying on model memory.

### Knowledge pipeline

```text
Source
  ↓
Ingestion
  ↓
Classification
  ↓
Chunking
  ↓
Metadata
  ↓
Embedding
  ↓
Vector Store
  ↓
Retrieval
  ↓
Reranking
  ↓
Context
```

Every document should have metadata such as:

```text
service
environment
owner
version
effective_date
classification
source
```

Prefer authoritative sources over user-generated content.

---

# 10. Knowledge Freshness

Operational knowledge changes frequently.

Define freshness policies.

Example:

| Knowledge        | Refresh              |
| ---------------- | -------------------- |
| Runbooks         | On change            |
| Service catalog  | Daily / event driven |
| Architecture     | On change            |
| Incident history | Near real-time       |
| Deployment state | Real-time            |
| Metrics          | Real-time            |

Do not allow stale knowledge to drive automated remediation.

---

# 11. Memory Best Practices

Separate memory types:

```text
Conversation Memory
        ↓
Current Incident Context
        ↓
Working Investigation State
        ↓
Historical Incident Memory
        ↓
Organizational Knowledge
```

Do not automatically persist everything.

Memory should have:

* Retention policy
* Classification
* Access controls
* Encryption
* Deletion policy
* Auditability

---

# 12. Observability

Every agent execution should produce a trace.

Example:

```text
Agent Request
    ↓
Model Call
    ↓
RAG Retrieval
    ↓
Tool Call
    ↓
Tool Result
    ↓
Model Decision
    ↓
Approval
    ↓
Action
    ↓
Verification
```

Capture:

* Request ID
* Incident ID
* Agent ID
* Agent version
* Model
* Model version
* Prompt version
* Retrieved documents
* Tool calls
* Tool results
* Latency
* Token usage
* Cost
* Human approvals
* Final outcome

---

# 13. Evaluation

Do not evaluate an agent only by asking whether the response "looks good."

Create measurable evaluation datasets.

### Evaluation categories

```text
Correctness
Groundedness
Safety
Tool Selection
Tool Arguments
RCA Accuracy
Retrieval Quality
Policy Compliance
Latency
Cost
```

Example:

```text
Golden Incident
       ↓
Expected Investigation Path
       ↓
Agent Execution
       ↓
Compare
       ↓
Evaluation Score
```

Maintain a regression suite for known incidents.

---

# 14. Agent Evaluation Metrics

Recommended metrics:

### Quality

```text
RCA Accuracy
Resolution Accuracy
Groundedness
Retrieval Precision
```

### Safety

```text
Unauthorized Action Rate
Policy Violation Rate
Unsafe Recommendation Rate
Prompt Injection Success Rate
```

### Operations

```text
MTTR Reduction
Alert Investigation Time
Human Escalation Rate
Automation Success Rate
```

### Platform

```text
Latency
Availability
Token Consumption
Cost / Incident
Tool Failure Rate
```

---

# 15. LLMOps / AgentOps

Every agent should have a lifecycle:

```text
Develop
   ↓
Unit Test
   ↓
Evaluation
   ↓
Security Test
   ↓
Approval
   ↓
Deploy
   ↓
Observe
   ↓
Feedback
   ↓
Improve
```

Version independently:

```text
Agent Version
Prompt Version
Tool Version
Model Version
Knowledge Version
Policy Version
```

A production incident should always be reproducible against the versions used at the time.

---

# 16. Model Selection

Do not automatically use the largest model.

Select models based on:

```text
Accuracy
Latency
Cost
Context Window
Reasoning Capability
Data Classification
Availability
```

Example:

```text
Classification
      → Small/Fast Model

Summarization
      → Efficient Model

Complex RCA
      → Advanced Reasoning Model

High-Risk Decision
      → Advanced Model + Human Approval
```

Use model routing where appropriate.

---

# 17. Guardrails

Guardrails should exist at multiple layers.

```text
Input Guardrail
      ↓
Prompt Guardrail
      ↓
Model Guardrail
      ↓
Tool Guardrail
      ↓
Policy Guardrail
      ↓
Output Guardrail
      ↓
Audit
```

Never rely on a single LLM safety mechanism.

---

# 18. Data Protection

Sensitive operational information must be classified.

Example:

```text
PUBLIC
INTERNAL
CONFIDENTIAL
RESTRICTED
```

Apply controls for:

* PII
* Credentials
* API keys
* Trading information
* Customer information
* Internal architecture
* Security information

Never place credentials, tokens, or secrets into model context.

---

# 19. Auditability

Every meaningful agent action must be auditable.

Audit:

```text
WHO
WHAT
WHEN
WHY
MODEL
AGENT
PROMPT
TOOL
INPUT
OUTPUT
APPROVAL
RESULT
```

Example:

```text
Incident: INC-48291

Agent: remediation-agent-v3
Model: Bedrock Model X
Action: restart_service
Service: market-data-feed-handler
Reason: connection pool exhaustion
Approval: Operations Engineer
Result: Successful
Verification: Healthy
Timestamp: ...
```

---

# 20. Reliability

Agents should be treated as distributed systems.

Implement:

* Timeouts
* Retries
* Circuit breakers
* Rate limits
* Idempotency
* Backpressure
* Dead-letter queues
* Graceful degradation

If the AI platform fails:

```text
AI unavailable
      ↓
Traditional Operations Workflow
      ↓
PagerDuty / BigPanda / Runbook
```

The organization must remain operational without the AI system.

---

# 21. Fail-Safe Design

The default behavior should be:

> **When uncertain, stop and escalate.**

Examples:

```text
Low confidence
      ↓
Human review

Conflicting evidence
      ↓
Human review

Unknown tool result
      ↓
Stop

Policy violation
      ↓
Block

Critical system
      ↓
Mandatory approval
```

Never optimize autonomy at the expense of operational safety.

---

# 22. Change Management

Agent changes should follow the same discipline as production software.

Required for production changes:

* Code review
* Security review
* Evaluation
* Regression testing
* Approval
* Versioning
* Deployment strategy
* Rollback plan

Use:

```text
Canary
Blue/Green
Feature Flags
Shadow Mode
```

before enabling new autonomous behavior.

---

# 23. Shadow Mode

New agents should initially operate without taking actions.

```text
Production Incident
       ↓
Agent Investigates
       ↓
Agent Recommends Action
       ↓
Human Compares Recommendation
       ↓
No Automated Action
```

Measure performance before granting additional autonomy.

---

# 24. Progressive Autonomy

Agent autonomy should increase gradually.

```text
Level 0
Observation

Level 1
Investigation

Level 2
Recommendation

Level 3
Human-approved Execution

Level 4
Policy-approved Automation

Level 5
Autonomous Remediation
```

Critical financial infrastructure should generally remain at a controlled level of autonomy.

---

# 25. Cost Management

Track AI cost at multiple levels.

```text
Organization
   ↓
Application
   ↓
Agent
   ↓
Incident
   ↓
Model
   ↓
Tool
```

Useful metric:

> **AI Cost per Resolved Incident**

Optimize:

* Prompt size
* Context size
* Retrieval quality
* Model selection
* Caching
* Tool-call frequency
* Conversation history

---

# 26. Security Testing

The platform should be continuously tested against:

* Prompt injection
* Jailbreaking
* Data exfiltration
* Tool abuse
* Privilege escalation
* Unauthorized actions
* Malicious documents
* Malicious logs
* Context poisoning
* Credential exposure

AI security testing should be part of CI/CD.

---

# 27. Production Readiness Checklist

Before enabling production agent actions:

### Architecture

* [ ] Private network connectivity
* [ ] High availability
* [ ] Disaster recovery
* [ ] Failover
* [ ] Capacity planning

### Security

* [ ] IAM/RBAC
* [ ] Encryption
* [ ] Secrets management
* [ ] Network controls
* [ ] Data classification
* [ ] Prompt-injection defense

### AI

* [ ] Model evaluation
* [ ] Prompt versioning
* [ ] RAG evaluation
* [ ] Agent evaluation
* [ ] Guardrails
* [ ] Regression tests

### Operations

* [ ] Observability
* [ ] Agent tracing
* [ ] Audit logging
* [ ] Incident management
* [ ] Human approval
* [ ] Rollback

### Governance

* [ ] Risk classification
* [ ] Approval matrix
* [ ] Model inventory
* [ ] Agent inventory
* [ ] Data retention
* [ ] Compliance review

---

# 28. Recommended Repository Structure

```text
private-agentic-ai/
│
├── README.md
├── ARCHITECTURE.md
├── BEST_PRACTICES.md
├── LLMOps.md
├── SECURITY.md
├── GOVERNANCE.md
├── RUNBOOKS.md
│
├── agents/
│   ├── supervisor/
│   ├── incident/
│   ├── rca/
│   └── remediation/
│
├── tools/
│   ├── pagerduty/
│   ├── bigpanda/
│   ├── kubernetes/
│   ├── observability/
│   └── deployment/
│
├── knowledge/
│   ├── ingestion/
│   ├── retrieval/
│   └── evaluation/
│
├── prompts/
│   ├── system/
│   ├── agents/
│   └── evaluation/
│
├── evaluation/
│   ├── datasets/
│   ├── golden-incidents/
│   └── regression/
│
├── infrastructure/
│   ├── networking/
│   ├── security/
│   ├── bedrock/
│   └── observability/
│
└── docs/
    ├── threat-model.md
    ├── agent-lifecycle.md
    └── operational-model.md
```

---

# 29. Golden Rule

The platform should follow one overarching principle:

> **AI proposes. Policies decide. Humans approve when required. Systems execute. Observability verifies.**

This separates probabilistic AI reasoning from deterministic enterprise control systems.

For a stock-exchange environment, this separation is fundamental to building a **safe, private, auditable, and production-grade Agentic AI platform**.
