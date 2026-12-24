---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Inventory-Recovery-Aware Refueling Coordination of Fuel-Cell Heavy Goods Vehicles in Capacity-Constrained Hydrogen Corridors"
description: "This paper formulates early-stage hydrogen corridor freight operations as an event-driven multi-agent decision problem addressing vehicle routing, driver hours, station inventory, and queueing constraints. The authors propose Hydrogen Inventory-Recovery Marginal-credit Heterogeneous-Agent Proximal Policy Optimization (HIRM-HAPPO), which assigns trucks credit based on their impact on projected station pressure. Evaluations across multiple supply conditions show that HIRM-HAPPO significantly reduces fleet completion and queueing times compared to standard reinforcement learning baselines without increasing refueling stops."
resource: "https://arxiv.org/abs/2612.30491"
tags:
  - "reinforcement-learning"
  - "multi-agent-reinforcement-learning"
  - "vehicle-routing-problem"
  - "routing-solver"
timestamp: "2026-12-24T12:07:53Z"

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
    description: "A multi-agent reinforcement learning algorithm that couples vehicle routing and station inventory dynamics by assigning trucks credit for changes to projected station pressure."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-24T12:07:53Z"
created_at: "2026-12-24T12:07:53Z"
---

# Inventory-Recovery-Aware Refueling Coordination of Fuel-Cell Heavy Goods Vehicles in Capacity-Constrained Hydrogen Corridors

**Authors**: Yiming Xu, Fulong Yao, Ruiyang He, Wentao Huang, Kecheng He, Maurizio Albano, Liana Mirela Cipcigan
**Date**: 2026-12-18
**Paper ID**: [openalex:2612.30491](https://arxiv.org/abs/2612.30491)

## Summary

This paper formulates early-stage hydrogen corridor freight operations as an event-driven multi-agent decision problem addressing vehicle routing, driver hours, station inventory, and queueing constraints. The authors propose Hydrogen Inventory-Recovery Marginal-credit Heterogeneous-Agent Proximal Policy Optimization (HIRM-HAPPO), which assigns trucks credit based on their impact on projected station pressure. Evaluations across multiple supply conditions show that HIRM-HAPPO significantly reduces fleet completion and queueing times compared to standard reinforcement learning baselines without increasing refueling stops.

## Key Contributions

- Formulated early corridor operation as an event-driven multi-agent decision problem coupling vehicle routing, driver-hours compliance, finite station inventory, replenishment, and queueing.
- Proposed Hydrogen Inventory-Recovery Marginal-credit Heterogeneous-Agent Proximal Policy Optimization (HIRM-HAPPO) to coordinate truck refueling with station pressure and inventory recovery.
- Achieved 100% completion across all 15 test scenarios while reducing mean fleet completion time by 37.8% and P95 cumulative queueing time by 69.5% relative to standard HAPPO without increasing refueling stops.
- Demonstrated that coordinated control under HIRM-HAPPO at lower station capacity matches the performance of standard HAPPO with fourfold higher station supply.

## Key Concepts

- [[hirm-happo]]: A multi-agent reinforcement learning algorithm that couples vehicle routing and station inventory dynamics by assigning trucks credit for changes to projected station pressure.

## Archivist Review

Approved the core algorithm HIRM-HAPPO as it represents a distinct multi-agent reinforcement learning approach for inventory-recovery-aware routing and resource coordination. No datasets or open questions met the rigorous standard for standalone vault inclusion.

### Approved Concepts
- Hydrogen Inventory-Recovery Marginal-credit Heterogeneous-Agent Proximal Policy Optimization (HIRM-HAPPO): It is the primary novel multi-agent reinforcement learning algorithm proposed to solve inventory-recovery-aware refueling coordination in capacity-constrained hydrogen corridors.

## Links

- [Abstract](https://arxiv.org/abs/2612.30491)
- [PDF](https://arxiv.org/pdf/2612.30491)

