---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "From Permutations to Plans: A Controlled Study of Supervised Construction for Fleet-Constrained Vehicle Routing"
description: "This paper studies neural combinatorial optimization for the fleet-constrained capacitated vehicle routing problem (CVRP), where standard generalist neural constructors fail due to strict vehicle budget constraints. The authors propose a fleet-aware supervised construction method paired with a GPU-parallel best-of-K sampling decoder, achieving zero fleet violations at sub-second inference while matching state-of-the-art metaheuristics on operational cost. A controlled analysis further demonstrates that validation likelihood often fails to track true operational objectives, underscoring the importance of decode- and budget-matched evaluations in constrained regimes."
resource: "https://arxiv.org/abs/2612.20115"
tags:
  - "vehicle-routing-problem"
  - "machine-learning"
  - "routing-solver"
timestamp: "2026-12-23T12:07:05Z"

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
processed_at: "2026-12-23T12:07:05Z"
created_at: "2026-12-23T12:07:05Z"
---

# From Permutations to Plans: A Controlled Study of Supervised Construction for Fleet-Constrained Vehicle Routing

**Authors**: Daniela Thyssens, Jonas K. Falkner, Tom Hanika, Lars Schmidt-Thieme
**Date**: 2026-12-12
**Paper ID**: [openalex:2612.20115](https://arxiv.org/abs/2612.20115)

## Summary

This paper studies neural combinatorial optimization for the fleet-constrained capacitated vehicle routing problem (CVRP), where standard generalist neural constructors fail due to strict vehicle budget constraints. The authors propose a fleet-aware supervised construction method paired with a GPU-parallel best-of-K sampling decoder, achieving zero fleet violations at sub-second inference while matching state-of-the-art metaheuristics on operational cost. A controlled analysis further demonstrates that validation likelihood often fails to track true operational objectives, underscoring the importance of decode- and budget-matched evaluations in constrained regimes.

## Key Contributions

- Demonstrates that generalist neural constructors collapse under tight fleet-constrained vehicle routing problems, violating vehicle budgets on 50-100% of tight instances.
- Proposes a fleet-aware supervised construction approach combined with a GPU-parallel best-of-K sampling decoder that achieves 0% fleet violation at sub-second inference.
- Shows that fleet-aware supervised construction matches state-of-the-art metaheuristics on operational costs under matched per-instance compute budgets.
- Conducts a controlled analysis revealing that heatmap architecture choices and validation likelihood do not reliably track operational costs, highlighting the necessity of decode- and budget-matched evaluation.

## Limitations

Limited to the fleet-constrained CVRP regime evaluated under controlled settings.

## Links

- [Abstract](https://arxiv.org/abs/2612.20115)
- [PDF](https://arxiv.org/pdf/2612.20115)

