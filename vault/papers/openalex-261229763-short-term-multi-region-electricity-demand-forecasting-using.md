---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Short-term multi-region electricity demand forecasting using multitasking weight-tied recursive networks with deep ensembling"
description: "This paper introduces the Recursive Multitask Network (Rec.MTR) for short-term multi-region electricity demand forecasting, replacing traditional mixture-of-experts routing with weight-tied recursive blocks and feature-wise linear modulation. The proposed architecture eliminates negative transfer across regions, achieving a 52% average test error reduction over per-region baselines on Australian NEM data. Furthermore, combining Rec.MTR with deep ensembling (DE-Rec.MTR) yields superior forecasting accuracy and calibrated uncertainty estimates while maintaining a compact parameter footprint."
resource: "https://arxiv.org/abs/2612.29763"
tags:
  - "time-series"
  - "demand-forecasting"
timestamp: "2026-12-22T12:32:03Z"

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
    description: "A multitask network utilizing weight-tied recursive blocks and feature-wise linear modulation to perform multi-region electricity demand forecasting without negative transfer."
datasets:
  []
open_questions:
  - name: "broad-domain-generalization-recursive-multitask-forecasting-fi-lm"
    description: "Investigate the generalizability and flexibility of the shared recursive backbone integrated with feature-wise linear modulation (FiLM) conditioning by applying it to broader forecasting applications such as multi-building or multi-feeder load forecasting."
skill: "GeneralMLSkill"
processed_at: "2026-12-22T12:32:03Z"
created_at: "2026-12-22T12:32:03Z"
---

# Short-term multi-region electricity demand forecasting using multitasking weight-tied recursive networks with deep ensembling

**Authors**: Ammar Mansoor Kamoona, Hui Song, Mahdi Jalili, Peter McTaggart, Xinghuo Yu
**Date**: 2026-12-17
**Paper ID**: [openalex:2612.29763](https://arxiv.org/abs/2612.29763)

## Summary

This paper introduces the Recursive Multitask Network (Rec.MTR) for short-term multi-region electricity demand forecasting, replacing traditional mixture-of-experts routing with weight-tied recursive blocks and feature-wise linear modulation. The proposed architecture eliminates negative transfer across regions, achieving a 52% average test error reduction over per-region baselines on Australian NEM data. Furthermore, combining Rec.MTR with deep ensembling (DE-Rec.MTR) yields superior forecasting accuracy and calibrated uncertainty estimates while maintaining a compact parameter footprint.

## Key Contributions

- Introduces the Recursive Multitask Network (Rec.MTR), which replaces expert routing with weight-tied recursive blocks and gated residual updates for multi-region electricity demand forecasting.
- Employs feature-wise linear modulation (FiLM) conditioning and dedicated prediction heads per region to achieve strictly positive transfer across all evaluated regions.
- Achieves a 52% reduction in average test error compared to per-region baselines using a single compact model (approx. 17,500 parameters).
- Demonstrates that a deep ensemble version (DE-Rec.MTR) with N = 5 achieves superior forecasting accuracy and calibrated uncertainty estimates across multiple horizons with minimal parameter growth.

## Limitations

Evaluated specifically on electricity demand forecasting across five Australian NEM regions; generalization to broader multi-domain or larger-scale spatial networks remains to be explored.

## Open Questions & Future Work

- [[broad-domain-generalization-recursive-multitask-forecasting-fi-lm]]

## Key Concepts

- [[recursive-multitask-network]]: A multitask network utilizing weight-tied recursive blocks and feature-wise linear modulation to perform multi-region electricity demand forecasting without negative transfer.

## Archivist Review

Approved the Recursive Multitask Network concept as a distinctive multi-task time-series architecture and the broad-domain generalization open question. Rejected the Australian NEM dataset as it is a raw geographic data source rather than a distinct ML benchmark package.

### Approved Concepts
- Recursive Multitask Network: Introduces a weight-tied recursive architecture that avoids negative transfer without expert routing for multi-region load forecasting.

### Approved Open Questions
- Broad-Domain Generalization in Recursive Multitask Forecasting: Verifies whether lightweight multi-task recursive architectures with FiLM conditioning can successfully generalize across disparate grid topologies and spatial hierarchies without task interference.

### Rejected Candidates
- [dataset] Australian NEM (`australian-nem`) - not_reusable: Standard geographic electrical market rather than a reusable standalone machine learning benchmark dataset.

## Links

- [Abstract](https://arxiv.org/abs/2612.29763)
- [PDF](https://arxiv.org/pdf/2612.29763)

