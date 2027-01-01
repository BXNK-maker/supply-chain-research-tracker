---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Diffusion-Conditioned QUBO Refinement for Capacitated Vehicle Routing"
description: "This paper introduces a diffusion-conditioned QUBO refinement framework for the capacitated vehicle routing problem, translating diffusion model predictions about customer route-mates into a quadratic unconstrained binary optimization model with capacity penalty bounds. Evaluated on two-route neighborhoods and classical benchmarks, the method improves the alignment between QUBO scores and actual travel costs, enhancing initial neural solutions across a majority of test instances."
resource: "https://arxiv.org/abs/2612.48532"
tags:
  - "vehicle-routing-problem"
  - "operations-research"
  - "machine-learning"
  - "routing-solver"
timestamp: "2027-01-01T13:23:31Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Merve Rumelli"
  - literal: "Hassan Khalifa"
  - literal: "Mustafa Mert Özyılmaz"
issued:
  date-parts:
    - [2026, 12, 30]

# Domain-specific custom fields
paper_id: "2612.48532"
paper_source: "openalex"
architectures:
  []
concepts:
  - name: "diffusion-conditioned-qubo-refinement"
    description: "A hybrid refinement framework that translates diffusion model route predictions into a quadratic unconstrained binary optimization (QUBO) model to improve local assignment ranking in vehicle routing."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2027-01-01T13:23:31Z"
created_at: "2027-01-01T13:23:31Z"
---

# Diffusion-Conditioned QUBO Refinement for Capacitated Vehicle Routing

**Authors**: Merve Rumelli, Hassan Khalifa, Mustafa Mert Özyılmaz
**Date**: 2026-12-30
**Paper ID**: [openalex:2612.48532](https://arxiv.org/abs/2612.48532)

## Summary

This paper introduces a diffusion-conditioned QUBO refinement framework for the capacitated vehicle routing problem, translating diffusion model predictions about customer route-mates into a quadratic unconstrained binary optimization model with capacity penalty bounds. Evaluated on two-route neighborhoods and classical benchmarks, the method improves the alignment between QUBO scores and actual travel costs, enhancing initial neural solutions across a majority of test instances.

## Key Contributions

- Establishes an interpretable connection between diffusion-based learning and QUBO optimization for vehicle routing neighborhood refinement.
- Derives a penalty bound ensuring minimum-score QUBO assignments obey vehicle-capacity limits under integer demands and capacities.
- Improves Spearman rank correlation between QUBO scores and reconstructed travel costs from 0.367 to 0.410 on two-route neighborhoods.
- Improves initial neural solutions on 89 out of 96 independent instances, reducing average reference gap by 0.131 percentage points.

## Limitations

The additional routing performance improvement compared to baseline refinement without learned bias remains statistically inconclusive.

## Key Concepts

- [[diffusion-conditioned-qubo-refinement]]: A hybrid refinement framework that translates diffusion model route predictions into a quadratic unconstrained binary optimization (QUBO) model to improve local assignment ranking in vehicle routing.

## Archivist Review

Approved the core concept of diffusion-conditioned QUBO refinement for routing neighborhood improvement because it represents a clear, reusable methodological pattern combining generative models and quadratic optimization. No datasets or open questions met the strict standalone criteria.

### Approved Concepts
- Diffusion-Conditioned QUBO Refinement: Establishes a novel, principled connection between diffusion model predictions and quadratic unconstrained binary optimization for vehicle routing neighborhood refinement.

## Links

- [Abstract](https://arxiv.org/abs/2612.48532)
- [PDF](https://arxiv.org/pdf/2612.48532)

