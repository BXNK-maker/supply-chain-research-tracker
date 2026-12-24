---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A two-stage MCTS framework for multi-vibrator routing and activation-time scheduling under TD rule constraints"
description: "This paper investigates the multi-vibrator routing and activation-time scheduling problem in vibroseis acquisition, which features tightly coupled routing decisions and disjunctive temporal constraints. The authors formulate a mixed-integer linear programming model to minimize the makespan and introduce a two-stage optimization framework. The first stage uses constrained deterministic annealing (CDA) for depot-oriented workload-balanced clustering, while the second stage applies Monte Carlo tree search (MCTS) guided by a TD-aware activation-time scheduling subproblem. Experiments on field datasets show that the proposed framework outperforms expert-designed routes in both route length and completion time."
resource: "https://arxiv.org/abs/2612.38432"
tags:
  - "routing-solver"
  - "combinatorial-optimization"
  - "mixed-integer-linear-programming"
timestamp: "2026-12-24T12:11:34Z"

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
processed_at: "2026-12-24T12:11:34Z"
created_at: "2026-12-24T12:11:34Z"
---

# A two-stage MCTS framework for multi-vibrator routing and activation-time scheduling under TD rule constraints

**Authors**: Long Li, Chunxia Zhang, Shangyi Gao, Jiangshe Zhang, Yan Wang, Long Wu
**Date**: 2026-12-23
**Paper ID**: [openalex:2612.38432](https://arxiv.org/abs/2612.38432)

## Summary

This paper investigates the multi-vibrator routing and activation-time scheduling problem in vibroseis acquisition, which features tightly coupled routing decisions and disjunctive temporal constraints. The authors formulate a mixed-integer linear programming model to minimize the makespan and introduce a two-stage optimization framework. The first stage uses constrained deterministic annealing (CDA) for depot-oriented workload-balanced clustering, while the second stage applies Monte Carlo tree search (MCTS) guided by a TD-aware activation-time scheduling subproblem. Experiments on field datasets show that the proposed framework outperforms expert-designed routes in both route length and completion time.

## Key Contributions

- Formulated a mixed-integer linear programming model for the multi-vibrator routing and activation-time scheduling problem under TD rule constraints to minimize makespan.
- Developed a two-stage optimization framework combining constrained deterministic annealing (CDA) for workload-balanced clustering with Monte Carlo tree search (MCTS) for localized routing.
- Integrated a TD-aware activation-time scheduling subproblem into the MCTS reward function to evaluate candidate routes.
- Demonstrated significant reductions in route length and completion time compared to expert-designed routes on field vibroseis acquisition datasets.

## Limitations

The paper evaluates performance on field acquisition datasets but does not discuss scalability limits to extremely large numbers of depots and vibrators beyond the tested scenarios.

## Archivist Review

Applied strict filtering to reject domain-specific routing pipelines and application-local open questions. Neither the proposed framework concept nor the open question meets the high bar for permanent cross-domain knowledge vault inclusion.

### Rejected Candidates
- [concept] Two-Stage MCTS Framework for Vibroseis Routing (`two-stage-mcts-framework-vibroseis-routing`) - paper_local: Application-specific routing and scheduling pipeline tailored to seismic vibroseis acquisition, lacking generalizability beyond this specific problem domain.
- [open_question] Learning-based policies for robust vibrator routing (`learning-based-clustering-routing-vibroseis`) - low_impact: Domain-specific future work proposing learning-based heuristics for vibroseis acquisition rather than a fundamental algorithmic bottleneck applicable across diverse optimization problems.

## Links

- [Abstract](https://arxiv.org/abs/2612.38432)
- [PDF](https://arxiv.org/pdf/2612.38432)

