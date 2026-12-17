---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "No room at the parcel locker? Multi-period vehicle routing with stochastic pickup times"
description: "This paper studies the multi-period vehicle routing problem with parcel lockers and stochastic customer pickup times, where locker compartments remain occupied until collected and pose multi-day capacity constraints. The authors prove that joint reliability factorises across lockers under mild assumptions, allowing an exact finite dynamic program and a logarithmic transformation into a linear risk-budget constraint. By combining column generation, resource-constrained pricing, and integer optimisation, the proposed route-based method solves and certifies optimality for all tested problem instances within 3,600 seconds, outperforming standard compact formulations."
resource: "https://arxiv.org/abs/2612.14527"
tags:
  - "vehicle-routing-problem"
  - "last-mile-delivery"
  - "stochastic-demands"
  - "combinatorial-optimization"
timestamp: "2026-12-17T11:23:41Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Ze Zhou"
  - literal: "Balazs Kulcsar"
issued:
  date-parts:
    - [2026, 12, 9]

# Domain-specific custom fields
paper_id: "2612.14527"
paper_source: "openalex"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  - name: "dependent-pickup-times-locker-routing-extension"
    description: "Investigating how to model and solve multi-period vehicle routing problems with parcel lockers under statistically dependent or heterogeneous pickup times, as well as evaluating the sample-based formulation beyond independent and identically distributed dwell-time assumptions."
skill: "GeneralMLSkill"
processed_at: "2026-12-17T11:23:41Z"
created_at: "2026-12-17T11:23:41Z"
---

# No room at the parcel locker? Multi-period vehicle routing with stochastic pickup times

**Authors**: Ze Zhou, Balazs Kulcsar
**Date**: 2026-12-09
**Paper ID**: [openalex:2612.14527](https://arxiv.org/abs/2612.14527)

## Summary

This paper studies the multi-period vehicle routing problem with parcel lockers and stochastic customer pickup times, where locker compartments remain occupied until collected and pose multi-day capacity constraints. The authors prove that joint reliability factorises across lockers under mild assumptions, allowing an exact finite dynamic program and a logarithmic transformation into a linear risk-budget constraint. By combining column generation, resource-constrained pricing, and integer optimisation, the proposed route-based method solves and certifies optimality for all tested problem instances within 3,600 seconds, outperforming standard compact formulations.

## Key Contributions

- Formulated the multi-period vehicle routing problem with parcel lockers and stochastic customer pickup times, bounding locker overflow probability using a joint chance constraint over an extended horizon.
- Proved that under unit parcel demands and independent, identically distributed dwell times, each locker's reliability depends only on daily deposit counts and joint reliability factorises across lockers.
- Developed a compact mixed-integer formulation and an equivalent route-based reformulation via a logarithmic transformation of the joint chance constraint into a single linear risk-budget constraint.
- Demonstrated through 40 instances (40-60 customers, 4-6 lockers) that a column generation and deterministic resource-constrained pricing approach certifies optimality for all instances within a 3,600-second limit and reduces aggregate capped computing time by 89.4%.

## Limitations

The route-based method incurs higher memory usage compared to the compact formulation.

## Open Questions & Future Work

- [[dependent-pickup-times-locker-routing-extension]]

## Archivist Review

The paper presents an advanced operations research method for multi-period vehicle routing with stochastic parcel locker pickup times. The concept is too specialized and paper-local for a standalone vault note, but the open question regarding dependent and heterogeneous pickup times is approved as it addresses a structural bottleneck in stochastic routing models.

### Approved Open Questions

### Rejected Candidates
- [concept] Multi-Period Vehicle Routing with Stochastic Pickup Times (`multi-period-vehicle-routing-with-stochastic-pickup-times`) - paper_local: Too paper-specific and narrow to warrant a permanent standalone vault note compared to broader combinatorial optimization paradigms.

## Links

- [Abstract](https://arxiv.org/abs/2612.14527)
- [PDF](https://arxiv.org/pdf/2612.14527)

