---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A two-stage MCTS framework for multi-vibrator routing and activation-time scheduling under TD rule constraints"
description: "This paper investigates the multi-vibrator routing and activation-time scheduling problem in vibroseis acquisition, formulating it as a mixed-integer linear programming model to minimize the makespan under spatial-temporal TD rule constraints. To tackle large-scale instances, the authors propose a two-stage optimization framework using a constrained deterministic annealing algorithm for workload-balanced clustering and Monte Carlo tree search combined with a TD-aware scheduling subproblem for route construction. Experiments on field datasets demonstrate that the proposed framework substantially outperforms expert-designed routes in both route length and completion time."
resource: "https://arxiv.org/abs/2612.38432"
tags:
  - "routing-solver"
  - "mixed-integer-linear-programming"
  - "vehicle-routing-problem"
  - "stochastic-demands"
timestamp: "2026-12-28T13:59:53Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Long Li"
  - literal: "Chunxia Zhang"
  - literal: "Shangyi Gao"
  - literal: "Jiangshe Zhang"
  - literal: "Yan Wang"
  - literal: "Long Wu"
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
    description: "A deterministic annealing algorithm used for workload-balanced clustering in multi-vibrator routing."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-28T13:59:53Z"
created_at: "2026-12-28T13:59:53Z"
---

# A two-stage MCTS framework for multi-vibrator routing and activation-time scheduling under TD rule constraints

**Authors**: Long Li, Chunxia Zhang, Shangyi Gao, Jiangshe Zhang, Yan Wang, Long Wu, Long Wu
**Date**: 2026-12-23
**Paper ID**: [openalex:2612.38432](https://arxiv.org/abs/2612.38432)

## Summary

This paper investigates the multi-vibrator routing and activation-time scheduling problem in vibroseis acquisition, formulating it as a mixed-integer linear programming model to minimize the makespan under spatial-temporal TD rule constraints. To tackle large-scale instances, the authors propose a two-stage optimization framework using a constrained deterministic annealing algorithm for workload-balanced clustering and Monte Carlo tree search combined with a TD-aware scheduling subproblem for route construction. Experiments on field datasets demonstrate that the proposed framework substantially outperforms expert-designed routes in both route length and completion time.

## Key Contributions

- Formulates a mixed-integer linear programming model for the multi-vibrator routing and activation-time scheduling problem under TD rule constraints to minimize makespan.
- Develops a two-stage optimization framework combining constrained deterministic annealing (CDA) for workload-balanced clustering and Monte Carlo tree search (MCTS) for route construction.
- Introduces a TD-aware activation-time scheduling subproblem integrated into the MCTS reward function to guide route exploration under spatial-temporal constraints.
- Demonstrates significant reductions in route length and completion time on field vibroseis acquisition datasets compared to expert-designed routes.

## Limitations

Scalability in extremely large-scale seismic survey operations requires further investigation under dynamic field constraints.

## Key Concepts

- [[constrained-deterministic-annealing]]: A deterministic annealing algorithm used for workload-balanced clustering in multi-vibrator routing.

## Archivist Review

Applied strict selectivity standards: Constrained Deterministic Annealing is approved as it is already present in the vault as a standalone concept. All other candidates were rejected as domain-specific subcomponents or routine future work suggestions.

### Approved Concepts
- Constrained Deterministic Annealing: Provides a novel clustering mechanism for decomposing coupled routing and scheduling problems in vibroseis acquisition.

### Rejected Candidates
- [concept] TD-Aware Activation-Time Scheduling (`td-aware-activation-time-scheduling`) - paper_local: This is a paper-local scheduling subproblem evaluation tailored specifically to vibroseis TD rule constraints rather than a widely reusable general ML concept.
- [open_question] Robustness under Irregular Layouts (`clustering-robustness-irregular-layouts`) - paper_local: Too specific to the spatial layout variations of vibroseis acquisition clustering rather than a broad foundational open problem.
- [open_question] Learning-Based Dynamic Route Generation (`learning-based-policies-dynamic-scenarios`) - not_novel: A standard future work suggestion to apply neural heuristics to combinatorial solvers, already covered by broader learning-to-optimize directions.

## Links

- [Abstract](https://arxiv.org/abs/2612.38432)
- [PDF](https://arxiv.org/pdf/2612.38432)

