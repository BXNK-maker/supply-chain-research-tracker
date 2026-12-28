---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Dynamic Bid Pricing Approach for Parcel Admission and Capacity Management in Smart Locker Networks"
description: "This paper studies the dynamic capacity-management problem for smart locker networks under stochastic demand, uncertain pickup behavior, and hard delivery deadlines. The authors formulate the problem as an infinite-horizon Markov decision process and propose a scalable dynamic bid-price policy (DBP) derived from a deterministic fluid relaxation. Evaluation against benchmarks and realistic urban network data (NYC LockerNYC) shows that DBP achieves superior profitability and scalability while remaining interpretable through distilled decision-tree rules."
resource: "https://arxiv.org/abs/2612.39948"
tags:
  - "last-mile-delivery"
  - "dynamic-pricing"
  - "logistics"
  - "stochastic-demands"
timestamp: "2026-12-28T13:52:21Z"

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
  []
datasets:
  - name: "NYC LockerNYC"
    description: "Real-world data modeled after NYC LockerNYC (GoLocker) used for evaluating the scalability and performance of the dynamic bid-price policy in an urban network."
open_questions:
  - name: "locker-capacity-routing-integration"
    description: "Extending the dynamic parcel-locker capacity management framework to jointly incorporate vehicle routing, courier capacity constraints, and stochastic transportation lead times remains an important avenue for future research."
skill: "GeneralMLSkill"
processed_at: "2026-12-28T13:52:21Z"
created_at: "2026-12-28T13:52:21Z"
---

# Dynamic Bid Pricing Approach for Parcel Admission and Capacity Management in Smart Locker Networks

**Authors**: Shahryar Moradi, Antoine Sauré, Jonathan Patrick
**Date**: 2026-12-23
**Paper ID**: [openalex:2612.39948](https://arxiv.org/abs/2612.39948)

## Summary

This paper studies the dynamic capacity-management problem for smart locker networks under stochastic demand, uncertain pickup behavior, and hard delivery deadlines. The authors formulate the problem as an infinite-horizon Markov decision process and propose a scalable dynamic bid-price policy (DBP) derived from a deterministic fluid relaxation. Evaluation against benchmarks and realistic urban network data (NYC LockerNYC) shows that DBP achieves superior profitability and scalability while remaining interpretable through distilled decision-tree rules.

## Key Contributions

- Formulates the dynamic parcel-locker capacity-management problem as an infinite-horizon discounted Markov decision process incorporating stochastic pickups, hard delivery deadlines, and parcel relocation.
- Develops a scalable dynamic bid-price policy (DBP) derived from a finite-horizon deterministic fluid relaxation whose dual values guide admission, placement, and relocation.
- Demonstrates that DBP outperforms approximate linear programming (ALP) benchmarks, myopic policies, and rule-based heuristics, while successfully scaling to realistic urban network settings (NYC LockerNYC data) where ALP is intractable.
- Distills DBP into shallow decision-tree rules trained on one million simulated days, achieving 93-99% agreement with DBP and statistically indistinguishable profit at base demand.

## Open Questions & Future Work

- [[locker-capacity-routing-integration]]

## Archivist Review

Approved the existing NYC LockerNYC dataset as it represents a concrete, named evaluation benchmark. Rejected the open questions due to overlap with existing vault routing/supply-chain questions or because they represent specific application extensions rather than universal methodological bottlenecks.

### Approved Open Questions
- Integrating Routing and Lead Times: Connecting inventory control with vehicle routing and lead time uncertainty bridges the gap between tactical locker management and operational fleet logistics.

### Rejected Candidates
- [open_question] Integrating Routing and Lead Times (`locker-capacity-routing-integration`) - duplicate_existing: Already present in vault or closely overlapping existing logistics routing questions.
- [open_question] Multi-Purpose Compartment Allocation Models (`multi-purpose-locker-allocation`) - low_impact: Future work direction is too specific to multi-directional parcel flows without a well-defined universal mechanism.

## Datasets

- [[NYC LockerNYC]]

## Links

- [Abstract](https://arxiv.org/abs/2612.39948)
- [PDF](https://arxiv.org/pdf/2612.39948)

