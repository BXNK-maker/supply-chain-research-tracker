---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "From Permutations to Plans: A Controlled Study of Supervised Construction for Fleet-Constrained Vehicle Routing"
description: "This paper studies neural combinatorial optimization for the fleet-constrained capacitated vehicle routing problem (CVRP), where an explicit upper bound on the number of vehicles couples routing with customer-to-vehicle assignment. The authors perform a controlled evaluation showing that standard generalist neural constructors frequently violate tight fleet budgets, whereas a fleet-aware supervised construction method combined with a GPU-parallel best-of-K sampling decoder achieves zero violations at sub-second inference. Furthermore, at matched inference budgets, the proposed approach matches the performance of state-of-the-art metaheuristics while guaranteeing a known, bounded operational cost prior to deployment."
resource: "https://arxiv.org/abs/2612.20115"
tags:
  - "vehicle-routing-problem"
  - "combinatorial-optimization"
  - "machine-learning"
timestamp: "2026-12-25T11:57:02Z"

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
  - name: "scaling-and-amortizing-fleet-constrained-nco"
    description: "Scaling neural routing solvers to large industrial instances, jointly learning the decoder with the representation, amortizing over variable fleet sizes in a single unified model, and developing heatmap models that natively encode capacity and fleet constraints remain important directions for future research."
skill: "GeneralMLSkill"
processed_at: "2026-12-25T11:57:02Z"
created_at: "2026-12-25T11:57:02Z"
---

# From Permutations to Plans: A Controlled Study of Supervised Construction for Fleet-Constrained Vehicle Routing

**Authors**: Daniela Thyssens, Jonas K. Falkner, Tom Hanika, Lars Schmidt-Thieme
**Date**: 2026-12-12
**Paper ID**: [openalex:2612.20115](https://arxiv.org/abs/2612.20115)

## Summary

This paper studies neural combinatorial optimization for the fleet-constrained capacitated vehicle routing problem (CVRP), where an explicit upper bound on the number of vehicles couples routing with customer-to-vehicle assignment. The authors perform a controlled evaluation showing that standard generalist neural constructors frequently violate tight fleet budgets, whereas a fleet-aware supervised construction method combined with a GPU-parallel best-of-K sampling decoder achieves zero violations at sub-second inference. Furthermore, at matched inference budgets, the proposed approach matches the performance of state-of-the-art metaheuristics while guaranteeing a known, bounded operational cost prior to deployment.

## Key Contributions

- Demonstrated that standard generalist neural constructors collapse on fleet-constrained CVRP, violating vehicle budgets on 50-100% of tight-fleet instances
- Introduced a fleet-aware supervised construction method paired with a GPU-parallel best-of-K sampling decoder that achieves 0% fleet violation at sub-second inference
- Showed that at a matched per-instance budget, the proposed approach draws level with state-of-the-art metaheuristics on operational cost Cost_v
- Provided a controlled analysis proving that heatmap architecture variations minimally impact operational cost, whereas decode- and budget-matched evaluation is essential

## Open Questions & Future Work

- [[scaling-and-amortizing-fleet-constrained-nco]]

## Archivist Review

Applied strict scarcity and novelty standards. No new concepts met the high bar for standalone notes. The open question regarding scaling and amortizing fleet-constrained NCO was approved as it targets a distinct methodological gap not yet captured by existing routing questions in the vault.

### Approved Open Questions
- Scaling and Amortizing Fleet-Constrained NCO: Addressing these limitations is critical for transitioning neural routing methods from synthetic, fixed-fleet benchmarks to practical, real-world logistics applications where fleet sizes and problem scales frequently vary.

## Links

- [Abstract](https://arxiv.org/abs/2612.20115)
- [PDF](https://arxiv.org/pdf/2612.20115)

