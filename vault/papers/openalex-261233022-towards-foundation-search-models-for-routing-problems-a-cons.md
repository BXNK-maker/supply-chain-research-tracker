---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Towards Foundation Search Models for Routing Problems: A Constraint-Handling Perspective"
description: "This paper introduces a constraint-handling framework for Learning-to-Search (L2S) to bridge the gap toward foundation search models for vehicle routing problems. By incorporating an adaptive near-feasible region, a granular remove-and-reinsert operator, and active constraint-impact awareness, the authors develop MT-L2S, the first L2S-based multi-task solver. Evaluated across 16 diverse VRP variants, MT-L2S consistently outperforms classical and neural baselines in solution quality."
resource: "https://arxiv.org/abs/2612.33022"
tags:
  - "vehicle-routing-problem"
  - "operations-research"
  - "reinforcement-learning"
  - "combinatorial-optimization"
timestamp: "2027-01-01T13:23:11Z"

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
    description: "The first Learning-to-Search-based multi-task solver for routing problems capable of handling complex heterogeneous constraints."
datasets:
  []
open_questions:
  - name: "scaling-efficiency-in-routing-foundation-models"
    description: "Investigate advanced dynamic masking strategies and richer search operators to further improve the computational efficiency, scalability, and convergence properties of multi-task learning-to-search routing foundation models across larger and more diverse problem instances."
skill: "GeneralMLSkill"
processed_at: "2027-01-01T13:23:11Z"
created_at: "2027-01-01T13:23:11Z"
---

# Towards Foundation Search Models for Routing Problems: A Constraint-Handling Perspective

**Authors**: Jiayuan Ding, Jieyi Bi, Yining Ma, Zhiguang Cao, Yue-Jiao Gong
**Date**: 2026-12-20
**Paper ID**: [openalex:2612.33022](https://arxiv.org/abs/2612.33022)

## Summary

This paper introduces a constraint-handling framework for Learning-to-Search (L2S) to bridge the gap toward foundation search models for vehicle routing problems. By incorporating an adaptive near-feasible region, a granular remove-and-reinsert operator, and active constraint-impact awareness, the authors develop MT-L2S, the first L2S-based multi-task solver. Evaluated across 16 diverse VRP variants, MT-L2S consistently outperforms classical and neural baselines in solution quality.

## Key Contributions

- Proposes a constraint-handling framework for Learning-to-Search (L2S) that addresses adaptive dimensionless near-feasible regions, granular remove-and-reinsert operators, and active constraint-impact awareness.
- Introduces MT-L2S, the first L2S-based multi-task routing solver capable of handling complex heterogeneous constraints.
- Evaluates across 16 diverse VRP variants, consistently outperforming state-of-the-art classical and neural baselines in solution quality.

## Limitations

The paper focuses primarily on constraint handling for iterative search paradigms, and scalability across extremely large-scale industry instances requires further investigation.

## Open Questions & Future Work

- [[scaling-efficiency-in-routing-foundation-models]]

## Key Concepts

- [[mt-l2s]]: The first Learning-to-Search-based multi-task solver for routing problems capable of handling complex heterogeneous constraints.

## Archivist Review

Approved MT-L2S as a distinct multi-task learning-to-search framework for routing problems, and retained the scaling efficiency open question. OVRPBLTW was rejected as it represents a problem variant/benchmark class rather than a discrete dataset.

### Approved Concepts
- MT-L2S: First Learning-to-Search-based multi-task solver for routing problems, serving as a unified foundation search model across 16 diverse VRP variants.

### Approved Open Questions
- Efficiency and Scalability of Routing Foundation Models: Crucial for reducing computational overhead during inference and scaling search-based neural routing solvers to larger real-world instances.

### Rejected Candidates
- [dataset] OVRPBLTW (`ovrpbltw`) - paper_local: OVRPBLTW is a problem variant/benchmark domain rather than a distinct dataset name.

## Links

- [Abstract](https://arxiv.org/abs/2612.33022)
- [PDF](https://arxiv.org/pdf/2612.33022)

