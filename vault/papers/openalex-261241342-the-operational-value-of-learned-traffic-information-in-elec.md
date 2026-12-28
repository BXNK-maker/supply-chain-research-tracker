---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "The Operational Value of Learned Traffic Information in Electric Vehicle Routing and Recharging"
description: "This paper investigates the operational value of learned traffic uncertainty in electric vehicle routing and recharging problems using floating-car data from a real urban road network. The authors propose a learning-enhanced adaptive large neighborhood search (ALNS) that incorporates time-dependent travel-time patterns, variability, and correlations to optimize routes, charging stations, and departure times. Out-of-sample evaluations on unseen traffic days reveal that learned uncertainty significantly reduces route infeasibility compared to mean-based planning, while demonstrating that the operational value depends heavily on how traffic information is integrated into path selection and planning stages."
resource: "https://arxiv.org/abs/2612.41342"
tags:
  - "vehicle-routing-problem"
  - "routing-solver"
  - "logistics"
  - "time-series"
timestamp: "2026-12-28T13:57:57Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Golman Rahmanifar"
  - literal: "Mostafa Mohammadi"
  - literal: "Tom Van Woensel"
  - literal: "Magnus Stålhane"
  - literal: "Natalia Isaenko"
  - literal: "Gaetano Fusco"
  - literal: "Chiara Colombaroni"
issued:
  date-parts:
    - [2026, 12, 24]

# Domain-specific custom fields
paper_id: "2612.41342"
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
processed_at: "2026-12-28T13:57:57Z"
created_at: "2026-12-28T13:57:57Z"
---

# The Operational Value of Learned Traffic Information in Electric Vehicle Routing and Recharging

**Authors**: Golman Rahmanifar, Mostafa Mohammadi, Tom Van Woensel, Magnus Stålhane, Natalia Isaenko, Gaetano Fusco, Chiara Colombaroni
**Date**: 2026-12-24
**Paper ID**: [openalex:2612.41342](https://arxiv.org/abs/2612.41342)

## Summary

This paper investigates the operational value of learned traffic uncertainty in electric vehicle routing and recharging problems using floating-car data from a real urban road network. The authors propose a learning-enhanced adaptive large neighborhood search (ALNS) that incorporates time-dependent travel-time patterns, variability, and correlations to optimize routes, charging stations, and departure times. Out-of-sample evaluations on unseen traffic days reveal that learned uncertainty significantly reduces route infeasibility compared to mean-based planning, while demonstrating that the operational value depends heavily on how traffic information is integrated into path selection and planning stages.

## Key Contributions

- Investigates which characteristics of traffic uncertainty are worth learning and how their operational value depends on routing flexibility and planning stages.
- Proposes a learning-enhanced adaptive large neighborhood search (ALNS) integrating time-dependent travel-time patterns, variability, and cross-road correlations for electric vehicle routing and recharging.
- Out-of-sample evaluation on seven unseen traffic days demonstrates that learned uncertainty reduces the infeasible-route rate from 9.56% to 2.02% compared to mean-based planning.
- Shows that route-aware path selection reduces penalized operational loss by 4.8% relative to the free-flow shortest-path baseline.

## Limitations

Same-day traffic information provides only limited further improvements beyond learned historical representations, highlighting diminishing returns from real-time updates without matching decision flexibility.

## Archivist Review

Applied strict scarcity and novelty filters. The candidate concept is an application of a standard routing metaheuristic (ALNS) with learned features rather than a distinct new algorithmic primitive, and the open question is broad boilerplate future work. Both are rejected to maintain high vault quality.

### Rejected Candidates
- [concept] Learning-Enhanced Adaptive Large Neighborhood Search (`learning-enhanced-adaptive-large-neighborhood-search`) - subcomponent_of_broader_mechanism: Adaptive Large Neighborhood Search (ALNS) is a standard routing metaheuristic, and combining it with learned features is a paper-specific application rather than a distinct standalone architectural or algorithmic primitive.
- [open_question] Transferability and Dynamic EV Routing (`generalizability-dynamic-ev-routing-traffic`) - not_novel: This is standard boilerplate future work suggesting transferability across cities, seasons, and fleets without defining a sharp technical bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2612.41342)
- [PDF](https://arxiv.org/pdf/2612.41342)

