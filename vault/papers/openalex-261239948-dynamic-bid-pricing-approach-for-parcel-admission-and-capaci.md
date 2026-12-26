---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Dynamic Bid Pricing Approach for Parcel Admission and Capacity Management in Smart Locker Networks"
description: "We study a dynamic parcel-locker capacity-management problem for last-mile delivery, deciding request admissions, compartment placements, and parcel relocations under stochastic demand and uncertain pickups. To address scalability, we formulate an infinite-horizon Markov decision process and propose a dynamic bid-price policy (DBP) derived from a deterministic fluid relaxation, alongside an approximate linear programming (ALP) approach. Experiments on real-world inspired NYC LockerNYC data show that DBP scales effectively and outperforms myopic and rule-based heuristics. Furthermore, distilling DBP into shallow decision trees yields highly interpretable rules that match complex policy decisions with minimal profit loss."
resource: "https://arxiv.org/abs/2612.39948"
tags:
  - "dynamic-pricing"
  - "last-mile-delivery"
  - "retail-automation"
  - "stochastic-demands"
timestamp: "2026-12-26T11:24:22Z"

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
    description: "A scalable dynamic bid-price policy derived from a deterministic fluid relaxation to guide smart locker capacity management."
datasets:
  - name: "NYC LockerNYC"
    description: "Real-world inspired urban network dataset modeled after NYC LockerNYC (GoLocker) data used for evaluating scalability and profitability."
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-26T11:24:22Z"
created_at: "2026-12-26T11:24:22Z"
---

# Dynamic Bid Pricing Approach for Parcel Admission and Capacity Management in Smart Locker Networks

**Authors**: Shahryar Moradi, Antoine Sauré, Jonathan Patrick
**Date**: 2026-12-23
**Paper ID**: [openalex:2612.39948](https://arxiv.org/abs/2612.39948)

## Summary

We study a dynamic parcel-locker capacity-management problem for last-mile delivery, deciding request admissions, compartment placements, and parcel relocations under stochastic demand and uncertain pickups. To address scalability, we formulate an infinite-horizon Markov decision process and propose a dynamic bid-price policy (DBP) derived from a deterministic fluid relaxation, alongside an approximate linear programming (ALP) approach. Experiments on real-world inspired NYC LockerNYC data show that DBP scales effectively and outperforms myopic and rule-based heuristics. Furthermore, distilling DBP into shallow decision trees yields highly interpretable rules that match complex policy decisions with minimal profit loss.

## Key Contributions

- Formulated parcel-locker capacity management as an infinite-horizon discounted Markov decision process with stochastic pickups, hard deadlines, and relocations.
- Developed a dynamic bid-price policy (DBP) based on deterministic fluid relaxation that scales effectively to realistic urban networks like NYC LockerNYC.
- Created an approximate linear programming (ALP) approach and an AOP-inspired heuristic (H-AOP) as performance benchmarks.
- Distilled the DBP into interpretable shallow decision-tree rules achieving statistically indistinguishable profit while matching decisions up to 99%.

## Limitations

Future work could explore richer demand distributions and tighter integration with routing decisions.

## Key Concepts

- [[dynamic-bid-price-policy]]: A scalable dynamic bid-price policy derived from a deterministic fluid relaxation to guide smart locker capacity management.

## Archivist Review

Approved the domain-specific dynamic bid-price policy and the real-world evaluation dataset NYC LockerNYC, while rejecting approximate linear programming as standard operations research literature rather than a unique ML mechanism.

### Approved Concepts
- Dynamic Bid-Price Policy: Serves as the core scalable control policy for parcel locker admission, placement, and relocation under uncertainty.

### Rejected Candidates
- [concept] Approximate Linear Programming Policy (`approximate-linear-programming-policy`) - not_novel: Approximate linear programming for MDPs is standard operations research methodology rather than a novel ML architectural vault concept.

## Datasets

- [[NYC LockerNYC]]

## Links

- [Abstract](https://arxiv.org/abs/2612.39948)
- [PDF](https://arxiv.org/pdf/2612.39948)

