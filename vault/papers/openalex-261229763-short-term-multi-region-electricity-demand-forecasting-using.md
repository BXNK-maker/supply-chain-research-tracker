---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Short-term multi-region electricity demand forecasting using multitasking weight-tied recursive networks with deep ensembling"
description: "This paper introduces the Recursive Multitask Network (Rec.MTR) for short-term multi-region electricity demand forecasting, replacing traditional mixture-of-experts routing with weight-tied recursive blocks and gated residual updates. Evaluated on five Australian NEM regions, Rec.MTR eliminates negative transfer, outperforming per-region baselines and standard multitask backbones while maintaining a compact parameter footprint. Combining Rec.MTR with deep ensembling (DE-Rec.MTR) further improves forecast accuracy and provides calibrated uncertainty estimates across multiple horizons."
resource: "https://arxiv.org/abs/2612.29763"
tags:
  - "demand-forecasting"
  - "time-series"
  - "machine-learning"
timestamp: "2026-12-29T13:17:05Z"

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
    description: "A multi-region forecasting architecture that replaces mixture-of-experts routing with weight-tied recursive blocks and gated residual updates to prevent negative transfer."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-29T13:17:05Z"
created_at: "2026-12-29T13:17:05Z"
---

# Short-term multi-region electricity demand forecasting using multitasking weight-tied recursive networks with deep ensembling

**Authors**: Ammar Mansoor Kamoona, Hui Song, Mahdi Jalili, Peter McTaggart, Xinghuo Yu
**Date**: 2026-12-17
**Paper ID**: [openalex:2612.29763](https://arxiv.org/abs/2612.29763)

## Summary

This paper introduces the Recursive Multitask Network (Rec.MTR) for short-term multi-region electricity demand forecasting, replacing traditional mixture-of-experts routing with weight-tied recursive blocks and gated residual updates. Evaluated on five Australian NEM regions, Rec.MTR eliminates negative transfer, outperforming per-region baselines and standard multitask backbones while maintaining a compact parameter footprint. Combining Rec.MTR with deep ensembling (DE-Rec.MTR) further improves forecast accuracy and provides calibrated uncertainty estimates across multiple horizons.

## Key Contributions

- Introduces Recursive Multitask Network (Rec.MTR), which replaces mixture-of-experts routing with weight-tied recursive blocks and gated residual updates for multi-region electricity demand forecasting.
- Achieves a 52% reduction in average test error compared to per-region baselines across five Australian NEM regions using a compact model of approximately 17,500 parameters.
- Demonstrates strictly positive transfer across all twenty region-horizon settings, avoiding the negative transfer issues common in standard multitask backbones.
- Combines Rec.MTR with deep ensembling (DE-Rec.MTR at N=5) to deliver superior accuracy and calibrated uncertainty estimates with an efficient parameter footprint.

## Limitations

Evaluated primarily on five Australian NEM regions; generalization to larger scale global power grids with more regions remains to be explored.

## Key Concepts

- [[recursive-multitask-network]]: A multi-region forecasting architecture that replaces mixture-of-experts routing with weight-tied recursive blocks and gated residual updates to prevent negative transfer.

## Archivist Review

Approved the core novel architecture concept 'Recursive Multitask Network' which is already present in the vault. Rejected the open questions as routine scaling/domain transfer suggestions, and rejected the regional dataset as a paper-local evaluation benchmark.

### Approved Concepts
- Recursive Multitask Network: Proposes a novel weight-tied recursive architecture that replaces expert routing with looped transformer-like blocks and gated residual updates for multi-region forecasting.

### Rejected Candidates
- [open_question] Scaling Multitask Demand Forecasting (`scaling-multitask-demand-forecasting-to-larger-regional-networks`) - not_novel: Future work asking for more regions, longer time series, and additional input features is routine scaling rather than a specific algorithmic bottleneck.
- [open_question] Extending Recursive Networks to Micro-Grids (`extending-recursive-multitask-networks-to-micro-grids`) - low_impact: Proposes a straightforward domain transfer to micro-grids and multi-building forecasting without identifying a distinct algorithmic research bottleneck.
- [dataset] Australian National Electricity Market (`australian-national-electricity-market`) - not_reusable: Regional energy data evaluated in this specific paper without constituting a reusable standardized ML benchmark dataset.

## Links

- [Abstract](https://arxiv.org/abs/2612.29763)
- [PDF](https://arxiv.org/pdf/2612.29763)

