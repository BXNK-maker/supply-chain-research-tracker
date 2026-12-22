---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Scheduling long-haul battery-electric trucks: conditions for efficient operation"
description: "This paper investigates the operational viability of battery-electric trucks in long-haul freight transport by jointly optimizing charging, mandatory breaks, and daily rests using an exact labeling algorithm for a resource-constrained shortest path problem. Evaluating benchmark instances derived from freight operator interviews, the authors show that current technology and planned charging infrastructure enable electric trucks to complete multi-day routes with a mean duration increase of just 1.46% relative to diesel trucks. Sensitivity analyses reveal that missing overnight charging, lower charging power, or wider station spacing significantly increases time penalties."
resource: "https://arxiv.org/abs/2612.15824"
tags:
  - "vehicle-routing-problem"
  - "decarbonization"
  - "last-mile-delivery"
timestamp: "2026-12-22T12:32:12Z"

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
processed_at: "2026-12-22T12:32:12Z"
created_at: "2026-12-22T12:32:12Z"
---

# Scheduling long-haul battery-electric trucks: conditions for efficient operation

**Authors**: Steffen J.S. Bakker, Mostafa Mohammadi, Magnus Stålhane, Johan Stafseng, Odd André Hjelkrem
**Date**: 2026-12-09
**Paper ID**: [openalex:2612.15824](https://arxiv.org/abs/2612.15824)

## Summary

This paper investigates the operational viability of battery-electric trucks in long-haul freight transport by jointly optimizing charging, mandatory breaks, and daily rests using an exact labeling algorithm for a resource-constrained shortest path problem. Evaluating benchmark instances derived from freight operator interviews, the authors show that current technology and planned charging infrastructure enable electric trucks to complete multi-day routes with a mean duration increase of just 1.46% relative to diesel trucks. Sensitivity analyses reveal that missing overnight charging, lower charging power, or wider station spacing significantly increases time penalties.

## Key Contributions

- Formulated the joint optimization of charging, mandatory breaks, and daily rests for long-haul battery-electric trucks as a resource-constrained shortest path problem solved via an exact labeling algorithm.
- Developed a set of benchmark instances based on freight operator interviews, evaluating current vehicle technology and planned charging infrastructure.
- Demonstrated that at base settings, battery-electric trucks achieve a mean route duration increase of only 1.46% relative to diesel trucks, which increases to 5.56% when overnight charging during daily rests is unavailable.
- Showed that a driver-inspired heuristic produces feasible schedules across all instances, though with route durations averaging 4.66% longer than the exact labeling algorithm.

## Limitations

Route durations are sensitive to higher energy consumption, lower charging power, and wider station spacing, requiring careful alignment between vehicle capabilities and charging infrastructure.

## Archivist Review

Applied strict review standards. The concept of an exact labeling algorithm for electric trucks is too domain-specific and application-bound to warrant a permanent vault note. The open question regarding electric truck scheduling uncertainty is already tracked in the vault under the existing slug 'uncertainty-in-electric-truck-scheduling'.

### Rejected Candidates
- [concept] Resource-Constrained Shortest Path Problem for Electric Trucks (`resource-constrained-shortest-path-electric-trucks`) - not_reusable: Domain-specific application of a resource-constrained shortest path algorithm to electric truck routing rather than a general, reusable ML architectural primitive or method.
- [open_question] Uncertainty in Electric Truck Scheduling (`uncertainty-in-electric-truck-scheduling`) - duplicate_existing: This question is already present in the vault under the exact same slug 'uncertainty-in-electric-truck-scheduling'.

## Links

- [Abstract](https://arxiv.org/abs/2612.15824)
- [PDF](https://arxiv.org/pdf/2612.15824)

