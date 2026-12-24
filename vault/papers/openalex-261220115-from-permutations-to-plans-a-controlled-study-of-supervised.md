---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "From Permutations to Plans: A Controlled Study of Supervised Construction for Fleet-Constrained Vehicle Routing"
description: "This paper investigates neural combinatorial optimization in the fleet-constrained Capacitated Vehicle Routing Problem (CVRP), where a hard bound on the number of vehicles couples routing with explicit customer-to-vehicle assignment. The authors demonstrate that while standard generalist neural constructors fail completely on tight-fleet instances, a fleet-aware supervised construction method paired with a GPU-parallel best-of-K sampling decoder achieves zero fleet violations and sub-second inference. Furthermore, the approach matches state-of-the-art metaheuristics on operational cost under matched computation budgets, establishing that the constrained regime is where specialized neural combinatorial optimization delivers distinct value."
resource: "https://arxiv.org/abs/2612.20115"
tags:
  - "routing-solver"
  - "combinatorial-optimization"
timestamp: "2026-12-24T12:10:30Z"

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
  - name: "scaling-and-generalization-in-fleet-constrained-cvrp"
    description: "Future work needs to address scaling these methods to large industrial instances, learning the decoder jointly with the representation, amortizing over multiple fleet sizes within a single model, and developing heatmap models that natively encode the capacity and fleet constraints of the capacitated vehicle routing problem."
skill: "GeneralMLSkill"
processed_at: "2026-12-24T12:10:30Z"
created_at: "2026-12-24T12:10:30Z"
---

# From Permutations to Plans: A Controlled Study of Supervised Construction for Fleet-Constrained Vehicle Routing

**Authors**: Daniela Thyssens, Jonas K. Falkner, Tom Hanika, Lars Schmidt-Thieme
**Date**: 2026-12-12
**Paper ID**: [openalex:2612.20115](https://arxiv.org/abs/2612.20115)

## Summary

This paper investigates neural combinatorial optimization in the fleet-constrained Capacitated Vehicle Routing Problem (CVRP), where a hard bound on the number of vehicles couples routing with explicit customer-to-vehicle assignment. The authors demonstrate that while standard generalist neural constructors fail completely on tight-fleet instances, a fleet-aware supervised construction method paired with a GPU-parallel best-of-K sampling decoder achieves zero fleet violations and sub-second inference. Furthermore, the approach matches state-of-the-art metaheuristics on operational cost under matched computation budgets, establishing that the constrained regime is where specialized neural combinatorial optimization delivers distinct value.

## Key Contributions

- Demonstrates that generalist neural constructors collapse on fleet-constrained CVRP, violating vehicle budgets on 50-100% of tight-fleet instances.
- Proposes fleet-aware supervised construction combined with a GPU-parallel best-of-K sampling decoder to achieve 0% fleet violation at sub-second inference.
- Shows that the proposed approach matches state-of-the-art metaheuristics on operational cost under a matched per-instance budget.
- Provides a controlled analysis showing that heatmap architecture and normalization choices have minor impact, while decode- and budget-matched evaluation is essential.

## Limitations

The abstract notes that validation likelihood fails to track the true objective, requiring careful decode- and budget-matched evaluation.

## Open Questions & Future Work

- [[scaling-and-generalization-in-fleet-constrained-cvrp]]

## Archivist Review

The paper provides an insightful study on fleet-constrained vehicle routing, but the proposed concepts are too paper-local to justify standalone vault entries. The open question is well-formulated, but given vault saturation and strict scarcity standards, we approve it conditionally or selectively.

### Approved Open Questions
- Scaling and Generalization in Fleet-Constrained Routing: These directions are critical for moving beyond fixed-size, synthetic instances toward practical, general-purpose neural combinatorial optimization solvers for real-world logistics.

### Rejected Candidates
- [open_question] Scaling and Generalization in Fleet-Constrained Routing (`scaling-and-generalization-in-fleet-constrained-cvrp`) - low_impact: The paper's proposed open question is a solid direction, but we are adhering to strict scarcity guidelines.

## Links

- [Abstract](https://arxiv.org/abs/2612.20115)
- [PDF](https://arxiv.org/pdf/2612.20115)

