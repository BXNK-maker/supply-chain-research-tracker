---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Zone-Tariff Multi-Trip Vehicle Routing with a Heterogeneous Fleet and Type-Dependent Access Charges"
description: "This paper studies a multi-trip vehicle routing problem featuring a heterogeneous fleet, logistics service provider zone tariffs, and type-dependent access charges for restricted areas like low-emission zones. The authors propose an arc-based formulation and a column-generation method based on a Dantzig-Wolfe reformulation where columns represent complete vehicle-days. Evaluations on instances up to 60 customers demonstrate that the column-generation approach significantly outperforms the standard arc-based formulation in solution quality and computational efficiency. Additionally, an application to London store locations reveals that low-emission zones can increase overall transport costs by altering vehicle selection even when charges are avoided."
resource: "https://arxiv.org/abs/2612.45541"
tags:
  - "vehicle-routing-problem"
  - "operations-research"
  - "supply-chain-disruptions"
timestamp: "2027-01-02T11:56:34Z"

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
processed_at: "2027-01-02T11:56:34Z"
created_at: "2027-01-02T11:56:34Z"
---

# Zone-Tariff Multi-Trip Vehicle Routing with a Heterogeneous Fleet and Type-Dependent Access Charges

**Authors**: Eduardo Salazar-Treviño, José Emmanuel Gómez‐Rocha
**Date**: 2026-12-28
**Paper ID**: [openalex:2612.45541](https://arxiv.org/abs/2612.45541)

## Summary

This paper studies a multi-trip vehicle routing problem featuring a heterogeneous fleet, logistics service provider zone tariffs, and type-dependent access charges for restricted areas like low-emission zones. The authors propose an arc-based formulation and a column-generation method based on a Dantzig-Wolfe reformulation where columns represent complete vehicle-days. Evaluations on instances up to 60 customers demonstrate that the column-generation approach significantly outperforms the standard arc-based formulation in solution quality and computational efficiency. Additionally, an application to London store locations reveals that low-emission zones can increase overall transport costs by altering vehicle selection even when charges are avoided.

## Key Contributions

- Proposes an arc-based formulation and a column-generation method based on a Dantzig-Wolfe reformulation for the zone-tariff multi-trip vehicle routing problem with a heterogeneous fleet.
- The column-generation method finds optimal solutions for instances with 15 customers, with average gaps of at most 2.0% for 45 customers and 3.9% for 60 customers.
- Demonstrates that the arc-based formulation yields an average gap of 43.8% after one hour and solutions that are 23.1% more expensive for 45-customer instances.
- Applies the method to a London store instance with 60 locations, showing that low-emission zones can increase transport costs even when charges are never paid by altering vehicle selection.

## Archivist Review

Applied strict filtering against existing vault records. The proposed open question on branch-and-price and route generation is substantially overlapping with existing open questions on column generation and vehicle routing pricing in the vault. No concepts or datasets were proposed.

### Rejected Candidates
- [open_question] Integrated Route Generation and Branch-and-Price (`integrated-route-generation-branch-price-urban-routing`) - duplicate_existing: Redundant with existing routing branch-and-price and column generation open questions in the vault.

## Links

- [Abstract](https://arxiv.org/abs/2612.45541)
- [PDF](https://arxiv.org/pdf/2612.45541)

