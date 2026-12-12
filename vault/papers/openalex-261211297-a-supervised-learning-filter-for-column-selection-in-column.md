---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A supervised learning filter for column selection in column generation-and-enumeration algorithm"
description: "The paper proposes XGBEnum, a supervised learning filter based on boosted decision trees that ranks and filters enumerated columns in column generation-and-enumeration algorithms for set partitioning problems. By evaluating column attributes alongside their overlap with linear and integer restricted master problem solutions, XGBEnum handles extreme class imbalance and retains a small fraction of high-quality columns. Tested on the vehicle routing problem with time windows, the method outperforms reduced cost ranking by achieving higher optimality rates, lower maximum optimality gaps, and faster overall solver times."
resource: "https://arxiv.org/abs/2612.11297"
tags:
  - "machine-learning"
  - "combinatorial-optimization"
  - "vehicle-routing-problem"
timestamp: "2026-12-12T20:22:56Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Sabrina Akniou"
  - literal: "Zsuzsanna Rka"
  - literal: "Nicolas Jozefowiez"
  - literal: "Pierre Laroche"
  - literal: "Anass Nagih"
issued:
  date-parts:
    - [2026, 12, 7]

# Domain-specific custom fields
paper_id: "2612.11297"
paper_source: "openalex"
architectures:
  []
concepts:
  - name: "xgbenum"
    description: "A supervised learning filter based on boosted decision trees for column selection in column generation-and-enumeration algorithms."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-12T20:22:56Z"
created_at: "2026-12-12T20:22:56Z"
---

# A supervised learning filter for column selection in column generation-and-enumeration algorithm

**Authors**: Sabrina Akniou, Zsuzsanna Rka, Nicolas Jozefowiez, Pierre Laroche, Anass Nagih
**Date**: 2026-12-07
**Paper ID**: [openalex:2612.11297](https://arxiv.org/abs/2612.11297)

## Summary

The paper proposes XGBEnum, a supervised learning filter based on boosted decision trees that ranks and filters enumerated columns in column generation-and-enumeration algorithms for set partitioning problems. By evaluating column attributes alongside their overlap with linear and integer restricted master problem solutions, XGBEnum handles extreme class imbalance and retains a small fraction of high-quality columns. Tested on the vehicle routing problem with time windows, the method outperforms reduced cost ranking by achieving higher optimality rates, lower maximum optimality gaps, and faster overall solver times.

## Key Contributions

- Proposes XGBEnum, a supervised filter based on boosted decision trees to select promising columns after column generation and enumeration in set partitioning formulations.
- Achieves the optimal value on 93.55% of test instances on the vehicle routing problem with time windows when retaining 15% of the columns, compared to 77.63% for standard reduced cost ranking.
- Reduces maximum optimality gap to 0.84% instead of 3.31% while reducing total solver time by 1.56 times.
- Derives a simple parameter-free rule from feature importance analysis that achieves 89.25% optimality recovery.

## Limitations

Evaluated primarily on vehicle routing problems with time windows, though generalizability is supported by tests without problem-specific features.

## Key Concepts

- [[xgbenum]]: A supervised learning filter based on boosted decision trees for column selection in column generation-and-enumeration algorithms.

## Archivist Review

Approved the core concept XGBEnum as a novel and reusable machine learning filter for combinatorial optimization column generation pipelines. No open questions or datasets met the strict novelty and standalone threshold.

### Approved Concepts
- XGBEnum: It introduces a novel supervised filtering mechanism using boosted decision trees to select columns in column generation-and-enumeration algorithms.

## Links

- [Abstract](https://arxiv.org/abs/2612.11297)
- [PDF](https://arxiv.org/pdf/2612.11297)

