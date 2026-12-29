---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Inventory-Recovery-Aware Refueling Coordination of Fuel-Cell Heavy Goods Vehicles in Capacity-Constrained Hydrogen Corridors"
description: "This study investigates the operational coordination of fuel-cell heavy goods vehicles in capacity-constrained hydrogen corridors using an event-driven multi-agent decision formulation. The authors propose Hydrogen Inventory-Recovery Marginal-credit Heterogeneous-Agent Proximal Policy Optimization (HIRM-HAPPO), which accounts for finite station inventory, time-varying replenishment, and queueing by assigning trucks credit based on projected station pressure changes. Experiments across diverse supply conditions demonstrate that HIRM-HAPPO significantly reduces fleet completion time and queueing delays compared to standard baseline methods without increasing refueling stops."
resource: "https://arxiv.org/abs/2612.30491"
tags:
  - "reinforcement-learning"
  - "multi-agent-reinforcement-learning"
  - "logistics"
  - "vehicle-routing-problem"
timestamp: "2026-12-29T13:15:51Z"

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
    description: "Hydrogen Inventory-Recovery Marginal-credit Heterogeneous-Agent Proximal Policy Optimization (HIRM-HAPPO) is a multi-agent reinforcement learning algorithm that coordinates fuel-cell truck refueling by incorporating station inventory recovery and pressure-based marginal credit assignment."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-29T13:15:51Z"
created_at: "2026-12-29T13:15:51Z"
---

# Inventory-Recovery-Aware Refueling Coordination of Fuel-Cell Heavy Goods Vehicles in Capacity-Constrained Hydrogen Corridors

**Authors**: Yiming Xu, Fulong Yao, Ruiyang He, Wentao Huang, Kecheng He, Maurizio Albano, Liana Mirela Cipcigan
**Date**: 2026-12-18
**Paper ID**: [openalex:2612.30491](https://arxiv.org/abs/2612.30491)

## Summary

This study investigates the operational coordination of fuel-cell heavy goods vehicles in capacity-constrained hydrogen corridors using an event-driven multi-agent decision formulation. The authors propose Hydrogen Inventory-Recovery Marginal-credit Heterogeneous-Agent Proximal Policy Optimization (HIRM-HAPPO), which accounts for finite station inventory, time-varying replenishment, and queueing by assigning trucks credit based on projected station pressure changes. Experiments across diverse supply conditions demonstrate that HIRM-HAPPO significantly reduces fleet completion time and queueing delays compared to standard baseline methods without increasing refueling stops.

## Key Contributions

- Formulates early hydrogen corridor operation as an event-driven multi-agent decision problem coupling vehicle routing, driver-hours compliance, finite station inventory, and queueing.
- Proposes Hydrogen Inventory-Recovery Marginal-credit Heterogeneous-Agent Proximal Policy Optimization (HIRM-HAPPO) to assign trucks credit for their impact on projected station pressure.
- Achieves a 37.8% reduction in mean fleet completion time and a 69.5% reduction in P95 cumulative queueing time compared to standard HAPPO without increasing refueling stops.

## Limitations

Evaluated on simulated hydrogen-supply conditions; real-world deployment dynamics and unmodeled traffic stochasticity require further investigation.

## Key Concepts

- [[hirm-happo]]: Hydrogen Inventory-Recovery Marginal-credit Heterogeneous-Agent Proximal Policy Optimization (HIRM-HAPPO) is a multi-agent reinforcement learning algorithm that coordinates fuel-cell truck refueling by incorporating station inventory recovery and pressure-based marginal credit assignment.

## Archivist Review

Applied strict standards for novelty and reusability, approving only the central HIRM-HAPPO algorithmic framework while keeping dataset and open-question lists empty as no specific reusable dataset or standalone open question met the rigorous criteria.

### Approved Concepts
- HIRM-HAPPO: It is the core methodological contribution of the paper, addressing inventory-recovery-aware refueling coordination for fuel-cell vehicles.

## Links

- [Abstract](https://arxiv.org/abs/2612.30491)
- [PDF](https://arxiv.org/pdf/2612.30491)

