---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "The Operational Value of Learned Traffic Information in Electric Vehicle Routing and Recharging"
description: "This paper investigates the operational value of incorporating learned traffic uncertainty characteristics into electric vehicle routing and recharging optimization. Using floating-car data, the authors capture time-dependent travel times, variability, and spatial correlations, integrating them into a learning-enhanced adaptive large neighborhood search (ALNS). Out-of-sample evaluations demonstrate that learned uncertainty significantly reduces route infeasibility and operational loss compared to standard mean-based baselines."
resource: "https://arxiv.org/abs/2612.41342"
tags:
  - "vehicle-routing-problem"
  - "operations-research"
  - "routing-solver"
  - "stochastic-demands"
  - "demand-forecasting"
timestamp: "2026-12-31T12:54:12Z"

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
processed_at: "2026-12-31T12:54:12Z"
created_at: "2026-12-31T12:54:12Z"
---

# The Operational Value of Learned Traffic Information in Electric Vehicle Routing and Recharging

**Authors**: Golman Rahmanifar, Mostafa Mohammadi, Tom Van Woensel, Magnus Stålhane, Natalia Isaenko, Gaetano Fusco, Chiara Colombaroni
**Date**: 2026-12-24
**Paper ID**: [openalex:2612.41342](https://arxiv.org/abs/2612.41342)

## Summary

This paper investigates the operational value of incorporating learned traffic uncertainty characteristics into electric vehicle routing and recharging optimization. Using floating-car data, the authors capture time-dependent travel times, variability, and spatial correlations, integrating them into a learning-enhanced adaptive large neighborhood search (ALNS). Out-of-sample evaluations demonstrate that learned uncertainty significantly reduces route infeasibility and operational loss compared to standard mean-based baselines.

## Key Contributions

- Learned traffic uncertainty characteristics (time-dependent patterns, variability, and spatial correlations) incorporated into an adaptive large neighborhood search reduce the infeasible-route rate from 9.56% to 2.02% compared to mean-based planning.
- Route-aware path selection between consecutive stops reduces penalized operational loss by 4.8% relative to the free-flow shortest-path baseline.
- Demonstrated that same-day traffic information provides only limited further improvements compared to robust learned historical representations.

## Limitations

Evaluated primarily on floating-car data from a specific urban road network context; exact operational gains depend on the interaction between routing flexibility and traffic variability.

## Archivist Review

The proposed concept of learning-enhanced ALNS represents an application of a standard metaheuristic to electric vehicle routing rather than a universally reusable architectural primitive. The open question is a standard request for further empirical evaluations across cities, seasons, and fleets. Both candidates are rejected in accordance with our strict selection policy.

### Rejected Candidates
- [concept] Learning-Enhanced Adaptive Large Neighborhood Search (`learning-enhanced-adaptive-large-neighborhood-search`) - subcomponent_of_broader_mechanism: Adaptive Large Neighborhood Search (ALNS) is a standard metaheuristic in vehicle routing, and combining it with learned parameters is application-specific rather than a standalone vault-worthy paradigm.
- [open_question] Transferability and Dynamic Reoptimization in EV Routing (`transferability-and-dynamic-reoptimization-in-ev-routing`) - generic: Combines routine empirical transferability across cities/seasons with standard dynamic reoptimization requests, lacking a specific architectural or algorithmic bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2612.41342)
- [PDF](https://arxiv.org/pdf/2612.41342)

