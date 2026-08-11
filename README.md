# AI Operations Copilot for System Operations

> **Project Proposal — AI-Assisted Incident Management, Diagnosis & Controlled Remediation**

## 1. Executive Summary

The **AI Operations Copilot** is an intelligent operations platform designed to assist System Operations teams responsible for mission-critical stock-exchange applications.

Today, operational incidents typically follow a reactive workflow:

```text
Application
    ↓
Monitoring / BigPanda
    ↓
PagerDuty Alert
    ↓
System Operations Engineer
    ↓
Login to Application Management UI
    ↓
Locate Application
    ↓
Inspect Health / Metrics / Logs
    ↓
Investigate Dependencies
    ↓
Consult Runbooks
    ↓
Determine Root Cause
    ↓
Execute Remediation
    ↓
Verify Recovery
```

This workflow requires engineers to manually correlate information across multiple systems and interfaces.

The proposed **AI Operations Copilot** introduces an intelligent orchestration layer that automatically gathers incident context, correlates telemetry, identifies relevant operational knowledge, determines probable root causes, recommends remediation, and—subject to policy and human approval—executes approved operational runbooks.

The objective is **not to replace System Operations engineers**.

The objective is to:

> **Reduce Mean Time to Diagnose (MTTD), reduce Mean Time to Resolve (MTTR), eliminate repetitive investigation steps, and improve operational consistency while preserving human accountability and strong production controls.**

---

# 2. Problem Statement

## Current Challenges

System Operations engineers currently spend significant time performing repetitive investigation activities after receiving an alert.

A typical incident requires the engineer to:

* Open PagerDuty
* Identify the affected application
* Open the application's management UI
* Check application status
* Inspect CPU and memory
* Search application logs
* Check infrastructure health
* Inspect dependencies
* Review recent deployments
* Check configuration changes
* Locate the appropriate runbook
* Compare the incident with previous incidents
* Determine remediation
* Execute the remediation
* Verify recovery
* Update the incident

The engineer effectively becomes the **integration layer between operational systems**.

### Key Problems

| Problem                                         | Impact                   |
| ----------------------------------------------- | ------------------------ |
| Manual incident investigation                   | High MTTR                |
| Multiple operational UIs                        | Context switching        |
| Distributed telemetry                           | Slow diagnosis           |
| Runbooks are difficult to discover              | Inconsistent remediation |
| Historical incidents are underutilized          | Repeated troubleshooting |
| Manual remediation                              | Operational overhead     |
| Limited correlation between events              | Longer RCA               |
| Knowledge concentrated in experienced engineers | Operational risk         |
| Production actions require careful controls     | Slow remediation         |

---

# 3. Vision

Create a conversational operational interface where a System Operations engineer can ask:

> **"What is happening with MarketDataDistribution?"**

and receive:

```text
Incident: INC-48321
Severity: CRITICAL

Application:
MarketDataDistribution

Current State:
DEGRADED

Primary Signal:
Consumer lag = 87,421
Threshold = 50,000

Investigation:

✓ Application is running
✓ CPU within normal range
✓ Memory within normal range
✓ No active deployment
✓ Network appears healthy
✗ Two consumers are unhealthy
✗ Partition 17 has significant backlog

Likely Cause:
Consumer processing degradation.

Relevant Runbook:
consumer-lag-remediation

Recommended Action:
Restart unhealthy consumers.

Risk:
MEDIUM

Approval Required:
YES
```

The engineer can then respond:

> **"Execute the remediation."**

The platform validates authorization and policy before executing the approved runbook.

---

# 4. Goals

## Primary Goals

1. Automatically enrich operational alerts.
2. Reduce time spent investigating incidents.
3. Correlate metrics, logs, traces, deployments and events.
4. Provide AI-assisted root-cause analysis.
5. Surface relevant operational runbooks.
6. Recommend safe remediation.
7. Support human-approved operational actions.
8. Provide complete auditability.
9. Preserve the existing PagerDuty/BigPanda workflow.
10. Provide graceful degradation if the AI platform is unavailable.

## Non-Goals

The initial platform will **not**:

* Replace PagerDuty.
* Replace BigPanda.
* Replace existing monitoring systems.
* Give an LLM unrestricted production access.
* Execute arbitrary shell commands.
* Automatically perform high-risk production changes.
* Become a new single point of failure for exchange operations.

---

# 5. Proposed Solution

The AI Operations Copilot sits alongside the existing operational ecosystem.

```mermaid
flowchart LR

    A[Stock Exchange Applications]

    B[Observability Platform]
    C[BigPanda]
    D[PagerDuty]

    E[Operations Event Gateway]
    F[Kafka / Event Bus]

    G[Incident Context Builder]
    H[AI Operations Agent]

    I[Tool Gateway]
    J[Policy Engine]
    K[Runbook Engine]

    L[Metrics]
    M[Logs]
    N[Traces]
    O[Deployment History]
    P[Dependency Graph]
    Q[Operational Knowledge]

    R[Operations Chat UI]
    S[Human Approval]

    T[Application APIs]
    U[Infrastructure APIs]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G

    G --> L
    G --> M
    G --> N
    G --> O
    G --> P
    G --> Q

    G --> H

    H --> I
    I --> J
    J --> K

    K --> T
    K --> U

    H --> R
    R --> S
    S --> J

    T --> A
    U --> A
```

---

# 6. High-Level Architecture

```mermaid
flowchart TB

    subgraph Sources["Operational Sources"]
        BP["BigPanda"]
        PD["PagerDuty"]
        MON["Monitoring"]
        LOG["Logs"]
        MET["Metrics"]
        TRACE["Distributed Traces"]
        DEPLOY["Deployment System"]
        CM["Configuration Management"]
    end

    subgraph Eventing["Event & Incident Platform"]
        GW["Operations Event Gateway"]
        KAFKA["Kafka / Redpanda"]
        INC["Incident Processor"]
        CTX["Incident Context Builder"]
    end

    subgraph AI["AI Operations Layer"]
        ORCH["Agent Orchestrator"]
        RCA["Investigation / RCA Engine"]
        RAG["Operational Knowledge Retrieval"]
        LLM["Enterprise LLM"]
    end

    subgraph Tools["Operational Tool Layer"]
        TOOL["Tool Gateway"]
        HEALTH["Application Health API"]
        METRIC["Metrics API"]
        LOGAPI["Log Search API"]
        DEPAPI["Deployment API"]
        TOPO["Dependency / Topology API"]
        RUNBOOK["Runbook Engine"]
    end

    subgraph Governance["Governance & Security"]
        AUTH["Identity / RBAC"]
        POLICY["Policy Engine"]
        APPROVAL["Human Approval"]
        AUDIT["Audit Trail"]
    end

    subgraph Experience["Operations Experience"]
        CHAT["Operations Chatbot"]
        CONSOLE["Operations Console"]
    end

    BP --> GW
    PD --> GW
    MON --> GW

    GW --> KAFKA
    KAFKA --> INC
    INC --> CTX

    LOG --> CTX
    MET --> CTX
    TRACE --> CTX
    DEPLOY --> CTX
    CM --> CTX

    CTX --> ORCH

    ORCH --> RCA
    ORCH --> RAG
    ORCH --> LLM

    ORCH --> TOOL

    TOOL --> HEALTH
    TOOL --> METRIC
    TOOL --> LOGAPI
    TOOL --> DEPAPI
    TOOL --> TOPO
    TOOL --> RUNBOOK

    TOOL --> POLICY
    POLICY --> AUTH
    POLICY --> APPROVAL

    APPROVAL --> RUNBOOK

    RUNBOOK --> AUDIT

    ORCH --> CHAT
    CHAT --> CONSOLE
```

---

# 7. Core Design Principle

The platform separates **reasoning, facts, procedures and authorization**.

```text
┌────────────────────────────────────────────┐
│                 AI Agent                   │
│                  REASONS                   │
└──────────────────────┬─────────────────────┘
                       │
                       ▼
┌────────────────────────────────────────────┐
│              Operational APIs              │
│                   FACTS                    │
└──────────────────────┬─────────────────────┘
                       │
                       ▼
┌────────────────────────────────────────────┐
│                 Runbooks                   │
│                PROCEDURES                  │
└──────────────────────┬─────────────────────┘
                       │
                       ▼
┌────────────────────────────────────────────┐
│              Policy Engine                 │
│              AUTHORIZATION                 │
└────────────────────────────────────────────┘
```

### Principle

> **The LLM reasons. APIs provide facts. Runbooks define procedures. Policy determines what can execute. Humans provide accountability for high-risk actions.**

---

# 8. Incident Lifecycle

Each incident is represented as an explicit state machine.

```mermaid
stateDiagram-v2

    [*] --> DETECTED

    DETECTED --> ENRICHING
    ENRICHING --> INVESTIGATING
    INVESTIGATING --> DIAGNOSED

    DIAGNOSED --> NO_ACTION
    DIAGNOSED --> REMEDIATION_PROPOSED

    REMEDIATION_PROPOSED --> APPROVAL_REQUIRED
    APPROVAL_REQUIRED --> APPROVED
    APPROVAL_REQUIRED --> REJECTED

    APPROVED --> EXECUTING
    EXECUTING --> VERIFYING

    VERIFYING --> RESOLVED
    VERIFYING --> INVESTIGATING

    REJECTED --> ESCALATED
    NO_ACTION --> RESOLVED

    RESOLVED --> [*]
```

This prevents the agent from operating as an unconstrained conversational system.

---

# 9. Incident Context

The most important component is the **Incident Context Builder**.

A raw alert:

```json
{
  "application": "MarketDataDistribution",
  "alert": "Consumer Lag > 50000",
  "value": 87421
}
```

is transformed into a structured operational context:

```json
{
  "incidentId": "INC-48321",
  "application": "MarketDataDistribution",
  "environment": "production",
  "severity": "critical",

  "alert": {
    "source": "BigPanda",
    "metric": "consumer_lag",
    "threshold": 50000,
    "value": 87421
  },

  "pagerDuty": {
    "incident": "PD-18291",
    "assignedTeam": "sysops"
  },

  "application": {
    "status": "degraded",
    "version": "2026.08.11.3"
  },

  "metrics": {
    "cpu": 48,
    "memory": 61,
    "network": "normal"
  },

  "dependencies": [
    "Kafka",
    "MarketDataGateway",
    "ReferenceData"
  ],

  "recentDeployments": [],

  "relatedIncidents": [
    "INC-39182",
    "INC-40192"
  ],

  "runbooks": [
    "consumer-lag-remediation"
  ]
}
```

This context becomes the input to the AI investigation workflow.

---

# 10. AI Investigation Workflow

```mermaid
sequenceDiagram

    participant BP as BigPanda
    participant PD as PagerDuty
    participant GW as Event Gateway
    participant IP as Incident Processor
    participant CTX as Context Builder
    participant AG as AI Agent
    participant TOOLS as Tool Gateway
    participant KB as Knowledge Base
    participant UI as Ops Chat

    BP->>PD: Critical Alert
    PD->>GW: Incident Event

    GW->>IP: Publish Incident
    IP->>CTX: Create Incident Context

    CTX->>TOOLS: Get Application Health
    CTX->>TOOLS: Get Metrics
    CTX->>TOOLS: Search Logs
    CTX->>TOOLS: Get Deployment History
    CTX->>TOOLS: Get Dependencies

    CTX->>KB: Find Relevant Runbooks
    KB-->>CTX: Runbooks + Historical Incidents

    CTX->>AG: Enriched Incident Context

    AG->>AG: Correlate Signals
    AG->>AG: Determine Probable Cause
    AG->>AG: Select Runbook
    AG->>AG: Recommend Remediation

    AG->>UI: Incident Analysis + Recommendation
```

---

# 11. Tool Gateway

The LLM must **never receive unrestricted access to production systems**.

Instead, it interacts through strongly typed operational tools.

Example:

```typescript
interface OperationsTool {
  name: string;

  description: string;

  authorize(
    user: User,
    context: IncidentContext
  ): AuthorizationResult;

  execute(
    request: ToolRequest
  ): Promise<ToolResult>;
}
```

Example tools:

```text
getApplicationHealth()
getMetrics()
searchLogs()
getDeploymentHistory()
getDependencies()
getIncident()
getRecentConfigurationChanges()
findSimilarIncidents()
getRunbook()
executeRunbook()
```

---

# 12. Read vs Write Operations

Operational actions are divided into risk levels.

## Level 1 — Read Only

Automatically available:

```text
getApplicationHealth()
getMetrics()
searchLogs()
getDeploymentHistory()
getDependencies()
getIncident()
```

## Level 2 — Low Risk

May be automatically executed when policy permits:

```text
reconnectConsumer()
clearCache()
restartNonCriticalWorker()
```

## Level 3 — High Risk

Require explicit human approval:

```text
restartTradingGateway()
failoverMarketData()
rollbackDeployment()
changeProductionConfiguration()
stopApplication()
```

Example:

```text
AI Operations Copilot

Recommended action:

Failover Market Data Gateway A → Gateway B

Reason:
Gateway A is exhibiting packet loss and elevated latency.

Potential impact:
Temporary market-data interruption.

Risk:
HIGH

Approval required.

[ Approve ]   [ Reject ]
```

---

# 13. Runbook Architecture

Runbooks should be version-controlled and treated as executable operational policy.

Example:

```yaml
name: consumer-lag-remediation

description: >
  Remediation workflow for abnormal consumer lag.

trigger:
  metric: consumer_lag
  threshold: 50000

preconditions:
  - application_status == "degraded"
  - active_deployment == false
  - market_open == false

steps:

  - action: get_consumer_health

  - action: identify_unhealthy_consumers

  - action: restart_consumer
    approval: required

  - action: verify_consumer_health

  - action: verify_consumer_lag

verification:
  lag_below: 10000

rollback:
  - action: restore_previous_consumer_state
```

The AI identifies the relevant runbook.

The runbook determines the permitted procedure.

---

# 14. Knowledge Retrieval

The Copilot should use organizational operational knowledge.

Potential sources:

* Runbooks
* Application documentation
* Architecture diagrams
* Standard Operating Procedures
* Historical incidents
* Root Cause Analyses
* Known-error databases
* Dependency documentation
* Deployment documentation
* Support escalation procedures

```mermaid
flowchart LR

    A["Operational Documents"]
    B["Runbooks"]
    C["Historical Incidents"]
    D["RCA Documents"]
    E["Architecture Documentation"]

    F["Document Ingestion"]
    G["Chunking + Metadata"]
    H["Embedding / Index"]
    I["Vector + Metadata Store"]

    J["Incident Context"]
    K["Retriever"]
    L["Relevant Knowledge"]
    M["AI Agent"]

    A --> F
    B --> F
    C --> F
    D --> F
    E --> F

    F --> G
    G --> H
    H --> I

    J --> K
    K --> I
    I --> L
    L --> M
```

---

# 15. Historical Incident Correlation

One of the highest-value capabilities is finding similar historical incidents.

Example:

```text
Current Incident

Application:
MarketDataDistribution

Signal:
Consumer lag

Similar incidents:

INC-39182
Cause: Consumer thread exhaustion
Resolution: Restart consumers

INC-40192
Cause: Kafka broker degradation
Resolution: Broker failover

INC-44121
Cause: Network packet loss
Resolution: Network route correction
```

The AI can compare current telemetry against historical patterns before recommending a remediation.

---

# 16. Security & Governance

Security is a first-class architectural concern because the platform operates against mission-critical financial infrastructure.

## Identity

Use enterprise identity:

```text
OAuth2 / OIDC
SSO
MFA
```

## Authorization

Use:

```text
RBAC
+
Policy-Based Access Control
+
Application-Level Permissions
```

Example:

```text
SysOps L1
    ↓
Read-only diagnostics

SysOps L2
    ↓
Diagnostics + low-risk remediation

Application Owner
    ↓
Application-specific actions

Production Administrator
    ↓
High-risk operations
```

---

# 17. Auditability

Every operational action must be auditable.

```json
{
  "timestamp": "2026-08-11T13:21:04Z",
  "user": "jsmith",
  "agent": "ops-copilot",
  "incidentId": "INC-48321",
  "application": "MarketDataDistribution",
  "action": "restart_consumer",
  "reason": "consumer lag remediation",
  "approval": {
    "required": true,
    "approvedBy": "jsmith"
  },
  "result": "SUCCESS"
}
```

The audit trail should be immutable and retained according to the organization's regulatory and operational requirements.

---

# 18. Safety Model

The Copilot follows these rules:

### Rule 1 — Never trust model-generated state

The model must retrieve application state through authoritative APIs.

### Rule 2 — Never give the LLM unrestricted production access

All actions go through the Tool Gateway.

### Rule 3 — Never allow arbitrary commands

Operations are represented by typed tools and approved runbooks.

### Rule 4 — Require approval for high-risk actions

Human approval remains mandatory where operational risk is significant.

### Rule 5 — Verify every remediation

A successful command does not mean a successful remediation.

```text
Execute
   ↓
Observe
   ↓
Verify
   ↓
Resolve OR Investigate Again
```

---

# 19. Resilience

The AI platform must not become a dependency for the operation of the exchange.

If the Copilot is unavailable:

```text
BigPanda
   ↓
PagerDuty
   ↓
Existing SysOps Workflow
```

continues to operate.

Therefore:

> **The AI Operations Copilot is an augmentation layer, not a single point of failure.**

Additional resilience mechanisms:

* Circuit breakers
* Timeouts
* Retries with exponential backoff
* Dead-letter queues
* Event replay
* Idempotent actions
* Rate limiting
* Tool execution isolation
* Graceful degradation
* Immutable audit logging

---

# 20. Technology Stack

A potential implementation stack:

| Layer                | Technology                         |
| -------------------- | ---------------------------------- |
| UI                   | React + TypeScript                 |
| API                  | Java/Kotlin/Go/TypeScript          |
| Agent Orchestration  | Python or TypeScript               |
| LLM                  | Enterprise-approved LLM            |
| Event Streaming      | Kafka / Redpanda                   |
| Operational Database | PostgreSQL                         |
| Cache                | Redis                              |
| Knowledge Storage    | Object Storage                     |
| Vector Search        | Enterprise Vector DB               |
| Metrics              | Prometheus                         |
| Logs                 | OpenSearch / Elasticsearch         |
| Traces               | OpenTelemetry                      |
| Identity             | OAuth2 / OIDC                      |
| Authorization        | RBAC + Policy Engine               |
| Secrets              | Vault / Enterprise Secrets Manager |
| Deployment           | Kubernetes / OpenShift             |
| CI/CD                | Enterprise CI/CD Platform          |

The final technology selection should prioritize **existing enterprise capabilities** rather than introducing unnecessary infrastructure.

---

# 21. Deployment Architecture

```mermaid
flowchart TB

    subgraph EXCHANGE["Stock Exchange Production Environment"]

        subgraph PLATFORM["AI Operations Platform"]

            UI["Operations Chat UI"]

            API["Operations API"]

            AGENT["AI Agent Service"]

            CONTEXT["Incident Context Service"]

            TOOL["Tool Gateway"]

            POLICY["Policy Engine"]

            RUNBOOK["Runbook Executor"]

            AUDIT["Audit Service"]

        end

        subgraph DATA["Operational Data"]

            KAFKA["Kafka / Redpanda"]

            POSTGRES["PostgreSQL"]

            REDIS["Redis"]

            VECTOR["Vector Store"]

        end

        subgraph OBS["Observability"]

            BIGPANDA["BigPanda"]

            PD["PagerDuty"]

            METRICS["Metrics"]

            LOGS["Logs"]

            TRACES["Traces"]

        end

        subgraph APPS["Exchange Applications"]

            APP1["Market Data"]

            APP2["Trading Services"]

            APP3["Reference Data"]

            APP4["Clearing / Settlement"]

        end
    end

    BIGPANDA --> PD
    PD --> KAFKA

    METRICS --> CONTEXT
    LOGS --> CONTEXT
    TRACES --> CONTEXT

    KAFKA --> CONTEXT

    CONTEXT --> AGENT

    AGENT --> VECTOR
    AGENT --> TOOL

    TOOL --> POLICY
    POLICY --> RUNBOOK

    RUNBOOK --> APP1
    RUNBOOK --> APP2
    RUNBOOK --> APP3
    RUNBOOK --> APP4

    API --> AGENT
    UI --> API

    TOOL --> AUDIT
    RUNBOOK --> AUDIT

    AGENT --> POSTGRES
    AGENT --> REDIS
```

---

# 22. MVP Roadmap

## Phase 1 — Incident Assistant

### Objective

Reduce investigation time.

### Capabilities

* BigPanda integration
* PagerDuty integration
* Incident ingestion
* Application health lookup
* Metrics retrieval
* Log search
* Deployment history
* Dependency lookup
* Runbook retrieval
* AI-generated investigation summary
* Root-cause hypothesis

### No production write actions.

```text
Alert
 ↓
Context
 ↓
Investigation
 ↓
Diagnosis
 ↓
Recommendation
```

---

# 23. Phase 2 — Guided Remediation

Add:

* Runbook execution
* Approval workflow
* Policy enforcement
* Action audit
* Remediation verification

```text
Alert
 ↓
Diagnosis
 ↓
Recommended Runbook
 ↓
Human Approval
 ↓
Execute
 ↓
Verify
```

---

# 24. Phase 3 — Controlled Autonomous Remediation

Allow low-risk deterministic operations to execute automatically.

```text
Alert
 ↓
Diagnosis
 ↓
Policy Check
 ↓
Approved Runbook
 ↓
Execute
 ↓
Verify
 ↓
Resolve
```

Only operations with:

* deterministic outcomes
* known rollback
* low operational risk
* strong verification

should qualify.

---

# 25. Phase 4 — Predictive Operations

Move from reactive to proactive operations.

```mermaid
flowchart LR

    TELEMETRY["Real-Time Telemetry"]
    ML["Anomaly Detection"]
    PREDICT["Failure Prediction"]
    AGENT["AI Operations Agent"]
    RUNBOOK["Preventive Runbook"]
    VERIFY["Verification"]

    TELEMETRY --> ML
    ML --> PREDICT
    PREDICT --> AGENT
    AGENT --> RUNBOOK
    RUNBOOK --> VERIFY
    VERIFY --> TELEMETRY
```

Example:

> Consumer lag has increased continuously for 12 minutes and is projected to exceed the critical threshold within approximately four minutes.

The system can recommend preventive action before a critical incident occurs.

---

# 26. Success Metrics

The program should be measured using operational outcomes.

| KPI                            | Baseline |   Target |
| ------------------------------ | -------: | -------: |
| Mean Time to Detect            |      TBD |   Reduce |
| Mean Time to Diagnose          |      TBD |  < 3 min |
| Mean Time to Resolve           |      TBD | < 10 min |
| Manual Investigation Steps     |      TBD |     -70% |
| Runbook Discovery Time         |      TBD | < 30 sec |
| Automated Remediation Success  |       0% |    > 80% |
| Repeat Incident Investigation  |      TBD |     -50% |
| High-Risk Unauthorized Actions |        0 |        0 |

The primary business/engineering metric is:

> **Reduce MTTR without increasing operational risk.**

---

# 27. Observability of the Copilot

The Copilot itself must be observable.

Track:

```text
Agent latency
LLM latency
Tool latency
Tool failures
Token consumption
RAG retrieval quality
Diagnosis accuracy
Recommendation acceptance
Approval rate
Remediation success rate
False diagnosis
Escalation rate
```

Example operational dashboard:

```text
┌──────────────────────────────────────┐
│       AI Operations Copilot          │
├──────────────────────────────────────┤
│ Active Incidents                 12  │
│ AI Investigations                38  │
│ Avg Diagnosis Time            1.8m  │
│ Recommendations Accepted       82%  │
│ Remediation Success             94%  │
│ Human Escalations               11%  │
│ Tool Failure Rate              0.4%  │
└──────────────────────────────────────┘
```

---

# 28. Example End-to-End Scenario

## Scenario

BigPanda detects:

```text
Consumer Lag > 50,000
```

### Step 1 — Alert

```text
BigPanda
   ↓
PagerDuty
```

### Step 2 — Incident ingestion

```text
PagerDuty
   ↓
Event Gateway
   ↓
Kafka
```

### Step 3 — Context enrichment

The platform retrieves:

```text
Application health
Metrics
Logs
Traces
Deployments
Configuration changes
Dependencies
Historical incidents
Runbooks
```

### Step 4 — AI investigation

The agent determines:

```text
Most likely cause:
Consumer processing degradation

Confidence:
87%

Supporting evidence:
• 2 unhealthy consumers
• Partition backlog increasing
• CPU normal
• Network normal
• No deployment
• Similar historical incident found
```

### Step 5 — Recommendation

```text
Recommended Runbook:

consumer-lag-remediation

Risk:
MEDIUM

Approval:
Required
```

### Step 6 — Human approval

```text
SysOps:
Execute remediation.
```

### Step 7 — Policy validation

```text
User authorized?       YES
Application allowed?   YES
Runbook allowed?       YES
Current conditions?    YES
Approval valid?        YES
```

### Step 8 — Execution

```text
Restart unhealthy consumers
```

### Step 9 — Verification

```text
Consumer health       HEALTHY
Lag                   3,214
Error rate            NORMAL
Application            HEALTHY
```

### Step 10 — Incident resolution

```text
INC-48321

Status:
RESOLVED

Remediation:
consumer-lag-remediation

MTTR:
7m 12s
```

---

# 29. Repository Structure

A proposed repository structure:

```text
ops-copilot/
│
├── README.md
│
├── docs/
│   ├── architecture.md
│   ├── security.md
│   ├── operations.md
│   ├── runbooks.md
│   └── adr/
│
├── apps/
│   ├── ops-ui/
│   └── operations-api/
│
├── services/
│   ├── incident-ingestion/
│   ├── incident-context/
│   ├── ai-agent/
│   ├── tool-gateway/
│   ├── policy-engine/
│   ├── runbook-engine/
│   └── audit-service/
│
├── integrations/
│   ├── bigpanda/
│   ├── pagerduty/
│   ├── observability/
│   └── application-management/
│
├── runbooks/
│   ├── consumer-lag.yaml
│   ├── application-health.yaml
│   └── service-restart.yaml
│
├── knowledge/
│   ├── ingestion/
│   └── retrieval/
│
├── infrastructure/
│   ├── kubernetes/
│   ├── kafka/
│   └── observability/
│
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── agent/
│   └── end-to-end/
│
└── .github/
    └── workflows/
```

---

# 30. Testing Strategy

The platform requires more than conventional unit testing.

## Unit Tests

Test:

* Context building
* Tool authorization
* Policy decisions
* Runbook parsing
* State transitions

## Integration Tests

Validate:

```text
BigPanda → PagerDuty → Event Gateway → Incident Processor
```

and:

```text
Agent → Tool Gateway → Runbook Engine → Application
```

## Agent Evaluation

Create a curated incident dataset:

```text
Incident
Expected diagnosis
Expected evidence
Expected runbook
Expected risk level
Expected action
```

Measure:

* diagnosis accuracy
* evidence grounding
* hallucination rate
* tool selection accuracy
* recommendation accuracy

## Failure Testing

Simulate:

* LLM unavailable
* Kafka unavailable
* Metrics unavailable
* Application API unavailable
* Runbook failure
* Partial remediation
* Duplicate incident
* Event replay

---

# 31. Architecture Decision Records

Important ADRs should include:

### ADR-001

**AI Agent vs deterministic workflow engine**

### ADR-002

**Kafka vs direct synchronous event integration**

### ADR-003

**LLM provider selection**

### ADR-004

**RAG architecture**

### ADR-005

**Tool Gateway security model**

### ADR-006

**Human approval model**

### ADR-007

**Runbook representation**

### ADR-008

**Audit architecture**

### ADR-009

**AI platform failure strategy**

---

# 32. Key Architectural Decisions

| Decision                  | Rationale                                 |
| ------------------------- | ----------------------------------------- |
| Event-driven architecture | Decouples operational systems             |
| Kafka/Redpanda            | Durable event processing and replay       |
| Incident Context Builder  | Creates consistent investigation context  |
| AI Agent                  | Handles reasoning and investigation       |
| Tool Gateway              | Prevents direct LLM production access     |
| Runbook Engine            | Deterministic operational procedures      |
| Policy Engine             | Controls production actions               |
| Human Approval            | Preserves accountability                  |
| RAG                       | Uses organizational operational knowledge |
| Immutable Audit           | Compliance and operational traceability   |
| Read-only MVP             | Builds trust before automation            |
| Graceful degradation      | AI cannot become operational SPOF         |

---

# 33. Risks & Mitigations

| Risk                   | Mitigation                            |
| ---------------------- | ------------------------------------- |
| LLM hallucination      | Ground responses in tool outputs      |
| Incorrect diagnosis    | Evidence-based reasoning + confidence |
| Dangerous remediation  | Policy + RBAC + approval              |
| AI outage              | Existing PagerDuty workflow remains   |
| Tool misuse            | Strongly typed tools                  |
| Prompt injection       | Treat external data as untrusted      |
| Knowledge drift        | Versioned runbooks                    |
| Excessive latency      | Parallel context retrieval            |
| Vendor lock-in         | Tool abstraction layer                |
| Operational complexity | Start with read-only MVP              |

---

# 34. Future Evolution

The long-term vision is an **AI-powered Operations Platform** rather than a chatbot.

```text
                    AI Operations Platform

                           │
          ┌────────────────┼────────────────┐
          │                │                │
          ▼                ▼                ▼
     Incident AI      Change AI       Capacity AI
          │                │                │
          ▼                ▼                ▼
      Diagnosis        Risk Analysis    Forecasting
          │                │                │
          └────────────────┼────────────────┘
                           ▼
                  Operational Intelligence
                           │
                           ▼
                 Controlled Automation
```

Potential future capabilities include:

* Change-impact analysis
* Deployment risk assessment
* Capacity forecasting
* Certificate expiration prediction
* Dependency failure prediction
* Automated incident summarization
* Automated post-incident reports
* Operational knowledge discovery
* Proactive remediation
* Cross-application topology analysis
* Natural-language operational queries

---

# 35. Final Proposal

The proposed **AI Operations Copilot** transforms System Operations from a manual, UI-driven incident investigation process into an intelligent, conversational and controlled operational workflow.

The architecture deliberately separates:

```text
AI Reasoning
      +
Authoritative Operational Data
      +
Deterministic Runbooks
      +
Policy Enforcement
      +
Human Approval
      +
Complete Auditability
```

The recommended implementation strategy is incremental:

```text
Phase 1
Read-only Investigation
        ↓
Phase 2
Guided Remediation
        ↓
Phase 3
Controlled Autonomous Remediation
        ↓
Phase 4
Predictive Operations
```

The fundamental design principle is:

> **Use AI to reduce cognitive and operational workload, but never allow AI to bypass the controls required for mission-critical financial infrastructure.**

The result is a platform that can reduce operational toil and MTTR while maintaining the reliability, security, auditability and human accountability required by a stock exchange.

---

## Proposed MVP Success Criteria

The MVP will be considered successful when a System Operations engineer can go from:

```text
PagerDuty Alert
      ↓
Manual Investigation
      ↓
Multiple Application UIs
      ↓
Manual Runbook Search
```

to:

```text
PagerDuty Alert
      ↓
AI Operations Copilot
      ↓
Automated Incident Context
      ↓
AI Diagnosis
      ↓
Recommended Runbook
      ↓
Human Decision
```

with a measurable reduction in **time-to-diagnosis and operational toil**, while maintaining the existing operational workflow as a safe fallback.
