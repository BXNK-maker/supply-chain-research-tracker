---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Short-term multi-region electricity demand forecasting using multitasking weight-tied recursive networks with deep ensembling"
description: "The paper introduces the Recursive Multitask Network (Rec.MTR) to address short-term, multi-region electricity demand forecasting without incurring negative transfer or requiring complex mixture-of-experts routing. By combining a shared LSTM encoder with weight-tied recursive blocks, gated residual updates, and feature-wise linear modulation conditioning, Rec.MTR captures shared spatial-temporal patterns across interconnected regions with high parameter efficiency. Evaluated on five Australian NEM regions, a single compact model substantially outperforms per-region baselines, while deep ensembling yields superior forecasting accuracy and calibrated uncertainty estimates."
resource: "https://arxiv.org/abs/2612.29763"
tags:
  - "time-series"
  - "demand-forecasting"
  - "machine-learning"
timestamp: "2026-12-28T13:58:06Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Ammar Mansoor Kamoona"
  - literal: "Hui Song"
  - literal: "Mahdi Jalili"
  - literal: "Peter McTaggart"
  - literal: "Xinghuo Yu"
issued:
  date-parts:
    - [2026, 12, 17]

# Domain-specific custom fields
paper_id: "2612.29763"
paper_source: "openalex"
architectures:
  []
concepts:
  - name: "recursive-multitask-network"
    description: "A parameter-efficient multitask network that uses weight-tied recursive blocks and feature-wise linear modulation to perform multi-region electricity demand forecasting without negative transfer."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-28T13:58:06Z"
created_at: "2026-12-28T13:58:06Z"
---

# Short-term multi-region electricity demand forecasting using multitasking weight-tied recursive networks with deep ensembling

**Authors**: Ammar Mansoor Kamoona, Hui Song, Mahdi Jalili, Peter McTaggart, Xinghuo Yu
**Date**: 2026-12-17
**Paper ID**: [openalex:2612.29763](https://arxiv.org/abs/2612.29763)

## Summary

The paper introduces the Recursive Multitask Network (Rec.MTR) to address short-term, multi-region electricity demand forecasting without incurring negative transfer or requiring complex mixture-of-experts routing. By combining a shared LSTM encoder with weight-tied recursive blocks, gated residual updates, and feature-wise linear modulation conditioning, Rec.MTR captures shared spatial-temporal patterns across interconnected regions with high parameter efficiency. Evaluated on five Australian NEM regions, a single compact model substantially outperforms per-region baselines, while deep ensembling yields superior forecasting accuracy and calibrated uncertainty estimates.

## Key Contributions

- Introduces the Recursive Multitask Network (Rec.MTR), which replaces expert routing with weight-tied recursive blocks and gated residual updates to prevent negative transfer across regions.
- Employs feature-wise linear modulation conditioning alongside dedicated prediction heads for each region to capture shared patterns while maintaining region-specific accuracy.
- Achieves a 52% reduction in average test error compared to per-region baselines on five Australian NEM regions over three months of half-hourly data with a single model of approximately 17,500 parameters.
- Demonstrates that deep ensembling of five models (DE-Rec.MTR) achieves the lowest error across all four forecast horizons and in 16 of 20 region-horizon settings while providing calibrated uncertainty estimates with a total parameter count comparable to single-region models.

## Limitations

Evaluated specifically on five Australian NEM regions; generalization to other power grids with different scale and volatility characteristics remains to be explored.

## Key Concepts

- [[recursive-multitask-network]]: A parameter-efficient multitask network that uses weight-tied recursive blocks and feature-wise linear modulation to perform multi-region electricity demand forecasting without negative transfer.

## Archivist Review

The concept 'recursive-multitask-network' is already present in the existing vault, so it was approved and linked via its canonical slug. No datasets or open questions met the strict standalone criteria.

### Approved Concepts
- Recursive Multitask Network: It replaces expert routing with weight-tied recursive blocks and gated residual updates to prevent negative transfer in multi-region demand forecasting.

## Links

- [Abstract](https://arxiv.org/abs/2612.29763)
- [PDF](https://arxiv.org/pdf/2612.29763)

