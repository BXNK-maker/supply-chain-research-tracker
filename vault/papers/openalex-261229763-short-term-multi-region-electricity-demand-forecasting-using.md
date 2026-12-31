---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Short-term multi-region electricity demand forecasting using multitasking weight-tied recursive networks with deep ensembling"
description: "This paper proposes the Recursive Multitask Network (Rec.MTR) for short-term multi-region electricity demand forecasting, replacing complex expert routing with weight-tied recursive blocks and gated residual updates. By integrating feature-wise linear modulation conditioning and dedicated prediction heads, the model successfully avoids negative transfer across interconnected regions. Evaluated on five Australian NEM regions, a single compact Rec.MTR model significantly outperforms per-region baselines, while its deep ensemble variant (DE-Rec.MTR) delivers superior accuracy and well-calibrated uncertainty estimates with high parameter efficiency."
resource: "https://arxiv.org/abs/2612.29763"
tags:
  - "demand-forecasting"
  - "time-series"
  - "machine-learning"
timestamp: "2026-12-31T12:54:54Z"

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
processed_at: "2026-12-31T12:54:54Z"
created_at: "2026-12-31T12:54:54Z"
---

# Short-term multi-region electricity demand forecasting using multitasking weight-tied recursive networks with deep ensembling

**Authors**: Ammar Mansoor Kamoona, Hui Song, Mahdi Jalili, Peter McTaggart, Xinghuo Yu
**Date**: 2026-12-17
**Paper ID**: [openalex:2612.29763](https://arxiv.org/abs/2612.29763)

## Summary

This paper proposes the Recursive Multitask Network (Rec.MTR) for short-term multi-region electricity demand forecasting, replacing complex expert routing with weight-tied recursive blocks and gated residual updates. By integrating feature-wise linear modulation conditioning and dedicated prediction heads, the model successfully avoids negative transfer across interconnected regions. Evaluated on five Australian NEM regions, a single compact Rec.MTR model significantly outperforms per-region baselines, while its deep ensemble variant (DE-Rec.MTR) delivers superior accuracy and well-calibrated uncertainty estimates with high parameter efficiency.

## Key Contributions

- Introduced the Recursive Multitask Network (Rec.MTR) which replaces expert routing with weight-tied recursive blocks and gated residual updates for multi-region, multi-horizon electricity demand forecasting.
- Utilized feature-wise linear modulation conditioning and dedicated prediction heads per region, achieving strictly positive transfer across all tested regions and horizons without negative transfer.
- Demonstrated that a single model (N = 1, ~17,500 parameters) reduces average test error of per-region baselines by 52% on five Australian NEM regions over three months of half-hourly data.
- Achieved state-of-the-art accuracy and calibrated uncertainty estimates using a small deep ensemble (DE-Rec.MTR, N = 5, ~87,500 parameters) across twenty region-horizon settings.

## Limitations

Evaluated specifically on five Australian NEM regions for short-term electricity load demand forecasting.

## Key Concepts

- [[recursive-multitask-network]]: A parameter-efficient multitask network that uses weight-tied recursive blocks and feature-wise linear modulation to perform multi-region electricity demand forecasting without negative transfer.

## Archivist Review

Approved the core architecture concept 'Recursive Multitask Network' as a distinct, reusable pattern for mitigating negative transfer in multi-task time-series forecasting via weight-tied recursive blocks and feature-wise linear modulation conditioning. Rejected both open questions as routine domain extensions and scaling requests that lack deep conceptual bottlenecks.

### Approved Concepts
- Recursive Multitask Network: Rec.MTR replaces expert routing with weight-tied recursive blocks and gated residual updates to prevent negative transfer in multi-region demand forecasting.

### Rejected Candidates
- [open_question] Generalizing Multitask Gains Across Regions (`generalizing-multitask-gains-across-regions`) - low_impact: The question describes routine future experiments scaling to more regions and features without identifying a distinct conceptual bottleneck.
- [open_question] Extending Recursive Backbones to Multifeeder Forecasting (`extending-recursive-backbones-to-multifeeder-forecasting`) - low_impact: This is a standard domain-transfer application proposal rather than an explicit, deep methodological research question.

## Links

- [Abstract](https://arxiv.org/abs/2612.29763)
- [PDF](https://arxiv.org/pdf/2612.29763)

