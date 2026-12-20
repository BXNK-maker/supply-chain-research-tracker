---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Cost-Utility Trade-Off in Multi-Vehicle Routing: An Approximation Algorithm for k-Penalized Multi-Depot Multiple TSP"
description: "This paper investigates route scheduling for heterogeneous fleets of mobile vehicles serving Points of Interest and introduces the k-Penalized Multi-Depot Multiple Traveling Salesman Problem (k-PenMDMTSP) to balance routing costs against penalties for unserved locations. The authors propose a 2-approximation algorithm leveraging a parameterized primal-dual framework and a cut-based linear programming relaxation. Empirical evaluations on standard benchmark instances and campus-layout patrol simulations demonstrate that the approximation algorithm significantly reduces total cost for highly penalized critical PoIs compared to greedy baselines, albeit at the expense of higher running times."
resource: "https://arxiv.org/abs/2612.09723"
tags:
  - "combinatorial-optimization"
  - "approximation-algorithms"
  - "vehicle-routing-problem"
  - "routing-solver"
timestamp: "2026-12-20T10:34:15Z"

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
processed_at: "2026-12-20T10:34:15Z"
created_at: "2026-12-20T10:34:15Z"
---

# Cost-Utility Trade-Off in Multi-Vehicle Routing: An Approximation Algorithm for k-Penalized Multi-Depot Multiple TSP

**Authors**: Wei Liang, Yuhang Weng, Qile He, Riheng Jia, Feilong Lin, Zhao Zhang
**Date**: 2026-12-06
**Paper ID**: [openalex:2612.09723](https://arxiv.org/abs/2612.09723)

## Summary

This paper investigates route scheduling for heterogeneous fleets of mobile vehicles serving Points of Interest and introduces the k-Penalized Multi-Depot Multiple Traveling Salesman Problem (k-PenMDMTSP) to balance routing costs against penalties for unserved locations. The authors propose a 2-approximation algorithm leveraging a parameterized primal-dual framework and a cut-based linear programming relaxation. Empirical evaluations on standard benchmark instances and campus-layout patrol simulations demonstrate that the approximation algorithm significantly reduces total cost for highly penalized critical PoIs compared to greedy baselines, albeit at the expense of higher running times.

## Key Contributions

- Introduces the k-Penalized Multi-Depot Multiple Traveling Salesman Problem (k-PenMDMTSP) to model cost-utility trade-offs with minimum service requirements and heterogeneous penalties for unserved Points of Interest.
- Develops a 2-approximation algorithm for the k-PenMDMTSP with multiple depots based on a parameterized primal-dual framework and a cut-based LP relaxation.
- Demonstrates through campus-layout patrol simulations that the proposed approximation algorithm reduces mean total cost by 9.8% to 19.6% compared to Greedy under highly penalized critical PoIs.

## Limitations

The proposed approximation algorithm incurs longer running times compared to greedy heuristics, as shown in benchmark and simulation evaluations.

## Archivist Review

The submitted paper proposes a specialized approximation algorithm for a variant of the multi-depot multiple traveling salesman problem. No reusable concepts or distinct open questions meeting the vault's high standards for standalone notes were provided in this analysis.

### Rejected Candidates
- [open_question] Multi-Vehicle Routing Fleet and Capacity Extensions (`multi-vehicle-routing-fleet-capacity-extensions`) - not_novel: This open question proposes standard future extensions such as vehicle energy, capacity constraints, and fleet size optimization, which are routine extensions rather than a distinct conceptual bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2612.09723)
- [PDF](https://arxiv.org/pdf/2612.09723)

