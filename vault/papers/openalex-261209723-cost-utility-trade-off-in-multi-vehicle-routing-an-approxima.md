---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Cost-Utility Trade-Off in Multi-Vehicle Routing: An Approximation Algorithm for k-Penalized Multi-Depot Multiple TSP"
description: "This paper studies route scheduling for a fleet of mobile vehicles serving Points of Interest (PoIs) and introduces the k-Penalized Multi-Depot Multiple Traveling Salesman Problem (k-PenMDMTSP) to balance travel cost and unserved PoI penalties. The authors propose a 2-approximation algorithm based on a parameterized primal-dual framework and a cut-based LP relaxation for multiple depots. Experiments across standard benchmarks and a campus patrol simulation demonstrate that the approximation algorithm achieves lower total costs under high penalty settings compared to greedy heuristics, albeit with increased running times."
resource: "https://arxiv.org/abs/2612.09723"
tags:
  - "routing-solver"
  - "approximation-algorithms"
  - "vehicle-routing-problem"
  - "combinatorial-optimization"
timestamp: "2026-12-16T16:04:20Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Wei Liang"
  - literal: "Yuhang_Weng"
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
  []
datasets:
  []
open_questions:
  - name: "extensions-k-penmdmtsp-energy-capacity-fleet-sizing"
    description: "The authors note that future work should extend the current k-PenMDMTSP approximation framework by incorporating vehicle energy limitations, capacity constraints, and jointly optimizing the fleet size alongside routing and service decisions."
skill: "GeneralMLSkill"
processed_at: "2026-12-16T16:04:20Z"
created_at: "2026-12-16T16:04:20Z"
---

# Cost-Utility Trade-Off in Multi-Vehicle Routing: An Approximation Algorithm for k-Penalized Multi-Depot Multiple TSP

**Authors**: Wei Liang, Yuhang_Weng, Qile He, Riheng Jia, Feilong Lin, Zhao Zhang
**Date**: 2026-12-06
**Paper ID**: [openalex:2612.09723](https://arxiv.org/abs/2612.09723)

## Summary

This paper studies route scheduling for a fleet of mobile vehicles serving Points of Interest (PoIs) and introduces the k-Penalized Multi-Depot Multiple Traveling Salesman Problem (k-PenMDMTSP) to balance travel cost and unserved PoI penalties. The authors propose a 2-approximation algorithm based on a parameterized primal-dual framework and a cut-based LP relaxation for multiple depots. Experiments across standard benchmarks and a campus patrol simulation demonstrate that the approximation algorithm achieves lower total costs under high penalty settings compared to greedy heuristics, albeit with increased running times.

## Key Contributions

- Introduced the k-Penalized Multi-Depot Multiple Traveling Salesman Problem (k-PenMDMTSP) to model cost-utility trade-offs in multi-vehicle routing with minimum service requirements and heterogeneous penalties.
- Developed a 2-approximation algorithm for the k-PenMDMTSP with |R| >= 2 depots using a parameterized primal-dual framework and a cut-based LP relaxation.
- Demonstrated through benchmark instances and a campus patrol simulation that the approximation algorithm reduces total cost by 9.8% to 19.6% relative to greedy heuristics when critical points of interest are heavily penalized.

## Open Questions & Future Work

- [[extensions-k-penmdmtsp-energy-capacity-fleet-sizing]]

## Archivist Review

The concept 'k-penalized-multi-depot-multiple-traveling-salesman-problem' is already present in the vault. The open question was mapped to the existing canonical vault entry 'extensions-k-penmdmtsp-energy-capacity-fleet-sizing' to maintain exact duplication control and reference integrity.

### Approved Open Questions
- Vehicle Energy, Capacity, and Fleet Optimization: Extending multi-vehicle routing approximation algorithms to account for physical constraints like battery/energy limits, vehicle capacities, and variable fleet sizing is critical for bridging theoretical approximation algorithms with real-world autonomous robot and UAV deployment scenarios.

### Rejected Candidates
- [concept] k-Penalized Multi-Depot Multiple Traveling Salesman Problem (`k-penalized-multi-depot-multiple-traveling-salesman-problem`) - duplicate_existing: Already exists in the vault under the exact same canonical slug.

## Links

- [Abstract](https://arxiv.org/abs/2612.09723)
- [PDF](https://arxiv.org/pdf/2612.09723)

