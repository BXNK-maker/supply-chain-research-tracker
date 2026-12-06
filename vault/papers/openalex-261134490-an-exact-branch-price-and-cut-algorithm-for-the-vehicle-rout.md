---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "An Exact Branch-Price-and-Cut Algorithm for the Vehicle Routing Problem with Floating Targets"
description: "This paper introduces an exact branch-price-and-cut algorithm for the Vehicle Routing Problem with Floating Targets (VRPFT), where targets can actively move toward vehicles at bounded speeds. The core methodological contribution is a novel dominance criterion for the pricing labeling algorithm based on closed-form lower and upper bounds on vehicle trajectory costs. The proposed exact algorithm outperforms prior exact dynamic programming methods, while a relaxed heuristic variant achieves faster computation times without sacrificing optimality on the evaluated benchmark."
resource: "https://arxiv.org/abs/2611.34490"
tags:
  - "vehicle-routing-problem"
  - "combinatorial-optimization"
timestamp: "2026-12-06T14:10:47Z"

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
    description: "A generalization of the capacitated vehicle routing problem where targets can actively move toward vehicles at bounded speeds to optimize meeting points in space-time."
datasets:
  []
open_questions:
  - name: "target-specific-dominance-tests-vrpft"
    description: "Future work involves refining the labeling algorithm's dominance test to evaluate each potential next target individually, allowing label extensions to be pruned even when the parent label itself is not dominated, and extending the framework to handle targets with time windows or release times."
skill: "GeneralMLSkill"
processed_at: "2026-12-06T14:10:47Z"
created_at: "2026-12-06T14:10:47Z"
---

# An Exact Branch-Price-and-Cut Algorithm for the Vehicle Routing Problem with Floating Targets

**Authors**: Michał Paradowski, Anoop Bhat, Zhongqiang Ren, Howie Choset
**Date**: 2026-11-25
**Paper ID**: [openalex:2611.34490](https://arxiv.org/abs/2611.34490)

## Summary

This paper introduces an exact branch-price-and-cut algorithm for the Vehicle Routing Problem with Floating Targets (VRPFT), where targets can actively move toward vehicles at bounded speeds. The core methodological contribution is a novel dominance criterion for the pricing labeling algorithm based on closed-form lower and upper bounds on vehicle trajectory costs. The proposed exact algorithm outperforms prior exact dynamic programming methods, while a relaxed heuristic variant achieves faster computation times without sacrificing optimality on the evaluated benchmark.

## Key Contributions

- Developed an exact branch-price-and-cut algorithm for the Vehicle Routing Problem with Floating Targets (VRPFT).
- Proposed a dominance criterion for the pricing labeling algorithm utilizing closed-form lower and upper bounds on vehicle trajectory costs.
- Demonstrated that the exact branch-price-and-cut algorithm outperforms prior exact dynamic programming approaches in computation time on identical hardware.
- Introduced a relaxed aggressive pruning heuristic that is faster than the exact algorithm while matching every certified optimum on the benchmark.

## Open Questions & Future Work

- [[target-specific-dominance-tests-vrpft]]

## Key Concepts

- [[vehicle-routing-problem-with-floating-targets]]: A generalization of the capacitated vehicle routing problem where targets can actively move toward vehicles at bounded speeds to optimize meeting points in space-time.

## Archivist Review

Approved the VRPFT concept and the target-specific dominance test open question as they represent novel problem formulations and technical bottlenecks in exact vehicle routing algorithms. Both fit well into the existing taxonomy and maintain the strict selectivity standards of the vault.

### Approved Concepts
- Vehicle Routing Problem with Floating Targets: Introduces a novel variant of the vehicle routing problem where targets can move towards vehicles at bounded speeds, requiring joint routing and space-time meeting point optimization.

### Approved Open Questions
- Target-Specific Dominance Tests VRPFT: Refining dominance criteria at the individual extension level and incorporating complex temporal constraints like time windows are critical for scaling exact algorithms to larger and more complex mobile routing instances.

## Links

- [Abstract](https://arxiv.org/abs/2611.34490)
- [PDF](https://arxiv.org/pdf/2611.34490)

