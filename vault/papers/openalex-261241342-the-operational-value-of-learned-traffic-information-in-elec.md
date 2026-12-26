---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "The Operational Value of Learned Traffic Information in Electric Vehicle Routing and Recharging"
description: "This paper investigates how learned traffic uncertainty characteristics—such as time-dependent travel times, variability, and spatial correlations—affect electric vehicle routing and recharging operations. Using floating-car data and an adaptive large neighborhood search (ALNS), the authors demonstrate that incorporating learned uncertainty substantially reduces infeasible routes and improves operational reliability compared to mean-based planning. Furthermore, the findings reveal that the operational value of traffic information depends crucially on route-aware path selection and the planning stage at which information is incorporated."
resource: "https://arxiv.org/abs/2612.41342"
tags:
  - "vehicle-routing-problem"
  - "routing-solver"
  - "time-series"
timestamp: "2026-12-26T11:26:03Z"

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
processed_at: "2026-12-26T11:26:03Z"
created_at: "2026-12-26T11:26:03Z"
---

# The Operational Value of Learned Traffic Information in Electric Vehicle Routing and Recharging

**Authors**: Golman Rahmanifar, Mostafa Mohammadi, Tom Van Woensel, Magnus Stålhane, Natalia Isaenko, Gaetano Fusco, Chiara Colombaroni
**Date**: 2026-12-24
**Paper ID**: [openalex:2612.41342](https://arxiv.org/abs/2612.41342)

## Summary

This paper investigates how learned traffic uncertainty characteristics—such as time-dependent travel times, variability, and spatial correlations—affect electric vehicle routing and recharging operations. Using floating-car data and an adaptive large neighborhood search (ALNS), the authors demonstrate that incorporating learned uncertainty substantially reduces infeasible routes and improves operational reliability compared to mean-based planning. Furthermore, the findings reveal that the operational value of traffic information depends crucially on route-aware path selection and the planning stage at which information is incorporated.

## Key Contributions

- Investigates the operational value of different characteristics of traffic uncertainty (time-dependent patterns, variability, correlations) in electric vehicle routing and recharging.
- Integrates learned traffic uncertainty into an adaptive large neighborhood search (ALNS) that jointly optimizes vehicle routes, charging-station visits, and departure times.
- Demonstrates on real urban floating-car data that learned uncertainty reduces the infeasible-route rate from 9.56% to 2.02% compared to mean-based planning.
- Shows that route-aware path selection reduces penalized operational loss by 4.8% relative to free-flow shortest-path baselines.

## Limitations

Evaluated primarily on specific urban floating-car datasets and vehicle routing configurations; generalizability to broader multi-modal networks remains to be explored.

## Archivist Review

The paper studies the operational value of traffic information in electric vehicle routing using an ALNS heuristic and floating-car data. No concepts or open questions met the high bar for standalone vault notes, as the proposed open question is standard transferability/scalability future work.

### Rejected Candidates
- [open_question] Transferability and Scalability of EV Routing Policies (`transferability-and-scalability-of-ev-routing-policies`) - not_novel: Standard future work asking for broader evaluation across cities, seasons, and fleets rather than a specific unresolved algorithmic bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2612.41342)
- [PDF](https://arxiv.org/pdf/2612.41342)

