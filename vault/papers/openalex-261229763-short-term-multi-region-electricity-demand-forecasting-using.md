---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Short-term multi-region electricity demand forecasting using multitasking weight-tied recursive networks with deep ensembling"
description: "The paper introduces the Recursive Multitask Network (Rec.MTR) for multi-region, multi-horizon electricity demand forecasting, replacing traditional mixture-of-experts routing with weight-tied recursive blocks and gated residual updates. Combined with feature-wise linear modulation and deep ensembling (DE-Rec.MTR), the approach eliminates negative transfer across multiple Australian NEM regions while maintaining a highly compact parameter footprint."
resource: "https://arxiv.org/abs/2612.29763"
tags:
  - "time-series"
  - "demand-forecasting"
timestamp: "2026-12-26T11:26:15Z"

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
    description: "A multitask neural network architecture featuring weight-tied recursive blocks and gated residual updates for multi-region, multi-horizon electricity demand forecasting."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-26T11:26:15Z"
created_at: "2026-12-26T11:26:15Z"
---

# Short-term multi-region electricity demand forecasting using multitasking weight-tied recursive networks with deep ensembling

**Authors**: Ammar Mansoor Kamoona, Hui Song, Mahdi Jalili, Peter McTaggart, Xinghuo Yu
**Date**: 2026-12-17
**Paper ID**: [openalex:2612.29763](https://arxiv.org/abs/2612.29763)

## Summary

The paper introduces the Recursive Multitask Network (Rec.MTR) for multi-region, multi-horizon electricity demand forecasting, replacing traditional mixture-of-experts routing with weight-tied recursive blocks and gated residual updates. Combined with feature-wise linear modulation and deep ensembling (DE-Rec.MTR), the approach eliminates negative transfer across multiple Australian NEM regions while maintaining a highly compact parameter footprint.

## Key Contributions

- Introduces the Recursive Multitask Network (Rec.MTR), which replaces expert routing with weight-tied recursive blocks and gated residual updates for multi-region electricity demand forecasting.
- Achieves a 52% reduction in average test error compared to per-region baselines using a single model with approximately 17,500 parameters on five Australian NEM regions.
- Demonstrates that deep ensembling of five models (DE-Rec.MTR) achieves the lowest error across all forecast horizons and 16 of 20 region-horizon settings while avoiding negative transfer.

## Limitations

Evaluated specifically on electricity demand forecasting across five Australian NEM regions; generalization to other spatio-temporal domains remains to be explored.

## Key Concepts

- [[recursive-multitask-network]]: A multitask neural network architecture featuring weight-tied recursive blocks and gated residual updates for multi-region, multi-horizon electricity demand forecasting.

## Archivist Review

Approved the core 'Recursive Multitask Network' concept as a distinct and reusable architectural pattern replacing mixture-of-experts routing with weight-tied recursion. Rejected both open questions as routine applications and scaling extensions rather than fundamental open bottlenecks.

### Approved Concepts
- Recursive Multitask Network: Replaces expert routing with weight-tied recursive blocks and gated residual updates for multi-region forecasting.

### Rejected Candidates
- [open_question] Scaling Multitask Forecasting to Regions and Features (`scaling-multitask-forecasting-regions-features`) - not_novel: Standard future work on scaling datasets and input features without identifying a distinct foundational bottleneck.
- [open_question] Extending Recursive Backbones to Multi-Building Forecasting (`extending-recursive-backbones-multi-building-forecasting`) - low_impact: Domain transfer application request rather than an enduring technical or theoretical bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2612.29763)
- [PDF](https://arxiv.org/pdf/2612.29763)

