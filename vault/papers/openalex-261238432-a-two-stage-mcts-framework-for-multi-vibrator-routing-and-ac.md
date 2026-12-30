---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A two-stage MCTS framework for multi-vibrator routing and activation-time scheduling under TD rule constraints"
description: "This paper addresses the multi-vibrator routing and activation-time scheduling problem in vibroseis acquisition, which couples spatial routing with distance-dependent temporal separation constraints. The authors formulate a mixed-integer linear programming model to minimize the makespan and propose a two-stage framework utilizing constrained deterministic annealing (CDA) for problem decomposition and Monte Carlo tree search (MCTS) for localized route construction guided by a TD-aware scheduling subproblem. Experimental results on field datasets show that the proposed approach outperforms expert-designed routes in both route length and completion time."
resource: "https://arxiv.org/abs/2612.38432"
tags:
  - "mixed-integer-linear-programming"
  - "operations-research"
  - "vehicle-routing-problem"
timestamp: "2026-12-30T12:38:03Z"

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
  []
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-30T12:38:03Z"
created_at: "2026-12-30T12:38:03Z"
---

# A two-stage MCTS framework for multi-vibrator routing and activation-time scheduling under TD rule constraints

**Authors**: Long Li, Chunxia Zhang, Shangyi Gao, Jiangshe Zhang, Yan Wang, Long Wu, Long Wu
**Date**: 2026-12-23
**Paper ID**: [openalex:2612.38432](https://arxiv.org/abs/2612.38432)

## Summary

This paper addresses the multi-vibrator routing and activation-time scheduling problem in vibroseis acquisition, which couples spatial routing with distance-dependent temporal separation constraints. The authors formulate a mixed-integer linear programming model to minimize the makespan and propose a two-stage framework utilizing constrained deterministic annealing (CDA) for problem decomposition and Monte Carlo tree search (MCTS) for localized route construction guided by a TD-aware scheduling subproblem. Experimental results on field datasets show that the proposed approach outperforms expert-designed routes in both route length and completion time.

## Key Contributions

- Formulated a mixed-integer linear programming model for multi-vibrator routing and activation-time scheduling under distance-dependent temporal separation constraints in vibroseis acquisition.
- Developed a two-stage optimization framework combining constrained deterministic annealing (CDA) for workload-balanced clustering with Monte Carlo tree search (MCTS) for localized route construction.
- Demonstrated significant reductions in route length and completion time on field vibroseis acquisition datasets compared to expert-designed routes.

## Archivist Review

No concepts, datasets, or open questions met the stringent standards for vault inclusion. The proposed open question is highly domain-specific to vibroseis seismic acquisition routing, lacking broader reusability across machine learning or general combinatorial optimization domains.

### Rejected Candidates
- [open_question] Learning-Based Policies and Robust Clustering (`learning-based-policies-and-robust-clustering-for-vibrator-routing`) - not_reusable: The question is overly domain-specific to seismic vibroseis acquisition routing rather than representing a broad, reusable machine learning or combinatorial optimization research bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2612.38432)
- [PDF](https://arxiv.org/pdf/2612.38432)

