---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "SOLID: Slot-Oriented Learning with Instance Denoising for Vehicle Routing Problems"
description: "SOLID is a neural routing framework designed to improve out-of-distribution generalization across vehicle routing problem variants by decoupling local feasibility signals from global structural signals. It achieves this via a dual-pointer decoder with capped score-level gating, Slot Attention for compressing node embeddings into routing regions, and an auxiliary denoising objective used only during training. Experiments across 16 VRP variants demonstrate that SOLID significantly outperforms existing neural baselines, especially on unseen constraint combinations."
resource: "https://arxiv.org/abs/2612.22716"
tags:
  - "vehicle-routing-problem"
  - "routing-solver"
  - "neural-routing-solver"
  - "combinatorial-optimization"
timestamp: "2026-12-25T11:54:23Z"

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
    description: "Slot-Oriented Learning with Instance Denoising is a neural routing framework that separates local feasibility from global structural signals using a dual-pointer decoder and slot attention."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-25T11:54:23Z"
created_at: "2026-12-25T11:54:23Z"
---

# SOLID: Slot-Oriented Learning with Instance Denoising for Vehicle Routing Problems

**Authors**: Loc Nguyen, Nguyen Khanh Long, Nguyen Tran Minh Nhat, Pham Vu Tuan Dat, Long Doan, Vu Gia Nam, Huỳnh Thị Thanh Bình
**Date**: 2026-12-14
**Paper ID**: [openalex:2612.22716](https://arxiv.org/abs/2612.22716)

## Summary

SOLID is a neural routing framework designed to improve out-of-distribution generalization across vehicle routing problem variants by decoupling local feasibility signals from global structural signals. It achieves this via a dual-pointer decoder with capped score-level gating, Slot Attention for compressing node embeddings into routing regions, and an auxiliary denoising objective used only during training. Experiments across 16 VRP variants demonstrate that SOLID significantly outperforms existing neural baselines, especially on unseen constraint combinations.

## Key Contributions

- Introduces SOLID, a slot-oriented learning framework with instance denoising that explicitly separates local feasibility signals from global structural signals in vehicle routing problems.
- Employs a dual-pointer decoder with capped score-level gating and Slot Attention to compress node embeddings into routing-region representations.
- Demonstrates consistent out-of-distribution generalization and superior performance across 16 VRP variants, including constraint combinations unseen during training.

## Limitations

Evaluated primarily on routing variants and relies on an auxiliary denoising objective during training.

## Key Concepts

- [[solid]]: Slot-Oriented Learning with Instance Denoising is a neural routing framework that separates local feasibility from global structural signals using a dual-pointer decoder and slot attention.

## Archivist Review

Approved the 'solid' concept note as it presents a clean, reusable architectural paradigm (Slot Attention combined with dual-pointer decoding for separating global structure and local feasibility in combinatorial optimization). The open question regarding fleet-limited VRPs was rejected because it represents a paper-specific extension rather than a universal bottleneck.

### Approved Concepts
- SOLID: Introduces a novel slot-oriented learning and instance denoising approach to disentangle local feasibility and global structural signals in neural routing solvers, improving out-of-distribution generalization.

### Rejected Candidates
- [open_question] Generalization to Fleet-Limited VRPs (`fleet-limited-vrp-generalization`) - low_impact: This is a standard future work request regarding a specific constraint variant rather than a foundational unresolved bottleneck applicable across the field.

## Links

- [Abstract](https://arxiv.org/abs/2612.22716)
- [PDF](https://arxiv.org/pdf/2612.22716)

