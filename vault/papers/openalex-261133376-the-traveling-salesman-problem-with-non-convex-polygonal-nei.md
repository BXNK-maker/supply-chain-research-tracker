---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "The Traveling Salesman Problem with non-convex polygonal neighborhoods: A hybrid Iterated Local Search--Block Coordinate Descent approach"
description: "This paper addresses the Euclidean Traveling Salesman Problem with Neighborhoods (TSPN) featuring arbitrary, non-convex polygonal neighborhoods. The authors introduce a Block Coordinate Descent (BCD) method for the continuous subproblem that solves fast one-dimensional geometric subproblems, outperforming commercial MIQCP solvers by over six orders of magnitude. Leveraging this efficiency, they propose a hybrid Iterated Local Search--Block Coordinate Descent (ILS-BCD) metaheuristic that matches or improves upon best-known GTSP benchmark solutions across 235 instances."
resource: "https://arxiv.org/abs/2611.33376"
tags:
  - "combinatorial-optimization"
  - "vehicle-routing-problem"
  - "approximation-algorithms"
timestamp: "2026-12-01T23:22:59Z"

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
processed_at: "2026-12-01T23:22:59Z"
created_at: "2026-12-01T23:22:59Z"
---

# The Traveling Salesman Problem with non-convex polygonal neighborhoods: A hybrid Iterated Local Search--Block Coordinate Descent approach

**Authors**: Ernesto G. Birgin, Paula C. R. Ertel
**Date**: 2026-11-24
**Paper ID**: [openalex:2611.33376](https://arxiv.org/abs/2611.33376)

## Summary

This paper addresses the Euclidean Traveling Salesman Problem with Neighborhoods (TSPN) featuring arbitrary, non-convex polygonal neighborhoods. The authors introduce a Block Coordinate Descent (BCD) method for the continuous subproblem that solves fast one-dimensional geometric subproblems, outperforming commercial MIQCP solvers by over six orders of magnitude. Leveraging this efficiency, they propose a hybrid Iterated Local Search--Block Coordinate Descent (ILS-BCD) metaheuristic that matches or improves upon best-known GTSP benchmark solutions across 235 instances.

## Key Contributions

- Proposes a Block Coordinate Descent (BCD) method to solve the continuous subproblem of determining optimal visit points within arbitrary, non-convex polygonal neighborhoods.
- BCD computes optimal visit points over six orders of magnitude faster than a commercial MIQCP solver on certified instances.
- Develops an Iterated Local Search--Block Coordinate Descent (ILS-BCD) hybrid metaheuristic that matches or improves upon best-known GTSP tours across 235 benchmark instances with up to 100 neighborhoods.
- Demonstrates scalability on 60 larger instances with up to 6,325 neighborhoods.

## Archivist Review

Applied strict vault curation standards: rejected the proposed Block Coordinate Descent concept as a domain-specific application of a standard optimization method, and rejected both open questions as too narrow and implementation-focused. No items met the high threshold for permanent vault storage.

### Rejected Candidates
- [concept] Block Coordinate Descent for TSPN (`block-coordinate-descent-tspn`) - not_reusable: Block coordinate descent is a standard optimization technique applied here to a specific problem variant (TSPN), making it too domain-specific and narrow for a standalone vault note.
- [open_question] Two-Visit-Point BCD Subproblem Optimization (`two-visit-point-bcd-subproblem`) - low_impact: This is a highly narrow algorithmic detail specific to the internal mechanics of a particular solver subproblem rather than a broad, reusable research bottleneck.
- [open_question] Steiner-Zone Constructions for Polygonal TSPN (`steiner-zones-polygonal-tspn`) - low_impact: This is an incremental application-specific extension rather than a fundamental open question in machine learning or optimization.

## Links

- [Abstract](https://arxiv.org/abs/2611.33376)
- [PDF](https://arxiv.org/pdf/2611.33376)

