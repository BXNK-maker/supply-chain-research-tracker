---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Scheduling long-haul battery-electric trucks: conditions for efficient operation"
description: "This paper investigates the conditions required for battery-electric trucks to efficiently complete multi-day long-distance routes with durations comparable to diesel trucks. The authors formulate the joint optimization of charging, mandatory breaks, and daily rests as a resource-constrained shortest path problem, solved using an exact labeling algorithm that models both battery dynamics and driver regulations. Evaluations on benchmark instances reflecting realistic route structures and charging conditions show that electric trucks can achieve route durations close to diesel trucks, provided that vehicle capabilities, charging opportunities, and driver schedules are carefully aligned."
resource: "https://arxiv.org/abs/2612.15824"
tags:
  - "decarbonization"
  - "vehicle-routing-problem"
  - "routing-solver"
  - "last-mile-delivery"
timestamp: "2026-12-18T11:09:22Z"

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
processed_at: "2026-12-18T11:09:22Z"
created_at: "2026-12-18T11:09:22Z"
---

# Scheduling long-haul battery-electric trucks: conditions for efficient operation

**Authors**: Steffen J.S. Bakker, Mostafa Mohammadi, Magnus Stålhane, Johan Stafseng, Odd André Hjelkrem
**Date**: 2026-12-09
**Paper ID**: [openalex:2612.15824](https://arxiv.org/abs/2612.15824)

## Summary

This paper investigates the conditions required for battery-electric trucks to efficiently complete multi-day long-distance routes with durations comparable to diesel trucks. The authors formulate the joint optimization of charging, mandatory breaks, and daily rests as a resource-constrained shortest path problem, solved using an exact labeling algorithm that models both battery dynamics and driver regulations. Evaluations on benchmark instances reflecting realistic route structures and charging conditions show that electric trucks can achieve route durations close to diesel trucks, provided that vehicle capabilities, charging opportunities, and driver schedules are carefully aligned.

## Key Contributions

- Formulates the long-haul battery-electric truck scheduling problem with joint charging, mandatory breaks, and daily rests as a resource-constrained shortest path problem solved via an exact labeling algorithm.
- Demonstrates through benchmark evaluations that current vehicle technology and planned charging infrastructure yield a mean route duration increase of only 1.46% relative to diesel trucks.
- Shows that disabling charging during daily rests increases the mean route duration penalty to 5.56%, and partial charging yields modest time savings over full charging.
- Evaluates a driver-inspired heuristic which successfully finds feasible schedules for all instances with an average route duration increase of 4.66% over the exact labeling algorithm.

## Limitations

Assumes prescribed routes and evaluates specific parameter scenarios regarding energy consumption, charging power, and station spacing.

## Archivist Review

No specific reusable core concepts or datasets proposed that merit standalone vault entries beyond standard domain terminology.

## Links

- [Abstract](https://arxiv.org/abs/2612.15824)
- [PDF](https://arxiv.org/pdf/2612.15824)

