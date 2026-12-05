---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Solving the capacitated vehicle routing problem with polygonal neighborhoods using a metaheuristic enhanced with block coordinate descent"
description: "This paper studies the capacitated vehicle routing problem with polygonal neighborhoods, where customers are planar regions instead of fixed points, requiring the simultaneous determination of route sequences and exact visit points. The authors propose a variable neighborhood search framework powered by a block coordinate descent (BCD) procedure to efficiently compute visit points. Extensive experiments on newly generated and adapted benchmarks show that the proposed metaheuristic matches or improves upon CPLEX solutions."
resource: "https://arxiv.org/abs/2611.33583"
tags:
  - "vehicle-routing-problem"
  - "combinatorial-optimization"
  - "approximation-algorithms"
timestamp: "2026-12-05T13:59:24Z"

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
processed_at: "2026-12-05T13:59:24Z"
created_at: "2026-12-05T13:59:24Z"
---

# Solving the capacitated vehicle routing problem with polygonal neighborhoods using a metaheuristic enhanced with block coordinate descent

**Authors**: Ernesto G. Birgin, Rogério S. Matos
**Date**: 2026-11-25
**Paper ID**: [openalex:2611.33583](https://arxiv.org/abs/2611.33583)

## Summary

This paper studies the capacitated vehicle routing problem with polygonal neighborhoods, where customers are planar regions instead of fixed points, requiring the simultaneous determination of route sequences and exact visit points. The authors propose a variable neighborhood search framework powered by a block coordinate descent (BCD) procedure to efficiently compute visit points. Extensive experiments on newly generated and adapted benchmarks show that the proposed metaheuristic matches or improves upon CPLEX solutions.

## Key Contributions

- Proposes a general variable neighborhood search framework for the capacitated vehicle routing problem with polygonal neighborhoods where customers are planar regions.
- Introduces a block coordinate descent (BCD) procedure to compute high-quality visit points within simple convex or non-convex polygonal neighborhoods at a low computational cost.
- Demonstrates matching of all solutions proven optimal by CPLEX and matching or improving CPLEX best solutions on newly generated and adapted benchmark instances.

## Archivist Review

Applied strict scarcity and novelty standards. The proposed concept of block coordinate descent applied to polygonal neighborhoods is an application-specific combination of standard optimization methods rather than a broadly reusable architectural contribution. Similarly, the open question regarding instance difficulty scaling is too narrow for permanent vault storage.

### Rejected Candidates
- [concept] Block Coordinate Descent for CVRP with Polygonal Neighborhoods (`block-coordinate-descent-cvrp-polygonal-neighborhoods`) - paper_local: Block coordinate descent is a standard optimization technique; applying it within a specific routing metaheuristic is too paper-local and narrow for a standalone vault note.
- [open_question] Neighborhood Size and Instance Difficulty (`neighborhood-size-instance-difficulty`) - low_impact: The question of how neighborhood size affects problem difficulty is a specific empirical observation for this variant rather than a foundational theoretical bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2611.33583)
- [PDF](https://arxiv.org/pdf/2611.33583)

