---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Beyond Scalar Fitness: Counterfactual Feedback for LLM-Driven Automated Heuristic Design"
description: "Large language model-driven automated heuristic design often suffers from coarse-grained scalar feedback that obscures local decision optimality gaps. To address this, the authors propose CF-AHD, an evolutionary framework that uses lightweight counterfactual interventions on offline reference solutions to provide granular feedback. By measuring objective improvements from local overrides, CF-AHD guides the LLM to formulate scale-invariant hypotheses. Evaluations across Job Shop Scheduling, Capacitated Vehicle Routing, and Online Bin Packing show that CF-AHD achieves significantly higher sample efficiency and outperforms existing baselines."
resource: "https://arxiv.org/abs/2612.11831"
tags:
  - "combinatorial-optimization"
  - "reinforcement-learning"
  - "routing-solver"
timestamp: "2026-12-19T10:35:57Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Tianao Kang"
  - literal: "Yang Tang"
issued:
  date-parts:
    - [2026, 12, 5]

# Domain-specific custom fields
paper_id: "2612.11831"
paper_source: "openalex"
architectures:
  []
concepts:
  - name: "cf-ahd"
    description: "A counterfactual-feedback evolutionary framework that leverages lightweight counterfactual interventions to guide LLM-driven automated heuristic design."
datasets:
  []
open_questions:
  - name: "counterfactual-feedback-black-box-simulation"
    description: "Investigate how to bootstrap counterfactual intervention proposals and decision-level feedback mechanisms for purely black-box simulation problems or domains that lack small-scale exact solvers or high-precision reference solutions."
skill: "GeneralMLSkill"
processed_at: "2026-12-19T10:35:57Z"
created_at: "2026-12-19T10:35:57Z"
---

# Beyond Scalar Fitness: Counterfactual Feedback for LLM-Driven Automated Heuristic Design

**Authors**: Tianao Kang, Yang Tang
**Date**: 2026-12-05
**Paper ID**: [openalex:2612.11831](https://arxiv.org/abs/2612.11831)

## Summary

Large language model-driven automated heuristic design often suffers from coarse-grained scalar feedback that obscures local decision optimality gaps. To address this, the authors propose CF-AHD, an evolutionary framework that uses lightweight counterfactual interventions on offline reference solutions to provide granular feedback. By measuring objective improvements from local overrides, CF-AHD guides the LLM to formulate scale-invariant hypotheses. Evaluations across Job Shop Scheduling, Capacitated Vehicle Routing, and Online Bin Packing show that CF-AHD achieves significantly higher sample efficiency and outperforms existing baselines.

## Key Contributions

- Proposes CF-AHD, a counterfactual-feedback evolutionary framework for LLM-driven automated heuristic design in combinatorial optimization.
- Applies lightweight counterfactual interventions on offline reference solutions to measure true objective improvements and filter high-gain divergences.
- Achieves over 2.5x higher sample efficiency and outperforms EoH, ReEvo, and LACE across JSSP, CVRPLib, and Online Bin Packing in fewer rounds.

## Open Questions & Future Work

- [[counterfactual-feedback-black-box-simulation]]

## Key Concepts

- [[cf-ahd]]: A counterfactual-feedback evolutionary framework that leverages lightweight counterfactual interventions to guide LLM-driven automated heuristic design.

## Archivist Review

Approved the core concept `cf-ahd` as it establishes a distinct counterfactual-feedback paradigm for automated heuristic design. Approved the open question regarding counterfactual feedback in black-box simulation domains lacking reference solvers. Rejected CVRPLib X as it is a standard routing benchmark dataset rather than a novel or primary standalone contribution unique to the paper.

### Approved Concepts
- CF-AHD: Introduces counterfactual feedback to LLM-driven automated heuristic design for combinatorial optimization.

### Approved Open Questions
- Counterfactual Feedback for Black-Box Simulation: This question addresses a key limitation regarding the applicability of counterfactual feedback frameworks to problem domains where reference solutions or exact solvers are entirely unavailable, broadening the scope of automated heuristic design.

## Links

- [Abstract](https://arxiv.org/abs/2612.11831)
- [PDF](https://arxiv.org/pdf/2612.11831)

