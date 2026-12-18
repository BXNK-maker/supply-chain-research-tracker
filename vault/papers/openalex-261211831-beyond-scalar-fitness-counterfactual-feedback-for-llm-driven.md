---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Beyond Scalar Fitness: Counterfactual Feedback for LLM-Driven Automated Heuristic Design"
description: "Large language model-driven automated heuristic design (LLM-AHD) typically relies on scalar fitness scores, which obscure which local decisions cause optimality gaps. This paper proposes CF-AHD, a counterfactual-feedback evolutionary framework that leverages small-scale offline reference solutions and lightweight counterfactual interventions to measure the impact of local decision overrides. By ranking high-gain divergences to guide the LLM, CF-AHD achieves over 2.5x higher sample efficiency and outperforms existing baselines across Job Shop Scheduling, Capacitated Vehicle Routing, and Bin Packing."
resource: "https://arxiv.org/abs/2612.11831"
tags:
  - "combinatorial-optimization"
  - "reinforcement-learning"
  - "evolutionary-algorithms"
timestamp: "2026-12-18T11:09:47Z"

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
    description: "A counterfactual-feedback evolutionary framework that provides fine-grained, high-gain divergence feedback for LLM-driven automated heuristic design."
datasets:
  []
open_questions:
  - name: "black-box-counterfactual-bootstrapping"
    description: "Bootstrapping counterfactual proposals for purely black-box simulation problems lacking small-scale solvers remains an open challenge for automated heuristic design frameworks relying on offline demonstrations."
skill: "GeneralMLSkill"
processed_at: "2026-12-18T11:09:47Z"
created_at: "2026-12-18T11:09:47Z"
---

# Beyond Scalar Fitness: Counterfactual Feedback for LLM-Driven Automated Heuristic Design

**Authors**: Tianao Kang, Yang Tang
**Date**: 2026-12-05
**Paper ID**: [openalex:2612.11831](https://arxiv.org/abs/2612.11831)

## Summary

Large language model-driven automated heuristic design (LLM-AHD) typically relies on scalar fitness scores, which obscure which local decisions cause optimality gaps. This paper proposes CF-AHD, a counterfactual-feedback evolutionary framework that leverages small-scale offline reference solutions and lightweight counterfactual interventions to measure the impact of local decision overrides. By ranking high-gain divergences to guide the LLM, CF-AHD achieves over 2.5x higher sample efficiency and outperforms existing baselines across Job Shop Scheduling, Capacitated Vehicle Routing, and Bin Packing.

## Key Contributions

- Proposes CF-AHD, a counterfactual-feedback evolutionary framework that uses lightweight counterfactual interventions to locate local decision optimality gaps for LLM-driven heuristic design.
- Introduces scale-invariant hypothesis ranking using high-gain divergences to guide LLM code generation under few-shot, low-cost offline demonstrations.
- Achieves over 2.5x higher sample efficiency and outperforms EoH, ReEvo, and LACE across JSSP, Capacitated Vehicle Routing, and 1D Online Bin Packing.

## Limitations

Evaluated primarily in few-shot, low-cost offline settings; scalability to extremely large-scale continuous or multi-objective program spaces remains to be explored.

## Open Questions & Future Work

- [[black-box-counterfactual-bootstrapping]]

## Key Concepts

- [[cf-ahd]]: A counterfactual-feedback evolutionary framework that provides fine-grained, high-gain divergence feedback for LLM-driven automated heuristic design.

## Archivist Review

Approved the central CF-AHD concept note and the key open question on black-box counterfactual bootstrapping, adhering to strict scarcity limits. Rejected secondary variants and subcomponents like CVRPLib X and multi-stage counterfactual extensions to maintain high signal-to-noise ratio in the vault.

### Approved Concepts
- CF-AHD: Core methodology of the paper, introducing counterfactual feedback for LLM-driven automated heuristic design.

### Approved Open Questions
- Counterfactual Bootstrapping for Black-Box Domains: Understanding how to apply counterfactual feedback to black-box domains without solvers is critical for broadening the applicability of LLM-driven heuristic design to real-world simulation settings.

### Rejected Candidates
- [concept] Counterfactual Feedback (`counterfactual-feedback`) - subcomponent_of_broader_mechanism: Subcomponent of broader mechanism CF-AHD; captured under the CF-AHD concept note.
- [dataset] CVRPLib X (`cvrplib-x`) - not_reusable: Variant of CVRPLib benchmark suite rather than a primary distinct dataset entry requiring its own vault note.
- [open_question] Multi-Stage Counterfactual Tree Search Integration (`multi-stage-counterfactual-tree-search`) - duplicate_existing: Overlaps with existing structural directions in combinatorial optimization and is less central than the primary black-box bootstrapping question.

## Links

- [Abstract](https://arxiv.org/abs/2612.11831)
- [PDF](https://arxiv.org/pdf/2612.11831)

