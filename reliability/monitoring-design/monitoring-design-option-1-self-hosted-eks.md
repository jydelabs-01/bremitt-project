# Bremitt Reliability (Squad 4) — Monitoring Design

## Option 1: Self-hosted Prometheus, Grafana and Loki on Amazon EKS

**Sprint 1 Deliverable — Milestone 1: Monitoring Design**
**Prepared by:** Jide & Oreoluwa

| Field | Value |
|---|---|
| Deliverable | Monitoring architecture design proposal |
| Sprint / Milestone | Sprint 1 — Milestone 1 |
| Architecture option | Option 1: Self-hosted Prometheus, Grafana and Loki on Amazon EKS |
| Document status | **Proposed** — subject to squad review and approval |

---

## Table of contents

1. [Purpose](#1-purpose)
2. [Scope and expected outcome](#2-scope-and-expected-outcome)
3. [Proposed architecture](#3-proposed-architecture)
4. [Deployment design on AWS](#4-deployment-design-on-aws)
5. [Security and access control](#5-security-and-access-control)
6. [Availability, scaling and retention](#6-availability-scaling-and-retention)
7. [Benefits of a self-hosted observability stack on Amazon EKS](#7-benefits-of-a-self-hosted-observability-stack-on-amazon-eks)
8. [Challenges and risks](#8-challenges-and-risks)
9. [Initial monitoring coverage](#9-initial-monitoring-coverage)
10. [Ownership and operational responsibilities](#10-ownership-and-operational-responsibilities)
11. [Open questions requiring team confirmation](#11-open-questions-requiring-team-confirmation)
12. [Proposed decision](#12-proposed-decision)

---

## 1. Purpose

This document presents self-hosted Prometheus, Grafana and Loki on Amazon EKS for the Bremitt Reliability Squad's Sprint 1 monitoring-design milestone. It proposes running Prometheus, Grafana and Loki as self-managed services within Amazon Elastic Kubernetes Service (EKS). The aim is to establish a design for collecting, storing, querying and visualising application metrics and logs so that the team can monitor service health and investigate reliability issues.

## 2. Scope and expected outcome

The Sprint 1 outcome is an agreed and documented monitoring-architecture decision. This document describes the proposed architecture and its operational implications; it does **not** claim that the stack has already been deployed to Bremitt's AWS environment.

- Define the proposed monitoring components and how telemetry flows through them.
- Identify the main AWS/EKS infrastructure and operational requirements.
- Highlight security, availability, scaling, maintenance and cost considerations.
- List the decisions and information that must be confirmed by the relevant Bremitt squads.

## 3. Proposed architecture

Under this option, the observability components (Prometheus, Grafana and Loki) are deployed and operated by Bremitt inside its EKS environment. Prometheus collects time-series metrics, Grafana provides dashboards and exploration, and Loki stores and indexes application logs. Grafana can query both Prometheus and Loki from a single interface.

### Architecture overview

```mermaid
flowchart LR
    subgraph EKS["Amazon EKS cluster"]
        subgraph APPS["Application & platform workloads"]
            SVC["Bremitt services<br/>/metrics endpoints"]
            EXP["Kubernetes / platform exporters<br/>(node, kube-state, etc.)"]
            LOGS["Container logs<br/>(stdout / stderr)"]
        end

        subgraph OBS["observability namespace"]
            PROM["Prometheus<br/>metrics + alert rules"]
            ALLOY["Grafana Alloy<br/>(or approved collector)"]
            LOKI["Loki<br/>log storage & index"]
            GRAF["Grafana<br/>dashboards & explore"]
        end

        PV1[("Persistent volume<br/>Prometheus TSDB")]
        PV2[("Persistent storage<br/>Loki chunks / index")]
    end

    USERS["Authorised engineers"]

    SVC -- "scrape" --> PROM
    EXP -- "scrape" --> PROM
    LOGS -- "tail" --> ALLOY
    ALLOY -- "push" --> LOKI
    PROM --- PV1
    LOKI --- PV2
    GRAF -- "PromQL" --> PROM
    GRAF -- "LogQL" --> LOKI
    USERS -- "internal ingress / LB<br/>+ SSO / auth" --> GRAF
```

### 3.1 High-level telemetry flow

1. **Application and platform workloads:** Bremitt services running in EKS expose application metrics and produce logs.
2. **Metrics collection:** Prometheus scrapes configured application endpoints and Kubernetes/platform exporters.
3. **Log collection:** Grafana Alloy (or another squad-approved collector) reads container logs and forwards them to Loki.
4. **Storage and querying:** Prometheus stores metrics; Loki stores log streams. Retention and persistent storage are configured.
5. **Visualisation and investigation:** Grafana connects to Prometheus and Loki data sources for dashboards, queries and troubleshooting.

```mermaid
sequenceDiagram
    autonumber
    participant W as Workloads (EKS)
    participant P as Prometheus
    participant A as Grafana Alloy
    participant L as Loki
    participant G as Grafana
    participant E as Engineer

    loop Every scrape interval
        P->>W: Scrape /metrics & exporters
        W-->>P: Time-series samples
    end
    loop Continuous
        A->>W: Tail container logs
        A->>L: Push labelled log streams
    end
    E->>G: Open dashboard / Explore
    G->>P: PromQL query
    P-->>G: Metric results
    G->>L: LogQL query
    L-->>G: Log lines
    G-->>E: Correlated metrics + logs view
```

### 3.2 Component responsibilities

| Component | Responsibility | Operational notes |
|---|---|---|
| **Prometheus** | Collects, stores and queries metrics using PromQL. | Configure scrape targets, service discovery, retention, persistent volumes and alert rules. |
| **Grafana** | Displays dashboards and allows users to explore metrics and logs. | Configure authentication, role-based access and Prometheus/Loki data sources. |
| **Loki** | Aggregates and stores log streams for querying. | Define retention, storage backend, resource limits and log-label standards. |
| **Grafana Alloy / collector** | Collects workload logs and forwards them to Loki; can also collect telemetry where agreed. | Deploy with least privilege and restrict access to the Kubernetes/container runtime interfaces. |
| **Amazon EKS** | Hosts and orchestrates the monitoring workloads. | Provide suitable node capacity, networking, storage classes, upgrades and workload scheduling. |

## 4. Deployment design on AWS

- Deploy the monitoring components into a dedicated Kubernetes namespace, for example `observability`, subject to the platform team's naming standards.
- Use Helm charts or another version-controlled deployment method approved by the team. Store configuration, dashboards and alert rules as code in the agreed reliability/baseline repository.
- Use persistent storage for Prometheus and Loki data. The storage class, volume size, backup approach and retention periods must be agreed with the Runtime/Cloud team.
- Expose Grafana through an approved internal access route, such as an internal ingress or load balancer protected by the organisation's authentication and network controls. **Do not expose administrative endpoints publicly.**
- Use Kubernetes service discovery and approved exporters/instrumentation to monitor application workloads and relevant cluster resources.
- Set CPU and memory requests/limits, readiness/liveness probes, pod disruption budgets and scheduling rules appropriate to the cluster capacity.

```mermaid
flowchart LR
    REPO["Reliability / baseline Git repo<br/>Helm values, dashboards,<br/>alert rules as code"]
    CICD["Approved CI/CD or GitOps<br/>deployment method"]
    NS["EKS namespace: observability"]
    SEC["Approved secrets manager"]

    REPO --> CICD --> NS
    SEC -. "credentials injected<br/>(never committed to Git)" .-> NS
```

## 5. Security and access control

- Restrict Grafana access to authorised team members and apply role-based permissions.
- Store credentials and sensitive configuration in an approved secrets-management solution; do not commit secrets to Git.
- Use TLS for user access and service communication where supported and required by Bremitt security standards.
- Apply least-privilege Kubernetes service accounts and AWS IAM permissions. Avoid broad `cluster-admin` permissions for monitoring components.
- Avoid placing secrets, access tokens, payment details or unnecessary personal data in application logs.
- Define who can view, modify and administer dashboards, alert rules, log data and monitoring infrastructure.

## 6. Availability, scaling and retention

Because this option is self-hosted, the Reliability and Runtime teams are responsible for designing and operating the monitoring stack's own reliability. The deployment should avoid a single point of failure where the required service level justifies the additional resources and complexity.

- Agree whether Prometheus, Loki and Grafana require single-replica or highly available deployments for the initial environment.
- Set retention periods based on investigation needs, storage capacity, security requirements and cost.
- Monitor the monitoring stack itself, including scrape failures, ingestion errors, disk usage, memory pressure and component availability.
- Define backup and recovery expectations for persistent data and important Grafana dashboards/configuration.
- Plan capacity based on metric cardinality, log volume, number of workloads and expected growth.

## 7. Benefits of a self-hosted observability stack on Amazon EKS

- Greater control over configuration, deployment versions, data retention and monitoring integrations.
- Prometheus, Grafana and Loki can be tailored to the team's application and Kubernetes environment.
- The stack can be managed as code and integrated with the team's GitOps or CI/CD practices.
- Metrics and logs can be queried through a unified Grafana experience.
- The approach uses widely adopted open-source observability technologies and avoids making the entire monitoring solution dependent on one managed observability service.

## 8. Challenges and risks

| Risk / challenge | Proposed mitigation |
|---|---|
| Operational overhead: the team owns upgrades, patching, scaling and troubleshooting. | Assign clear ownership, document runbooks and automate deployments/upgrades. |
| Storage growth can increase AWS costs or exhaust persistent volumes. | Set retention and capacity alerts; review ingestion volume and storage usage regularly. |
| A monitoring outage can reduce visibility during an application incident. | Design appropriate redundancy, backups and recovery procedures based on agreed criticality. |
| Misconfigured access can expose dashboards or sensitive log data. | Use least privilege, private access, authentication, TLS and log redaction. |
| High metric cardinality or excessive log volume can affect performance. | Define instrumentation and label standards; review noisy metrics and logs. |

## 9. Initial monitoring coverage

The exact service-level indicators and thresholds must be agreed with the service owners and Assurance. The monitoring design should support visibility into the following areas identified for the reliability work:

- API availability and request success/error rates.
- FX quote response time and latency distribution.
- Payout success and failure rates.
- Callback processing time, queue/backlog behaviour and processing failures.
- Infrastructure and Kubernetes health, including pod restarts, resource saturation and node capacity.

```mermaid
mindmap
  root((Initial monitoring coverage))
    API availability
      Request success rate
      Error rate
    FX quote speed
      Response time
      Latency distribution
    Payouts
      Success rate
      Failure rate
    Callbacks
      Processing time
      Queue / backlog
      Processing failures
    Infrastructure & Kubernetes
      Pod restarts
      Resource saturation
      Node capacity
```

> **Note:** This list identifies monitoring coverage areas; it does not define approved SLO targets or alert thresholds. Those values should come from the SLO/SLI work and be reviewed by the relevant service owners and Assurance.

## 10. Ownership and operational responsibilities

- **Reliability Squad:** propose service-level dashboards, alert rules, monitoring conventions and operational runbooks.
- **Runtime / Cloud team:** confirm EKS capacity, AWS networking, storage, IAM and platform deployment standards.
- **Application / service owners:** expose agreed metrics, provide service context and validate that dashboards reflect application behaviour.
- **Security / Assurance:** review access controls, sensitive-log handling, retention and the proposed reliability indicators.

## 11. Open questions requiring team confirmation

- [ ] Is EKS already available for the target environment, and which cluster/namespace should host the stack?
- [ ] What is the approved persistent storage class and backup approach for Prometheus and Loki?
- [ ] What log retention and metrics retention periods are required?
- [ ] Which authentication and ingress/access pattern should Grafana use?
- [ ] Which application metrics endpoints and Kubernetes exporters are available?
- [ ] Will Grafana Alloy be the approved log collector, or does the platform team mandate another collector?
- [ ] What availability level is required for the monitoring stack in the initial release?
- [ ] Is the Sprint 1 deliverable limited to an architecture decision, or is a working EKS deployment also expected?

## 12. Proposed decision

Option 1 is proposed for squad evaluation: self-host Prometheus, Grafana and Loki on Amazon EKS, with a supported collector such as Grafana Alloy forwarding workload logs to Loki. This option offers control and flexibility, but it also creates ongoing operational responsibilities for the team.

> **Decision status: PROPOSED — not yet approved.**
> The Reliability Squad should review this design with Runtime/Cloud, service owners and Assurance, resolve the open questions, and record the accepted decision in the team's architecture decision record (ADR).
