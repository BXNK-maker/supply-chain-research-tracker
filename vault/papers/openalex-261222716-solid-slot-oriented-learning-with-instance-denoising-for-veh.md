---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "SOLID: Slot-Oriented Learning with Instance Denoising for Vehicle Routing Problems"
description: "SOLID is a neural combinatorial optimization framework designed to tackle vehicle routing problems across diverse constraint combinations. By employing Slot Attention and a dual-pointer decoder with capped score-level gating, SOLID decouples local feasibility signals from global structural signals. An auxiliary denoising objective further regularizes the learned slots during training without introducing inference overhead. Extensive evaluation across 16 VRP variants shows that SOLID achieves superior out-of-distribution generalization compared to existing baselines."
resource: "https://arxiv.org/abs/2612.22716"
tags:
  - "neural-routing-solver"
  - "vehicle-routing-problem"
  - "combinatorial-optimization"
timestamp: "2026-12-16T15:49:40Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Loc Nguyen"
  - literal: "Nguyen Khanh Long"
  - literal: "Nguyen Tran Minh Nhat"
  - literal: "Pham Vu Tuan Dat"
  - literal: "Long Doan"
  - literal: "Vu Gia Nam"
  - literal: "Huynh Thi Thanh Binh"
issued:
  date-parts:
    - [2026, 12, 14]

# Domain-specific custom fields
paper_id: "2612.22716"
paper_source: "openalex"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-16T15:49:40Z"
created_at: "2026-12-16T15:49:40Z"
---

# SOLID: Slot-Oriented Learning with Instance Denoising for Vehicle Routing Problems

**Authors**: Loc Nguyen, Nguyen Khanh Long, Nguyen Tran Minh Nhat, Pham Vu Tuan Dat, Long Doan, Vu Gia Nam, Huynh Thi Thanh Binh
**Date**: 2026-12-14
**Paper ID**: [openalex:2612.22716](https://arxiv.org/abs/2612.22716)

## Summary

SOLID is a neural combinatorial optimization framework designed to tackle vehicle routing problems across diverse constraint combinations. By employing Slot Attention and a dual-pointer decoder with capped score-level gating, SOLID decouples local feasibility signals from global structural signals. An auxiliary denoising objective further regularizes the learned slots during training without introducing inference overhead. Extensive evaluation across 16 VRP variants shows that SOLID achieves superior out-of-distribution generalization compared to existing baselines.

## Key Contributions

- Introduces SOLID, a slot-oriented learning approach with instance denoising for vehicle routing problems to improve generalization across unseen constraint combinations.
- Deploys a dual-pointer decoder with capped score-level gating to decouple local feasibility signals from global structural signals.
- Employs Slot Attention to compress node embeddings into routing-region representations for capturing global instance structure.
- Demonstrates consistent performance improvements over strong baselines across 16 VRP variants, particularly in out-of-distribution settings.

## Archivist Review

The proposed concept (SOLID) is tightly coupled to vehicle routing decoder architectures and does not represent a standalone transferable primitive. The proposed open question on VRP scalability is a standard performance scaling inquiry rather than a distinct conceptual bottleneck. Both are rejected to maintain strict vault standards.

### Rejected Candidates
- [concept] SOLID (`solid`) - paper_local: Too paper-specific to VRP decoders and instance denoising; lacks widespread general utility as a standalone permanent ML concept note.
- [open_question] Large-Scale VRP Scalability and Memory Limits (`large-scale-vrp-scalability`) - low_impact: Standard scaling bottleneck question that applies broadly to all combinatorial optimization methods rather than defining a unique conceptual research gap.

## Links

- [Abstract](https://arxiv.org/abs/2612.22716)
- [PDF](https://arxiv.org/pdf/2612.22716)

