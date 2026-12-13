---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A supervised learning filter for column selection in column generation-and-enumeration algorithm"
description: "The paper introduces XGBEnum, a supervised learning filter using boosted decision trees to select promising columns in large-scale column generation-and-enumeration algorithms. By leveraging column attributes alongside their overlap with linear and integer solutions of the restricted master problem, the method handles severe class imbalance and filters out unproductive columns before final integer linear programming. Tested on the vehicle routing problem with time windows, XGBEnum significantly reduces solver time and optimality gaps compared to traditional reduced-cost ranking while retaining only 15% of the columns."
resource: "https://arxiv.org/abs/2612.11297"
tags:
  - "combinatorial-optimization"
  - "machine-learning"
timestamp: "2026-12-13T19:49:12Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Sabrina Akniou"
  - literal: "Zsuzsanna Roka"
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
    description: "A supervised learning filter based on boosted decision trees that ranks and filters enumerated columns in column generation-and-enumeration algorithms."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-13T19:49:12Z"
created_at: "2026-12-13T19:49:12Z"
---

# A supervised learning filter for column selection in column generation-and-enumeration algorithm

**Authors**: Sabrina Akniou, Zsuzsanna Roka, Nicolas Jozefowiez, Pierre Laroche, Anass Nagih
**Date**: 2026-12-07
**Paper ID**: [openalex:2612.11297](https://arxiv.org/abs/2612.11297)

## Summary

The paper introduces XGBEnum, a supervised learning filter using boosted decision trees to select promising columns in large-scale column generation-and-enumeration algorithms. By leveraging column attributes alongside their overlap with linear and integer solutions of the restricted master problem, the method handles severe class imbalance and filters out unproductive columns before final integer linear programming. Tested on the vehicle routing problem with time windows, XGBEnum significantly reduces solver time and optimality gaps compared to traditional reduced-cost ranking while retaining only 15% of the columns.

## Key Contributions

- Proposes XGBEnum, a supervised filter based on boosted decision trees to rank and filter enumerated columns in column generation-and-enumeration algorithms.
- Achieves optimal values on 93.55% of vehicle routing problem with time windows test instances while retaining only 15% of columns, compared to 77.63% for reduced-cost ranking.
- Reduces total solver time by a factor of 1.56 and lowers the maximum optimality gap from 3.31% to 0.84%.
- Demonstrates that overlap features with restricted master problem solutions and reduced cost account for more than half of the model's predictive gain.

## Limitations

Evaluated primarily on the vehicle routing problem with time windows, though generalizability is supported by performance without problem-specific features.

## Key Concepts

- [[xgbenum]]: A supervised learning filter based on boosted decision trees that ranks and filters enumerated columns in column generation-and-enumeration algorithms.

## Archivist Review

Approved XGBEnum as a standalone concept since it already exists in the vault and represents a specific, reusable supervised learning filter for column generation and enumeration in combinatorial optimization. No datasets or open questions met the rigorous scarcity and novelty standards.

### Approved Concepts
- XGBEnum: Introduces a novel supervised learning filter based on boosted decision trees for column selection in column generation-and-enumeration algorithms.

## Links

- [Abstract](https://arxiv.org/abs/2612.11297)
- [PDF](https://arxiv.org/pdf/2612.11297)

