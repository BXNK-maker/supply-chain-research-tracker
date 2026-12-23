---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Short-term multi-region electricity demand forecasting using multitasking weight-tied recursive networks with deep ensembling"
description: "This paper proposes the Recursive Multitask Network (Rec.MTR) for short-term, multi-region, multi-horizon electricity demand forecasting. By replacing traditional mixture-of-experts routing with weight-tied recursive blocks and gated residual updates, Rec.MTR effectively captures shared patterns across interconnected regions while completely avoiding negative transfer. Evaluated on five Australian NEM regions, a single model substantially reduces test error compared to per-region baselines, and deep ensembling further improves forecasting accuracy and provides calibrated uncertainty estimates with minimal parameter overhead."
resource: "https://arxiv.org/abs/2612.29763"
tags:
  - "time-series"
  - "demand-forecasting"
  - "multi-agent-reinforcement-learning"
timestamp: "2026-12-23T12:09:34Z"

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
    description: "A parameter-efficient recursive multitask network that replaces expert routing with weight-tied recursive blocks and gated residual updates for multi-region electricity demand forecasting."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-23T12:09:34Z"
created_at: "2026-12-23T12:09:34Z"
---

# Short-term multi-region electricity demand forecasting using multitasking weight-tied recursive networks with deep ensembling

**Authors**: Ammar Mansoor Kamoona, Hui Song, Mahdi Jalili, Peter McTaggart, Xinghuo Yu
**Date**: 2026-12-17
**Paper ID**: [openalex:2612.29763](https://arxiv.org/abs/2612.29763)

## Summary

This paper proposes the Recursive Multitask Network (Rec.MTR) for short-term, multi-region, multi-horizon electricity demand forecasting. By replacing traditional mixture-of-experts routing with weight-tied recursive blocks and gated residual updates, Rec.MTR effectively captures shared patterns across interconnected regions while completely avoiding negative transfer. Evaluated on five Australian NEM regions, a single model substantially reduces test error compared to per-region baselines, and deep ensembling further improves forecasting accuracy and provides calibrated uncertainty estimates with minimal parameter overhead.

## Key Contributions

- Introduced the Recursive Multitask Network (Rec.MTR), which replaces expert routing with weight-tied recursive blocks and gated residual updates for multi-region electricity demand forecasting.
- Demonstrated that Rec.MTR at N=1 (approx. 17,500 parameters) reduces average test error of per-region baselines by 52% across five Australian NEM regions over three months of half-hourly data.
- Achieved superior accuracy and calibrated uncertainty estimates using deep ensembling (DE-Rec.MTR) with five independently trained copies totalling around 87,500 parameters.
- Confirmed strictly positive transfer across all twenty region-horizon cells via per-region transfer analysis, avoiding the negative transfer observed in standard multitask backbones.

## Key Concepts

- [[recursive-multitask-network]]: A parameter-efficient recursive multitask network that replaces expert routing with weight-tied recursive blocks and gated residual updates for multi-region electricity demand forecasting.

## Archivist Review

The concept 'recursive-multitask-network' is already present in the vault, so it was reused. The proposed open question was rejected as routine evaluation expansion without a novel structural bottleneck. No datasets met the strict novelty and reuse criteria.

### Approved Concepts
- Recursive Multitask Network: It introduces a novel architecture that replaces expert routing with weight-tied recursive blocks and gated residual updates to handle multi-region electricity demand forecasting without negative transfer.

### Rejected Candidates
- [open_question] Generalization of Multitask Demand Forecasting (`multitask-demand-forecasting-generalization`) - low_impact: Routine evaluation extension request covering longer time series and more regions without a specific formal bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2612.29763)
- [PDF](https://arxiv.org/pdf/2612.29763)

