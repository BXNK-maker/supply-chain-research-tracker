---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "SOLID: Slot-Oriented Learning with Instance Denoising for Vehicle Routing Problems"
description: "Vehicle Routing Problems (VRPs) often challenge neural solvers when generalizing to unseen constraint combinations due to the entanglement of local feasibility and global structural signals. To address this, the authors introduce SOLID (Slot-Oriented Learning with Instance Denoising), featuring a dual-pointer decoder that separates these signals using Slot Attention and capped score-level gating. Furthermore, an auxiliary denoising objective regularizes the representations during training and is dropped at inference, yielding zero additional inference cost. Extensive evaluations across 16 VRP variants demonstrate that SOLID consistently outperforms strong baselines, particularly on out-of-distribution instances."
resource: "https://arxiv.org/abs/2612.22716"
tags:
  - "routing-solver"
  - "machine-learning"
  - "combinatorial-optimization"
timestamp: "2026-12-23T11:57:49Z"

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
    description: "A slot-oriented learning framework with instance denoising for vehicle routing problems that separates local feasibility and global structural signals."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-23T11:57:49Z"
created_at: "2026-12-23T11:57:49Z"
---

# SOLID: Slot-Oriented Learning with Instance Denoising for Vehicle Routing Problems

**Authors**: Loc Nguyen, Nguyen Khanh Long, Nguyen Tran Minh Nhat, Pham Vu Tuan Dat, Long Doan, Vu Gia Nam, Huỳnh Thị Thanh Bình
**Date**: 2026-12-14
**Paper ID**: [openalex:2612.22716](https://arxiv.org/abs/2612.22716)

## Summary

Vehicle Routing Problems (VRPs) often challenge neural solvers when generalizing to unseen constraint combinations due to the entanglement of local feasibility and global structural signals. To address this, the authors introduce SOLID (Slot-Oriented Learning with Instance Denoising), featuring a dual-pointer decoder that separates these signals using Slot Attention and capped score-level gating. Furthermore, an auxiliary denoising objective regularizes the representations during training and is dropped at inference, yielding zero additional inference cost. Extensive evaluations across 16 VRP variants demonstrate that SOLID consistently outperforms strong baselines, particularly on out-of-distribution instances.

## Key Contributions

- Proposes SOLID, a dual-pointer decoder with capped score-level gating to decouple local feasibility signals from global structural signals in neural routing models.
- Uses Slot Attention to compress node embeddings into routing-region representations for global structure while retaining a node pointer for local feasibility.
- Introduces an auxiliary denoising objective that regularizes slots during training and is discarded at inference without incurring added inference cost.
- Outperforms strong baselines across 16 vehicle routing problem variants, demonstrating strong out-of-distribution generalization on unseen constraint combinations.

## Limitations

Evaluated on vehicle routing problem variants; generalization to broader combinatorial optimization problems outside routing remains to be explored.

## Key Concepts

- [[solid]]: A slot-oriented learning framework with instance denoising for vehicle routing problems that separates local feasibility and global structural signals.

## Archivist Review

Approved the overarching framework SOLID as a standalone concept note because it introduces a distinct method for decoupling local feasibility and global structure in neural combinatorial optimization. The proposed open question on node scaling was rejected as routine scaling experimentation.

### Approved Concepts
- SOLID: Central framework proposed for solving vehicle routing problems with zero-shot generalization across constraint combinations.

### Rejected Candidates
- [open_question] Scalability Beyond 100 Nodes (`scalability-beyond-100-nodes`) - low_impact: Scaling evaluations beyond standard node counts is a routine empirical check rather than a fundamental theoretical or methodological bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2612.22716)
- [PDF](https://arxiv.org/pdf/2612.22716)

