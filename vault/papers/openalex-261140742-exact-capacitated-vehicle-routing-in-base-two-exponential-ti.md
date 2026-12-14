---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Exact Capacitated Vehicle Routing in Base-Two Exponential Time"
description: "This paper presents a deterministic exact algorithm for solving the capacitated vehicle routing problem with $n$ customers in $2^n \\operatorname{poly}(L_{\\mathrm{in}})$ time and space. The approach combines a capacity-indexed dynamic program and bounded-weight subset convolution, exploiting the property that customer sets covered by $b$ routes share total unused capacity. The complexity bound further improves based on total demand relative to vehicle capacity, and extensions handle heterogeneous fleets and multiple capacity constraints."
resource: "https://arxiv.org/abs/2611.40742"
tags:
  - "combinatorial-optimization"
  - "routing-solver"
timestamp: "2026-12-14T22:10:33Z"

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
processed_at: "2026-12-14T22:10:33Z"
created_at: "2026-12-14T22:10:33Z"
---

# Exact Capacitated Vehicle Routing in Base-Two Exponential Time

**Authors**: Tien Mai
**Date**: 2026-11-30
**Paper ID**: [openalex:2611.40742](https://arxiv.org/abs/2611.40742)

## Summary

This paper presents a deterministic exact algorithm for solving the capacitated vehicle routing problem with $n$ customers in $2^n \operatorname{poly}(L_{\mathrm{in}})$ time and space. The approach combines a capacity-indexed dynamic program and bounded-weight subset convolution, exploiting the property that customer sets covered by $b$ routes share total unused capacity. The complexity bound further improves based on total demand relative to vehicle capacity, and extensions handle heterogeneous fleets and multiple capacity constraints.

## Key Contributions

- Introduces a deterministic exact algorithm for single-depot capacitated vehicle routing running in $2^n\operatorname{poly}(L_{\mathrm{in}})$ time and space.
- Develops a capacity-indexed dynamic programming approach with a factor linear in vehicle capacity $Q$ and bounded-weight subset convolution linear in the largest arc cost.
- Improves the complexity bound to $O^*(2^{n-(1-\log_3 2)W})$ when $Q>0$ and demands fit within a single vehicle, where $W$ is the total demand divided by $Q$.
- Presents an $O^*(2.70172^n)$ algorithm for adding a feasible route to an arbitrary table of source costs, with extensions to heterogeneous fleets and multiple capacity constraints.

## Limitations

The time and space complexity scales exponentially with the number of customers $n$.

## Links

- [Abstract](https://arxiv.org/abs/2611.40742)
- [PDF](https://arxiv.org/pdf/2611.40742)

