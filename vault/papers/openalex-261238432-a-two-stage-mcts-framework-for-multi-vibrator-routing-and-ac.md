---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A two-stage MCTS framework for multi-vibrator routing and activation-time scheduling under TD rule constraints"
description: "This paper studies the multi-vibrator routing and activation-time scheduling problem in vibroseis acquisition, formulating it as a mixed-integer linear programming model to minimize the makespan under temporal distance (TD) constraints. To tackle large-scale instances, the authors propose a two-stage optimization framework: first using a constrained deterministic annealing algorithm to form workload-balanced clusters, and second employing Monte Carlo tree search guided by a TD-aware scheduling reward function to construct routes. Experiments on field datasets show that the framework outperforms expert-designed routes in both route length and completion time."
resource: "https://arxiv.org/abs/2612.38432"
tags:
  - "operations-research"
  - "vehicle-routing-problem"
  - "mixed-integer-linear-programming"
  - "logistics"
timestamp: "2027-01-01T13:24:38Z"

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
processed_at: "2027-01-01T13:24:38Z"
created_at: "2027-01-01T13:24:38Z"
---

# A two-stage MCTS framework for multi-vibrator routing and activation-time scheduling under TD rule constraints

**Authors**: Long Li, Chunxia Zhang, Shangyi Gao, Jiangshe Zhang, Yan Wang, Long Wu
**Date**: 2026-12-23
**Paper ID**: [openalex:2612.38432](https://arxiv.org/abs/2612.38432)

## Summary

This paper studies the multi-vibrator routing and activation-time scheduling problem in vibroseis acquisition, formulating it as a mixed-integer linear programming model to minimize the makespan under temporal distance (TD) constraints. To tackle large-scale instances, the authors propose a two-stage optimization framework: first using a constrained deterministic annealing algorithm to form workload-balanced clusters, and second employing Monte Carlo tree search guided by a TD-aware scheduling reward function to construct routes. Experiments on field datasets show that the framework outperforms expert-designed routes in both route length and completion time.

## Key Contributions

- Formulated a mixed-integer linear programming model for the multi-vibrator routing and activation-time scheduling problem under TD rule constraints to minimize makespan.
- Developed a two-stage optimization framework combining a constrained deterministic annealing (CDA) algorithm for workload-balanced clustering with Monte Carlo tree search (MCTS) for localized route construction.
- Integrated a TD-aware activation-time scheduling subproblem into the MCTS reward function to evaluate candidate routes.
- Demonstrated via field vibroseis acquisition datasets that the framework significantly reduces route length and completion time compared to expert-designed routes.

## Archivist Review

Applied strict standards of generalizability and long-term reusability for the ML vault. Both candidates are highly domain-specific to seismic vibroseis acquisition routing rather than representing broadly reusable concepts or open research questions for the wider community.

### Rejected Candidates
- [concept] Two-stage MCTS framework for multi-vibrator routing (`two-stage-mcts-framework-for-multi-vibrator-routing`) - paper_local: This concept is overly domain-specific to vibroseis seismic data acquisition and lacks broad reusability across general machine learning or operations research domains.
- [open_question] Learning-Based Policies for Vibrator Routing (`learning-based-policies-for-vibrator-routing`) - paper_local: This open question is framed specifically around vibrator routing applications rather than representing a general, reusable bottleneck in routing or reinforcement learning.

## Links

- [Abstract](https://arxiv.org/abs/2612.38432)
- [PDF](https://arxiv.org/pdf/2612.38432)

