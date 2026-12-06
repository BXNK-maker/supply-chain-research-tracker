---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Exact Capacitated Vehicle Routing in Base-Two Exponential Time"
description: "This paper presents a deterministic exact algorithm for the single-depot capacitated vehicle routing problem that operates in base-two exponential time, specifically $2^n \\operatorname{poly}(L_{\\mathrm{in}})$ time and space. The approach relies on exploiting structural properties of unused capacity across route covers and combining capacity-indexed dynamic programming with bounded-weight subset convolution. Furthermore, the complexity bound is refined under specific demand-to-capacity ratios and extended to heterogeneous fleets and multiple capacity constraints."
resource: "https://arxiv.org/abs/2611.40742"
tags:
  - "combinatorial-optimization"
  - "vehicle-routing-problem"
timestamp: "2026-12-06T14:10:40Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Tien Mai"
issued:
  date-parts:
    - [2026, 11, 30]

# Domain-specific custom fields
paper_id: "2611.40742"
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
processed_at: "2026-12-06T14:10:40Z"
created_at: "2026-12-06T14:10:40Z"
---

# Exact Capacitated Vehicle Routing in Base-Two Exponential Time

**Authors**: Tien Mai
**Date**: 2026-11-30
**Paper ID**: [openalex:2611.40742](https://arxiv.org/abs/2611.40742)

## Summary

This paper presents a deterministic exact algorithm for the single-depot capacitated vehicle routing problem that operates in base-two exponential time, specifically $2^n \operatorname{poly}(L_{\mathrm{in}})$ time and space. The approach relies on exploiting structural properties of unused capacity across route covers and combining capacity-indexed dynamic programming with bounded-weight subset convolution. Furthermore, the complexity bound is refined under specific demand-to-capacity ratios and extended to heterogeneous fleets and multiple capacity constraints.

## Key Contributions

- Proposes a deterministic exact algorithm for single-depot capacitated vehicle routing that runs in $2^n \operatorname{poly}(L_{\mathrm{in}})$ time and space.
- Improves the time complexity bound to $O^*(2^{n-(1-\log_3 2)W})$ when $Q>0$ and every demand fits in one vehicle, where $W$ is total demand divided by $Q$.
- Provides an $O^*(2.70172^n)$ algorithm for adding a feasible route to an arbitrary table of source costs, with extensions to heterogeneous fleets and multiple capacity constraints.

## Archivist Review

Reviewed candidates against existing vault items and policy. The open question 'sub-two-exponential-time-cvrp-tsp' is already present in the vault under 'sub-two-exponential-cvrp-tsp', so it was rejected as a duplicate. No concepts or datasets met the strict novelty and reusability standards.

### Rejected Candidates
- [open_question] Sub-two-exponential time algorithms for routing (`sub-two-exponential-time-cvrp-tsp`) - duplicate_existing: Already present in vault as sub-two-exponential-cvrp-tsp.

## Links

- [Abstract](https://arxiv.org/abs/2611.40742)
- [PDF](https://arxiv.org/pdf/2611.40742)

