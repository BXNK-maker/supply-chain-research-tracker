---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "The Operational Value of Learned Traffic Information in Electric Vehicle Routing and Recharging"
description: "This paper investigates how learned traffic uncertainty impacts electric vehicle routing, recharging decisions, and path selection under time windows and battery constraints. The authors incorporate learned time-dependent travel-time patterns, variability, and spatial correlations into an adaptive large neighborhood search (ALNS) algorithm. Out-of-sample evaluations on real urban floating-car data reveal that incorporating learned uncertainty substantially reduces route infeasibility compared to mean-based planning. Furthermore, the results demonstrate that the operational value of traffic learning depends critically on the coordination between routing decisions and path selection."
resource: "https://arxiv.org/abs/2612.41342"
tags:
  - "vehicle-routing-problem"
  - "logistics"
  - "operations-research"
  - "time-series"
timestamp: "2027-01-01T13:23:35Z"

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
processed_at: "2027-01-01T13:23:35Z"
created_at: "2027-01-01T13:23:35Z"
---

# The Operational Value of Learned Traffic Information in Electric Vehicle Routing and Recharging

**Authors**: Golman Rahmanifar, Mostafa Mohammadi, Tom Van Woensel, Magnus Stålhane, Natalia Isaenko, Gaetano Fusco, Chiara Colombaroni
**Date**: 2026-12-24
**Paper ID**: [openalex:2612.41342](https://arxiv.org/abs/2612.41342)

## Summary

This paper investigates how learned traffic uncertainty impacts electric vehicle routing, recharging decisions, and path selection under time windows and battery constraints. The authors incorporate learned time-dependent travel-time patterns, variability, and spatial correlations into an adaptive large neighborhood search (ALNS) algorithm. Out-of-sample evaluations on real urban floating-car data reveal that incorporating learned uncertainty substantially reduces route infeasibility compared to mean-based planning. Furthermore, the results demonstrate that the operational value of traffic learning depends critically on the coordination between routing decisions and path selection.

## Key Contributions

- Investigates the operational value of different characteristics of learned traffic uncertainty in electric vehicle routing and recharging problems.
- Integrates learned time-dependent travel-time patterns, variability, and correlations into an adaptive large neighborhood search (ALNS) framework.
- Out-of-sample evaluation on seven unseen traffic days demonstrates that learned uncertainty reduces the infeasible-route rate from 9.56% to 2.02% compared to mean-based planning.
- Shows that route-aware path selection reduces penalized operational loss by 4.8% relative to the free-flow shortest-path baseline.

## Archivist Review

No concepts or datasets met the strict reusability and importance bar for permanent vault notes, as the methods and datasets are standard instantiations within vehicle routing and traffic modeling.

## Links

- [Abstract](https://arxiv.org/abs/2612.41342)
- [PDF](https://arxiv.org/pdf/2612.41342)

