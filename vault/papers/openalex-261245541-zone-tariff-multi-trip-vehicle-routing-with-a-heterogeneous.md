---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Zone-Tariff Multi-Trip Vehicle Routing with a Heterogeneous Fleet and Type-Dependent Access Charges"
description: "This paper investigates a multi-trip vehicle routing problem involving a heterogeneous fleet, zone-based tariffs from logistics service providers, and type-dependent access charges for restricted areas like low-emission zones. The authors propose an arc-based formulation and a column-generation method utilizing complete vehicle-days via a Dantzig-Wolfe reformulation. Computational results show that the column-generation approach significantly outperforms the arc-based formulation, yielding optimal solutions on small instances and low optimality gaps on instances up to 60 customers. Furthermore, application to a London-based instance reveals that low-emission zone policies can increase overall transport costs by altering vehicle choices even when the access charges are avoided."
resource: "https://arxiv.org/abs/2612.45541"
tags:
  - "vehicle-routing-problem"
  - "operations-research"
  - "logistics"
  - "mixed-integer-linear-programming"
timestamp: "2026-12-31T12:54:40Z"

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
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-31T12:54:40Z"
created_at: "2026-12-31T12:54:40Z"
---

# Zone-Tariff Multi-Trip Vehicle Routing with a Heterogeneous Fleet and Type-Dependent Access Charges

**Authors**: Eduardo Salazar-Treviño, José Emmanuel Gómez‐Rocha
**Date**: 2026-12-28
**Paper ID**: [openalex:2612.45541](https://arxiv.org/abs/2612.45541)

## Summary

This paper investigates a multi-trip vehicle routing problem involving a heterogeneous fleet, zone-based tariffs from logistics service providers, and type-dependent access charges for restricted areas like low-emission zones. The authors propose an arc-based formulation and a column-generation method utilizing complete vehicle-days via a Dantzig-Wolfe reformulation. Computational results show that the column-generation approach significantly outperforms the arc-based formulation, yielding optimal solutions on small instances and low optimality gaps on instances up to 60 customers. Furthermore, application to a London-based instance reveals that low-emission zone policies can increase overall transport costs by altering vehicle choices even when the access charges are avoided.

## Key Contributions

- Proposed a Dantzig-Wolfe reformulation and column-generation method based on complete vehicle-days for the zone-tariff multi-trip vehicle routing problem with a heterogeneous fleet.
- Achieved optimal solutions on instances with 15 customers, with average gaps at most 2.0% for 45 customers and 3.9% for 60 customers, outperforming the standard arc-based formulation.
- Demonstrated through a London store instance that low-emission zone access charges can increase transport costs even when the charge is never paid, by altering vehicle selection.

## Limitations

Evaluated on instances up to 60 customers.

## Archivist Review

The paper investigates a specific variant of multi-trip vehicle routing with zone-tariff pricing and access charges. No new vault concepts or non-boilerplate open questions were proposed.

### Rejected Candidates
- [open_question] Advanced Pricing and Branch-and-Price Extensions (`future-work-resource-constrained-pricing-branch-and-price`) - not_novel: Standard future work proposing branch-and-price extensions and pricing problem generalizations for a specific vehicle routing variant.

## Links

- [Abstract](https://arxiv.org/abs/2612.45541)
- [PDF](https://arxiv.org/pdf/2612.45541)

