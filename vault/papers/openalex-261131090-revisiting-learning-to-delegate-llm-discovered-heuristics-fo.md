---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Revisiting Learning to Delegate: LLM Discovered Heuristics for Large-Scale Vehicle Routing"
description: "This paper introduces an automatic heuristic design framework where large language models autonomously discover and refine heuristics for subproblem selection in large-scale capacitated vehicle routing problems. By directly generating generalizable and interpretable heuristics rather than training task-specific neural networks, the proposed approach achieves robust out-of-distribution performance on large-scale instances."
resource: "https://arxiv.org/abs/2611.31090"
tags:
  - "vehicle-routing-problem"
  - "combinatorial-optimization"
  - "interpretable-machine-learning"
  - "machine-learning"
timestamp: "2026-12-05T13:57:26Z"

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
  - name: "autoseco"
    description: "An iterative optimization framework where large language models autonomously discover and refine interpretable heuristics for subproblem selection in combinatorial optimization."
datasets:
  []
open_questions:
  - name: "validation-panel-design-for-ahd"
    description: "Future work needs to investigate how validation panel composition affects the selection of generated heuristic programs, exploring whether multi-domain or cross-distribution validation panels can better predict out-of-distribution performance and transferability across varying instance sizes, instance layouts, and repair solvers."
skill: "GeneralMLSkill"
processed_at: "2026-12-05T13:57:26Z"
created_at: "2026-12-05T13:57:26Z"
---

# Revisiting Learning to Delegate: LLM Discovered Heuristics for Large-Scale Vehicle Routing

**Authors**: Zhengyang Wang, Renfei Tan, Shuze Liu, David Simchi‐Levi
**Date**: 2026-11-23
**Paper ID**: [openalex:2611.31090](https://arxiv.org/abs/2611.31090)

## Summary

This paper introduces an automatic heuristic design framework where large language models autonomously discover and refine heuristics for subproblem selection in large-scale capacitated vehicle routing problems. By directly generating generalizable and interpretable heuristics rather than training task-specific neural networks, the proposed approach achieves robust out-of-distribution performance on large-scale instances.

## Key Contributions

- Proposes an automatic heuristic design (AHD) framework using large language models to autonomously refine subproblem selection heuristics for large-scale capacitated vehicle routing problems.
- Replaces task-specific neural network selection policies with generalizable, interpretable LLM-generated heuristics that directly construct subproblems.
- Demonstrates comparable in-distribution performance and superior out-of-distribution performance on large-scale vehicle routing instances compared to prior neural network-based policies.

## Open Questions & Future Work

- [[validation-panel-design-for-ahd]]

## Key Concepts

- [[autoseco]]: An iterative optimization framework where large language models autonomously discover and refine interpretable heuristics for subproblem selection in combinatorial optimization.

## Archivist Review

Approved the overarching concept 'Automatic Heuristic Design' using its canonical vault slug (autoseco) and the specific open question regarding validation panel design for heuristic search. No dataset candidates were provided or warranted.

### Approved Concepts
- Automatic Heuristic Design: Central framework introduced in the paper to leverage LLMs for discovering generalizable combinatorial optimization heuristics.

### Approved Open Questions
- Validation Panel Design for Automated Heuristic Design: Understanding validation panel design is critical for automated algorithm discovery frameworks (AHD) to ensure that selected heuristic programs generalize robustly to unseen problem distributions without overfitting to specific validation instances.

## Links

- [Abstract](https://arxiv.org/abs/2611.31090)
- [PDF](https://arxiv.org/pdf/2611.31090)

