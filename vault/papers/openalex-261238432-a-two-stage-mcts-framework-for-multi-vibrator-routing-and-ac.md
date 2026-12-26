---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A two-stage MCTS framework for multi-vibrator routing and activation-time scheduling under TD rule constraints"
description: "This paper investigates the multi-vibrator routing and activation-time scheduling problem in vibroseis acquisition, formulating it as a mixed-integer linear programming model to minimize the makespan under TD rule constraints. To handle large-scale scenarios, the authors propose a two-stage framework: a constrained deterministic annealing algorithm decomposes the problem into workload-balanced clusters, while Monte Carlo tree search constructs localized routes guided by a TD-aware scheduling reward function. Experiments on field datasets demonstrate that the framework outperforms expert-designed routes in both route length and completion time."
resource: "https://arxiv.org/abs/2612.38432"
tags:
  - "vehicle-routing-problem"
  - "mixed-integer-linear-programming"
timestamp: "2026-12-26T11:28:33Z"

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
processed_at: "2026-12-26T11:28:33Z"
created_at: "2026-12-26T11:28:33Z"
---

# A two-stage MCTS framework for multi-vibrator routing and activation-time scheduling under TD rule constraints

**Authors**: Long Li, Chunxia Zhang, Shangyi Gao, Jiangshe Zhang, Yan Wang, Long Wu
**Date**: 2026-12-23
**Paper ID**: [openalex:2612.38432](https://arxiv.org/abs/2612.38432)

## Summary

This paper investigates the multi-vibrator routing and activation-time scheduling problem in vibroseis acquisition, formulating it as a mixed-integer linear programming model to minimize the makespan under TD rule constraints. To handle large-scale scenarios, the authors propose a two-stage framework: a constrained deterministic annealing algorithm decomposes the problem into workload-balanced clusters, while Monte Carlo tree search constructs localized routes guided by a TD-aware scheduling reward function. Experiments on field datasets demonstrate that the framework outperforms expert-designed routes in both route length and completion time.

## Key Contributions

- Formulated a mixed-integer linear programming model for multi-vibrator routing and activation-time scheduling under TD rule constraints to minimize makespan.
- Developed a two-stage optimization framework combining constrained deterministic annealing (CDA) for depot-oriented clustering and Monte Carlo tree search (MCTS) for localized routing.
- Integrated a TD-aware activation-time scheduling subproblem into the MCTS reward function to evaluate candidate routes and guide exploration.
- Demonstrated significant reductions in route length and completion time compared to expert-designed routes on field vibroseis acquisition datasets.

## Archivist Review

The paper investigates a highly domain-specific routing and scheduling problem in vibroseis acquisition. Since the candidates are limited to a single application-specific open question about multi-vibrator routing, it does not meet the vault's threshold for generalizable machine learning methodology or high-impact open problems.

### Rejected Candidates
- [open_question] Learning-Based Multi-Vibrator Routing Scheduling (`learning-based-multivibrator-routing-scheduling`) - low_impact: Too domain-specific to seismic vibroseis acquisition operations and does not represent a general ML methodological bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2612.38432)
- [PDF](https://arxiv.org/pdf/2612.38432)

