---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Short-term multi-region electricity demand forecasting using multitasking weight-tied recursive networks with deep ensembling"
description: "This paper proposes the Recursive Multitask Network (Rec.MTR) for short-term multi-region electricity demand forecasting, replacing complex mixture-of-experts routing with weight-tied recursive blocks and gated residual updates. Evaluated on five Australian NEM regions, a single model substantially reduces per-region baseline error by 52% while eliminating negative transfer, and a deep ensemble variant (DE-Rec.MTR) delivers superior accuracy and calibrated uncertainty estimates."
resource: "https://arxiv.org/abs/2612.29763"
tags:
  - "time-series"
  - "demand-forecasting"
timestamp: "2026-12-24T12:10:38Z"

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
    description: "A parameter-efficient multitask network that replaces expert routing with weight-tied recursive blocks and gated residual updates for multi-region forecasting."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-24T12:10:38Z"
created_at: "2026-12-24T12:10:38Z"
---

# Short-term multi-region electricity demand forecasting using multitasking weight-tied recursive networks with deep ensembling

**Authors**: Ammar Mansoor Kamoona, Hui Song, Mahdi Jalili, Peter McTaggart, Xinghuo Yu
**Date**: 2026-12-17
**Paper ID**: [openalex:2612.29763](https://arxiv.org/abs/2612.29763)

## Summary

This paper proposes the Recursive Multitask Network (Rec.MTR) for short-term multi-region electricity demand forecasting, replacing complex mixture-of-experts routing with weight-tied recursive blocks and gated residual updates. Evaluated on five Australian NEM regions, a single model substantially reduces per-region baseline error by 52% while eliminating negative transfer, and a deep ensemble variant (DE-Rec.MTR) delivers superior accuracy and calibrated uncertainty estimates.

## Key Contributions

- Introduces Rec.MTR, a parameter-efficient multitask network utilizing weight-tied recursive blocks and gated residual updates to prevent negative transfer in multi-region forecasting.
- Achieves a 52% reduction in average test error compared to per-region baselines across five Australian NEM regions using a single compact model of roughly 17,500 parameters.
- Demonstrates that deep ensembling (DE-Rec.MTR) yields the lowest error across all four forecast horizons and in 16 of 20 region-horizon settings while providing calibrated uncertainty estimates.
- Confirms strictly positive transfer across all 20 region-horizon cells through rigorous transfer analysis, outperforming standard multitask backbones prone to negative transfer.

## Limitations

Evaluated specifically on electricity demand forecasting across five Australian NEM regions; generalization to other multi-task domains remains to be explored.

## Key Concepts

- [[recursive-multitask-network]]: A parameter-efficient multitask network that replaces expert routing with weight-tied recursive blocks and gated residual updates for multi-region forecasting.

## Archivist Review

Approved the central architectural concept (Recursive Multitask Network) because it is a distinct, reusable time-series modeling pattern. Rejected both open questions as routine requests for larger evaluations and domain extensions.

### Approved Concepts
- Recursive Multitask Network: Central novel architecture introduced in the paper to perform multi-region electricity demand forecasting without negative transfer while avoiding complex mixture-of-experts routing.

### Rejected Candidates
- [open_question] Scaling Multitask Recursive Forecasting to Large Grids (`scaling-multitask-recursive-forecasting-large-grids`) - not_novel: Proposes scaling evaluations to larger grids and more features, which falls under routine future work rather than an unresolved methodological bottleneck.
- [open_question] Transferability of FiLM Recursive Backbones to Building Load (`transferability-fi-lm-recursive-backbones-building-load`) - not_novel: Suggests testing the architecture on an adjacent domain (building load), which is a standard domain-transfer application rather than a distinct open conceptual problem.

## Links

- [Abstract](https://arxiv.org/abs/2612.29763)
- [PDF](https://arxiv.org/pdf/2612.29763)

