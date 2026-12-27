---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A two-stage MCTS framework for multi-vibrator routing and activation-time scheduling under TD rule constraints"
description: "This paper studies the multi-vibrator routing and activation-time scheduling problem in vibroseis acquisition, formulating it as a mixed-integer linear programming model to minimize the makespan. To address large-scale computational complexity, the authors propose a two-stage framework utilizing constrained deterministic annealing (CDA) for workload-balanced clustering in the first stage and Monte Carlo tree search (MCTS) combined with a TD-aware scheduling subproblem in the second stage. Experiments on field vibroseis acquisition datasets show that the framework outperforms expert-designed routes in both completion time and route length."
resource: "https://arxiv.org/abs/2612.38432"
tags:
  - "vehicle-routing-problem"
  - "mixed-integer-linear-programming"
  - "routing-solver"
  - "logistics"
timestamp: "2026-12-27T11:35:37Z"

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
  - name: "constrained-deterministic-annealing"
    description: "An annealing-based clustering algorithm used to decompose routing problems into depot-oriented and workload-balanced clusters."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-27T11:35:37Z"
created_at: "2026-12-27T11:35:37Z"
---

# A two-stage MCTS framework for multi-vibrator routing and activation-time scheduling under TD rule constraints

**Authors**: Long Li, Chunxia Zhang, Shangyi Gao, Jiangshe Zhang, Yan Wang, Long Wu
**Date**: 2026-12-23
**Paper ID**: [openalex:2612.38432](https://arxiv.org/abs/2612.38432)

## Summary

This paper studies the multi-vibrator routing and activation-time scheduling problem in vibroseis acquisition, formulating it as a mixed-integer linear programming model to minimize the makespan. To address large-scale computational complexity, the authors propose a two-stage framework utilizing constrained deterministic annealing (CDA) for workload-balanced clustering in the first stage and Monte Carlo tree search (MCTS) combined with a TD-aware scheduling subproblem in the second stage. Experiments on field vibroseis acquisition datasets show that the framework outperforms expert-designed routes in both completion time and route length.

## Key Contributions

- Formulated a mixed-integer linear programming (MILP) model for the multi-vibrator routing and activation-time scheduling problem to minimize makespan under TD rule constraints.
- Developed a two-stage optimization framework combining constrained deterministic annealing (CDA) for workload-balanced clustering and Monte Carlo tree search (MCTS) for localized route construction.
- Integrated a TD-aware activation-time scheduling subproblem within the MCTS reward function to guide route exploration effectively.
- Demonstrated significant reductions in route length and completion time compared to expert-designed routes on field vibroseis acquisition datasets.

## Limitations

Large-scale scenarios require specialized decomposition and search strategies, and performance depends on the tuning of the two-stage framework.

## Key Concepts

- [[constrained-deterministic-annealing]]: An annealing-based clustering algorithm used to decompose routing problems into depot-oriented and workload-balanced clusters.

## Archivist Review

Applied strict standards for the knowledge vault: approved the core algorithmic concept of Constrained Deterministic Annealing for workload-balanced clustering in routing, while rejecting the open question as a routine request for learning-based heuristic variants without novel structural problem statements. No specific named public datasets were mentioned.

### Approved Concepts
- Constrained Deterministic Annealing: Serves as the clustering backbone in the first stage of the two-stage MCTS framework to decompose the multi-vibrator routing problem.

### Rejected Candidates
- [open_question] Learning-Based Policies for Routing (`learning-based-policies-vibrator-routing`) - not_novel: This is a routine future work suggestion proposing to apply neural models or reinforcement learning to accelerate local route generation, which lacks specific methodological constraints or novel problem formulations.

## Links

- [Abstract](https://arxiv.org/abs/2612.38432)
- [PDF](https://arxiv.org/pdf/2612.38432)

