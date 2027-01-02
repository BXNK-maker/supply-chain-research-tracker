---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "An FTTE-LGBM-RL Model for Irregular Electricity Price Forecasting"
description: "This paper introduces the FTTE-LGBM-RL model to address the challenges of irregular electricity price forecasting, which is characterized by weak periodicity and sudden price spikes. The framework integrates a feature representation component (FTTE), a base forecaster (LGBM), and a reinforcement learning (RL) error-correction module. Empirical evaluations show that incorporating linear residual correction into this framework significantly improves forecasting metrics such as MSE, RMSE, MAE, and R-squared."
resource: "https://arxiv.org/abs/2612.41735"
tags:
  - "demand-forecasting"
  - "time-series"
timestamp: "2027-01-02T11:57:15Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Wei Lu"
  - literal: "Yuming Li"
  - literal: "Jay Wang"
  - literal: "Tek Tjing Lie"
  - literal: "Siwen Xiao"
issued:
  date-parts:
    - [2026, 12, 25]

# Domain-specific custom fields
paper_id: "2612.41735"
paper_source: "openalex"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2027-01-02T11:57:15Z"
created_at: "2027-01-02T11:57:15Z"
---

# An FTTE-LGBM-RL Model for Irregular Electricity Price Forecasting

**Authors**: Wei Lu, Yuming Li, Jay Wang, Tek Tjing Lie, Siwen Xiao
**Date**: 2026-12-25
**Paper ID**: [openalex:2612.41735](https://arxiv.org/abs/2612.41735)

## Summary

This paper introduces the FTTE-LGBM-RL model to address the challenges of irregular electricity price forecasting, which is characterized by weak periodicity and sudden price spikes. The framework integrates a feature representation component (FTTE), a base forecaster (LGBM), and a reinforcement learning (RL) error-correction module. Empirical evaluations show that incorporating linear residual correction into this framework significantly improves forecasting metrics such as MSE, RMSE, MAE, and R-squared.

## Key Contributions

- Proposed the FTTE-LGBM-RL model integrating feature representation, base forecasting, and residual correction for irregular electricity price forecasting.
- Demonstrated that combining FTTE and LGBM with linear residual correction reduces MSE by 4.03%, RMSE by 2.03%, and MAE by 16.36% compared to initial forecasts incorporating demand information.
- Evaluated different feature layer selections, fusion weights, and residual correction methods, identifying optimal weighting configurations for price and demand forecasting.

## Limitations

Evaluated on specific irregular electricity price datasets; generalizability to other volatile commodity markets remains to be explored.

## Archivist Review

No central reusable machine learning concepts or datasets met the rigorous criteria for vault note creation.

## Links

- [Abstract](https://arxiv.org/abs/2612.41735)
- [PDF](https://arxiv.org/pdf/2612.41735)

