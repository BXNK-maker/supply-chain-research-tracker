---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Beyond Decoupled Decisions: Jointly Learning Label Extension and Column Selection in Column Generation for Vehicle Routing"
description: "Column generation efficiency in vehicle routing is often bottlenecked by the coupled tasks of labeling-based pricing and column selection. This paper proposes Coupled-CG, a two-stage offline Q-learning framework that jointly optimizes label-extension ordering and column selection using pre-collected CG trajectories. By employing stage-specific conservative regularization and coupled Bellman updates, the method substantially reduces labeling effort and overall end-to-end runtime on public CVRPTW benchmarks."
resource: "https://arxiv.org/abs/2611.36229"
tags:
  - "combinatorial-optimization"
  - "reinforcement-learning"
  - "vehicle-routing-problem"
  - "time-series"
timestamp: "2026-12-08T16:14:18Z"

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
    description: "A two-stage offline Q-learning framework that jointly learns label extension ordering and column selection for column generation in routing problems."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-08T16:14:18Z"
created_at: "2026-12-08T16:14:18Z"
---

# Beyond Decoupled Decisions: Jointly Learning Label Extension and Column Selection in Column Generation for Vehicle Routing

**Authors**: Hongli Li, Zengxiang Lei, Xinwu Qian, Satish V. Ukkusuri
**Date**: 2026-11-26
**Paper ID**: [openalex:2611.36229](https://arxiv.org/abs/2611.36229)

## Summary

Column generation efficiency in vehicle routing is often bottlenecked by the coupled tasks of labeling-based pricing and column selection. This paper proposes Coupled-CG, a two-stage offline Q-learning framework that jointly optimizes label-extension ordering and column selection using pre-collected CG trajectories. By employing stage-specific conservative regularization and coupled Bellman updates, the method substantially reduces labeling effort and overall end-to-end runtime on public CVRPTW benchmarks.

## Key Contributions

- Proposes Coupled-CG, a two-stage offline Q-learning framework that jointly learns label-extension ordering and column selection for column generation in vehicle routing.
- Introduces stage-specific conservative regularization and coupled Bellman updates that propagate value across pricing and master problem stages as well as successive CG iterations.
- Demonstrates substantial reductions in labeling effort and end-to-end column generation runtime on public CVRPTW benchmarks.

## Key Concepts

- [[coupled-cg]]: A two-stage offline Q-learning framework that jointly learns label extension ordering and column selection for column generation in routing problems.

## Archivist Review

Approved the central methodological contribution 'Coupled-CG' as it is already present in the vault and represents a distinct, reusable framework for accelerating column generation via offline reinforcement learning. No other candidates were provided or warranted.

### Approved Concepts
- Coupled-CG: Coupled-CG is the central methodological framework introduced in the paper, jointly optimizing label-extension ordering and column selection in column generation via offline Q-learning.

## Links

- [Abstract](https://arxiv.org/abs/2611.36229)
- [PDF](https://arxiv.org/pdf/2611.36229)

