---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A closed-form zone coherence penalty for electric last-mile routing with nonlinear partial recharging"
description: "The paper proposes a closed-form zone coherence penalty for electric last-mile vehicle routing with nonlinear partial recharging, designed to encourage drivers to stay within operator-defined zones while managing battery range. Embedded within an electric vehicle routing problem with soft time windows (E-VRPTW) and solved via a memetic algorithm with a joint Split decoder, the approach balances travel cost and zone transitions. Evaluations on Amazon Last Mile Routing Research Challenge data and Schneider benchmark instances demonstrate that the method successfully controls zone transitions while maintaining competitive solution costs and handling battery constraints."
resource: "https://arxiv.org/abs/2612.10016"
tags:
  - "vehicle-routing-problem"
  - "last-mile-delivery"
  - "combinatorial-optimization"
timestamp: "2026-12-20T10:32:36Z"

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
processed_at: "2026-12-20T10:32:36Z"
created_at: "2026-12-20T10:32:36Z"
---

# A closed-form zone coherence penalty for electric last-mile routing with nonlinear partial recharging

**Authors**: Catalina J. Villalba
**Date**: 2026-12-06
**Paper ID**: [openalex:2612.10016](https://arxiv.org/abs/2612.10016)

## Summary

The paper proposes a closed-form zone coherence penalty for electric last-mile vehicle routing with nonlinear partial recharging, designed to encourage drivers to stay within operator-defined zones while managing battery range. Embedded within an electric vehicle routing problem with soft time windows (E-VRPTW) and solved via a memetic algorithm with a joint Split decoder, the approach balances travel cost and zone transitions. Evaluations on Amazon Last Mile Routing Research Challenge data and Schneider benchmark instances demonstrate that the method successfully controls zone transitions while maintaining competitive solution costs and handling battery constraints.

## Key Contributions

- Proposes a closed-form zone coherence penalty with a single weight to price zone transitions and reward cuts at zone boundaries in electric vehicle routing.
- Embeds the penalty in an E-VRPTW with nonlinear partial recharging, solved using a memetic algorithm featuring a Split decoder that jointly evaluates penalty, battery, and charging.
- Demonstrates on Amazon Last Mile Routing Research Challenge routes that moderate weights close 61 percent of the gap to the penalty's single-route lower bound at under 4 percent extra travel.
- Solves 76 of 92 Schneider benchmark instances feasibly and matches MILP optima and incumbents on small synthetic instances within 0.41 percent of cost.

## Limitations

Time windows were inactive in the Amazon Last Mile Routing Research Challenge route evaluation, and some vehicle splitting behavior under stress-test weights partly reflects incomplete search.

## Archivist Review

No concepts or datasets met the rigorous threshold for permanent vault notes.

## Links

- [Abstract](https://arxiv.org/abs/2612.10016)
- [PDF](https://arxiv.org/pdf/2612.10016)

