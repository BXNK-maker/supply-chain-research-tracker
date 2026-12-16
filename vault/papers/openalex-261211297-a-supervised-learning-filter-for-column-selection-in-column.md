---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A supervised learning filter for column selection in column generation-and-enumeration algorithm"
description: "In set partitioning formulations with millions of enumerated columns, column generation and enumeration often creates massive candidate sets. The authors propose XGBEnum, a supervised learning filter using boosted decision trees to rank and filter columns based on attributes and overlap with restricted master problem solutions. Evaluated on vehicle routing problems with time windows, XGBEnum retains only 15% of columns while achieving optimal solutions on 93.55% of test instances with a lower optimality gap and faster solver time than traditional reduced cost ranking."
resource: "https://arxiv.org/abs/2612.11297"
tags:
  - "machine-learning"
  - "combinatorial-optimization"
  - "routing-solver"
timestamp: "2026-12-16T16:04:57Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Sabrina Akniou"
  - literal: "Zsuzsanna Roka"
  - literal: "Nicolas Jozefowiez"
  - literal: "Pierre Laroche"
  - literal: "Anass Nagih"
  - literal: "Zsuzsanna R{ó}ka"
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
processed_at: "2026-12-16T16:04:57Z"
created_at: "2026-12-16T16:04:57Z"
---

# A supervised learning filter for column selection in column generation-and-enumeration algorithm

**Authors**: Sabrina Akniou, Zsuzsanna Roka, Nicolas Jozefowiez, Pierre Laroche, Anass Nagih, Zsuzsanna R{ó}ka
**Date**: 2026-12-07
**Paper ID**: [openalex:2612.11297](https://arxiv.org/abs/2612.11297)

## Summary

In set partitioning formulations with millions of enumerated columns, column generation and enumeration often creates massive candidate sets. The authors propose XGBEnum, a supervised learning filter using boosted decision trees to rank and filter columns based on attributes and overlap with restricted master problem solutions. Evaluated on vehicle routing problems with time windows, XGBEnum retains only 15% of columns while achieving optimal solutions on 93.55% of test instances with a lower optimality gap and faster solver time than traditional reduced cost ranking.

## Key Contributions

- XGBEnum, a supervised filter based on boosted decision trees, reduces enumerated columns while maintaining solution quality in set partitioning problems.
- Achieves the optimal value on 93.55% of test instances (retaining 15% of columns) compared to 77.63% for reduced cost ranking on vehicle routing problems with time windows.
- Reduces maximum optimality gap to 0.84% (from 3.31%) and lowers total solver time by 1.56x.
- Identifies through feature importance analysis that reduced cost and restricted master problem overlap features drive more than half of the model's gain.

## Limitations

None explicitly stated in the abstract.

## Key Concepts

- [[xgbenum]]: A supervised learning filter based on boosted decision trees for column selection in column generation-and-enumeration algorithms.

## Archivist Review

Approved XGBEnum as a distinct concept since it is already present in the vault and represents a specific reusable algorithmic technique for column filtering in operations research. No open questions or datasets met the strict novelty and standalone standards.

### Approved Concepts
- XGBEnum: Introduces a supervised learning filter for column selection in column generation-and-enumeration algorithms to reduce massive candidate sets.

## Links

- [Abstract](https://arxiv.org/abs/2612.11297)
- [PDF](https://arxiv.org/pdf/2612.11297)

