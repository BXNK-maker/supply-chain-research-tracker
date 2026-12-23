---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "No room at the parcel locker? Multi-period vehicle routing with stochastic pickup times"
description: "This paper studies the multi-period vehicle routing problem with parcel lockers under stochastic customer pickup times, formulating a joint chance constraint to bound locker overflow probabilities. By proving that locker reliability factorises under i.i.d. dwell times, the authors derive a linear risk-budget constraint and propose an exact column generation approach with a deterministic resource-constrained pricing problem. Experiments on instances with 40-60 customers demonstrate that the route-based method certifies optimality across all instances and reduces aggregate computing time by 89.4% compared to a commercial solver."
resource: "https://arxiv.org/abs/2612.14527"
tags:
  - "routing-solver"
  - "last-mile-delivery"
  - "stochastic-demands"
  - "combinatorial-optimization"
timestamp: "2026-12-23T11:57:39Z"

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
    description: "A multi-period vehicle routing problem variant incorporating stochastic parcel locker pickup times and joint chance constraints on locker overflow."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-23T11:57:39Z"
created_at: "2026-12-23T11:57:39Z"
---

# No room at the parcel locker? Multi-period vehicle routing with stochastic pickup times

**Authors**: Ze Zhou, Balaźs Kulcsár
**Date**: 2026-12-09
**Paper ID**: [openalex:2612.14527](https://arxiv.org/abs/2612.14527)

## Summary

This paper studies the multi-period vehicle routing problem with parcel lockers under stochastic customer pickup times, formulating a joint chance constraint to bound locker overflow probabilities. By proving that locker reliability factorises under i.i.d. dwell times, the authors derive a linear risk-budget constraint and propose an exact column generation approach with a deterministic resource-constrained pricing problem. Experiments on instances with 40-60 customers demonstrate that the route-based method certifies optimality across all instances and reduces aggregate computing time by 89.4% compared to a commercial solver.

## Key Contributions

- Formulated a multi-period vehicle routing problem with parcel lockers and stochastic customer pickup times bounded by a joint chance constraint.
- Proved that locker reliability factorises across lockers and depends only on daily deposit counts under i.i.d. dwell times, enabling exact evaluation via a finite dynamic program and a linear risk-budget constraint.
- Developed a route-based column generation method with a deterministic resource-constrained pricing problem that certifies optimality on all 40 test instances within 3,600 seconds, outperforming the compact formulation.

## Limitations

Higher memory usage in the route-based reformulation compared to the compact formulation.

## Key Concepts

- [[multi-period-vehicle-routing-stochastic-pickup-times]]: A multi-period vehicle routing problem variant incorporating stochastic parcel locker pickup times and joint chance constraints on locker overflow.

## Archivist Review

The vault already contains 'multi-period-vehicle-routing-stochastic-pickup-times', so we reuse the existing slug. No datasets or open questions were proposed or needed.

### Approved Concepts
- Multi-Period Vehicle Routing with Stochastic Pickup Times: Introduces a novel multi-period vehicle routing formulation incorporating stochastic parcel locker dwell times and joint chance constraints.

## Links

- [Abstract](https://arxiv.org/abs/2612.14527)
- [PDF](https://arxiv.org/pdf/2612.14527)

