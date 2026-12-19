---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "From Permutations to Plans: A Controlled Study of Supervised Construction for Fleet-Constrained Vehicle Routing"
description: "This paper investigates neural combinatorial optimization (NCO) on the fleet-constrained capacitated vehicle routing problem (CVRP), where an explicit upper bound on the number of vehicles is required. The authors conduct a controlled evaluation showing that standard generalist neural constructors frequently violate tight vehicle budgets, whereas a fleet-aware supervised construction method combined with a GPU-parallel best-of-K decoder achieves zero violations while matching state-of-the-art metaheuristic costs at sub-second inference. Furthermore, the analysis reveals that validation likelihood fails to track the operational cost objective, underscoring the necessity of decode- and budget-matched evaluations in constrained NCO settings."
resource: "https://arxiv.org/abs/2612.20115"
tags:
  - "neural-routing-solver"
  - "combinatorial-optimization"
  - "fleet-scheduling"
  - "vehicle-routing-problem"
  - "machine-learning"
timestamp: "2026-12-19T10:35:03Z"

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
  - name: "amortized-fleet-size-generalization"
    description: "Future work needs to develop models capable of amortizing over varying fleet sizes ($M$) within a single model architecture, rather than training separate models for each individual $(N, M)$ cell."
skill: "GeneralMLSkill"
processed_at: "2026-12-19T10:35:03Z"
created_at: "2026-12-19T10:35:03Z"
---

# From Permutations to Plans: A Controlled Study of Supervised Construction for Fleet-Constrained Vehicle Routing

**Authors**: Daniela Thyssens, Jonas K. Falkner, Tom Hanika, Lars Schmidt-Thieme
**Date**: 2026-12-12
**Paper ID**: [openalex:2612.20115](https://arxiv.org/abs/2612.20115)

## Summary

This paper investigates neural combinatorial optimization (NCO) on the fleet-constrained capacitated vehicle routing problem (CVRP), where an explicit upper bound on the number of vehicles is required. The authors conduct a controlled evaluation showing that standard generalist neural constructors frequently violate tight vehicle budgets, whereas a fleet-aware supervised construction method combined with a GPU-parallel best-of-K decoder achieves zero violations while matching state-of-the-art metaheuristic costs at sub-second inference. Furthermore, the analysis reveals that validation likelihood fails to track the operational cost objective, underscoring the necessity of decode- and budget-matched evaluations in constrained NCO settings.

## Key Contributions

- Demonstrates that generalist neural combinatorial optimization constructors collapse on fleet-constrained CVRP, violating vehicle budgets on 50-100percent of tight-fleet instances.
- Introduces a fleet-aware supervised construction method paired with a GPU-parallel best-of-K sampling decoder that achieves 0percent fleet violation at sub-second inference.
- Shows that at a matched per-instance budget, the proposed approach draws level with state-of-the-art metaheuristics on operational cost.
- Provides a controlled analysis showing that validation likelihood fails to track the true objective and that decode- and budget-matched evaluation is essential.

## Open Questions & Future Work

- [[amortized-fleet-size-generalization]]

## Archivist Review

Approved one high-impact open question regarding amortization across fleet sizes in neural combinatorial optimization, which targets a distinct operational constraint missing from the vault. Joint representation decoder learning was rejected as a lower-impact open question. No standalone concepts or datasets met the strict reusability criteria.

### Approved Open Questions
- Amortization Across Fleet Sizes: Enabling single models to handle arbitrary fleet bounds is crucial for practical deployment in dynamic logistics environments where vehicle availability fluctuates.

### Rejected Candidates
- [open_question] Joint Representation and Decoder Learning (`joint-representation-decoder-learning`) - low_impact: Too broad and incremental as an open question compared to existing vault entries on decoding and representation learning.

## Links

- [Abstract](https://arxiv.org/abs/2612.20115)
- [PDF](https://arxiv.org/pdf/2612.20115)

