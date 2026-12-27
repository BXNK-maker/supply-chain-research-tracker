---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "The Operational Value of Learned Traffic Information in Electric Vehicle Routing and Recharging"
description: "This paper investigates the operational value of learning traffic uncertainty characteristics (time-dependent travel times, variability, and correlations) for electric vehicle routing and recharging using floating-car data. The authors integrate learned traffic information into an adaptive large neighborhood search (ALNS) framework to optimize routes, charging-station visits, and departure times, outperforming mean-based planning by reducing infeasible routes from 9.56% to 2.02%. Out-of-sample evaluations demonstrate that route-aware path selection substantially reduces penalized operational losses, whereas same-day traffic updates yield only marginal additional improvements."
resource: "https://arxiv.org/abs/2612.41342"
tags:
  - "vehicle-routing-problem"
  - "logistics"
  - "stochastic-demands"
timestamp: "2026-12-27T11:34:43Z"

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
processed_at: "2026-12-27T11:34:43Z"
created_at: "2026-12-27T11:34:43Z"
---

# The Operational Value of Learned Traffic Information in Electric Vehicle Routing and Recharging

**Authors**: Golman Rahmanifar, Mostafa Mohammadi, Tom Van Woensel, Magnus Stålhane, Natalia Isaenko, Gaetano Fusco, Chiara Colombaroni
**Date**: 2026-12-24
**Paper ID**: [openalex:2612.41342](https://arxiv.org/abs/2612.41342)

## Summary

This paper investigates the operational value of learning traffic uncertainty characteristics (time-dependent travel times, variability, and correlations) for electric vehicle routing and recharging using floating-car data. The authors integrate learned traffic information into an adaptive large neighborhood search (ALNS) framework to optimize routes, charging-station visits, and departure times, outperforming mean-based planning by reducing infeasible routes from 9.56% to 2.02%. Out-of-sample evaluations demonstrate that route-aware path selection substantially reduces penalized operational losses, whereas same-day traffic updates yield only marginal additional improvements.

## Key Contributions

- Demonstrates that incorporating learned traffic uncertainty into an adaptive large neighborhood search (ALNS) reduces the infeasible-route rate from 9.56% to 2.02% compared to mean-based planning in electric vehicle routing.
- Shows that route-aware path selection between consecutive stops reduces penalized operational loss by 4.8% relative to a free-flow shortest-path baseline.
- Finds that same-day traffic information provides only limited further improvements over historical learned traffic uncertainty patterns.

## Limitations

Evaluated specifically on electric vehicle routing with time windows and battery constraints using floating-car data from one real urban road network.

## Archivist Review

No candidate concepts or datasets met the strict novelty and reusability criteria for permanent vault entries.

## Links

- [Abstract](https://arxiv.org/abs/2612.41342)
- [PDF](https://arxiv.org/pdf/2612.41342)

