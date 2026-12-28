---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "SOLID: Slot-Oriented Learning with Instance Denoising for Vehicle Routing Problems"
description: "Vehicle Routing Problems often challenge neural combinatorial optimization models when generalizing across unseen constraint combinations. This paper introduces SOLID (Slot-Oriented Learning with Instance Denoising), which uses Slot Attention to separate global structural signals from local feasibility signals via a dual-pointer decoder. An auxiliary denoising objective further regularizes the representations during training without incurring inference overhead. Evaluated across 16 VRP variants, SOLID consistently outperforms strong baselines, especially on out-of-distribution constraint combinations."
resource: "https://arxiv.org/abs/2612.22716"
tags:
  - "vehicle-routing-problem"
  - "routing-solver"
  - "neural-routing-solver"
  - "combinatorial-optimization"
  - "reinforcement-learning"
timestamp: "2026-12-28T13:50:35Z"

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
processed_at: "2026-12-28T13:50:35Z"
created_at: "2026-12-28T13:50:35Z"
---

# SOLID: Slot-Oriented Learning with Instance Denoising for Vehicle Routing Problems

**Authors**: Loc Nguyen, Nguyen Khanh Long, Nguyen Tran Minh Nhat, Pham Vu Tuan Dat, Long Doan, Vu Gia Nam, Huynh Thi Thanh Binh
**Date**: 2026-12-14
**Paper ID**: [openalex:2612.22716](https://arxiv.org/abs/2612.22716)

## Summary

Vehicle Routing Problems often challenge neural combinatorial optimization models when generalizing across unseen constraint combinations. This paper introduces SOLID (Slot-Oriented Learning with Instance Denoising), which uses Slot Attention to separate global structural signals from local feasibility signals via a dual-pointer decoder. An auxiliary denoising objective further regularizes the representations during training without incurring inference overhead. Evaluated across 16 VRP variants, SOLID consistently outperforms strong baselines, especially on out-of-distribution constraint combinations.

## Key Contributions

- Proposes SOLID, a neural combinatorial optimization method using Slot Attention to separate global structural signals from local feasibility signals in VRPs.
- Introduces a dual-pointer decoder with capped score-level gating to handle disparate routing signals.
- Employs an auxiliary denoising objective that regularizes slots during training and is discarded at inference without computational overhead.
- Demonstrates superior out-of-distribution generalization across 16 VRP variants compared to strong baselines.

## Limitations

The abstract does not explicitly state limitations, though future work might explore scaling to larger instance sizes or even broader constraint sets.

## Archivist Review

All proposed candidates duplicate existing concepts or open questions already stored in the vault (specifically 'solid' and related scaling/routing questions). Therefore, no new standalone vault notes are required.

### Rejected Candidates
- [concept] SOLID (`solid`) - duplicate_existing: SOLID is already present in the vault as 'solid'.
- [open_question] Scalability Limits of Slot-Based VRP Solvers (`scaling-limits-slot-attention-vrp`) - duplicate_existing: A similar question regarding routing solver scalability and large-scale instances is already covered in existing open questions.

## Links

- [Abstract](https://arxiv.org/abs/2612.22716)
- [PDF](https://arxiv.org/pdf/2612.22716)

