---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Solving the capacitated vehicle routing problem with polygonal neighborhoods using a metaheuristic enhanced with block coordinate descent"
description: "This paper studies a capacitated vehicle routing problem where customers are defined as simple polygonal neighborhoods rather than fixed points, requiring the simultaneous optimization of route sequences and continuous visit locations. The authors propose a variable neighborhood search framework incorporating a block coordinate descent procedure to efficiently compute visit points. Extensive experiments on benchmark instances show that the proposed approach matches or improves upon CPLEX solutions and consistently improves standard CVRP upper bounds."
resource: "https://arxiv.org/abs/2611.33583"
tags:
  - "vehicle-routing-problem"
  - "combinatorial-optimization"
timestamp: "2026-12-06T14:11:43Z"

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
  - name: "block-coordinate-descent-cvrp-neighborhoods"
    description: "A block coordinate descent procedure embedded within a variable neighborhood search framework to efficiently compute visit points for vehicle routing problems with polygonal customer neighborhoods."
datasets:
  []
open_questions:
  - name: "exact-matheuristic-and-rich-variants-for-cvrpn"
    description: "Future work includes the development of exact and matheuristic approaches, exploring richer variants such as time windows, heterogeneous fleets, or multiple depots, and extending the framework to three-dimensional settings for aerial and robotic applications. Furthermore, designing specialized search neighborhood structures that jointly modify customer sequences and visit-point locations, as well as systematically investigating how neighborhood sizes affect problem difficulty, remains an open direction."
skill: "GeneralMLSkill"
processed_at: "2026-12-06T14:11:43Z"
created_at: "2026-12-06T14:11:43Z"
---

# Solving the capacitated vehicle routing problem with polygonal neighborhoods using a metaheuristic enhanced with block coordinate descent

**Authors**: Ernesto G. Birgin, Rogério S. Matos
**Date**: 2026-11-25
**Paper ID**: [openalex:2611.33583](https://arxiv.org/abs/2611.33583)

## Summary

This paper studies a capacitated vehicle routing problem where customers are defined as simple polygonal neighborhoods rather than fixed points, requiring the simultaneous optimization of route sequences and continuous visit locations. The authors propose a variable neighborhood search framework incorporating a block coordinate descent procedure to efficiently compute visit points. Extensive experiments on benchmark instances show that the proposed approach matches or improves upon CPLEX solutions and consistently improves standard CVRP upper bounds.

## Key Contributions

- Proposes a general variable neighborhood search framework for the capacitated vehicle routing problem with polygonal neighborhoods, supporting both convex and non-convex planar regions.
- Introduces a block coordinate descent (BCD) procedure to efficiently compute high-quality visit points within customer neighborhoods during route construction.
- Demonstrates through extensive experiments that the framework matches all CPLEX optimal solutions and matches or improves best CPLEX solutions on remaining instances while outperforming standard CVRP upper bounds.

## Limitations

Performance is evaluated within specific time limits on newly generated and adapted benchmark instances.

## Open Questions & Future Work

- [[exact-matheuristic-and-rich-variants-for-cvrpn]]

## Key Concepts

- [[block-coordinate-descent-cvrp-neighborhoods]]: A block coordinate descent procedure embedded within a variable neighborhood search framework to efficiently compute visit points for vehicle routing problems with polygonal customer neighborhoods.

## Archivist Review

Approved the block coordinate descent method for continuous visit points within polygonal neighborhoods as a reusable methodological pattern, and retained the open question on exact and rich variants. Rejected standard metaheuristic wrappers as non-novel.

### Approved Concepts
- Block Coordinate Descent for CVRP with Polygonal Neighborhoods: Provides an efficient continuous optimization mechanism embedded inside a combinatorial metaheuristic to resolve visit points within polygonal customer neighborhoods.

### Approved Open Questions
- Exact, Matheuristic, and Rich Variants: Identifying advanced exact methods, rich problem variants, and joint sequence-location neighborhood operators is essential for advancing geometric routing algorithms beyond planar routing assumptions.

### Rejected Candidates
- [concept] Variable Neighborhood Search Framework (`variable-neighborhood-search-framework`) - not_reusable: Standard metaheuristic framework widely covered in existing literature without novel structural reformulations.

## Links

- [Abstract](https://arxiv.org/abs/2611.33583)
- [PDF](https://arxiv.org/pdf/2611.33583)

