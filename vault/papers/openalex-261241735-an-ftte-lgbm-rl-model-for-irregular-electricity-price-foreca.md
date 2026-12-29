---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "An FTTE-LGBM-RL Model for Irregular Electricity Price Forecasting"
description: "This paper introduces an integrated FTTE-LGBM-RL model to improve irregular electricity price forecasting by combining feature representation learning, base forecasting, and residual error correction via reinforcement learning. Experiments demonstrate that linear residual correction significantly reduces prediction errors such as MSE, RMSE, and MAE while improving R2. The findings highlight the effectiveness of appropriate feature fusion, weighting, and residual correction in capturing weak periodicity, stochastic fluctuations, and sudden price spikes."
resource: "https://arxiv.org/abs/2612.41735"
tags:
  - "demand-forecasting"
  - "time-series"
  - "machine-learning"
timestamp: "2026-12-29T13:21:27Z"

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
processed_at: "2026-12-29T13:21:27Z"
created_at: "2026-12-29T13:21:27Z"
---

# An FTTE-LGBM-RL Model for Irregular Electricity Price Forecasting

**Authors**: Wei Lu, Yuming Li, Jay Wang, Tek Tjing Lie, Siwen Xiao
**Date**: 2026-12-25
**Paper ID**: [openalex:2612.41735](https://arxiv.org/abs/2612.41735)

## Summary

This paper introduces an integrated FTTE-LGBM-RL model to improve irregular electricity price forecasting by combining feature representation learning, base forecasting, and residual error correction via reinforcement learning. Experiments demonstrate that linear residual correction significantly reduces prediction errors such as MSE, RMSE, and MAE while improving R2. The findings highlight the effectiveness of appropriate feature fusion, weighting, and residual correction in capturing weak periodicity, stochastic fluctuations, and sudden price spikes.

## Key Contributions

- Proposed an integrated FTTE-LGBM-RL model for irregular electricity price forecasting to handle weak periodicity, stochastic fluctuations, and sudden price spikes.
- Demonstrated that linear residual correction reduces MSE by 4.03%, RMSE by 2.03%, and MAE by 16.36%, while increasing R2 by 1.24% compared to initial forecasts.
- Evaluated feature layer selection, fusion, weighting, and residual correction methods, establishing optimal configuration weights of 3 for electricity price and 6 for demand forecasting.

## Limitations

The study evaluates performance on specific irregular electricity price and demand datasets without exploring scaling limitations across diverse liberalized electricity markets.

## Archivist Review

No concepts or datasets met the strict criteria for standalone vault entries.

## Links

- [Abstract](https://arxiv.org/abs/2612.41735)
- [PDF](https://arxiv.org/pdf/2612.41735)

