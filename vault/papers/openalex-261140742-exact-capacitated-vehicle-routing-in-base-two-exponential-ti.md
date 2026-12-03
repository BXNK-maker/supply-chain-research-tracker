---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Exact Capacitated Vehicle Routing in Base-Two Exponential Time"
description: "This paper presents a deterministic exact algorithm for the single-depot capacitated vehicle routing problem that solves instances in 2^n poly(L_in) time and space. The method relies on a capacity-indexed dynamic program and bounded-weight subset convolution, exploiting the property that customer covers by b routes share the same total unused capacity to reduce path computations. When demands fit within a single vehicle, the time bound improves further as a function of total demand divided by vehicle capacity. Additionally, the paper provides an O*(2.70172^n) algorithm for adding a feasible route to source cost tables, extending to heterogeneous fleets and multiple capacity constraints."
resource: "https://arxiv.org/abs/2611.40742"
tags:
  - "combinatorial-optimization"
  - "vehicle-routing-problem"
  - "approximation-algorithms"
timestamp: "2026-12-03T04:32:13Z"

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
  - name: "sub-two-exponential-cvrp-tsp"
    description: "Developing a deterministic exact algorithm for single-depot capacitated vehicle routing with running time strictly below base two—specifically $O^*((2-\\varepsilon)^n)$ for a fixed $\\varepsilon > 0$ across all inputs, which includes the asymmetric traveling salesman problem as a special case—remains an important open problem."
skill: "GeneralMLSkill"
processed_at: "2026-12-03T04:32:13Z"
created_at: "2026-12-03T04:32:13Z"
---

# Exact Capacitated Vehicle Routing in Base-Two Exponential Time

**Authors**: Tien Mai
**Date**: 2026-11-30
**Paper ID**: [openalex:2611.40742](https://arxiv.org/abs/2611.40742)

## Summary

This paper presents a deterministic exact algorithm for the single-depot capacitated vehicle routing problem that solves instances in 2^n poly(L_in) time and space. The method relies on a capacity-indexed dynamic program and bounded-weight subset convolution, exploiting the property that customer covers by b routes share the same total unused capacity to reduce path computations. When demands fit within a single vehicle, the time bound improves further as a function of total demand divided by vehicle capacity. Additionally, the paper provides an O*(2.70172^n) algorithm for adding a feasible route to source cost tables, extending to heterogeneous fleets and multiple capacity constraints.

## Key Contributions

- Proposes a deterministic exact algorithm for the single-depot capacitated vehicle routing problem that runs in 2^n poly(L_in) time and space.
- Exploits the invariant that covers of a fixed customer set by exactly b routes share total unused capacity, enabling path computation sharing.
- Improves the complexity bound to O*(2^{n-(1-\log_3 2)W}) when every demand fits in a vehicle and Q > 0.
- Provides an O*(2.70172^n) algorithm for adding a feasible route to an arbitrary table of source costs with extensions to heterogeneous fleets and multiple capacity constraints.

## Open Questions & Future Work

- [[sub-two-exponential-cvrp-tsp]]

## Archivist Review

Applied strict filtering to keep only foundational theoretical questions of high long-term impact. Concepts were not proposed, and one of two open questions was retained as it targets a major foundational boundary in exponential-time graph algorithms.

### Approved Open Questions
- Sub-Two Exponential Time Routing: This question establishes the ultimate theoretical limits of exact exponential-time algorithms for vehicle routing and traveling salesman problems, bridging the gap between current base-two/base-three bounds and the theoretical optimum.

### Rejected Candidates
- [open_question] Polynomial-Space Exact Routing (`polynomial-space-exact-routing`) - low_impact: Posed as an exploratory complexity question without sufficient architectural standalone scope beyond standard space-complexity trade-offs in exact algorithms.

## Links

- [Abstract](https://arxiv.org/abs/2611.40742)
- [PDF](https://arxiv.org/pdf/2611.40742)

