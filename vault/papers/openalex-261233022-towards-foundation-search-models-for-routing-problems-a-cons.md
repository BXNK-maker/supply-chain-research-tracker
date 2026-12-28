---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Towards Foundation Search Models for Routing Problems: A Constraint-Handling Perspective"
description: "This paper presents a constraint-handling framework to overcome the limitations of Learning-to-Search (L2S) in multi-task routing problems, leading to MT-L2S, the first L2S-based multi-task solver. The framework introduces an adaptive dimensionless near-feasible region, a granular remove-and-reinsert operator, and active constraint-impact awareness with analytic lookahead features. Evaluated across 16 diverse vehicle routing variants, MT-L2S consistently outperforms state-of-the-art classical and neural baselines in solution quality."
resource: "https://arxiv.org/abs/2612.33022"
tags:
  - "vehicle-routing-problem"
  - "reinforcement-learning"
  - "routing-solver"
timestamp: "2026-12-28T13:57:46Z"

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
    description: "The first learning-to-search-based multi-task solver for vehicle routing problems enabled by a systematic constraint-handling framework."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-28T13:57:46Z"
created_at: "2026-12-28T13:57:46Z"
---

# Towards Foundation Search Models for Routing Problems: A Constraint-Handling Perspective

**Authors**: Jiayuan Ding, Jieyi Bi, Yining Ma, Zhiguang Cao, Yue-Jiao Gong
**Date**: 2026-12-20
**Paper ID**: [openalex:2612.33022](https://arxiv.org/abs/2612.33022)

## Summary

This paper presents a constraint-handling framework to overcome the limitations of Learning-to-Search (L2S) in multi-task routing problems, leading to MT-L2S, the first L2S-based multi-task solver. The framework introduces an adaptive dimensionless near-feasible region, a granular remove-and-reinsert operator, and active constraint-impact awareness with analytic lookahead features. Evaluated across 16 diverse vehicle routing variants, MT-L2S consistently outperforms state-of-the-art classical and neural baselines in solution quality.

## Key Contributions

- Introduces an adaptive dimensionless near-feasible region to guide exploration across an unmasked search space under complex constraints.
- Proposes a granular remove-and-reinsert operator to maintain search operator controllability and prevent cascading constraint violations.
- Equips the policy with active constraint-impact awareness using analytic lookahead features to proactively anticipate move outcomes.
- Develops MT-L2S, the first learning-to-search-based multi-task solver capable of handling 16 diverse vehicle routing variants with superior solution quality.

## Key Concepts

- [[mt-l2s]]: The first learning-to-search-based multi-task solver for vehicle routing problems enabled by a systematic constraint-handling framework.

## Archivist Review

MT-L2S is already present in the existing vault concepts list and is correctly retained as the central concept. No new open questions or datasets meet the rigorous standalone standards.

### Approved Concepts
- MT-L2S: It is the first learning-to-search-based multi-task solver for vehicle routing problems, bridging the gap between single-task heuristics and foundation search models.

## Links

- [Abstract](https://arxiv.org/abs/2612.33022)
- [PDF](https://arxiv.org/pdf/2612.33022)

