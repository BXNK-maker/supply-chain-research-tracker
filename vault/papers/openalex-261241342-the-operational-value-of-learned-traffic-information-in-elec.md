---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "The Operational Value of Learned Traffic Information in Electric Vehicle Routing and Recharging"
description: "This paper investigates how characteristics of traffic uncertainty learned from floating-car data—such as time-dependent travel times, variability, and spatial correlations—affect electric vehicle routing and recharging operations. Using a learning-enhanced adaptive large neighborhood search (ALNS), the authors optimize routes, charging station stops, and departure times while studying path selection. Out-of-sample evaluations on urban road networks demonstrate that incorporating learned uncertainty significantly reduces route infeasibility and operational loss compared to standard mean-based baselines."
resource: "https://arxiv.org/abs/2612.41342"
tags:
  - "vehicle-routing-problem"
  - "logistics"
  - "routing-solver"
  - "stochastic-demands"
timestamp: "2026-12-29T13:16:49Z"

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
processed_at: "2026-12-29T13:16:49Z"
created_at: "2026-12-29T13:16:49Z"
---

# The Operational Value of Learned Traffic Information in Electric Vehicle Routing and Recharging

**Authors**: Golman Rahmanifar, Mostafa Mohammadi, Tom Van Woensel, Magnus Stålhane, Natalia Isaenko, Gaetano Fusco, Chiara Colombaroni
**Date**: 2026-12-24
**Paper ID**: [openalex:2612.41342](https://arxiv.org/abs/2612.41342)

## Summary

This paper investigates how characteristics of traffic uncertainty learned from floating-car data—such as time-dependent travel times, variability, and spatial correlations—affect electric vehicle routing and recharging operations. Using a learning-enhanced adaptive large neighborhood search (ALNS), the authors optimize routes, charging station stops, and departure times while studying path selection. Out-of-sample evaluations on urban road networks demonstrate that incorporating learned uncertainty significantly reduces route infeasibility and operational loss compared to standard mean-based baselines.

## Key Contributions

- Investigated the operational value of learned traffic characteristics (time-dependent travel times, variability, and cross-road correlations) in electric vehicle routing and recharging.
- Integrated learned traffic uncertainty into an adaptive large neighborhood search (ALNS) framework optimizing vehicle routes, charging-station visits, and departure times.
- Demonstrated via out-of-sample evaluation on seven unseen traffic days that learned uncertainty reduces the infeasible-route rate from 9.56% to 2.02% compared to mean-based planning.
- Showed that route-aware path selection reduces penalized operational loss by 4.8% relative to a free-flow shortest-path baseline.

## Limitations

Focused on specific urban road network data; the impact of traffic learning may vary under different fleet sizes, vehicle types, or broader charging infrastructure topologies.

## Archivist Review

The paper addresses an applied vehicle routing problem combining learned traffic information with an adaptive large neighborhood search heuristic, but introduces no novel foundational machine learning mechanisms or distinct architectural concepts suitable for permanent standalone vault notes. The proposed open question is a standard broad request for future experimentation across different cities and dynamic settings, which does not rise to the level of a focused unresolved theoretical bottleneck.

### Rejected Candidates
- [open_question] Transferability and Dynamic Reoptimization in EV Routing (`transferability-and-dynamic-reoptimization-in-ev-routing`) - low_impact: Overly broad and standard future work request covering generalizability, transferability, and dynamic updates without identifying a specific technical bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2612.41342)
- [PDF](https://arxiv.org/pdf/2612.41342)

