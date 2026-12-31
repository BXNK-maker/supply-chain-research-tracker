---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Towards Foundation Search Models for Routing Problems: A Constraint-Handling Perspective"
description: "This paper introduces a constraint-handling framework to advance Learning-to-Search (L2S) for vehicle routing problems, overcoming its limitations in handling heterogeneous constraints. The proposed method incorporates an adaptive near-feasible region, granular remove-and-reinsert operators, and active constraint-impact awareness. These components enable MT-L2S, the first L2S-based multi-task solver, which outperforms state-of-the-art classical and neural baselines across 16 diverse VRP variants."
resource: "https://arxiv.org/abs/2612.33022"
tags:
  - "vehicle-routing-problem"
  - "neural-routing-solver"
  - "combinatorial-optimization"
  - "operations-research"
  - "reinforcement-learning"
timestamp: "2026-12-31T12:52:31Z"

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
  []
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-31T12:52:31Z"
created_at: "2026-12-31T12:52:31Z"
---

# Towards Foundation Search Models for Routing Problems: A Constraint-Handling Perspective

**Authors**: Jiayuan Ding, Jieyi Bi, Yining Ma, Zhiguang Cao, Yue-Jiao Gong
**Date**: 2026-12-20
**Paper ID**: [openalex:2612.33022](https://arxiv.org/abs/2612.33022)

## Summary

This paper introduces a constraint-handling framework to advance Learning-to-Search (L2S) for vehicle routing problems, overcoming its limitations in handling heterogeneous constraints. The proposed method incorporates an adaptive near-feasible region, granular remove-and-reinsert operators, and active constraint-impact awareness. These components enable MT-L2S, the first L2S-based multi-task solver, which outperforms state-of-the-art classical and neural baselines across 16 diverse VRP variants.

## Key Contributions

- Proposes an adaptive dimensionless near-feasible region to guide exploration across unmasked search landscapes for constrained routing.
- Introduces a granular remove-and-reinsert operator to prevent cascading constraint violations during iterative search.
- Equips the search policy with active constraint-impact awareness using analytic lookahead features to anticipate move outcomes.
- Develops MT-L2S, the first Learning-to-Search based multi-task routing solver, outperforming classical and neural baselines across 16 diverse VRP variants.

## Archivist Review

The sole candidate 'mt-l2s' already exists as an approved concept in the vault. Following the vault policy to avoid duplicates and adhere to strict scarcity standards, no new notes are approved.

### Rejected Candidates
- [concept] MT-L2S (`mt-l2s`) - duplicate_existing: MT-L2S already exists in the vault under this exact slug and definition.

## Links

- [Abstract](https://arxiv.org/abs/2612.33022)
- [PDF](https://arxiv.org/pdf/2612.33022)

