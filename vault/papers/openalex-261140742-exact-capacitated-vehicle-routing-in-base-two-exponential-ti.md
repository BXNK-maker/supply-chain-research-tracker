---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Exact Capacitated Vehicle Routing in Base-Two Exponential Time"
description: "This paper presents a deterministic exact algorithm for the single-depot capacitated vehicle routing problem that runs in $2^n\\operatorname{poly}(L_{\\mathrm{in}})$ time and space. The approach exploits structural properties of route covers and unused capacities to share path computations across customer sets. Additionally, the paper provides refined complexity bounds under specific demand-to-capacity ratios and extends the algorithm to handle heterogeneous fleets and multiple capacity constraints."
resource: "https://arxiv.org/abs/2611.40742"
tags:
  - "combinatorial-optimization"
  - "vehicle-routing-problem"
timestamp: "2026-12-05T13:58:34Z"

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
    description: "Developing a deterministic exact algorithm for the traveling salesman problem (or single-depot capacitated vehicle routing) that achieves a running time of $O^*((2-\\epsilon)^n)$ for a fixed $\\epsilon > 0$ remains a major open problem."
skill: "GeneralMLSkill"
processed_at: "2026-12-05T13:58:34Z"
created_at: "2026-12-05T13:58:34Z"
---

# Exact Capacitated Vehicle Routing in Base-Two Exponential Time

**Authors**: Tien Mai
**Date**: 2026-11-30
**Paper ID**: [openalex:2611.40742](https://arxiv.org/abs/2611.40742)

## Summary

This paper presents a deterministic exact algorithm for the single-depot capacitated vehicle routing problem that runs in $2^n\operatorname{poly}(L_{\mathrm{in}})$ time and space. The approach exploits structural properties of route covers and unused capacities to share path computations across customer sets. Additionally, the paper provides refined complexity bounds under specific demand-to-capacity ratios and extends the algorithm to handle heterogeneous fleets and multiple capacity constraints.

## Key Contributions

- A deterministic exact algorithm for single-depot capacitated vehicle routing that solves instances with $n$ customers in $2^n\operatorname{poly}(L_{\mathrm{in}})$ time and space.
- An improved bound of $O^*(2^{n-(1-\log_3 2)W})$ when $Q>0$ and every demand fits in one vehicle, where $W$ is total demand divided by $Q$.
- An $O^*(2.70172^n)$ algorithm for adding a feasible route to an arbitrary table of source costs with extensions to heterogeneous fleets and multiple capacity constraints.

## Open Questions & Future Work

- [[sub-two-exponential-cvrp-tsp]]

## Archivist Review

Applied strict scarcity and novelty filters. No reusable ML or algorithmic concepts were proposed. The open question about sub-two exponential bounds is a duplicate of an existing vault entry (sub-two-exponential-cvrp-tsp), so it was rejected in favor of the canonical existing item.

### Approved Open Questions
- Sub-Two Exponential Time for TSP and CVRP: Closing the gap toward a base-two or sub-two exponential time algorithm for ATSP/CVRP represents a fundamental open frontier in exact combinatorial optimization and parameterized complexity.

### Rejected Candidates
- [open_question] Sub-Two Exponential Time for TSP and CVRP (`sub-two-exponential-time-tsp-cvrp`) - duplicate_existing: An existing open question with the slug sub-two-exponential-cvrp-tsp already covers this topic in the vault.

## Links

- [Abstract](https://arxiv.org/abs/2611.40742)
- [PDF](https://arxiv.org/pdf/2611.40742)

