---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Revisiting Learning to Delegate: LLM Discovered Heuristics for Large-Scale Vehicle Routing"
description: "This paper proposes an automatic heuristic design framework where large language models autonomously discover and refine heuristics for selecting subproblems in large-scale capacitated vehicle routing problems. Rather than training task-specific neural networks to select among pre-constructed subproblems, the approach discovers generalizable and interpretable heuristics that directly construct subproblems for downstream solvers. Experiments demonstrate that the proposed method maintains strong in-distribution performance while outperforming traditional neural network-based policies on out-of-distribution large-scale instances."
resource: "https://arxiv.org/abs/2611.31090"
tags:
  - "combinatorial-optimization"
  - "vehicle-routing-problem"
  - "interpretable-machine-learning"
timestamp: "2026-12-06T14:07:22Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Zhengyang Wang"
  - literal: "Renfei Tan"
  - literal: "Shuze Liu"
  - literal: "David Simchi‐Levi"
issued:
  date-parts:
    - [2026, 11, 23]

# Domain-specific custom fields
paper_id: "2611.31090"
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
processed_at: "2026-12-06T14:07:22Z"
created_at: "2026-12-06T14:07:22Z"
---

# Revisiting Learning to Delegate: LLM Discovered Heuristics for Large-Scale Vehicle Routing

**Authors**: Zhengyang Wang, Renfei Tan, Shuze Liu, David Simchi‐Levi
**Date**: 2026-11-23
**Paper ID**: [openalex:2611.31090](https://arxiv.org/abs/2611.31090)

## Summary

This paper proposes an automatic heuristic design framework where large language models autonomously discover and refine heuristics for selecting subproblems in large-scale capacitated vehicle routing problems. Rather than training task-specific neural networks to select among pre-constructed subproblems, the approach discovers generalizable and interpretable heuristics that directly construct subproblems for downstream solvers. Experiments demonstrate that the proposed method maintains strong in-distribution performance while outperforming traditional neural network-based policies on out-of-distribution large-scale instances.

## Key Contributions

- Proposed automatic heuristic design (AHD) framework using large language models to autonomously discover subproblem selection heuristics for large-scale vehicle routing problems.
- Discovered generalizable, interpretable LLM-generated heuristics that directly construct subproblems for routing optimization.
- Demonstrated comparable in-distribution performance and superior out-of-distribution generalization on large-scale vehicle routing instances compared to neural network-based delegation policies.

## Archivist Review

The paper proposes an automatic heuristic design framework using LLMs for vehicle routing, but the candidate open question regarding cross-distribution validation is standard empirical evaluation rather than a fundamental conceptual bottleneck. Therefore, no standalone vault notes are approved.

### Rejected Candidates
- [open_question] Cross-Distribution Validation for AHD (`cross-distribution-validation-ahd`) - low_impact: This is a routine call for broader testing across validation panels, which falls under standard empirical evaluation rather than a fundamental open theoretical or technical bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2611.31090)
- [PDF](https://arxiv.org/pdf/2611.31090)

