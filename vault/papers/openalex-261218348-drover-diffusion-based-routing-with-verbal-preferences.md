---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "DROVER: Diffusion-Based Routing with Verbal Preferences"
description: "Real-world routing problems often involve complex, instance-specific verbal preferences that are hard to capture with traditional mathematical constraints. To address this, the authors formalize Preference-Conditioned Combinatorial Optimization (PCond-CO) and introduce DROVER, a discrete diffusion solver equipped with Combinatorial Reference Guidance (CRG). DROVER uses joint graph-text representations and null-conditioned reference predictions to generate preference-compliant solutions efficiently, achieving high success rates and strong zero-shot generalization on unseen condition types compared to LLM and diffusion baselines."
resource: "https://arxiv.org/abs/2612.18348"
tags:
  - "routing-solver"
  - "discrete-diffusion"
  - "vehicle-routing-problem"
timestamp: "2026-12-18T11:00:08Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Jesse van Remmerden"
  - literal: "Yaoxin Wu"
  - literal: "Yingqian Zhang"
  - literal: "Zaharah Allah Bukhsh"
issued:
  date-parts:
    - [2026, 12, 11]

# Domain-specific custom fields
paper_id: "2612.18348"
paper_source: "openalex"
architectures:
  []
concepts:
  - name: "preference-conditioned-combinatorial-optimization"
    description: "A formulation of combinatorial optimization where natural-language preferences specify which structurally feasible solutions are acceptable."
  - name: "combinatorial-reference-guidance"
    description: "A guidance technique for discrete diffusion models that enables conditional generation without runtime preference checking."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-18T11:00:08Z"
created_at: "2026-12-18T11:00:08Z"
---

# DROVER: Diffusion-Based Routing with Verbal Preferences

**Authors**: Jesse van Remmerden, Yaoxin Wu, Yingqian Zhang, Zaharah Allah Bukhsh
**Date**: 2026-12-11
**Paper ID**: [openalex:2612.18348](https://arxiv.org/abs/2612.18348)

## Summary

Real-world routing problems often involve complex, instance-specific verbal preferences that are hard to capture with traditional mathematical constraints. To address this, the authors formalize Preference-Conditioned Combinatorial Optimization (PCond-CO) and introduce DROVER, a discrete diffusion solver equipped with Combinatorial Reference Guidance (CRG). DROVER uses joint graph-text representations and null-conditioned reference predictions to generate preference-compliant solutions efficiently, achieving high success rates and strong zero-shot generalization on unseen condition types compared to LLM and diffusion baselines.

## Key Contributions

- Formalizes Preference-Conditioned Combinatorial Optimization (PCond-CO) to integrate natural-language verbal preferences into vehicle routing problems.
- Introduces DROVER, a discrete diffusion solver leveraging Combinatorial Reference Guidance (CRG) to generate preference-compliant routes without explicit preference checking during construction.
- Achieves 98-100% and 80-96% preference feasibility on TSP and CVRP condition types respectively, while outperforming diffusion and LLM baselines on zero-shot unseen conditions with orders of magnitude speedup over LLMs.

## Key Concepts

- [[preference-conditioned-combinatorial-optimization]]: A formulation of combinatorial optimization where natural-language preferences specify which structurally feasible solutions are acceptable.
- [[combinatorial-reference-guidance]]: A guidance technique for discrete diffusion models that enables conditional generation without runtime preference checking.

## Archivist Review

The paper introduces two distinct, highly reusable contributions to language-conditioned routing: a new problem formulation (PCond-CO) and a specialized guidance technique for discrete diffusion (Combinatorial Reference Guidance). Both are approved as they establish clear paradigms likely to recur in future combinatorial optimization and generative modeling work.

### Approved Concepts
- Preference-Conditioned Combinatorial Optimization: Formalizes the problem setting of integrating natural-language verbal preferences into combinatorial optimization.
- Combinatorial Reference Guidance: Introduces a novel guidance mechanism for discrete diffusion models using null-conditioned reference predictions.

## Links

- [Abstract](https://arxiv.org/abs/2612.18348)
- [PDF](https://arxiv.org/pdf/2612.18348)

