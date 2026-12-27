---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Towards Foundation Search Models for Routing Problems: A Constraint-Handling Perspective"
description: "This paper proposes a constraint-handling framework to overcome the limitations of Learning-to-Search (L2S) in multi-task vehicle routing problems, introducing an adaptive near-feasible region, a granular remove-and-reinsert operator, and active constraint-impact awareness. These components enable MT-L2S, the first L2S-based multi-task solver, which consistently outperforms state-of-the-art classical and neural baselines across 16 diverse VRP variants."
resource: "https://arxiv.org/abs/2612.33022"
tags:
  - "combinatorial-optimization"
  - "vehicle-routing-problem"
  - "reinforcement-learning"
timestamp: "2026-12-27T11:34:41Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Jiayuan Ding"
  - literal: "Jieyi Bi"
  - literal: "Yining Ma"
  - literal: "Zhiguang Cao"
  - literal: "Yue-Jiao Gong"
issued:
  date-parts:
    - [2026, 12, 20]

# Domain-specific custom fields
paper_id: "2612.33022"
paper_source: "openalex"
architectures:
  []
concepts:
  - name: "mt-l2s"
    description: "The first Learning-to-Search-based multi-task solver for vehicle routing problems enabled by a systematic constraint-handling framework."
datasets:
  []
open_questions:
  - name: "foundation-search-models-scaling"
    description: "Developing dynamic masking strategies and richer operators to further advance the computational efficiency, scalability, and generalizability of iterative search-based foundation models for multi-task combinatorial optimization."
skill: "GeneralMLSkill"
processed_at: "2026-12-27T11:34:41Z"
created_at: "2026-12-27T11:34:41Z"
---

# Towards Foundation Search Models for Routing Problems: A Constraint-Handling Perspective

**Authors**: Jiayuan Ding, Jieyi Bi, Yining Ma, Zhiguang Cao, Yue-Jiao Gong
**Date**: 2026-12-20
**Paper ID**: [openalex:2612.33022](https://arxiv.org/abs/2612.33022)

## Summary

This paper proposes a constraint-handling framework to overcome the limitations of Learning-to-Search (L2S) in multi-task vehicle routing problems, introducing an adaptive near-feasible region, a granular remove-and-reinsert operator, and active constraint-impact awareness. These components enable MT-L2S, the first L2S-based multi-task solver, which consistently outperforms state-of-the-art classical and neural baselines across 16 diverse VRP variants.

## Key Contributions

- Introduces a constraint-handling framework for Learning-to-Search (L2S) in vehicle routing, incorporating an adaptive dimensionless near-feasible region, a granular remove-and-reinsert operator, and active constraint-impact awareness.
- Develops MT-L2S, the first L2S-based multi-task solver for vehicle routing problems, capable of handling complex, heterogeneous constraints across 16 diverse VRP variants.
- Demonstrates that MT-L2S consistently outperforms state-of-the-art classical and neural baselines in solution quality across 16 VRP variants, including the highly complex OVRPBLTW.

## Limitations

Future work includes further scaling foundational search models to an even wider spectrum of combinatorial optimization problems and constraint structures.

## Open Questions & Future Work

- [[foundation-search-models-scaling]]

## Key Concepts

- [[mt-l2s]]: The first Learning-to-Search-based multi-task solver for vehicle routing problems enabled by a systematic constraint-handling framework.

## Archivist Review

Approved the core multi-task learning-to-search solver concept (MT-L2S) and the open question regarding scaling iterative search foundation models. Applied strict scarcity standards and rejected paper-internal subcomponents.

### Approved Concepts
- MT-L2S: It represents the first Learning-to-Search-based multi-task solver for vehicle routing problems, bridging single-task iterative search and foundational multi-task modeling.

### Approved Open Questions
- Scaling Iterative Search Foundation Models: Iterative search models face a fundamental trade-off between solution quality and computational inference time on larger problem instances, making scalability and efficiency key bottlenecks for foundation models.

## Links

- [Abstract](https://arxiv.org/abs/2612.33022)
- [PDF](https://arxiv.org/pdf/2612.33022)

