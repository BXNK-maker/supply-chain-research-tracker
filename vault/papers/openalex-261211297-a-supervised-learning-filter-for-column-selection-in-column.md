---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A supervised learning filter for column selection in column generation-and-enumeration algorithm"
description: "This paper introduces XGBEnum, a supervised learning filter based on boosted decision trees designed to select columns in large-scale column generation-and-enumeration algorithms. By ranking candidate columns using their attributes and overlap with restricted master problem solutions, XGBEnum retains only a fraction of columns before final integer linear programming. Evaluated on vehicle routing problems with time windows, the method outperforms traditional reduced cost ranking by achieving higher optimality rates, smaller maximum optimality gaps, and faster overall solver times."
resource: "https://arxiv.org/abs/2612.11297"
tags:
  - "combinatorial-optimization"
  - "routing-solver"
  - "machine-learning"
timestamp: "2026-12-18T11:09:51Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Sabrina Akniou"
  - literal: "Zsuzsanna Róka"
  - literal: "Nicolas Jozefowiez"
  - literal: "Pierre Laroche"
  - literal: "Anass Nagih"
  - literal: "Zsuzsanna Rka"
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
    description: "A supervised learning filter based on boosted decision trees designed to prune candidate columns in column generation-and-enumeration algorithms."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-18T11:09:51Z"
created_at: "2026-12-18T11:09:51Z"
---

# A supervised learning filter for column selection in column generation-and-enumeration algorithm

**Authors**: Sabrina Akniou, Zsuzsanna Róka, Nicolas Jozefowiez, Pierre Laroche, Anass Nagih, Zsuzsanna Rka
**Date**: 2026-12-07
**Paper ID**: [openalex:2612.11297](https://arxiv.org/abs/2612.11297)

## Summary

This paper introduces XGBEnum, a supervised learning filter based on boosted decision trees designed to select columns in large-scale column generation-and-enumeration algorithms. By ranking candidate columns using their attributes and overlap with restricted master problem solutions, XGBEnum retains only a fraction of columns before final integer linear programming. Evaluated on vehicle routing problems with time windows, the method outperforms traditional reduced cost ranking by achieving higher optimality rates, smaller maximum optimality gaps, and faster overall solver times.

## Key Contributions

- Proposes XGBEnum, a supervised learning filter using boosted decision trees to rank and select candidate columns in column generation-and-enumeration algorithms.
- Achieves the optimal value on 93.55% of test instances on vehicle routing problems with time windows while retaining only 15% of columns, compared to 77.63% for reduced cost ranking.
- Demonstrates that total solver time is 1.56 times lower than standard reduced cost ranking while reducing the maximum optimality gap from 3.31% to 0.84%.
- Identifies that reduced cost and solution overlap features account for over half of the model's predictive gain, enabling a simplified parameter-free rule.

## Limitations

Evaluated primarily on instances of the vehicle routing problem with time windows, though generalizability is supported by dropping problem-specific features.

## Key Concepts

- [[xgbenum]]: A supervised learning filter based on boosted decision trees designed to prune candidate columns in column generation-and-enumeration algorithms.

## Archivist Review

Approved the core concept XGBEnum as it provides a distinct, reusable machine-learning-based filtering mechanism for column generation algorithms. No open questions or datasets met the strict novelty and standalone vault criteria.

### Approved Concepts
- XGBEnum: XGBEnum is the core method proposed in the paper, serving as a novel supervised learning filter for column selection in column generation-and-enumeration algorithms.

## Links

- [Abstract](https://arxiv.org/abs/2612.11297)
- [PDF](https://arxiv.org/pdf/2612.11297)

