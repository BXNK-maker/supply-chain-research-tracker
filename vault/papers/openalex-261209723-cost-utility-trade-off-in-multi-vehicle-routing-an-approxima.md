---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Cost-Utility Trade-Off in Multi-Vehicle Routing: An Approximation Algorithm for k-Penalized Multi-Depot Multiple TSP"
description: "This paper studies the route scheduling problem for a fleet of mobile vehicles and introduces the k-Penalized Multi-Depot Multiple Traveling Salesman Problem (k-PenMDMTSP), which minimizes total travel cost plus penalties for unserved points of interest while ensuring a minimum service requirement of k. For multiple depots, the authors develop a 2-approximation algorithm using a parameterized primal-dual framework and a cut-based linear programming relaxation. Experiments across benchmark instances and a campus patrol simulation demonstrate that the proposed approximation algorithm outperforms greedy heuristics in reducing total cost under high penalty settings, albeit with increased running time."
resource: "https://arxiv.org/abs/2612.09723"
tags:
  - "combinatorial-optimization"
  - "routing-solver"
  - "approximation-algorithms"
timestamp: "2026-12-19T10:35:07Z"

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
  []
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-19T10:35:07Z"
created_at: "2026-12-19T10:35:07Z"
---

# Cost-Utility Trade-Off in Multi-Vehicle Routing: An Approximation Algorithm for k-Penalized Multi-Depot Multiple TSP

**Authors**: Wei Liang, Yuhang Weng, Qile He, Riheng Jia, Feilong Lin, Zhao Zhang
**Date**: 2026-12-06
**Paper ID**: [openalex:2612.09723](https://arxiv.org/abs/2612.09723)

## Summary

This paper studies the route scheduling problem for a fleet of mobile vehicles and introduces the k-Penalized Multi-Depot Multiple Traveling Salesman Problem (k-PenMDMTSP), which minimizes total travel cost plus penalties for unserved points of interest while ensuring a minimum service requirement of k. For multiple depots, the authors develop a 2-approximation algorithm using a parameterized primal-dual framework and a cut-based linear programming relaxation. Experiments across benchmark instances and a campus patrol simulation demonstrate that the proposed approximation algorithm outperforms greedy heuristics in reducing total cost under high penalty settings, albeit with increased running time.

## Key Contributions

- Introduces the k-Penalized Multi-Depot Multiple Traveling Salesman Problem (k-PenMDMTSP) to balance routing costs against heterogeneous penalties for unserved points of interest.
- Proposes a 2-approximation algorithm for the k-PenMDMTSP with multiple depots (|R|>=2) based on a parameterized primal-dual framework and a cut-based LP relaxation.
- Demonstrates via eight standard benchmark instances and a campus simulation that the approximation algorithm reduces total cost by 9.8% to 19.6% compared to Greedy when critical points of interest have high penalties.

## Limitations

The approximation algorithm requires longer running times compared to heuristic greedy approaches.

## Links

- [Abstract](https://arxiv.org/abs/2612.09723)
- [PDF](https://arxiv.org/pdf/2612.09723)

