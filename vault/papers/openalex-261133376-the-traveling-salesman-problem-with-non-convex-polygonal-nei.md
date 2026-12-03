---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "The Traveling Salesman Problem with non-convex polygonal neighborhoods: A hybrid Iterated Local Search--Block Coordinate Descent approach"
description: "The paper addresses the Traveling Salesman Problem with Neighborhoods (TSPN) in the Euclidean plane where regions are non-convex polygons, combining continuous optimization of visit points and combinatorial tour sequencing. The authors introduce a Block Coordinate Descent (BCD) method that solves fast one-dimensional geometric subproblems, achieving orders of magnitude speedups over commercial MIQCP solvers. This efficiency drives an Iterated Local Search metaheuristic (ILS-BCD) that matches or improves upon previous best tours across extensive benchmark suites with up to hundreds or thousands of neighborhoods."
resource: "https://arxiv.org/abs/2611.33376"
tags:
  - "combinatorial-optimization"
  - "vehicle-routing-problem"
timestamp: "2026-12-03T04:31:52Z"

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
  - name: "multi-visit-point-block-coordinate-descent"
    description: "Developing efficient methods for multi-visit-point block coordinate descent subproblems, such as updating two consecutive visit points simultaneously without relying on costly discretization, remains an open research direction."
skill: "GeneralMLSkill"
processed_at: "2026-12-03T04:31:52Z"
created_at: "2026-12-03T04:31:52Z"
---

# The Traveling Salesman Problem with non-convex polygonal neighborhoods: A hybrid Iterated Local Search--Block Coordinate Descent approach

**Authors**: Ernesto G. Birgin, Paula C. R. Ertel
**Date**: 2026-11-24
**Paper ID**: [openalex:2611.33376](https://arxiv.org/abs/2611.33376)

## Summary

The paper addresses the Traveling Salesman Problem with Neighborhoods (TSPN) in the Euclidean plane where regions are non-convex polygons, combining continuous optimization of visit points and combinatorial tour sequencing. The authors introduce a Block Coordinate Descent (BCD) method that solves fast one-dimensional geometric subproblems, achieving orders of magnitude speedups over commercial MIQCP solvers. This efficiency drives an Iterated Local Search metaheuristic (ILS-BCD) that matches or improves upon previous best tours across extensive benchmark suites with up to hundreds or thousands of neighborhoods.

## Key Contributions

- Proposed a Block Coordinate Descent (BCD) method to solve the continuous subproblem of determining optimal visit points for arbitrary non-convex polygonal neighborhoods, outperforming commercial MIQCP solvers by over six orders of magnitude.
- Developed a hybrid Iterated Local Search metaheuristic (ILS-BCD) integrating BCD to explore the combinatorial search space of the TSPN efficiently.
- Demonstrated on 235 benchmark instances with up to 100 neighborhoods that ILS-BCD matches or improves upon best-known GTSP tours in all cases, achieving strictly shorter tours in 234 instances and matching known optimal lengths within 0.001% on certified instances.
- Showed that ILS-BCD remains competitive on larger instances with up to 6,325 neighborhoods.

## Limitations

Performance degrades on extremely large instances with thousands of neighborhoods (beyond ~220 neighborhoods for large-scale instances).

## Open Questions & Future Work

- [[multi-visit-point-block-coordinate-descent]]

## Archivist Review

Approved the multi-visit-point block coordinate descent open question as it highlights a specific optimization bottleneck in continuous-combinatorial routing. Rejected the other open question as lower impact. No concepts were proposed or approved since the paper focuses on specific algorithmic implementations (ILS-BCD) rather than universally reusable standalone machine learning paradigms.

### Approved Open Questions
- Multi-visit-point block coordinate descent: Crucial for overcoming local minima trapping in continuous-combinatorial routing problems involving polygonal neighborhoods.

### Rejected Candidates
- [open_question] Steiner zones for polygonal neighborhoods (`steiner-zones-for-polygonal-neighborhoods`) - low_impact: This is a relatively standard routing/approximation extension question regarding neighborhood merging rather than an urgent architectural bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2611.33376)
- [PDF](https://arxiv.org/pdf/2611.33376)

