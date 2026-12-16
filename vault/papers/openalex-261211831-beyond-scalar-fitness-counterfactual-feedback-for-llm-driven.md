---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Beyond Scalar Fitness: Counterfactual Feedback for LLM-Driven Automated Heuristic Design"
description: "Large language model-driven automated heuristic design (LLM-AHD) often relies on scalar fitness scores, which obscure the underlying causes of optimality gaps in combinatorial optimization. This paper introduces CF-AHD, a counterfactual-feedback evolutionary framework that applies lightweight interventions on a few offline reference solutions to measure true objective improvements locally. By ranking high-gain divergences, CF-AHD guides the LLM in generating scale-invariant hypotheses and outperforms existing methods like EoH, ReEvo, and LACE across JSSP, CVRPLib X, and Bin Packing with over 2.5x higher sample efficiency."
resource: "https://arxiv.org/abs/2612.11831"
tags:
  - "combinatorial-optimization"
  - "evolutionary-algorithms"
  - "machine-learning"
  - "vehicle-routing-problem"
timestamp: "2026-12-16T16:04:53Z"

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
    description: "An evolutionary framework that uses lightweight counterfactual interventions on reference solutions to provide granular feedback for LLM-driven heuristic design."
datasets:
  []
open_questions:
  - name: "black-box-counterfactual-bootstrapping"
    description: "Future research should address bootstrapping counterfactual intervention proposals and decision-level diagnostics for purely black-box simulation problems or domains that lack small-scale exact solvers or high-precision reference heuristics."
skill: "GeneralMLSkill"
processed_at: "2026-12-16T16:04:53Z"
created_at: "2026-12-16T16:04:53Z"
---

# Beyond Scalar Fitness: Counterfactual Feedback for LLM-Driven Automated Heuristic Design

**Authors**: Tianao Kang, Yang Tang
**Date**: 2026-12-05
**Paper ID**: [openalex:2612.11831](https://arxiv.org/abs/2612.11831)

## Summary

Large language model-driven automated heuristic design (LLM-AHD) often relies on scalar fitness scores, which obscure the underlying causes of optimality gaps in combinatorial optimization. This paper introduces CF-AHD, a counterfactual-feedback evolutionary framework that applies lightweight interventions on a few offline reference solutions to measure true objective improvements locally. By ranking high-gain divergences, CF-AHD guides the LLM in generating scale-invariant hypotheses and outperforms existing methods like EoH, ReEvo, and LACE across JSSP, CVRPLib X, and Bin Packing with over 2.5x higher sample efficiency.

## Key Contributions

- Proposes CF-AHD, a counterfactual-feedback evolutionary framework for LLM-driven automated heuristic design that replaces scalar fitness with fine-grained local intervention feedback.
- Utilizes lightweight counterfactual interventions on a handful of small-scale offline reference solutions to measure true objective improvements without requiring expensive DRL teacher training.
- Combines high-gain divergence ranking with scale-invariant hypothesis formulation and complementary evolution with validation-based early stopping.
- Demonstrates consistent outperformance over fixed-budget EoH, ReEvo, and standard LACE across JSSP, CVRPLib X, and Bin Packing while achieving over 2.5x higher sample efficiency.

## Open Questions & Future Work

- [[black-box-counterfactual-bootstrapping]]

## Key Concepts

- [[cf-ahd]]: An evolutionary framework that uses lightweight counterfactual interventions on reference solutions to provide granular feedback for LLM-driven heuristic design.

## Archivist Review

We approved the core framework concept 'cf-ahd' since it provides a reusable paradigm for replacing scalar fitness with counterfactual feedback in LLM code generation. We also approved the open question regarding bootstrapping counterfactuals in black-box domains as a significant limitation. CVRPLib X was rejected because it is a variant of a standard benchmark suite, and the tree search integration open question was rejected as speculative future work.

### Approved Concepts
- Counterfactual Feedback for LLM-Driven Automated Heuristic Design (CF-AHD): Core methodological contribution of the paper, replacing scalar fitness with counterfactual intervention feedback.

### Approved Open Questions
- Bootstrapping Counterfactuals in Black-Box Domains: This is technically crucial because the proposed counterfactual feedback framework fundamentally relies on having reference solutions from small-scale solvers, limiting its applicability to pure black-box domains where such solvers do not exist.

### Rejected Candidates
- [open_question] Integrating Counterfactual Feedback with Tree Search (`counterfactual-feedback-tree-search-integration`) - low_impact: Speculative future direction regarding combining local interventions with tree search without an immediate reusable bottleneck or framework.
- [dataset] CVRPLib X (`cvrplib-x`) - not_novel: CVRPLib X is a standard benchmark suite variant rather than a novel vault-worthy standalone dataset.

## Links

- [Abstract](https://arxiv.org/abs/2612.11831)
- [PDF](https://arxiv.org/pdf/2612.11831)

