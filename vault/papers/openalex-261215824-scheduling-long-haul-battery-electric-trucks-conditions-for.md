---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Scheduling long-haul battery-electric trucks: conditions for efficient operation"
description: "This paper investigates the operational conditions enabling multi-day long-haul battery-electric trucks to match diesel truck route durations by jointly optimizing charging, mandatory breaks, and daily rests. Formulated as a resource-constrained shortest path problem, the problem is solved using an exact labeling algorithm that integrates battery dynamics and driver regulations. Evaluation on benchmark instances shows that current vehicle technology and planned charging infrastructure limit the mean route duration increase relative to diesel to just 1.46%, while removing charging during daily rests increases this penalty to 5.56%."
resource: "https://arxiv.org/abs/2612.15824"
tags:
  - "vehicle-routing-problem"
  - "decarbonization"
  - "routing-solver"
timestamp: "2026-12-19T10:35:43Z"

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
  - name: "uncertainty-in-electric-truck-scheduling"
    description: "Investigate how uncertainty in travel times, energy consumption rates, and real-time charging station availability/queuing affects the performance and reliability of optimized battery-electric truck schedules."
skill: "GeneralMLSkill"
processed_at: "2026-12-19T10:35:43Z"
created_at: "2026-12-19T10:35:43Z"
---

# Scheduling long-haul battery-electric trucks: conditions for efficient operation

**Authors**: Steffen J.S. Bakker, Mostafa Mohammadi, Magnus Stålhane, Johan Stafseng, Odd André Hjelkrem
**Date**: 2026-12-09
**Paper ID**: [openalex:2612.15824](https://arxiv.org/abs/2612.15824)

## Summary

This paper investigates the operational conditions enabling multi-day long-haul battery-electric trucks to match diesel truck route durations by jointly optimizing charging, mandatory breaks, and daily rests. Formulated as a resource-constrained shortest path problem, the problem is solved using an exact labeling algorithm that integrates battery dynamics and driver regulations. Evaluation on benchmark instances shows that current vehicle technology and planned charging infrastructure limit the mean route duration increase relative to diesel to just 1.46%, while removing charging during daily rests increases this penalty to 5.56%.

## Key Contributions

- Formulated long-haul battery-electric truck scheduling as a resource-constrained shortest path problem jointly modeling battery dynamics and driver regulations.
- Developed an exact labeling algorithm to optimize charging, mandatory breaks, and daily rests along prescribed routes.
- Demonstrated through benchmark instances that under current technology and planned infrastructure, the mean increase in route duration relative to diesel trucks is only 1.46%.
- Showed that removing charging during daily rests increases the route duration penalty to 5.56%, and that partial charging provides modest time savings over full charging.

## Limitations

Sensitivity analyses indicate that higher energy consumption, lower charging power, and wider station spacing substantially increase time penalties, highlighting sensitivity to infrastructure and vehicle parameters.

## Open Questions & Future Work

- [[uncertainty-in-electric-truck-scheduling]]

## Archivist Review

The paper presents an exact labeling algorithm and benchmark instances for long-haul battery-electric truck scheduling, which falls under operations research and vehicle routing rather than core machine learning concepts or reusable datasets. All candidate items were evaluated against our scarcity and reusability standards.

### Approved Open Questions
- Uncertainty in Long-Haul Electric Truck Scheduling: Addressing uncertainty is critical for bridging the gap between deterministic routing models and the stochastic realities of long-haul freight operations.

### Rejected Candidates
- [open_question] Uncertainty in Long-Haul Electric Truck Scheduling (`uncertainty-in-electric-truck-scheduling`) - low_impact: While an interesting future research direction, it is a standard domain-specific extension for deterministic routing models rather than a foundational cross-cutting ML bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2612.15824)
- [PDF](https://arxiv.org/pdf/2612.15824)

