---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A Neural Network-based Framework for Non-convex Multistage Stochastic Optimization"
description: "The paper proposes Multistage Stochastic Neural Networks Programming (MSNNP), a novel learning-based framework that integrates neural networks into mathematical programming to solve non-convex multistage stochastic optimization problems. Following approximate dynamic programming principles, MSNNP trains stage-specific neural networks offline to approximate cost-to-go functions and embeds them as constraints in stagewise subproblems. Theoretical analysis establishes an error-propagation bound governed by downstream Bellman residuals, which motivates a progressive stagewise fine-tuning procedure. Experiments across resource allocation, inventory management, and hydrothermal generation demonstrate that MSNNP scales efficiently to non-convex instances with up to 36 stages in under 500 seconds."
resource: "https://arxiv.org/abs/2612.17666"
tags:
  - "combinatorial-optimization"
  - "stochastic-demands"
  - "dynamic-pricing"
  - "machine-learning"
timestamp: "2026-12-20T10:33:52Z"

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
    description: "A learning-based optimization framework combining neural networks and mathematical programming to solve non-convex multistage stochastic optimization problems."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-20T10:33:52Z"
created_at: "2026-12-20T10:33:52Z"
---

# A Neural Network-based Framework for Non-convex Multistage Stochastic Optimization

**Authors**: Ying Yang, Chenxuanyin Zou, Tianwei Zhao, Qiangqiang Mao, Jiayang Ren, Yankai Cao
**Date**: 2026-12-10
**Paper ID**: [openalex:2612.17666](https://arxiv.org/abs/2612.17666)

## Summary

The paper proposes Multistage Stochastic Neural Networks Programming (MSNNP), a novel learning-based framework that integrates neural networks into mathematical programming to solve non-convex multistage stochastic optimization problems. Following approximate dynamic programming principles, MSNNP trains stage-specific neural networks offline to approximate cost-to-go functions and embeds them as constraints in stagewise subproblems. Theoretical analysis establishes an error-propagation bound governed by downstream Bellman residuals, which motivates a progressive stagewise fine-tuning procedure. Experiments across resource allocation, inventory management, and hydrothermal generation demonstrate that MSNNP scales efficiently to non-convex instances with up to 36 stages in under 500 seconds.

## Key Contributions

- Proposed Multistage Stochastic Neural Networks Programming (MSNNP), a learning-based optimization framework that trains stage-specific neural networks to approximate cost-to-go functions in multistage stochastic optimization problems.
- Derived error-propagation bounds showing that the approximation error at each stage is bounded by downstream stagewise Bellman residuals, motivating a progressive stagewise fine-tuning procedure.
- Demonstrated that MSNNP obtains objective values within 0.14% of benchmarks on convex instances and solves large-scale non-convex instances with up to 36 stages in under 500 seconds where standard EF and SDDP fail.

## Key Concepts

- [[msnnp]]: A learning-based optimization framework combining neural networks and mathematical programming to solve non-convex multistage stochastic optimization problems.

## Archivist Review

Approved the core concept msnnp as an existing vault entry, maintaining high selectivity for reusable methodologies. No open questions or datasets met the strict novelty and standalone criteria.

### Approved Concepts
- Multistage Stochastic Neural Networks Programming: Serves as the core proposed framework of the paper, combining neural networks with mathematical programming to solve non-convex multistage stochastic optimization problems.

## Links

- [Abstract](https://arxiv.org/abs/2612.17666)
- [PDF](https://arxiv.org/pdf/2612.17666)

