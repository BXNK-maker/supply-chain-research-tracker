---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "No room at the parcel locker? Multi-period vehicle routing with stochastic pickup times"
description: "This paper studies the multi-period vehicle routing problem with parcel lockers and stochastic customer pickup times, aiming to prevent locker overflow via joint chance constraints. By proving that locker reliability factorises under i.i.d. dwell times, the authors transform the chance constraint into a linear risk-budget constraint over precomputed deposit trajectories. They propose an exact column generation approach that certifies optimality on benchmark instances significantly faster than standard commercial solvers."
resource: "https://arxiv.org/abs/2612.14527"
tags:
  - "vehicle-routing-problem"
  - "last-mile-delivery"
  - "stochastic-demands"
  - "routing-solver"
timestamp: "2026-12-14T21:54:05Z"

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
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-14T21:54:05Z"
created_at: "2026-12-14T21:54:05Z"
---

# No room at the parcel locker? Multi-period vehicle routing with stochastic pickup times

**Authors**: Ze Zhou, Balazs Kulcsar
**Date**: 2026-12-09
**Paper ID**: [openalex:2612.14527](https://arxiv.org/abs/2612.14527)

## Summary

This paper studies the multi-period vehicle routing problem with parcel lockers and stochastic customer pickup times, aiming to prevent locker overflow via joint chance constraints. By proving that locker reliability factorises under i.i.d. dwell times, the authors transform the chance constraint into a linear risk-budget constraint over precomputed deposit trajectories. They propose an exact column generation approach that certifies optimality on benchmark instances significantly faster than standard commercial solvers.

## Key Contributions

- Formulated the multi-period vehicle routing problem with parcel lockers under stochastic customer pickup times and joint chance constraints bounding locker overflow over an extended horizon.
- Proved that under unit demands and i.i.d. dwell times, locker reliability depends solely on daily deposit counts and factorises across lockers, enabling exact evaluation via finite dynamic programming and a logarithmic transformation.
- Developed an exact solution approach combining column generation, a deterministic resource-constrained pricing problem, reduced-cost column completion, and integer optimisation with exact reliability certification.
- Demonstrated that the route-based reformulation certifies optimality for all 40 benchmark instances within 3,600 seconds, outperforming the compact formulation and reducing aggregate computing time by 89.4%.

## Limitations

The route-based reformulation incurs significantly higher memory usage compared to the compact formulation.

## Archivist Review

The paper addresses a specialized operational research variant of vehicle routing with parcel lockers and stochastic pickup times. The proposed open question is too tied to the specific parcel-locker dwell-time assumptions of this domain rather than representing a broad, reusable technical bottleneck across multiple ML or routing contexts. Therefore, no candidates are approved.

### Rejected Candidates
- [open_question] Dependent and Heterogeneous Pickup Times (`dependent-heterogeneous-pickup-times-scaling`) - paper_local: Specific extension to domain-specific assumptions in parcel locker routing rather than a broad conceptual machine learning or optimization bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2612.14527)
- [PDF](https://arxiv.org/pdf/2612.14527)

