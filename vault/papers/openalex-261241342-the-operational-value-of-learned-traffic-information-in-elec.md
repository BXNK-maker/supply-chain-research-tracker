---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "The Operational Value of Learned Traffic Information in Electric Vehicle Routing and Recharging"
description: "This paper investigates the operational value of learned traffic information—such as time-dependent travel-time patterns, variability, and road correlations derived from floating-car data—in electric vehicle routing and recharging problems. Using a learning-enhanced adaptive large neighborhood search (ALNS), the authors optimize routes, charging-station stops, and departure times under uncertainty, evaluating reliability via customer lateness and route infeasibility. Out-of-sample experiments on seven unseen traffic days reveal that learned uncertainty significantly reduces infeasible routes compared to mean-based planning, and that the operational value depends strongly on how information is incorporated into route-aware path selection."
resource: "https://arxiv.org/abs/2612.41342"
tags:
  - "vehicle-routing-problem"
  - "logistics"
  - "stochastic-demands"
  - "operations-research"
  - "time-series"
timestamp: "2027-01-02T11:55:58Z"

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
processed_at: "2027-01-02T11:55:58Z"
created_at: "2027-01-02T11:55:58Z"
---

# The Operational Value of Learned Traffic Information in Electric Vehicle Routing and Recharging

**Authors**: Golman Rahmanifar, Mostafa Mohammadi, Tom Van Woensel, Magnus Stålhane, Natalia Isaenko, Gaetano Fusco, Chiara Colombaroni
**Date**: 2026-12-24
**Paper ID**: [openalex:2612.41342](https://arxiv.org/abs/2612.41342)

## Summary

This paper investigates the operational value of learned traffic information—such as time-dependent travel-time patterns, variability, and road correlations derived from floating-car data—in electric vehicle routing and recharging problems. Using a learning-enhanced adaptive large neighborhood search (ALNS), the authors optimize routes, charging-station stops, and departure times under uncertainty, evaluating reliability via customer lateness and route infeasibility. Out-of-sample experiments on seven unseen traffic days reveal that learned uncertainty significantly reduces infeasible routes compared to mean-based planning, and that the operational value depends strongly on how information is incorporated into route-aware path selection.

## Key Contributions

- Investigates the operational value of learned traffic uncertainty (time-dependent patterns, variability, and correlations) in electric vehicle routing and recharging using floating-car data.
- Develops a learning-enhanced adaptive large neighborhood search (ALNS) that optimizes vehicle routes, charging stations, and departure times under traffic uncertainty.
- Demonstrates on seven unseen traffic days that learned uncertainty reduces the infeasible-route rate from 9.56% to 2.02% compared to mean-based planning with optimized departure times.
- Shows that route-aware path selection reduces penalized operational loss by 4.8% relative to the free-flow shortest-path baseline, whereas same-day traffic information provides only limited further improvements.

## Archivist Review

No concepts or critical datasets met the rigorous criteria for permanent vault inclusion. The paper investigates learned traffic uncertainty in vehicle routing, which is well-covered by existing tags.

## Links

- [Abstract](https://arxiv.org/abs/2612.41342)
- [PDF](https://arxiv.org/pdf/2612.41342)

