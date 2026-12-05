---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Beyond Decoupled Decisions: Jointly Learning Label Extension and Column Selection in Column Generation for Vehicle Routing"
description: "Column generation for large-scale vehicle routing is bottlenecked by redundant candidate columns from labeling-based pricing problems. This paper proposes Coupled-CG, a two-stage offline Q-learning framework that jointly learns label-extension ordering and column selection using pre-collected CG trajectories. By leveraging coupled Bellman updates and stage-specific conservative regularization, Coupled-CG significantly reduces labeling effort and end-to-end runtime on CVRPTW benchmarks without requiring online CG training."
resource: "https://arxiv.org/abs/2611.36229"
tags:
  - "combinatorial-optimization"
  - "reinforcement-learning"
  - "vehicle-routing-problem"
timestamp: "2026-12-05T13:57:31Z"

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
processed_at: "2026-12-05T13:57:31Z"
created_at: "2026-12-05T13:57:31Z"
---

# Beyond Decoupled Decisions: Jointly Learning Label Extension and Column Selection in Column Generation for Vehicle Routing

**Authors**: Hongli Li, Zengxiang Lei, Xinwu Qian, Satish V. Ukkusuri
**Date**: 2026-11-26
**Paper ID**: [openalex:2611.36229](https://arxiv.org/abs/2611.36229)

## Summary

Column generation for large-scale vehicle routing is bottlenecked by redundant candidate columns from labeling-based pricing problems. This paper proposes Coupled-CG, a two-stage offline Q-learning framework that jointly learns label-extension ordering and column selection using pre-collected CG trajectories. By leveraging coupled Bellman updates and stage-specific conservative regularization, Coupled-CG significantly reduces labeling effort and end-to-end runtime on CVRPTW benchmarks without requiring online CG training.

## Key Contributions

- Proposes Coupled-CG, a two-stage offline Q-learning framework that jointly learns label-extension ordering and column selection in column generation.
- Formulates label-extension ordering and column selection as sequential decisions within a shared Markov decision process using pre-collected CG trajectories.
- Employs stage-specific conservative regularization, support-aware value learning, and coupled Bellman updates across CG iterations.
- Demonstrates substantial reductions in labeling effort and end-to-end CG runtime on public CVRPTW benchmarks.

## Key Concepts

- [[coupled-cg]]: A two-stage offline Q-learning framework that jointly learns label extension ordering and column selection in column generation for vehicle routing.

## Archivist Review

Approved the core concept 'coupled-cg' which already exists in the vault. The open question was rejected as being overly specific to the paper's framework extension rather than a universal field-wide bottleneck. No datasets met the criteria.

### Approved Concepts
- Coupled-CG: Introduces a novel reinforcement learning framework that jointly models label-extension ordering and column selection in column generation via coupled Bellman updates and offline Q-learning.

### Rejected Candidates
- [open_question] Systematic Evaluation in Branch-and-Price (`systematic-evaluation-branch-and-price-coupled-cg`) - paper_local: The open question focuses heavily on specific framework extensions (branch-and-price integration for Coupled-CG) rather than a general open bottleneck across the field.

## Links

- [Abstract](https://arxiv.org/abs/2611.36229)
- [PDF](https://arxiv.org/pdf/2611.36229)

