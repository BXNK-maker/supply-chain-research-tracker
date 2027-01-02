---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A survey on bounding techniques for stochastic optimization problems"
description: "This paper provides a comprehensive survey of bounding techniques for stochastic optimization problems, covering both two-stage and multi-stage formulations. It reviews functional and distributional approximations linked to the generalized moment problem as well as scenario grouping approaches. Additionally, the survey explores recent advances such as decision-dependent uncertainty and multi-horizon optimization, illustrating the methods through a multi-stage inventory management problem."
resource: "https://arxiv.org/abs/2612.50172"
tags:
  - "operations-research"
  - "stochastic-demands"
  - "inventory-management"
timestamp: "2027-01-02T11:57:20Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Francesca Maggioni"
  - literal: "Andrea Spinelli"
issued:
  date-parts:
    - [2026, 12, 31]

# Domain-specific custom fields
paper_id: "2612.50172"
paper_source: "openalex"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  - name: "bounding-techniques-decision-dependent-uncertainty"
    description: "Extend existing bounding techniques, particularly functional approximation approaches and stochastic dominance relations, to derive guaranteed lower and upper bounds for stochastic optimization problems with decision-dependent (endogenous) uncertainty."
  - name: "integration-bounding-techniques-decomposition-algorithms"
    description: "Investigate the systematic integration of bounding techniques with decomposition algorithms such as stochastic dual dynamic programming and progressive hedging to accelerate convergence and enhance computational performance on large-scale instances."
skill: "GeneralMLSkill"
processed_at: "2027-01-02T11:57:20Z"
created_at: "2027-01-02T11:57:20Z"
---

# A survey on bounding techniques for stochastic optimization problems

**Authors**: Francesca Maggioni, Andrea Spinelli
**Date**: 2026-12-31
**Paper ID**: [openalex:2612.50172](https://arxiv.org/abs/2612.50172)

## Summary

This paper provides a comprehensive survey of bounding techniques for stochastic optimization problems, covering both two-stage and multi-stage formulations. It reviews functional and distributional approximations linked to the generalized moment problem as well as scenario grouping approaches. Additionally, the survey explores recent advances such as decision-dependent uncertainty and multi-horizon optimization, illustrating the methods through a multi-stage inventory management problem.

## Key Contributions

- Reviews and categorizes main bounding techniques for two-stage and multi-stage stochastic optimization problems.
- Examines functional and distributional approximations and their connections with the generalized moment problem.
- Analyzes bounding techniques based on scenario grouping alongside theoretical foundations and practical implementations.
- Discusses recent methodological developments including decision-dependent uncertainty, multi-horizon stochastic optimization, and integration with decomposition algorithms.

## Open Questions & Future Work

- [[bounding-techniques-decision-dependent-uncertainty]]
- [[integration-bounding-techniques-decomposition-algorithms]]

## Archivist Review

Approved two substantive open research questions concerning stochastic programming bounds for decision-dependent uncertainty and their integration with decomposition algorithms, following strict standards against adding survey-level concepts or minor implementation artifacts.

### Approved Open Questions
- Bounds for Decision-Dependent Uncertainty: Extending bounding techniques to decision-dependent uncertainty is critical for strategic applications where management decisions alter the underlying uncertainty distribution or information structure, but existing tools are largely restricted to exogenous uncertainty.
- Integration with Decomposition Algorithms: Integrating bounding techniques with decomposition algorithms bridges the gap between static bound generation and dynamic solution methods, potentially offering breakthroughs in solving large-scale multi-stage stochastic programs.

## Links

- [Abstract](https://arxiv.org/abs/2612.50172)
- [PDF](https://arxiv.org/pdf/2612.50172)

