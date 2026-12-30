---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Zone-Tariff Multi-Trip Vehicle Routing with a Heterogeneous Fleet and Type-Dependent Access Charges"
description: "This paper studies a multi-trip vehicle routing problem with a heterogeneous fleet and zone-based tariffs, incorporating type-dependent access charges for restricted areas like low-emission zones. The authors propose an arc-based formulation and a column-generation method using a Dantzig-Wolfe reformulation with complete vehicle-days as columns. Computational experiments show that the column-generation approach achieves near-optimal solutions on instances up to 60 customers, substantially outperforming standard arc-based formulations. Applied to a London case study, the results reveal that low-emission zones can drive up transport costs by forcing shifts in vehicle selection even when direct charges are never incurred."
resource: "https://arxiv.org/abs/2612.45541"
tags:
  - "vehicle-routing-problem"
  - "operations-research"
timestamp: "2026-12-30T12:34:57Z"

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
processed_at: "2026-12-30T12:34:57Z"
created_at: "2026-12-30T12:34:57Z"
---

# Zone-Tariff Multi-Trip Vehicle Routing with a Heterogeneous Fleet and Type-Dependent Access Charges

**Authors**: Eduardo Salazar-Treviño, José Emmanuel Gómez‐Rocha
**Date**: 2026-12-28
**Paper ID**: [openalex:2612.45541](https://arxiv.org/abs/2612.45541)

## Summary

This paper studies a multi-trip vehicle routing problem with a heterogeneous fleet and zone-based tariffs, incorporating type-dependent access charges for restricted areas like low-emission zones. The authors propose an arc-based formulation and a column-generation method using a Dantzig-Wolfe reformulation with complete vehicle-days as columns. Computational experiments show that the column-generation approach achieves near-optimal solutions on instances up to 60 customers, substantially outperforming standard arc-based formulations. Applied to a London case study, the results reveal that low-emission zones can drive up transport costs by forcing shifts in vehicle selection even when direct charges are never incurred.

## Key Contributions

- Proposes a multi-trip vehicle routing problem formulation incorporating zone tariffs, load bands, heterogeneous vehicle types, and type-dependent access charges for restricted areas.
- Develops a column-generation method based on a Dantzig-Wolfe reformulation using complete vehicle-days as columns, finding optimal solutions for instances with 15 customers and average gaps under 3.9% for up to 60 customers.
- Demonstrates that the proposed column-generation approach significantly outperforms the arc-based formulation, which yields an average gap of 43.8% and 23.1% more expensive solutions on 45-customer instances.
- Applies the method to a London store instance with 60 locations, showing that low-emission zones can increase transport costs even when charges are avoided by altering vehicle selection.

## Limitations

Evaluated on instances up to 60 customers.

## Archivist Review

All candidates were carefully evaluated against the vault review policy. No concepts or datasets were proposed by the paper analysis, and the single open question was rejected because pricing subproblem integration in vehicle routing is a standard algorithmic extension rather than a novel, broadly reusable research bottleneck.

### Rejected Candidates
- [open_question] Resource-Constrained Shortest Path Pricing (`resource-constrained-shortest-path-pricing-for-zone-tariff-mvrp`) - not_novel: The proposed open question is a standard application of pricing subproblems in branch-and-price for vehicle routing rather than a novel structural research bottleneck distinct from existing routing literature.

## Links

- [Abstract](https://arxiv.org/abs/2612.45541)
- [PDF](https://arxiv.org/pdf/2612.45541)

