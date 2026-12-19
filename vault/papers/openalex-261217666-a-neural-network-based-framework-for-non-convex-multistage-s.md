---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A Neural Network-based Framework for Non-convex Multistage Stochastic Optimization"
description: "The paper introduces Multistage Stochastic Neural Networks Programming (MSNNP), a learning-based framework for solving non-convex multistage stochastic optimization problems by training stage-specific neural networks to approximate cost-to-go functions. By embedding these trained networks as constraints in stagewise subproblems, MSNNP overcomes the curse of dimensionality in extensive forms and the convexity requirements of stochastic dual dynamic programming. Theoretical error-propagation bounds motivate a progressive fine-tuning procedure, and experiments on resource allocation, inventory management, and hydrothermal generation demonstrate efficient scalability to non-convex settings with up to 36 stages."
resource: "https://arxiv.org/abs/2612.17666"
tags:
  - "combinatorial-optimization"
  - "machine-learning"
  - "stochastic-demands"
  - "time-series"
timestamp: "2026-12-19T10:32:54Z"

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
    description: "A learning-based optimization framework for multistage stochastic optimization that trains stage-specific neural networks to approximate cost-to-go functions."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-19T10:32:54Z"
created_at: "2026-12-19T10:32:54Z"
---

# A Neural Network-based Framework for Non-convex Multistage Stochastic Optimization

**Authors**: Ying Yang, Chenxuanyin Zou, Tianwei Zhao, Qiangqiang Mao, Jiayang Ren, Yankai Cao
**Date**: 2026-12-10
**Paper ID**: [openalex:2612.17666](https://arxiv.org/abs/2612.17666)

## Summary

The paper introduces Multistage Stochastic Neural Networks Programming (MSNNP), a learning-based framework for solving non-convex multistage stochastic optimization problems by training stage-specific neural networks to approximate cost-to-go functions. By embedding these trained networks as constraints in stagewise subproblems, MSNNP overcomes the curse of dimensionality in extensive forms and the convexity requirements of stochastic dual dynamic programming. Theoretical error-propagation bounds motivate a progressive fine-tuning procedure, and experiments on resource allocation, inventory management, and hydrothermal generation demonstrate efficient scalability to non-convex settings with up to 36 stages.

## Key Contributions

- Proposes MSNNP, a learning-based framework combining neural networks with mathematical programming for non-convex multistage stochastic optimization.
- Establishes an error-propagation bound showing that approximation error at each stage is bounded by the sum of downstream stagewise Bellman residuals.
- Demonstrates that MSNNP obtains objective values within 0.14% of benchmarks on convex instances while maintaining tractable solution times.
- Solves non-convex instances with up to 36 stages in under 500 seconds where standard SDDP is inapplicable and EF is computationally intractable.

## Limitations

Future work could explore tighter error bounds and broader applications to other sequential decision-making domains.

## Key Concepts

- [[msnnp]]: A learning-based optimization framework for multistage stochastic optimization that trains stage-specific neural networks to approximate cost-to-go functions.

## Archivist Review

Approved MSNNP since it is already present in the existing vault (as msnnp) and represents the central methodology of the paper. No new concepts or open questions met the stringent threshold for standalone vault notes.

### Approved Concepts
- Multistage Stochastic Neural Networks Programming: Introduces a novel framework combining neural networks with mathematical programming to solve non-convex multistage stochastic optimization problems.

## Links

- [Abstract](https://arxiv.org/abs/2612.17666)
- [PDF](https://arxiv.org/pdf/2612.17666)

