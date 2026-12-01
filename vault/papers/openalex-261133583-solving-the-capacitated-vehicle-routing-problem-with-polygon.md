---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Solving the capacitated vehicle routing problem with polygonal neighborhoods using a metaheuristic enhanced with block coordinate descent"
description: "This paper studies the capacitated vehicle routing problem with polygonal neighborhoods, where customers are represented by convex or non-convex planar regions rather than fixed points. The authors propose a variable neighborhood search framework combined with a novel block coordinate descent procedure to efficiently determine visit points along vehicle routes. Extensive experiments on newly generated and adapted benchmark instances demonstrate that the approach matches optimal CPLEX solutions and improves upon existing literature bounds."
resource: "https://arxiv.org/abs/2611.33583"
tags:
  - "vehicle-routing-problem"
  - "combinatorial-optimization"
  - "approximation-algorithms"
timestamp: "2026-12-01T23:24:51Z"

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
processed_at: "2026-12-01T23:24:51Z"
created_at: "2026-12-01T23:24:51Z"
---

# Solving the capacitated vehicle routing problem with polygonal neighborhoods using a metaheuristic enhanced with block coordinate descent

**Authors**: Ernesto G. Birgin, Rogério S. Matos
**Date**: 2026-11-25
**Paper ID**: [openalex:2611.33583](https://arxiv.org/abs/2611.33583)

## Summary

This paper studies the capacitated vehicle routing problem with polygonal neighborhoods, where customers are represented by convex or non-convex planar regions rather than fixed points. The authors propose a variable neighborhood search framework combined with a novel block coordinate descent procedure to efficiently determine visit points along vehicle routes. Extensive experiments on newly generated and adapted benchmark instances demonstrate that the approach matches optimal CPLEX solutions and improves upon existing literature bounds.

## Key Contributions

- Proposed a general variable neighborhood search framework for the capacitated vehicle routing problem with simple polygonal customer neighborhoods and Euclidean distances.
- Introduced a block coordinate descent procedure to efficiently compute high-quality visit points within polygonal neighborhoods during route construction.
- Matched all solutions proven optimal by CPLEX and matched or improved best solutions found by CPLEX on newly generated and adapted benchmark instances.
- Improved upon all CVRP-based upper bounds derived from the traditional CVRP literature across all adapted test instances.

## Archivist Review

Applied strict selectivity against paper-local algorithmic adaptations and routine empirical future work directions. Block coordinate descent for CVRP neighborhoods is an application-specific metaheuristic component rather than a reusable core ML concept, and the proposed open questions represent narrow extensions rather than major foundational bottlenecks.

### Rejected Candidates
- [concept] Block Coordinate Descent for CVRP with Polygonal Neighborhoods (`block-coordinate-descent-cvrp-neighborhoods`) - paper_local: Block coordinate descent is a standard optimization technique; applying it inside a specific vehicle routing metaheuristic is too paper-local and narrow for a permanent standalone vault note.
- [open_question] Neighborhood Size Routing Difficulty Analysis (`neighborhood-size-routing-difficulty-analysis`) - low_impact: A routine empirical investigation into how parameter scales affect instance difficulty rather than a foundational theoretical bottleneck.
- [open_question] Joint Sequence and Visit-Point Neighborhoods (`joint-sequence-visit-point-neighborhoods`) - low_impact: A standard incremental algorithmic extension (combining sequence and point optimization in search neighborhoods) rather than a deep unresolved scientific bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2611.33583)
- [PDF](https://arxiv.org/pdf/2611.33583)

