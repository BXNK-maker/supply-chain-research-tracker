---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Exact Capacitated Vehicle Routing in Base-Two Exponential Time"
description: "This paper presents a deterministic exact algorithm for the capacitated vehicle routing problem that achieves base-two exponential time complexity, running in $2^n \\operatorname{poly}(L_{\\mathrm{in}})$ time and space for $n$ customers. The approach exploits structural properties of customer set covers and unused route capacities to share path computations and avoid traditional scaling dependencies on vehicle capacity or arc costs. Additionally, the paper improves bounds under specific demand-to-capacity ratios and introduces algorithms for handling heterogeneous fleets and multiple capacity constraints."
resource: "https://arxiv.org/abs/2611.40742"
tags:
  - "combinatorial-optimization"
  - "vehicle-routing-problem"
timestamp: "2026-12-12T20:22:27Z"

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
  - name: "sub-two-exponential-time-cvrp"
    description: "Resolving whether exact capacitated vehicle routing can be solved in $O^*((2-\\varepsilon)^n)$ time for a fixed $\\varepsilon > 0$ on all inputs remains an open question, encompassing arbitrary binary weighted directed traveling salesman problems as a special case."
skill: "GeneralMLSkill"
processed_at: "2026-12-12T20:22:27Z"
created_at: "2026-12-12T20:22:27Z"
---

# Exact Capacitated Vehicle Routing in Base-Two Exponential Time

**Authors**: Tien Mai
**Date**: 2026-11-30
**Paper ID**: [openalex:2611.40742](https://arxiv.org/abs/2611.40742)

## Summary

This paper presents a deterministic exact algorithm for the capacitated vehicle routing problem that achieves base-two exponential time complexity, running in $2^n \operatorname{poly}(L_{\mathrm{in}})$ time and space for $n$ customers. The approach exploits structural properties of customer set covers and unused route capacities to share path computations and avoid traditional scaling dependencies on vehicle capacity or arc costs. Additionally, the paper improves bounds under specific demand-to-capacity ratios and introduces algorithms for handling heterogeneous fleets and multiple capacity constraints.

## Key Contributions

- Proposes a deterministic exact algorithm for single-depot capacitated vehicle routing that runs in $2^n \operatorname{poly}(L_{\mathrm{in}})$ time and space.
- Improves the bound to $O^*(2^{n-(1-\log_3 2)W})$ when $Q > 0$ and every demand fits within a single vehicle, where $W$ is total demand divided by $Q$.
- Develops an $O^*(2.70172^n)$ algorithm for adding a feasible route to an arbitrary table of source costs with extensions to heterogeneous fleets and multiple capacity constraints.

## Open Questions & Future Work

- [[sub-two-exponential-time-cvrp]]

## Archivist Review

Approved the primary open question regarding sub-two exponential time bounds for CVRP as it addresses a fundamental complexity barrier in exact routing algorithms. Rejected the polynomial space variant due to lower direct impact and specificity. No concepts or datasets were submitted or approved.

### Approved Open Questions
- Sub-Two Exponential Time CVRP: Determining if a tight $(2-\varepsilon)^n$ bound exists for CVRP and asymmetric TSP represents a fundamental barrier in exact exponential-time algorithms for routing problems.

### Rejected Candidates
- [open_question] Polynomial-Space Exact Routing (`polynomial-space-exact-routing`) - low_impact: Too broad and tangential compared to the primary complexity question on base-two exponential time bounds for CVRP.

## Links

- [Abstract](https://arxiv.org/abs/2611.40742)
- [PDF](https://arxiv.org/pdf/2611.40742)

