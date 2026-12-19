---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "SOLID: Slot-Oriented Learning with Instance Denoising for Vehicle Routing Problems"
description: "The authors introduce SOLID, a neural combinatorial optimization framework for Vehicle Routing Problems (VRPs) designed to generalize across unseen constraint combinations. By employing a dual-pointer decoder with capped score-level gating and Slot Attention, SOLID explicitly separates local feasibility signals from global structural signals. Furthermore, an auxiliary denoising objective regularizes the slot representations during training and is dropped at inference, yielding strong out-of-distribution performance across 16 VRP variants."
resource: "https://arxiv.org/abs/2612.22716"
tags:
  - "combinatorial-optimization"
  - "neural-routing-solver"
  - "vehicle-routing-problem"
timestamp: "2026-12-19T10:28:29Z"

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
  - name: "solid"
    description: "Slot-Oriented Learning with Instance Denoising (SOLID) separates local feasibility signals from global structural signals to improve generalization across vehicle routing problem variants."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-19T10:28:29Z"
created_at: "2026-12-19T10:28:29Z"
---

# SOLID: Slot-Oriented Learning with Instance Denoising for Vehicle Routing Problems

**Authors**: Loc Nguyen, Nguyen Khanh Long, Nguyen Tran Minh Nhat, Pham Vu Tuan Dat, Long Doan, Vu Gia Nam, Huynh Thi Thanh Binh
**Date**: 2026-12-14
**Paper ID**: [openalex:2612.22716](https://arxiv.org/abs/2612.22716)

## Summary

The authors introduce SOLID, a neural combinatorial optimization framework for Vehicle Routing Problems (VRPs) designed to generalize across unseen constraint combinations. By employing a dual-pointer decoder with capped score-level gating and Slot Attention, SOLID explicitly separates local feasibility signals from global structural signals. Furthermore, an auxiliary denoising objective regularizes the slot representations during training and is dropped at inference, yielding strong out-of-distribution performance across 16 VRP variants.

## Key Contributions

- Proposes SOLID (Slot-Oriented Learning with Instance Denoising), a neural routing architecture designed to generalize across diverse vehicle routing problem (VRP) variants and unseen constraint combinations.
- Introduces a dual-pointer decoder with capped score-level gating to decouple local feasibility signals from global structural signals.
- Employs Slot Attention to compress node embeddings into routing-region representations and utilizes an auxiliary denoising objective during training that incurs zero inference overhead.
- Demonstrates superior out-of-distribution performance and consistent improvements across 16 different VRP variants compared to strong baselines.

## Limitations

The paper focuses on general VRP constraint combinations and does not discuss scaling limits to exceptionally large instance sizes beyond standard benchmarks.

## Key Concepts

- [[solid]]: Slot-Oriented Learning with Instance Denoising (SOLID) separates local feasibility signals from global structural signals to improve generalization across vehicle routing problem variants.

## Archivist Review

The concept SOLID is approved as it corresponds to the existing vault note or directly represents a novel architectural paradigm for neural routing models. No datasets or open questions met the strict standalone criteria.

### Approved Concepts
- SOLID: SOLID is the central methodological contribution of the paper, introducing a slot-oriented learning approach with instance denoising for vehicle routing problems.

## Links

- [Abstract](https://arxiv.org/abs/2612.22716)
- [PDF](https://arxiv.org/pdf/2612.22716)

