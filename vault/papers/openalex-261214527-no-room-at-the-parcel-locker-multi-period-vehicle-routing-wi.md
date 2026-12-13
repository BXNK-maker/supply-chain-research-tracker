---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "No room at the parcel locker? Multi-period vehicle routing with stochastic pickup times"
description: "This paper investigates the multi-period vehicle routing problem with parcel lockers and stochastic customer pickup times, where locker compartments remain occupied until collection and create inter-day capacity restrictions. The authors prove that joint reliability factorises across lockers under unit demands and i.i.d. dwell times, enabling an exact evaluation via a finite dynamic program and a linear risk-budget reformulation. To solve the problem, they propose a column generation approach combined with a deterministic resource-constrained pricing problem, which significantly outperforms standard compact mixed-integer formulations in optimality certification and computational efficiency."
resource: "https://arxiv.org/abs/2612.14527"
tags:
  - "vehicle-routing-problem"
  - "last-mile-delivery"
  - "stochastic-demands"
timestamp: "2026-12-13T19:40:22Z"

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
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-13T19:40:22Z"
created_at: "2026-12-13T19:40:22Z"
---

# No room at the parcel locker? Multi-period vehicle routing with stochastic pickup times

**Authors**: Ze Zhou, Balaźs Kulcsár
**Date**: 2026-12-09
**Paper ID**: [openalex:2612.14527](https://arxiv.org/abs/2612.14527)

## Summary

This paper investigates the multi-period vehicle routing problem with parcel lockers and stochastic customer pickup times, where locker compartments remain occupied until collection and create inter-day capacity restrictions. The authors prove that joint reliability factorises across lockers under unit demands and i.i.d. dwell times, enabling an exact evaluation via a finite dynamic program and a linear risk-budget reformulation. To solve the problem, they propose a column generation approach combined with a deterministic resource-constrained pricing problem, which significantly outperforms standard compact mixed-integer formulations in optimality certification and computational efficiency.

## Key Contributions

- Formulated the multi-period vehicle routing problem with parcel lockers and stochastic customer pickup times under a joint chance constraint bounding locker overflow.
- Proved that under unit demands and i.i.d. dwell times, each locker's reliability depends only on its daily deposit counts and joint reliability factorises across lockers.
- Developed a route-based formulation solved via column generation with a deterministic resource-constrained pricing problem, certifying optimality for all tested instances within a 3,600-second limit and reducing aggregate capped computing time by 89.4%.

## Limitations

Higher memory use associated with the route-based formulation and column generation approach.

## Links

- [Abstract](https://arxiv.org/abs/2612.14527)
- [PDF](https://arxiv.org/pdf/2612.14527)

