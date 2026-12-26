---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "SOLID: Slot-Oriented Learning with Instance Denoising for Vehicle Routing Problems"
description: "Vehicle Routing Problems often challenge neural combinatorial optimization models when generalizing across unseen constraint combinations due to the entanglement of local feasibility and global structural signals. To address this, the authors introduce SOLID (Slot-Oriented Learning with Instance Denoising), which leverages Slot Attention and a dual-pointer decoder to separate these signals. An auxiliary denoising objective is used during training to regularize the representations and is removed at inference time. Experiments across 16 VRP variants show that SOLID significantly outperforms strong baselines, particularly on out-of-distribution tasks."
resource: "https://arxiv.org/abs/2612.22716"
tags:
  - "neural-routing-solver"
  - "vehicle-routing-problem"
  - "combinatorial-optimization"
timestamp: "2026-12-26T11:24:08Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Loc Nguyen"
  - literal: "Nguyen Khanh Long"
  - literal: "Nguyen Tran Minh Nhat"
  - literal: "Pham Vu Tuan Dat"
  - literal: "Long Doan"
  - literal: "Vu Gia Nam"
  - literal: "Huỳnh Thị Thanh Bình"
issued:
  date-parts:
    - [2026, 12, 14]

# Domain-specific custom fields
paper_id: "2612.22716"
paper_source: "openalex"
architectures:
  []
concepts:
  - name: "solid"
    description: "A neural combinatorial optimization framework for vehicle routing problems that separates local feasibility and global structural signals using slot attention and instance denoising."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-26T11:24:08Z"
created_at: "2026-12-26T11:24:08Z"
---

# SOLID: Slot-Oriented Learning with Instance Denoising for Vehicle Routing Problems

**Authors**: Loc Nguyen, Nguyen Khanh Long, Nguyen Tran Minh Nhat, Pham Vu Tuan Dat, Long Doan, Vu Gia Nam, Huỳnh Thị Thanh Bình
**Date**: 2026-12-14
**Paper ID**: [openalex:2612.22716](https://arxiv.org/abs/2612.22716)

## Summary

Vehicle Routing Problems often challenge neural combinatorial optimization models when generalizing across unseen constraint combinations due to the entanglement of local feasibility and global structural signals. To address this, the authors introduce SOLID (Slot-Oriented Learning with Instance Denoising), which leverages Slot Attention and a dual-pointer decoder to separate these signals. An auxiliary denoising objective is used during training to regularize the representations and is removed at inference time. Experiments across 16 VRP variants show that SOLID significantly outperforms strong baselines, particularly on out-of-distribution tasks.

## Key Contributions

- Introduces SOLID (Slot-Oriented Learning with Instance Denoising) to decouple local feasibility signals and global structural signals in neural vehicle routing models.
- Employs a dual-pointer decoder with capped score-level gating and Slot Attention to compress node embeddings into routing-region representations.
- Uses an auxiliary denoising objective during training that is discarded at inference to regularize slots without added inference cost.
- Demonstrates consistent outperformance across 16 VRP variants, particularly in out-of-distribution settings with unseen constraint combinations.

## Limitations

None explicitly mentioned in the abstract.

## Key Concepts

- [[solid]]: A neural combinatorial optimization framework for vehicle routing problems that separates local feasibility and global structural signals using slot attention and instance denoising.

## Archivist Review

Approved the overarching framework SOLID as a reusable concept for decoupling local feasibility and global structure in neural combinatorial optimization. Rejected the open question as it represents a routine extension to a specific VRP variant rather than a foundational bottleneck.

### Approved Concepts
- SOLID: Introduces a novel slot-oriented learning and instance denoising framework that separates local feasibility and global structural signals for better VRP generalization.

### Rejected Candidates
- [open_question] Fleet-Limited Large-Scale VRP Scalability (`fleet-limited-vrp-scalability`) - low_impact: Too paper-local and speculative regarding future work on a specific VRP variant extension.

## Links

- [Abstract](https://arxiv.org/abs/2612.22716)
- [PDF](https://arxiv.org/pdf/2612.22716)

