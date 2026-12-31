---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A two-stage MCTS framework for multi-vibrator routing and activation-time scheduling under TD rule constraints"
description: "This paper investigates the multi-vibrator routing and activation-time scheduling problem in vibroseis acquisition, formulating it as a mixed-integer linear programming model to minimize makespan under spatial-temporal disjunctive constraints. To solve large-scale scenarios efficiently, the authors propose a two-stage framework: a constrained deterministic annealing algorithm for workload-balanced clustering, followed by a Monte Carlo tree search procedure that incorporates a TD-aware scheduling subproblem into its reward function. Evaluations on field vibroseis acquisition datasets show that the framework outperforms expert-designed routes in both route length and completion time."
resource: "https://arxiv.org/abs/2612.38432"
tags:
  - "mixed-integer-linear-programming"
  - "operations-research"
  - "vehicle-routing-problem"
timestamp: "2026-12-31T12:55:10Z"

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
processed_at: "2026-12-31T12:55:10Z"
created_at: "2026-12-31T12:55:10Z"
---

# A two-stage MCTS framework for multi-vibrator routing and activation-time scheduling under TD rule constraints

**Authors**: Long Li, Chunxia Zhang, Shangyi Gao, Jiangshe Zhang, Yan Wang, Long Wu
**Date**: 2026-12-23
**Paper ID**: [openalex:2612.38432](https://arxiv.org/abs/2612.38432)

## Summary

This paper investigates the multi-vibrator routing and activation-time scheduling problem in vibroseis acquisition, formulating it as a mixed-integer linear programming model to minimize makespan under spatial-temporal disjunctive constraints. To solve large-scale scenarios efficiently, the authors propose a two-stage framework: a constrained deterministic annealing algorithm for workload-balanced clustering, followed by a Monte Carlo tree search procedure that incorporates a TD-aware scheduling subproblem into its reward function. Evaluations on field vibroseis acquisition datasets show that the framework outperforms expert-designed routes in both route length and completion time.

## Key Contributions

- Formulated a mixed-integer linear programming model for the multi-vibrator routing and activation-time scheduling problem under TD rule constraints to minimize makespan.
- Developed a two-stage optimization framework combining constrained deterministic annealing (CDA) for workload-balanced clustering and Monte Carlo tree search (MCTS) for localized routing.
- Integrated a TD-aware activation-time scheduling subproblem within the MCTS reward function to evaluate candidate routes.
- Demonstrated significant reductions in route length and completion time compared to expert-designed routes on field vibroseis acquisition datasets.

## Archivist Review

Applied rigorous standards to evaluate the paper's candidates. The open question regarding vibrator routing is domain-specific to seismic acquisition and lacks broad generalizability across machine learning or operations research. No concepts or datasets were provided or qualified for standalone vault notes.

### Rejected Candidates
- [open_question] Learning-based policies for vibrator routing (`learning-based-policies-for-vibrator-routing`) - low_impact: This open question focuses on a highly specialized application domain (vibrator routing in seismic acquisition) rather than a broadly generalizable algorithmic bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2612.38432)
- [PDF](https://arxiv.org/pdf/2612.38432)

