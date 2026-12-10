---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "No room at the parcel locker? Multi-period vehicle routing with stochastic pickup times"
description: "This paper studies the multi-period vehicle routing problem with parcel lockers and stochastic customer pickup times, where joint chance constraints bound locker overflow over an extended horizon. The authors prove that joint reliability factorises across lockers under certain conditions, enabling exact occupancy probability evaluation via finite dynamic programming and a linear risk-budget transformation. They propose both a compact mixed-integer formulation and a route-based column generation framework strengthened by an assignment-level convex hull. Experiments on benchmark instances show that the route-based approach achieves superior scalability and optimality certification compared to standard compact formulations."
resource: "https://arxiv.org/abs/2612.14527"
tags:
  - "last-mile-delivery"
  - "vehicle-routing-problem"
  - "stochastic-demands"
  - "combinatorial-optimization"
timestamp: "2026-12-10T20:29:28Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Ze Zhou"
  - literal: "Balázs Kulcsár"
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
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-10T20:29:28Z"
created_at: "2026-12-10T20:29:28Z"
---

# No room at the parcel locker? Multi-period vehicle routing with stochastic pickup times

**Authors**: Ze Zhou, Balázs Kulcsár
**Date**: 2026-12-09
**Paper ID**: [openalex:2612.14527](https://arxiv.org/abs/2612.14527)

## Summary

This paper studies the multi-period vehicle routing problem with parcel lockers and stochastic customer pickup times, where joint chance constraints bound locker overflow over an extended horizon. The authors prove that joint reliability factorises across lockers under certain conditions, enabling exact occupancy probability evaluation via finite dynamic programming and a linear risk-budget transformation. They propose both a compact mixed-integer formulation and a route-based column generation framework strengthened by an assignment-level convex hull. Experiments on benchmark instances show that the route-based approach achieves superior scalability and optimality certification compared to standard compact formulations.

## Key Contributions

- Proved that under unit parcel demands and independent, identically distributed dwell times, locker reliability depends only on daily deposit counts and joint reliability factorises across lockers.
- Developed a finite dynamic program to evaluate occupancy probabilities exactly alongside a logarithmic transformation converting the joint chance constraint into a linear risk-budget constraint.
- Formulated a compact mixed-integer program and a route-based column generation reformulation strengthened by an assignment-level convex hull for multi-period vehicle routing with stochastic parcel pickup times.
- Demonstrated that the route-based method certifies optimality for all 40 test instances within 3,600 seconds, reducing aggregate capped computing time by 89.4% compared to the commercial solver on the compact formulation.

## Limitations

The route-based reformulation incurs significantly higher memory usage compared to the compact formulation.

## Archivist Review

Applied strict selectivity criteria. The only proposed candidate is an operational extension specific to stochastic vehicle routing with parcel lockers, which does not rise to the level of a high-impact foundational research question for the vault.

### Rejected Candidates
- [open_question] Dependent and Heterogeneous Pickup Times (`dependent-heterogeneous-pickup-times`) - low_impact: This is an incremental extension of a specific operational routing model's assumptions rather than a major unresolved bottleneck spanning diverse ML or optimization domains.

## Links

- [Abstract](https://arxiv.org/abs/2612.14527)
- [PDF](https://arxiv.org/pdf/2612.14527)

