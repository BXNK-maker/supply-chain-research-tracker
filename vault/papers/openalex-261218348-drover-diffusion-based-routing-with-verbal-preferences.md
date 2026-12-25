---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "DROVER: Diffusion-Based Routing with Verbal Preferences"
description: "This paper formalizes Preference-Conditioned Combinatorial Optimization (PCond-CO) to address vehicle routing problems with natural-language preferences and introduces DROVER, a discrete diffusion solver. DROVER uses combinatorial reference guidance (CRG) with joint graph-text representations to generate feasible solutions efficiently without checking satisfaction during construction. Experiments on TSP and CVRP demonstrate that DROVER significantly outperforms existing diffusion and large language model baselines in both in-distribution and zero-shot generalization settings."
resource: "https://arxiv.org/abs/2612.18348"
tags:
  - "routing-solver"
  - "vehicle-routing-problem"
  - "traveling-salesman-problem"
  - "discrete-diffusion"
timestamp: "2026-12-25T11:55:39Z"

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
    description: "A formalization of combinatorial optimization where natural-language preferences specify which structurally feasible solutions are acceptable."
  - name: "combinatorial-reference-guidance"
    description: "A guidance technique for discrete diffusion models that uses reference predictions on preference-free instances to direct generation toward text-specified constraints."
datasets:
  []
open_questions:
  - name: "global-route-coordination-exact-counting-diffusion-solvers"
    description: "The study notes that while the proposed discrete-diffusion solver excels at edge-level and local natural-language preferences, its success rate decreases when handling global route-level constraints (such as maximal routes or grouping constraints in the Capacitated Vehicle Routing Problem) and exact cardinality counting (such as 'exactly-k' constraints in the Maximum Independent Set problem). Developing route-aware representations, global structural coordination mechanisms, or specialized guidance strategies for global constraints is identified as an important direction for future work."
skill: "GeneralMLSkill"
processed_at: "2026-12-25T11:55:39Z"
created_at: "2026-12-25T11:55:39Z"
---

# DROVER: Diffusion-Based Routing with Verbal Preferences

**Authors**: Jesse van Remmerden, Yaoxin Wu, Yingqian Zhang, Zaharah Allah Bukhsh
**Date**: 2026-12-11
**Paper ID**: [openalex:2612.18348](https://arxiv.org/abs/2612.18348)

## Summary

This paper formalizes Preference-Conditioned Combinatorial Optimization (PCond-CO) to address vehicle routing problems with natural-language preferences and introduces DROVER, a discrete diffusion solver. DROVER uses combinatorial reference guidance (CRG) with joint graph-text representations to generate feasible solutions efficiently without checking satisfaction during construction. Experiments on TSP and CVRP demonstrate that DROVER significantly outperforms existing diffusion and large language model baselines in both in-distribution and zero-shot generalization settings.

## Key Contributions

- Formalized Preference-Conditioned Combinatorial Optimization (PCond-CO) to integrate natural-language preferences into combinatorial routing problems.
- Introduced DROVER, a discrete diffusion solver employing combinatorial reference guidance (CRG) to generate valid solutions without iterative preference checks during construction.
- Demonstrated 98-100% and 80-96% preference-feasible success rates on TSP and CVRP condition types respectively, outperforming LLM and diffusion baselines.
- Achieved 87-90% success rates on four unseen TSP condition types, vastly outperforming diffusion (0%) and LLM baselines (56-63%).

## Limitations

CVRP success rates are lower (80-96%) than TSP (98-100%), leaving room for improvement on more complex routing constraints.

## Open Questions & Future Work

- [[global-route-coordination-exact-counting-diffusion-solvers]]

## Key Concepts

- [[preference-conditioned-combinatorial-optimization]]: A formalization of combinatorial optimization where natural-language preferences specify which structurally feasible solutions are acceptable.
- [[combinatorial-reference-guidance]]: A guidance technique for discrete diffusion models that uses reference predictions on preference-free instances to direct generation toward text-specified constraints.

## Archivist Review

Approved core framing concepts for preference-conditioned combinatorial optimization and combinatorial reference guidance, alongside the open question concerning global route and counting constraints in discrete diffusion solvers. The model name itself was rejected to prevent cluttering the vault with single-paper architectures.

### Approved Concepts
- Preference-Conditioned Combinatorial Optimization: Establishes a new formal problem setting combining natural language preferences with combinatorial optimization solvers.
- Combinatorial Reference Guidance: Introduces a novel guidance technique for discrete diffusion models using reference predictions on preference-free instances.

### Approved Open Questions
- Global Route and Counting Constraints: Addressing global route coordination and exact counting constraints is technically critical for extending diffusion-based neural combinatorial optimization solvers from local edge-level modifications to complex, holistic operational constraints.

### Rejected Candidates
- [concept] DROVER (`drover`) - paper_local: Specific model implementation name rather than a reusable core primitive.

## Links

- [Abstract](https://arxiv.org/abs/2612.18348)
- [PDF](https://arxiv.org/pdf/2612.18348)

