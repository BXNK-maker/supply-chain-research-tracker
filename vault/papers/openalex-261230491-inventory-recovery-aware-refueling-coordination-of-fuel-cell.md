---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Inventory-Recovery-Aware Refueling Coordination of Fuel-Cell Heavy Goods Vehicles in Capacity-Constrained Hydrogen Corridors"
description: "This paper addresses the operational coordination of fuel-cell heavy goods vehicles in capacity-constrained hydrogen corridors by formulating the challenge as an event-driven multi-agent decision problem. The authors introduce Hydrogen Inventory-Recovery Marginal-credit Heterogeneous-Agent Proximal Policy Optimization (HIRM-HAPPO), which leverages truck responses to early bookings and assigns credit based on projected station pressure changes. Empirical evaluations demonstrate that HIRM-HAPPO successfully completes all fleet tasks while substantially reducing completion and queueing times compared to standard multi-agent baselines."
resource: "https://arxiv.org/abs/2612.30491"
tags:
  - "reinforcement-learning"
  - "multi-agent-reinforcement-learning"
  - "vehicle-routing-problem"
  - "time-series"
timestamp: "2026-12-25T11:56:40Z"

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
    description: "A multi-agent reinforcement learning algorithm that coordinates heavy goods vehicles in capacity-constrained hydrogen corridors by incorporating station inventory recovery and marginal credit assignment."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-25T11:56:40Z"
created_at: "2026-12-25T11:56:40Z"
---

# Inventory-Recovery-Aware Refueling Coordination of Fuel-Cell Heavy Goods Vehicles in Capacity-Constrained Hydrogen Corridors

**Authors**: Yiming Xu, Fulong Yao, Ruiyang He, Wentao Huang, Kecheng He, Maurizio Albano, Liana Mirela Cipcigan
**Date**: 2026-12-18
**Paper ID**: [openalex:2612.30491](https://arxiv.org/abs/2612.30491)

## Summary

This paper addresses the operational coordination of fuel-cell heavy goods vehicles in capacity-constrained hydrogen corridors by formulating the challenge as an event-driven multi-agent decision problem. The authors introduce Hydrogen Inventory-Recovery Marginal-credit Heterogeneous-Agent Proximal Policy Optimization (HIRM-HAPPO), which leverages truck responses to early bookings and assigns credit based on projected station pressure changes. Empirical evaluations demonstrate that HIRM-HAPPO successfully completes all fleet tasks while substantially reducing completion and queueing times compared to standard multi-agent baselines.

## Key Contributions

- Formulated early corridor operation as an event-driven multi-agent decision problem coupling vehicle routing, driver-hours compliance, finite station inventory, replenishment, capacity, and queueing.
- Proposed HIRM-HAPPO, integrating earlier booking responses and marginal credit assignment based on projected station pressure changes.
- Demonstrated complete task execution across 15 fleet tasks under varying hydrogen supply conditions, reducing mean fleet completion time by 37.8% and P95 queueing time by 69.5% relative to standard HAPPO.

## Key Concepts

- [[hirm-happo]]: A multi-agent reinforcement learning algorithm that coordinates heavy goods vehicles in capacity-constrained hydrogen corridors by incorporating station inventory recovery and marginal credit assignment.

## Archivist Review

Applied strict selection standards, approving the single core methodological concept (HIRM-HAPPO) while adhering to scarcity guidelines and avoiding routine datasets or open questions.

### Approved Concepts
- Hydrogen Inventory-Recovery Marginal-credit Heterogeneous-Agent Proximal Policy Optimization (HIRM-HAPPO): It is the core methodological novelty introduced to solve capacity-constrained hydrogen corridor coordination for fuel-cell heavy goods vehicles.

## Links

- [Abstract](https://arxiv.org/abs/2612.30491)
- [PDF](https://arxiv.org/pdf/2612.30491)

