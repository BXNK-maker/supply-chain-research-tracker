---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Inventory-Recovery-Aware Refueling Coordination of Fuel-Cell Heavy Goods Vehicles in Capacity-Constrained Hydrogen Corridors"
description: "This paper formulates early hydrogen corridor operations for fuel-cell heavy goods vehicles as an event-driven multi-agent decision problem incorporating vehicle routing, driver-hours compliance, finite station inventory, and queueing dynamics. The authors propose Hydrogen Inventory-Recovery Marginal-credit Heterogeneous-Agent Proximal Policy Optimization (HIRM-HAPPO), which assigns each truck credit for its impact on projected station pressure. Experiments across multiple supply conditions show that HIRM-HAPPO substantially reduces mean fleet completion time and queueing delays compared to baseline HAPPO without requiring additional refueling stops."
resource: "https://arxiv.org/abs/2612.30491"
tags:
  - "multi-agent-reinforcement-learning"
  - "logistics"
  - "vehicle-routing-problem"
  - "decarbonization"
timestamp: "2026-12-28T13:55:22Z"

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
  - name: "hirm-happo"
    description: "A multi-agent reinforcement learning algorithm that couples vehicle routing, driver-hours compliance, finite station inventory, and queueing dynamics by assigning marginal credit for station pressure changes."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-28T13:55:22Z"
created_at: "2026-12-28T13:55:22Z"
---

# Inventory-Recovery-Aware Refueling Coordination of Fuel-Cell Heavy Goods Vehicles in Capacity-Constrained Hydrogen Corridors

**Authors**: Yiming Xu, Fulong Yao, Ruiyang He, Wentao Huang, Kecheng He, Maurizio Albano, Liana Mirela Cipcigan
**Date**: 2026-12-18
**Paper ID**: [openalex:2612.30491](https://arxiv.org/abs/2612.30491)

## Summary

This paper formulates early hydrogen corridor operations for fuel-cell heavy goods vehicles as an event-driven multi-agent decision problem incorporating vehicle routing, driver-hours compliance, finite station inventory, and queueing dynamics. The authors propose Hydrogen Inventory-Recovery Marginal-credit Heterogeneous-Agent Proximal Policy Optimization (HIRM-HAPPO), which assigns each truck credit for its impact on projected station pressure. Experiments across multiple supply conditions show that HIRM-HAPPO substantially reduces mean fleet completion time and queueing delays compared to baseline HAPPO without requiring additional refueling stops.

## Key Contributions

- Formulates early hydrogen corridor operation as an event-driven multi-agent decision problem coupling vehicle routing, driver-hours compliance, finite station inventory, time-varying replenishment, capacity, and queueing.
- Proposes Hydrogen Inventory-Recovery Marginal-credit Heterogeneous-Agent Proximal Policy Optimization (HIRM-HAPPO) to coordinate trucks responding to earlier bookings via station pressure marginal credits.
- Demonstrates that HIRM-HAPPO completes all fleet tasks across three supply conditions and five paired seeds, reducing mean fleet completion time by 37.8% and P95 cumulative queueing time by 69.5% relative to standard HAPPO without increasing refueling stops.
- Shows that coordinated control bridges pilot deployment and mature hydrogen infrastructure, allowing freight services to operate under capacity constraints.

## Limitations

Evaluated on specific simulated supply conditions and corridors; potential scaling limits with larger heterogeneous fleet sizes and broader network topologies remain open.

## Key Concepts

- [[hirm-happo]]: A multi-agent reinforcement learning algorithm that couples vehicle routing, driver-hours compliance, finite station inventory, and queueing dynamics by assigning marginal credit for station pressure changes.

## Archivist Review

Applied high selectivity standards: approved the core specialized multi-agent reinforcement learning algorithm (HIRM-HAPPO) which is already present in the existing vault, and kept the review clean by not approving redundant or domain-local operational concepts or datasets.

### Approved Concepts
- Hydrogen Inventory-Recovery Marginal-credit Heterogeneous-Agent Proximal Policy Optimization (HIRM-HAPPO): Core methodological innovation of the paper addressing fuel-cell heavy goods vehicle refueling in capacity-constrained hydrogen corridors.

## Links

- [Abstract](https://arxiv.org/abs/2612.30491)
- [PDF](https://arxiv.org/pdf/2612.30491)

