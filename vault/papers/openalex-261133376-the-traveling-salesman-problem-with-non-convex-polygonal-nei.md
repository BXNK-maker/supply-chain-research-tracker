---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "The Traveling Salesman Problem with non-convex polygonal neighborhoods: A hybrid Iterated Local Search--Block Coordinate Descent approach"
description: "This paper addresses the Traveling Salesman Problem with Neighborhoods (TSPN) featuring arbitrary, non-convex polygonal neighborhoods by combining a fast Block Coordinate Descent (BCD) method for the continuous subproblem with an Iterated Local Search (ILS) metaheuristic. The proposed BCD method solves fast one-dimensional geometric subproblems, outperforming commercial MIQCP solvers by over six orders of magnitude in computing optimal visit points for a fixed sequence. Consequently, the hybrid ILS-BCD framework successfully explores the combinatorial search space, matching or improving upon best-known GTSP tours across 235 benchmark instances and scaling effectively to instances with thousands of neighborhoods."
resource: "https://arxiv.org/abs/2611.33376"
tags:
  - "combinatorial-optimization"
  - "vehicle-routing-problem"
timestamp: "2026-11-30T16:27:43Z"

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
processed_at: "2026-11-30T16:27:43Z"
created_at: "2026-11-30T16:27:43Z"
---

# The Traveling Salesman Problem with non-convex polygonal neighborhoods: A hybrid Iterated Local Search--Block Coordinate Descent approach

**Authors**: Ernesto G. Birgin, Paula C. R. Ertel
**Date**: 2026-11-24
**Paper ID**: [openalex:2611.33376](https://arxiv.org/abs/2611.33376)

## Summary

This paper addresses the Traveling Salesman Problem with Neighborhoods (TSPN) featuring arbitrary, non-convex polygonal neighborhoods by combining a fast Block Coordinate Descent (BCD) method for the continuous subproblem with an Iterated Local Search (ILS) metaheuristic. The proposed BCD method solves fast one-dimensional geometric subproblems, outperforming commercial MIQCP solvers by over six orders of magnitude in computing optimal visit points for a fixed sequence. Consequently, the hybrid ILS-BCD framework successfully explores the combinatorial search space, matching or improving upon best-known GTSP tours across 235 benchmark instances and scaling effectively to instances with thousands of neighborhoods.

## Key Contributions

- Proposed a Block Coordinate Descent (BCD) method to efficiently solve the continuous subproblem of determining optimal visit points within non-convex polygonal neighborhoods for a fixed visiting sequence.
- Demonstrated that BCD computes optimal visit points over six orders of magnitude faster than a commercial MIQCP solver.
- Developed a hybrid Iterated Local Search metaheuristic (ILS-BCD) combining BCD with combinatorial search, matching or improving upon best-known GTSP tours across 235 benchmark instances with up to 100 neighborhoods.
- Proved that ILS-BCD attains optimal tour lengths on 80 proven instances within a relative difference below 0.001%, and scales competitively to large instances with up to 6,325 neighborhoods.

## Limitations

Performance degrades on very large-scale instances beyond approximately 220 neighborhoods for extreme scale settings, though competitive behavior is retained up to 6,325 neighborhoods.

## Archivist Review

The paper presents a hybrid ILS-BCD method for the Traveling Salesman Problem with non-convex polygonal neighborhoods. The proposed concepts (BCD and ILS-BCD) are standard optimization techniques applied to a specific geometric routing problem rather than reusable foundational ML abstractions. The open questions are paper-specific extensions rather than broad cross-cutting challenges. Therefore, no items are approved.

### Rejected Candidates
- [open_question] Two-Visit-Point Block Coordinate Descent Subproblem (`two-visit-point-bcd-subproblem`) - paper_local: This open question is specific to the local coordinate update mechanism of BCD for polygonal TSPN in this paper rather than a broadly applicable algorithmic bottleneck.
- [open_question] Steiner-Zone Constructions for Polygonal TSPN (`steiner-zones-polygonal-tspn`) - paper_local: This question is an instance-specific future direction for scaling TSPN rather than a generalized foundational research question.

## Links

- [Abstract](https://arxiv.org/abs/2611.33376)
- [PDF](https://arxiv.org/pdf/2611.33376)

