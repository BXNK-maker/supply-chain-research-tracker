---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "SOLID: Slot-Oriented Learning with Instance Denoising for Vehicle Routing Problems"
description: "The paper introduces SOLID (Slot-Oriented Learning with Instance Denoising), a neural combinatorial optimization framework designed to improve out-of-distribution generalization across diverse Vehicle Routing Problem (VRP) variants. By using a dual-pointer decoder with slot attention and capped score-level gating, SOLID separates local feasibility signals from global structural signals. An auxiliary denoising objective regularizes the representations during training and is dropped at inference, achieving strong empirical performance across 16 VRP variants."
resource: "https://arxiv.org/abs/2612.22716"
tags:
  - "vehicle-routing-problem"
  - "routing-solver"
  - "machine-learning"
timestamp: "2026-12-27T11:31:59Z"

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
    description: "A neural routing architecture that decouples local feasibility and global structural signals using slot attention and an auxiliary denoising objective."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-27T11:31:59Z"
created_at: "2026-12-27T11:31:59Z"
---

# SOLID: Slot-Oriented Learning with Instance Denoising for Vehicle Routing Problems

**Authors**: Loc Nguyen, Nguyen Khanh Long, Nguyen Tran Minh Nhat, Pham Vu Tuan Dat, Long Doan, Vu Gia Nam, Huỳnh Thị Thanh Bình
**Date**: 2026-12-14
**Paper ID**: [openalex:2612.22716](https://arxiv.org/abs/2612.22716)

## Summary

The paper introduces SOLID (Slot-Oriented Learning with Instance Denoising), a neural combinatorial optimization framework designed to improve out-of-distribution generalization across diverse Vehicle Routing Problem (VRP) variants. By using a dual-pointer decoder with slot attention and capped score-level gating, SOLID separates local feasibility signals from global structural signals. An auxiliary denoising objective regularizes the representations during training and is dropped at inference, achieving strong empirical performance across 16 VRP variants.

## Key Contributions

- Introduced SOLID, a dual-pointer decoder with capped score-level gating that separates local feasibility signals from global structural signals in neural routing models.
- Compressed node embeddings into routing-region representations using Slot Attention to capture global instance structure.
- Employed an auxiliary denoising objective during training that is discarded at inference with zero added cost.
- Demonstrated consistent out-of-distribution performance gains across 16 VRP variants compared to strong neural combinatorial optimization baselines.

## Limitations

Evaluated primarily on VRP variants and routing settings; scalability limits on extremely large-scale instances require further investigation.

## Key Concepts

- [[solid]]: A neural routing architecture that decouples local feasibility and global structural signals using slot attention and an auxiliary denoising objective.

## Archivist Review

Approved the core method concept 'solid' as it presents a distinct architectural pattern (slot-oriented learning with instance denoising) for neural routing generalization. Rejected both open questions because they correspond to routine scaling and tuning investigations rather than concrete, reusable structural bottlenecks.

### Approved Concepts
- Slot-Oriented Learning with Instance Denoising: Core methodology introduced to decouple local feasibility and global structural signals in neural routing models.

### Rejected Candidates
- [open_question] Scalability Beyond Tested Instance Sizes (`scalability-beyond-tested-sizes`) - low_impact: Routine inquiry into model scaling limitations and memory usage that does not pose a distinct, structured theoretical open problem.
- [open_question] Hyperparameter Sensitivity and Tuning (`hyperparameter-sensitivity-and-tuning`) - generic: Generic inquiry into hyperparameter tuning across variants which lacks specific methodological or theoretical novelty.

## Links

- [Abstract](https://arxiv.org/abs/2612.22716)
- [PDF](https://arxiv.org/pdf/2612.22716)

