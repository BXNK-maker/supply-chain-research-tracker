---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "DROVER: Diffusion-Based Routing with Verbal Preferences"
description: "DROVER is a discrete diffusion solver that addresses Preference-Conditioned Combinatorial Optimization (PCond-CO), generating vehicle routing solutions guided by natural-language verbal preferences. By employing combinatorial reference guidance (CRG) with joint graph-text representations, DROVER achieves high preference-feasibility and strong zero-shot generalisation to unseen preference types while maintaining fast inference compared to LLM baselines."
resource: "https://arxiv.org/abs/2612.18348"
tags:
  - "routing-solver"
  - "discrete-diffusion"
  - "traveling-salesman-problem"
  - "vehicle-routing-problem"
timestamp: "2026-12-24T12:06:56Z"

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
    description: "A problem formulation where natural-language preferences specify acceptable solutions for combinatorial optimization tasks."
  - name: "combinatorial-reference-guidance"
    description: "A guidance method for discrete diffusion solvers using null-conditioned predictions to guide solution generation toward language preferences."
datasets:
  []
open_questions:
  - name: "global-coordination-exact-counting-constraints"
    description: "The authors note that route-level conditions in vehicle routing problems and exact counting requirements exhibit degraded success rates at larger scales due to the difficulty of global coordination across decisions. Developing improved architectural components or guidance mechanisms to handle these complex global constraints remains an important direction for future work."
skill: "GeneralMLSkill"
processed_at: "2026-12-24T12:06:56Z"
created_at: "2026-12-24T12:06:56Z"
---

# DROVER: Diffusion-Based Routing with Verbal Preferences

**Authors**: Jesse van Remmerden, Yaoxin Wu, Yingqian Zhang, Zaharah Allah Bukhsh
**Date**: 2026-12-11
**Paper ID**: [openalex:2612.18348](https://arxiv.org/abs/2612.18348)

## Summary

DROVER is a discrete diffusion solver that addresses Preference-Conditioned Combinatorial Optimization (PCond-CO), generating vehicle routing solutions guided by natural-language verbal preferences. By employing combinatorial reference guidance (CRG) with joint graph-text representations, DROVER achieves high preference-feasibility and strong zero-shot generalisation to unseen preference types while maintaining fast inference compared to LLM baselines.

## Key Contributions

- Formalized Preference-Conditioned Combinatorial Optimization (PCond-CO) to handle instance-specific natural language routing preferences.
- Proposed DROVER, a discrete diffusion solver using combinatorial reference guidance (CRG) and joint graph-text representations for verbal preference routing.
- Achieved 98-100% preference feasibility on TSP and 80-96% on CVRP across various condition types, outperforming diffusion and LLM baselines.
- Demonstrated zero-shot generalisation on unseen TSP condition types with 87-90% success rates, substantially outperforming existing baselines.

## Limitations

CVRP success rates are lower (80-96%) compared to TSP (98-100%), leaving room for improvement on more constrained routing variants.

## Open Questions & Future Work

- [[global-coordination-exact-counting-constraints]]

## Key Concepts

- [[preference-conditioned-combinatorial-optimization]]: A problem formulation where natural-language preferences specify acceptable solutions for combinatorial optimization tasks.
- [[combinatorial-reference-guidance]]: A guidance method for discrete diffusion solvers using null-conditioned predictions to guide solution generation toward language preferences.

## Archivist Review

Approved two central concepts (preference-conditioned-combinatorial-optimization and combinatorial-reference-guidance) and one open question concerning global coordination constraints, all of which are already present in the vault as canonical items or represent novel, highly reusable methodological contributions. No datasets met the criteria for standalone notes since none were specific named benchmark corpora.

### Approved Concepts
- Preference-Conditioned Combinatorial Optimization: Formalizes a new problem setting bridging natural language preferences and combinatorial optimization.
- Combinatorial Reference Guidance: Introduces a novel guidance mechanism for discrete diffusion models conditioned on verbal preferences without checking feasibility during construction.

### Approved Open Questions
- Global Coordination Exact Counting Constraints: Highlights the fundamental scalability bottleneck of local/edge-level denoising diffusion models when confronted with global, long-range structural constraints in combinatorial optimization.

## Links

- [Abstract](https://arxiv.org/abs/2612.18348)
- [PDF](https://arxiv.org/pdf/2612.18348)

