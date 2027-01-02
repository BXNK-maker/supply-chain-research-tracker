---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Multi-objective probabilistic forecast combination for inventory demand"
description: "This paper introduces a multi-objective probabilistic forecast combination framework for inventory demand that jointly optimizes statistical forecast accuracy and downstream inventory decision performance. By generating non-dominated candidate solutions, the approach enables decision-makers to navigate trade-offs under nonlinear cost structures. Empirical evaluations on Walmart retail and Royal Air Force spare parts data demonstrate Pareto improvements over traditional single-objective benchmarks, alongside insights into asymmetric trade-offs during solution selection."
resource: "https://arxiv.org/abs/2606.04900"
tags:
  - "demand-forecasting"
  - "inventory-management"
  - "time-series"
timestamp: "2027-01-02T11:57:25Z"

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
    description: "A forecasting framework that jointly optimizes statistical forecast accuracy and downstream inventory decision performance using multi-objective optimization."
datasets:
  []
open_questions:
  - name: "scalable-multi-period-inventory-moo"
    description: "Future research needs to explore alternative multi-objective optimization algorithms to enhance computational efficiency and scalability, extend the framework beyond single-period newsvendor structures to complex multi-period or multi-echelon inventory systems, and investigate dynamic or time-varying Pareto solutions in non-stationary demand environments."
skill: "GeneralMLSkill"
processed_at: "2027-01-02T11:57:25Z"
created_at: "2027-01-02T11:57:25Z"
---

# Multi-objective probabilistic forecast combination for inventory demand

**Authors**: Shengjie Wang, Yanfei Kang, Evangelos Spiliotis, Fotios Petropoulos
**Date**: 2026-12-26
**Paper ID**: [openalex:2606.04900](https://arxiv.org/abs/2606.04900)

## Summary

This paper introduces a multi-objective probabilistic forecast combination framework for inventory demand that jointly optimizes statistical forecast accuracy and downstream inventory decision performance. By generating non-dominated candidate solutions, the approach enables decision-makers to navigate trade-offs under nonlinear cost structures. Empirical evaluations on Walmart retail and Royal Air Force spare parts data demonstrate Pareto improvements over traditional single-objective benchmarks, alongside insights into asymmetric trade-offs during solution selection.

## Key Contributions

- Proposes a multi-objective probabilistic forecast combination framework that jointly considers statistical forecast accuracy and inventory decision performance.
- Generates non-dominated candidate combinations allowing decision-makers to select actionable solutions based on operational preferences.
- Demonstrates Pareto improvements over individual models, simple averaging, and single-objective optimization using Walmart retail and Royal Air Force spare parts data.
- Identifies asymmetric trade-offs where prioritizing forecast accuracy yields notable gains, while prioritizing inventory cost provides limited additional savings.

## Limitations

Potential Pareto advantages of the multi-objective framework are not fully realized after final solution selection.

## Open Questions & Future Work

- [[scalable-multi-period-inventory-moo]]

## Key Concepts

- [[multi-objective-probabilistic-forecast-combination]]: A forecasting framework that jointly optimizes statistical forecast accuracy and downstream inventory decision performance using multi-objective optimization.

## Archivist Review

Approved the core concept of multi-objective probabilistic forecast combination and the open question regarding scalable multi-period inventory MOO and computational overhead in decision-focused forecasting. Datasets were rejected as routine domain benchmarks.

### Approved Concepts
- Multi-objective probabilistic forecast combination: Proposes a novel paradigm shifting forecast combination from pure statistical loss minimization to joint optimization with downstream decision performance.

### Approved Open Questions
- Scalable Multi-Period Inventory MOO: Addressing computational overhead and extending static single-period frameworks to dynamic multi-echelon systems are critical steps for deploying decision-focused forecast combination methods in large-scale, real-time supply chain environments.

## Links

- [Abstract](https://arxiv.org/abs/2606.04900)
- [PDF](https://arxiv.org/pdf/2606.04900)

