---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "The Operational Value of Learned Traffic Information in Electric Vehicle Routing and Recharging"
description: "This paper investigates the operational value of learning traffic uncertainty characteristics—such as time-dependent travel times, variability, and cross-road correlations—for electric vehicle routing and recharging problems. Using floating-car data from an urban road network, the authors incorporate learned uncertainty into a learning-enhanced adaptive large neighborhood search (ALNS) framework. Out-of-sample evaluations across seven unseen traffic days demonstrate that accounting for learned uncertainty significantly reduces infeasible routes and improves overall operational reliability compared to traditional mean-based planning."
resource: "https://arxiv.org/abs/2612.41342"
tags:
  - "vehicle-routing-problem"
  - "operations-research"
  - "stochastic-demands"
  - "logistics"
timestamp: "2026-12-30T12:34:04Z"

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
processed_at: "2026-12-30T12:34:04Z"
created_at: "2026-12-30T12:34:04Z"
---

# The Operational Value of Learned Traffic Information in Electric Vehicle Routing and Recharging

**Authors**: Golman Rahmanifar, Mostafa Mohammadi, Tom Van Woensel, Magnus Stålhane, Natalia Isaenko, Gaetano Fusco, Chiara Colombaroni
**Date**: 2026-12-24
**Paper ID**: [openalex:2612.41342](https://arxiv.org/abs/2612.41342)

## Summary

This paper investigates the operational value of learning traffic uncertainty characteristics—such as time-dependent travel times, variability, and cross-road correlations—for electric vehicle routing and recharging problems. Using floating-car data from an urban road network, the authors incorporate learned uncertainty into a learning-enhanced adaptive large neighborhood search (ALNS) framework. Out-of-sample evaluations across seven unseen traffic days demonstrate that accounting for learned uncertainty significantly reduces infeasible routes and improves overall operational reliability compared to traditional mean-based planning.

## Key Contributions

- Investigates which characteristics of traffic uncertainty (time-dependent travel-time patterns, variability, and cross-road correlations) are worth learning for electric vehicle routing and recharging.
- Integrates learned traffic uncertainty into an adaptive large neighborhood search (ALNS) that optimizes vehicle routes, charging-station visits, and departure times.
- Shows through out-of-sample evaluation on seven unseen traffic days that learned uncertainty reduces the infeasible-route rate from 9.56% to 2.02% compared to mean-based planning.
- Demonstrates that route-aware path selection between consecutive stops reduces penalized operational loss by 4.8% relative to a free-flow shortest-path baseline.

## Limitations

Evaluated specifically on urban electric vehicle routing with floating-car data; generalization to other domains or broader multi-modal logistics networks remains to be explored.

## Archivist Review

No novel concepts or datasets warrant permanent archival notes beyond standard routing algorithms and problem domains.

## Links

- [Abstract](https://arxiv.org/abs/2612.41342)
- [PDF](https://arxiv.org/pdf/2612.41342)

