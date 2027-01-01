---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "An FTTE-LGBM-RL Model for Irregular Electricity Price Forecasting"
description: "This paper introduces an integrated FTTE-LGBM-RL model to address the challenges of irregular electricity price forecasting, which involves weak periodicity, stochastic fluctuations, and sudden price spikes. The framework utilizes FTTE for feature representation, LightGBM (LGBM) for base forecasting, and a reinforcement learning (RL) component for residual error correction. Experimental results show that linear residual correction significantly improves accuracy, reducing MSE, RMSE, and MAE compared to baseline methods."
resource: "https://arxiv.org/abs/2612.41735"
tags:
  - "time-series"
  - "demand-forecasting"
  - "reinforcement-learning"
timestamp: "2027-01-01T13:24:24Z"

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
processed_at: "2027-01-01T13:24:24Z"
created_at: "2027-01-01T13:24:24Z"
---

# An FTTE-LGBM-RL Model for Irregular Electricity Price Forecasting

**Authors**: Wei Lu, Yuming Li, Jay Wang, Tek Tjing Lie, Siwen Xiao
**Date**: 2026-12-25
**Paper ID**: [openalex:2612.41735](https://arxiv.org/abs/2612.41735)

## Summary

This paper introduces an integrated FTTE-LGBM-RL model to address the challenges of irregular electricity price forecasting, which involves weak periodicity, stochastic fluctuations, and sudden price spikes. The framework utilizes FTTE for feature representation, LightGBM (LGBM) for base forecasting, and a reinforcement learning (RL) component for residual error correction. Experimental results show that linear residual correction significantly improves accuracy, reducing MSE, RMSE, and MAE compared to baseline methods.

## Key Contributions

- Proposes an integrated FTTE-LGBM-RL model for forecasting irregular electricity prices characterized by weak periodicity, stochastic fluctuations, and price spikes.
- Combines feature representation learning via FTTE, base forecasting via LightGBM (LGBM), and residual correction via a reinforcement learning (RL) component.
- Demonstrates that linear residual correction reduces MSE, RMSE, and MAE by 4.03%, 2.03%, and 16.36% respectively, while improving R2 by 1.24% compared to initial price forecasts incorporating demand information.

## Archivist Review

No concepts or datasets met the strict criteria for standalone archival notes.

## Links

- [Abstract](https://arxiv.org/abs/2612.41735)
- [PDF](https://arxiv.org/pdf/2612.41735)

