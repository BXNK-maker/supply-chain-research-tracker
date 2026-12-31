---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "An FTTE-LGBM-RL Model for Irregular Electricity Price Forecasting"
description: "This study proposes an FTTE-LGBM-RL model designed to tackle the challenges of irregular electricity price forecasting, which involves weak periodicity, stochastic fluctuations, and sudden price spikes. The framework combines feature representation learning via FTTE, base forecasting using LGBM, and residual error adjustment through a reinforcement learning or residual correction component. Experimental evaluations demonstrate that linear residual correction effectively improves forecasting accuracy by significantly reducing standard error metrics compared to initial price forecasts."
resource: "https://arxiv.org/abs/2612.41735"
tags:
  - "demand-forecasting"
  - "time-series"
timestamp: "2026-12-31T12:55:06Z"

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
processed_at: "2026-12-31T12:55:06Z"
created_at: "2026-12-31T12:55:06Z"
---

# An FTTE-LGBM-RL Model for Irregular Electricity Price Forecasting

**Authors**: Wei Lu, Yuming Li, Jay Wang, Tek Tjing Lie, Siwen Xiao
**Date**: 2026-12-25
**Paper ID**: [openalex:2612.41735](https://arxiv.org/abs/2612.41735)

## Summary

This study proposes an FTTE-LGBM-RL model designed to tackle the challenges of irregular electricity price forecasting, which involves weak periodicity, stochastic fluctuations, and sudden price spikes. The framework combines feature representation learning via FTTE, base forecasting using LGBM, and residual error adjustment through a reinforcement learning or residual correction component. Experimental evaluations demonstrate that linear residual correction effectively improves forecasting accuracy by significantly reducing standard error metrics compared to initial price forecasts.

## Key Contributions

- Proposes an FTTE-LGBM-RL model integrating feature representation, base forecasting, and residual correction for irregular electricity price forecasting.
- Demonstrates that linear residual correction on top of the FTTE and LGBM framework reduces MSE, RMSE, and MAE by approximately 4.03%, 2.03%, and 16.36%, while increasing R2 by about 1.24%.
- Evaluates feature layer selection, feature fusion, feature weighting, and various residual correction methods to identify optimal configurations for electricity price and demand forecasting.

## Links

- [Abstract](https://arxiv.org/abs/2612.41735)
- [PDF](https://arxiv.org/pdf/2612.41735)

