---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Dynamic Bid Pricing Approach for Parcel Admission and Capacity Management in Smart Locker Networks"
description: "This paper studies dynamic parcel-locker capacity management under stochastic demand and uncertain pickup behavior, addressing parcel admission, placement, relocation, and hard deadlines. The authors formulate the problem as an infinite-horizon discounted Markov decision process and develop a scalable dynamic bid-price policy (DBP) derived from a deterministic fluid relaxation. To enhance operational interpretability, DBP is successfully distilled into shallow decision-tree rules that maintain near-optimal profitability. Finally, experiments on a realistic urban network modeled after NYC LockerNYC data show that DBP scales effectively and outperforms baseline heuristics."
resource: "https://arxiv.org/abs/2612.39948"
tags:
  - "last-mile-delivery"
  - "retail-automation"
  - "dynamic-pricing"
  - "stochastic-demands"
timestamp: "2026-12-25T11:55:12Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Shahryar Moradi"
  - literal: "Antoine Sauré"
  - literal: "Jonathan Patrick"
issued:
  date-parts:
    - [2026, 12, 23]

# Domain-specific custom fields
paper_id: "2612.39948"
paper_source: "openalex"
architectures:
  []
concepts:
  - name: "dynamic-bid-price-policy"
    description: "A scalable dynamic bid-price policy derived from deterministic fluid relaxation duals to guide parcel admission, placement, and relocation in smart lockers."
datasets:
  - name: "NYC LockerNYC"
    description: "Realistic urban network data modeled after NYC LockerNYC (GoLocker) data used to evaluate scalability and profitability in large urban instances."
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-25T11:55:12Z"
created_at: "2026-12-25T11:55:12Z"
---

# Dynamic Bid Pricing Approach for Parcel Admission and Capacity Management in Smart Locker Networks

**Authors**: Shahryar Moradi, Antoine Sauré, Jonathan Patrick
**Date**: 2026-12-23
**Paper ID**: [openalex:2612.39948](https://arxiv.org/abs/2612.39948)

## Summary

This paper studies dynamic parcel-locker capacity management under stochastic demand and uncertain pickup behavior, addressing parcel admission, placement, relocation, and hard deadlines. The authors formulate the problem as an infinite-horizon discounted Markov decision process and develop a scalable dynamic bid-price policy (DBP) derived from a deterministic fluid relaxation. To enhance operational interpretability, DBP is successfully distilled into shallow decision-tree rules that maintain near-optimal profitability. Finally, experiments on a realistic urban network modeled after NYC LockerNYC data show that DBP scales effectively and outperforms baseline heuristics.

## Key Contributions

- Formulates the dynamic parcel-locker capacity-management problem as an infinite-horizon discounted Markov decision process with stochastic pickups, handling parcel admission, placement, relocation, and deadlines.
- Develops a scalable dynamic bid-price policy (DBP) derived from a finite-horizon deterministic fluid relaxation whose dual values guide operational decisions.
- Distills DBP into shallow decision-tree rules trained on one million simulated days that match DBP decisions with high accuracy (93%-99%) while achieving statistically indistinguishable profit.
- Demonstrates that DBP scales effectively to realistic urban networks modeled after NYC LockerNYC data where traditional approximate linear programming becomes intractable.

## Limitations

The abstract notes that traditional approximate linear programming (ALP) becomes intractable on realistic large-scale urban network instances, necessitating the fluid relaxation approach.

## Key Concepts

- [[dynamic-bid-price-policy]]: A scalable dynamic bid-price policy derived from deterministic fluid relaxation duals to guide parcel admission, placement, and relocation in smart lockers.

## Archivist Review

Approved the dynamic bid-price policy as a valuable scalable mechanism for resource allocation and the NYC LockerNYC dataset as a specific named urban evaluation benchmark. All standard constraints and scarcity principles were strictly followed.

### Approved Concepts
- Dynamic Bid-Price Policy for Smart Locker Networks: Core methodological contribution for scaling capacity management in smart locker networks under stochastic demand.

### Rejected Candidates
- [concept] Approximate Linear Programming (ALP) for Capacity Management (`approximate-linear-programming`) - not_novel: Standard approximate dynamic programming technique rather than a novel standalone mechanism.

## Datasets

- [[NYC LockerNYC]]

## Links

- [Abstract](https://arxiv.org/abs/2612.39948)
- [PDF](https://arxiv.org/pdf/2612.39948)

