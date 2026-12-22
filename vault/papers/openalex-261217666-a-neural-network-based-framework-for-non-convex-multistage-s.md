---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A Neural Network-based Framework for Non-convex Multistage Stochastic Optimization"
description: "The paper introduces Multistage Stochastic Neural Networks Programming (MSNNP), a learning-based optimization framework designed to tackle large-scale and non-convex multistage stochastic optimization problems. MSNNP trains stage-specific neural networks to approximate cost-to-go functions offline, which are then embedded as constraints in stagewise mathematical programming subproblems. Theoretical analysis establishes an error-propagation bound tied to downstream Bellman residuals, motivating a progressive stagewise fine-tuning procedure. Experiments across resource allocation, inventory management, and hydrothermal generation demonstrate that MSNNP achieves near-optimal performance on convex instances and scales effectively to large non-convex instances where standard benchmarks fail."
resource: "https://arxiv.org/abs/2612.17666"
tags:
  - "stochastic-demands"
  - "reinforcement-learning"
  - "control-theory"
  - "machine-learning"
timestamp: "2026-12-22T12:29:11Z"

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
    description: "A learning-based optimization framework that trains stage-specific neural networks to approximate cost-to-go functions in multistage stochastic optimization."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-22T12:29:11Z"
created_at: "2026-12-22T12:29:11Z"
---

# A Neural Network-based Framework for Non-convex Multistage Stochastic Optimization

**Authors**: Ying Yang, Chenxuanyin Zou, Tianwei Zhao, Qiangqiang Mao, Jiayang Ren, Yankai Cao
**Date**: 2026-12-10
**Paper ID**: [openalex:2612.17666](https://arxiv.org/abs/2612.17666)

## Summary

The paper introduces Multistage Stochastic Neural Networks Programming (MSNNP), a learning-based optimization framework designed to tackle large-scale and non-convex multistage stochastic optimization problems. MSNNP trains stage-specific neural networks to approximate cost-to-go functions offline, which are then embedded as constraints in stagewise mathematical programming subproblems. Theoretical analysis establishes an error-propagation bound tied to downstream Bellman residuals, motivating a progressive stagewise fine-tuning procedure. Experiments across resource allocation, inventory management, and hydrothermal generation demonstrate that MSNNP achieves near-optimal performance on convex instances and scales effectively to large non-convex instances where standard benchmarks fail.

## Key Contributions

- Proposed MSNNP, a learning-based framework combining neural networks with mathematical programming to solve non-convex multistage stochastic optimization problems.
- Derived an error-propagation bound showing that the approximation error at each stage is bounded by the sum of downstream stagewise Bellman residuals.
- Demonstrated through experiments on resource allocation, inventory management, and hydrothermal generation that MSNNP matches convex benchmarks within 0.14% while scaling to large non-convex instances with up to 36 stages in under 500 seconds.

## Key Concepts

- [[msnnp]]: A learning-based optimization framework that trains stage-specific neural networks to approximate cost-to-go functions in multistage stochastic optimization.

## Archivist Review

We approved the core concept 'msnnp' (Multistage Stochastic Neural Networks Programming) as it already exists in the vault and represents the primary methodological contribution of the paper. No new concepts or open questions met the rigorous scarcity or novelty thresholds required for standalone notes.

### Approved Concepts
- Multistage Stochastic Neural Networks Programming: Serves as the core proposed framework of the paper, combining neural networks and mathematical programming for non-convex multistage stochastic optimization.

## Links

- [Abstract](https://arxiv.org/abs/2612.17666)
- [PDF](https://arxiv.org/pdf/2612.17666)

