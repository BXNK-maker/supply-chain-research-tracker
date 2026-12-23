---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Scheduling long-haul battery-electric trucks: conditions for efficient operation"
description: "This paper investigates the operational conditions enabling battery-electric trucks to complete multi-day long-distance freight routes with durations comparable to diesel trucks. The problem is formulated as a resource-constrained shortest path problem and solved via an exact labeling algorithm that simultaneously accounts for battery dynamics and driver regulations. Evaluations on operator-informed benchmark instances reveal that current technology and planned charging infrastructure achieve a mean route duration increase of just 1.46% relative to diesel, whereas restricting charging during daily rests increases this penalty to 5.56%. Furthermore, partial charging provides consistent time savings over full charging, and sensitivity analyses highlight the critical impact of energy consumption rates, charging power, and station spacing."
resource: "https://arxiv.org/abs/2612.15824"
tags:
  - "routing-solver"
  - "demand-forecasting"
timestamp: "2026-12-23T12:10:32Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Steffen J.S. Bakker"
  - literal: "Mostafa Mohammadi"
  - literal: "Magnus Stålhane"
  - literal: "Johan Stafseng"
  - literal: "Odd André Hjelkrem"
  - literal: "Steffen J. S. Bakker"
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
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-23T12:10:32Z"
created_at: "2026-12-23T12:10:32Z"
---

# Scheduling long-haul battery-electric trucks: conditions for efficient operation

**Authors**: Steffen J.S. Bakker, Mostafa Mohammadi, Magnus Stålhane, Johan Stafseng, Odd André Hjelkrem, Steffen J. S. Bakker
**Date**: 2026-12-09
**Paper ID**: [openalex:2612.15824](https://arxiv.org/abs/2612.15824)

## Summary

This paper investigates the operational conditions enabling battery-electric trucks to complete multi-day long-distance freight routes with durations comparable to diesel trucks. The problem is formulated as a resource-constrained shortest path problem and solved via an exact labeling algorithm that simultaneously accounts for battery dynamics and driver regulations. Evaluations on operator-informed benchmark instances reveal that current technology and planned charging infrastructure achieve a mean route duration increase of just 1.46% relative to diesel, whereas restricting charging during daily rests increases this penalty to 5.56%. Furthermore, partial charging provides consistent time savings over full charging, and sensitivity analyses highlight the critical impact of energy consumption rates, charging power, and station spacing.

## Key Contributions

- Formulates the long-haul battery-electric truck scheduling problem as a resource-constrained shortest path problem jointly modeling battery dynamics and driver regulations.
- Develops an exact labeling algorithm to jointly optimize charging, mandatory breaks, and daily rests along prescribed routes.
- Demonstrates through benchmark instances that under current vehicle technology and planned charging infrastructure, the mean increase in route duration relative to diesel is only 1.46%.
- Shows that removing charging during daily rests increases the route duration penalty to 5.56%, and partial charging yields modest time savings over full charging.

## Limitations

Evaluated on specific benchmark instances derived from freight operator interviews and scenario assumptions; sensitivity analyses show high dependence on energy consumption, charging power, and station spacing.

## Archivist Review

Applied strict curation standards, rejecting paper-local optimization formulations and routine extensions of scheduling models. No candidates met the high threshold for permanent vault notes.

### Rejected Candidates
- [open_question] Uncertainty in Long-Haul Electric Truck Scheduling (`stochastic-long-haul-bet-scheduling`) - not_novel: Standard future work request for stochastic or robust extensions of deterministic vehicle routing/scheduling models without a distinct theoretical bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2612.15824)
- [PDF](https://arxiv.org/pdf/2612.15824)

