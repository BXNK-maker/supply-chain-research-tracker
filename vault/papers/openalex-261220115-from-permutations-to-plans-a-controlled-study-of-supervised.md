---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "From Permutations to Plans: A Controlled Study of Supervised Construction for Fleet-Constrained Vehicle Routing"
description: "This paper investigates neural combinatorial optimization in the fleet-constrained capacitated vehicle routing problem, where a hard bound on the number of vehicles couples routing with customer assignment. The authors show that generalist neural constructors collapse on tight fleet constraints, whereas a specialized fleet-aware supervised construction method combined with a GPU-parallel best-of-K decoder achieves zero violations with sub-second inference. Furthermore, the approach matches state-of-the-art metaheuristics on operational cost under a matched compute budget, highlighting the constrained regime as a key value proposition for specialized neural solvers."
resource: "https://arxiv.org/abs/2612.20115"
tags:
  - "neural-routing-solver"
  - "routing-solver"
  - "vehicle-routing-problem"
  - "combinatorial-optimization"
  - "machine-learning"
timestamp: "2026-12-26T11:26:09Z"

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
  - name: "fleet-constrained-vehicle-routing"
    description: "A vehicle routing formulation incorporating a hard bound on the number of available vehicles as an operational constraint coupling routing with customer-to-vehicle assignment."
datasets:
  []
open_questions:
  - name: "fleet-constrained-nco-scaling-and-amortization-future-work"
    description: "Extend fleet-constrained neural routing models to natively handle large-scale industrial instances, joint decoding-representation learning, amortization across varying fleet sizes within a single model, and native heatmap encodings for capacity and vehicle constraints."
skill: "GeneralMLSkill"
processed_at: "2026-12-26T11:26:09Z"
created_at: "2026-12-26T11:26:09Z"
---

# From Permutations to Plans: A Controlled Study of Supervised Construction for Fleet-Constrained Vehicle Routing

**Authors**: Daniela Thyssens, Jonas K. Falkner, Tom Hanika, Lars Schmidt-Thieme
**Date**: 2026-12-12
**Paper ID**: [openalex:2612.20115](https://arxiv.org/abs/2612.20115)

## Summary

This paper investigates neural combinatorial optimization in the fleet-constrained capacitated vehicle routing problem, where a hard bound on the number of vehicles couples routing with customer assignment. The authors show that generalist neural constructors collapse on tight fleet constraints, whereas a specialized fleet-aware supervised construction method combined with a GPU-parallel best-of-K decoder achieves zero violations with sub-second inference. Furthermore, the approach matches state-of-the-art metaheuristics on operational cost under a matched compute budget, highlighting the constrained regime as a key value proposition for specialized neural solvers.

## Key Contributions

- Identifies that generalist neural combinatorial optimization constructors collapse on tight-fleet constraints, violating vehicle budgets on 50-100% of tight instances.
- Introduces fleet-aware supervised construction paired with a GPU-parallel best-of-K sampling decoder, achieving 0% fleet violation at sub-second inference.
- Demonstrates that at a matched per-instance budget, fleet-aware supervised construction matches state-of-the-art metaheuristics on operational cost while guaranteeing strict feasibility.
- Provides a controlled analysis showing that validation likelihood fails to track the true objective, establishing the necessity of decode- and budget-matched evaluation.

## Limitations

Relies on supervised construction and depends on the specific heatmap architecture and normalization choices evaluated in the controlled study.

## Open Questions & Future Work

- [[fleet-constrained-nco-scaling-and-amortization-future-work]]

## Key Concepts

- [[fleet-constrained-vehicle-routing]]: A vehicle routing formulation incorporating a hard bound on the number of available vehicles as an operational constraint coupling routing with customer-to-vehicle assignment.

## Archivist Review

Approved the core concept of fleet-constrained vehicle routing as it defines a distinct paradigm shift away from unconstrained CVRP evaluation in neural combinatorial optimization. Approved the open question regarding scaling and amortization for fleet-constrained NCO as it captures explicit limitations in industrial scalability and amortized fleet size modeling. No named datasets were present in the source material, so none were approved.

### Approved Concepts
- Fleet-Constrained Vehicle Routing: Shifts neural combinatorial optimization focus from unconstrained minimum-distance routing to operationally realistic fleet-constrained routing where generalist heuristics fail.

### Approved Open Questions
- Scaling and Amortization for Fleet-Constrained NCO: Transitioning from fixed-size, single-cell fleet models to general amortized models capable of handling arbitrary scales and capacities is critical for practical deployment in real-world logistics.

## Links

- [Abstract](https://arxiv.org/abs/2612.20115)
- [PDF](https://arxiv.org/pdf/2612.20115)

