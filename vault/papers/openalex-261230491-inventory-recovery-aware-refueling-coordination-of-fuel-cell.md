---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Inventory-Recovery-Aware Refueling Coordination of Fuel-Cell Heavy Goods Vehicles in Capacity-Constrained Hydrogen Corridors"
description: "This paper formulates early hydrogen corridor operation for fuel-cell heavy goods vehicles as an event-driven multi-agent decision problem that handles routing, driver-hours compliance, finite station inventory, replenishment, and queueing. The authors propose Hydrogen Inventory-Recovery Marginal-credit Heterogeneous-Agent Proximal Policy Optimization (HIRM-HAPPO), which coordinates truck decisions based on prior bookings and station pressure impacts. Evaluated across various supply conditions, HIRM-HAPPO significantly reduces fleet completion times and queueing times compared to standard reinforcement learning baselines."
resource: "https://arxiv.org/abs/2612.30491"
tags:
  - "inventory-management"
  - "multi-agent-reinforcement-learning"
  - "vehicle-routing-problem"
  - "operations-research"
timestamp: "2026-12-31T12:51:48Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Yiming Xu"
  - literal: "Fulong Yao"
  - literal: "Ruiyang He"
  - literal: "Wentao Huang"
  - literal: "Kecheng He"
  - literal: "Maurizio Albano"
  - literal: "Liana Mirela Cipcigan"
issued:
  date-parts:
    - [2026, 12, 18]

# Domain-specific custom fields
paper_id: "2612.30491"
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
processed_at: "2026-12-31T12:51:48Z"
created_at: "2026-12-31T12:51:48Z"
---

# Inventory-Recovery-Aware Refueling Coordination of Fuel-Cell Heavy Goods Vehicles in Capacity-Constrained Hydrogen Corridors

**Authors**: Yiming Xu, Fulong Yao, Ruiyang He, Wentao Huang, Kecheng He, Maurizio Albano, Liana Mirela Cipcigan
**Date**: 2026-12-18
**Paper ID**: [openalex:2612.30491](https://arxiv.org/abs/2612.30491)

## Summary

This paper formulates early hydrogen corridor operation for fuel-cell heavy goods vehicles as an event-driven multi-agent decision problem that handles routing, driver-hours compliance, finite station inventory, replenishment, and queueing. The authors propose Hydrogen Inventory-Recovery Marginal-credit Heterogeneous-Agent Proximal Policy Optimization (HIRM-HAPPO), which coordinates truck decisions based on prior bookings and station pressure impacts. Evaluated across various supply conditions, HIRM-HAPPO significantly reduces fleet completion times and queueing times compared to standard reinforcement learning baselines.

## Key Contributions

- Formulates early hydrogen corridor operation as an event-driven multi-agent decision problem coupling vehicle routing, driver-hours compliance, station inventory, time-varying replenishment, capacity, and queueing.
- Proposes Hydrogen Inventory-Recovery Marginal-credit Heterogeneous-Agent Proximal Policy Optimization (HIRM-HAPPO) to coordinate truck refueling based on bookings and projected station pressure.
- Reduces mean fleet completion time by 37.8% and P95 cumulative queueing time by 69.5% relative to standard HAPPO without increasing hydrogen refueling stops across 15 fleet tasks.

## Archivist Review

The proposed concept is highly domain-specific to hydrogen heavy goods vehicle refueling and inventory management, making it too narrow for standalone vault inclusion under our strict reusability criteria. No other concepts, open questions, or datasets were proposed or justified.

### Rejected Candidates
- [concept] Hydrogen Inventory-Recovery Marginal-credit Heterogeneous-Agent Proximal Policy Optimization (`hirm-happo`) - not_reusable: This method is extremely task-specific to hydrogen corridor refueling coordination and heavy goods vehicle routing, making it unlikely to recur across general ML literature.

## Links

- [Abstract](https://arxiv.org/abs/2612.30491)
- [PDF](https://arxiv.org/pdf/2612.30491)

