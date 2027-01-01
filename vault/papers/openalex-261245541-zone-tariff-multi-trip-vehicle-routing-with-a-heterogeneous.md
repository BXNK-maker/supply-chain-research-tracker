---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Zone-Tariff Multi-Trip Vehicle Routing with a Heterogeneous Fleet and Type-Dependent Access Charges"
description: "This paper studies a multi-trip vehicle routing problem featuring a heterogeneous fleet, zone-dependent logistics tariffs, and type-dependent access charges for restricted areas like low-emission zones. To solve this problem, the authors introduce an arc-based formulation and a column-generation algorithm based on a Dantzig-Wolfe reformulation with complete vehicle-days. Computational experiments on instances up to 60 customers demonstrate that the column-generation method significantly outperforms standard arc-based formulations, achieving optimal or near-optimal solutions with low optimality gaps. Additionally, a case study based on London store locations reveals that low-emission zone policies can elevate total transport costs by forcing shifts in vehicle types even when direct access charges are avoided."
resource: "https://arxiv.org/abs/2612.45541"
tags:
  - "vehicle-routing-problem"
  - "logistics"
  - "operations-research"
timestamp: "2027-01-01T13:24:22Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Eduardo Salazar-Treviño"
  - literal: "José Emmanuel Gómez‐Rocha"
issued:
  date-parts:
    - [2026, 12, 28]

# Domain-specific custom fields
paper_id: "2612.45541"
paper_source: "openalex"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  - name: "integrated-route-generation-pricing"
    description: "Future research should explore integrating advanced route generation mechanisms—such as resource-constrained shortest-path pricing methods that track load, travel length, farthest tariff zone, and area exposures for each vehicle type—within the pricing problem to improve scalability beyond explicit subset enumeration."
skill: "GeneralMLSkill"
processed_at: "2027-01-01T13:24:22Z"
created_at: "2027-01-01T13:24:22Z"
---

# Zone-Tariff Multi-Trip Vehicle Routing with a Heterogeneous Fleet and Type-Dependent Access Charges

**Authors**: Eduardo Salazar-Treviño, José Emmanuel Gómez‐Rocha
**Date**: 2026-12-28
**Paper ID**: [openalex:2612.45541](https://arxiv.org/abs/2612.45541)

## Summary

This paper studies a multi-trip vehicle routing problem featuring a heterogeneous fleet, zone-dependent logistics tariffs, and type-dependent access charges for restricted areas like low-emission zones. To solve this problem, the authors introduce an arc-based formulation and a column-generation algorithm based on a Dantzig-Wolfe reformulation with complete vehicle-days. Computational experiments on instances up to 60 customers demonstrate that the column-generation method significantly outperforms standard arc-based formulations, achieving optimal or near-optimal solutions with low optimality gaps. Additionally, a case study based on London store locations reveals that low-emission zone policies can elevate total transport costs by forcing shifts in vehicle types even when direct access charges are avoided.

## Key Contributions

- Formulated a multi-trip vehicle routing problem with a heterogeneous fleet, zone-based tariffs, and type-dependent access charges for restricted areas.
- Proposed an arc-based formulation and a column-generation method using a Dantzig-Wolfe reformulation where columns represent complete vehicle-days.
- Demonstrated that the column-generation approach finds optimal solutions for 15-customer instances and maintains average gaps under 3.9% for up to 60 customers, substantially outperforming the standard arc-based formulation.
- Analyzed the impact of access charges on vehicle composition and showed via a London store case study that low-emission zones can increase transport costs even when charges are avoided by altering vehicle selection.

## Limitations

Evaluated on instances up to 60 customers.

## Open Questions & Future Work

- [[integrated-route-generation-pricing]]

## Archivist Review

Approved the open question on integrated route generation pricing as it articulates a distinct scaling bottleneck in column generation for complex vehicle routing problems. No concepts or datasets met the rigorous vault standard for standalone notes.

### Approved Open Questions
- Integrated Route Generation Pricing: Crucial for overcoming scalability bottlenecks in column generation frameworks for rich vehicle routing problems with complex nonlinear cost structures and access charges.

### Rejected Candidates
- [open_question] Integrated Route Generation Pricing (`integrated-route-generation-pricing`) - other: Approved instead of rejected.

## Links

- [Abstract](https://arxiv.org/abs/2612.45541)
- [PDF](https://arxiv.org/pdf/2612.45541)

