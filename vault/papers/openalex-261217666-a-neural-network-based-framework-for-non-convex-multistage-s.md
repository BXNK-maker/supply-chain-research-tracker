---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A Neural Network-based Framework for Non-convex Multistage Stochastic Optimization"
description: "The paper introduces Multistage Stochastic Neural Networks Programming (MSNNP), a framework combining neural networks with mathematical programming to solve large-scale and non-convex multistage stochastic optimization problems. By approximating cost-to-go functions offline with stage-specific neural networks and embedding them into stagewise subproblems, MSNNP overcomes the exponential growth of extensive forms and the convexity requirements of stochastic dual dynamic programming. Theoretical analysis establishes an error-propagation bound tied to downstream Bellman residuals, leading to a progressive fine-tuning strategy that curbs error accumulation. Experiments across resource allocation, inventory management, and hydrothermal generation confirm that MSNNP handles complex non-convex instances with up to 36 stages efficiently while remaining competitive on convex baselines."
resource: "https://arxiv.org/abs/2612.17666"
tags:
  - "stochastic-demands"
  - "reinforcement-learning"
timestamp: "2026-12-23T12:06:47Z"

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
  - name: "msnnp"
    description: "A learning-based optimization framework that trains stage-specific neural networks to approximate cost-to-go functions in multistage stochastic optimization problems."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-23T12:06:47Z"
created_at: "2026-12-23T12:06:47Z"
---

# A Neural Network-based Framework for Non-convex Multistage Stochastic Optimization

**Authors**: Ying Yang, Chenxuanyin Zou, Tianwei Zhao, Qiangqiang Mao, Jiayang Ren, Yankai Cao
**Date**: 2026-12-10
**Paper ID**: [openalex:2612.17666](https://arxiv.org/abs/2612.17666)

## Summary

The paper introduces Multistage Stochastic Neural Networks Programming (MSNNP), a framework combining neural networks with mathematical programming to solve large-scale and non-convex multistage stochastic optimization problems. By approximating cost-to-go functions offline with stage-specific neural networks and embedding them into stagewise subproblems, MSNNP overcomes the exponential growth of extensive forms and the convexity requirements of stochastic dual dynamic programming. Theoretical analysis establishes an error-propagation bound tied to downstream Bellman residuals, leading to a progressive fine-tuning strategy that curbs error accumulation. Experiments across resource allocation, inventory management, and hydrothermal generation confirm that MSNNP handles complex non-convex instances with up to 36 stages efficiently while remaining competitive on convex baselines.

## Key Contributions

- Proposes Multistage Stochastic Neural Networks Programming (MSNNP), combining neural networks with mathematical programming to approximate cost-to-go functions for multistage stochastic optimization.
- Establishes an error-propagation bound showing that stagewise approximation error is bounded by downstream Bellman residuals, motivating a progressive fine-tuning procedure.
- Demonstrates on convex instances that MSNNP achieves objective values within 0.14% of extensive form and SDDP benchmarks with tractable solution times.
- Solves large-scale non-convex instances with up to 36 stages in under 500 seconds where standard SDDP and extensive form methods fail.

## Limitations

Future work could explore tighter theoretical error bounds and extensions to broader classes of infinite-horizon or decentralized sequential decision problems.

## Key Concepts

- [[msnnp]]: A learning-based optimization framework that trains stage-specific neural networks to approximate cost-to-go functions in multistage stochastic optimization problems.

## Archivist Review

Approved the central framework concept (msnnp), which already exists in the vault. No new open questions or datasets met the strict novelty and scarcity standards.

### Approved Concepts
- Multistage Stochastic Neural Networks Programming: Central methodological contribution of the paper, enabling scalable non-convex multistage stochastic optimization.

## Links

- [Abstract](https://arxiv.org/abs/2612.17666)
- [PDF](https://arxiv.org/pdf/2612.17666)

