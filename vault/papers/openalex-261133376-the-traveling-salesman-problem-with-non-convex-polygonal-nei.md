---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "The Traveling Salesman Problem with non-convex polygonal neighborhoods: A hybrid Iterated Local Search--Block Coordinate Descent approach"
description: "This paper investigates the Traveling Salesman Problem with Neighborhoods (TSPN) in the Euclidean plane where regions are arbitrary, non-convex polygons. The authors propose a Block Coordinate Descent (BCD) method to efficiently solve the continuous subproblem of determining visit points for a fixed sequence, outperforming commercial MIQCP solvers by orders of magnitude. Integrating BCD into an Iterated Local Search metaheuristic (ILS-BCD) yields a powerful hybrid solver that matches or improves upon previous best-known tours on hundreds of benchmark instances."
resource: "https://arxiv.org/abs/2611.33376"
tags:
  - "combinatorial-optimization"
  - "vehicle-routing-problem"
timestamp: "2026-12-08T16:14:57Z"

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
processed_at: "2026-12-08T16:14:57Z"
created_at: "2026-12-08T16:14:57Z"
---

# The Traveling Salesman Problem with non-convex polygonal neighborhoods: A hybrid Iterated Local Search--Block Coordinate Descent approach

**Authors**: Ernesto G. Birgin, Paula C. R. Ertel
**Date**: 2026-11-24
**Paper ID**: [openalex:2611.33376](https://arxiv.org/abs/2611.33376)

## Summary

This paper investigates the Traveling Salesman Problem with Neighborhoods (TSPN) in the Euclidean plane where regions are arbitrary, non-convex polygons. The authors propose a Block Coordinate Descent (BCD) method to efficiently solve the continuous subproblem of determining visit points for a fixed sequence, outperforming commercial MIQCP solvers by orders of magnitude. Integrating BCD into an Iterated Local Search metaheuristic (ILS-BCD) yields a powerful hybrid solver that matches or improves upon previous best-known tours on hundreds of benchmark instances.

## Key Contributions

- Proposed a Block Coordinate Descent (BCD) method for the continuous subproblem of the Euclidean TSPN with non-convex polygonal neighborhoods, solving instances over six orders of magnitude faster than commercial MIQCP solvers.
- Developed a hybrid Iterated Local Search and Block Coordinate Descent (ILS-BCD) metaheuristic combining continuous optimization of visit points with combinatorial tour exploration.
- Demonstrated that ILS-BCD matches or improves upon best-known GTSP tours across 235 benchmark instances with up to 100 neighborhoods, and achieves optimal tour lengths on all 80 instances where optimality is proven.

## Limitations

Scalability of ILS-BCD decreases for instances exceeding approximately 220 neighborhoods on larger test sets.

## Links

- [Abstract](https://arxiv.org/abs/2611.33376)
- [PDF](https://arxiv.org/pdf/2611.33376)

