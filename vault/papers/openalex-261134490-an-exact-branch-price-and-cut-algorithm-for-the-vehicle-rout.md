---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "An Exact Branch-Price-and-Cut Algorithm for the Vehicle Routing Problem with Floating Targets"
description: "This paper presents an exact branch-price-and-cut algorithm for the Vehicle Routing Problem with Floating Targets (VRPFT), where targets can actively move toward vehicles at a bounded speed. The primary technical contribution is a novel dominance criterion for the pricing labeling algorithm based on closed-form lower and upper bounds of trajectory costs, which preserves optimality while outperforming prior exact dynamic programming. Additionally, a relaxed pruning criterion yields a faster heuristic that matches all certified optima on the benchmark instances."
resource: "https://arxiv.org/abs/2611.34490"
tags:
  - "vehicle-routing-problem"
  - "combinatorial-optimization"
  - "fleet-scheduling"
timestamp: "2026-12-03T04:32:16Z"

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
  []
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-03T04:32:16Z"
created_at: "2026-12-03T04:32:16Z"
---

# An Exact Branch-Price-and-Cut Algorithm for the Vehicle Routing Problem with Floating Targets

**Authors**: Michał Paradowski, Anoop Bhat, Zhongqiang Ren, Howie Choset
**Date**: 2026-11-25
**Paper ID**: [openalex:2611.34490](https://arxiv.org/abs/2611.34490)

## Summary

This paper presents an exact branch-price-and-cut algorithm for the Vehicle Routing Problem with Floating Targets (VRPFT), where targets can actively move toward vehicles at a bounded speed. The primary technical contribution is a novel dominance criterion for the pricing labeling algorithm based on closed-form lower and upper bounds of trajectory costs, which preserves optimality while outperforming prior exact dynamic programming. Additionally, a relaxed pruning criterion yields a faster heuristic that matches all certified optima on the benchmark instances.

## Key Contributions

- Proposed an exact branch-price-and-cut algorithm for the Vehicle Routing Problem with Floating Targets (VRPFT).
- Developed a novel dominance criterion for the pricing labeling algorithm utilizing closed-form bounds on trajectory costs.
- Demonstrated lower computation time compared to prior exact dynamic programming approaches on identical hardware.
- Introduced a relaxed aggressive pruning heuristic that matches every certified optimum on benchmark instances while running faster.

## Archivist Review

The paper introduces an exact branch-price-and-cut algorithm for a specific variant of the vehicle routing problem with moving targets. While solid operationally, the problem formulation and algorithms are specific to combinatorial optimization and routing rather than general machine learning methods or architectures suitable for a permanent ML knowledge vault.

### Rejected Candidates
- [concept] Vehicle Routing Problem with Floating Targets (`vehicle-routing-problem-with-floating-targets`) - low_impact: Domain-specific combinatorial optimization problem variant rather than a general machine learning method, architectural pattern, or recurring algorithmic technique.

## Links

- [Abstract](https://arxiv.org/abs/2611.34490)
- [PDF](https://arxiv.org/pdf/2611.34490)

