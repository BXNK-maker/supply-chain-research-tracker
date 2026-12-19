---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A supervised learning filter for column selection in column generation-and-enumeration algorithm"
description: "This paper introduces XGBEnum, a supervised learning filter based on boosted decision trees to rank and select candidate columns in massive column generation-and-enumeration algorithms. By leveraging column attributes and overlap with restricted master problem solutions while handling severe class imbalance, the filter retains only a fraction of columns. Evaluated on the vehicle routing problem with time windows, XGBEnum significantly outperforms traditional reduced cost ranking by achieving higher optimality rates, lower maximum optimality gaps, and faster overall solution times."
resource: "https://arxiv.org/abs/2612.11297"
tags:
  - "combinatorial-optimization"
  - "machine-learning"
  - "vehicle-routing-problem"
timestamp: "2026-12-19T10:36:00Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Sabrina Akniou"
  - literal: "Zsuzsanna Roka"
  - literal: "Nicolas Jozefowiez"
  - literal: "Pierre Laroche"
  - literal: "Anass Nagih"
  - literal: "Zsuzsanna Róka"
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
    description: "A supervised filter based on boosted decision trees designed to rank and select candidate columns in column generation-and-enumeration algorithms."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-19T10:36:00Z"
created_at: "2026-12-19T10:36:00Z"
---

# A supervised learning filter for column selection in column generation-and-enumeration algorithm

**Authors**: Sabrina Akniou, Zsuzsanna Roka, Nicolas Jozefowiez, Pierre Laroche, Anass Nagih, Zsuzsanna Róka
**Date**: 2026-12-07
**Paper ID**: [openalex:2612.11297](https://arxiv.org/abs/2612.11297)

## Summary

This paper introduces XGBEnum, a supervised learning filter based on boosted decision trees to rank and select candidate columns in massive column generation-and-enumeration algorithms. By leveraging column attributes and overlap with restricted master problem solutions while handling severe class imbalance, the filter retains only a fraction of columns. Evaluated on the vehicle routing problem with time windows, XGBEnum significantly outperforms traditional reduced cost ranking by achieving higher optimality rates, lower maximum optimality gaps, and faster overall solution times.

## Key Contributions

- Proposes XGBEnum, a supervised learning filter based on boosted decision trees to rank and filter candidate columns in column generation-and-enumeration algorithms.
- Incorporates class imbalance handling through a weighted loss function, subsampling, and instance-grouped cross-validation.
- Achieves optimal values on 93.55% of test instances on the vehicle routing problem with time windows when retaining 15% of columns, compared to 77.63% for reduced cost ranking.
- Demonstrates a 1.56x reduction in total solver time while reducing the maximum optimality gap from 3.31% to 0.84%.

## Limitations

Evaluated primarily on vehicle routing problems with time windows; relies on features from restricted master problem solutions.

## Key Concepts

- [[xgbenum]]: A supervised filter based on boosted decision trees designed to rank and select candidate columns in column generation-and-enumeration algorithms.

## Archivist Review

Approved XGBEnum as a prominent concept because it represents a reusable machine learning filtering technique for column generation algorithms in combinatorial optimization. No datasets or open questions met the strict vault standards.

### Approved Concepts
- XGBEnum: Central novelty of the paper, introducing a machine learning filter for column selection in column generation-and-enumeration algorithms.

## Links

- [Abstract](https://arxiv.org/abs/2612.11297)
- [PDF](https://arxiv.org/pdf/2612.11297)

