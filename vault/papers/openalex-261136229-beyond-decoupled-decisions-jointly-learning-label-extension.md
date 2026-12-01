---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Beyond Decoupled Decisions: Jointly Learning Label Extension and Column Selection in Column Generation for Vehicle Routing"
description: "This paper introduces Coupled-CG, a two-stage offline Q-learning framework that jointly optimizes label-extension ordering and column selection to accelerate column generation in vehicle routing problems. By formulating these tasks within a shared Markov decision process using offline pre-collected trajectories, the method avoids expensive online training and uses coupled Bellman updates with conservative regularization. Experiments on public CVRPTW benchmarks show significant reductions in labeling effort and overall end-to-end runtime."
resource: "https://arxiv.org/abs/2611.36229"
tags:
  - "combinatorial-optimization"
  - "reinforcement-learning"
  - "vehicle-routing-problem"
timestamp: "2026-12-01T23:24:14Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Hongli Li"
  - literal: "Zengxiang Lei"
  - literal: "Xinwu Qian"
  - literal: "Satish V. Ukkusuri"
issued:
  date-parts:
    - [2026, 11, 26]

# Domain-specific custom fields
paper_id: "2611.36229"
paper_source: "openalex"
architectures:
  []
concepts:
  - name: "coupled-cg"
    description: "A two-stage offline Q-learning framework that jointly learns label extension ordering and column selection in column generation for vehicle routing."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-01T23:24:14Z"
created_at: "2026-12-01T23:24:14Z"
---

# Beyond Decoupled Decisions: Jointly Learning Label Extension and Column Selection in Column Generation for Vehicle Routing

**Authors**: Hongli Li, Zengxiang Lei, Xinwu Qian, Satish V. Ukkusuri
**Date**: 2026-11-26
**Paper ID**: [openalex:2611.36229](https://arxiv.org/abs/2611.36229)

## Summary

This paper introduces Coupled-CG, a two-stage offline Q-learning framework that jointly optimizes label-extension ordering and column selection to accelerate column generation in vehicle routing problems. By formulating these tasks within a shared Markov decision process using offline pre-collected trajectories, the method avoids expensive online training and uses coupled Bellman updates with conservative regularization. Experiments on public CVRPTW benchmarks show significant reductions in labeling effort and overall end-to-end runtime.

## Key Contributions

- Proposes Coupled-CG, a two-stage offline Q-learning framework that jointly learns label-extension ordering and column selection within column generation for vehicle routing.
- Implements stage-specific conservative regularization combining support-aware value learning and relation-conditioned marginal column selection.
- Uses coupled Bellman updates to propagate value across both stages and successive column generation iterations without online training.
- Achieves substantial reductions in labeling effort and end-to-end column generation runtime on public CVRPTW benchmarks.

## Key Concepts

- [[coupled-cg]]: A two-stage offline Q-learning framework that jointly learns label extension ordering and column selection in column generation for vehicle routing.

## Archivist Review

Approved the overarching framework 'Coupled-CG' as a distinct and reusable technique for accelerating column generation via two-stage offline Q-learning and conservative regularization. No other concepts or open questions met the strict criteria for standalone archival.

### Approved Concepts
- Coupled-CG: Introduces a novel offline Q-learning framework that jointly learns label extension ordering and column selection in column generation for vehicle routing, overcoming traditional decoupled bottlenecks.

## Links

- [Abstract](https://arxiv.org/abs/2611.36229)
- [PDF](https://arxiv.org/pdf/2611.36229)

