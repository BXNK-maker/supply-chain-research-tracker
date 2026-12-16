---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A Neural Network-based Framework for Non-convex Multistage Stochastic Optimization"
description: "This paper introduces Multistage Stochastic Neural Networks Programming (MSNNP), a learning-based framework for solving large-scale and non-convex multistage stochastic optimization problems. MSNNP trains stage-specific neural networks offline to approximate cost-to-go functions and embeds them into mathematical programming subproblems based on approximate dynamic programming. Theoretical analysis provides an error-propagation bound showing that approximation errors are bounded by downstream Bellman residuals, motivating a progressive fine-tuning procedure. Experiments across resource allocation, inventory management, and hydrothermal generation demonstrate that MSNNP matches convex benchmarks closely while efficiently solving large non-convex instances where standard methods fail."
resource: "https://arxiv.org/abs/2612.17666"
tags:
  - "stochastic-demands"
  - "machine-learning"
timestamp: "2026-12-16T15:58:54Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Ying Yang"
  - literal: "Chenxuanyin Zou"
  - literal: "Tianwei Zhao"
  - literal: "Qiangqiang Mao"
  - literal: "Jiayang Ren"
  - literal: "Yankai Cao"
issued:
  date-parts:
    - [2026, 12, 10]

# Domain-specific custom fields
paper_id: "2612.17666"
paper_source: "openalex"
architectures:
  []
concepts:
  - name: "multistage-stochastic-neural-networks-programming"
    description: "A learning-based framework combining neural networks with mathematical programming to approximate cost-to-go functions in multistage stochastic optimization."
datasets:
  []
open_questions:
  - name: "adaptive-transfer-learning-msso"
    description: "Future research needs to study adaptive data-generation strategies and transfer-learning methods that allow trained models to be reused across related problem structures and varying domain distributions without requiring full problem-specific retraining."
skill: "GeneralMLSkill"
processed_at: "2026-12-16T15:58:54Z"
created_at: "2026-12-16T15:58:54Z"
---

# A Neural Network-based Framework for Non-convex Multistage Stochastic Optimization

**Authors**: Ying Yang, Chenxuanyin Zou, Tianwei Zhao, Qiangqiang Mao, Jiayang Ren, Yankai Cao
**Date**: 2026-12-10
**Paper ID**: [openalex:2612.17666](https://arxiv.org/abs/2612.17666)

## Summary

This paper introduces Multistage Stochastic Neural Networks Programming (MSNNP), a learning-based framework for solving large-scale and non-convex multistage stochastic optimization problems. MSNNP trains stage-specific neural networks offline to approximate cost-to-go functions and embeds them into mathematical programming subproblems based on approximate dynamic programming. Theoretical analysis provides an error-propagation bound showing that approximation errors are bounded by downstream Bellman residuals, motivating a progressive fine-tuning procedure. Experiments across resource allocation, inventory management, and hydrothermal generation demonstrate that MSNNP matches convex benchmarks closely while efficiently solving large non-convex instances where standard methods fail.

## Key Contributions

- Proposed Multistage Stochastic Neural Networks Programming (MSNNP), a framework combining neural networks and mathematical programming to solve non-convex multistage stochastic optimization problems.
- Derived an error-propagation bound demonstrating that the approximation error at each stage is bounded by the sum of downstream stagewise Bellman residuals.
- Achieved objective values within 0.14% of benchmarks on convex instances while maintaining tractable solution times.
- Generated solutions for large non-convex instances with up to 36 stages in under 500 seconds where traditional methods like EF and SDDP fail.

## Open Questions & Future Work

- [[adaptive-transfer-learning-msso]]

## Key Concepts

- [[multistage-stochastic-neural-networks-programming]]: A learning-based framework combining neural networks with mathematical programming to approximate cost-to-go functions in multistage stochastic optimization.

## Archivist Review

Approved the core framework concept (MSNNP) as a distinct, reusable methodology for non-convex multistage stochastic optimization, and approved the open question regarding adaptive data generation and transfer learning. No datasets met the strict criteria for standalone archival.

### Approved Concepts
- Multistage Stochastic Neural Networks Programming: It is the core methodological contribution of the paper, enabling scalable non-convex multistage stochastic optimization by combining neural networks with mathematical programming.

### Approved Open Questions
- Adaptive Data Generation and Transfer Learning: Improving transferability and data-generation efficiency is critical for scaling neural-network-embedded optimization to broader classes of sequential decision problems.

## Links

- [Abstract](https://arxiv.org/abs/2612.17666)
- [PDF](https://arxiv.org/pdf/2612.17666)

