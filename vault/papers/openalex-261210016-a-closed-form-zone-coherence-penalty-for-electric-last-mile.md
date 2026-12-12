---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A closed-form zone coherence penalty for electric last-mile routing with nonlinear partial recharging"
description: "This paper proposes a closed-form zone coherence penalty for electric last-mile vehicle routing with nonlinear partial recharging, designed to penalize zone transitions and reward boundary cuts. Embedded within an E-VRPTW and solved via a memetic algorithm with a joint Split decoder, the method balances battery constraints and zone adherence. Evaluation on Amazon Last Mile Routing Research Challenge (ALMRRC) and Schneider benchmarks demonstrates effective reduction of zone transitions while maintaining competitive route costs."
resource: "https://arxiv.org/abs/2612.10016"
tags:
  - "vehicle-routing-problem"
  - "last-mile-delivery"
  - "time-series"
timestamp: "2026-12-12T20:22:16Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Catalina J. Villalba"
issued:
  date-parts:
    - [2026, 12, 6]

# Domain-specific custom fields
paper_id: "2612.10016"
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
processed_at: "2026-12-12T20:22:16Z"
created_at: "2026-12-12T20:22:16Z"
---

# A closed-form zone coherence penalty for electric last-mile routing with nonlinear partial recharging

**Authors**: Catalina J. Villalba
**Date**: 2026-12-06
**Paper ID**: [openalex:2612.10016](https://arxiv.org/abs/2612.10016)

## Summary

This paper proposes a closed-form zone coherence penalty for electric last-mile vehicle routing with nonlinear partial recharging, designed to penalize zone transitions and reward boundary cuts. Embedded within an E-VRPTW and solved via a memetic algorithm with a joint Split decoder, the method balances battery constraints and zone adherence. Evaluation on Amazon Last Mile Routing Research Challenge (ALMRRC) and Schneider benchmarks demonstrates effective reduction of zone transitions while maintaining competitive route costs.

## Key Contributions

- Proposed a closed-form zone coherence penalty with a single weight that prices zone transitions and rewards boundary cuts in electric vehicle routing.
- Integrated the zone coherence penalty into an E-VRPTW with nonlinear partial recharging, solved using a memetic algorithm with a joint Split decoder.
- Demonstrated on ALMRRC routes that moderate penalty weights reorder stops and close 61% of the gap to the single-route lower bound at under 4% extra travel.
- Achieved feasible solutions on 76 of 92 Schneider benchmark instances and matched MILP optima and incumbents on small synthetic instances within 0.41% of cost.

## Archivist Review

The proposed open question is highly specific to the internal heuristics of this paper's memetic algorithm and split decoder rather than a broad, reusable research direction. No concepts or datasets met the strict bar for permanent vault inclusion either.

### Rejected Candidates
- [open_question] Penalty-Aware Local Search and Joint Repair (`penalty-aware-local-search-and-joint-recharging-split-repair`) - paper_local: This open question is tailored closely to the specific heuristic architecture of the paper rather than a broadly recurring bottleneck in ML routing.

## Links

- [Abstract](https://arxiv.org/abs/2612.10016)
- [PDF](https://arxiv.org/pdf/2612.10016)

