---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Cost-Utility Trade-Off in Multi-Vehicle Routing: An Approximation Algorithm for k-Penalized Multi-Depot Multiple TSP"
description: "This paper studies route scheduling for heterogeneous fleets of autonomous vehicles serving points of interest by introducing the k-Penalized Multi-Depot Multiple Traveling Salesman Problem (k-PenMDMTSP). The authors propose a 2-approximation algorithm built on a parameterized primal-dual framework and a cut-based LP relaxation to balance travel costs and unserved penalties. Experiments on standard benchmarks and campus patrol simulations demonstrate that the proposed approximation algorithm reduces total cost significantly on critical penalized tasks compared to greedy heuristics, albeit with higher running times."
resource: "https://arxiv.org/abs/2612.09723"
tags:
  - "combinatorial-optimization"
  - "vehicle-routing-problem"
  - "approximation-algorithms"
  - "fleet-scheduling"
timestamp: "2026-12-12T20:22:37Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Wei Liang"
  - literal: "Yuhang Weng"
  - literal: "Qile He"
  - literal: "Riheng Jia"
  - literal: "Feilong Lin"
  - literal: "Zhao Zhang"
issued:
  date-parts:
    - [2026, 12, 6]

# Domain-specific custom fields
paper_id: "2612.09723"
paper_source: "openalex"
architectures:
  []
concepts:
  - name: "k-penalized-multi-depot-multiple-traveling-salesman-problem"
    description: "A variant of the multi-depot multiple traveling salesman problem that minimizes travel cost plus unserved penalties subject to serving at least k points of interest."
datasets:
  []
open_questions:
  - name: "extensions-k-penmdmtsp-energy-capacity-fleet-sizing"
    description: "Explore generalizations and extensions of the k-PenMDMTSP model and its approximation algorithms to incorporate vehicle energy constraints, payload capacity limitations, or jointly optimizing the fleet size and vehicle depots alongside routing."
skill: "GeneralMLSkill"
processed_at: "2026-12-12T20:22:37Z"
created_at: "2026-12-12T20:22:37Z"
---

# Cost-Utility Trade-Off in Multi-Vehicle Routing: An Approximation Algorithm for k-Penalized Multi-Depot Multiple TSP

**Authors**: Wei Liang, Yuhang Weng, Qile He, Riheng Jia, Feilong Lin, Zhao Zhang
**Date**: 2026-12-06
**Paper ID**: [openalex:2612.09723](https://arxiv.org/abs/2612.09723)

## Summary

This paper studies route scheduling for heterogeneous fleets of autonomous vehicles serving points of interest by introducing the k-Penalized Multi-Depot Multiple Traveling Salesman Problem (k-PenMDMTSP). The authors propose a 2-approximation algorithm built on a parameterized primal-dual framework and a cut-based LP relaxation to balance travel costs and unserved penalties. Experiments on standard benchmarks and campus patrol simulations demonstrate that the proposed approximation algorithm reduces total cost significantly on critical penalized tasks compared to greedy heuristics, albeit with higher running times.

## Key Contributions

- Introduced the k-Penalized Multi-Depot Multiple Traveling Salesman Problem (k-PenMDMTSP) to model the cost-utility trade-off in multi-vehicle routing with minimum service requirements and unserved penalties.
- Developed a 2-approximation algorithm based on a parameterized primal-dual framework and a cut-based LP relaxation for the multi-depot case (|R| >= 2).
- Demonstrated through campus patrol simulations that the approximation algorithm reduces mean total cost by 9.8% to 19.6% relative to greedy approaches when handling highly penalized critical points of interest.

## Limitations

Empirical evaluation shows that the approximation algorithm incurs longer running times compared to greedy heuristics.

## Open Questions & Future Work

- [[extensions-k-penmdmtsp-energy-capacity-fleet-sizing]]

## Key Concepts

- [[k-penalized-multi-depot-multiple-traveling-salesman-problem]]: A variant of the multi-depot multiple traveling salesman problem that minimizes travel cost plus unserved penalties subject to serving at least k points of interest.

## Archivist Review

Approved one central problem definition note for the k-PenMDMTSP formulation and one open research question on extending it with vehicle capacity and energy constraints, adhering to strict scarcity guidelines and rejecting all paper-local minor subcomponents.

### Approved Concepts
- k-Penalized Multi-Depot Multiple Traveling Salesman Problem: Central problem formulation capturing the cost-utility trade-off with minimum service requirements and heterogeneous penalties.

### Approved Open Questions
- Extensions of k-PenMDMTSP Framework: Extending multi-depot vehicle routing approximation frameworks to account for realistic operational constraints like capacity, energy limits, and dynamic fleet sizing is critical for bridging theoretical approximation algorithms with practical autonomous robotics and logistics applications.

## Links

- [Abstract](https://arxiv.org/abs/2612.09723)
- [PDF](https://arxiv.org/pdf/2612.09723)

