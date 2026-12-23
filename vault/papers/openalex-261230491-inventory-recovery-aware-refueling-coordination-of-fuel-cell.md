---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Inventory-Recovery-Aware Refueling Coordination of Fuel-Cell Heavy Goods Vehicles in Capacity-Constrained Hydrogen Corridors"
description: "This paper investigates refueling coordination for fuel-cell heavy goods vehicles in capacity-constrained hydrogen corridors using an event-driven multi-agent framework. The authors introduce Hydrogen Inventory-Recovery Marginal-credit Heterogeneous-Agent Proximal Policy Optimization (HIRM-HAPPO), which couples vehicle routing, driver regulations, finite station inventories, and queueing dynamics. Evaluations show that HIRM-HAPPO significantly reduces fleet completion and queueing times compared to standard multi-agent baselines without increasing refueling stops."
resource: "https://arxiv.org/abs/2612.30491"
tags:
  - "multi-agent-reinforcement-learning"
  - "reinforcement-learning"
  - "routing-solver"
  - "decarbonization"
timestamp: "2026-12-23T12:03:47Z"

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
    description: "A multi-agent reinforcement learning algorithm that coordinates vehicle routing and refueling under finite station inventory and queuing constraints."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-23T12:03:47Z"
created_at: "2026-12-23T12:03:47Z"
---

# Inventory-Recovery-Aware Refueling Coordination of Fuel-Cell Heavy Goods Vehicles in Capacity-Constrained Hydrogen Corridors

**Authors**: Yiming Xu, Fulong Yao, Ruiyang He, Wentao Huang, Kecheng He, Maurizio Albano, Liana Mirela Cipcigan
**Date**: 2026-12-18
**Paper ID**: [openalex:2612.30491](https://arxiv.org/abs/2612.30491)

## Summary

This paper investigates refueling coordination for fuel-cell heavy goods vehicles in capacity-constrained hydrogen corridors using an event-driven multi-agent framework. The authors introduce Hydrogen Inventory-Recovery Marginal-credit Heterogeneous-Agent Proximal Policy Optimization (HIRM-HAPPO), which couples vehicle routing, driver regulations, finite station inventories, and queueing dynamics. Evaluations show that HIRM-HAPPO significantly reduces fleet completion and queueing times compared to standard multi-agent baselines without increasing refueling stops.

## Key Contributions

- Formulates early hydrogen corridor operation as an event-driven multi-agent decision problem coupling vehicle routing, driver hours, finite station inventory, replenishment, capacity, and queueing.
- Introduces Hydrogen Inventory-Recovery Marginal-credit Heterogeneous-Agent Proximal Policy Optimization (HIRM-HAPPO) to coordinate fleet routing and station pressure management.
- Reduces mean fleet completion time by 37.8% and P95 cumulative queueing time by 69.5% relative to standard HAPPO without increasing hydrogen refueling stops.

## Key Concepts

- [[hirm-happo]]: A multi-agent reinforcement learning algorithm that coordinates vehicle routing and refueling under finite station inventory and queuing constraints.

## Archivist Review

The concept HIRM-HAPPO is approved because it represents a specific multi-agent reinforcement learning algorithm designed for capacity-constrained resource allocation and routing with inventory dynamics, aligning with existing entries in the vault. No datasets or open questions were provided or qualified for permanent notes.

### Approved Concepts
- Hydrogen Inventory-Recovery Marginal-credit Heterogeneous-Agent Proximal Policy Optimization (HIRM-HAPPO): Central multi-agent reinforcement learning algorithm introduced to coordinate refueling in capacity-constrained hydrogen corridors.

## Links

- [Abstract](https://arxiv.org/abs/2612.30491)
- [PDF](https://arxiv.org/pdf/2612.30491)

