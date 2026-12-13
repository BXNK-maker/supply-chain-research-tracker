---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A closed-form zone coherence penalty for electric last-mile routing with nonlinear partial recharging"
description: "This paper proposes a closed-form zone coherence penalty for electric last-mile routing that models driver behavior within operator-defined zones alongside battery range constraints and nonlinear partial recharging. Embedded within an E-VRPTW framework solved via a memetic algorithm with a joint Split decoder, the penalty effectively trades off travel distance and zone transitions. Evaluations on Amazon Last Mile Routing Research Challenge routes, small synthetic instances, and Schneider benchmark instances demonstrate that the approach aligns closely with driver tour characteristics while remaining computationally tractable."
resource: "https://arxiv.org/abs/2612.10016"
tags:
  - "vehicle-routing-problem"
  - "last-mile-delivery"
  - "routing-solver"
timestamp: "2026-12-13T19:43:05Z"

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
processed_at: "2026-12-13T19:43:05Z"
created_at: "2026-12-13T19:43:05Z"
---

# A closed-form zone coherence penalty for electric last-mile routing with nonlinear partial recharging

**Authors**: Catalina J. Villalba
**Date**: 2026-12-06
**Paper ID**: [openalex:2612.10016](https://arxiv.org/abs/2612.10016)

## Summary

This paper proposes a closed-form zone coherence penalty for electric last-mile routing that models driver behavior within operator-defined zones alongside battery range constraints and nonlinear partial recharging. Embedded within an E-VRPTW framework solved via a memetic algorithm with a joint Split decoder, the penalty effectively trades off travel distance and zone transitions. Evaluations on Amazon Last Mile Routing Research Challenge routes, small synthetic instances, and Schneider benchmark instances demonstrate that the approach aligns closely with driver tour characteristics while remaining computationally tractable.

## Key Contributions

- Proposes a closed-form zone coherence penalty with a single weight that counts zone transitions and re-entries, pricing transitions within routes and rewarding cuts at zone boundaries across routes.
- Embeds the zone coherence penalty in an electric vehicle routing problem with soft time windows (E-VRPTW) and nonlinear partial recharging, solved using a memetic algorithm featuring a Split decoder that jointly evaluates penalties, battery dynamics, and charging.
- Demonstrates on Amazon Last Mile Routing Research Challenge routes that moderate penalty weights reorder stops and close 61% of the gap to the single-route lower bound at under 4% extra travel.
- Achieves competitive performance against MILP optima and incumbents on small synthetic instances within 0.41% of cost, and solves 76 of 92 Schneider benchmark instances feasibly.

## Limitations

Evaluated with time windows inactive on Amazon Last Mile Routing Research Challenge routes; relies on synthetic charging stations and energy parameters.

## Archivist Review

No concepts, datasets, or open questions from this paper met the strict threshold for permanent vault notes, as the zone coherence penalty and electric vehicle routing problem variants are highly specialized routing domain contributions rather than broadly reusable machine learning concepts or foundational open questions.

## Links

- [Abstract](https://arxiv.org/abs/2612.10016)
- [PDF](https://arxiv.org/pdf/2612.10016)

