---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Inventory-Recovery-Aware Refueling Coordination of Fuel-Cell Heavy Goods Vehicles in Capacity-Constrained Hydrogen Corridors"
description: "This paper investigates early-stage hydrogen corridor operations for fuel-cell heavy goods vehicles under capacity and inventory constraints. The authors formulate the operational problem as an event-driven multi-agent decision framework and propose Hydrogen Inventory-Recovery Marginal-credit Heterogeneous-Agent Proximal Policy Optimization (HIRM-HAPPO). Experimental results show that HIRM-HAPPO substantially outperforms standard HAPPO in reducing fleet completion time and queueing delays across various hydrogen-supply conditions."
resource: "https://arxiv.org/abs/2612.30491"
tags:
  - "multi-agent-reinforcement-learning"
  - "routing-solver"
  - "last-mile-delivery"
  - "decarbonization"
timestamp: "2026-12-22T12:28:12Z"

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
    description: "A multi-agent reinforcement learning algorithm that coordinates heavy goods vehicle refueling by assigning credit based on projected station pressure changes."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-22T12:28:12Z"
created_at: "2026-12-22T12:28:12Z"
---

# Inventory-Recovery-Aware Refueling Coordination of Fuel-Cell Heavy Goods Vehicles in Capacity-Constrained Hydrogen Corridors

**Authors**: Yiming Xu, Fulong Yao, Ruiyang He, Wentao Huang, Kecheng He, Maurizio Albano, Liana Mirela Cipcigan
**Date**: 2026-12-18
**Paper ID**: [openalex:2612.30491](https://arxiv.org/abs/2612.30491)

## Summary

This paper investigates early-stage hydrogen corridor operations for fuel-cell heavy goods vehicles under capacity and inventory constraints. The authors formulate the operational problem as an event-driven multi-agent decision framework and propose Hydrogen Inventory-Recovery Marginal-credit Heterogeneous-Agent Proximal Policy Optimization (HIRM-HAPPO). Experimental results show that HIRM-HAPPO substantially outperforms standard HAPPO in reducing fleet completion time and queueing delays across various hydrogen-supply conditions.

## Key Contributions

- Formulated early hydrogen corridor operation as an event-driven multi-agent decision problem coupling vehicle routing, driver hours, finite station inventory, replenishment, and queueing.
- Proposed Hydrogen Inventory-Recovery Marginal-credit Heterogeneous-Agent Proximal Policy Optimization (HIRM-HAPPO) for inventory-aware multi-agent refueling coordination.
- Demonstrated a 37.8% reduction in mean fleet completion time and a 69.5% reduction in P95 cumulative queueing time compared to standard HAPPO without increasing refueling stops.

## Limitations

Evaluated on specific simulated hydrogen-supply conditions and corridor capacities.

## Key Concepts

- [[hirm-happo]]: A multi-agent reinforcement learning algorithm that coordinates heavy goods vehicle refueling by assigning credit based on projected station pressure changes.

## Archivist Review

Approved the core algorithmic concept HIRM-HAPPO as a specialized multi-agent credit assignment method for resource-constrained refueling and routing. No other concepts or open questions met the rigorous thresholds for permanent vault inclusion.

### Approved Concepts
- Hydrogen Inventory-Recovery Marginal-credit Heterogeneous-Agent Proximal Policy Optimization (HIRM-HAPPO): It is the core methodological novelty of the paper, introducing marginal credit assignment based on station pressure changes for multi-agent refueling coordination.

## Links

- [Abstract](https://arxiv.org/abs/2612.30491)
- [PDF](https://arxiv.org/pdf/2612.30491)

