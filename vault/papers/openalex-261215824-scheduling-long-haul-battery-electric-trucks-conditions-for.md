---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Scheduling long-haul battery-electric trucks: conditions for efficient operation"
description: "This paper investigates the operational viability and conditions for efficient long-haul battery-electric truck transport by jointly optimizing charging, mandatory breaks, and daily rests. Formulating the task as a resource-constrained shortest path problem solved via an exact labeling algorithm, the authors evaluate route durations across benchmark instances representing various vehicle characteristics and charging conditions. Results indicate that under current technology and planned charging infrastructure, battery-electric trucks can achieve route durations close to diesel trucks (mean increase of 1.46%), whereas restricting charging during daily rests increases this penalty to 5.56%."
resource: "https://arxiv.org/abs/2612.15824"
tags:
  - "vehicle-routing-problem"
  - "combinatorial-optimization"
  - "decarbonization"
  - "fleet-scheduling"
timestamp: "2026-12-20T10:34:22Z"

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
    description: "Future work could examine how uncertainty in travel times, energy consumption, and charger availability affects schedule performance and reliability for long-haul battery-electric truck operations."
skill: "GeneralMLSkill"
processed_at: "2026-12-20T10:34:22Z"
created_at: "2026-12-20T10:34:22Z"
---

# Scheduling long-haul battery-electric trucks: conditions for efficient operation

**Authors**: Steffen J.S. Bakker, Mostafa Mohammadi, Magnus Stålhane, Johan Stafseng, Odd André Hjelkrem
**Date**: 2026-12-09
**Paper ID**: [openalex:2612.15824](https://arxiv.org/abs/2612.15824)

## Summary

This paper investigates the operational viability and conditions for efficient long-haul battery-electric truck transport by jointly optimizing charging, mandatory breaks, and daily rests. Formulating the task as a resource-constrained shortest path problem solved via an exact labeling algorithm, the authors evaluate route durations across benchmark instances representing various vehicle characteristics and charging conditions. Results indicate that under current technology and planned charging infrastructure, battery-electric trucks can achieve route durations close to diesel trucks (mean increase of 1.46%), whereas restricting charging during daily rests increases this penalty to 5.56%.

## Key Contributions

- Formulates the scheduling of long-haul battery-electric trucks as a resource-constrained shortest path problem jointly modeling battery dynamics and driver regulations.
- Develops an exact labeling algorithm to jointly optimize charging, mandatory breaks, and daily rests along prescribed routes.
- Demonstrates via benchmark instances that under current technology and planned infrastructure, mean route duration increases by only 1.46% relative to diesel trucks, which increases to 5.56% if charging during daily rests is unavailable.

## Limitations

The study assumes prescribed routes and evaluates scenarios based on deterministic or modeled parameters, noting that higher energy consumption, lower charging power, and wider station spacing can substantially increase time penalties.

## Open Questions & Future Work

- [[uncertainty-in-electric-truck-scheduling]]

## Archivist Review

Applied strict standards for the knowledge vault, rejecting non-ML operations research methods and reusing the existing open question on electric truck scheduling uncertainty to avoid duplication.

### Approved Open Questions
- Uncertainty in Electric Truck Scheduling: Understanding how stochastic elements like traffic congestion and charging station wait times impact battery-electric truck schedules is critical for deploying robust routing and scheduling algorithms in commercial logistics.

### Rejected Candidates
- [open_question] Uncertainty in Long-Haul Electric Trucking (`uncertainty-in-long-haul-electric-trucking`) - duplicate_existing: Duplicate of existing vault question uncertainty-in-electric-truck-scheduling.

## Links

- [Abstract](https://arxiv.org/abs/2612.15824)
- [PDF](https://arxiv.org/pdf/2612.15824)

