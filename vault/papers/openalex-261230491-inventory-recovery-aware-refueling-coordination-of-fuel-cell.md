---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Inventory-Recovery-Aware Refueling Coordination of Fuel-Cell Heavy Goods Vehicles in Capacity-Constrained Hydrogen Corridors"
description: "This paper investigates the operational coordination of fuel-cell heavy goods vehicles in capacity-constrained hydrogen corridors during early-stage deployment. The authors formulate the problem as an event-driven multi-agent decision process and introduce Hydrogen Inventory-Recovery Marginal-credit Heterogeneous-Agent Proximal Policy Optimization (HIRM-HAPPO), a novel algorithm that coordinates trucks by assigning credit based on projected station pressure changes. Evaluations across various supply conditions show that HIRM-HAPPO significantly reduces fleet completion times and queueing delays compared to baseline methods without requiring additional refueling stops."
resource: "https://arxiv.org/abs/2612.30491"
tags:
  - "reinforcement-learning"
  - "multi-agent-reinforcement-learning"
  - "vehicle-routing-problem"
  - "decarbonization"
timestamp: "2026-12-26T11:25:49Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Yiming Xu"
  - literal: "Fulong Yao"
  - literal: "Ruying He"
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
processed_at: "2026-12-26T11:25:49Z"
created_at: "2026-12-26T11:25:49Z"
---

# Inventory-Recovery-Aware Refueling Coordination of Fuel-Cell Heavy Goods Vehicles in Capacity-Constrained Hydrogen Corridors

**Authors**: Yiming Xu, Fulong Yao, Ruying He, Wentao Huang, Kecheng He, Maurizio Albano, Liana Mirela Cipcigan
**Date**: 2026-12-18
**Paper ID**: [openalex:2612.30491](https://arxiv.org/abs/2612.30491)

## Summary

This paper investigates the operational coordination of fuel-cell heavy goods vehicles in capacity-constrained hydrogen corridors during early-stage deployment. The authors formulate the problem as an event-driven multi-agent decision process and introduce Hydrogen Inventory-Recovery Marginal-credit Heterogeneous-Agent Proximal Policy Optimization (HIRM-HAPPO), a novel algorithm that coordinates trucks by assigning credit based on projected station pressure changes. Evaluations across various supply conditions show that HIRM-HAPPO significantly reduces fleet completion times and queueing delays compared to baseline methods without requiring additional refueling stops.

## Key Contributions

- Formulates early hydrogen corridor operation as an event-driven multi-agent decision problem coupling vehicle routing, driver-hours compliance, finite station inventory, and queueing.
- Proposes Hydrogen Inventory-Recovery Marginal-credit Heterogeneous-Agent Proximal Policy Optimization (HIRM-HAPPO) to coordinate refueling through marginal credit assignment on projected station pressure.
- Achieves a 37.8% reduction in mean fleet completion time and a 69.5% reduction in P95 cumulative queueing time compared to standard HAPPO without increasing refueling stops.

## Limitations

Future work could explore scaling to larger corridor networks with more heterogeneous vehicle fleets and stochastic demand variations.

## Archivist Review

Applied strict selectivity standards. HIRM-HAPPO already exists in the vault under the exact same slug, so it was rejected as a duplicate. No datasets or open questions met the bar for standalone vault notes.

### Rejected Candidates
- [concept] Hydrogen Inventory-Recovery Marginal-credit Heterogeneous-Agent Proximal Policy Optimization (HIRM-HAPPO) (`hirm-happo`) - duplicate_existing: HIRM-HAPPO is already present in the vault as hirm-happo (under HIRM-HAPPO).

## Links

- [Abstract](https://arxiv.org/abs/2612.30491)
- [PDF](https://arxiv.org/pdf/2612.30491)

