---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "DROVER: Diffusion-Based Routing with Verbal Preferences"
description: "The paper introduces DROVER, a discrete diffusion-based solver for vehicle routing problems conditioned on natural-language verbal preferences, formalizing Preference-Conditioned Combinatorial Optimization (PCond-CO). By employing combinatorial reference guidance (CRG), DROVER uses null-conditioned predictions on preference-free instances to guide generation without requiring explicit preference checks during the construction phase. Evaluations on traveling salesman and capacitated vehicle routing problems demonstrate that DROVER achieves high success rates, strong zero-shot generalization on unseen condition types, and substantial speedups compared to large language model baselines."
resource: "https://arxiv.org/abs/2612.18348"
tags:
  - "routing-solver"
  - "discrete-diffusion"
  - "combinatorial-optimization"
timestamp: "2026-12-20T10:32:32Z"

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
  - name: "drover"
    description: "A discrete diffusion-based routing solver that generates preference-feasible solutions conditioned on natural-language verbal preferences using combinatorial reference guidance."
  - name: "combinatorial-reference-guidance"
    description: "A guidance technique for discrete diffusion solvers that leverages null-conditioned predictions on preference-free instances to direct generation without explicit preference checks during construction."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-20T10:32:32Z"
created_at: "2026-12-20T10:32:32Z"
---

# DROVER: Diffusion-Based Routing with Verbal Preferences

**Authors**: Jesse van Remmerden, Yaoxin Wu, Yingqian Zhang, Zaharah Allah Bukhsh
**Date**: 2026-12-11
**Paper ID**: [openalex:2612.18348](https://arxiv.org/abs/2612.18348)

## Summary

The paper introduces DROVER, a discrete diffusion-based solver for vehicle routing problems conditioned on natural-language verbal preferences, formalizing Preference-Conditioned Combinatorial Optimization (PCond-CO). By employing combinatorial reference guidance (CRG), DROVER uses null-conditioned predictions on preference-free instances to guide generation without requiring explicit preference checks during the construction phase. Evaluations on traveling salesman and capacitated vehicle routing problems demonstrate that DROVER achieves high success rates, strong zero-shot generalization on unseen condition types, and substantial speedups compared to large language model baselines.

## Key Contributions

- Formalizes Preference-Conditioned Combinatorial Optimization (PCond-CO) to handle natural-language preferences in vehicle routing.
- Introduces DROVER, a discrete diffusion solver using combinatorial reference guidance (CRG) to generate solutions adhering to verbal preferences without intermediate checking.
- Achieves preference-feasible solutions in 98-100% of TSP cases and 80-96% of CVRP cases across multiple condition types.
- Demonstrates robust zero-shot generalization on unseen TSP condition types with 87-90% success rates, outperforming diffusion and LLM baselines while offering orders of magnitude speedups over LLMs.

## Limitations

Success rates drop slightly on CVRP (80-96%) compared to TSP (98-100%), and handling complex multi-step natural language constraints remains non-trivial.

## Key Concepts

- [[drover]]: A discrete diffusion-based routing solver that generates preference-feasible solutions conditioned on natural-language verbal preferences using combinatorial reference guidance.
- [[combinatorial-reference-guidance]]: A guidance technique for discrete diffusion solvers that leverages null-conditioned predictions on preference-free instances to direct generation without explicit preference checks during construction.

## Archivist Review

Approved DROVER and combinatorial-reference-guidance as they represent novel methodological mechanisms for text-conditioned discrete diffusion in combinatorial optimization. Rejected the open question as it is a routine performance limitation regarding exact counting under scaling.

### Approved Concepts
- DROVER: Introduces a discrete diffusion solver for combinatorial optimization guided by natural-language verbal preferences using combinatorial reference guidance.
- Combinatorial Reference Guidance: A novel guidance mechanism for discrete diffusion models in combinatorial optimization that trains null-conditioned predictions on preference-free instances.

### Rejected Candidates
- [open_question] Global Coordination in Exact Counting Constraints (`global-coordination-exact-counting-constraints`) - not_novel: Routine request for improving global structural coordination and handling exact counting constraints across scales, which is an application-specific performance challenge rather than a distinct architectural bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2612.18348)
- [PDF](https://arxiv.org/pdf/2612.18348)

