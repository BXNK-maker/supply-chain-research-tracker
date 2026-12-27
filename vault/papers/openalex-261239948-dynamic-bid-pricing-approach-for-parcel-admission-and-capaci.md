---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Dynamic Bid Pricing Approach for Parcel Admission and Capacity Management in Smart Locker Networks"
description: "This paper studies dynamic parcel-locker capacity management under stochastic demand, uncertain pickup behavior, and hard delivery deadlines, formulating the problem as an infinite-horizon Markov decision process. To address scalability issues in realistic urban networks, the authors propose a dynamic bid-price policy (DBP) derived from a finite-horizon deterministic fluid relaxation, alongside an approximate linear programming (ALP) approach and interpretable shallow decision-tree rules. Evaluations on NYC LockerNYC data demonstrate that DBP scales effectively and outperforms alternative heuristics while achieving high interpretability through distillation."
resource: "https://arxiv.org/abs/2612.39948"
tags:
  - "last-mile-delivery"
  - "logistics"
  - "dynamic-pricing"
  - "stochastic-demands"
  - "retail-automation"
timestamp: "2026-12-27T11:34:18Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Shahryar Moradi"
  - literal: "Antoine Sauré"
  - literal: "Jonathan Patrick"
  - literal: "NYC LockerNYC (GoLocker)"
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
    description: "A scalable operational policy derived from a deterministic fluid relaxation whose dual values guide parcel admission, placement, and relocation in smart locker networks."
datasets:
  - name: "NYC LockerNYC"
    description: "Realistic urban network data modeled after NYC LockerNYC (GoLocker) used for large-scale evaluation where ALP is intractable."
open_questions:
  - name: "integrated-locker-routing-and-multitype-management"
    description: "Future work can integrate locker-capacity control with vehicle routing, courier capacity, stochastic transportation lead times, nonstationary demand, adaptive rule thresholds, online parameter learning, customer cancellations, pickup incentives, and nonlinear or hybrid reinforcement-learning approximations, as well as multi-purpose models jointly allocating capacity among inbound deliveries, returns, and outbound shipments."
skill: "GeneralMLSkill"
processed_at: "2026-12-27T11:34:18Z"
created_at: "2026-12-27T11:34:18Z"
---

# Dynamic Bid Pricing Approach for Parcel Admission and Capacity Management in Smart Locker Networks

**Authors**: Shahryar Moradi, Antoine Sauré, Jonathan Patrick, NYC LockerNYC (GoLocker)
**Date**: 2026-12-23
**Paper ID**: [openalex:2612.39948](https://arxiv.org/abs/2612.39948)

## Summary

This paper studies dynamic parcel-locker capacity management under stochastic demand, uncertain pickup behavior, and hard delivery deadlines, formulating the problem as an infinite-horizon Markov decision process. To address scalability issues in realistic urban networks, the authors propose a dynamic bid-price policy (DBP) derived from a finite-horizon deterministic fluid relaxation, alongside an approximate linear programming (ALP) approach and interpretable shallow decision-tree rules. Evaluations on NYC LockerNYC data demonstrate that DBP scales effectively and outperforms alternative heuristics while achieving high interpretability through distillation.

## Key Contributions

- Formulated the parcel-locker capacity-management problem as an infinite-horizon discounted Markov decision process with stochastic pickups and hard delivery deadlines.
- Developed a scalable dynamic bid-price policy (DBP) derived from a finite-horizon deterministic fluid relaxation, whose dual values guide admission, placement, and relocation decisions.
- Distilled DBP into shallow decision-tree rules trained on one million simulated days, achieving 93-99% agreement with DBP and statistically indistinguishable profit at base demand.
- Demonstrated that DBP scales effectively to realistic urban network instances modeled after NYC LockerNYC data where approximate linear programming (ALP) is intractable, earning the highest average profit.

## Limitations

Assumes specific customer preference profiles and requires simulation for distillation.

## Open Questions & Future Work

- [[integrated-locker-routing-and-multitype-management]]

## Key Concepts

- [[dynamic-bid-price-policy]]: A scalable operational policy derived from a deterministic fluid relaxation whose dual values guide parcel admission, placement, and relocation in smart locker networks.

## Archivist Review

Approved the dynamic-bid-price-policy concept as a clean, reusable method for network capacity management, along with the NYC LockerNYC dataset and an open question on integrated locker routing and multitype management. Rejected the broad domain term smart locker networks.

### Approved Concepts
- Dynamic Bid-Price Policy: Central scalable policy framework driving admission, placement, and relocation decisions in smart locker networks under stochastic demand.

### Approved Open Questions
- Integrated Locker Routing and Multitype Management: Extending the dynamic locker management framework to incorporate vehicle routing, multi-type transactions, and nonstationary environments represents a critical direction for making operational models applicable to realistic, large-scale last-mile logistics networks.

### Rejected Candidates
- [concept] Smart Locker Networks (`smart-locker-networks`) - not_novel: Too broad as an architectural domain term rather than a specific reusable ML/optimization method.

## Datasets

- [[NYC LockerNYC]]

## Links

- [Abstract](https://arxiv.org/abs/2612.39948)
- [PDF](https://arxiv.org/pdf/2612.39948)

