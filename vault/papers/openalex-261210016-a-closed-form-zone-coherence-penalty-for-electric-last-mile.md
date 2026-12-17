---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A closed-form zone coherence penalty for electric last-mile routing with nonlinear partial recharging"
description: "This paper proposes a closed-form zone coherence penalty to model driver preferences for staying within operator-defined zones while routing electric delivery vehicles with nonlinear partial recharging. Embedded in an electric vehicle routing framework and solved via a memetic algorithm with a joint Split decoder, the approach successfully balances travel length, battery constraints, and zone boundaries. Experiments on Amazon Last Mile Routing Research Challenge routes and standard Schneider benchmarks demonstrate that the penalty effectively reduces zone transitions and closely matches MILP optima."
resource: "https://arxiv.org/abs/2612.10016"
tags:
  - "last-mile-delivery"
  - "vehicle-routing-problem"
  - "demand-forecasting"
  - "routing-solver"
timestamp: "2026-12-17T11:30:45Z"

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
processed_at: "2026-12-17T11:30:45Z"
created_at: "2026-12-17T11:30:45Z"
---

# A closed-form zone coherence penalty for electric last-mile routing with nonlinear partial recharging

**Authors**: Catalina J. Villalba
**Date**: 2026-12-06
**Paper ID**: [openalex:2612.10016](https://arxiv.org/abs/2612.10016)

## Summary

This paper proposes a closed-form zone coherence penalty to model driver preferences for staying within operator-defined zones while routing electric delivery vehicles with nonlinear partial recharging. Embedded in an electric vehicle routing framework and solved via a memetic algorithm with a joint Split decoder, the approach successfully balances travel length, battery constraints, and zone boundaries. Experiments on Amazon Last Mile Routing Research Challenge routes and standard Schneider benchmarks demonstrate that the penalty effectively reduces zone transitions and closely matches MILP optima.

## Key Contributions

- Proposed a closed-form zone coherence penalty with a single weight to count zone transitions and re-entries, pricing intra-route transitions and rewarding inter-route boundary cuts.
- Embedded the zone coherence penalty into an electric vehicle routing problem with soft time windows and nonlinear partial recharging, solved using a memetic algorithm with a joint Split decoder.
- Achieved competitive performance against MILP optima and incumbents on small synthetic instances within 0.41 percent of cost, and solved 76 of 92 Schneider benchmark instances feasibly.

## Limitations

Time windows were inactive in the primary Amazon Last Mile Routing Research Challenge route evaluation.

## Archivist Review

The candidates are highly application-specific to electric vehicle routing and driver zone coherence, representing paper-local routing formulations rather than general machine learning concepts or foundational open questions. Therefore, all candidates were rejected to keep the vault focused on broader ML and optimization paradigms.

### Rejected Candidates
- [concept] Closed-form Zone Coherence Penalty (`closed-form-zone-coherence-penalty`) - paper_local: This is a domain-specific penalty formulation for electric vehicle routing and driver zoning, which is too narrow and application-specific for a general machine learning vault.
- [open_question] Joint Optimization of Zone Coherence and Recharging (`joint-optimization-zone-coherence-recharging`) - paper_local: This question focuses on specific solver mechanics for combining zone penalties and nonlinear partial recharging in routing, which is too specific to vehicle routing operations.

## Links

- [Abstract](https://arxiv.org/abs/2612.10016)
- [PDF](https://arxiv.org/pdf/2612.10016)

