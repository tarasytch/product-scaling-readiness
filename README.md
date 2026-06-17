# Product Scaling Readiness Program

A program management framework for making enterprise software products ready for business scaling. Covers the full lifecycle from installation to ongoing operation, with a focus on enabling self-deployment and reducing dependency on vendor support teams.

## Problem Statement

Enterprise on-premises software products often have deployment cycles that are too long and operationally expensive to scale:

| Product Type | Typical Total Cycle | Installation Phase |
|---|---|---|
| Private Cloud | ~6 months | ~1 month |
| Object Storage | 3–5 months | 1–2 months |
| EDMS / Workflow | 6+ months | 1–1.5 months |
| Data Platform (base) | ~3 months | ~1 month |
| Distributed DB | 8–12 months | — |

**Root causes identified:**

1. Implementation cycles are too long to scale without proportional headcount growth
2. Each deployment requires significant involvement from vendor engineering teams
3. Partners cannot deploy independently without vendor support
4. Clients cannot operate or scale products without escalating to vendor support on most issues
5. No baseline monitoring metrics or operational runbooks available to clients/partners
6. No centralized distribution point; no SLA on obtaining a build
7. Distributed builds with no version inventory or adequate documentation
8. Simultaneous deployment capacity limited to a handful of instances
9. No single point for distribution and documentation; self-deploy is not possible

**Consequences:**

- Client/partner cannot obtain a product build independently
- Client/partner cannot operate or scale products without vendor involvement
- Clients abandon the product due to long and complex onboarding cycles

---

## Program Goal

> **Enable self-deployment and operation of products by clients and partners — without requiring vendor engineering involvement.**

Three strategic objectives:

1. **Enable self-deployment & operation** — clients and partners can install, configure, and run products independently
2. **Top-of-partner-list positioning** — product quality and documentation make the product the preferred choice for partners
3. **Grow customer base faster than operational costs** — decoupled growth curve

---

## Strategic Tracks

The program is structured into four parallel tracks:

### Track 1: Self-Deployer / BaseInfra

**Problem:** Installation requires vendor SRE participation; infrastructure preparation alone takes up to a quarter.

**Approach:**
- Standardized base infrastructure layer (Kubernetes, storage, networking) that deploys uniformly across all products
- Self-service deployment tool (CLI/binary) that automates application deployment on top of BaseInfra
- Automated pre-install readiness checks (access, disk, hypervisor, network)
- Two-phase deployment: base infrastructure → application layer

**KPIs:**
- 80% of users self-deploy in under X days
- 80% self-configure in under 24 hours
- New server up and running in under 4 hours

---

### Track 2: Customer Portal / Distribution

**Problem:** No single distribution point. Build delivery has no SLA. Teams use ad-hoc channels (email, messengers, direct links). No inventory of what versions exist.

**Approach:**
- Centralized artifact repository as the single source of truth for all product builds
- Automated release pipeline: build → security scan → signing → publish → client access
- Customer/partner self-registration with tiered access (all internal accounts auto-provisioned; external users verified)
- Release card workflow: draft → sign-off → automated publish
- Distribution and documentation bundled in the same release artifact

**KPIs:**
- 90% of customers self-register
- 80% of customers download from catalog
- 50% of commercial offers self-generated
- 75% self-pay

**Distribution access model:**

| User type | Access |
|---|---|
| Internal team | Automatic, all builds |
| Partners | Verified access, controlled scope |
| External clients | Sales-verified, specific builds |

---

### Track 3: Shift Right (Release Documentation & L1/L2 Handoff)

**Problem:** Most client issues escalate to L3/L4 engineering. Partners escalate due to incomplete or absent documentation. ~17% of L1/L2 tickets escalate further, consuming significant engineering capacity.

**Root cause:** Products are released without a standard documentation set. L1/L2 cannot resolve common issues without documentation, runbooks, or known-issue lists.

**Approach:**
- Mandatory documentation artifacts as part of every release (treated same as code — no release without docs)
- Standard artifact set per release:
  - Installation Guide / Self-Deploy Guide
  - Upgrade Guide (version path)
  - Administrator Guide
  - Release Notes (changelog)
  - Sizing Guide
  - Known Issues list
  - Operational Playbooks
- Automated documentation completeness check in the release pipeline
- Quarterly Top-5 analysis of recurring support escalation categories per product; product teams commit to eliminating top categories each quarter

**KPIs:**
- 80% of customer requests handled at L1/L2 (no escalation)
- Quarterly Top-5 support categories change composition by ≥3 of 5 positions each quarter

---

### Track 4: Event House / Common Observability

**Problem:** No standardized observability across products. Incident diagnosis requires deep product expertise. Log volume makes root cause analysis slow.

**Approach:**
- Common observability infrastructure deployed alongside each product installation
- All products emit metrics/logs in standardized format
- Unified incident root cause analysis across products
- Reduces time-to-diagnosis and L3/L4 involvement in incidents

**KPIs:**
- 80% of L1/L2 requests handled without L3 escalation (shared target with Shift Right)

---

## Product Readiness Properties

A product is considered ready for scaling when it demonstrates all six properties:

| Property | Definition |
|---|---|
| Observability | Built-in metrics, logs, and alerts for proactive issue detection |
| Scaling | Horizontal scaling without architectural changes |
| Self-deploy | Client/partner installs without vendor participation |
| Self-healing | Automatic recovery from component failures |
| Rolling update | Safe, zero-downtime updates for all clients simultaneously |
| Customization | Configurable without forking or vendor modification |

---

## Expected Outcomes

| Metric | Target |
|---|---|
| New customer self-registration | 90% |
| Product available for download in portal | 100% |
| Client self-installs within 30 days | 80% |
| Configuration change time | 24 hours |
| Partner self-installs within 14 days | 80% |

---

## Program Structure

The program runs as a cross-functional initiative with dedicated tracks, each owning a specific part of the product readiness lifecycle:

```
Program Lead
    ├── Track: Self-Deployer / BaseInfra
    ├── Track: Customer Portal / Distribution
    ├── Track: Shift Right (Docs + Support Handoff)
    └── Track: Event House (Observability)
```

Each track has a Tech Lead, Project Lead, and engineering team. Track delivery is timeboxed to quarterly milestones with hard commit requirements (no soft commitments on deliverables).

---

## Key Learnings

- **Partners escalate because of missing docs, not missing features.** Partner feedback consistently identified documentation gaps — no release notes, no sizing guide, no roadmap — as the primary blocker to independent deployment. Documentation is a product, not an afterthought.
- **Top-5 by volume ≠ Top-5 by cost.** Ranking recurring issues by ticket count and by engineering effort (hours) produces radically different lists. Optimizing for count can mean working on noise rather than real operational pain.
- **Self-deployment requires a lifecycle view, not just an installer.** An installer solves Day 1. Self-deployment requires covering Day 2+: upgrades, rollbacks, configuration changes, incident diagnosis — all without vendor involvement.
- **Distribution is an engineering problem first.** Building a portal UI before solving the pipeline (build → sign → scan → publish → access) puts the cart before the horse.

---

## Related Repositories

- [sli-slo-framework](https://github.com/tarasytch/sli-slo-framework) — SLI/SLO methodology across IaaS and PaaS
- [openstack-dr-playbook](https://github.com/tarasytch/openstack-dr-playbook) — DR process and escalation matrix
- [vktech-dc-migration](https://github.com/tarasytch/vktech-dc-migration) — Large-scale DC migration methodology

---

## Contact

Andrey Bogatyrev — Program / Project Manager  
i@abogatyrev.com · [abogatyrev.com](https://abogatyrev.com)
