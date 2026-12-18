---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "No room at the parcel locker? Multi-period vehicle routing with stochastic pickup times"
description: "This paper studies the multi-period vehicle routing problem with parcel lockers under stochastic customer pickup times, where compartment capacities are bounded across horizons via joint chance constraints. The authors prove that under unit demands and i.i.d. dwell times, locker reliability factorises, enabling a logarithmic transformation into a linear risk-budget constraint. By combining column generation, deterministic resource-constrained pricing, and exact integer optimisation, the proposed route-based method certifies optimality across all test instances and significantly outperforms standard compact formulations."
resource: "https://arxiv.org/abs/2612.14527"
tags:
  - "vehicle-routing-problem"
  - "combinatorial-optimization"
  - "last-mile-delivery"
timestamp: "2026-12-18T10:56:57Z"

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
  - name: "dependent-pickup-times-locker-routing-extension"
    description: "Investigate extending exact chance-constrained vehicle routing frameworks to account for statistically dependent or heterogeneous customer pickup times, moving beyond independent and identically distributed dwell-time assumptions."
skill: "GeneralMLSkill"
processed_at: "2026-12-18T10:56:57Z"
created_at: "2026-12-18T10:56:57Z"
---

# No room at the parcel locker? Multi-period vehicle routing with stochastic pickup times

**Authors**: Ze Zhou, Balaźs Kulcsár
**Date**: 2026-12-09
**Paper ID**: [openalex:2612.14527](https://arxiv.org/abs/2612.14527)

## Summary

This paper studies the multi-period vehicle routing problem with parcel lockers under stochastic customer pickup times, where compartment capacities are bounded across horizons via joint chance constraints. The authors prove that under unit demands and i.i.d. dwell times, locker reliability factorises, enabling a logarithmic transformation into a linear risk-budget constraint. By combining column generation, deterministic resource-constrained pricing, and exact integer optimisation, the proposed route-based method certifies optimality across all test instances and significantly outperforms standard compact formulations.

## Key Contributions

- Formulated the multi-period vehicle routing problem with parcel lockers under stochastic customer pickup times and joint chance-constrained compartment availability.
- Proved that under unit parcel demands and i.i.d. dwell times, locker reliability factorises across lockers and depends only on daily deposit counts.
- Developed an exact solution approach combining column generation, a deterministic resource-constrained pricing problem, and a linear risk-budget reformulation.
- Demonstrated through 40 benchmark instances that the route-based method certifies optimality for all instances within time limits and reduces aggregate computing time by 89.4% compared to standard compact formulations.

## Limitations

The route-based method incurs higher memory consumption than compact mixed-integer formulations.

## Open Questions & Future Work

- [[dependent-pickup-times-locker-routing-extension]]

## Archivist Review

The candidate open question 'dependent-pickup-times-extension' is a duplicate of the existing vault entry 'dependent-pickup-times-locker-routing-extension'. No novel reusable concepts or datasets met the strict vault standards.

### Approved Open Questions
- Handling Dependent Pickup Times: Real-world parcel delivery systems face regional weather and demand shocks that induce strong correlations, making dependent pickup extensions vital for scalable and robust routing.

### Rejected Candidates
- [open_question] Handling Dependent Pickup Times (`dependent-pickup-times-extension`) - duplicate_existing: Duplicate of existing vault entry 'dependent-pickup-times-locker-routing-extension'.

## Links

- [Abstract](https://arxiv.org/abs/2612.14527)
- [PDF](https://arxiv.org/pdf/2612.14527)

