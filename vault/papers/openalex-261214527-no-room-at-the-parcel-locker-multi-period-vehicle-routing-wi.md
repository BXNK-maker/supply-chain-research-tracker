---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "No room at the parcel locker? Multi-period vehicle routing with stochastic pickup times"
description: "This paper investigates the multi-period vehicle routing problem with parcel lockers under stochastic pickup times, addressing the challenge that uncollected parcels restrict future locker capacity. By proving that joint locker reliability factorises across lockers under unit demands and i.i.d. dwell times, the authors develop a dynamic programming evaluation and a logarithmic transformation that converts the chance constraint into a linear risk-budget constraint. A route-based column generation approach with exact reliability certification outperforms compact formulations by certifying optimality across all tested instances and reducing aggregate computing time by 89.4%."
resource: "https://arxiv.org/abs/2612.14527"
tags:
  - "vehicle-routing-problem"
  - "combinatorial-optimization"
  - "last-mile-delivery"
  - "stochastic-demands"
timestamp: "2026-12-19T10:28:25Z"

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
  - name: "dependent-heterogeneous-pickup-times"
    description: "Investigate how to tractably model and solve multi-period vehicle routing problems with parcel lockers when pickup-time distributions exhibit statistical dependencies across lockers or parcels, customer-specific or locker-specific heterogeneity, or when initial inventories have unknown collection schedules without resorting to weak sample-average approximations."
skill: "GeneralMLSkill"
processed_at: "2026-12-19T10:28:25Z"
created_at: "2026-12-19T10:28:25Z"
---

# No room at the parcel locker? Multi-period vehicle routing with stochastic pickup times

**Authors**: Ze Zhou, Balaźs Kulcsár
**Date**: 2026-12-09
**Paper ID**: [openalex:2612.14527](https://arxiv.org/abs/2612.14527)

## Summary

This paper investigates the multi-period vehicle routing problem with parcel lockers under stochastic pickup times, addressing the challenge that uncollected parcels restrict future locker capacity. By proving that joint locker reliability factorises across lockers under unit demands and i.i.d. dwell times, the authors develop a dynamic programming evaluation and a logarithmic transformation that converts the chance constraint into a linear risk-budget constraint. A route-based column generation approach with exact reliability certification outperforms compact formulations by certifying optimality across all tested instances and reducing aggregate computing time by 89.4%.

## Key Contributions

- Formulates the multi-period vehicle routing problem with parcel lockers and stochastic pickup times using a joint chance constraint to bound locker overflow over an extended horizon.
- Proves that under unit parcel demands and i.i.d. dwell times, each locker's reliability depends solely on its daily deposit counts and joint reliability factorises across lockers.
- Develops a route-based formulation and column generation approach with a deterministic pricing problem, achieving optimal certification for all test instances within 3600 seconds and reducing aggregate capped computing time by 89.4% compared to standard compact formulations.

## Limitations

The route-based formulation requires higher memory use compared to the compact formulation.

## Open Questions & Future Work

- [[dependent-heterogeneous-pickup-times]]

## Archivist Review

The paper presents a specialized exact optimization method for multi-period vehicle routing with parcel lockers under stochastic pickup times. No new standalone vault-worthy concepts or datasets were identified. One open question regarding dependent and heterogeneous pickup times was evaluated, but is closely related to existing routing extension challenges in the vault and therefore kept minimal.

### Approved Open Questions
- Dependent and Heterogeneous Pickup Times: Real-world parcel pickup behaviors often exhibit spatial/temporal correlations and customer heterogeneity, making the extension of exact methods beyond independent identically distributed dwell times critical for practical deployment.

### Rejected Candidates
- [open_question] Dependent and Heterogeneous Pickup Times (`dependent-heterogeneous-pickup-times`) - duplicate_existing: Already addressed by existing research directions or too specialized for a general ML vault.

## Links

- [Abstract](https://arxiv.org/abs/2612.14527)
- [PDF](https://arxiv.org/pdf/2612.14527)

