---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A two-stage MCTS framework for multi-vibrator routing and activation-time scheduling under TD rule constraints"
description: "This paper investigates the multi-vibrator routing and activation-time scheduling problem in vibroseis acquisition, formulating it as a variant of the multi-depot open vehicle routing problem with disjunctive constraints on activation times. To tackle large-scale computational complexity, the authors propose a two-stage framework: first using constrained deterministic annealing (CDA) for workload-balanced clustering, and second employing Monte Carlo tree search (MCTS) guided by a TD-aware activation-time scheduling subproblem solver. Experiments on field datasets demonstrate that the proposed framework significantly outperforms expert-designed routes in minimizing makespan and completion time."
resource: "https://arxiv.org/abs/2612.38432"
tags:
  - "vehicle-routing-problem"
  - "mixed-integer-linear-programming"
  - "logistics"
timestamp: "2026-12-29T13:21:34Z"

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
processed_at: "2026-12-29T13:21:34Z"
created_at: "2026-12-29T13:21:34Z"
---

# A two-stage MCTS framework for multi-vibrator routing and activation-time scheduling under TD rule constraints

**Authors**: Long Li, Chunxia Zhang, Shangyi Gao, Jiangshe Zhang, Yan Wang, Long Wu
**Date**: 2026-12-23
**Paper ID**: [openalex:2612.38432](https://arxiv.org/abs/2612.38432)

## Summary

This paper investigates the multi-vibrator routing and activation-time scheduling problem in vibroseis acquisition, formulating it as a variant of the multi-depot open vehicle routing problem with disjunctive constraints on activation times. To tackle large-scale computational complexity, the authors propose a two-stage framework: first using constrained deterministic annealing (CDA) for workload-balanced clustering, and second employing Monte Carlo tree search (MCTS) guided by a TD-aware activation-time scheduling subproblem solver. Experiments on field datasets demonstrate that the proposed framework significantly outperforms expert-designed routes in minimizing makespan and completion time.

## Key Contributions

- Formulated a mixed-integer linear programming model for multi-vibrator routing and activation-time scheduling under time-distance (TD) rule constraints in vibroseis acquisition.
- Developed a two-stage optimization framework combining constrained deterministic annealing (CDA) for workload-balanced clustering and Monte Carlo tree search (MCTS) for localized routing.
- Integrated a TD-aware activation-time scheduling subproblem solver into the MCTS reward function to evaluate candidate routes and guide exploration.
- Demonstrated significant reductions in route length and completion time compared to expert-designed routes on field vibroseis acquisition datasets.

## Archivist Review

Applied strict filtering standards to the candidates. The open question combines two distinct future work items (clustering robustness and learning policies) and lacks a sharp, focused technical bottleneck, so it was rejected. No concepts or datasets were proposed.

### Rejected Candidates
- [open_question] Robust Clustering and Learning Policies (`robust-clustering-and-learning-policies-for-vibrator-routing`) - low_impact: Combines broad future work directions (clustering robustness and learning-based policies) rather than focusing on a single sharp unresolved technical bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2612.38432)
- [PDF](https://arxiv.org/pdf/2612.38432)

