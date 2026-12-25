---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A two-stage MCTS framework for multi-vibrator routing and activation-time scheduling under TD rule constraints"
description: "This paper investigates the multi-vibrator routing and activation-time scheduling problem in vibroseis acquisition, formulating it as a mixed-integer linear programming model to minimize the makespan under distance-dependent temporal separation constraints. To tackle large-scale scenarios, the authors propose a two-stage framework that first decomposes the problem into workload-balanced clusters using constrained deterministic annealing (CDA) and then employs Monte Carlo tree search (MCTS) with a TD-aware scheduling subproblem to construct localized routes. Evaluations on field vibroseis datasets demonstrate that the framework substantially outperforms expert-designed routes in both route length and completion time."
resource: "https://arxiv.org/abs/2612.38432"
tags:
  - "vehicle-routing-problem"
  - "routing-solver"
  - "mixed-integer-linear-programming"
  - "time-series"
timestamp: "2026-12-25T11:58:47Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Long Li"
  - literal: "Chunxia Zhang"
  - literal: "Shangyi Gao"
  - literal: "Jiangshe Zhang"
  - literal: "Yan Wang"
  - literal: "Long Wu"
issued:
  date-parts:
    - [2026, 12, 23]

# Domain-specific custom fields
paper_id: "2612.38432"
paper_source: "openalex"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  - name: "learning-based-policies-and-robust-clustering-for-vibrator-routing"
    description: "Future research should focus on improving the robustness of the clustering strategy under irregular depot layouts and nonuniform source point distributions, as well as investigating learning-based policies such as neural construction heuristics or reinforcement learning models to accelerate local route generation and enhance adaptability across diverse operational scenarios."
skill: "GeneralMLSkill"
processed_at: "2026-12-25T11:58:47Z"
created_at: "2026-12-25T11:58:47Z"
---

# A two-stage MCTS framework for multi-vibrator routing and activation-time scheduling under TD rule constraints

**Authors**: Long Li, Chunxia Zhang, Shangyi Gao, Jiangshe Zhang, Yan Wang, Long Wu
**Date**: 2026-12-23
**Paper ID**: [openalex:2612.38432](https://arxiv.org/abs/2612.38432)

## Summary

This paper investigates the multi-vibrator routing and activation-time scheduling problem in vibroseis acquisition, formulating it as a mixed-integer linear programming model to minimize the makespan under distance-dependent temporal separation constraints. To tackle large-scale scenarios, the authors propose a two-stage framework that first decomposes the problem into workload-balanced clusters using constrained deterministic annealing (CDA) and then employs Monte Carlo tree search (MCTS) with a TD-aware scheduling subproblem to construct localized routes. Evaluations on field vibroseis datasets demonstrate that the framework substantially outperforms expert-designed routes in both route length and completion time.

## Key Contributions

- Formulated a mixed-integer linear programming model for multi-vibrator routing and activation-time scheduling under distance-dependent temporal separation constraints in vibroseis acquisition.
- Developed a two-stage optimization framework combining constrained deterministic annealing (CDA) for workload-balanced clustering and Monte Carlo tree search (MCTS) for localized route construction.
- Designed a TD-aware activation-time scheduling subproblem to evaluate candidate routes and guide MCTS exploration via makespan rewards.
- Demonstrated significant reductions in route length and completion time on field vibroseis acquisition datasets compared to expert-designed routes.

## Open Questions & Future Work

- [[learning-based-policies-and-robust-clustering-for-vibrator-routing]]

## Archivist Review

Applied strict filtering against domain-specific local concepts and open questions. No concepts or datasets qualified as standalone reusable knowledge items. The open question regarding vibroseis routing robustness is too application-specific to geophysical acquisition and was therefore rejected.

### Approved Open Questions
- Learning-Based Policies and Robust Clustering: Addresses scalability and robustness bottlenecks under irregular field conditions and explores machine learning integration for real-time operational adaptability.

### Rejected Candidates
- [open_question] Learning-Based Policies and Robust Clustering (`learning-based-policies-and-robust-clustering-for-vibrator-routing`) - paper_local: Too domain-specific to geophysical vibroseis acquisition routing rather than a generalizable algorithmic question.

## Links

- [Abstract](https://arxiv.org/abs/2612.38432)
- [PDF](https://arxiv.org/pdf/2612.38432)

