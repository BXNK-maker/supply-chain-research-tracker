---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "The Traveling Salesman Problem with non-convex polygonal neighborhoods: A hybrid Iterated Local Search--Block Coordinate Descent approach"
description: "The paper addresses the Traveling Salesman Problem with Neighborhoods (TSPN) in the Euclidean plane featuring arbitrary, non-convex polygonal neighborhoods. The authors propose a hybrid Iterated Local Search metaheuristic (ILS-BCD) that integrates a Block Coordinate Descent (BCD) method to efficiently solve the continuous subproblem of optimal visit points for fixed visiting sequences. Computational experiments demonstrate that BCD is orders of magnitude faster than commercial MIQCP solvers, enabling ILS-BCD to outperform or match best-known GTSP tours across 235 benchmark instances."
resource: "https://arxiv.org/abs/2611.33376"
tags:
  - "combinatorial-optimization"
  - "last-mile-delivery"
timestamp: "2026-12-05T13:57:37Z"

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
  - name: "multi-visit-point-bcd-subproblems"
    description: "Developing an efficient method to solve subproblems involving two or more consecutive visit points simultaneously without relying on costly discretization or brute-force search remains an open challenge."
  - name: "steiner-zones-polygonal-tspn"
    description: "Adapting Steiner-zone constructions from the close-enough TSP to polygonal neighborhoods—where intersecting neighborhoods are merged into discrete zones—requires resolving how to maintain a manageable zone count, evaluate variable-degree zones, and generate high-quality initial visit sequences efficiently."
skill: "GeneralMLSkill"
processed_at: "2026-12-05T13:57:37Z"
created_at: "2026-12-05T13:57:37Z"
---

# The Traveling Salesman Problem with non-convex polygonal neighborhoods: A hybrid Iterated Local Search--Block Coordinate Descent approach

**Authors**: Ernesto G. Birgin, Paula C. R. Ertel
**Date**: 2026-11-24
**Paper ID**: [openalex:2611.33376](https://arxiv.org/abs/2611.33376)

## Summary

The paper addresses the Traveling Salesman Problem with Neighborhoods (TSPN) in the Euclidean plane featuring arbitrary, non-convex polygonal neighborhoods. The authors propose a hybrid Iterated Local Search metaheuristic (ILS-BCD) that integrates a Block Coordinate Descent (BCD) method to efficiently solve the continuous subproblem of optimal visit points for fixed visiting sequences. Computational experiments demonstrate that BCD is orders of magnitude faster than commercial MIQCP solvers, enabling ILS-BCD to outperform or match best-known GTSP tours across 235 benchmark instances.

## Key Contributions

- Proposes a Block Coordinate Descent (BCD) method for the continuous subproblem of the TSPN with arbitrary, non-convex polygonal neighborhoods, solving fast one-dimensional geometric subproblems.
- BCD computes optimal visit points for a fixed visiting sequence more than six orders of magnitude faster than a commercial MIQCP solver.
- Develops a hybrid Iterated Local Search metaheuristic (ILS-BCD) combining BCD with combinatorial exploration for the Euclidean TSPN.
- ILS-BCD matches or improves upon all best-known GTSP tours across 235 benchmark instances with up to 100 neighborhoods, and attains proven optimal tour lengths within 0.001% relative difference on 80 optimal instances.

## Limitations

ILS-BCD remains competitive only up to about 220 neighborhoods on larger instances with as many as 6,325 neighborhoods.

## Open Questions & Future Work

- [[multi-visit-point-bcd-subproblems]]
- [[steiner-zones-polygonal-tspn]]

## Archivist Review

Approved two specific, substantive open questions regarding geometric combinatorial optimization subproblems (multi-visit-point BCD and Steiner-zone constructions). No standalone concepts met the threshold for vault entry because hybrid ILS-BCD metaheuristics and BCD for continuous subproblems are domain-specific algorithmic instantiations rather than broadly reusable architectural paradigms.

### Approved Open Questions
- Multi-visit-point BCD subproblems: Extending block coordinate descent to multi-visit-point blocks could improve solution quality for tightly overlapping polygonal neighborhoods, but currently lacks computationally efficient non-discretized solvers.
- Steiner-zone constructions for polygonal TSPN: Zone-based aggregation is critical for scaling TSPN algorithms to instances with thousands of neighborhoods, but extending Steiner zones from disks to complex polygons presents non-trivial combinatorial and geometric hurdles.

## Links

- [Abstract](https://arxiv.org/abs/2611.33376)
- [PDF](https://arxiv.org/pdf/2611.33376)

