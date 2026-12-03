---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Statistical Efficiency of Distributional Temporal Difference Learning and Freedman’s Inequality in Hilbert Spaces"
description: "This paper investigates the non-asymptotic statistical rates of distributional temporal difference (TD) learning for policy evaluation. The authors propose non-parametric distributional TD learning (NTD) and categorical distributional TD learning (CTD), proving minimax-optimal sample complexity bounds under generative and Markovian data-generating processes using variance-reduction techniques. To establish these sharp statistical rates, the authors introduce a novel Freedman's inequality in Hilbert spaces that is of independent interest for infinite-dimensional online learning."
resource: "https://arxiv.org/abs/2403.05811"
tags:
  - "reinforcement-learning"
  - "stochastic-demands"
  - "time-series"
timestamp: "2026-12-03T04:32:06Z"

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
  - name: "freedmans-inequality-in-hilbert-spaces"
    description: "A novel concentration inequality for martingales in Hilbert spaces used to derive sharp non-asymptotic bounds for distributional reinforcement learning."
datasets:
  []
open_questions:
  - name: "vanilla-distributional-td-markovian-complexity"
    description: "Determine whether vanilla (non-variance-reduced) distributional temporal difference learning in the Markovian setting can achieve tight sample complexity bounds matching variance-reduced variants."
skill: "GeneralMLSkill"
processed_at: "2026-12-03T04:32:06Z"
created_at: "2026-12-03T04:32:06Z"
---

# Statistical Efficiency of Distributional Temporal Difference Learning and Freedman’s Inequality in Hilbert Spaces

**Authors**: Peng Ling Yang, Liangyu Zhang, Zhihua Zhang
**Date**: 2026-11-20
**Paper ID**: [openalex:2403.05811](https://arxiv.org/abs/2403.05811)

## Summary

This paper investigates the non-asymptotic statistical rates of distributional temporal difference (TD) learning for policy evaluation. The authors propose non-parametric distributional TD learning (NTD) and categorical distributional TD learning (CTD), proving minimax-optimal sample complexity bounds under generative and Markovian data-generating processes using variance-reduction techniques. To establish these sharp statistical rates, the authors introduce a novel Freedman's inequality in Hilbert spaces that is of independent interest for infinite-dimensional online learning.

## Key Contributions

- Proposed non-parametric distributional TD learning (NTD) and established a minimax-optimal sample complexity bound of Õ(ε^-2 μ_min^-1 (1-γ)^-3) under a generative model measured in the supremum 1-Wasserstein distance.
- Extended non-asymptotic convergence bounds to categorical distributional TD learning (CTD).
- Developed variance-reduced variants of NTD and CTD under a Markovian data-generating process achieving state-of-the-art statistical results matching classic policy evaluation.
- Established a novel Freedman’s inequality in Hilbert spaces to derive sharp statistical rates, providing a tool of independent interest for infinite-dimensional online learning.

## Open Questions & Future Work

- [[vanilla-distributional-td-markovian-complexity]]

## Key Concepts

- [[freedmans-inequality-in-hilbert-spaces]]: A novel concentration inequality for martingales in Hilbert spaces used to derive sharp non-asymptotic bounds for distributional reinforcement learning.

## Archivist Review

Approved the novel Freedman's inequality in Hilbert spaces as a valuable theoretical concept for infinite-dimensional online learning and the open question regarding vanilla distributional TD sample complexity under Markovian sampling. Rejections were unnecessary as no other candidates were present.

### Approved Concepts
- Freedman’s Inequality in Hilbert Spaces: Crucial technical tool established to prove sharp statistical rates for infinite-dimensional online learning and distributional TD learning.

### Approved Open Questions
- Vanilla Distributional TD Sample Complexity: Resolving this question would clarify whether variance reduction is fundamentally necessary to attain optimal sample complexity bounds for distributional TD learning under Markovian sampling.

## Links

- [Abstract](https://arxiv.org/abs/2403.05811)
- [PDF](https://arxiv.org/pdf/2403.05811)

