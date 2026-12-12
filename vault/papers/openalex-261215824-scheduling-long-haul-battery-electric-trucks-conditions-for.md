---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Scheduling long-haul battery-electric trucks: conditions for efficient operation"
description: "This paper investigates the conditions under which battery-electric trucks can complete multi-day long-distance routes with durations comparable to diesel trucks by jointly optimizing charging, mandatory breaks, and daily rests. Formulated as a resource-constrained shortest path problem and solved via an exact labeling algorithm, the approach models battery dynamics and driver regulations simultaneously. Evaluation on benchmark instances informed by freight operators reveals that under current technology and planned infrastructure, mean route duration increases by only 1.46% relative to diesel, whereas disabling charging during daily rests increases this penalty to 5.56%."
resource: "https://arxiv.org/abs/2612.15824"
tags:
  - "fleet-scheduling"
  - "stochastic-demands"
timestamp: "2026-12-12T20:22:40Z"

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
processed_at: "2026-12-12T20:22:40Z"
created_at: "2026-12-12T20:22:40Z"
---

# Scheduling long-haul battery-electric trucks: conditions for efficient operation

**Authors**: Steffen J.S. Bakker, Mostafa Mohammadi, Magnus Stålhane, Johan Stafseng, Odd André Hjelkrem
**Date**: 2026-12-09
**Paper ID**: [openalex:2612.15824](https://arxiv.org/abs/2612.15824)

## Summary

This paper investigates the conditions under which battery-electric trucks can complete multi-day long-distance routes with durations comparable to diesel trucks by jointly optimizing charging, mandatory breaks, and daily rests. Formulated as a resource-constrained shortest path problem and solved via an exact labeling algorithm, the approach models battery dynamics and driver regulations simultaneously. Evaluation on benchmark instances informed by freight operators reveals that under current technology and planned infrastructure, mean route duration increases by only 1.46% relative to diesel, whereas disabling charging during daily rests increases this penalty to 5.56%.

## Key Contributions

- Formulates the long-haul battery-electric truck scheduling problem as a resource-constrained shortest path problem combining battery dynamics and driver regulations.
- Develops an exact labeling algorithm that jointly optimizes charging, mandatory breaks, and daily rests along prescribed routes.
- Demonstrates via benchmark instances that under current vehicle technology and planned charging infrastructure, mean route duration increases by only 1.46% relative to diesel trucks.
- Shows through sensitivity analysis that higher energy consumption, lower charging power, and wider station spacing substantially increase time penalties.

## Limitations

Results depend on benchmark route structures and assumed charging infrastructure scenarios; assumes prescribed routes without dynamic traffic or routing adjustments.

## Archivist Review

No concepts or datasets met the strict criteria for standalone archival notes; the domain and tags capture the paper's focus accurately.

## Links

- [Abstract](https://arxiv.org/abs/2612.15824)
- [PDF](https://arxiv.org/pdf/2612.15824)

