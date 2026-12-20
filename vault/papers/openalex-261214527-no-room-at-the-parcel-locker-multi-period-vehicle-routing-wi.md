---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "No room at the parcel locker? Multi-period vehicle routing with stochastic pickup times"
description: "This paper studies the multi-period vehicle routing problem with parcel lockers under stochastic pickup times, where locker compartments remain occupied until collected by customers. The authors prove that joint reliability factorises across lockers under mild assumptions, enabling a logarithmic transformation of joint chance constraints into linear risk-budget constraints. An exact solution approach combining column generation and deterministic resource-constrained pricing certifies optimality for all tested problem instances while reducing aggregate computing time by 89.4% compared to commercial solvers."
resource: "https://arxiv.org/abs/2612.14527"
tags:
  - "last-mile-delivery"
  - "vehicle-routing-problem"
  - "combinatorial-optimization"
  - "stochastic-demands"
  - "routing-solver"
timestamp: "2026-12-20T10:31:30Z"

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
  - name: "dependent-stochastic-pickup-times"
    description: "Investigate extensions of the proposed optimization framework to handle statistically dependent pickup times, customer- or locker-specific dwell distributions, and non-trivial initial inventories without breaking the separable risk budget or relying solely on sample-average-approximation formulations."
skill: "GeneralMLSkill"
processed_at: "2026-12-20T10:31:30Z"
created_at: "2026-12-20T10:31:30Z"
---

# No room at the parcel locker? Multi-period vehicle routing with stochastic pickup times

**Authors**: Ze Zhou, Balaźs Kulcsár
**Date**: 2026-12-09
**Paper ID**: [openalex:2612.14527](https://arxiv.org/abs/2612.14527)

## Summary

This paper studies the multi-period vehicle routing problem with parcel lockers under stochastic pickup times, where locker compartments remain occupied until collected by customers. The authors prove that joint reliability factorises across lockers under mild assumptions, enabling a logarithmic transformation of joint chance constraints into linear risk-budget constraints. An exact solution approach combining column generation and deterministic resource-constrained pricing certifies optimality for all tested problem instances while reducing aggregate computing time by 89.4% compared to commercial solvers.

## Key Contributions

- Formulated the multi-period vehicle routing problem with parcel lockers under stochastic customer pickup times and joint chance constraints on locker overflow.
- Proved that under unit parcel demands and independent, identically distributed dwell times, locker reliability depends only on daily deposit counts and factorises across lockers.
- Developed a column generation approach incorporating a deterministic resource-constrained pricing problem and reduced-cost column completion that certifies optimality across all evaluated instances within 3,600 seconds, reducing aggregate capped computing time by 89.4% compared to commercial solvers.

## Limitations

The route-based method incurs higher memory usage compared to the compact formulation.

## Open Questions & Future Work

- [[dependent-stochastic-pickup-times]]

## Archivist Review

The concept is rejected as a paper-local problem variant that is too narrow for a general ML/optimization vault. The open question regarding dependent stochastic pickup times is approved because it addresses a fundamental limitation in chance-constrained routing models under non-i.i.d. conditions.

### Approved Open Questions
- Handling Dependent Pickup Times: Real-world parcel pickup behaviors often exhibit spatial or temporal correlations due to weather or common shocks, making it crucial to extend exact chance-constrained routing methods beyond the assumption of independent and identically distributed dwell times.

### Rejected Candidates
- [concept] Multi-Period Vehicle Routing with Stochastic Pickup Times (`multi-period-vehicle-routing-with-stochastic-pickup-times`) - not_reusable: The problem variant name is too domain-specific and narrow to recur frequently as a standalone machine learning vault concept.

## Links

- [Abstract](https://arxiv.org/abs/2612.14527)
- [PDF](https://arxiv.org/pdf/2612.14527)

