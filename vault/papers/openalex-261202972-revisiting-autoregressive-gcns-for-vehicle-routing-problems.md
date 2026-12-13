---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Revisiting Autoregressive GCNs for Vehicle Routing Problems"
description: "Autoregressive attention models have dominated neural vehicle routing problem (VRP) solvers, whereas GCNs have historically been restricted to non-autoregressive decoding. This paper challenges this paradigm by introducing AR-GCN, an efficient autoregressive GCN architecture that supports both symmetric and asymmetric VRPs. Extensive experiments show that AR-GCN delivers advanced generalization performance on large-scale instances while requiring only 0.628 million parameters and 3 training epochs."
resource: "https://arxiv.org/abs/2612.02972"
tags:
  - "vehicle-routing-problem"
  - "neural-routing-solver"
  - "combinatorial-optimization"
  - "machine-learning"
timestamp: "2026-12-13T19:40:44Z"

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
    description: "An efficient autoregressive graph convolutional network architecture designed for solving both symmetric and asymmetric vehicle routing problems."
datasets:
  []
open_questions:
  - name: "graph-sparsification-avrps"
    description: "Investigate low-loss graph sparsification and input normalization strategies for large-scale Asymmetric Vehicle Routing Problems (AVRPs) to maintain full-graph benefits while reducing computational overhead."
skill: "GeneralMLSkill"
processed_at: "2026-12-13T19:40:44Z"
created_at: "2026-12-13T19:40:44Z"
---

# Revisiting Autoregressive GCNs for Vehicle Routing Problems

**Authors**: Zhipeng Zhong, Junquan Huang, Yu Huang, Boyuan Zheng, Jungang Li, Zihao Dongfang, Song Dai, Xuming Hu, Zong-Gan Chen
**Date**: 2026-12-02
**Paper ID**: [openalex:2612.02972](https://arxiv.org/abs/2612.02972)

## Summary

Autoregressive attention models have dominated neural vehicle routing problem (VRP) solvers, whereas GCNs have historically been restricted to non-autoregressive decoding. This paper challenges this paradigm by introducing AR-GCN, an efficient autoregressive GCN architecture that supports both symmetric and asymmetric VRPs. Extensive experiments show that AR-GCN delivers advanced generalization performance on large-scale instances while requiring only 0.628 million parameters and 3 training epochs.

## Key Contributions

- Introduces AR-GCN, challenging the conventional pairing of non-autoregressive decoding with GCNs by employing an efficient autoregressive decoding strategy for graph convolutional networks.
- Achieves advanced generalization performance on asymmetric vehicle routing problems, including an optimality gap of 1.64% on ATSP-1K and -5.29% on ACVRP-1K.
- Demonstrates high parameter efficiency and training speed, requiring only 0.628M learnable parameters and 3 epochs of training.

## Open Questions & Future Work

- [[graph-sparsification-avrps]]

## Key Concepts

- [[ar-gcn]]: An efficient autoregressive graph convolutional network architecture designed for solving both symmetric and asymmetric vehicle routing problems.

## Archivist Review

Approved the core AR-GCN concept because it challenges the standard paradigm of pairing GCNs with non-autoregressive decoding. Approved the open question on graph sparsification for AVRPs as it identifies a concrete algorithmic scaling bottleneck in routing solvers. No standalone datasets qualified under the strict naming criteria.

### Approved Concepts
- AR-GCN: Challengers the conventional pairing of non-autoregressive decoding with GCNs by introducing an efficient autoregressive GCN architecture for vehicle routing problems.

### Approved Open Questions
- Graph Sparsification for AVRPs: Crucial for scaling autoregressive GCN solvers to massive asymmetric routing instances without prohibitive memory and compute requirements.

## Links

- [Abstract](https://arxiv.org/abs/2612.02972)
- [PDF](https://arxiv.org/pdf/2612.02972)

