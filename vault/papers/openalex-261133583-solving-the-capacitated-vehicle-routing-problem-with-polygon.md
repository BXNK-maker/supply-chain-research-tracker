---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Solving the capacitated vehicle routing problem with polygonal neighborhoods using a metaheuristic enhanced with block coordinate descent"
description: "The authors study a capacitated vehicle routing problem where customers are represented by simple convex or non-convex polygonal neighborhoods rather than fixed points, requiring the joint optimization of customer visiting sequences and exact visit points. They propose a variable neighborhood search framework where the selection of visit points is efficiently solved by a block coordinate descent procedure. Extensive experiments demonstrate that the proposed approach matches CPLEX optimal solutions, matches or improves CPLEX best solutions, and outperforms standard CVRP-based upper bounds."
resource: "https://arxiv.org/abs/2611.33583"
tags:
  - "combinatorial-optimization"
  - "vehicle-routing-problem"
timestamp: "2026-11-30T16:30:46Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Ernesto G. Birgin"
  - literal: "Rogério S. Matos"
issued:
  date-parts:
    - [2026, 11, 25]

# Domain-specific custom fields
paper_id: "2611.33583"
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
processed_at: "2026-11-30T16:30:46Z"
created_at: "2026-11-30T16:30:46Z"
---

# Solving the capacitated vehicle routing problem with polygonal neighborhoods using a metaheuristic enhanced with block coordinate descent

**Authors**: Ernesto G. Birgin, Rogério S. Matos
**Date**: 2026-11-25
**Paper ID**: [openalex:2611.33583](https://arxiv.org/abs/2611.33583)

## Summary

The authors study a capacitated vehicle routing problem where customers are represented by simple convex or non-convex polygonal neighborhoods rather than fixed points, requiring the joint optimization of customer visiting sequences and exact visit points. They propose a variable neighborhood search framework where the selection of visit points is efficiently solved by a block coordinate descent procedure. Extensive experiments demonstrate that the proposed approach matches CPLEX optimal solutions, matches or improves CPLEX best solutions, and outperforms standard CVRP-based upper bounds.

## Key Contributions

- Proposes a general variable neighborhood search framework combined with block coordinate descent for solving the capacitated vehicle routing problem with polygonal neighborhoods.
- Develops a block coordinate descent procedure that computes high-quality visit points within simple convex or non-convex polygonal customer neighborhoods at low computational cost.
- Matches all optimal solutions found by CPLEX and matches or improves best solutions found by CPLEX on newly generated and adapted benchmark instances.
- Improves upon CVRP-based upper bounds for all instances adapted from the standard CVRP literature.

## Limitations

The method's performance depends on the time limits considered and the efficiency of the underlying block coordinate descent procedure within the search.

## Archivist Review

The proposed concept of block coordinate descent applied to routing neighborhoods is a paper-local application subcomponent rather than a broadly reusable core ML concept, and the open question regarding extensions and future variants is standard boilerplate future work. Both candidates were rejected to maintain strict vault quality standards.

### Rejected Candidates
- [concept] Block Coordinate Descent for CVRP with Neighborhoods (`block-coordinate-descent-cvrp-neighborhoods`) - subcomponent_of_broader_mechanism: Block coordinate descent itself is a standard optimization technique, and applying it as a subcomponent for vehicle routing with polygonal neighborhoods is too problem-local and specific to be a standalone vault concept.
- [open_question] Extensions of Routing with Neighborhoods (`routing-with-polygonal-neighborhoods-extensions`) - not_novel: Proposing extensions to time windows, heterogeneous fleets, and 3D spaces is standard boilerplate future work for vehicle routing papers.

## Links

- [Abstract](https://arxiv.org/abs/2611.33583)
- [PDF](https://arxiv.org/pdf/2611.33583)

