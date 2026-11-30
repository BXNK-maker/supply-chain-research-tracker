---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Approximation Algorithms for Asymmetric Multi-Path TSP"
description: "This paper studies the Asymmetric Multi-Path TSP problem, a generalization of the asymmetric traveling salesperson problem requiring $k$ walks with prescribed start and end vertices to cover all vertices. The authors present an $O(k)$-approximation algorithm running in $n^{O(k)}$ time, resolving a long-standing open question. They also develop polynomial-time $O(k)$-approximations and bicriteria approximations for restricted variants, along with improved constant-factor algorithms for related routing problems."
resource: "https://arxiv.org/abs/2611.26188"
tags:
  - "approximation-algorithms"
  - "combinatorial-optimization"
  - "vehicle-routing-problem"
timestamp: "2026-11-30T16:30:59Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Manuel Christalla"
  - literal: "Vera Traub"
issued:
  date-parts:
    - [2026, 11, 19]

# Domain-specific custom fields
paper_id: "2611.26188"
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
processed_at: "2026-11-30T16:30:59Z"
created_at: "2026-11-30T16:30:59Z"
---

# Approximation Algorithms for Asymmetric Multi-Path TSP

**Authors**: Manuel Christalla, Vera Traub
**Date**: 2026-11-19
**Paper ID**: [openalex:2611.26188](https://arxiv.org/abs/2611.26188)

## Summary

This paper studies the Asymmetric Multi-Path TSP problem, a generalization of the asymmetric traveling salesperson problem requiring $k$ walks with prescribed start and end vertices to cover all vertices. The authors present an $O(k)$-approximation algorithm running in $n^{O(k)}$ time, resolving a long-standing open question. They also develop polynomial-time $O(k)$-approximations and bicriteria approximations for restricted variants, along with improved constant-factor algorithms for related routing problems.

## Key Contributions

- Proved an $O(k)$-approximation algorithm for Asymmetric Multi-Path TSP running in time $n^{O(k)}$, answering an open question by Friggstad [2013].
- Obtained an $O(k)$-approximation in polynomial time and an $(O(\frac{1}{\varepsilon}), 1+\varepsilon)$-bicriteria approximation for the special case where all start vertices $s_i$ and all end vertices $t_i$ are identical.
- Achieved a constant-factor approximation in polynomial time for the multi-depot setting where $s_i = t_i$ for all $i$.
- Derived improved constant-factor approximation algorithms for Asymmetric Regret-Bounded Vehicle Routing and unit-weight Path ATSP.

## Archivist Review

Applied strict filtering: rejected theoretical combinatorial optimization open questions as they fall outside core machine learning methodology and general ML vault scope.

### Rejected Candidates
- [open_question] Constant-Factor Approximation for Asymmetric Multi-Path TSP (`constant-factor-approximation-asymmetric-multi-path-tsp`) - low_impact: Narrow theoretical graph-algorithmic open question specific to combinatorial optimization rather than broad machine learning methodology.
- [open_question] Integrality Gap of SSSS Multi-Path TSP LP (`integrality-gap-ssss-multi-path-tsp`) - low_impact: Specialized linear programming integrality gap question for a specific TSP variant rather than a general ML or optimization bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2611.26188)
- [PDF](https://arxiv.org/pdf/2611.26188)

