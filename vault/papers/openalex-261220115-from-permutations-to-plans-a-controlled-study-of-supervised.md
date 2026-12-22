---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "From Permutations to Plans: A Controlled Study of Supervised Construction for Fleet-Constrained Vehicle Routing"
description: "This paper investigates neural combinatorial optimization in the fleet-constrained capacitated vehicle routing problem, where hard bounds on vehicle budgets make generalist neural constructors collapse with 50-100% violations. The authors propose a fleet-aware supervised construction approach paired with a GPU-parallel best-of-K sampling decoder that achieves 0% fleet violation at sub-second inference and matches state-of-the-art metaheuristics. A controlled analysis reveals that validation likelihood fails to track the true objective, demonstrating that the constrained regime is where specialized neural combinatorial optimization provides distinct operational value."
resource: "https://arxiv.org/abs/2612.20115"
tags:
  - "vehicle-routing-problem"
  - "combinatorial-optimization"
  - "fleet-scheduling"
  - "machine-learning"
timestamp: "2026-12-22T12:31:47Z"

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
processed_at: "2026-12-22T12:31:47Z"
created_at: "2026-12-22T12:31:47Z"
---

# From Permutations to Plans: A Controlled Study of Supervised Construction for Fleet-Constrained Vehicle Routing

**Authors**: Daniela Thyssens, Jonas K. Falkner, Tom Hanika, Lars Schmidt-Thieme
**Date**: 2026-12-12
**Paper ID**: [openalex:2612.20115](https://arxiv.org/abs/2612.20115)

## Summary

This paper investigates neural combinatorial optimization in the fleet-constrained capacitated vehicle routing problem, where hard bounds on vehicle budgets make generalist neural constructors collapse with 50-100% violations. The authors propose a fleet-aware supervised construction approach paired with a GPU-parallel best-of-K sampling decoder that achieves 0% fleet violation at sub-second inference and matches state-of-the-art metaheuristics. A controlled analysis reveals that validation likelihood fails to track the true objective, demonstrating that the constrained regime is where specialized neural combinatorial optimization provides distinct operational value.

## Key Contributions

- Proposes fleet-aware supervised construction for fleet-constrained vehicle routing, overcoming the 50-100% failure rate of generalist neural constructors on tight-fleet instances.
- Demonstrates that a GPU-parallel best-of-K sampling decoder paired with fleet-aware supervised construction attains 0% fleet violation at sub-second inference while matching state-of-the-art metaheuristics on operational cost.
- Establishes through controlled analysis that decoder- and budget-matched evaluation is essential, as validation likelihood fails to track the true operational cost objective.

## Archivist Review

The paper analyzes fleet-constrained vehicle routing using supervised construction and GPU-parallel best-of-K sampling. No new concepts or well-bounded open questions met the rigorous scarcity and novelty standards of the vault.

### Rejected Candidates
- [open_question] Scaling and Amortizing Fleet-Constrained NCO (`scaling-and-amortizing-fleet-constrained-nco`) - other: The candidate open question combines multiple disparate future work directions (scaling, joint representation-decoder learning, amortization over vehicle counts, and native heatmap encoding) rather than focusing on a single, well-bounded research bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2612.20115)
- [PDF](https://arxiv.org/pdf/2612.20115)

