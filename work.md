---
layout: page
title: Work
---
## Revenue Optimization for Standalone Battery Systems
**Context**

Grid-scale batteries participate in multiple markets—energy, ancillary services,
and bilateral contracts. Naive arbitrage fails once operational limits, market
coupling, and degradation are modeled.

**Core Challenge**

Maximize long-horizon revenue while respecting:
- Power & energy limits
- Efficiency & degradation
- Market-specific rules
- Temporal coupling across horizons

**Approach**
- Market abstraction layer
- Mixed-integer optimization for horizon planning
- Rolling dispatch with state reconciliation
- Constraint-first modeling philosophy

**Design Trade-offs**
- Optimality vs. runtime
- Horizon length vs. forecast error
- Determinism vs. robustness

**Outcome**

A production-grade optimizer capable of operating across real markets with
stable dispatch and explainable decisions.
*(Details are anonymized and IP-safe.)*
---
## Hybrid Renewable + Storage Dispatch
**Context**

Hybrid plants introduce coupling between intermittent generation and storage.
Decisions are no longer independent.

**Core Challenge**

Jointly optimize:
- Renewable export
- Storage charging
- Market commitments
- Grid constraints

**Approach**
- Co-optimized plant model
- Constraint harmonization across assets
- Market-aware plant-level dispatch

**Insight**

The system stops being a “battery problem” or a “solar problem”—it becomes a
*plant economics* problem.