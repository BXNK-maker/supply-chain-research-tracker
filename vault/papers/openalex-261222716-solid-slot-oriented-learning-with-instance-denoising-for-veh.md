---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "SOLID: Slot-Oriented Learning with Instance Denoising for Vehicle Routing Problems"
description: "This paper introduces SOLID, a neural combinatorial optimization approach for Vehicle Routing Problems designed to improve out-of-distribution generalization across unseen constraint combinations. SOLID separates local feasibility signals from global structural signals using a dual-pointer decoder and Slot Attention for routing-region compression, paired with an auxiliary denoising objective used solely during training. Evaluations across 16 VRP variants show that SOLID consistently outperforms strong baselines, particularly on out-of-distribution instances."
resource: "https://arxiv.org/abs/2612.22716"
tags:
  - "neural-routing-solver"
  - "vehicle-routing-problem"
  - "combinatorial-optimization"
  - "routing-solver"
timestamp: "2026-12-17T11:26:06Z"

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
  - name: "solid-slot-oriented-learning-with-instance-denoising"
    description: "A neural combinatorial optimization framework for vehicle routing problems that separates local feasibility and global structural signals via a dual-pointer decoder and slot attention."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-17T11:26:06Z"
created_at: "2026-12-17T11:26:06Z"
---

# SOLID: Slot-Oriented Learning with Instance Denoising for Vehicle Routing Problems

**Authors**: Loc Nguyen, Nguyen Khanh Long, Nguyen Tran Minh Nhat, Pham Vu Tuan Dat, Long Doan, Vu Gia Nam, Huynh Thi Thanh Binh
**Date**: 2026-12-14
**Paper ID**: [openalex:2612.22716](https://arxiv.org/abs/2612.22716)

## Summary

This paper introduces SOLID, a neural combinatorial optimization approach for Vehicle Routing Problems designed to improve out-of-distribution generalization across unseen constraint combinations. SOLID separates local feasibility signals from global structural signals using a dual-pointer decoder and Slot Attention for routing-region compression, paired with an auxiliary denoising objective used solely during training. Evaluations across 16 VRP variants show that SOLID consistently outperforms strong baselines, particularly on out-of-distribution instances.

## Key Contributions

- Introduces SOLID, a slot-oriented learning framework with instance denoising that separates local feasibility signals from global structural signals for Vehicle Routing Problems.
- Employs a dual-pointer decoder with capped score-level gating and Slot Attention to compress node embeddings into routing-region representations.
- Utilizes an auxiliary denoising objective that regularizes slots during training and is discarded at inference with zero additional inference cost.
- Demonstrates consistent outperformance over strong baselines across 16 VRP variants, especially on out-of-distribution constraint combinations.

## Limitations

The paper evaluates across 16 VRP variants but does not explicitly discuss scaling limits to extremely large instances or highly dynamic routing scenarios.

## Key Concepts

- [[solid-slot-oriented-learning-with-instance-denoising]]: A neural combinatorial optimization framework for vehicle routing problems that separates local feasibility and global structural signals via a dual-pointer decoder and slot attention.

## Archivist Review

Approved the core framework concept SOLID as it presents a distinct architectural pattern for separating local and global routing signals. No datasets or open questions met the rigorous standard for vault inclusion.

### Approved Concepts
- Slot-Oriented Learning with Instance Denoising (SOLID): Central method proposed in the paper to disentangle local feasibility signals from global structural signals for vehicle routing problems.

## Links

- [Abstract](https://arxiv.org/abs/2612.22716)
- [PDF](https://arxiv.org/pdf/2612.22716)

