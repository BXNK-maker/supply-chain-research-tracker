---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "SOLID: Slot-Oriented Learning with Instance Denoising for Vehicle Routing Problems"
description: "The authors propose SOLID, a neural combinatorial optimization framework for Vehicle Routing Problems that improves out-of-distribution generalization across unseen constraint combinations. SOLID achieves this by separating local feasibility signals from global structural signals using a dual-pointer decoder with capped score-level gating and Slot Attention. Additionally, an auxiliary denoising objective regularizes the slots during training and is dropped at inference, resulting in strong performance across 16 VRP variants."
resource: "https://arxiv.org/abs/2612.22716"
tags:
  - "combinatorial-optimization"
  - "neural-routing-solver"
  - "vehicle-routing-problem"
timestamp: "2026-12-22T12:26:50Z"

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
    description: "A slot-oriented neural routing framework that separates local feasibility and global structural signals to improve out-of-distribution generalization across VRP variants."
datasets:
  []
open_questions:
  - name: "large-scale-vrp-scalability"
    description: "Investigate and establish scalable routing architectures and memory-efficient slot representation mechanisms for vehicle routing instances significantly larger than standard benchmarks (beyond n=100 or n=500 nodes), addressing asymptotic scalability and memory limits of slot-attention and dense backbones."
skill: "GeneralMLSkill"
processed_at: "2026-12-22T12:26:50Z"
created_at: "2026-12-22T12:26:50Z"
---

# SOLID: Slot-Oriented Learning with Instance Denoising for Vehicle Routing Problems

**Authors**: Loc Nguyen, Nguyen Khanh Long, Nguyen Tran Minh Nhat, Pham Vu Tuan Dat, Long Doan, Vu Gia Nam, Huynh Thi Thanh Binh
**Date**: 2026-12-14
**Paper ID**: [openalex:2612.22716](https://arxiv.org/abs/2612.22716)

## Summary

The authors propose SOLID, a neural combinatorial optimization framework for Vehicle Routing Problems that improves out-of-distribution generalization across unseen constraint combinations. SOLID achieves this by separating local feasibility signals from global structural signals using a dual-pointer decoder with capped score-level gating and Slot Attention. Additionally, an auxiliary denoising objective regularizes the slots during training and is dropped at inference, resulting in strong performance across 16 VRP variants.

## Key Contributions

- Introduces SOLID, a slot-oriented learning framework with instance denoising that separates local feasibility and global structural signals for neural routing models.
- Applies a dual-pointer decoder with capped score-level gating and Slot Attention to compress node embeddings into routing-region representations.
- Employs an auxiliary denoising objective during training that regularizes slots and is discarded at inference with zero additional cost.
- Achieves consistent outperformance across 16 Vehicle Routing Problem variants, including unseen constraint combinations, compared to strong baselines.

## Open Questions & Future Work

- [[large-scale-vrp-scalability]]

## Key Concepts

- [[solid]]: A slot-oriented neural routing framework that separates local feasibility and global structural signals to improve out-of-distribution generalization across VRP variants.

## Archivist Review

Approved the central architecture concept SOLID (reusing the existing canonical slug 'solid') and the open question regarding large-scale VRP scalability. Rejected the fleet-limited VRP question as too narrow and low-impact.

### Approved Concepts
- SOLID (Slot-Oriented Learning with Instance Denoising): Proposes a novel dual-pointer decoder and slot attention mechanism with an auxiliary denoising objective to separate local feasibility and global structural signals for out-of-distribution generalization in VRPs.

### Approved Open Questions
- Large-Scale VRP Scalability and Memory Limits: Crucial for transitioning neural combinatorial optimization models from academic benchmarks to real-world large-scale logistics and delivery networks.

### Rejected Candidates
- [open_question] Fleet-Limited VRP Generalization (`fleet-limited-vrp-generalization`) - low_impact: Too specific to a narrow subset of VRP constraints (fleet limits) rather than representing a broad, reusable algorithmic bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2612.22716)
- [PDF](https://arxiv.org/pdf/2612.22716)

