---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Multi-objective probabilistic forecast combination for inventory demand"
description: "This paper proposes a multi-objective probabilistic forecast combination framework that jointly optimizes statistical accuracy and downstream inventory decision performance under nonlinear cost structures. By generating non-dominated candidate combinations, decision-makers can select actionable solutions according to operational preferences. Empirical evaluations on Walmart retail and Royal Air Force spare parts data demonstrate significant Pareto improvements over single-objective and weighted-sum baselines."
resource: "https://arxiv.org/abs/2606.04900"
tags:
  - "demand-forecasting"
  - "inventory-management"
  - "time-series"
timestamp: "2026-12-29T13:22:23Z"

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
    description: "A probabilistic forecast combination framework that jointly optimizes statistical forecast accuracy and downstream inventory decision performance on non-dominated Pareto frontiers."
datasets:
  []
open_questions:
  - name: "dynamic-pareto-solutions-nonstationary-demand"
    description: "The framework relies on a fixed validation window for weight estimation, which may be sensitive to structural changes in demand patterns. Future work should explore dynamic, time-varying Pareto solutions and adaptive weighting mechanisms to handle non-stationary demand environments effectively."
skill: "GeneralMLSkill"
processed_at: "2026-12-29T13:22:23Z"
created_at: "2026-12-29T13:22:23Z"
---

# Multi-objective probabilistic forecast combination for inventory demand

**Authors**: Shengjie Wang, Yanfei Kang, Evangelos Spiliotis, Fotios Petropoulos
**Date**: 2026-12-26
**Paper ID**: [openalex:2606.04900](https://arxiv.org/abs/2606.04900)

## Summary

This paper proposes a multi-objective probabilistic forecast combination framework that jointly optimizes statistical accuracy and downstream inventory decision performance under nonlinear cost structures. By generating non-dominated candidate combinations, decision-makers can select actionable solutions according to operational preferences. Empirical evaluations on Walmart retail and Royal Air Force spare parts data demonstrate significant Pareto improvements over single-objective and weighted-sum baselines.

## Key Contributions

- Proposes a multi-objective probabilistic forecast combination framework that jointly optimizes statistical forecast accuracy and inventory decision performance.
- Generates non-dominated candidate combinations allowing actionable solution selection based on decision-maker preferences.
- Demonstrates Pareto improvements over individual models, simple averaging, single-objective optimization, and weighted-sum optimization using Walmart retail data and Royal Air Force spare parts data.

## Limitations

Potential advantages identified in Pareto frontiers are not fully realized after solution selection, and solution selection exhibits asymmetric trade-offs between forecast accuracy and inventory cost savings.

## Open Questions & Future Work

- [[dynamic-pareto-solutions-nonstationary-demand]]

## Key Concepts

- [[multi-objective-probabilistic-forecast-combination]]: A probabilistic forecast combination framework that jointly optimizes statistical forecast accuracy and downstream inventory decision performance on non-dominated Pareto frontiers.

## Archivist Review

Approved one central concept representing the paper's main methodological framework and one specific open question regarding dynamic Pareto solutions under non-stationary demand. Rejected computational scalability as a routine optimization bottleneck.

### Approved Concepts
- Multi-Objective Probabilistic Forecast Combination: Directly captures the core conceptual contribution of the paper, linking statistical forecasting accuracy with operational inventory decision performance under nonlinear cost structures.

### Approved Open Questions
- Dynamic Pareto Solutions in Non-Stationary Demand: Real-world retail demand is highly non-stationary, making adaptive and time-varying weight estimation crucial for maintaining forecast and inventory performance.

### Rejected Candidates
- [open_question] Scalable Multi-Objective Optimization (`scalable-multi-objective-optimization-inventory`) - low_impact: General computational efficiency and heuristic tuning overhead are routine bottlenecks for multi-objective optimization methods rather than specific structural algorithmic limits.

## Links

- [Abstract](https://arxiv.org/abs/2606.04900)
- [PDF](https://arxiv.org/pdf/2606.04900)

