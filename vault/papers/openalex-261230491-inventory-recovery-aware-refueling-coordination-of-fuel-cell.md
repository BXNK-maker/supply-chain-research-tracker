---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Inventory-Recovery-Aware Refueling Coordination of Fuel-Cell Heavy Goods Vehicles in Capacity-Constrained Hydrogen Corridors"
description: "This paper formulates the early operation of hydrogen corridors for fuel-cell heavy goods vehicles as an event-driven multi-agent decision problem that integrates vehicle routing, driver hours, finite station inventory, replenishment dynamics, and queueing. The authors propose Hydrogen Inventory-Recovery Marginal-credit Heterogeneous-Agent Proximal Policy Optimization (HIRM-HAPPO), an algorithm that enables trucks to respond to bookings and assigns credit based on decision impacts on projected station pressure. Evaluations across multiple hydrogen-supply conditions demonstrate that HIRM-HAPPO significantly reduces fleet completion time and queueing delays compared to standard multi-agent reinforcement learning baselines."
resource: "https://arxiv.org/abs/2612.30491"
tags:
  - "multi-agent-reinforcement-learning"
  - "logistics"
  - "vehicle-routing-problem"
timestamp: "2026-12-30T12:33:04Z"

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
processed_at: "2026-12-30T12:33:04Z"
created_at: "2026-12-30T12:33:04Z"
---

# Inventory-Recovery-Aware Refueling Coordination of Fuel-Cell Heavy Goods Vehicles in Capacity-Constrained Hydrogen Corridors

**Authors**: Yiming Xu, Fulong Yao, Ruiyang He, Wentao Huang, Kecheng He, Maurizio Albano, Liana Mirela Cipcigan
**Date**: 2026-12-18
**Paper ID**: [openalex:2612.30491](https://arxiv.org/abs/2612.30491)

## Summary

This paper formulates the early operation of hydrogen corridors for fuel-cell heavy goods vehicles as an event-driven multi-agent decision problem that integrates vehicle routing, driver hours, finite station inventory, replenishment dynamics, and queueing. The authors propose Hydrogen Inventory-Recovery Marginal-credit Heterogeneous-Agent Proximal Policy Optimization (HIRM-HAPPO), an algorithm that enables trucks to respond to bookings and assigns credit based on decision impacts on projected station pressure. Evaluations across multiple hydrogen-supply conditions demonstrate that HIRM-HAPPO significantly reduces fleet completion time and queueing delays compared to standard multi-agent reinforcement learning baselines.

## Key Contributions

- Formulates early corridor operation as an event-driven multi-agent decision problem coupling vehicle routing, driver-hours compliance, finite station inventory, time-varying hydrogen replenishment, and queueing.
- Proposes Hydrogen Inventory-Recovery Marginal-credit Heterogeneous-Agent Proximal Policy Optimization (HIRM-HAPPO), assigning each truck credit for changes to projected station pressure.
- Reduces mean fleet completion time by 37.8% and P95 cumulative queueing time by 69.5% relative to the standard HAPPO baseline across 15 fleet tasks without increasing refueling stops.

## Archivist Review

Applied strict selectivity filtering. HIRM-HAPPO was rejected as a paper-local application of MARL tailored specifically to hydrogen refueling logistics rather than a broadly reusable machine learning primitive. No datasets or open questions met the rigorous standard for vault inclusion.

### Rejected Candidates
- [concept] Hydrogen Inventory-Recovery Marginal-credit Heterogeneous-Agent Proximal Policy Optimization (HIRM-HAPPO) (`hirm-happo`) - paper_local: HIRM-HAPPO is a highly domain-specific, paper-local algorithm tailored to hydrogen truck corridor refueling and does not represent a general, widely reusable ML mechanism.

## Links

- [Abstract](https://arxiv.org/abs/2612.30491)
- [PDF](https://arxiv.org/pdf/2612.30491)

