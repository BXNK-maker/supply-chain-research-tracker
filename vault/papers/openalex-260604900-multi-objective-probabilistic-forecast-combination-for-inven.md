---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Multi-objective probabilistic forecast combination for inventory demand"
description: "This paper proposes a multi-objective probabilistic forecast combination framework that jointly optimizes statistical forecast accuracy and downstream inventory decision performance, addressing the mismatch between statistical loss and operational costs. By generating non-dominated candidate solutions, the framework enables decision-makers to select actionable combinations based on their preferences. Empirical evaluations on Walmart retail and Royal Air Force spare parts data demonstrate Pareto improvements over traditional single-objective and weighted-sum approaches."
resource: "https://arxiv.org/abs/2606.04900"
tags:
  - "demand-forecasting"
  - "inventory-management"
  - "operations-research"
  - "time-series"
timestamp: "2026-12-31T12:55:50Z"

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
    description: "A multi-objective optimization framework for probabilistic forecast combination that jointly optimizes statistical forecast accuracy and inventory decision performance."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-31T12:55:50Z"
created_at: "2026-12-31T12:55:50Z"
---

# Multi-objective probabilistic forecast combination for inventory demand

**Authors**: Shengjie Wang, Yanfei Kang, Evangelos Spiliotis, Fotios Petropoulos
**Date**: 2026-12-26
**Paper ID**: [openalex:2606.04900](https://arxiv.org/abs/2606.04900)

## Summary

This paper proposes a multi-objective probabilistic forecast combination framework that jointly optimizes statistical forecast accuracy and downstream inventory decision performance, addressing the mismatch between statistical loss and operational costs. By generating non-dominated candidate solutions, the framework enables decision-makers to select actionable combinations based on their preferences. Empirical evaluations on Walmart retail and Royal Air Force spare parts data demonstrate Pareto improvements over traditional single-objective and weighted-sum approaches.

## Key Contributions

- Proposes a multi-objective probabilistic forecast combination framework that jointly optimizes statistical forecast accuracy and downstream inventory decision performance.
- Generates non-dominated candidate combinations allowing actionable solutions to be selected based on decision-maker preferences.
- Demonstrates Pareto improvements over individual models, simple averaging, single-objective optimization, and weighted-sum optimization using Walmart retail and Royal Air Force spare parts data.
- Identifies asymmetric trade-offs where prioritizing forecast accuracy yields notable accuracy gains, whereas prioritizing inventory cost offers limited additional cost savings.

## Limitations

Potential advantages of Pareto improvements are not fully realized after solution selection, though selected combinations retain favorable performance relative to weighted-sum benchmarks.

## Key Concepts

- [[multi-objective-probabilistic-forecast-combination]]: A multi-objective optimization framework for probabilistic forecast combination that jointly optimizes statistical forecast accuracy and inventory decision performance.

## Archivist Review

The central concept of multi-objective probabilistic forecast combination is approved as it is already present in the vault and represents a clear, reusable methodological contribution bridging forecasting and downstream optimization. The open question is rejected because it duplicates existing vault entries regarding non-stationary demand and multi-objective optimization challenges. No datasets qualified for standalone vault entry as they are standard empirical benchmarks used across retail and military supply chain literature.

### Approved Concepts
- Multi-Objective Probabilistic Forecast Combination: Bridges probabilistic forecasting and operational decision-making by jointly optimizing statistical accuracy and decision performance under nonlinear cost structures.

### Rejected Candidates
- [open_question] Scalable and Dynamic Multi-Objective Forecasting (`scalable-dynamic-moo-forecasting`) - duplicate_existing: Overlaps with existing non-stationary demand and multi-objective adaptation themes while bundling multiple distinct future work directions.

## Links

- [Abstract](https://arxiv.org/abs/2606.04900)
- [PDF](https://arxiv.org/pdf/2606.04900)

