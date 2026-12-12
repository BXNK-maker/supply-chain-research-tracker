---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "No room at the parcel locker? Multi-period vehicle routing with stochastic pickup times"
description: "This paper investigates the multi-period vehicle routing problem with parcel lockers under stochastic customer collection times, addressing locker capacity limits via a joint chance constraint. By proving that locker reliability factorises under mild assumptions, the authors develop a finite dynamic program and a logarithmic transformation that converts the joint chance constraint into a linear risk-budget constraint. They introduce a route-based reformulation solved via column generation and integer optimisation with exact reliability certification, achieving significant computational speedups and proving optimality across all benchmark instances."
resource: "https://arxiv.org/abs/2612.14527"
tags:
  - "last-mile-delivery"
  - "vehicle-routing-problem"
  - "stochastic-demands"
timestamp: "2026-12-12T20:19:49Z"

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
  []
datasets:
  []
open_questions:
  - name: "stochastic-vrp-lockers-future-directions"
    description: "Future work should investigate the extension of multi-period vehicle routing models with stochastic pickup times to handle statistically dependent or heterogeneous dwell-time distributions, explore stronger valid inequalities for the fractional level structure of the master problem, and develop selective branching strategies to alleviate the computational and memory bottlenecks associated with integer optimisation over completed column pools in larger locker networks."
skill: "GeneralMLSkill"
processed_at: "2026-12-12T20:19:49Z"
created_at: "2026-12-12T20:19:49Z"
---

# No room at the parcel locker? Multi-period vehicle routing with stochastic pickup times

**Authors**: Ze Zhou, Balaźs Kulcsár
**Date**: 2026-12-09
**Paper ID**: [openalex:2612.14527](https://arxiv.org/abs/2612.14527)

## Summary

This paper investigates the multi-period vehicle routing problem with parcel lockers under stochastic customer collection times, addressing locker capacity limits via a joint chance constraint. By proving that locker reliability factorises under mild assumptions, the authors develop a finite dynamic program and a logarithmic transformation that converts the joint chance constraint into a linear risk-budget constraint. They introduce a route-based reformulation solved via column generation and integer optimisation with exact reliability certification, achieving significant computational speedups and proving optimality across all benchmark instances.

## Key Contributions

- Proposes a multi-period vehicle routing problem formulation with parcel lockers and stochastic pickup times, bounding locker overflow via a joint chance constraint.
- Proves that under unit demands and i.i.d. dwell times, locker reliability factorises across lockers and depends solely on daily deposit counts.
- Develops a compact mixed-integer formulation and a route-based reformulation strengthened by an assignment-level convex hull, solved via column generation with a deterministic resource-constrained pricing problem.
- Certifies optimality on all 40 test instances (40-60 customers, 4-6 lockers) within 3,600 seconds, reducing aggregate capped computing time by 89.4% compared to commercial solvers on the compact formulation.

## Limitations

Higher memory usage for the route-based reformulation compared to the compact formulation.

## Open Questions & Future Work

- [[stochastic-vrp-lockers-future-directions]]

## Archivist Review

Applied strict standards for the vault. No concepts met the high bar for permanent standalone reusable ML methodology. The open question is tied to a very specific operations research routing problem rather than general machine learning.

### Approved Open Questions
- Extensions and Scalability in Stochastic Locker Routing: Several directions remain open. The exact representation relies on exchangeable parcels and independent lockers... Further experiments with dependent or heterogeneous pickup times would assess the sampled formulation beyond the assumptions used in the present study. On the algorithmic side, the memory requirements of integer optimisation over the completed pool and the growth of the trajectory menus with the number of delivery days are the main obstacles to larger locker networks, and stronger valid inequalities for the fractional level structure of the master problem, together with an evaluation of selective branching, are natural next steps.

### Rejected Candidates
- [open_question] Extensions and Scalability in Stochastic Locker Routing (`stochastic-vrp-lockers-future-directions`) - paper_local: The open question is too specialized and paper-local to multi-period vehicle routing with parcel lockers and stochastic dwell times, lacking broader applicability across general machine learning research.

## Links

- [Abstract](https://arxiv.org/abs/2612.14527)
- [PDF](https://arxiv.org/pdf/2612.14527)

