---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Multi-objective probabilistic forecast combination for inventory demand"
description: "This paper proposes a multi-objective probabilistic forecast combination framework designed to bridge the gap between statistical forecast accuracy and operational decision performance in inventory management. By generating non-dominated candidate combinations under nonlinear cost structures, the approach enables decision-makers to select actionable solutions reflecting their operational preferences. Empirical evaluations on retail and spare parts datasets demonstrate Pareto improvements over baseline combination methods, while revealing asymmetric trade-offs between forecast accuracy and inventory cost savings."
resource: "https://arxiv.org/abs/2606.04900"
tags:
  - "demand-forecasting"
  - "inventory-management"
  - "operations-research"
  - "time-series"
timestamp: "2027-01-01T13:24:32Z"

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
  []
datasets:
  []
open_questions:
  - name: "dynamic-pareto-solutions-non-stationary-demand"
    description: "Develop and evaluate dynamic, time-varying Pareto solution frameworks that continuously adapt combination weights and trade-off frontiers in response to non-stationary demand environments and structural shifts."
skill: "GeneralMLSkill"
processed_at: "2027-01-01T13:24:32Z"
created_at: "2027-01-01T13:24:32Z"
---

# Multi-objective probabilistic forecast combination for inventory demand

**Authors**: Shengjie Wang, Yanfei Kang, Evangelos Spiliotis, Fotios Petropoulos
**Date**: 2026-12-26
**Paper ID**: [openalex:2606.04900](https://arxiv.org/abs/2606.04900)

## Summary

This paper proposes a multi-objective probabilistic forecast combination framework designed to bridge the gap between statistical forecast accuracy and operational decision performance in inventory management. By generating non-dominated candidate combinations under nonlinear cost structures, the approach enables decision-makers to select actionable solutions reflecting their operational preferences. Empirical evaluations on retail and spare parts datasets demonstrate Pareto improvements over baseline combination methods, while revealing asymmetric trade-offs between forecast accuracy and inventory cost savings.

## Key Contributions

- Proposes a multi-objective probabilistic forecast combination framework that jointly considers statistical forecast accuracy and inventory decision performance.
- Generates non-dominated candidate combinations allowing actionable solutions to be selected based on decision-maker preferences under nonlinear cost structures.
- Demonstrates Pareto improvements over individual models, simple averaging, single-objective optimisation, and weighted-sum optimisation using Walmart and Royal Air Force datasets.

## Limitations

Potential advantages of Pareto-optimal solutions are not fully realized after solution selection, and asymmetric trade-offs exist where prioritizing inventory cost yields limited additional savings compared to prioritizing forecast accuracy.

## Open Questions & Future Work

- [[dynamic-pareto-solutions-non-stationary-demand]]

## Archivist Review

Applied strict scarcity and novelty filters. No concepts or datasets met the rigorous threshold for standalone archival notes. One open question addressing dynamic adaptation under non-stationary demand was approved for its relevance to time-series forecasting.

### Approved Open Questions
- Dynamic Pareto Solutions for Non-Stationary Demand: Real-world demand distributions are notoriously non-stationary, making static validation windows inadequate for long-term operational deployment.

### Rejected Candidates
- [open_question] Scalable Multi-Objective Optimization Algorithms (`scalable-moo-forecast-combination`) - low_impact: Standard computational complexity concern for multi-objective optimization algorithms rather than a distinct structural research bottleneck.
- [open_question] Multi-Echelon Inventory Forecast Combination (`multi-echelon-inventory-forecasting-combination`) - low_impact: A straightforward domain extension from single-item to multi-echelon systems rather than a fundamental conceptual bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2606.04900)
- [PDF](https://arxiv.org/pdf/2606.04900)

