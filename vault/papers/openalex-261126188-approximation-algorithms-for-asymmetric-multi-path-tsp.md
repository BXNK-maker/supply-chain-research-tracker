---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Approximation Algorithms for Asymmetric Multi-Path TSP"
description: "This paper investigates approximation algorithms for Asymmetric Multi-Path TSP, a generalization of the Asymmetric Traveling Salesperson Problem requiring k walks with prescribed start and end vertices to cover all vertices while minimizing total length. The authors design an O(k)-approximation algorithm running in time n^{O(k)}, resolving a long-standing open question, and further develop polynomial-time constant-factor and bicriteria approximations for important special cases such as identical start/end vertices and multi-depot settings. Additionally, these results yield improved approximation algorithms for related routing problems like Asymmetric Regret-Bounded Vehicle Routing and unit-weight Path ATSP."
resource: "https://arxiv.org/abs/2611.26188"
tags:
  - "approximation-algorithms"
  - "combinatorial-optimization"
timestamp: "2026-12-01T23:25:03Z"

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
  - name: "constant-factor-approximation-multi-path-tsp"
    description: "Determine whether there exists a constant-factor approximation algorithm for the Asymmetric Multi-Path TSP whose approximation guarantee is completely independent of the number of terminal pairs k."
skill: "GeneralMLSkill"
processed_at: "2026-12-01T23:25:03Z"
created_at: "2026-12-01T23:25:03Z"
---

# Approximation Algorithms for Asymmetric Multi-Path TSP

**Authors**: Manuel Christalla, Vera Traub
**Date**: 2026-11-19
**Paper ID**: [openalex:2611.26188](https://arxiv.org/abs/2611.26188)

## Summary

This paper investigates approximation algorithms for Asymmetric Multi-Path TSP, a generalization of the Asymmetric Traveling Salesperson Problem requiring k walks with prescribed start and end vertices to cover all vertices while minimizing total length. The authors design an O(k)-approximation algorithm running in time n^{O(k)}, resolving a long-standing open question, and further develop polynomial-time constant-factor and bicriteria approximations for important special cases such as identical start/end vertices and multi-depot settings. Additionally, these results yield improved approximation algorithms for related routing problems like Asymmetric Regret-Bounded Vehicle Routing and unit-weight Path ATSP.

## Key Contributions

- Proves an O(k)-approximation algorithm in time n^{O(k)} for Asymmetric Multi-Path TSP, resolving an open question by Friggstad [2013].
- Obtains an O(k)-approximation in polynomial time and an (O(1/\epsilon), 1+\epsilon)-bicriteria approximation for the special case where all start vertices s_i and end vertices t_i are identical.
- Obtains a constant-factor approximation in polynomial time for the multi-depot setting where s_i = t_i for all i.
- Yields improved constant-factor approximation algorithms for Asymmetric Regret-Bounded Vehicle Routing and unit-weight Path ATSP.

## Limitations

The general problem is NP-hard to approximate in polynomial time depending on the number of vertices, requiring quasipolynomial or exponential time in k for the general result.

## Open Questions & Future Work

- [[constant-factor-approximation-multi-path-tsp]]

## Archivist Review

No standalone concepts or datasets were proposed or found appropriate for the ML/algorithms vault. One core theoretical open question regarding parameter-independent approximation bounds for Multi-Path TSP was approved, while the narrower LP integrality gap question was rejected due to lower general impact.

### Approved Open Questions
- Constant-Factor Approximation for Multi-Path TSP: Resolving the parameter dependency on k is a central theoretical question in understanding the approximability limits of generalized multi-path routing problems.

### Rejected Candidates
- [open_question] Constant-Factor Approximation for Multi-Path TSP (`constant-factor-approximation-multi-path-tsp`) - other: Approved.
- [open_question] Integrality Gap of SSSS Multi-Path TSP LP (`integrality-gap-ssss-multi-path-tsp`) - low_impact: Too niche and problem-specific to the standard LP relaxation of a single variant of multi-path TSP for a general ML/algorithms vault.

## Links

- [Abstract](https://arxiv.org/abs/2611.26188)
- [PDF](https://arxiv.org/pdf/2611.26188)

