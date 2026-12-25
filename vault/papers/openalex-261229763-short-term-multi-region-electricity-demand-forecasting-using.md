---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Short-term multi-region electricity demand forecasting using multitasking weight-tied recursive networks with deep ensembling"
description: "This paper introduces the Recursive Multitask Network (Rec.MTR), a parameter-efficient architecture for short-term multi-region electricity demand forecasting that avoids negative transfer by substituting expert routing with weight-tied recursive blocks and feature-wise linear modulation. Evaluated on five Australian NEM regions, a single compact model reduces test error by 52% compared to per-region baselines, while a deep ensemble version achieves superior accuracy and calibrated uncertainty across all forecast horizons without exhibiting negative transfer."
resource: "https://arxiv.org/abs/2612.29763"
tags:
  - "time-series"
  - "demand-forecasting"
timestamp: "2026-12-25T11:57:45Z"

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
    description: "A multitask neural network architecture using weight-tied recursive blocks and feature-wise linear modulation for multi-region electricity demand forecasting."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-25T11:57:45Z"
created_at: "2026-12-25T11:57:45Z"
---

# Short-term multi-region electricity demand forecasting using multitasking weight-tied recursive networks with deep ensembling

**Authors**: Ammar Mansoor Kamoona, Hui Song, Mahdi Jalili, Peter McTaggart, Xinghuo Yu
**Date**: 2026-12-17
**Paper ID**: [openalex:2612.29763](https://arxiv.org/abs/2612.29763)

## Summary

This paper introduces the Recursive Multitask Network (Rec.MTR), a parameter-efficient architecture for short-term multi-region electricity demand forecasting that avoids negative transfer by substituting expert routing with weight-tied recursive blocks and feature-wise linear modulation. Evaluated on five Australian NEM regions, a single compact model reduces test error by 52% compared to per-region baselines, while a deep ensemble version achieves superior accuracy and calibrated uncertainty across all forecast horizons without exhibiting negative transfer.

## Key Contributions

- Introduced the Recursive Multitask Network (Rec.MTR), a parameter-efficient architecture replacing expert routing with weight-tied recursive blocks and gated residual updates for multi-region electricity demand forecasting.
- Achieved a 52% average test error reduction over per-region baselines on five Australian NEM regions using a single Rec.MTR model with approximately 17,500 parameters.
- Demonstrated through deep ensembling (DE-Rec.MTR) that averaging five models achieves the lowest error across all four forecast horizons and 16 of 20 region-horizon settings while eliminating negative transfer.

## Limitations

Evaluated specifically on electricity demand forecasting across five Australian NEM regions; generalization to other spatio-temporal domains remains to be explored.

## Key Concepts

- [[recursive-multitask-network]]: A multitask neural network architecture using weight-tied recursive blocks and feature-wise linear modulation for multi-region electricity demand forecasting.

## Archivist Review

Approved the core concept 'Recursive Multitask Network' because it introduces a distinct architectural pattern (weight-tied recursive blocks with FiLM for multi-region forecasting). The open question regarding domain generalization was rejected as a routine application request. No datasets were approved since Australian NEM is a regional market partition rather than a standalone standard dataset.

### Approved Concepts
- Recursive Multitask Network: Replaces expert routing with weight-tied recursive blocks and gated residual updates to capture shared patterns across regions without negative transfer.

### Rejected Candidates
- [open_question] Generalizing Recursive Multitask Networks to Other Forecasting Domains (`generalizing-recursive-multitask-networks-to-other-forecasting-domains`) - low_impact: Standard domain generalization request lacking a precise methodological bottleneck or formal open question.

## Links

- [Abstract](https://arxiv.org/abs/2612.29763)
- [PDF](https://arxiv.org/pdf/2612.29763)

