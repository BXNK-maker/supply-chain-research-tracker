---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "From Permutations to Plans: A Controlled Study of Supervised Construction for Fleet-Constrained Vehicle Routing"
description: "This paper studies the fleet-constrained Capacitated Vehicle Routing Problem (CVRP) within neural combinatorial optimization, demonstrating that generalist neural constructors fail completely on tight fleet bounds while engineered metaheuristics and fleet-aware supervised constructors succeed. By pairing a fleet-aware supervised construction model with a GPU-parallel best-of-K sampling decoder, the authors achieve 0% fleet violation at sub-second inference and match state-of-the-art metaheuristics on operational cost. The controlled study highlights that validation likelihood fails to track the true objective, proving that decode- and budget-matched evaluation against appropriate baselines is essential in constrained operational regimes."
resource: "https://arxiv.org/abs/2612.20115"
tags:
  - "machine-learning"
  - "neural-routing-solver"
  - "vehicle-routing-problem"
  - "combinatorial-optimization"
timestamp: "2026-12-20T10:34:08Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Daniela Thyssens"
  - literal: "Jonas_K. Falkner"
  - literal: "Tom Hanika"
  - literal: "Lars Schmidt-Thieme"
issued:
  date-parts:
    - [2026, 12, 12]

# Domain-specific custom fields
paper_id: "2612.20115"
paper_source: "openalex"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  - name: "jointly-learning-decoder-and-representation"
    description: "Developing joint training paradigms where the solution decoder is learned end-to-end alongside the representation network instead of relying on decoupled heuristic search or sampling decoders."
  - name: "amortizing-fleet-size-in-single-model"
    description: "Constructing a single unified neural model capable of amortizing predictions across varying vehicle fleet sizes and capacities without requiring retrained models for every distinct fleet bound."
skill: "GeneralMLSkill"
processed_at: "2026-12-20T10:34:08Z"
created_at: "2026-12-20T10:34:08Z"
---

# From Permutations to Plans: A Controlled Study of Supervised Construction for Fleet-Constrained Vehicle Routing

**Authors**: Daniela Thyssens, Jonas_K. Falkner, Tom Hanika, Lars Schmidt-Thieme
**Date**: 2026-12-12
**Paper ID**: [openalex:2612.20115](https://arxiv.org/abs/2612.20115)

## Summary

This paper studies the fleet-constrained Capacitated Vehicle Routing Problem (CVRP) within neural combinatorial optimization, demonstrating that generalist neural constructors fail completely on tight fleet bounds while engineered metaheuristics and fleet-aware supervised constructors succeed. By pairing a fleet-aware supervised construction model with a GPU-parallel best-of-K sampling decoder, the authors achieve 0% fleet violation at sub-second inference and match state-of-the-art metaheuristics on operational cost. The controlled study highlights that validation likelihood fails to track the true objective, proving that decode- and budget-matched evaluation against appropriate baselines is essential in constrained operational regimes.

## Key Contributions

- Demonstrates that generalist neural combinatorial optimization constructors collapse under tight fleet-constrained CVRP, violating vehicle budgets on 50-100% of tight-fleet instances.
- Introduces a fleet-aware supervised construction method paired with a GPU-parallel best-of-K sampling decoder that achieves 0% fleet violation at sub-second inference.
- Shows that decode- and budget-matched fleet-aware supervised construction matches state-of-the-art metaheuristics on operational cost while guaranteeing strict operational feasibility.

## Limitations

Validation likelihood fails to track the true operational objective, necessitating decode- and budget-matched evaluation.

## Open Questions & Future Work

- [[jointly-learning-decoder-and-representation]]
- [[amortizing-fleet-size-in-single-model]]

## Archivist Review

Approved two specific, technically rich open questions from the paper's future work on neural combinatorial optimization, while rejecting generic scale-up framing. No concepts or datasets met the strict reusability threshold.

### Approved Open Questions
- Jointly Learning Decoder and Representation: Crucial for improving gradient flow, alignment between training objectives and decoding performance, and overall end-to-end optimality in neural routing models.
- Amortizing Fleet Size in a Single Model: Essential for practical logistics deployment where fleet sizes and availability fluctuate dynamically across operational cycles.

### Rejected Candidates
- [open_question] Scaling to Large Industrial Instances (`scaling-to-large-industrial-instances`) - low_impact: Too broad and general as a future scale-up direction rather than a specific algorithmic bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2612.20115)
- [PDF](https://arxiv.org/pdf/2612.20115)

