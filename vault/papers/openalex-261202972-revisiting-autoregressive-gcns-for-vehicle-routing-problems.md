---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Revisiting Autoregressive GCNs for Vehicle Routing Problems"
description: "This paper challenges the conventional pairing of non-autoregressive decoding with graph convolutional networks (GCNs) in neural vehicle routing problem (VRP) solvers by introducing AR-GCN. The proposed autoregressive GCN architecture efficiently handles both symmetric and asymmetric VRPs, achieving strong generalization performance (such as 1.64% optimality gap on ATSP-1K) while requiring only 0.628M parameters and 3 epochs of training."
resource: "https://arxiv.org/abs/2612.02972"
tags:
  - "neural-routing-solver"
  - "vehicle-routing-problem"
  - "combinatorial-optimization"
  - "machine-learning"
timestamp: "2026-12-12T20:19:58Z"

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
    description: "An efficient and generalizable autoregressive graph convolutional network for both symmetric and asymmetric vehicle routing problems."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-12T20:19:58Z"
created_at: "2026-12-12T20:19:58Z"
---

# Revisiting Autoregressive GCNs for Vehicle Routing Problems

**Authors**: Zhipeng Zhong, Junquan Huang, Yu Huang, Boyuan Zheng, Jungang Li, Zihao Dongfang, Song Dai, Xuming Hu, Zong-Gan Chen
**Date**: 2026-12-02
**Paper ID**: [openalex:2612.02972](https://arxiv.org/abs/2612.02972)

## Summary

This paper challenges the conventional pairing of non-autoregressive decoding with graph convolutional networks (GCNs) in neural vehicle routing problem (VRP) solvers by introducing AR-GCN. The proposed autoregressive GCN architecture efficiently handles both symmetric and asymmetric VRPs, achieving strong generalization performance (such as 1.64% optimality gap on ATSP-1K) while requiring only 0.628M parameters and 3 epochs of training.

## Key Contributions

- Challenged the conventional pairing of non-autoregressive decoding with GCNs by introducing AR-GCN for vehicle routing problems.
- Achieved advanced generalization performance with an optimality gap of 1.64% on ATSP-1K and -5.29% on ACVRP-1K.
- Required only 0.628M learnable parameters and 3-epoch training, demonstrating high sample and parameter efficiency.

## Key Concepts

- [[ar-gcn]]: An efficient and generalizable autoregressive graph convolutional network for both symmetric and asymmetric vehicle routing problems.

## Archivist Review

Approved the established AR-GCN concept which already exists in the vault, while rejecting the open question due to its speculative nature regarding future distributions and outlier types.

### Approved Concepts
- AR-GCN: Challenges the conventional pairing of NAR decoding with GCNs by introducing an autoregressive graph convolutional network for vehicle routing problems.

### Rejected Candidates
- [open_question] Generalization and Sparsification for AVRPs (`generalizable-sparsification-and-normalization-for-avrps-and-non-euclidean-routing`) - weak_evidence: Routine future work direction proposing further investigation of distributions and outlier handling without a fully defined technical bottleneck framework.
- [dataset] ATSP-1K and ACVRP-1K Benchmarks (`atsp-1k-acvrp-1k`) - not_reusable: These are problem scale benchmarks rather than standalone curated dataset assets.

## Links

- [Abstract](https://arxiv.org/abs/2612.02972)
- [PDF](https://arxiv.org/pdf/2612.02972)

