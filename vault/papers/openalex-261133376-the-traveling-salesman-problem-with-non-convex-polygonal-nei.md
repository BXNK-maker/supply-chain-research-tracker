---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "The Traveling Salesman Problem with non-convex polygonal neighborhoods: A hybrid Iterated Local Search--Block Coordinate Descent approach"
description: "This paper addresses the Traveling Salesman Problem with Neighborhoods (TSPN) featuring arbitrary, non-convex polygonal neighborhoods by combining a fast Block Coordinate Descent (BCD) method for continuous visit-point optimization with an Iterated Local Search (ILS) metaheuristic. The proposed BCD method solves fast one-dimensional geometric subproblems, outperforming commercial MIQCP solvers by over six orders of magnitude. Extensive experiments on hundreds of benchmark instances show that the resulting ILS-BCD hybrid matches or improves upon previous best-known tours across all tested instances and attains proven optima with high precision."
resource: "https://arxiv.org/abs/2611.33376"
tags:
  - "combinatorial-optimization"
  - "vehicle-routing-problem"
  - "approximation-algorithms"
timestamp: "2026-12-06T14:09:41Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Ernesto G. Birgin"
  - literal: "Paula C. R. Ertel"
issued:
  date-parts:
    - [2026, 11, 24]

# Domain-specific custom fields
paper_id: "2611.33376"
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
processed_at: "2026-12-06T14:09:41Z"
created_at: "2026-12-06T14:09:41Z"
---

# The Traveling Salesman Problem with non-convex polygonal neighborhoods: A hybrid Iterated Local Search--Block Coordinate Descent approach

**Authors**: Ernesto G. Birgin, Paula C. R. Ertel
**Date**: 2026-11-24
**Paper ID**: [openalex:2611.33376](https://arxiv.org/abs/2611.33376)

## Summary

This paper addresses the Traveling Salesman Problem with Neighborhoods (TSPN) featuring arbitrary, non-convex polygonal neighborhoods by combining a fast Block Coordinate Descent (BCD) method for continuous visit-point optimization with an Iterated Local Search (ILS) metaheuristic. The proposed BCD method solves fast one-dimensional geometric subproblems, outperforming commercial MIQCP solvers by over six orders of magnitude. Extensive experiments on hundreds of benchmark instances show that the resulting ILS-BCD hybrid matches or improves upon previous best-known tours across all tested instances and attains proven optima with high precision.

## Key Contributions

- Proposes a hybrid Iterated Local Search--Block Coordinate Descent (ILS-BCD) approach for the Traveling Salesman Problem with non-convex polygonal neighborhoods (TSPN).
- Develops a Block Coordinate Descent (BCD) method based on fast one-dimensional geometric subproblems that solves the continuous subproblem over six orders of magnitude faster than a commercial MIQCP solver.
- Demonstrates on 235 benchmark instances with up to 100 neighborhoods that ILS-BCD matches or improves upon best-known GTSP tours in all cases, obtaining strictly shorter tours in 234 instances.
- Proves that on 80 instances for which optimality is proven, ILS-BCD achieves optimal tour lengths with relative differences below 0.001%, and remains competitive on larger instances with up to 6,325 neighborhoods.

## Limitations

Computational scalability degrades on very large instances containing thousands of neighborhoods.

## Archivist Review

Applied strict scarcity and reusability standards. The proposed concept (ILS-BCD) and open question are highly specific to geometric routing and combinatorial optimization with neighborhood constraints rather than general ML methodology, so both were rejected.

### Rejected Candidates
- [concept] Iterated Local Search--Block Coordinate Descent (ILS-BCD) (`ils-bcd`) - low_impact: The ILS-BCD hybrid approach is too domain-specific to the Traveling Salesman Problem with Neighborhoods (TSPN) and represents a localized metaheuristic combination rather than a widely reusable architectural pattern across machine learning.
- [open_question] Multi-visit-point BCD Subproblems (`multi-visit-point-bcd-subproblems`) - low_impact: This open question focuses on a very specific sub-routine limitation within continuous geometric subproblems for TSPN, lacking broad generalizability across machine learning or general optimization research.

## Links

- [Abstract](https://arxiv.org/abs/2611.33376)
- [PDF](https://arxiv.org/pdf/2611.33376)

