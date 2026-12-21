---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "No room at the parcel locker? Multi-period vehicle routing with stochastic pickup times"
description: "This paper studies the multi-period vehicle routing problem with parcel lockers and stochastic customer pickup times, where compartment occupancies persist across days and are bounded by joint chance constraints. The authors prove that joint reliability factorises across lockers under mild assumptions, enabling an exact dynamic program and a logarithmic transformation into a linear risk-budget constraint. By combining column generation, a deterministic resource-constrained pricing problem, and assignment-level convex hulls, the proposed route-based method certifies optimality across all tested instances while significantly reducing computation time compared to standard compact formulations."
resource: "https://arxiv.org/abs/2612.14527"
tags:
  - "vehicle-routing-problem"
  - "last-mile-delivery"
  - "combinatorial-optimization"
  - "stochastic-demands"
timestamp: "2026-12-21T12:33:14Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Ze Zhou"
  - literal: "Balaźs Kulcsár"
issued:
  date-parts:
    - [2026, 12, 9]

# Domain-specific custom fields
paper_id: "2612.14527"
paper_source: "openalex"
architectures:
  []
concepts:
  - name: "multi-period-vehicle-routing-stochastic-pickup-times"
    description: "A vehicle routing problem variant incorporating parcel lockers with stochastic dwell times and joint chance-constrained capacity over multiple periods."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-21T12:33:14Z"
created_at: "2026-12-21T12:33:14Z"
---

# No room at the parcel locker? Multi-period vehicle routing with stochastic pickup times

**Authors**: Ze Zhou, Balaźs Kulcsár
**Date**: 2026-12-09
**Paper ID**: [openalex:2612.14527](https://arxiv.org/abs/2612.14527)

## Summary

This paper studies the multi-period vehicle routing problem with parcel lockers and stochastic customer pickup times, where compartment occupancies persist across days and are bounded by joint chance constraints. The authors prove that joint reliability factorises across lockers under mild assumptions, enabling an exact dynamic program and a logarithmic transformation into a linear risk-budget constraint. By combining column generation, a deterministic resource-constrained pricing problem, and assignment-level convex hulls, the proposed route-based method certifies optimality across all tested instances while significantly reducing computation time compared to standard compact formulations.

## Key Contributions

- Proves that under unit demands and i.i.d. dwell times, each locker's reliability depends only on its daily deposit counts and joint reliability factorises across lockers.
- Develops a finite dynamic program and logarithmic transformation that converts the joint chance constraint into a linear risk-budget constraint.
- Formulates compact mixed-integer and route-based formulations strengthened by an assignment-level convex hull, solved via column generation with a deterministic resource-constrained pricing problem.
- Demonstrates on 40 problem instances (40-60 customers, 4-6 lockers) that the route-based method certifies optimality for all instances within a 3,600-second limit and reduces aggregate capped computing time by 89.4%.

## Limitations

The route-based method incurs higher memory use despite reducing aggregate computing time.

## Key Concepts

- [[multi-period-vehicle-routing-stochastic-pickup-times]]: A vehicle routing problem variant incorporating parcel lockers with stochastic dwell times and joint chance-constrained capacity over multiple periods.

## Archivist Review

The paper proposes a specialized multi-period vehicle routing problem variant with stochastic pickup times and locker capacities. We approved the central concept representing this problem framework while adhering to scarcity guidelines and keeping datasets empty since no named benchmark datasets were provided.

### Approved Concepts
- Multi-Period Vehicle Routing with Stochastic Pickup Times: Introduces a joint chance-constrained vehicle routing formulation that models long-horizon locker capacity limitations and stochastic customer pickup times.

### Rejected Candidates
- [concept] Multi-Period Vehicle Routing with Stochastic Pickup Times (`multi-period-vehicle-routing-stochastic-pickup-times`) - duplicate_existing: Already approved as a core concept.

## Links

- [Abstract](https://arxiv.org/abs/2612.14527)
- [PDF](https://arxiv.org/pdf/2612.14527)

