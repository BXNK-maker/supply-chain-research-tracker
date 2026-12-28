---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Multi-objective probabilistic forecast combination for inventory demand"
description: "This paper proposes a multi-objective probabilistic forecast combination framework for inventory demand that jointly optimizes statistical forecast accuracy and downstream inventory decision performance. By generating non-dominated candidate combinations, the framework enables decision-makers to select solutions aligned with their operational preferences on a Pareto front. Empirical evaluations on Walmart retail and Royal Air Force spare parts datasets demonstrate Pareto improvements over standard single-objective, simple averaging, and weighted-sum benchmarks. Furthermore, the analysis uncovers asymmetric trade-offs between accuracy gains and cost savings during solution selection."
resource: "https://arxiv.org/abs/2606.04900"
tags:
  - "demand-forecasting"
  - "time-series"
  - "stochastic-demands"
  - "inventory-management"
timestamp: "2026-12-28T14:03:49Z"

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
    description: "A multi-objective framework for combining probabilistic forecasts that jointly optimizes statistical accuracy and downstream inventory performance."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-28T14:03:49Z"
created_at: "2026-12-28T14:03:49Z"
---

# Multi-objective probabilistic forecast combination for inventory demand

**Authors**: Shengjie Wang, Yanfei Kang, Evangelos Spiliotis, Fotios Petropoulos
**Date**: 2026-12-26
**Paper ID**: [openalex:2606.04900](https://arxiv.org/abs/2606.04900)

## Summary

This paper proposes a multi-objective probabilistic forecast combination framework for inventory demand that jointly optimizes statistical forecast accuracy and downstream inventory decision performance. By generating non-dominated candidate combinations, the framework enables decision-makers to select solutions aligned with their operational preferences on a Pareto front. Empirical evaluations on Walmart retail and Royal Air Force spare parts datasets demonstrate Pareto improvements over standard single-objective, simple averaging, and weighted-sum benchmarks. Furthermore, the analysis uncovers asymmetric trade-offs between accuracy gains and cost savings during solution selection.

## Key Contributions

- Proposes a multi-objective probabilistic forecast combination framework that jointly optimizes forecast accuracy and inventory decision performance.
- Generates non-dominated candidate combinations for inventory demand forecasting to allow solution selection based on decision-maker preferences.
- Demonstrates Pareto improvements over individual models, simple averaging, single-objective optimisation, and weighted-sum optimisation using Walmart retail data and Royal Air Force spare parts data.
- Identifies asymmetric trade-offs in solution selection, showing notable accuracy gains when prioritizing forecast accuracy but limited additional cost savings when prioritizing inventory cost.

## Limitations

Potential Pareto advantages are not fully realized after final solution selection, though selected combinations still retain favourable performance relative to weighted-sum benchmarks.

## Key Concepts

- [[multi-objective-probabilistic-forecast-combination]]: A multi-objective framework for combining probabilistic forecasts that jointly optimizes statistical accuracy and downstream inventory performance.

## Archivist Review

Approved the canonical concept already present in the vault (multi-objective-probabilistic-forecast-combination) to ensure consistency. No new datasets or open questions met the strict novelty and reuse thresholds.

### Approved Concepts
- Multi-Objective Probabilistic Forecast Combination: Directly matches an existing concept in the vault and bridges forecasting accuracy with downstream decision metrics.

## Links

- [Abstract](https://arxiv.org/abs/2606.04900)
- [PDF](https://arxiv.org/pdf/2606.04900)

