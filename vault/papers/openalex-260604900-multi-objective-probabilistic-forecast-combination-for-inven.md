---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Multi-objective probabilistic forecast combination for inventory demand"
description: "This paper proposes a multi-objective probabilistic forecast combination framework that jointly optimizes statistical forecast accuracy and downstream inventory decision performance, addressing the limitation of traditional methods that solely rely on statistical loss. Evaluated on Walmart retail and Royal Air Force spare parts datasets, the framework generates non-dominated candidate combinations enabling Pareto improvements over single-objective and baseline methods. The findings reveal asymmetric trade-offs during solution selection, emphasizing the need for effective preference-based decision-making in inventory forecasting."
resource: "https://arxiv.org/abs/2606.04900"
tags:
  - "demand-forecasting"
  - "time-series"
timestamp: "2026-12-27T11:36:13Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Shengjie Wang"
  - literal: "Yanfei Kang"
  - literal: "Evangelos Spiliotis"
  - literal: "Fotios Petropoulos"
issued:
  date-parts:
    - [2026, 12, 26]

# Domain-specific custom fields
paper_id: "2606.04900"
paper_source: "openalex"
architectures:
  []
concepts:
  - name: "multi-objective-probabilistic-forecast-combination"
    description: "A probabilistic forecast combination framework that jointly optimizes statistical forecast accuracy and downstream inventory decision performance."
datasets:
  []
open_questions:
  - name: "extending-moo-forecast-combination-multi-period"
    description: "Investigating alternative multi-objective optimization algorithms to improve computational efficiency, handling structural changes in demand patterns through dynamic or time-varying Pareto solutions, and extending single-period newsvendor frameworks to multi-period or multi-echelon inventory systems."
skill: "GeneralMLSkill"
processed_at: "2026-12-27T11:36:13Z"
created_at: "2026-12-27T11:36:13Z"
---

# Multi-objective probabilistic forecast combination for inventory demand

**Authors**: Shengjie Wang, Yanfei Kang, Evangelos Spiliotis, Fotios Petropoulos
**Date**: 2026-12-26
**Paper ID**: [openalex:2606.04900](https://arxiv.org/abs/2606.04900)

## Summary

This paper proposes a multi-objective probabilistic forecast combination framework that jointly optimizes statistical forecast accuracy and downstream inventory decision performance, addressing the limitation of traditional methods that solely rely on statistical loss. Evaluated on Walmart retail and Royal Air Force spare parts datasets, the framework generates non-dominated candidate combinations enabling Pareto improvements over single-objective and baseline methods. The findings reveal asymmetric trade-offs during solution selection, emphasizing the need for effective preference-based decision-making in inventory forecasting.

## Key Contributions

- Proposes a multi-objective probabilistic forecast combination framework that jointly optimizes statistical forecast accuracy and inventory decision performance.
- Generates non-dominated candidate combinations for Pareto improvements over individual models, simple averaging, and single-objective baselines using Walmart retail data and Royal Air Force spare parts data.
- Identifies asymmetric trade-offs in solution selection, showing notable accuracy gains when prioritizing forecast accuracy versus limited additional cost savings when prioritizing inventory cost.

## Limitations

Potential Pareto advantages are not fully realized after final solution selection, though selected combinations retain favorable performance relative to weighted-sum benchmarks.

## Open Questions & Future Work

- [[extending-moo-forecast-combination-multi-period]]

## Key Concepts

- [[multi-objective-probabilistic-forecast-combination]]: A probabilistic forecast combination framework that jointly optimizes statistical forecast accuracy and downstream inventory decision performance.

## Archivist Review

Approved the central framework concept of multi-objective probabilistic forecast combination and the open question regarding scaling to multi-period and multi-echelon inventory systems. Datasets were rejected as they are domain-specific case studies rather than standardized public benchmarks.

### Approved Concepts
- Multi-Objective Probabilistic Forecast Combination: Introduces a novel multi-objective combination framework bridging probabilistic forecasting and inventory operational decisions.

### Approved Open Questions
- Extending MOO Forecast Combination to Multi-Period Systems: Computational overhead and the restriction to single-period settings represent critical bottlenecks for deploying multi-objective forecast combination frameworks in large-scale, real-world multi-echelon supply chains.

### Rejected Candidates
- [dataset] Walmart Retail Data (`walmart-retail-data`) - not_reusable: Standard proprietary or public retail data splits without a standalone machine-learning benchmark identity.
- [dataset] Royal Air Force Spare Parts Data (`royal-air-force-spare-parts-data`) - not_reusable: Domain-specific case study dataset not established as a canonical general ML benchmark.

## Links

- [Abstract](https://arxiv.org/abs/2606.04900)
- [PDF](https://arxiv.org/pdf/2606.04900)

