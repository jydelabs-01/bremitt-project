# Bremitt Reliability (Squad 4) — Monitoring Design

## Option 2: Amazon Managed Prometheus and Amazon Managed Grafana

**Sprint 1 Deliverable — Milestone 1: Monitoring Design**
**Prepared by:** Jide & Oreoluwa

| Field | Value |
|---|---|
| Deliverable | Monitoring architecture design proposal |
| Sprint / Milestone | Sprint 1 — Milestone 1 |
| Architecture option | Option 2: Amazon Managed Prometheus and Amazon Managed Grafana |
| Document status | **Proposed** — subject to squad review and approval |

---

## Table of contents

1. [Purpose](#1-purpose)
2. [Context](#2-context)
3. [Decision proposed](#3-decision-proposed)
4. [Proposed logical architecture](#4-proposed-logical-architecture)
5. [Component responsibilities](#5-component-responsibilities)
6. [Monitoring scope and proposed indicators](#6-monitoring-scope-and-proposed-indicators)
7. [Alerting approach](#7-alerting-approach)
8. [Storage, availability and resilience](#8-storage-availability-and-resilience)
9. [Security and access control](#9-security-and-access-control)
10. [Advantages and trade-offs](#10-advantages-and-trade-offs)
11. [Operational ownership](#11-operational-ownership)

---

## 1. Purpose

This document proposes using **Amazon Managed Service for Prometheus (AMP)** for metrics storage and querying, together with **Amazon Managed Grafana (AMG)** for dashboards and visualisation. A Prometheus-compatible collector is required to gather metrics from Bremitt services and forward them to AMP. A separate logging service is required for application and infrastructure logs; Amazon CloudWatch Logs is presented as a candidate, subject to squad approval.

> This document is for squad discussion and approval. It does **not** authorise deployment, AWS resource creation, changes to shared environments, or changes to application code.

## 2. Context

Bremitt's Reliability Squad needs monitoring that supports visibility into API availability, FX quote response time, payout success and callback processing time. Engineers need to inspect service metrics, review application and infrastructure logs, visualise trends and receive alerts when agreed reliability conditions are breached.

The Sprint 1 milestone brief identifies two approaches for consideration: self-hosted Prometheus, Grafana and Loki on EKS, or Amazon Managed Prometheus and Grafana. This record documents Option 2 so the squad can evaluate the managed-services approach against its operational requirements, AWS environment, skills, security expectations and budget.

## 3. Decision proposed

Use Amazon Managed Service for Prometheus as the metrics backend and Amazon Managed Grafana as the dashboard and visualisation service, subject to confirmation that the required AWS services, region, permissions and budget are available. Use an approved Prometheus-compatible collector or AWS-supported collection method to discover and scrape application/platform metrics and remote-write them to AMP.

For logs, make a **separate explicit decision**. Amazon CloudWatch Logs is a candidate AWS-native destination for application and infrastructure logs, but AMP and AMG alone do not provide the complete log collection and storage pipeline provided by the self-hosted Prometheus/Grafana/Loki option. The squad must confirm the log destination and whether logs need to be explored from Grafana.

## 4. Proposed logical architecture

```mermaid
flowchart TB
    SRC["Bremitt services / platform workloads"]

    subgraph METRICS["Metrics path"]
        direction TB
        M1["/metrics endpoints &<br/>infrastructure metrics"]
        COL["Prometheus-compatible collector"]
        AMP[("Amazon Managed Prometheus<br/>(AMP workspace)")]
        AMG["Amazon Managed Grafana<br/>(AMG workspace)"]
        DASH["Dashboards / metric exploration"]
        ALERT["Alert rules →<br/>team notification channel"]
        M1 --> COL
        COL -- "remote write<br/>(IAM-authorised)" --> AMP
        AMP -- "PromQL data source" --> AMG
        AMG --> DASH
        AMG --> ALERT
    end

    subgraph LOGGING["Logs path — separate decision required"]
        direction TB
        L1["Application / infrastructure logs"]
        LCOL["Approved log collector"]
        CWL[("Amazon CloudWatch Logs<br/>(candidate)")]
        LQ["Agreed log query /<br/>dashboard integration"]
        L1 --> LCOL --> CWL --> LQ
    end

    SRC --> M1
    SRC --> L1
    CWL -. "optional data source<br/>(to be confirmed)" .-> AMG

    classDef managed fill:#FF9900,stroke:#232F3E,color:#232F3E
    classDef candidate fill:#f5f5f5,stroke:#999,stroke-dasharray: 5 5
    class AMP,AMG managed
    class CWL,LCOL,LQ candidate
```

> **Logical flow only.** The exact collector, AWS account and region, workspace configuration, log destination, IAM permissions, network access, alert delivery and Grafana log integration must be confirmed with Runtime and the relevant platform owners.

### Responsibility boundary: AWS-managed vs squad-owned

```mermaid
flowchart LR
    subgraph AWS["AWS-managed (service operation)"]
        A1["AMP metrics storage & query engine"]
        A2["AMG Grafana server infrastructure"]
        A3["CloudWatch Logs storage (if approved)"]
    end
    subgraph SQUAD["Bremitt-owned (configuration & use)"]
        S1["Instrumentation of services"]
        S2["Collector deployment & scrape config"]
        S3["Workspace setup, IAM & access policies"]
        S4["Dashboards, alert rules & runbooks"]
        S5["Retention, cardinality & cost reviews"]
    end
    SQUAD -- "configures / consumes" --> AWS
```

## 5. Component responsibilities

| Component | Responsibility | Key design considerations |
|---|---|---|
| **Amazon Managed Service for Prometheus (AMP)** | Receives, stores and queries Prometheus-compatible time-series metrics. | Workspace setup, ingestion method, remote-write permissions, quotas, retention, metric cardinality and cost. |
| **Amazon Managed Grafana (AMG)** | Provides dashboards and visualisation for metrics from AMP. | Workspace access, authentication, role-based permissions, data-source configuration and dashboard provisioning. |
| **Prometheus-compatible collector** | Discovers and scrapes approved metrics endpoints and sends metrics to AMP. | Collector choice, scrape configuration, service discovery, IAM permissions, resource usage and coverage. |
| **Amazon CloudWatch Logs (candidate)** | Provides a possible AWS-native destination for application and infrastructure logs. | Must be approved separately; configure log sources, groups, retention, permissions, cost and query access. |
| **Alerting integration** | Routes actionable alerts to the squad's agreed notification channel. | Confirm where rules are evaluated, severity, ownership, deduplication, routing and runbooks. |

## 6. Monitoring scope and proposed indicators

The following are **candidate** indicators to support the squad's SLI/SLO work. They are not approved targets. Service owners and Assurance should agree the exact definitions, measurement windows, exclusions and thresholds.

| Service area | Candidate indicator | Example dashboard view |
|---|---|---|
| **API availability** | Successful eligible requests / total eligible requests; request rate and error rate. | Availability over time, 4xx/5xx rates and request volume. |
| **FX quote speed** | Latency distribution, especially p50/p95/p99; percentage within the agreed response target. | Quote latency percentiles and slow-request trend. |
| **Payout success** | Successful payout attempts / eligible payout attempts; failure reasons. | Success rate, failure count and error categories. |
| **Callback processing** | Processing delay/queue age and percentage completed within the agreed time. | Callback backlog, processing latency and retry/failure trend. |

## 7. Alerting approach

Alert rules should be configured using the squad-approved SLIs and thresholds. The squad must confirm whether alert evaluation and notification will use Amazon Managed Grafana alerting, AMP-compatible alerting arrangements or an existing approved platform. Alerts should be routed to the notification channel selected by the squad. Each actionable alert should identify the affected service, observed condition, severity, owner or escalation path, and a link to a runbook or dashboard.

```mermaid
flowchart LR
    SLI["Squad-approved SLIs<br/>& thresholds"]
    EVAL{"Rule evaluation<br/>(to be confirmed)"}
    O1["AMG alerting"]
    O2["AMP-compatible alerting"]
    O3["Existing approved platform"]
    NOTIF["Squad notification channel"]
    PAY["Alert payload:<br/>• affected service<br/>• observed condition<br/>• severity<br/>• owner / escalation path<br/>• runbook / dashboard link"]

    SLI --> EVAL
    EVAL --> O1 & O2 & O3
    O1 & O2 & O3 --> NOTIF --> PAY
```

Candidate alert conditions:

- API availability or error rate breaches an agreed threshold.
- FX quote latency exceeds the agreed limit for a sustained period.
- Payout failure rate increases beyond the agreed threshold.
- Callback queue age or processing delay exceeds the agreed limit.
- A metrics scrape target becomes unavailable or metrics ingestion fails.
- Monitoring workspace, query, quota or cost indicators require attention.
- The separately selected logging pipeline stops delivering logs or approaches its agreed capacity.

## 8. Storage, availability and resilience

- AMP and AMG are managed AWS services, reducing the need for the squad to operate the underlying metrics-storage and Grafana server infrastructure.
- Confirm the current AMP retention characteristics, quotas, regional availability and service limits before finalising the design.
- Agree metrics retention and, separately, log retention for the selected logging service. Do not assume both services have the same retention policy.
- Monitor ingestion health, scrape failures, missing metrics, query performance, workspace quotas and relevant AWS service health.
- Define how dashboards, collector configuration, alert rules and other configuration will be version-controlled and restored.
- Confirm the required regional resilience, recovery expectations and any cross-account or cross-region needs with the AWS/platform owners.
- Review metric cardinality, scrape frequency and log volume regularly to manage performance and cost.

## 9. Security and access control

- Use AWS IAM and the approved identity-federation approach to control access to AMP and AMG.
- Grant collectors only the permissions required to write metrics to the intended AMP workspace.
- Restrict Grafana workspace access to authorised users and apply team roles and least-privilege permissions.
- Use approved network controls and private access patterns where supported and required by Bremitt security standards.
- Store credentials and tokens in an approved secret-management mechanism; do not commit secrets to Git.
- Avoid logging passwords, access tokens, payment credentials, customer personal information or sensitive financial data.
- Restrict access to logs and dashboards according to operational need and define audit expectations.

```mermaid
flowchart LR
    IDP["Approved identity federation"] --> AMGW["AMG workspace<br/>(team roles, least privilege)"]
    COLR["Collector<br/>(IAM role: remote-write only)"] --> AMPW["AMP workspace"]
    AMGW -- "IAM-authorised query" --> AMPW
    SM["Approved secrets manager"] -. "tokens / credentials" .-> COLR
```

## 10. Advantages and trade-offs

| Potential benefits | Costs / risks / trade-offs |
|---|---|
| Reduces the need to install, patch, upgrade and scale the Prometheus metrics backend and Grafana server infrastructure. | AWS service charges apply and can grow with metrics ingestion, queries, users and log volume. |
| Integrates with AWS identity, access-management and platform services. | The team still owns instrumentation, collector configuration, workspace setup, access policies and alert design. |
| Prometheus-compatible metrics support familiar metric conventions and query workflows. | A collector is still required; incorrect discovery or remote-write configuration can leave gaps in monitoring. |
| Allows the Reliability Squad to focus more on SLOs, dashboards, alerts and runbooks. | AMP and AMG do not by themselves provide a complete centralised log pipeline; a separate logging decision is required. |
| Reduces infrastructure-management effort for core metrics and dashboards. | Creates dependency on AWS service availability, supported regions, quotas and service-specific configuration. |

## 11. Operational ownership

The Reliability Squad should nominate an owner for monitoring design and define who handles collector configuration, dashboards, alert-rule changes, access requests, cost reviews and monitoring incidents. Application/service squads should own the correctness of their instrumentation and service-level dashboards. Runtime/platform owners should confirm AWS account and region, IAM, networking, EKS integration and any CloudWatch Logs configuration. The squad should also identify who owns the selected log pipeline.

| Owner | Responsibilities |
|---|---|
| **Reliability Squad** (nominated monitoring-design owner) | Collector configuration, dashboards, alert-rule changes, access requests, cost reviews, monitoring incidents. |
| **Application / service squads** | Correctness of their instrumentation and service-level dashboards. |
| **Runtime / platform owners** | AWS account and region, IAM, networking, EKS integration, CloudWatch Logs configuration. |
| **To be identified** | Owner of the selected log pipeline. |
