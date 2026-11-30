---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A two-echelon covering tour vehicle routing problem with drones for post-disaster relief"
description: "The paper introduces the two-echelon covering tour vehicle routing problem with drones (2E-CTVRP) to optimize post-disaster relief distribution using trucks and drones. It formulates the problem as a mixed integer linear program and presents a hybrid metaheuristic, GRASP-ILS-PR, combining greedy randomized construction, iterated local search, and path relinking. Evaluated on a new benchmark set of 110 instances, GRASP-ILS-PR successfully matches known optimal solutions and outperforms commercial solvers on larger instances. Additionally, the study evaluates fleet configurations, revealing trade-offs between cumulative arrival times and equitable, timely delivery to victims."
resource: "https://arxiv.org/abs/2609.38227"
tags:
  - "vehicle-routing-problem"
  - "combinatorial-optimization"
timestamp: "2026-11-30T16:30:36Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Dang Viet Anh Nguyen"
  - literal: "Rajesh Piplani"
  - literal: "Aldy Gunawan"
issued:
  date-parts:
    - [2026, 11, 20]

# Domain-specific custom fields
paper_id: "2609.38227"
paper_source: "openalex"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  - name: "stochastic-flexible-humanitarian-drone-routing"
    description: "Future research directions include extending the deterministic two-echelon covering tour vehicle routing problem with drones (2E-CTVRP) to account for uncertainty in travel times, demands, and road conditions, relaxing rigid truck-drone synchronization constraints, integrating satellite location decisions directly into the model, and optimizing victim-centered equity and efficacy metrics (such as deprivation time) explicitly rather than purely minimizing cumulative arrival times."
skill: "GeneralMLSkill"
processed_at: "2026-11-30T16:30:36Z"
created_at: "2026-11-30T16:30:36Z"
---

# A two-echelon covering tour vehicle routing problem with drones for post-disaster relief

**Authors**: Dang Viet Anh Nguyen, Rajesh Piplani, Aldy Gunawan
**Date**: 2026-11-20
**Paper ID**: [openalex:2609.38227](https://arxiv.org/abs/2609.38227)

## Summary

The paper introduces the two-echelon covering tour vehicle routing problem with drones (2E-CTVRP) to optimize post-disaster relief distribution using trucks and drones. It formulates the problem as a mixed integer linear program and presents a hybrid metaheuristic, GRASP-ILS-PR, combining greedy randomized construction, iterated local search, and path relinking. Evaluated on a new benchmark set of 110 instances, GRASP-ILS-PR successfully matches known optimal solutions and outperforms commercial solvers on larger instances. Additionally, the study evaluates fleet configurations, revealing trade-offs between cumulative arrival times and equitable, timely delivery to victims.

## Key Contributions

- Introduces the two-echelon covering tour vehicle routing problem with drones (2E-CTVRP) for post-disaster relief logistics.
- Formulates 2E-CTVRP as a mixed integer linear program and proposes a hybrid metaheuristic combining greedy randomized adaptive search, iterated local search, and path relinking (GRASP-ILS-PR).
- Demonstrates on 110 new benchmark instances that GRASP-ILS-PR finds known optimal solutions within 30 seconds and improves upon commercial solver solutions by up to 11% on larger instances.
- Analyzes two fleet configurations, showing that a fleet of many small trucks delivers supplies to victims earlier and more equitably than a few large trucks.

## Open Questions & Future Work

- [[stochastic-flexible-humanitarian-drone-routing]]

## Archivist Review

All proposed concepts and datasets were rejected as paper-local OR domain applications or routine benchmarks. The open question regarding stochastic and flexible humanitarian drone routing is retained as it highlights substantive generalizations in vehicle routing and disaster relief logistics.

### Approved Open Questions
- Stochastic and Flexible Humanitarian Drone Routing: Identifying concrete extensions toward stochasticity, flexible synchronization, and victim-centric equity metrics is vital for evolving humanitarian OR models from theoretical constructs to deployable emergency response systems.

## Links

- [Abstract](https://arxiv.org/abs/2609.38227)
- [PDF](https://arxiv.org/pdf/2609.38227)

