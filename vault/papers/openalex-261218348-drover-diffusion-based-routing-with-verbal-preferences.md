---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "DROVER: Diffusion-Based Routing with Verbal Preferences"
description: "The authors introduce DROVER, a discrete diffusion solver for Preference-Conditioned Combinatorial Optimization (PCond-CO) that incorporates natural-language routing preferences using combinatorial reference guidance (CRG). By reusing joint graph-text representations across denoising steps, DROVER efficiently generates feasible vehicle routing solutions without verifying constraints during construction. Evaluations on TSP and CVRP benchmarks demonstrate that DROVER outperforms existing diffusion and LLM baselines in success rate, zero-shot generalization on unseen condition types, and inference speed."
resource: "https://arxiv.org/abs/2612.18348"
tags:
  - "combinatorial-optimization"
  - "discrete-diffusion"
  - "vehicle-routing-problem"
  - "routing-solver"
timestamp: "2026-12-19T10:29:53Z"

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
    description: "A discrete diffusion solver for combinatorial routing with verbal preferences using combinatorial reference guidance."
  - name: "combinatorial-reference-guidance"
    description: "A guidance technique for discrete diffusion that utilizes null-conditioned predictions on preference-free instances."
datasets:
  []
open_questions:
  - name: "global-coordination-exact-counting-bottlenecks-in-diffusion-solvers"
    description: "Future work should address the limitations of edge-level denoising models and guided diffusion in handling global route-level constraints (e.g., exact-counting or maximal route restrictions in CVRP and MIS) where performance tends to degrade on larger instances due to the challenge of maintaining global coordination across decisions."
skill: "GeneralMLSkill"
processed_at: "2026-12-19T10:29:53Z"
created_at: "2026-12-19T10:29:53Z"
---

# DROVER: Diffusion-Based Routing with Verbal Preferences

**Authors**: Jesse van Remmerden, Yaoxin Wu, Yingqian Zhang, Zaharah Allah Bukhsh
**Date**: 2026-12-11
**Paper ID**: [openalex:2612.18348](https://arxiv.org/abs/2612.18348)

## Summary

The authors introduce DROVER, a discrete diffusion solver for Preference-Conditioned Combinatorial Optimization (PCond-CO) that incorporates natural-language routing preferences using combinatorial reference guidance (CRG). By reusing joint graph-text representations across denoising steps, DROVER efficiently generates feasible vehicle routing solutions without verifying constraints during construction. Evaluations on TSP and CVRP benchmarks demonstrate that DROVER outperforms existing diffusion and LLM baselines in success rate, zero-shot generalization on unseen condition types, and inference speed.

## Key Contributions

- Formalized Preference-Conditioned Combinatorial Optimization (PCond-CO) to handle natural-language instance-specific routing preferences.
- Introduced DROVER, a discrete diffusion solver employing combinatorial reference guidance (CRG) to generate preference-compliant routing solutions.
- Achieved preference-feasible solution success rates of 98-100% on TSP and 80-96% on CVRP across various condition types.
- Demonstrated robust zero-shot generalization on unseen TSP condition types, achieving 87-90% success compared to 0% for diffusion baselines and 56-63% for LLM baselines.
- Provided speedups of 70 to 5,000 times over LLM baselines while maintaining runtimes comparable to standard diffusion solvers.

## Open Questions & Future Work

- [[global-coordination-exact-counting-bottlenecks-in-diffusion-solvers]]

## Key Concepts

- [[drover]]: A discrete diffusion solver for combinatorial routing with verbal preferences using combinatorial reference guidance.
- [[combinatorial-reference-guidance]]: A guidance technique for discrete diffusion that utilizes null-conditioned predictions on preference-free instances.

## Archivist Review

Approved DROVER and Combinatorial Reference Guidance as central, highly reusable innovations in preference-conditioned combinatorial optimization and discrete diffusion. Also approved the open question regarding global coordination and exact counting bottlenecks in diffusion solvers as a substantive algorithmic challenge.

### Approved Concepts
- DROVER: Core architecture and solver proposed for preference-conditioned combinatorial optimization via discrete diffusion.
- Combinatorial Reference Guidance: Key methodological mechanism enabling diffusion models to respect natural language preferences without explicit validation during construction.

### Approved Open Questions
- Global Coordination in Diffusion Solvers: Global coordination and exact counting remain fundamental algorithmic bottlenecks for diffusion-based and generative combinatorial optimization solvers.

## Links

- [Abstract](https://arxiv.org/abs/2612.18348)
- [PDF](https://arxiv.org/pdf/2612.18348)

