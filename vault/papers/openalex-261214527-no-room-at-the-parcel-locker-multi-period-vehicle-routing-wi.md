---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "No room at the parcel locker? Multi-period vehicle routing with stochastic pickup times"
description: "This paper studies the multi-period vehicle routing problem with parcel lockers under stochastic customer pickup times, where locker compartments remain occupied until collection and create inter-day capacity constraints. By exploiting independence properties, the authors formulate joint chance constraints as a linear risk-budget constraint over precomputed deposit trajectories. They propose an exact column generation approach with deterministic resource-constrained pricing, which outperforms compact mixed-integer formulations by certifying optimality across all evaluated instances and drastically reducing computing time."
resource: "https://arxiv.org/abs/2612.14527"
tags:
  - "vehicle-routing-problem"
  - "last-mile-delivery"
  - "combinatorial-optimization"
  - "stochastic-demands"
timestamp: "2026-12-16T00:53:06Z"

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
processed_at: "2026-12-16T00:53:06Z"
created_at: "2026-12-16T00:53:06Z"
---

# No room at the parcel locker? Multi-period vehicle routing with stochastic pickup times

**Authors**: Ze Zhou, Balázs Kulcsár
**Date**: 2026-12-09
**Paper ID**: [openalex:2612.14527](https://arxiv.org/abs/2612.14527)

## Summary

This paper studies the multi-period vehicle routing problem with parcel lockers under stochastic customer pickup times, where locker compartments remain occupied until collection and create inter-day capacity constraints. By exploiting independence properties, the authors formulate joint chance constraints as a linear risk-budget constraint over precomputed deposit trajectories. They propose an exact column generation approach with deterministic resource-constrained pricing, which outperforms compact mixed-integer formulations by certifying optimality across all evaluated instances and drastically reducing computing time.

## Key Contributions

- Formulates the multi-period vehicle routing problem with parcel lockers and stochastic customer pickup times under joint chance constraints bounding locker overflow over an extended horizon.
- Proves that under unit demands and i.i.d. dwell times, each locker's reliability depends solely on daily deposit counts and joint reliability factorises across lockers.
- Develops an exact solution approach combining column generation with a deterministic resource-constrained pricing problem and integer optimisation with exact reliability certification.
- Demonstrates on 40 problem instances (40-60 customers, 4-6 lockers) that the route-based column generation method certifies optimality for all instances within a 3,600s limit compared to 17 for the compact formulation, reducing aggregate capped computing time by 89.4%.

## Archivist Review

Applied strict reusability and machine learning relevance standards. The proposed concept is highly specialized to operations research and vehicle routing problems rather than general ML methodology, so it was rejected.

### Rejected Candidates
- [concept] Multi-Period Vehicle Routing with Stochastic Pickup Times (`multi-period-vehicle-routing-stochastic-pickup-times`) - not_reusable: Too domain-specific to vehicle routing and parcel locker networks; lacks general machine learning reusability.

## Links

- [Abstract](https://arxiv.org/abs/2612.14527)
- [PDF](https://arxiv.org/pdf/2612.14527)

