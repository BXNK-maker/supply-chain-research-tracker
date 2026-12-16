---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Scheduling long-haul battery-electric trucks: conditions for efficient operation"
description: "This paper investigates the operational conditions enabling battery-electric trucks to complete multi-day long-haul routes with durations comparable to diesel trucks. The authors formulate the joint optimization of charging, mandatory breaks, and daily rests as a resource-constrained shortest path problem solved via an exact labeling algorithm. Using benchmark instances derived from freight operator interviews, the evaluation reveals that under current technology and planned charging infrastructure, battery-electric trucks increase route duration by a mean of just 1.46% over diesel. Sensitivity analyses further highlight that maintaining this efficiency requires careful alignment of vehicle capabilities, charging power, station spacing, and driver scheduling regulations."
resource: "https://arxiv.org/abs/2612.15824"
tags:
  - "vehicle-routing-problem"
  - "decarbonization"
timestamp: "2026-12-16T16:04:30Z"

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
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-16T16:04:30Z"
created_at: "2026-12-16T16:04:30Z"
---

# Scheduling long-haul battery-electric trucks: conditions for efficient operation

**Authors**: Steffen J.S. Bakker, Mostafa Mohammadi, Magnus Stålhane, Johan Stafseng, Odd André Hjelkrem
**Date**: 2026-12-09
**Paper ID**: [openalex:2612.15824](https://arxiv.org/abs/2612.15824)

## Summary

This paper investigates the operational conditions enabling battery-electric trucks to complete multi-day long-haul routes with durations comparable to diesel trucks. The authors formulate the joint optimization of charging, mandatory breaks, and daily rests as a resource-constrained shortest path problem solved via an exact labeling algorithm. Using benchmark instances derived from freight operator interviews, the evaluation reveals that under current technology and planned charging infrastructure, battery-electric trucks increase route duration by a mean of just 1.46% over diesel. Sensitivity analyses further highlight that maintaining this efficiency requires careful alignment of vehicle capabilities, charging power, station spacing, and driver scheduling regulations.

## Key Contributions

- Formulated the long-haul battery-electric truck scheduling problem as a resource-constrained shortest path problem, jointly optimizing charging, mandatory breaks, and daily rests using an exact labeling algorithm.
- Developed a set of benchmark instances based on freight operator interviews, evaluating vehicle characteristics, charging infrastructure, and driver regulations.
- Demonstrated that under current vehicle technology and planned charging infrastructure, battery-electric trucks achieve a mean route duration increase of only 1.46% relative to diesel trucks.
- Showed that restricting charging during daily rests increases route duration penalties to 5.56%, and that partial charging provides modest time savings over full charging.

## Limitations

Future work could extend the approach to broader network-level routing and fleet-wide dispatching rather than prescribed single routes.

## Archivist Review

The paper addresses scheduling and resource-constrained shortest path problems for battery-electric trucks. No novel cross-cutting ML concepts or unique open questions emerged that are not already covered by existing vault items like stochasticity-in-electric-truck-scheduling.

### Rejected Candidates
- [open_question] Uncertainty in Electric Truck Scheduling (`uncertainty-in-electric-truck-scheduling`) - duplicate_existing: Closely related to existing vault open question 'stochasticity-in-electric-truck-scheduling' regarding electric truck scheduling uncertainties.

## Links

- [Abstract](https://arxiv.org/abs/2612.15824)
- [PDF](https://arxiv.org/pdf/2612.15824)

