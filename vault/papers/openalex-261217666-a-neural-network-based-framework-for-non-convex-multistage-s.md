---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A Neural Network-based Framework for Non-convex Multistage Stochastic Optimization"
description: "The paper proposes Multistage Stochastic Neural Networks Programming (MSNNP), a framework that integrates neural networks into mathematical programming to solve complex multistage stochastic optimization problems. By training stage-specific neural networks to approximate cost-to-go functions and embedding them as constraints, the method bypasses the exponential scaling of extensive forms and the convexity requirements of stochastic dual dynamic programming. Experiments across resource allocation, inventory management, and hydrothermal generation demonstrate that MSNNP achieves near-optimal objective values on convex problems and efficiently solves large non-convex instances within 500 seconds."
resource: "https://arxiv.org/abs/2612.17666"
tags:
  - "combinatorial-optimization"
  - "stochastic-demands"
  - "time-series"
  - "reinforcement-learning"
timestamp: "2026-12-17T11:33:05Z"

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
    description: "A learning-based optimization framework combining neural networks and mathematical programming to solve multistage stochastic optimization problems."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-17T11:33:05Z"
created_at: "2026-12-17T11:33:05Z"
---

# A Neural Network-based Framework for Non-convex Multistage Stochastic Optimization

**Authors**: Ying Yang, Chenxuanyin Zou, Tianwei Zhao, Qiangqiang Mao, Jiayang Ren, Yankai Cao
**Date**: 2026-12-10
**Paper ID**: [openalex:2612.17666](https://arxiv.org/abs/2612.17666)

## Summary

The paper proposes Multistage Stochastic Neural Networks Programming (MSNNP), a framework that integrates neural networks into mathematical programming to solve complex multistage stochastic optimization problems. By training stage-specific neural networks to approximate cost-to-go functions and embedding them as constraints, the method bypasses the exponential scaling of extensive forms and the convexity requirements of stochastic dual dynamic programming. Experiments across resource allocation, inventory management, and hydrothermal generation demonstrate that MSNNP achieves near-optimal objective values on convex problems and efficiently solves large non-convex instances within 500 seconds.

## Key Contributions

- Proposes Multistage Stochastic Neural Networks Programming (MSNNP), combining neural networks to approximate cost-to-go functions with mathematical programming for multistage stochastic optimization.
- Adapts an error-propagation bound demonstrating that the approximation error at each stage is bounded by downstream stagewise Bellman residuals.
- Introduces a progressive stagewise fine-tuning procedure that reduces error accumulation and ensures conditional uniform convergence.
- Demonstrates near-optimal performance within 0.14% of benchmarks on convex instances and scalable solutions under 500 seconds for large non-convex instances with up to 36 stages.

## Key Concepts

- [[msnnp]]: A learning-based optimization framework combining neural networks and mathematical programming to solve multistage stochastic optimization problems.

## Archivist Review

Approved the core framework concept 'msnnp' as it represents a distinct and reusable integration of neural networks with mathematical programming for multistage stochastic optimization. No open questions or datasets met the strict novelty and standalone threshold.

### Approved Concepts
- Multistage Stochastic Neural Networks Programming (MSNNP): It is the core methodological contribution of the paper, enabling scalable non-convex multistage stochastic optimization via embedded cost-to-go function approximation.

## Links

- [Abstract](https://arxiv.org/abs/2612.17666)
- [PDF](https://arxiv.org/pdf/2612.17666)

