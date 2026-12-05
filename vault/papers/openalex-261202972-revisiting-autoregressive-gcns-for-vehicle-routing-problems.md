---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Revisiting Autoregressive GCNs for Vehicle Routing Problems"
description: "This paper revisits decoding strategies in neural vehicle routing problem (VRP) solvers and introduces AR-GCN, challenging the traditional dogma that graph convolutional networks (GCNs) must be paired with non-autoregressive decoding. By coupling GCN encoders with autoregressive decoding, AR-GCN achieves advanced generalization on both symmetric and asymmetric VRPs while requiring minimal parameters and training epochs. The method demonstrates strong performance on large-scale instances such as ATSP-1K and ACVRP-1K."
resource: "https://arxiv.org/abs/2612.02972"
tags:
  - "vehicle-routing-problem"
  - "neural-routing-solver"
  - "machine-learning"
timestamp: "2026-12-05T13:57:21Z"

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
    description: "An autoregressive graph convolutional network model for vehicle routing problems that couples graph convolutional encoders with autoregressive decoding."
datasets:
  []
open_questions:
  - name: "robust-min-max-clamp-avrp-distributions"
    description: "Investigate and improve the robustness of Min-Max Clamp input normalization across a broader spectrum of asymmetric vehicle routing problem distributions, specifically targeting distributions that contain significant outliers and where local graph patterns generalize effectively to global structures."
skill: "GeneralMLSkill"
processed_at: "2026-12-05T13:57:21Z"
created_at: "2026-12-05T13:57:21Z"
---

# Revisiting Autoregressive GCNs for Vehicle Routing Problems

**Authors**: Zhipeng Zhong, Junquan Huang, Yu Huang, Boyuan Zheng, Jungang Li, Zihao Dongfang, Song Dai, Xuming Hu, Zong-Gan Chen
**Date**: 2026-12-02
**Paper ID**: [openalex:2612.02972](https://arxiv.org/abs/2612.02972)

## Summary

This paper revisits decoding strategies in neural vehicle routing problem (VRP) solvers and introduces AR-GCN, challenging the traditional dogma that graph convolutional networks (GCNs) must be paired with non-autoregressive decoding. By coupling GCN encoders with autoregressive decoding, AR-GCN achieves advanced generalization on both symmetric and asymmetric VRPs while requiring minimal parameters and training epochs. The method demonstrates strong performance on large-scale instances such as ATSP-1K and ACVRP-1K.

## Key Contributions

- Challenged the conventional pairing of non-autoregressive (NAR) decoding with GCNs by introducing an autoregressive GCN (AR-GCN) framework for vehicle routing problems.
- Achieved competitive generalization performance on asymmetric vehicle routing problems, including an optimality gap of 1.64% on ATSP-1K and -5.29% on ACVRP-1K.
- Demonstrated exceptional parameter efficiency, requiring only 0.628M learnable parameters and 3 epochs of training.

## Open Questions & Future Work

- [[robust-min-max-clamp-avrp-distributions]]

## Key Concepts

- [[ar-gcn]]: An autoregressive graph convolutional network model for vehicle routing problems that couples graph convolutional encoders with autoregressive decoding.

## Archivist Review

Applied strict selection filters, approving only the core AR-GCN architecture concept and the distinct input normalization open question regarding AVRP distributions, while rejecting routine instance-scale variations and auxiliary details.

### Approved Concepts
- AR-GCN: Challenging the conventional pairing of non-autoregressive decoding with GCNs, this autoregressive graph convolutional network achieves strong generalization with minimal parameters for vehicle routing problems.

### Approved Open Questions
- Robust Min-Max Clamp for AVRPs: Robust input normalization without relying on explicit node coordinates remains a critical bottleneck for cross-distribution generalization in asymmetric routing solvers.

## Links

- [Abstract](https://arxiv.org/abs/2612.02972)
- [PDF](https://arxiv.org/pdf/2612.02972)

