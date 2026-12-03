---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Solving the capacitated vehicle routing problem with polygonal neighborhoods using a metaheuristic enhanced with block coordinate descent"
description: "This paper studies the capacitated vehicle routing problem where customers are represented as simple polygonal neighborhoods rather than fixed points, requiring the simultaneous determination of vehicle routes and specific visit points. The authors propose a variable neighborhood search framework enhanced by a block coordinate descent procedure that efficiently optimizes visit points within convex and non-convex polygons. Extensive experiments demonstrate that the approach matches or outperforms CPLEX on benchmark instances and consistently improves upon classical CVRP-based upper bounds."
resource: "https://arxiv.org/abs/2611.33583"
tags:
  - "vehicle-routing-problem"
  - "combinatorial-optimization"
timestamp: "2026-12-03T04:34:39Z"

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
processed_at: "2026-12-03T04:34:39Z"
created_at: "2026-12-03T04:34:39Z"
---

# Solving the capacitated vehicle routing problem with polygonal neighborhoods using a metaheuristic enhanced with block coordinate descent

**Authors**: Ernesto G. Birgin, Rogério S. Matos
**Date**: 2026-11-25
**Paper ID**: [openalex:2611.33583](https://arxiv.org/abs/2611.33583)

## Summary

This paper studies the capacitated vehicle routing problem where customers are represented as simple polygonal neighborhoods rather than fixed points, requiring the simultaneous determination of vehicle routes and specific visit points. The authors propose a variable neighborhood search framework enhanced by a block coordinate descent procedure that efficiently optimizes visit points within convex and non-convex polygons. Extensive experiments demonstrate that the approach matches or outperforms CPLEX on benchmark instances and consistently improves upon classical CVRP-based upper bounds.

## Key Contributions

- Proposed a general variable neighborhood search framework combined with block coordinate descent for the capacitated vehicle routing problem with polygonal neighborhoods.
- Designed a block coordinate descent procedure to efficiently compute high-quality visit points within simple convex or non-convex polygonal neighborhoods at a low computational cost.
- Demonstrated through extensive experiments that the framework matches all solutions proven optimal by CPLEX and matches or improves best solutions found by CPLEX on benchmark instances.
- Improved upon existing CVRP-based upper bounds for all instances adapted from the standard CVRP literature.

## Archivist Review

Applied strict scarcity and reusability standards. The proposed concept is a domain-specific application of block coordinate descent rather than a foundational ML/optimization concept, and the open questions are routine application extensions and parameter studies rather than major conceptual bottlenecks.

### Rejected Candidates
- [concept] Block Coordinate Descent for CVRP with Polygonal Neighborhoods (`block-coordinate-descent-cvrp-neighborhoods`) - paper_local: Block coordinate descent is a standard optimization technique applied here to a specific routing subproblem, making it too specialized and domain-local for a permanent standalone vault note.
- [open_question] Neighborhood Scale Impact on Hardness (`neighborhood-scale-impact-on-hardness`) - low_impact: This is a minor empirical curiosity regarding instance difficulty parameters rather than a major foundational open bottleneck in machine learning or optimization.
- [open_question] 3D Extension and Rich Routing Variants (`3d-extension-and-rich-routing-variants`) - not_reusable: This is standard routine future work proposing to add more features (3D, time windows, heterogeneous fleets, multiple depots) to an application variant.

## Links

- [Abstract](https://arxiv.org/abs/2611.33583)
- [PDF](https://arxiv.org/pdf/2611.33583)

