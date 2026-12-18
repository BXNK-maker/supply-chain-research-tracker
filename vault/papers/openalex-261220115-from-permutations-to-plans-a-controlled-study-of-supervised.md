---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "From Permutations to Plans: A Controlled Study of Supervised Construction for Fleet-Constrained Vehicle Routing"
description: "This paper investigates neural combinatorial optimization for the fleet-constrained capacitated vehicle routing problem (CVRP), where a hard bound on the number of vehicles couples routing with customer assignment. The authors demonstrate that generalist neural constructors fail heavily on tight-fleet instances, whereas a fleet-aware supervised construction method paired with a GPU-parallel best-of-K sampling decoder achieves zero fleet violations at sub-second inference. Furthermore, the approach matches state-of-the-art metaheuristics in operational cost while offering guaranteed adherence to vehicle budget constraints."
resource: "https://arxiv.org/abs/2612.20115"
tags:
  - "vehicle-routing-problem"
  - "combinatorial-optimization"
  - "machine-learning"
  - "routing-solver"
timestamp: "2026-12-18T11:07:13Z"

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
processed_at: "2026-12-18T11:07:13Z"
created_at: "2026-12-18T11:07:13Z"
---

# From Permutations to Plans: A Controlled Study of Supervised Construction for Fleet-Constrained Vehicle Routing

**Authors**: Daniela Thyssens, Jonas K. Falkner, Tom Hanika, Lars Schmidt-Thieme
**Date**: 2026-12-12
**Paper ID**: [openalex:2612.20115](https://arxiv.org/abs/2612.20115)

## Summary

This paper investigates neural combinatorial optimization for the fleet-constrained capacitated vehicle routing problem (CVRP), where a hard bound on the number of vehicles couples routing with customer assignment. The authors demonstrate that generalist neural constructors fail heavily on tight-fleet instances, whereas a fleet-aware supervised construction method paired with a GPU-parallel best-of-K sampling decoder achieves zero fleet violations at sub-second inference. Furthermore, the approach matches state-of-the-art metaheuristics in operational cost while offering guaranteed adherence to vehicle budget constraints.

## Key Contributions

- Proposes fleet-aware supervised construction for fleet-constrained capacitated vehicle routing problems, maintaining 0% fleet violation on tight-fleet instances.
- Pairs the supervised construction approach with a GPU-parallel best-of-K sampling decoder, achieving sub-second inference times and matching state-of-the-art metaheuristics on operational costs.
- Demonstrates that generalist neural constructors fail on tight-fleet constraints, violating vehicle budgets in 50-100% of cases.
- Provides controlled analysis showing validation likelihood fails to track the true operational objective, highlighting the necessity of decode- and budget-matched evaluation.

## Limitations

Evaluated primarily on fleet-constrained vehicle routing under supervised construction settings.

## Archivist Review

No concepts or critical datasets met the strict reusability and novelty thresholds required for standalone vault entries.

## Links

- [Abstract](https://arxiv.org/abs/2612.20115)
- [PDF](https://arxiv.org/pdf/2612.20115)

