---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "An Exact Branch-Price-and-Cut Algorithm for the Vehicle Routing Problem with Floating Targets"
description: "This paper proposes an exact branch-price-and-cut algorithm to solve the Vehicle Routing Problem with Floating Targets (VRPFT), where delivery targets can actively move toward vehicles at a bounded speed. The key algorithmic contribution is a novel dominance criterion for the pricing labeling algorithm, leveraging closed-form lower and upper bounds on vehicle trajectory costs. Additionally, a relaxed pruning criterion yields a fast heuristic that matches all certified optima on the benchmark while improving computation time over prior dynamic programming approaches."
resource: "https://arxiv.org/abs/2611.34490"
tags:
  - "vehicle-routing-problem"
  - "combinatorial-optimization"
timestamp: "2026-12-01T23:23:53Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Michał Paradowski"
  - literal: "Anoop Bhat"
  - literal: "Zhongqiang Ren"
  - literal: "Howie Choset"
  - literal: ""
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
processed_at: "2026-12-01T23:23:53Z"
created_at: "2026-12-01T23:23:53Z"
---

# An Exact Branch-Price-and-Cut Algorithm for the Vehicle Routing Problem with Floating Targets

**Authors**: Michał Paradowski, Anoop Bhat, Zhongqiang Ren, Howie Choset, 
**Date**: 2026-11-25
**Paper ID**: [openalex:2611.34490](https://arxiv.org/abs/2611.34490)

## Summary

This paper proposes an exact branch-price-and-cut algorithm to solve the Vehicle Routing Problem with Floating Targets (VRPFT), where delivery targets can actively move toward vehicles at a bounded speed. The key algorithmic contribution is a novel dominance criterion for the pricing labeling algorithm, leveraging closed-form lower and upper bounds on vehicle trajectory costs. Additionally, a relaxed pruning criterion yields a fast heuristic that matches all certified optima on the benchmark while improving computation time over prior dynamic programming approaches.

## Key Contributions

- Proposed an exact branch-price-and-cut algorithm to solve the Vehicle Routing Problem with Floating Targets (VRPFT) exactly.
- Developed a novel dominance criterion for the pricing labeling algorithm using closed-form lower and upper bounds on vehicle trajectory costs.
- Introduced a relaxed pruning criterion that yields a faster heuristic matching every certified optimum on the benchmark.

## Limitations

Limitations are not explicitly detailed in the abstract, but focus on exact and heuristic solution times for floating target routing.

## Archivist Review

The proposed concept and open question are highly specific to operations research and vehicle routing problems with floating targets rather than broad machine learning methodology. Therefore, both candidates are rejected to maintain vault focus on general machine learning techniques and core algorithmic paradigms.

### Rejected Candidates
- [concept] Vehicle Routing Problem with Floating Targets (`vehicle-routing-problem-with-floating-targets`) - not_reusable: This is a domain-specific combinatorial optimization problem variant rather than a general machine learning mechanism or reusable architectural pattern.
- [open_question] Target-Specific Dominance and Time Windows (`dominance-test-and-time-windows-vrpft`) - low_impact: This open question is extremely narrow and specific to branch-price-and-cut algorithms for the vehicle routing problem with floating targets.

## Links

- [Abstract](https://arxiv.org/abs/2611.34490)
- [PDF](https://arxiv.org/pdf/2611.34490)

