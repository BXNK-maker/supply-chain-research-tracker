---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Approximation Algorithms for Asymmetric Multi-Path TSP"
description: "This paper studies the Asymmetric Multi-Path TSP, a generalization of the asymmetric traveling salesperson problem seeking $k$ walks with prescribed start and end vertices to cover all vertices while minimizing total length. The authors show an $O(k)$-approximation running in $n^{O(k)}$ time, resolving a long-standing open question. They also provide polynomial-time constant-factor and bicriteria approximations for important special cases, such as identical start/end vertices and multi-depot settings, leading to improved algorithms for Asymmetric Regret-Bounded Vehicle Routing and unit-weight Path ATSP."
resource: "https://arxiv.org/abs/2611.26188"
tags:
  - "approximation-algorithms"
  - "combinatorial-optimization"
  - "vehicle-routing-problem"
timestamp: "2026-12-03T04:35:33Z"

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
processed_at: "2026-12-03T04:35:33Z"
created_at: "2026-12-03T04:35:33Z"
---

# Approximation Algorithms for Asymmetric Multi-Path TSP

**Authors**: Manuel Christalla, Vera Traub
**Date**: 2026-11-19
**Paper ID**: [openalex:2611.26188](https://arxiv.org/abs/2611.26188)

## Summary

This paper studies the Asymmetric Multi-Path TSP, a generalization of the asymmetric traveling salesperson problem seeking $k$ walks with prescribed start and end vertices to cover all vertices while minimizing total length. The authors show an $O(k)$-approximation running in $n^{O(k)}$ time, resolving a long-standing open question. They also provide polynomial-time constant-factor and bicriteria approximations for important special cases, such as identical start/end vertices and multi-depot settings, leading to improved algorithms for Asymmetric Regret-Bounded Vehicle Routing and unit-weight Path ATSP.

## Key Contributions

- Proved an $O(k)$-approximation algorithm for Asymmetric Multi-Path TSP running in $n^{O(k)}$ time, answering an open question by Friggstad [2013].
- Developed an $O(k)$-approximation in polynomial time and an $(O(\frac{1}{\varepsilon}), 1+\varepsilon)$-bicriteria approximation for the special case where all start vertices and all end vertices are identical.
- Obtained a constant-factor approximation in polynomial time for the multi-depot setting where $s_i = t_i$ for all $i$.
- Derived improved constant-factor approximation algorithms for Asymmetric Regret-Bounded Vehicle Routing and unit-weight Path ATSP.

## Limitations

The general Asymmetric Multi-Path TSP approximation requires $n^{O(k)}$ time, which is quasi-polynomial or exponential in the number of paths $k$.

## Archivist Review

The paper presents theoretical approximation results for Asymmetric Multi-Path TSP. No general machine learning concepts or datasets are introduced. The proposed open questions duplicate existing routing approximation topics or target very narrow subproblem integrality gaps, so none were approved.

### Rejected Candidates
- [open_question] Independent-k Approximation for Multi-Path TSP (`independent-k-approximation-multi-path-tsp`) - duplicate_existing: The vault already contains constant-factor-approximation-multi-path-tsp which covers related optimization bounds for multi-path routing.
- [open_question] Constant Integrality Gap for SSSS Multi-Path TSP (`constant-integrality-gap-ssss-multi-path-tsp`) - low_impact: Specific LP integrality gap questions for narrow graph theory problem variants are too niche for permanent vault tracking.

## Links

- [Abstract](https://arxiv.org/abs/2611.26188)
- [PDF](https://arxiv.org/pdf/2611.26188)

