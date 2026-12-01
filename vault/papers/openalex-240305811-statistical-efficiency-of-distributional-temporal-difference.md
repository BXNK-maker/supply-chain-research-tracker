---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Statistical Efficiency of Distributional Temporal Difference Learning and Freedman’s Inequality in Hilbert Spaces"
description: "This paper investigates the non-asymptotic statistical rates of distributional temporal difference (TD) learning for distributional policy evaluation in reinforcement learning. The authors propose non-parametric distributional TD learning (NTD) and categorical distributional TD learning (CTD), establishing minimax optimal sample complexity bounds under generative and Markovian data-generating processes using variance-reduction techniques. To achieve these sharp statistical rates, the paper establishes a novel Freedman's inequality in Hilbert spaces, which is of independent interest for infinite-dimensional online learning problems. Numerical experiments on an inventory management problem validate the theoretical findings."
resource: "https://arxiv.org/abs/2403.05811"
tags:
  - "reinforcement-learning"
  - "time-series"
timestamp: "2026-12-01T23:23:47Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Peng Ling Yang"
  - literal: "Liangyu Zhang"
  - literal: "Zhihua Zhang"
issued:
  date-parts:
    - [2026, 11, 20]

# Domain-specific custom fields
paper_id: "2403.05811"
paper_source: "openalex"
architectures:
  []
concepts:
  - name: "non-parametric-distributional-temporal-difference-learning"
    description: "A non-parametric distributional temporal difference learning algorithm designed for theoretical analysis of return distributions in reinforcement learning."
datasets:
  []
open_questions:
  - name: "vanilla-distributional-td-markovian-sample-complexity"
    description: "Determine whether vanilla (non-variance-reduced) distributional temporal difference learning in the Markovian setting can achieve a tight sample complexity bound matching the variance-reduced variants or classic policy evaluation results."
skill: "GeneralMLSkill"
processed_at: "2026-12-01T23:23:47Z"
created_at: "2026-12-01T23:23:47Z"
---

# Statistical Efficiency of Distributional Temporal Difference Learning and Freedman’s Inequality in Hilbert Spaces

**Authors**: Peng Ling Yang, Liangyu Zhang, Zhihua Zhang
**Date**: 2026-11-20
**Paper ID**: [openalex:2403.05811](https://arxiv.org/abs/2403.05811)

## Summary

This paper investigates the non-asymptotic statistical rates of distributional temporal difference (TD) learning for distributional policy evaluation in reinforcement learning. The authors propose non-parametric distributional TD learning (NTD) and categorical distributional TD learning (CTD), establishing minimax optimal sample complexity bounds under generative and Markovian data-generating processes using variance-reduction techniques. To achieve these sharp statistical rates, the paper establishes a novel Freedman's inequality in Hilbert spaces, which is of independent interest for infinite-dimensional online learning problems. Numerical experiments on an inventory management problem validate the theoretical findings.

## Key Contributions

- Proposed non-parametric distributional temporal difference learning (NTD) and established a minimax optimal sample complexity bound of Õ(ε−2 μ min−1 (1−γ)−3) under a generative model.
- Revisited categorical distributional TD learning (CTD) and proved matching non-asymptotic convergence bounds.
- Proposed variance-reduced variants of NTD and CTD for the Markovian setting, matching state-of-the-art statistical results for classic policy evaluation.
- Established a novel Freedman’s inequality in Hilbert spaces to achieve sharp statistical rates, of independent interest for infinite-dimensional online learning.

## Open Questions & Future Work

- [[vanilla-distributional-td-markovian-sample-complexity]]

## Key Concepts

- [[non-parametric-distributional-temporal-difference-learning]]: A non-parametric distributional temporal difference learning algorithm designed for theoretical analysis of return distributions in reinforcement learning.

## Archivist Review

Freedman's Inequality in Hilbert Spaces is already present in the vault, so it was filtered out as a duplicate. Non-Parametric Distributional Temporal Difference Learning is approved as a core theoretical concept. The open question regarding vanilla distributional TD sample complexity is approved as it addresses a precise unresolved algorithmic gap.

### Approved Concepts
- Non-Parametric Distributional Temporal Difference Learning: It is the core algorithmic framework introduced for analyzing the non-asymptotic statistical rates of distributional policy evaluation.

### Approved Open Questions
- Vanilla Distributional TD Sample Complexity: Resolving this would clarify whether variance reduction is strictly necessary for optimal sample complexity in asynchronous distributional reinforcement learning, streamlining algorithm design for infinite-dimensional distributional policy evaluation.

### Rejected Candidates
- [concept] Freedman's Inequality in Hilbert Spaces (`freedmans-inequality-in-hilbert-spaces`) - duplicate_existing: Already exists in vault as freedmans-inequality-in-hilbert-spaces.

## Links

- [Abstract](https://arxiv.org/abs/2403.05811)
- [PDF](https://arxiv.org/pdf/2403.05811)

