---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A supervised learning filter for column selection in column generation-and-enumeration algorithm"
description: "The paper proposes XGBEnum, a supervised learning filter based on boosted decision trees designed to prune excessively large candidate column sets generated during column generation-and-enumeration algorithms. By ranking columns using attributes and overlap with restricted master problem solutions, XGBEnum retains only a fraction of columns before final integer linear programming. Evaluated on the vehicle routing problem with time windows, XGBEnum significantly outperforms traditional reduced cost ranking in optimality rate and solver time efficiency."
resource: "https://arxiv.org/abs/2612.11297"
tags:
  - "combinatorial-optimization"
  - "vehicle-routing-problem"
  - "machine-learning"
timestamp: "2026-12-20T10:34:39Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Sabrina Akniou"
  - literal: "Zsuzsanna Róka"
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
    description: "A supervised filter based on boosted decision trees that ranks enumerated columns using attributes and solution overlap to reduce candidate sets before solving integer linear programs."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-20T10:34:39Z"
created_at: "2026-12-20T10:34:39Z"
---

# A supervised learning filter for column selection in column generation-and-enumeration algorithm

**Authors**: Sabrina Akniou, Zsuzsanna Róka, Nicolas Jozefowiez, Pierre Laroche, Anass Nagih
**Date**: 2026-12-07
**Paper ID**: [openalex:2612.11297](https://arxiv.org/abs/2612.11297)

## Summary

The paper proposes XGBEnum, a supervised learning filter based on boosted decision trees designed to prune excessively large candidate column sets generated during column generation-and-enumeration algorithms. By ranking columns using attributes and overlap with restricted master problem solutions, XGBEnum retains only a fraction of columns before final integer linear programming. Evaluated on the vehicle routing problem with time windows, XGBEnum significantly outperforms traditional reduced cost ranking in optimality rate and solver time efficiency.

## Key Contributions

- Proposes XGBEnum, a supervised filter based on boosted decision trees to rank and filter enumerated columns in column generation-and-enumeration algorithms.
- Achieves the optimal value on 93.55% of test instances with a maximum optimality gap of 0.84% while reducing total solver time by 1.56x on vehicle routing problem with time windows benchmarks when retaining 15% of columns.
- Demonstrates that feature importance analysis yields a parameter-free rule achieving 89.25% optimality while proving that problem-agnostic features still retain strong performance (90.97%).

## Limitations

Evaluated primarily on instances of the vehicle routing problem with time windows, though generalizability to other set partitioning problems is suggested.

## Key Concepts

- [[xgbenum]]: A supervised filter based on boosted decision trees that ranks enumerated columns using attributes and solution overlap to reduce candidate sets before solving integer linear programs.

## Archivist Review

Approved XGBEnum as a standalone concept note because it represents a distinct and reusable machine-learning-based filtering mechanism for column generation and enumeration in combinatorial optimization. No other concepts or open questions met the stringent reusability and novelty standards.

### Approved Concepts
- XGBEnum: It is the core proposed supervised filtering method for column selection in column generation-and-enumeration algorithms.

## Links

- [Abstract](https://arxiv.org/abs/2612.11297)
- [PDF](https://arxiv.org/pdf/2612.11297)

