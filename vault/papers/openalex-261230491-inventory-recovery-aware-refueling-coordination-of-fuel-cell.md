---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Inventory-Recovery-Aware Refueling Coordination of Fuel-Cell Heavy Goods Vehicles in Capacity-Constrained Hydrogen Corridors"
description: "This study investigates the operational coordination of fuel-cell heavy goods vehicles in capacity-constrained early hydrogen corridors by formulating the problem as an event-driven multi-agent decision process. The authors propose Hydrogen Inventory-Recovery Marginal-credit Heterogeneous-Agent Proximal Policy Optimization (HIRM-HAPPO), which assigns trucks credit based on their impact on projected station pressure and responsiveness to prior bookings. Experiments across varying supply conditions show that HIRM-HAPPO significantly reduces fleet completion time and queueing delays compared to standard baselines without increasing refueling stops."
resource: "https://arxiv.org/abs/2612.30491"
tags:
  - "logistics"
  - "multi-agent-reinforcement-learning"
  - "vehicle-routing-problem"
  - "decarbonization"
timestamp: "2026-12-27T11:34:36Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Yiming Xu"
  - literal: "Fulong Yao"
  - literal: "Ruiyang He"
  - literal: "Wentao Huang"
  - literal: "Kecheng He"
  - literal: "Maurizio Albano"
  - literal: "Liana Mirela Cipcigan"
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
    description: "A multi-agent reinforcement learning algorithm that assigns credit based on changes to projected station pressure for fuel-cell heavy goods vehicle refueling coordination."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-27T11:34:36Z"
created_at: "2026-12-27T11:34:36Z"
---

# Inventory-Recovery-Aware Refueling Coordination of Fuel-Cell Heavy Goods Vehicles in Capacity-Constrained Hydrogen Corridors

**Authors**: Yiming Xu, Fulong Yao, Ruiyang He, Wentao Huang, Kecheng He, Maurizio Albano, Liana Mirela Cipcigan, Yiming Xu, Fulong Yao, Ruiyang He, Wentao Huang, Kecheng He, Maurizio Albano, Liana Mirela Cipcigan
**Date**: 2026-12-18
**Paper ID**: [openalex:2612.30491](https://arxiv.org/abs/2612.30491)

## Summary

This study investigates the operational coordination of fuel-cell heavy goods vehicles in capacity-constrained early hydrogen corridors by formulating the problem as an event-driven multi-agent decision process. The authors propose Hydrogen Inventory-Recovery Marginal-credit Heterogeneous-Agent Proximal Policy Optimization (HIRM-HAPPO), which assigns trucks credit based on their impact on projected station pressure and responsiveness to prior bookings. Experiments across varying supply conditions show that HIRM-HAPPO significantly reduces fleet completion time and queueing delays compared to standard baselines without increasing refueling stops.

## Key Contributions

- Formulated early hydrogen corridor operation as an event-driven multi-agent decision problem coupling vehicle routing, driver-hours compliance, finite station inventory, replenishment, refueling capacity, and queueing.
- Proposed Hydrogen Inventory-Recovery Marginal-credit Heterogeneous-Agent Proximal Policy Optimization (HIRM-HAPPO) to coordinate truck refueling based on projected station pressure changes.
- Reduced mean fleet completion time by 37.8% and P95 cumulative queueing time by 69.5% relative to the standard HAPPO baseline without increasing refueling stops.
- Demonstrated that coordinated control can bridge early pilot deployment and mature hydrogen infrastructure under tight supply conditions.

## Limitations

Future work could explore scaling to larger corridor networks and more complex demand distributions.

## Key Concepts

- [[hirm-happo]]: A multi-agent reinforcement learning algorithm that assigns credit based on changes to projected station pressure for fuel-cell heavy goods vehicle refueling coordination.

## Archivist Review

Approved the novel multi-agent reinforcement learning algorithm HIRM-HAPPO as a concept due to its distinct marginal credit assignment mechanism for resource-constrained routing. No datasets or open questions met the rigorous standards for permanent vault inclusion.

### Approved Concepts
- Hydrogen Inventory-Recovery Marginal-credit Heterogeneous-Agent Proximal Policy Optimization (HIRM-HAPPO): Core algorithmic contribution of the paper, enabling inventory-recovery-aware refueling coordination under capacity constraints.

## Links

- [Abstract](https://arxiv.org/abs/2612.30491)
- [PDF](https://arxiv.org/pdf/2612.30491)

