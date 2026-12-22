---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "DROVER: Diffusion-Based Routing with Verbal Preferences"
description: "DROVER is a discrete diffusion-based solver for vehicle routing problems that conditions solution generation on natural-language verbal preferences. By formalizing Preference-Conditioned Combinatorial Optimization (PCond-CO) and introducing combinatorial reference guidance (CRG), DROVER efficiently generates preference-feasible solutions without evaluating satisfaction checks during construction. Experiments on TSP and CVRP demonstrate high success rates, strong zero-shot generalization to unseen conditions, and significant speedups over LLM baselines."
resource: "https://arxiv.org/abs/2612.18348"
tags:
  - "combinatorial-optimization"
  - "routing-solver"
  - "discrete-diffusion"
timestamp: "2026-12-22T12:27:43Z"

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
    description: "A problem setting in combinatorial optimization where natural-language preferences dictate which structurally feasible solutions are acceptable."
  - name: "combinatorial-reference-guidance"
    description: "A guidance technique for discrete diffusion models that uses reference predictions from preference-free instances to guide routing solutions."
datasets:
  []
open_questions:
  - name: "global-coordination-counting-constraints-in-diffusion-co"
    description: "The authors note that route-level conditions in the Capacitated Vehicle Routing Problem (CVRP)—such as maximal routes and same-route constraints—as well as exact counting constraints exhibit performance degradation at larger instance scales because exact counting and global route coordination require global structural coordination across decisions."
skill: "GeneralMLSkill"
processed_at: "2026-12-22T12:27:43Z"
created_at: "2026-12-22T12:27:43Z"
---

# DROVER: Diffusion-Based Routing with Verbal Preferences

**Authors**: Jesse van Remmerden, Yaoxin Wu, Yingqian Zhang, Zaharah Allah Bukhsh
**Date**: 2026-12-11
**Paper ID**: [openalex:2612.18348](https://arxiv.org/abs/2612.18348)

## Summary

DROVER is a discrete diffusion-based solver for vehicle routing problems that conditions solution generation on natural-language verbal preferences. By formalizing Preference-Conditioned Combinatorial Optimization (PCond-CO) and introducing combinatorial reference guidance (CRG), DROVER efficiently generates preference-feasible solutions without evaluating satisfaction checks during construction. Experiments on TSP and CVRP demonstrate high success rates, strong zero-shot generalization to unseen conditions, and significant speedups over LLM baselines.

## Key Contributions

- Formalizes Preference-Conditioned Combinatorial Optimization (PCond-CO) for integrating natural-language constraints into routing problems.
- Introduces DROVER, a discrete diffusion solver employing combinatorial reference guidance (CRG) to generate preference-feasible solutions without runtime constraint checking.
- Achieves preference-feasible solutions in 98-100% of TSP cases and 80-96% of CVRP cases across diverse condition types.
- Demonstrates robust zero-shot generalization to unseen TSP condition types, outperforming diffusion and LLM baselines.

## Open Questions & Future Work

- [[global-coordination-counting-constraints-in-diffusion-co]]

## Key Concepts

- [[preference-conditioned-combinatorial-optimization]]: A problem setting in combinatorial optimization where natural-language preferences dictate which structurally feasible solutions are acceptable.
- [[combinatorial-reference-guidance]]: A guidance technique for discrete diffusion models that uses reference predictions from preference-free instances to guide routing solutions.

## Archivist Review

Approved the two core conceptual contributions (Preference-Conditioned Combinatorial Optimization and Combinatorial Reference Guidance) as well as the open question concerning global route coordination and counting constraints, matching strict vault scarcity and novelty standards.

### Approved Concepts
- Preference-Conditioned Combinatorial Optimization: Formalizes the novel problem setting of integrating natural language preferences with combinatorial optimization constraints.
- Combinatorial Reference Guidance: Introduces a novel guidance mechanism for discrete diffusion models conditioned on verbal preferences without explicit constraint checking during generation.

### Approved Open Questions
- Global Coordination and Counting Constraints: Addressing global route coordination and counting constraints is crucial for scaling neural combinatorial optimization and diffusion-based solvers to complex, real-world operational planning tasks.

## Links

- [Abstract](https://arxiv.org/abs/2612.18348)
- [PDF](https://arxiv.org/pdf/2612.18348)

