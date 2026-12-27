---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Short-term multi-region electricity demand forecasting using multitasking weight-tied recursive networks with deep ensembling"
description: "The paper introduces the Recursive Multitask Network (Rec.MTR), a parameter-efficient architecture for multi-region, multi-horizon electricity demand forecasting that avoids negative transfer by employing weight-tied recursive blocks and feature-wise linear modulation conditioning instead of mixture-of-experts routing. Evaluated on five Australian NEM regions, a single Rec.MTR model reduces average test error by 52% compared to per-region baselines, while a deep ensemble version (DE-Rec.MTR) achieves top-tier accuracy and calibrated uncertainty estimates with minimal parameter overhead."
resource: "https://arxiv.org/abs/2612.29763"
tags:
  - "time-series"
  - "demand-forecasting"
timestamp: "2026-12-27T11:34:47Z"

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
    description: "A multitask neural network architecture that uses weight-tied recursive blocks and feature-wise linear modulation conditioning to forecast multi-region electricity demand without negative transfer."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-27T11:34:47Z"
created_at: "2026-12-27T11:34:47Z"
---

# Short-term multi-region electricity demand forecasting using multitasking weight-tied recursive networks with deep ensembling

**Authors**: Ammar Mansoor Kamoona, Hui Song, Mahdi Jalili, Peter McTaggart, Xinghuo Yu
**Date**: 2026-12-17
**Paper ID**: [openalex:2612.29763](https://arxiv.org/abs/2612.29763)

## Summary

The paper introduces the Recursive Multitask Network (Rec.MTR), a parameter-efficient architecture for multi-region, multi-horizon electricity demand forecasting that avoids negative transfer by employing weight-tied recursive blocks and feature-wise linear modulation conditioning instead of mixture-of-experts routing. Evaluated on five Australian NEM regions, a single Rec.MTR model reduces average test error by 52% compared to per-region baselines, while a deep ensemble version (DE-Rec.MTR) achieves top-tier accuracy and calibrated uncertainty estimates with minimal parameter overhead.

## Key Contributions

- Introduced the Recursive Multitask Network (Rec.MTR) utilizing weight-tied recursive blocks and gated residual updates to perform multi-region, multi-horizon electricity demand forecasting without negative transfer.
- Achieved a 52% reduction in average test error compared to per-region baselines on five Australian NEM regions using a single lightweight model of approximately 17,500 parameters.
- Demonstrated that deep ensembling (DE-Rec.MTR with N=5) attains superior accuracy across all forecast horizons and region-horizon settings while providing calibrated uncertainty estimates.
- Confirmed strictly positive transfer across all twenty region-horizon cells through per-region transfer analysis, outperforming standard multitask backbones that suffer from negative transfer.

## Limitations

Evaluated specifically on electricity demand forecasting across five Australian NEM regions; scalability to larger regional grids remains to be explored.

## Key Concepts

- [[recursive-multitask-network]]: A multitask neural network architecture that uses weight-tied recursive blocks and feature-wise linear modulation conditioning to forecast multi-region electricity demand without negative transfer.

## Archivist Review

Approved the core concept 'recursive-multitask-network' as it is already present in the vault and represents a distinct architectural approach for multi-region forecasting. No new open questions or datasets met the rigorous standards for permanent vault notes.

### Approved Concepts
- Recursive Multitask Network: Rec.MTR replaces traditional expert routing with weight-tied recursive blocks and gated residual updates to capture shared patterns across interconnected regions without negative transfer.

## Links

- [Abstract](https://arxiv.org/abs/2612.29763)
- [PDF](https://arxiv.org/pdf/2612.29763)

