---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "SOLID: Slot-Oriented Learning with Instance Denoising for Vehicle Routing Problems"
description: "SOLID is a neural routing framework designed to generalize across unseen vehicle routing problem (VRP) constraint combinations by separating local feasibility signals from global structural signals. It employs a dual-pointer decoder with capped score-level gating, leveraging Slot Attention to compress node embeddings into routing-region representations. An auxiliary denoising objective regularizes the slots during training and is removed at inference time with zero additional overhead, achieving strong out-of-distribution performance across 16 VRP variants."
resource: "https://arxiv.org/abs/2612.22716"
tags:
  - "machine-learning"
  - "routing-solver"
  - "vehicle-routing-problem"
timestamp: "2026-12-24T12:03:12Z"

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
    description: "A slot-oriented neural routing framework that separates local feasibility and global structural signals for robust generalization across unseen VRP constraint combinations."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-24T12:03:12Z"
created_at: "2026-12-24T12:03:12Z"
---

# SOLID: Slot-Oriented Learning with Instance Denoising for Vehicle Routing Problems

**Authors**: Loc Nguyen, Nguyen Khanh Long, Nguyen Tran Minh Nhat, Pham Vu Tuan Dat, Long Doan, Vu Gia Nam, Huỳnh Thị Thanh Bình
**Date**: 2026-12-14
**Paper ID**: [openalex:2612.22716](https://arxiv.org/abs/2612.22716)

## Summary

SOLID is a neural routing framework designed to generalize across unseen vehicle routing problem (VRP) constraint combinations by separating local feasibility signals from global structural signals. It employs a dual-pointer decoder with capped score-level gating, leveraging Slot Attention to compress node embeddings into routing-region representations. An auxiliary denoising objective regularizes the slots during training and is removed at inference time with zero additional overhead, achieving strong out-of-distribution performance across 16 VRP variants.

## Key Contributions

- Proposes SOLID (Slot-Oriented Learning with Instance Denoising) to separate local feasibility signals from global structural signals in neural vehicle routing models.
- Implements a dual-pointer decoder with capped score-level gating and Slot Attention to compress node embeddings into routing-region representations.
- Utilizes an auxiliary denoising objective that regularizes slots during training and is discarded at inference without added inference cost.
- Demonstrates consistent outperformance over strong baselines across 16 VRP variants, particularly on out-of-distribution constraint combinations.

## Limitations

The paper focuses on vehicle routing problem variants and constraint combinations; further evaluation on broader combinatorial optimization problems remains for future work.

## Key Concepts

- [[solid]]: A slot-oriented neural routing framework that separates local feasibility and global structural signals for robust generalization across unseen VRP constraint combinations.

## Archivist Review

Approved the core framework SOLID as a reusable methodological contribution for decoupling local feasibility and global structural signals in routing problems. The open question regarding scale was rejected because scalability limits are standard empirical boundaries rather than distinct conceptual bottlenecks.

### Approved Concepts
- SOLID: SOLID is the primary methodological contribution, introducing slot-oriented learning with instance denoising to decouple local feasibility and global structural signals for out-of-distribution generalization in VRPs.

### Rejected Candidates
- [open_question] Scalability Beyond Tested Sizes (`scalability-beyond-n-100`) - low_impact: Scaling behavior of neural combinatorial models to larger instance sizes is a routine evaluation request rather than an explicit, unique research bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2612.22716)
- [PDF](https://arxiv.org/pdf/2612.22716)

