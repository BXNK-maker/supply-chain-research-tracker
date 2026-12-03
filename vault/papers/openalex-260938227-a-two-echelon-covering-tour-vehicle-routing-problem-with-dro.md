---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A two-echelon covering tour vehicle routing problem with drones for post-disaster relief"
description: "This paper introduces the two-echelon covering tour vehicle routing problem with drones (2E-CTVRP) to optimize post-disaster relief distribution via a multi-echelon fleet of trucks and drones. The authors formulate the problem as a mixed integer linear program and develop a hybrid metaheuristic, GRASP-ILS-PR, which integrates greedy randomized construction, iterated local search, and path relinking. Evaluated on a new benchmark suite of 110 instances, GRASP-ILS-PR successfully matches known optimal solutions and outperforms commercial solvers on larger problem instances. Furthermore, comparative fleet analyses reveal that deploying many small trucks achieves more rapid and equitable delivery of critical supplies to affected populations than relying on a few large trucks."
resource: "https://arxiv.org/abs/2609.38227"
tags:
  - "vehicle-routing-problem"
  - "combinatorial-optimization"
  - "fleet-scheduling"
  - "autonomous-delivery"
timestamp: "2026-12-03T04:34:33Z"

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
  - name: "victim-centric-uncertainty-humanitarian-routing"
    description: "Future work should investigate optimizing victim-centered measures directly, explicitly accounting for uncertainty in travel times, demands, and road conditions, relaxing synchronization constraints between trucks and drones, integrating satellite location decisions into the model, and validating approaches on real-world disaster data."
skill: "GeneralMLSkill"
processed_at: "2026-12-03T04:34:33Z"
created_at: "2026-12-03T04:34:33Z"
---

# A two-echelon covering tour vehicle routing problem with drones for post-disaster relief

**Authors**: Dang Viet Anh Nguyen, Rajesh Piplani, Aldy Gunawan
**Date**: 2026-11-20
**Paper ID**: [openalex:2609.38227](https://arxiv.org/abs/2609.38227)

## Summary

This paper introduces the two-echelon covering tour vehicle routing problem with drones (2E-CTVRP) to optimize post-disaster relief distribution via a multi-echelon fleet of trucks and drones. The authors formulate the problem as a mixed integer linear program and develop a hybrid metaheuristic, GRASP-ILS-PR, which integrates greedy randomized construction, iterated local search, and path relinking. Evaluated on a new benchmark suite of 110 instances, GRASP-ILS-PR successfully matches known optimal solutions and outperforms commercial solvers on larger problem instances. Furthermore, comparative fleet analyses reveal that deploying many small trucks achieves more rapid and equitable delivery of critical supplies to affected populations than relying on a few large trucks.

## Key Contributions

- Introduced the two-echelon covering tour vehicle routing problem with drones (2E-CTVRP) for post-disaster relief logistics.
- Formulated the 2E-CTVRP as a mixed integer linear program and proposed a hybrid metaheuristic combining greedy randomized adaptive search, iterated local search, and path relinking (GRASP-ILS-PR).
- Evaluated GRASP-ILS-PR on a new benchmark set of 110 instances, finding all known optimal solutions within 30 seconds and improving on commercial solver solutions by up to 11% on larger instances.
- Demonstrated through fleet configuration analysis that a larger number of small trucks provides earlier and more equitable relief delivery compared to fewer large trucks.

## Open Questions & Future Work

- [[victim-centric-uncertainty-humanitarian-routing]]

## Archivist Review

Applied strict criteria for concepts, datasets, and open questions. No concepts or datasets qualified as sufficiently novel or reusable for the permanent vault. The open question touches upon standard deterministic-to-stochastic and objective-formulation extensions in humanitarian routing, but is rejected due to low distinctiveness relative to existing routing research challenges.

### Approved Open Questions
- Uncertainty and Victim-Centric Humanitarian Routing: Extends current deterministic multi-modal routing models towards robust, victim-centric, and operationally flexible humanitarian logistics frameworks.

### Rejected Candidates
- [open_question] Uncertainty and Victim-Centric Humanitarian Routing (`victim-centric-uncertainty-humanitarian-routing`) - low_impact: Although detailed, this touches upon standard extensions in routing (uncertainty, objective changes) that overlap broadly with existing operational research challenges.

## Links

- [Abstract](https://arxiv.org/abs/2609.38227)
- [PDF](https://arxiv.org/pdf/2609.38227)

