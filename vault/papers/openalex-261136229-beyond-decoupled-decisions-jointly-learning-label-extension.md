---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Beyond Decoupled Decisions: Jointly Learning Label Extension and Column Selection in Column Generation for Vehicle Routing"
description: "This paper introduces Coupled-CG, a two-stage offline Q-learning framework that jointly optimizes label-extension ordering and column selection to accelerate column generation for vehicle routing problems. By formulating both decisions within a shared Markov decision process using pre-collected CG trajectories, the method avoids expensive online learning while significantly reducing labeling effort and end-to-end runtime on public CVRPTW benchmarks."
resource: "https://arxiv.org/abs/2611.36229"
tags:
  - "vehicle-routing-problem"
  - "combinatorial-optimization"
  - "reinforcement-learning"
timestamp: "2026-12-06T14:09:35Z"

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
    description: "A two-stage offline Q-learning framework for column generation that jointly optimizes label-extension ordering and column selection."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-06T14:09:35Z"
created_at: "2026-12-06T14:09:35Z"
---

# Beyond Decoupled Decisions: Jointly Learning Label Extension and Column Selection in Column Generation for Vehicle Routing

**Authors**: Hongli Li, Zengxiang Lei, Xinwu Qian, Satish V. Ukkusuri
**Date**: 2026-11-26
**Paper ID**: [openalex:2611.36229](https://arxiv.org/abs/2611.36229)

## Summary

This paper introduces Coupled-CG, a two-stage offline Q-learning framework that jointly optimizes label-extension ordering and column selection to accelerate column generation for vehicle routing problems. By formulating both decisions within a shared Markov decision process using pre-collected CG trajectories, the method avoids expensive online learning while significantly reducing labeling effort and end-to-end runtime on public CVRPTW benchmarks.

## Key Contributions

- Proposes Coupled-CG, a two-stage offline Q-learning framework with stage-specific conservative regularization for column generation.
- Jointly learns label-extension ordering and relation-conditioned marginal column selection within a shared Markov decision process.
- Employs coupled Bellman updates to propagate value across both decision stages and successive column generation iterations using pre-collected trajectories.
- Demonstrates substantial reductions in labeling effort and end-to-end column generation runtime on public CVRPTW benchmarks.

## Key Concepts

- [[coupled-cg]]: A two-stage offline Q-learning framework for column generation that jointly optimizes label-extension ordering and column selection.

## Archivist Review

Approved the primary overarching mechanism 'Coupled-CG' which already exists in the vault. Rejected the open question as it is overly tied to instance-level evaluations of this specific framework rather than standing as a broad general bottleneck.

### Approved Concepts
- Coupled-CG: It introduces a novel two-stage offline Q-learning framework that jointly learns label extension ordering and column selection in column generation.

### Rejected Candidates
- [open_question] Problem Property Evaluation for Coupled CG (`problem-property-evaluation-coupled-cg`) - low_impact: The open question is somewhat paper-local and speculative about specific problem properties rather than representing a broad foundational bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2611.36229)
- [PDF](https://arxiv.org/pdf/2611.36229)

