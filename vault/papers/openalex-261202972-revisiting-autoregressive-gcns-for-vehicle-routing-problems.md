---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Revisiting Autoregressive GCNs for Vehicle Routing Problems"
description: "This paper revisits the conventional design paradigm in neural vehicle routing problem (VRP) solvers by challenging the exclusive pairing of GCNs with non-autoregressive decoding. The authors propose AR-GCN, an autoregressive GCN architecture designed to handle both symmetric and asymmetric VRPs efficiently. Extensive experiments demonstrate that AR-GCN achieves strong generalization performance on large-scale asymmetric instances while maintaining a tiny parameter footprint of 0.628M learnable parameters and requiring only 3 epochs of training."
resource: "https://arxiv.org/abs/2612.02972"
tags:
  - "machine-learning"
  - "neural-routing-solver"
  - "vehicle-routing-problem"
  - "combinatorial-optimization"
timestamp: "2026-12-06T14:07:17Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Zhipeng Zhong"
  - literal: "Junquan Huang"
  - literal: "Yu Huang"
  - literal: "Boyuan Zheng"
  - literal: "Jungang Li"
  - literal: "Zihao Dongfang"
  - literal: "Song Dai"
  - literal: "Xuming Hu"
  - literal: "Zong-Gan Chen"
issued:
  date-parts:
    - [2026, 12, 2]

# Domain-specific custom fields
paper_id: "2612.02972"
paper_source: "openalex"
architectures:
  []
concepts:
  - name: "ar-gcn"
    description: "An efficient autoregressive graph convolutional network architecture for solving both symmetric and asymmetric vehicle routing problems."
datasets:
  []
open_questions:
  - name: "avrp-distribution-generalization"
    description: "Investigate broader distributions for asymmetric vehicle routing problems (AVRPs) beyond current datasets, specifically targeting instances where local graph patterns generalize effectively to global structures and significant distance outliers are present."
skill: "GeneralMLSkill"
processed_at: "2026-12-06T14:07:17Z"
created_at: "2026-12-06T14:07:17Z"
---

# Revisiting Autoregressive GCNs for Vehicle Routing Problems

**Authors**: Zhipeng Zhong, Junquan Huang, Yu Huang, Boyuan Zheng, Jungang Li, Zihao Dongfang, Song Dai, Xuming Hu, Zong-Gan Chen
**Date**: 2026-12-02
**Paper ID**: [openalex:2612.02972](https://arxiv.org/abs/2612.02972)

## Summary

This paper revisits the conventional design paradigm in neural vehicle routing problem (VRP) solvers by challenging the exclusive pairing of GCNs with non-autoregressive decoding. The authors propose AR-GCN, an autoregressive GCN architecture designed to handle both symmetric and asymmetric VRPs efficiently. Extensive experiments demonstrate that AR-GCN achieves strong generalization performance on large-scale asymmetric instances while maintaining a tiny parameter footprint of 0.628M learnable parameters and requiring only 3 epochs of training.

## Key Contributions

- Challenges the conventional pairing of non-autoregressive decoding with Graph Convolutional Networks (GCNs) by introducing AR-GCN, an autoregressive GCN solver for vehicle routing problems.
- Achieves advanced generalization performance on asymmetric vehicle routing problems, including optimality gaps of 1.64% on ATSP-1K and -5.29% on ACVRP-1K.
- Provides an extremely lightweight and efficient architecture requiring only 0.628M learnable parameters and 3 epochs of training.

## Open Questions & Future Work

- [[avrp-distribution-generalization]]

## Key Concepts

- [[ar-gcn]]: An efficient autoregressive graph convolutional network architecture for solving both symmetric and asymmetric vehicle routing problems.

## Archivist Review

The concept 'ar-gcn' is approved as a central architectural paradigm shift pairing autoregressive decoding with GCNs for vehicle routing. The open question regarding asymmetric VRP distribution generalization captures a specific future direction from the paper. ATSP-1K is rejected as a dataset because it denotes standard problem sizes rather than a unique dataset note.

### Approved Concepts
- AR-GCN: It challenges the conventional pairing of non-autoregressive decoding with GCNs by introducing an autoregressive GCN framework for vehicle routing problems.

### Approved Open Questions
- Generalization across Asymmetric VRP Distributions: Understanding how GCN-based autoregressive routing solvers generalize across diverse asymmetric distributions with varying outlier characteristics is crucial for establishing more robust and universal vehicle routing heuristics.

### Rejected Candidates
- [dataset] ATSP-1K (`atsip-1k`) - not_reusable: Standard problem scale benchmark instance class rather than a standalone named dataset.

## Links

- [Abstract](https://arxiv.org/abs/2612.02972)
- [PDF](https://arxiv.org/pdf/2612.02972)

