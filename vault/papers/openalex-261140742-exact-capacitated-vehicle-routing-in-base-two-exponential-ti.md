---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Exact Capacitated Vehicle Routing in Base-Two Exponential Time"
description: "This paper presents a deterministic exact algorithm for the single-depot capacitated vehicle routing problem with $n$ customers and interchangeable vehicles, achieving $2^n \\operatorname{poly}(L_{\\mathrm{in}})$ time and space complexity. The approach introduces a capacity-indexed dynamic program and bounded-weight subset convolution that exploit unused capacity invariants across route covers. Additionally, the bound improves to $O^*(2^{n-(1-\\log_3 2)W})$ under standard demand conditions, and extends to heterogeneous fleets and multiple capacity constraints."
resource: "https://arxiv.org/abs/2611.40742"
tags:
  - "combinatorial-optimization"
  - "vehicle-routing-problem"
timestamp: "2026-12-13T19:45:28Z"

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
  - name: "exact-capacitated-vehicle-routing"
    description: "A deterministic exact algorithm for single-depot capacitated vehicle routing operating in base-two exponential time."
datasets:
  []
open_questions:
  - name: "deterministic-sub-2-n-cvrp-algorithm"
    description: "Developing a deterministic exact algorithm for single-depot capacitated vehicle routing with a worst-case time complexity of $(2-\\varepsilon)^n \\text{poly}(L_{\\text{in}})$ for a fixed $\\varepsilon > 0$ across all inputs remains an open problem."
skill: "GeneralMLSkill"
processed_at: "2026-12-13T19:45:28Z"
created_at: "2026-12-13T19:45:28Z"
---

# Exact Capacitated Vehicle Routing in Base-Two Exponential Time

**Authors**: Tien Mai
**Date**: 2026-11-30
**Paper ID**: [openalex:2611.40742](https://arxiv.org/abs/2611.40742)

## Summary

This paper presents a deterministic exact algorithm for the single-depot capacitated vehicle routing problem with $n$ customers and interchangeable vehicles, achieving $2^n \operatorname{poly}(L_{\mathrm{in}})$ time and space complexity. The approach introduces a capacity-indexed dynamic program and bounded-weight subset convolution that exploit unused capacity invariants across route covers. Additionally, the bound improves to $O^*(2^{n-(1-\log_3 2)W})$ under standard demand conditions, and extends to heterogeneous fleets and multiple capacity constraints.

## Key Contributions

- Proposes a deterministic exact algorithm for single-depot capacitated vehicle routing with $n$ customers, interchangeable vehicles, and one capacity constraint running in $2^n \operatorname{poly}(L_{\mathrm{in}})$ time and space.
- Improves the complexity bound to $O^*(2^{n-(1-\log_3 2)W})$ when $Q>0$ and every demand fits in one vehicle, where $W$ is total demand divided by $Q$.
- Provides an $O^*(2.70172^n)$ algorithm for adding a feasible route to an arbitrary table of source costs, with extensions to heterogeneous fleets and multiple capacity constraints.

## Open Questions & Future Work

- [[deterministic-sub-2-n-cvrp-algorithm]]

## Key Concepts

- [[exact-capacitated-vehicle-routing]]: A deterministic exact algorithm for single-depot capacitated vehicle routing operating in base-two exponential time.

## Archivist Review

Approved the foundational exact CVRP base-two algorithmic concept and its primary open question regarding sub-2^n deterministic bounds. Rejected the secondary polynomial-space question as too derivative of broader complexity inquiries.

### Approved Concepts
- Exact Capacitated Vehicle Routing: Presents the first deterministic exact algorithm running in base-two exponential time for the capacitated vehicle routing problem.

### Approved Open Questions
- Sub-2-n exact routing algorithm: Resolving this would settle the optimal base for exact algorithms on capacitated vehicle routing and closely related problems like the asymmetric traveling salesman problem.

### Rejected Candidates
- [open_question] Polynomial-space exact routing with time windows (`polynomial-space-exact-routing-magnitude-independence`) - low_impact: Too specialized and derivative as a secondary open question compared to the fundamental sub-2^n bound question.

## Links

- [Abstract](https://arxiv.org/abs/2611.40742)
- [PDF](https://arxiv.org/pdf/2611.40742)

