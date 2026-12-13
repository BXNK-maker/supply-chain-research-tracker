---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Cost-Utility Trade-Off in Multi-Vehicle Routing: An Approximation Algorithm for k-Penalized Multi-Depot Multiple TSP"
description: "This paper studies the route scheduling problem for a fleet of autonomous vehicles serving Points of Interest and introduces the k-Penalized Multi-Depot Multiple Traveling Salesman Problem (k-PenMDMTSP), which models the trade-off between travel cost and unserved penalties under minimum service requirements. For multiple depots, the authors design a 2-approximation algorithm using a parameterized primal-dual framework and cut-based LP relaxation. Experiments on benchmarks and campus patrol simulations demonstrate that the proposed approximation algorithm significantly reduces total cost on highly penalized scenarios compared to greedy baselines, albeit with higher computational time."
resource: "https://arxiv.org/abs/2612.09723"
tags:
  - "combinatorial-optimization"
  - "vehicle-routing-problem"
  - "approximation-algorithms"
timestamp: "2026-12-13T19:47:53Z"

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
    description: "A vehicle routing problem variant balancing total travel cost and penalties for unserved points of interest under minimum service requirements."
datasets:
  []
open_questions:
  - name: "extensions-k-penmdmtsp-energy-capacity-fleet-sizing"
    description: "Controlled comparisons on the same graph under different penalty distributions, as well as extensions incorporating vehicle energy and capacity constraints or jointly optimizing fleet size."
skill: "GeneralMLSkill"
processed_at: "2026-12-13T19:47:53Z"
created_at: "2026-12-13T19:47:53Z"
---

# Cost-Utility Trade-Off in Multi-Vehicle Routing: An Approximation Algorithm for k-Penalized Multi-Depot Multiple TSP

**Authors**: Wei Liang, Yuhang Weng, Qile He, Riheng Jia, Feilong Lin, Zhao Zhang
**Date**: 2026-12-06
**Paper ID**: [openalex:2612.09723](https://arxiv.org/abs/2612.09723)

## Summary

This paper studies the route scheduling problem for a fleet of autonomous vehicles serving Points of Interest and introduces the k-Penalized Multi-Depot Multiple Traveling Salesman Problem (k-PenMDMTSP), which models the trade-off between travel cost and unserved penalties under minimum service requirements. For multiple depots, the authors design a 2-approximation algorithm using a parameterized primal-dual framework and cut-based LP relaxation. Experiments on benchmarks and campus patrol simulations demonstrate that the proposed approximation algorithm significantly reduces total cost on highly penalized scenarios compared to greedy baselines, albeit with higher computational time.

## Key Contributions

- Introduced the k-Penalized Multi-Depot Multiple Traveling Salesman Problem (k-PenMDMTSP) to balance routing cost and unserved PoI penalties under minimum service requirements.
- Developed a 2-approximation algorithm based on a parameterized primal-dual framework and a cut-based LP relaxation for instances with |R| >= 2 depots.
- Demonstrated through benchmarks and campus patrol simulations that the approximation algorithm reduces mean total cost by 9.8%--19.6% compared to greedy methods under high penalties for critical PoIs.

## Limitations

The approximation algorithm incurs longer running times compared to greedy heuristics.

## Open Questions & Future Work

- [[extensions-k-penmdmtsp-energy-capacity-fleet-sizing]]

## Key Concepts

- [[k-penalized-multi-depot-multiple-traveling-salesman-problem]]: A vehicle routing problem variant balancing total travel cost and penalties for unserved points of interest under minimum service requirements.

## Archivist Review

Approved the core problem concept as it is distinct and important for combinatorial optimization routing literature. The open question candidate was rejected as a duplicate of an existing vault entry (extensions-k-penmdmtsp-energy-capacity-fleet-sizing).

### Approved Concepts
- k-Penalized Multi-Depot Multiple Traveling Salesman Problem: Central problem formulation combining minimum service requirements with heterogeneous penalties and multi-depot routing.

### Approved Open Questions
- Extensions in Multi-Vehicle Routing: Extending multi-vehicle routing approximation algorithms to account for physical constraints like energy, capacity, and variable fleet sizes is crucial for bridging theoretical models with real-world autonomous agent applications.

### Rejected Candidates
- [open_question] Extensions in Multi-Vehicle Routing (`future-work-multi-vehicle-routing-constraints`) - duplicate_existing: A near-duplicate open question already exists in the vault under extensions-k-penmdmtsp-energy-capacity-fleet-sizing.

## Links

- [Abstract](https://arxiv.org/abs/2612.09723)
- [PDF](https://arxiv.org/pdf/2612.09723)

