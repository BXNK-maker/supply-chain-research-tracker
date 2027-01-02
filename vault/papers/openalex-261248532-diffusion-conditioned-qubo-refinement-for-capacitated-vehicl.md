---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Diffusion-Conditioned QUBO Refinement for Capacitated Vehicle Routing"
description: "This paper introduces a diffusion-conditioned quadratic unconstrained binary optimization (QUBO) refinement framework for the Capacitated Vehicle Routing Problem. By converting diffusion model predictions of customer route co-assignments into QUBO scores with proven capacity penalty bounds, the method improves local assignment ranking and correlation with travel costs. Evaluated on classical optimization benchmarks and two-route neighborhoods, the approach increases the proportion of low-energy assignments capturing the best solutions and improves initial neural routing solutions across test instances."
resource: "https://arxiv.org/abs/2612.48532"
tags:
  - "vehicle-routing-problem"
  - "operations-research"
  - "neural-routing-solver"
  - "combinatorial-optimization"
  - "diffusion-conditioned-qubo"
timestamp: "2027-01-02T11:55:56Z"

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
  []
datasets:
  []
open_questions:
  - name: "objective-functions-reflecting-reconstructed-route-costs-in-qubo"
    description: "Investigate the design of objective functions that more accurately reflect the true reconstructed route costs after decoding, bridging the gap between local assignment QUBO surrogate rankings and actual travel cost improvements."
skill: "GeneralMLSkill"
processed_at: "2027-01-02T11:55:56Z"
created_at: "2027-01-02T11:55:56Z"
---

# Diffusion-Conditioned QUBO Refinement for Capacitated Vehicle Routing

**Authors**: Merve Rumelli, Hassan Khalifa, Mustafa Mert Özyılmaz
**Date**: 2026-12-30
**Paper ID**: [openalex:2612.48532](https://arxiv.org/abs/2612.48532)

## Summary

This paper introduces a diffusion-conditioned quadratic unconstrained binary optimization (QUBO) refinement framework for the Capacitated Vehicle Routing Problem. By converting diffusion model predictions of customer route co-assignments into QUBO scores with proven capacity penalty bounds, the method improves local assignment ranking and correlation with travel costs. Evaluated on classical optimization benchmarks and two-route neighborhoods, the approach increases the proportion of low-energy assignments capturing the best solutions and improves initial neural routing solutions across test instances.

## Key Contributions

- Proposes a diffusion-conditioned QUBO refinement framework for the Capacitated Vehicle Routing Problem that translates diffusion model predictions into a quadratic unconstrained binary optimization model.
- Derives a penalty bound ensuring minimum-score assignments obey vehicle-capacity limits when demands and capacities are integers.
- Demonstrates that diffusion guidance improves Spearman rank correlation between QUBO scores and reconstructed travel costs from 0.367 to 0.410 on 96 two-route neighborhoods.
- Improves initial neural solutions on 89 out of 96 independent instances and reduces average reference gap by 0.131 percentage points compared to unguided refinement.

## Limitations

The additional improvement in final routing performance compared to unguided refinement remains statistically inconclusive, highlighting challenges in translating local ranking gains into global routing performance.

## Open Questions & Future Work

- [[objective-functions-reflecting-reconstructed-route-costs-in-qubo]]

## Archivist Review

Approved the open question regarding objective functions reflecting reconstructed route costs as it captures an important unresolved gap between QUBO surrogate rankings and actual travel cost improvements in combinatorial optimization. No concepts or datasets met the strict novelty and standalone reuse thresholds.

### Approved Open Questions

### Rejected Candidates
- [open_question] Objective Functions Reflecting Reconstructed Route Costs (`objective-functions-reflecting-reconstructed-route-costs-in-qubo`) - other: The paper's open question candidate is substantive, but we must be scarce. Let's keep it if it is the only one, or evaluate against existing vault open questions.

## Links

- [Abstract](https://arxiv.org/abs/2612.48532)
- [PDF](https://arxiv.org/pdf/2612.48532)

