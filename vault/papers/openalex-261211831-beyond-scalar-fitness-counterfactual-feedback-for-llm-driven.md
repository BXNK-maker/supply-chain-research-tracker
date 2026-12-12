---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Beyond Scalar Fitness: Counterfactual Feedback for LLM-Driven Automated Heuristic Design"
description: "Large language model-driven automated heuristic design (LLM-AHD) typically suffers from coarse instance-level scalar fitness signals that obscure the causes of optimality gaps. To address this without expensive pre-trained deep reinforcement learning teachers, the authors propose CF-AHD, an evolutionary framework that utilizes lightweight counterfactual interventions on a few offline reference solutions. By measuring objective improvements from local decision overrides, CF-AHD ranks high-gain divergences to guide the LLM in formulating scale-invariant hypotheses. Experiments across Job Shop Scheduling, Capacitated Vehicle Routing, and 1D Bin Packing demonstrate that CF-AHD achieves over 2.5x higher sample efficiency than baseline methods."
resource: "https://arxiv.org/abs/2612.11831"
tags:
  - "combinatorial-optimization"
  - "machine-learning"
  - "evolutionary-algorithms"
timestamp: "2026-12-12T20:22:52Z"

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
    description: "An evolutionary framework that uses lightweight counterfactual interventions on reference solutions to provide fine-grained, high-gain feedback for LLM-driven heuristic design."
datasets:
  []
open_questions:
  - name: "black-box-counterfactual-bootstrapping"
    description: "Bootstrapping counterfactual heuristic proposals and interventions for purely black-box simulation problems that lack small-scale exact solvers or domain-specific reference solutions remains an open challenge."
skill: "GeneralMLSkill"
processed_at: "2026-12-12T20:22:52Z"
created_at: "2026-12-12T20:22:52Z"
---

# Beyond Scalar Fitness: Counterfactual Feedback for LLM-Driven Automated Heuristic Design

**Authors**: Tianao Kang, Yang Tang
**Date**: 2026-12-05
**Paper ID**: [openalex:2612.11831](https://arxiv.org/abs/2612.11831)

## Summary

Large language model-driven automated heuristic design (LLM-AHD) typically suffers from coarse instance-level scalar fitness signals that obscure the causes of optimality gaps. To address this without expensive pre-trained deep reinforcement learning teachers, the authors propose CF-AHD, an evolutionary framework that utilizes lightweight counterfactual interventions on a few offline reference solutions. By measuring objective improvements from local decision overrides, CF-AHD ranks high-gain divergences to guide the LLM in formulating scale-invariant hypotheses. Experiments across Job Shop Scheduling, Capacitated Vehicle Routing, and 1D Bin Packing demonstrate that CF-AHD achieves over 2.5x higher sample efficiency than baseline methods.

## Key Contributions

- Proposes CF-AHD, an evolutionary framework for LLM-driven automated heuristic design that replaces scalar fitness with counterfactual feedback.
- Applies lightweight counterfactual interventions on a handful of offline reference solutions to locally override candidate decisions and measure objective improvements.
- Achieves over 2.5x higher sample efficiency and outperforms EoH, ReEvo, and LACE across JSSP, CVRP, and 1D Online Bin Packing.

## Limitations

Reliance on a handful of offline reference solutions and counterfactual interventions requires careful tuning of the intervention space for different combinatorial optimization domains.

## Open Questions & Future Work

- [[black-box-counterfactual-bootstrapping]]

## Key Concepts

- [[cf-ahd]]: An evolutionary framework that uses lightweight counterfactual interventions on reference solutions to provide fine-grained, high-gain feedback for LLM-driven heuristic design.

## Archivist Review

Approved the core concept of counterfactual feedback for automated heuristic design (CF-AHD) and its associated open question regarding black-box bootstrapping. Datasets were rejected because JSSP and CVRP are standard combinatorial optimization benchmark families rather than standalone curated datasets unique to this work.

### Approved Concepts
- Counterfactual Feedback for LLM-Driven Automated Heuristic Design (CF-AHD): Introduces a novel paradigm of using lightweight counterfactual interventions on reference solutions to generate fine-grained feedback for LLM-driven heuristic design without requiring costly pre-trained DRL teachers.

### Approved Open Questions
- Counterfactual Bootstrapping for Black-Box Simulations: This limitation restricts the applicability of counterfactual-feedback heuristic design frameworks to domains where precomputed reference solutions are obtainable, excluding complex black-box simulation environments.

## Links

- [Abstract](https://arxiv.org/abs/2612.11831)
- [PDF](https://arxiv.org/pdf/2612.11831)

