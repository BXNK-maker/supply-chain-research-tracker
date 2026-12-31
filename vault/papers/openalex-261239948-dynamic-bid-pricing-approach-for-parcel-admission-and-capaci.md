---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Dynamic Bid Pricing Approach for Parcel Admission and Capacity Management in Smart Locker Networks"
description: "This paper studies the dynamic parcel-locker capacity-management problem, where delivery companies must manage limited compartment capacity under stochastic demand and pickup behavior. The authors formulate this as an infinite-horizon discounted Markov decision process and propose a scalable dynamic bid-price policy (DBP) derived from a deterministic fluid relaxation. To improve interpretability, DBP is successfully distilled into shallow decision-tree rules, and experiments on realistic urban network data demonstrate that DBP scales effectively and outperforms traditional heuristics."
resource: "https://arxiv.org/abs/2612.39948"
tags:
  - "operations-research"
  - "inventory-management"
  - "resource-allocation"
  - "last-mile-delivery"
  - "logistics"
timestamp: "2026-12-31T12:50:54Z"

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
    description: "A scalable dynamic bid-price policy derived from a deterministic fluid relaxation to guide parcel admission, placement, and relocation in smart locker networks."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-31T12:50:54Z"
created_at: "2026-12-31T12:50:54Z"
---

# Dynamic Bid Pricing Approach for Parcel Admission and Capacity Management in Smart Locker Networks

**Authors**: Shahryar Moradi, Antoine Sauré, Jonathan Patrick, NYC LockerNYC (GoLocker)
**Date**: 2026-12-23
**Paper ID**: [openalex:2612.39948](https://arxiv.org/abs/2612.39948)

## Summary

This paper studies the dynamic parcel-locker capacity-management problem, where delivery companies must manage limited compartment capacity under stochastic demand and pickup behavior. The authors formulate this as an infinite-horizon discounted Markov decision process and propose a scalable dynamic bid-price policy (DBP) derived from a deterministic fluid relaxation. To improve interpretability, DBP is successfully distilled into shallow decision-tree rules, and experiments on realistic urban network data demonstrate that DBP scales effectively and outperforms traditional heuristics.

## Key Contributions

- Developed a dynamic bid-price policy (DBP) derived from a finite-horizon deterministic fluid relaxation to guide parcel admission, placement, and relocation in smart locker networks.
- Formulated the parcel-locker capacity-management problem as an infinite-horizon discounted Markov decision process with stochastic pickups.
- Distilled DBP into shallow decision-tree rules trained on one million simulated days, achieving 93-99% agreement with DBP and statistically indistinguishable profit.
- Demonstrated through realistic urban network experiments based on NYC LockerNYC data that DBP scales effectively and outperforms baseline heuristics where approximate linear programming is intractable.

## Limitations

Performance heavily relies on backup-locker flexibility and deterministic fluid relaxations accurately approximating stochastic pickup behaviors.

## Key Concepts

- [[dynamic-bid-price-policy]]: A scalable dynamic bid-price policy derived from a deterministic fluid relaxation to guide parcel admission, placement, and relocation in smart locker networks.

## Archivist Review

Approved the dynamic bid-price policy concept as a reusable operational research mechanism for network capacity management. Rejected both open questions because they are broad bundles of routine future extensions rather than focused, architectural research bottlenecks. No datasets were approved since the data source is a specific urban instance instance-set rather than a standard benchmark dataset.

### Approved Concepts
- Dynamic Bid-Price Policy (DBP): Central methodological contribution enabling scalable capacity management and routing/placement decisions in smart locker networks.

### Rejected Candidates
- [open_question] Integrated Last-Mile Locker Operations (`integrated-last-mile-locker-operations`) - low_impact: Broad collection of standard future work extensions spanning routing, reinforcement learning, and parameter tuning rather than a single sharp bottleneck.
- [open_question] Multi-Purpose Locker Capacity Allocation (`multi-purpose-locker-capacity-allocation`) - low_impact: Specific problem variant extension that lacks immediate widespread reusability across diverse machine learning or operations research subfields.

## Links

- [Abstract](https://arxiv.org/abs/2612.39948)
- [PDF](https://arxiv.org/pdf/2612.39948)

