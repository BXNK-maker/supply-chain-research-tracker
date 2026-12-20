---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "SOLID: Slot-Oriented Learning with Instance Denoising for Vehicle Routing Problems"
description: "Vehicle Routing Problems (VRPs) often require generalization across diverse constraint combinations where existing neural decoders falter due to entangling local and global signals. The authors propose SOLID (Slot-Oriented Learning with Instance Denoising), which decouples these representations using Slot Attention for global structure alongside a node pointer for local feasibility. Backed by an auxiliary denoising objective during training, SOLID achieves robust out-of-distribution performance across 16 VRP variants."
resource: "https://arxiv.org/abs/2612.22716"
tags:
  - "neural-routing-solver"
  - "combinatorial-optimization"
  - "vehicle-routing-problem"
timestamp: "2026-12-20T10:32:14Z"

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
    description: "Slot-Oriented Learning with Instance Denoising separates local feasibility and global structural signals via a dual-pointer decoder with capped score-level gating and slot attention for vehicle routing problems."
datasets:
  []
open_questions:
  - name: "large-scale-asymptotic-scalability-vrp"
    description: "Investigating how slot-based structural representations and denoising objectives scale asymptotically to substantially larger instance sizes beyond the tested ranges (such as n > 100 or 500+ customer instances) remains an open challenge for neural routing solvers."
skill: "GeneralMLSkill"
processed_at: "2026-12-20T10:32:14Z"
created_at: "2026-12-20T10:32:14Z"
---

# SOLID: Slot-Oriented Learning with Instance Denoising for Vehicle Routing Problems

**Authors**: Loc Nguyen, Nguyen Khanh Long, Nguyen Tran Minh Nhat, Pham Vu Tuan Dat, Long Doan, Vu Gia Nam, Huynh Thi Thanh Binh
**Date**: 2026-12-14
**Paper ID**: [openalex:2612.22716](https://arxiv.org/abs/2612.22716)

## Summary

Vehicle Routing Problems (VRPs) often require generalization across diverse constraint combinations where existing neural decoders falter due to entangling local and global signals. The authors propose SOLID (Slot-Oriented Learning with Instance Denoising), which decouples these representations using Slot Attention for global structure alongside a node pointer for local feasibility. Backed by an auxiliary denoising objective during training, SOLID achieves robust out-of-distribution performance across 16 VRP variants.

## Key Contributions

- Introduces SOLID, a slot-oriented learning framework with instance denoising for vehicle routing problems.
- Implements a dual-pointer decoder with capped score-level gating to separate local feasibility signals from global structural signals.
- Demonstrates superior out-of-distribution generalization across 16 VRP variants compared to strong baselines.

## Limitations

Evaluated primarily on standard VRP variants and constraint combinations without exploring extreme scale industrial datasets.

## Open Questions & Future Work

- [[large-scale-asymptotic-scalability-vrp]]

## Key Concepts

- [[solid]]: Slot-Oriented Learning with Instance Denoising separates local feasibility and global structural signals via a dual-pointer decoder with capped score-level gating and slot attention for vehicle routing problems.

## Archivist Review

Approved the overarching SOLID concept note as a novel architectural pattern for neural combinatorial optimization and routing. Retained the asymptotic scalability open question as a major bottleneck for neural solvers while rejecting the narrower fleet-limited variant question as too application-specific. No specific named datasets were provided in the analysis.

### Approved Concepts
- SOLID: Central framework of the paper proposing slot-oriented learning with instance denoising for generalizable vehicle routing.

### Approved Open Questions
- Asymptotic Scalability in Routing: Evaluating asymptotic scalability is crucial for deploying neural vehicle routing solvers in large-scale real-world logistics where instances frequently exceed hundred-node benchmarks.

### Rejected Candidates
- [open_question] Fleet-Limited VRP Generalization (`fleet-limited-heterogeneous-vrp-generalization`) - paper_local: Too paper-local and specific to particular routing problem constraints rather than a broad methodology bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2612.22716)
- [PDF](https://arxiv.org/pdf/2612.22716)

