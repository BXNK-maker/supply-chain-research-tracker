---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "An Exact Branch-Price-and-Cut Algorithm for the Vehicle Routing Problem with Floating Targets"
description: "The paper proposes an exact branch-price-and-cut algorithm for the Vehicle Routing Problem with Floating Targets (VRPFT), a generalization of the capacitated vehicle routing problem where targets can actively move toward vehicles at a bounded speed. The core methodology features a novel dominance criterion for the pricing labeling algorithm based on closed-form upper and lower bounds on trajectory costs. Experiments show that the exact algorithm improves computation time over prior dynamic programming approaches, while a relaxed heuristic version matches all certified benchmark optima more efficiently."
resource: "https://arxiv.org/abs/2611.34490"
tags:
  - "vehicle-routing-problem"
  - "combinatorial-optimization"
  - "robotics"
timestamp: "2026-12-05T13:58:39Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Michał Paradowski"
  - literal: "Anoop Bhat"
  - literal: "Zhongqiang Ren"
  - literal: "Howie Choset"
issued:
  date-parts:
    - [2026, 11, 25]

# Domain-specific custom fields
paper_id: "2611.34490"
paper_source: "openalex"
architectures:
  []
concepts:
  - name: "vehicle-routing-problem-with-floating-targets"
    description: "A variant of the vehicle routing problem where targets can move at a bounded speed to meet vehicles at space-time meeting points."
datasets:
  []
open_questions:
  - name: "target-specific-dominance-tests-vrpft"
    description: "Future work includes applying the dominance test separately to each possible next target so that individual extensions of a label can be pruned even when the label itself is not dominated, and extending the criterion to targets with time windows or release times."
skill: "GeneralMLSkill"
processed_at: "2026-12-05T13:58:39Z"
created_at: "2026-12-05T13:58:39Z"
---

# An Exact Branch-Price-and-Cut Algorithm for the Vehicle Routing Problem with Floating Targets

**Authors**: Michał Paradowski, Anoop Bhat, Zhongqiang Ren, Howie Choset
**Date**: 2026-11-25
**Paper ID**: [openalex:2611.34490](https://arxiv.org/abs/2611.34490)

## Summary

The paper proposes an exact branch-price-and-cut algorithm for the Vehicle Routing Problem with Floating Targets (VRPFT), a generalization of the capacitated vehicle routing problem where targets can actively move toward vehicles at a bounded speed. The core methodology features a novel dominance criterion for the pricing labeling algorithm based on closed-form upper and lower bounds on trajectory costs. Experiments show that the exact algorithm improves computation time over prior dynamic programming approaches, while a relaxed heuristic version matches all certified benchmark optima more efficiently.

## Key Contributions

- Developed an exact branch-price-and-cut algorithm to solve the Vehicle Routing Problem with Floating Targets (VRPFT).
- Introduced a dominance criterion for the pricing labeling algorithm using closed-form lower and upper bounds on vehicle trajectory costs.
- Demonstrated that the exact algorithm outperforms prior exact dynamic programming approaches in computation time on identical hardware.
- Provided a relaxed pruning criterion yielding a fast heuristic that matches all certified optima on the benchmark.

## Open Questions & Future Work

- [[target-specific-dominance-tests-vrpft]]

## Key Concepts

- [[vehicle-routing-problem-with-floating-targets]]: A variant of the vehicle routing problem where targets can move at a bounded speed to meet vehicles at space-time meeting points.

## Archivist Review

Approved the core problem formulation concept (Vehicle Routing Problem with Floating Targets) and its specific open research question regarding dominance test refinement for label extensions. No routine datasets or subcomponents were approved.

### Approved Concepts
- Vehicle Routing Problem with Floating Targets: Introduces a novel generalization of the capacitated vehicle routing problem where targets can actively move toward vehicles.

### Approved Open Questions
- Refining Dominance Tests for Floating Targets: Developing target-specific dominance tests and incorporating temporal constraints like time windows are crucial for scaling exact branch-price-and-cut algorithms to larger and more complex mobile-target routing instances.

## Links

- [Abstract](https://arxiv.org/abs/2611.34490)
- [PDF](https://arxiv.org/pdf/2611.34490)

