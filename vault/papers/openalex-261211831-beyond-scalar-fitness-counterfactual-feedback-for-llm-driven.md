---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Beyond Scalar Fitness: Counterfactual Feedback for LLM-Driven Automated Heuristic Design"
description: "This paper introduces CF-AHD, a counterfactual-feedback evolutionary framework for large language model-driven automated heuristic design (LLM-AHD) in combinatorial optimization. To overcome the limitations of instance-level scalar fitness and heavy deep reinforcement learning teacher overhead, CF-AHD uses lightweight counterfactual interventions on small-scale offline reference solutions to pinpoint local decision optimality gaps. This fine-grained feedback guides the LLM in evolving scale-invariant heuristics, achieving superior sample efficiency and performance across Job Shop Scheduling, Capacitated Vehicle Routing, and Bin Packing."
resource: "https://arxiv.org/abs/2612.11831"
tags:
  - "combinatorial-optimization"
  - "reinforcement-learning"
  - "vehicle-routing-problem"
timestamp: "2026-12-13T19:49:08Z"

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
    description: "A counterfactual-feedback evolutionary framework for LLM-driven automated heuristic design that uses lightweight interventions on offline reference solutions to guide code evolution."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-13T19:49:08Z"
created_at: "2026-12-13T19:49:08Z"
---

# Beyond Scalar Fitness: Counterfactual Feedback for LLM-Driven Automated Heuristic Design

**Authors**: Tianao Kang, Yang Tang
**Date**: 2026-12-05
**Paper ID**: [openalex:2612.11831](https://arxiv.org/abs/2612.11831)

## Summary

This paper introduces CF-AHD, a counterfactual-feedback evolutionary framework for large language model-driven automated heuristic design (LLM-AHD) in combinatorial optimization. To overcome the limitations of instance-level scalar fitness and heavy deep reinforcement learning teacher overhead, CF-AHD uses lightweight counterfactual interventions on small-scale offline reference solutions to pinpoint local decision optimality gaps. This fine-grained feedback guides the LLM in evolving scale-invariant heuristics, achieving superior sample efficiency and performance across Job Shop Scheduling, Capacitated Vehicle Routing, and Bin Packing.

## Key Contributions

- Proposed CF-AHD, a counterfactual-feedback evolutionary framework for LLM-driven automated heuristic design that operates under few-shot, low-cost offline demonstrations without requiring heavy DRL teacher training.
- Employs lightweight counterfactual interventions on small-scale offline reference solutions to measure true objective improvements and guide LLM code generation.
- Achieves over 2.5x higher sample efficiency and outperforms EoH, ReEvo, and LACE across JSSP, Capacitated Vehicle Routing, and Bin Packing benchmarks in fewer rounds.

## Limitations

Relies on the availability of small-scale offline reference solutions for constructing counterfactual interventions.

## Key Concepts

- [[cf-ahd]]: A counterfactual-feedback evolutionary framework for LLM-driven automated heuristic design that uses lightweight interventions on offline reference solutions to guide code evolution.

## Archivist Review

Approved CF-AHD as it is already present in the existing vault as a canonical concept and represents a novel framework for LLM-driven automated heuristic design. No other candidates met the strict novelty or open-question standards.

### Approved Concepts
- CF-AHD: Introduces a novel counterfactual-feedback evolutionary framework for LLM-driven automated heuristic design that avoids the heavy training overhead of deep reinforcement learning teachers.

### Rejected Candidates
- [concept] Counterfactual Feedback Evolutionary Framework (`counterfactual-feedback-evolutionary-framework`) - duplicate_existing: Redundant with CF-AHD concept which captures the exact same methodological contribution.

## Links

- [Abstract](https://arxiv.org/abs/2612.11831)
- [PDF](https://arxiv.org/pdf/2612.11831)

