---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Dynamic Bid Pricing Approach for Parcel Admission and Capacity Management in Smart Locker Networks"
description: "This paper studies the dynamic parcel-locker capacity-management problem under stochastic demand and uncertain pickup behavior, formulating it as an infinite-horizon discounted Markov decision process. To achieve scalability, the authors propose a dynamic bid-price policy (DBP) derived from a deterministic fluid relaxation, which guides parcel admission, placement, and relocation. Furthermore, the DBP is successfully distilled into shallow decision-tree rules for interpretability, and the approach is shown to scale effectively on a realistic urban network modeled after NYC LockerNYC data where standard approximate linear programming is intractable."
resource: "https://arxiv.org/abs/2612.39948"
tags:
  - "inventory-management"
  - "operations-research"
  - "last-mile-delivery"
  - "stochastic-demands"
  - "resource-allocation"
  - "retail-automation"
timestamp: "2026-12-30T12:29:58Z"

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
    description: "A scalable capacity management policy derived from fluid relaxation dual values to guide parcel admission, placement, and relocation."
datasets:
  - name: "NYC LockerNYC"
    description: "Realistic urban network data modeled after NYC LockerNYC (GoLocker) data used to evaluate scalability and profitability in large-scale settings."
open_questions:
  - name: "integrated-routing-locker-capacity-management"
    description: "Extend the dynamic bid-pricing and capacity-management framework to explicitly integrate upstream vehicle routing, courier capacity limits, and stochastic transportation lead times in large-scale urban last-mile delivery networks."
skill: "GeneralMLSkill"
processed_at: "2026-12-30T12:29:58Z"
created_at: "2026-12-30T12:29:58Z"
---

# Dynamic Bid Pricing Approach for Parcel Admission and Capacity Management in Smart Locker Networks

**Authors**: Shahryar Moradi, Antoine Sauré, Jonathan Patrick, NYC LockerNYC (GoLocker)
**Date**: 2026-12-23
**Paper ID**: [openalex:2612.39948](https://arxiv.org/abs/2612.39948)

## Summary

This paper studies the dynamic parcel-locker capacity-management problem under stochastic demand and uncertain pickup behavior, formulating it as an infinite-horizon discounted Markov decision process. To achieve scalability, the authors propose a dynamic bid-price policy (DBP) derived from a deterministic fluid relaxation, which guides parcel admission, placement, and relocation. Furthermore, the DBP is successfully distilled into shallow decision-tree rules for interpretability, and the approach is shown to scale effectively on a realistic urban network modeled after NYC LockerNYC data where standard approximate linear programming is intractable.

## Key Contributions

- Formulated an infinite-horizon discounted Markov decision process to model dynamic parcel-locker capacity management under stochastic demand and uncertain pickup behavior.
- Developed a scalable dynamic bid-price policy (DBP) derived from a finite-horizon deterministic fluid relaxation to guide admission, placement, and relocation decisions.
- Distilled DBP into shallow decision-tree rules achieving 93-99% agreement with DBP and statistically indistinguishable profit at base demand.
- Demonstrated scalability on a realistic urban network modeled after NYC LockerNYC data where alternative approximate linear programming approaches are intractable.

## Limitations

Assumes specific customer preference profiles and stochastic pickup behaviors which may require calibration in other urban contexts.

## Open Questions & Future Work

- [[integrated-routing-locker-capacity-management]]

## Key Concepts

- [[dynamic-bid-price-policy]]: A scalable capacity management policy derived from fluid relaxation dual values to guide parcel admission, placement, and relocation.

## Archivist Review

Approved the dynamic bid-price policy as a core methodological concept for resource and capacity management under stochastic demand. Also approved the integrated routing and locker capacity management open question and the NYC LockerNYC dataset, adhering to strict vault selectivity criteria and avoiding duplication with existing vault entries.

### Approved Concepts
- Dynamic Bid-Price Policy: Provides a scalable policy derived from fluid relaxation dual values for managing parcel locker capacity under stochastic demand.

### Approved Open Questions
- Integrated Routing and Locker Capacity Management: Coupling locker inventory control with vehicle routing and fleet constraints bridges the gap between tactical facility operations and operational network execution, creating more holistic and robust last-mile fulfillment strategies.

## Datasets

- [[NYC LockerNYC]]

## Links

- [Abstract](https://arxiv.org/abs/2612.39948)
- [PDF](https://arxiv.org/pdf/2612.39948)

