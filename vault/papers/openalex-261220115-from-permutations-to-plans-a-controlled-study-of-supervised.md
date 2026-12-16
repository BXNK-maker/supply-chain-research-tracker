---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "From Permutations to Plans: A Controlled Study of Supervised Construction for Fleet-Constrained Vehicle Routing"
description: "This paper investigates neural combinatorial optimization for the fleet-constrained capacitated vehicle routing problem (CVRP), where hard vehicle budgets couple routing with customer-to-vehicle assignment. Under a controlled evaluation, generalist neural constructors fail completely on tight-fleet instances, whereas a fleet-aware supervised construction approach paired with a GPU-parallel best-of-K sampling decoder achieves zero fleet violation at sub-second inference. The method matches state-of-the-art metaheuristics on operational cost under a matched per-instance budget, offering predictable, bounded operational costs required for logistics planning."
resource: "https://arxiv.org/abs/2612.20115"
tags:
  - "machine-learning"
  - "vehicle-routing-problem"
  - "neural-routing-solver"
  - "combinatorial-optimization"
timestamp: "2026-12-16T16:04:06Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Daniela Thyssens"
  - literal: "Jonas K. Falkner"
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
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-16T16:04:06Z"
created_at: "2026-12-16T16:04:06Z"
---

# From Permutations to Plans: A Controlled Study of Supervised Construction for Fleet-Constrained Vehicle Routing

**Authors**: Daniela Thyssens, Jonas K. Falkner, Tom Hanika, Lars Schmidt-Thieme
**Date**: 2026-12-12
**Paper ID**: [openalex:2612.20115](https://arxiv.org/abs/2612.20115)

## Summary

This paper investigates neural combinatorial optimization for the fleet-constrained capacitated vehicle routing problem (CVRP), where hard vehicle budgets couple routing with customer-to-vehicle assignment. Under a controlled evaluation, generalist neural constructors fail completely on tight-fleet instances, whereas a fleet-aware supervised construction approach paired with a GPU-parallel best-of-K sampling decoder achieves zero fleet violation at sub-second inference. The method matches state-of-the-art metaheuristics on operational cost under a matched per-instance budget, offering predictable, bounded operational costs required for logistics planning.

## Key Contributions

- Demonstrates that generalist neural combinatorial optimization constructors collapse under hard fleet constraints, violating vehicle budgets on 50-100% of tight-fleet CVRP instances.
- Proposes fleet-aware supervised construction paired with a GPU-parallel best-of-K sampling decoder to achieve 0% fleet violation at sub-second inference.
- Shows that the proposed fleet-aware supervised method matches state-of-the-art metaheuristics on operational cost while strictly honoring pre-specified fleet budgets.
- Provides a controlled analysis showing that heatmap architecture and normalization choices have minor impact, whereas decode- and budget-matched evaluation is essential for realistic assessment.

## Limitations

None explicitly stated in the abstract.

## Links

- [Abstract](https://arxiv.org/abs/2612.20115)
- [PDF](https://arxiv.org/pdf/2612.20115)

