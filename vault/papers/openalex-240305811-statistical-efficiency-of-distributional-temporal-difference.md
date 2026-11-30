---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Statistical Efficiency of Distributional Temporal Difference Learning and Freedman’s Inequality in Hilbert Spaces"
description: "This paper investigates the non-asymptotic statistical efficiency of distributional temporal difference (TD) learning for policy evaluation. The authors propose non-parametric distributional TD learning (NTD) and categorical distributional TD learning (CTD), establishing minimax optimal sample complexity bounds under generative and Markovian data-generating processes. To obtain these sharp rates, they introduce a novel Freedman's inequality in Hilbert spaces, which is broadly applicable to infinite-dimensional online learning."
resource: "https://arxiv.org/abs/2403.05811"
tags:
  - "reinforcement-learning"
timestamp: "2026-11-30T16:27:52Z"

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
    description: "A novel Freedman's inequality generalized to Hilbert spaces for analyzing infinite-dimensional online learning problems."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-11-30T16:27:52Z"
created_at: "2026-11-30T16:27:52Z"
---

# Statistical Efficiency of Distributional Temporal Difference Learning and Freedman’s Inequality in Hilbert Spaces

**Authors**: Peng Ling Yang, Liangyu Zhang, Zhihua Zhang
**Date**: 2026-11-20
**Paper ID**: [openalex:2403.05811](https://arxiv.org/abs/2403.05811)

## Summary

This paper investigates the non-asymptotic statistical efficiency of distributional temporal difference (TD) learning for policy evaluation. The authors propose non-parametric distributional TD learning (NTD) and categorical distributional TD learning (CTD), establishing minimax optimal sample complexity bounds under generative and Markovian data-generating processes. To obtain these sharp rates, they introduce a novel Freedman's inequality in Hilbert spaces, which is broadly applicable to infinite-dimensional online learning.

## Key Contributions

- Proposed non-parametric distributional TD learning (NTD) and established minimax optimal sample complexity bounds in tabular MDPs using the supremum 1-Wasserstein distance.
- Proved that categorical distributional TD learning (CTD) achieves the same non-asymptotic convergence bounds as NTD.
- Developed variance-reduced variants of NTD and CTD for the Markovian sampling setting, matching state-of-the-art statistical results for classic policy evaluation.
- Established a novel Freedman's inequality in Hilbert spaces of independent interest for infinite-dimensional online learning problems.

## Key Concepts

- [[freedmans-inequality-in-hilbert-spaces]]: A novel Freedman's inequality generalized to Hilbert spaces for analyzing infinite-dimensional online learning problems.

## Archivist Review

Approved Freedman's inequality in Hilbert spaces as a genuinely novel and reusable theoretical mathematical tool for infinite-dimensional online learning. No other candidates met the rigorous standards for vault inclusion.

### Approved Concepts
- Freedman's Inequality in Hilbert Spaces: Establishes a novel concentration inequality for infinite-dimensional online learning problems that is crucial for achieving sharp statistical rates in distributional TD learning.

## Links

- [Abstract](https://arxiv.org/abs/2403.05811)
- [PDF](https://arxiv.org/pdf/2403.05811)

