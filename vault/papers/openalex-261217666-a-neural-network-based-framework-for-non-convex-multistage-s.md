---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A Neural Network-based Framework for Non-convex Multistage Stochastic Optimization"
description: "This paper introduces Multistage Stochastic Neural Networks Programming (MSNNP), a learning-based optimization framework designed to tackle large-scale and non-convex multistage stochastic optimization (MSSO) problems. Following approximate dynamic programming, MSNNP trains stage-specific neural networks to approximate cost-to-go functions offline, embedding them as constraints in stagewise subproblems. The authors establish an error-propagation bound showing approximation errors are bounded by downstream Bellman residuals and propose a progressive stagewise fine-tuning procedure. Experiments across resource allocation, inventory management, and hydrothermal generation demonstrate that MSNNP successfully handles large non-convex instances with up to 36 stages in under 500 seconds."
resource: "https://arxiv.org/abs/2612.17666"
tags:
  - "stochastic-demands"
  - "time-series"
  - "control-theory"
timestamp: "2026-12-24T12:08:05Z"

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
    description: "A learning-based optimization framework that combines neural networks with mathematical programming to solve non-convex multistage stochastic optimization problems by approximating cost-to-go functions."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-24T12:08:05Z"
created_at: "2026-12-24T12:08:05Z"
---

# A Neural Network-based Framework for Non-convex Multistage Stochastic Optimization

**Authors**: Ying Yang, Chenxuanyin Zou, Tianwei Zhao, Qiangqiang Mao, Jiayang Ren, Yankai Cao
**Date**: 2026-12-10
**Paper ID**: [openalex:2612.17666](https://arxiv.org/abs/2612.17666)

## Summary

This paper introduces Multistage Stochastic Neural Networks Programming (MSNNP), a learning-based optimization framework designed to tackle large-scale and non-convex multistage stochastic optimization (MSSO) problems. Following approximate dynamic programming, MSNNP trains stage-specific neural networks to approximate cost-to-go functions offline, embedding them as constraints in stagewise subproblems. The authors establish an error-propagation bound showing approximation errors are bounded by downstream Bellman residuals and propose a progressive stagewise fine-tuning procedure. Experiments across resource allocation, inventory management, and hydrothermal generation demonstrate that MSNNP successfully handles large non-convex instances with up to 36 stages in under 500 seconds.

## Key Contributions

- Proposes Multistage Stochastic Neural Networks Programming (MSNNP), a framework combining neural networks with mathematical programming to solve non-convex multistage stochastic optimization problems.
- Establishes an error-propagation bound demonstrating that the approximation error at each stage is bounded by downstream stagewise Bellman residuals, motivating a progressive stagewise fine-tuning procedure.
- Demonstrates on resource allocation, inventory management, and hydrothermal generation that MSNNP matches convex benchmarks within 0.14% and handles large non-convex instances up to 36 stages in under 500 seconds where traditional methods fail.

## Limitations

Future work may explore tighter error bounds, broader problem classes, and improved scalability for even higher-dimensional state spaces.

## Key Concepts

- [[msnnp]]: A learning-based optimization framework that combines neural networks with mathematical programming to solve non-convex multistage stochastic optimization problems by approximating cost-to-go functions.

## Archivist Review

Approved the core methodology concept 'msnnp' (Multistage Stochastic Neural Networks Programming), which already exists in the vault. No datasets or open questions met the strict standalone thresholds for permanent vault entries.

### Approved Concepts
- Multistage Stochastic Neural Networks Programming: It is the core methodological contribution of the paper, serving as a neural network-based framework for solving non-convex multistage stochastic optimization problems.

## Links

- [Abstract](https://arxiv.org/abs/2612.17666)
- [PDF](https://arxiv.org/pdf/2612.17666)

