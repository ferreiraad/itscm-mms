---
title: Disaster Recovery Control Plane
description: A unified, continuously reconciled view of recovery readiness.
hide:
  - navigation
  - toc
---

<div class="hero" markdown>

# Disaster Recovery Control Plane

**Recovery stops being a promise.**

The Disaster Recovery Control Plane turns repositories, cloud environments, clusters, backups, and policies into a verifiable view of **recovery readiness**—without taking authority over its domain away from any system.

[Explore the architecture](architecture/control-plane.md){ .md-button .md-button--primary }
[Explore the simulations](operations/pipelines.md){ .md-button }

</div>

<div class="metric-grid" markdown>
<div class="metric-card" markdown>
**FSoT**
Authority distributed by domain
</div>
<div class="metric-card" markdown>
**ITSCM**
Services, criticality, RTO, and RPO
</div>
<div class="metric-card" markdown>
**GCP-first**
Cloud extensible through adapters
</div>
<div class="metric-card" markdown>
**Evidence-driven**
Every test produces auditable proof
</div>
</div>

## A unified operational view

The product does not try to copy every system into one repository. It maintains an operational index and a dependency graph that are continuously reconciled with authoritative sources.

```joint
flowchart LR
  subgraph S[AUTHORITATIVE SOURCES]
    GH[GitHub<br/>plans and desired state]
    TF[Terraform backend<br/>runtime state]
    GC[GCP APIs<br/>cloud actual state]
    KA[Kubernetes API<br/>cluster actual state]
    ES[Evidence store<br/>immutable proof]
  end

  subgraph C[DR CONTROL PLANE]
    D[Discover]
    N[Normalize]
    X[Correlate]
    P[Evaluate policy]
    O[Orchestrate]
    V[Validate and prove]
    D --> N --> X --> P --> O --> V
  end

  GH --> D
  TF --> D
  GC --> D
  KA --> D
  V --> ES

  classDef source fill:#f4f4f4,stroke:#c0000d,color:#1d1d1b,stroke-width:2px;
  classDef core fill:#fbe6e8,stroke:#e30613,color:#1d1d1b,stroke-width:2px;
  class GH,TF,GC,KA,ES source;
  class D,N,X,P,O,V core;
```

## From inventory to recovery

1. **Discover:** read only authorized repositories, GCP assets, and Kubernetes objects.
2. **Correlate:** connect the service, owner, code, Terraform module, project, cluster, workload, database, and backup.
3. **Assess:** compare RTO/RPO, freshness, drift, dependencies, controls, and the latest test.
4. **Plan:** build a recovery DAG frozen at immutable revisions.
5. **Execute:** apply idempotent phases with approvals, guardrails, timeouts, and health gates.
6. **Prove:** produce signed evidence outside the recovered failure domain.

!!! info "Current status"
    The repository contains mock pipelines with no credentials or external mutations. They validate contracts, ordering, metrics, guardrails, and the evidence format before real adapters are implemented.

## Who it is for

- leaders who need to demonstrate service continuity;
- platform teams responsible for GCP, GKE, Terraform, and GitOps;
- SREs who need to test runbooks repeatedly;
- risk, audit, and compliance teams that need traceable evidence;
- application owners who need visibility into dependencies and readiness.

## Explore by goal

| I want to understand… | Read next |
| --- | --- |
| product positioning and boundaries | [Product overview](product/overview.md) |
| why GitHub does not contain the whole truth | [Federated Source of Truth](architecture/federated-source-of-truth.md) |
| how inventory becomes a dependency graph | [Inventory and dependencies](architecture/inventory.md) |
| how CRDs and the Operator participate in recovery | [CRDs and Operator](kubernetes/crds-and-operator.md) |
| how pipelines simulate scenarios without risk | [Pipelines](operations/pipelines.md) |
| how RTO/RPO are measured and proven | [Evidence](operations/evidence.md) |
