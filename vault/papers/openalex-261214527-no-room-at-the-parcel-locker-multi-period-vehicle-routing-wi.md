---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "No room at the parcel locker? Multi-period vehicle routing with stochastic pickup times"
description: "This paper investigates the multi-period vehicle routing problem for parcel lockers under stochastic customer pickup times and joint chance constraints bounding locker overflow. Assuming unit demands and i.i.d. dwell times, the authors prove that locker reliability factorises across lockers and depends only on daily deposit counts, allowing exact occupancy evaluation via dynamic programming and a logarithmic linear risk-budget transformation. They propose a compact mixed-integer formulation and an equivalent route-based reformulation strengthened by an assignment-level convex hull, solved via column generation and resource-constrained pricing. Evaluation on 40 instances shows the route-based method certifies optimality for all test cases, outperforming commercial solver solutions on the compact formulation by reducing aggregate computing time by 89.4%."
resource: "https://arxiv.org/abs/2612.14527"
tags:
  - "vehicle-routing-problem"
  - "last-mile-delivery"
  - "stochastic-demands"
timestamp: "2026-12-11T21:38:08Z"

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
processed_at: "2026-12-11T21:38:08Z"
created_at: "2026-12-11T21:38:08Z"
---

# No room at the parcel locker? Multi-period vehicle routing with stochastic pickup times

**Authors**: Ze Zhou, Balázs Kulcsár
**Date**: 2026-12-09
**Paper ID**: [openalex:2612.14527](https://arxiv.org/abs/2612.14527)

## Summary

This paper investigates the multi-period vehicle routing problem for parcel lockers under stochastic customer pickup times and joint chance constraints bounding locker overflow. Assuming unit demands and i.i.d. dwell times, the authors prove that locker reliability factorises across lockers and depends only on daily deposit counts, allowing exact occupancy evaluation via dynamic programming and a logarithmic linear risk-budget transformation. They propose a compact mixed-integer formulation and an equivalent route-based reformulation strengthened by an assignment-level convex hull, solved via column generation and resource-constrained pricing. Evaluation on 40 instances shows the route-based method certifies optimality for all test cases, outperforming commercial solver solutions on the compact formulation by reducing aggregate computing time by 89.4%.

## Key Contributions

- Formulated the multi-period vehicle routing problem with parcel lockers and stochastic pickup times, incorporating joint chance constraints to bound locker overflow over an extended horizon.
- Proved that under unit demands and i.i.d. dwell times, locker reliability depends solely on daily deposit counts and factorises across lockers, enabling exact evaluation via a finite dynamic program and logarithmic linearisation.
- Developed an exact solution approach combining column generation with a deterministic resource-constrained pricing problem, reduced-cost column completion, and integer optimisation with exact reliability certification.
- Demonstrated on 40 benchmark instances (40-60 customers, 4-6 lockers) that the route-based method certifies optimality for all instances within a 3,600-second limit and reduces aggregate capped computing time by 89.4% compared to a commercial solver on the compact formulation.

## Limitations

Higher memory usage for the route-based reformulation compared to the compact formulation.

## Archivist Review

No concepts or open questions met the strict novelty and generalizability criteria required for permanent vault inclusion.

### Rejected Candidates
- [open_question] Dependent Pickup Times and Scalable Column Pools (`dependent-pickup-times-and-scalable-column-pools`) - low_impact: The open question is tailored to specific combinatorial routing assumptions and column generation scaling limitations, which are not broadly reusable bottlenecks across diverse machine learning paradigms.

## Links

- [Abstract](https://arxiv.org/abs/2612.14527)
- [PDF](https://arxiv.org/pdf/2612.14527)

