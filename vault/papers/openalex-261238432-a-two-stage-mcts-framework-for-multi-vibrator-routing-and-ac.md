---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A two-stage MCTS framework for multi-vibrator routing and activation-time scheduling under TD rule constraints"
description: "This paper studies the multi-vibrator routing and activation-time scheduling problem under distance-dependent temporal separation constraints in vibroseis acquisition, formulating it as a mixed-integer linear program to minimize makespan. To tackle computational complexity, the authors propose a two-stage framework: a constrained deterministic annealing (CDA) algorithm for depot-oriented clustering, followed by a Monte Carlo tree search (MCTS) paired with a TD-aware scheduling subproblem for route construction. Experiments on field datasets show that the framework outperforms expert-designed routes in both route length and completion time."
resource: "https://arxiv.org/abs/2612.38432"
tags:
  - "operations-research"
  - "vehicle-routing-problem"
  - "mixed-integer-linear-programming"
  - "reinforcement-learning"
timestamp: "2027-01-02T11:57:31Z"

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
  []
skill: "GeneralMLSkill"
processed_at: "2027-01-02T11:57:31Z"
created_at: "2027-01-02T11:57:31Z"
---

# A two-stage MCTS framework for multi-vibrator routing and activation-time scheduling under TD rule constraints

**Authors**: Long Li, Chunxia Zhang, Shangyi Gao, Jiangshe Zhang, Yan Wang, Long Wu
**Date**: 2026-12-23
**Paper ID**: [openalex:2612.38432](https://arxiv.org/abs/2612.38432)

## Summary

This paper studies the multi-vibrator routing and activation-time scheduling problem under distance-dependent temporal separation constraints in vibroseis acquisition, formulating it as a mixed-integer linear program to minimize makespan. To tackle computational complexity, the authors propose a two-stage framework: a constrained deterministic annealing (CDA) algorithm for depot-oriented clustering, followed by a Monte Carlo tree search (MCTS) paired with a TD-aware scheduling subproblem for route construction. Experiments on field datasets show that the framework outperforms expert-designed routes in both route length and completion time.

## Key Contributions

- Formulated a mixed-integer linear programming model for the multi-vibrator routing and activation-time scheduling problem in vibroseis acquisition to minimize makespan.
- Developed a two-stage optimization framework decomposing the problem via constrained deterministic annealing (CDA) into balanced clusters.
- Employed Monte Carlo tree search (MCTS) guided by a TD-aware activation-time scheduling subproblem to construct localized vibrator routes in large-scale scenarios.
- Demonstrated significant reductions in route length and completion time compared to expert-designed routes on field vibroseis acquisition datasets.

## Limitations

None explicitly stated in the abstract.

## Archivist Review

Applied strict scarcity and reusability standards. Both candidate items are highly domain-specific to seismic vibroseis routing and lack general cross-domain machine learning applicability. Therefore, all candidates were rejected.

### Rejected Candidates
- [concept] Two-Stage MCTS Framework for Vibroseis Routing (`two-stage-mcts-framework-vibroseis-routing`) - not_reusable: Domain-specific application of MCTS and deterministic annealing to seismic vibrator routing, which lacks broad cross-domain machine learning reusability.
- [open_question] Learning Policies and Robust Clustering for Vibroseis Routing (`learning-based-policies-robust-clustering-vibroseis-routing`) - not_reusable: Domain-specific future work proposing to apply learning heuristics and clustering robustness to seismic vibroseis routing.

## Links

- [Abstract](https://arxiv.org/abs/2612.38432)
- [PDF](https://arxiv.org/pdf/2612.38432)

