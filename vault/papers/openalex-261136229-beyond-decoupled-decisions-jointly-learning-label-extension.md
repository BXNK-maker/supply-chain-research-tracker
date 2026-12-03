---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Beyond Decoupled Decisions: Jointly Learning Label Extension and Column Selection in Column Generation for Vehicle Routing"
description: "This paper introduces Coupled-CG, a two-stage offline Q-learning framework that jointly learns label-extension ordering and column selection to accelerate column generation in large-scale vehicle routing problems. By formulating the coupled bottlenecks as sequential decisions within a shared Markov decision process, Coupled-CG uses stage-specific conservative regularization and coupled Bellman updates on pre-collected trajectories. Experiments on CVRPTW benchmarks demonstrate significant reductions in labeling effort and end-to-end solution runtime."
resource: "https://arxiv.org/abs/2611.36229"
tags:
  - "combinatorial-optimization"
  - "reinforcement-learning"
  - "vehicle-routing-problem"
timestamp: "2026-12-03T04:31:46Z"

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
    description: "A two-stage offline Q-learning framework for column generation that jointly optimizes label extension and column selection via coupled Bellman updates."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-03T04:31:46Z"
created_at: "2026-12-03T04:31:46Z"
---

# Beyond Decoupled Decisions: Jointly Learning Label Extension and Column Selection in Column Generation for Vehicle Routing

**Authors**: Hongli Li, Zengxiang Lei, Xinwu Qian, Satish V. Ukkusuri
**Date**: 2026-11-26
**Paper ID**: [openalex:2611.36229](https://arxiv.org/abs/2611.36229)

## Summary

This paper introduces Coupled-CG, a two-stage offline Q-learning framework that jointly learns label-extension ordering and column selection to accelerate column generation in large-scale vehicle routing problems. By formulating the coupled bottlenecks as sequential decisions within a shared Markov decision process, Coupled-CG uses stage-specific conservative regularization and coupled Bellman updates on pre-collected trajectories. Experiments on CVRPTW benchmarks demonstrate significant reductions in labeling effort and end-to-end solution runtime.

## Key Contributions

- Proposes Coupled-CG, a two-stage offline Q-learning framework that jointly optimizes label-extension ordering and column selection in column generation.
- Formulates label-extension ordering and column selection as two sequential decisions within a shared Markov decision process using offline pre-collected trajectories.
- Applies stage-specific conservative regularization and coupled Bellman updates to propagate value across stages and successive CG iterations.
- Achieves substantial reductions in labeling effort and end-to-end runtime on public CVRPTW benchmarks.

## Limitations

Limited to settings where pre-collected CG trajectories are available for offline learning; performance depends on the coverage and quality of the trajectory data.

## Key Concepts

- [[coupled-cg]]: A two-stage offline Q-learning framework for column generation that jointly optimizes label extension and column selection via coupled Bellman updates.

## Archivist Review

Approved Coupled-CG as a distinct concept since it already exists in the vault and represents a well-defined framework. Rejected the open question as low impact/paper-local, and confirmed the rejection of general categories and standard OR methods.

### Approved Concepts
- Coupled-CG: A novel two-stage offline Q-learning framework that jointly learns label-extension ordering and column selection in column generation for vehicle routing.

### Rejected Candidates
- [open_question] Problem Properties for Coupled CG (`cg-problem-properties-coupling-effectiveness`) - low_impact: Too narrow to this specific paper's optimization application without offering a generalizable long-lived research bottleneck.
- [concept] Column Generation (`column-generation`) - not_novel: Standard foundational operations research technique, not a novel ML concept.
- [dataset] CVRPTW Benchmarks (`cvrptw-benchmarks`) - generic: General class of public routing benchmarks rather than a single specific named dataset or corpus.

## Links

- [Abstract](https://arxiv.org/abs/2611.36229)
- [PDF](https://arxiv.org/pdf/2611.36229)

