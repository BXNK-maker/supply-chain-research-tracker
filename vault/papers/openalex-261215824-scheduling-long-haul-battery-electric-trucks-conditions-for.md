---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Scheduling long-haul battery-electric trucks: conditions for efficient operation"
description: "This paper investigates the operational viability and efficiency of battery-electric trucks on multi-day long-distance freight routes by jointly optimizing charging, mandatory driver breaks, and daily rests. The problem is formulated as a resource-constrained shortest path problem and solved using an exact labeling algorithm that integrates battery dynamics and driver regulations. Evaluated on realistic benchmark instances informed by freight operators, the results show that under current vehicle technology and planned charging infrastructure, electric truck route durations are on average only 1.46% longer than diesel trucks. However, limitations in charging infrastructure, overnight charging availability, or vehicle efficiency can significantly increase these time penalties."
resource: "https://arxiv.org/abs/2612.15824"
tags:
  - "fleet-scheduling"
  - "decarbonization"
  - "stochastic-demands"
  - "vehicle-routing-problem"
timestamp: "2026-12-13T19:48:05Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Steffen J.S. Bakker"
  - literal: "Mostafa Mohammadi"
  - literal: "Magnus Stålhane"
  - literal: "Johan Stafseng"
  - literal: "Odd André Hjelkrem"
issued:
  date-parts:
    - [2026, 12, 9]

# Domain-specific custom fields
paper_id: "2612.15824"
paper_source: "openalex"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  - name: "stochasticity-in-electric-truck-scheduling"
    description: "Examine how uncertainty in travel times, energy consumption, and charger availability affects schedule performance and reliability in electric truck operations."
skill: "GeneralMLSkill"
processed_at: "2026-12-13T19:48:05Z"
created_at: "2026-12-13T19:48:05Z"
---

# Scheduling long-haul battery-electric trucks: conditions for efficient operation

**Authors**: Steffen J.S. Bakker, Mostafa Mohammadi, Magnus Stålhane, Johan Stafseng, Odd André Hjelkrem
**Date**: 2026-12-09
**Paper ID**: [openalex:2612.15824](https://arxiv.org/abs/2612.15824)

## Summary

This paper investigates the operational viability and efficiency of battery-electric trucks on multi-day long-distance freight routes by jointly optimizing charging, mandatory driver breaks, and daily rests. The problem is formulated as a resource-constrained shortest path problem and solved using an exact labeling algorithm that integrates battery dynamics and driver regulations. Evaluated on realistic benchmark instances informed by freight operators, the results show that under current vehicle technology and planned charging infrastructure, electric truck route durations are on average only 1.46% longer than diesel trucks. However, limitations in charging infrastructure, overnight charging availability, or vehicle efficiency can significantly increase these time penalties.

## Key Contributions

- Formulated the long-haul battery-electric truck scheduling problem as a resource-constrained shortest path problem, jointly modeling battery dynamics and driver regulations.
- Developed an exact labeling algorithm to jointly optimize charging, mandatory breaks, and daily rests along prescribed routes.
- Demonstrated through benchmark instances that current vehicle technology and planned charging infrastructure achieve a mean increase in route duration of only 1.46% relative to diesel trucks.
- Evaluated sensitivity to vehicle characteristics, charging power, station spacing, and charging availability during daily rests, showing time penalties increase substantially under constrained conditions.

## Limitations

Evaluated on prescribed routes rather than network-wide freight routing; relies on specific assumptions regarding charging infrastructure deployment and battery dynamics.

## Open Questions & Future Work

- [[stochasticity-in-electric-truck-scheduling]]

## Archivist Review

The paper provides valuable operations research insights into battery-electric truck scheduling, but does not introduce a standalone reusable ML concept or dataset. The open question regarding stochasticity is a standard extension in routing literature and does not warrant a permanent vault entry.

### Approved Open Questions
- Stochasticity in Electric Truck Scheduling: Accounting for stochasticity in real-world freight operations is crucial for closing the gap between theoretical routing models and deployable commercial logistics solutions.

### Rejected Candidates
- [open_question] Stochasticity in Electric Truck Scheduling (`stochasticity-in-electric-truck-scheduling`) - low_impact: The open question is essentially a routine request for stochastic extensions to a deterministic routing model.

## Links

- [Abstract](https://arxiv.org/abs/2612.15824)
- [PDF](https://arxiv.org/pdf/2612.15824)

