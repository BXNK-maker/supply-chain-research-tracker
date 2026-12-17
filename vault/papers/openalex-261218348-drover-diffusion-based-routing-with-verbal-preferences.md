---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "DROVER: Diffusion-Based Routing with Verbal Preferences"
description: "This paper introduces DROVER, a discrete diffusion solver for vehicle routing that incorporates verbal preferences via Combinatorial Reference Guidance (PCond-CO). By leveraging joint graph-text encoders and null-conditioned reference predictions, DROVER generates preference-feasible solutions without online satisfaction checks during construction. Experiments on TSP and CVRP show high success rates and orders-of-magnitude speedups over LLM baselines, along with strong zero-shot generalization to unseen condition types."
resource: "https://arxiv.org/abs/2612.18348"
tags:
  - "routing-solver"
  - "combinatorial-optimization"
  - "discrete-diffusion"
  - "neural-routing-solver"
timestamp: "2026-12-17T11:28:28Z"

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
  []
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-17T11:28:28Z"
created_at: "2026-12-17T11:28:28Z"
---

# DROVER: Diffusion-Based Routing with Verbal Preferences

**Authors**: Jesse van Remmerden, Yaoxin Wu, Yingqian Zhang, Zaharah Allah Bukhsh
**Date**: 2026-12-11
**Paper ID**: [openalex:2612.18348](https://arxiv.org/abs/2612.18348)

## Summary

This paper introduces DROVER, a discrete diffusion solver for vehicle routing that incorporates verbal preferences via Combinatorial Reference Guidance (PCond-CO). By leveraging joint graph-text encoders and null-conditioned reference predictions, DROVER generates preference-feasible solutions without online satisfaction checks during construction. Experiments on TSP and CVRP show high success rates and orders-of-magnitude speedups over LLM baselines, along with strong zero-shot generalization to unseen condition types.

## Key Contributions

- Formalized Preference-Conditioned Combinatorial Optimization (PCond-CO) to handle instance-specific verbal preferences in routing problems.
- Introduced DROVER, a discrete diffusion solver employing Combinatorial Reference Guidance (CRG) to generate valid solutions without online preference checks.
- Achieved preference-feasible solutions in 98-100% of TSP cases and 80-96% of CVRP cases across multiple condition types, outperforming diffusion and LLM baselines.
- Demonstrated robust zero-shot generalization on unseen TSP condition types with 87-90% success rates, substantially outperforming LLM baselines and diffusion baselines.

## Archivist Review

Both proposed concepts (Preference-Conditioned Combinatorial Optimization and Combinatorial Reference Guidance) already exist in the vault. Therefore, no new vault notes are created.

### Rejected Candidates
- [concept] Preference-Conditioned Combinatorial Optimization (`preference-conditioned-combinatorial-optimization`) - duplicate_existing: Already exists in the vault.
- [concept] Combinatorial Reference Guidance (`combinatorial-reference-guidance`) - duplicate_existing: Already exists in the vault.

## Links

- [Abstract](https://arxiv.org/abs/2612.18348)
- [PDF](https://arxiv.org/pdf/2612.18348)

