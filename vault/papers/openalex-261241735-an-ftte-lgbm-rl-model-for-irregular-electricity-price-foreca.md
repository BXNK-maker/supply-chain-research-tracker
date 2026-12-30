---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "An FTTE-LGBM-RL Model for Irregular Electricity Price Forecasting"
description: "This paper proposes an FTTE-LGBM-RL hybrid model to address the challenges of irregular electricity price forecasting, which exhibits weak periodicity and sudden spikes. The approach integrates feature representation learning via FTTE, base forecasting via LightGBM, and error correction components. Experimental results show that combining feature layer selection, weighting, and linear residual correction significantly reduces prediction errors compared to baseline models."
resource: "https://arxiv.org/abs/2612.41735"
tags:
  - "demand-forecasting"
  - "time-series"
timestamp: "2026-12-30T12:37:22Z"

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
processed_at: "2026-12-30T12:37:22Z"
created_at: "2026-12-30T12:37:22Z"
---

# An FTTE-LGBM-RL Model for Irregular Electricity Price Forecasting

**Authors**: Wei Lu, Yuming Li, Jay Wang, Tek Tjing Lie, Siwen Xiao
**Date**: 2026-12-25
**Paper ID**: [openalex:2612.41735](https://arxiv.org/abs/2612.41735)

## Summary

This paper proposes an FTTE-LGBM-RL hybrid model to address the challenges of irregular electricity price forecasting, which exhibits weak periodicity and sudden spikes. The approach integrates feature representation learning via FTTE, base forecasting via LightGBM, and error correction components. Experimental results show that combining feature layer selection, weighting, and linear residual correction significantly reduces prediction errors compared to baseline models.

## Key Contributions

- Proposed an FTTE-LGBM-RL integrated framework for irregular electricity price forecasting characterized by weak periodicity and sudden price spikes.
- Combined multi-layer feature representation with LightGBM base forecasting and reinforcement learning / residual correction mechanisms.
- Demonstrated through experiments that linear residual correction on top of feature-fused price and demand models reduces MSE, RMSE, and MAE by 4.03%, 2.03%, and 16.36%, respectively.

## Limitations

Evaluated primarily on specific irregular electricity pricing and demand datasets; requires careful tuning of layer weighting and residual correction configurations.

## Links

- [Abstract](https://arxiv.org/abs/2612.41735)
- [PDF](https://arxiv.org/pdf/2612.41735)

