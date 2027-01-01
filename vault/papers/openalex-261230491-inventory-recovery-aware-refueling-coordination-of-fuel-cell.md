---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Inventory-Recovery-Aware Refueling Coordination of Fuel-Cell Heavy Goods Vehicles in Capacity-Constrained Hydrogen Corridors"
description: "This paper addresses the operational challenge of early-stage hydrogen corridors for heavy goods vehicles by modeling refueling coordination as an event-driven multi-agent decision problem. The authors propose Hydrogen Inventory-Recovery Marginal-credit Heterogeneous-Agent Proximal Policy Optimization (HIRM-HAPPO), which assigns trucks credit based on their impact on projected station pressure. Empirical results show that HIRM-HAPPO significantly reduces fleet completion times and queueing delays compared to standard multi-agent reinforcement learning baselines, serving as an operational bridge for early freight deployment."
resource: "https://arxiv.org/abs/2612.30491"
tags:
  - "reinforcement-learning"
  - "multi-agent-reinforcement-learning"
  - "supply-chain-disruptions"
  - "resource-allocation"
  - "operations-research"
timestamp: "2027-01-01T13:22:35Z"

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
processed_at: "2027-01-01T13:22:35Z"
created_at: "2027-01-01T13:22:35Z"
---

# Inventory-Recovery-Aware Refueling Coordination of Fuel-Cell Heavy Goods Vehicles in Capacity-Constrained Hydrogen Corridors

**Authors**: Yiming Xu, Fulong Yao, Ruiyang He, Wentao Huang, Kecheng He, Maurizio Albano, Liana Mirela Cipcigan
**Date**: 2026-12-18
**Paper ID**: [openalex:2612.30491](https://arxiv.org/abs/2612.30491)

## Summary

This paper addresses the operational challenge of early-stage hydrogen corridors for heavy goods vehicles by modeling refueling coordination as an event-driven multi-agent decision problem. The authors propose Hydrogen Inventory-Recovery Marginal-credit Heterogeneous-Agent Proximal Policy Optimization (HIRM-HAPPO), which assigns trucks credit based on their impact on projected station pressure. Empirical results show that HIRM-HAPPO significantly reduces fleet completion times and queueing delays compared to standard multi-agent reinforcement learning baselines, serving as an operational bridge for early freight deployment.

## Key Contributions

- Formulated early hydrogen corridor operation as an event-driven multi-agent decision problem coupling vehicle routing, driver-hours compliance, finite station inventory, replenishment, refueling capacity, and queueing.
- Proposed Hydrogen Inventory-Recovery Marginal-credit Heterogeneous-Agent Proximal Policy Optimization (HIRM-HAPPO) to assign trucks credit for their impact on projected station pressure.
- Reduced mean fleet completion time by 37.8% and P95 cumulative queueing time by 69.5% relative to standard HAPPO without increasing refueling stops.
- Demonstrated that coordinated control enables matching high-capacity performance under lower supply levels (achieving parity at 250 kg/day/station versus 1000 kg/day/station for baseline).

## Limitations

Evaluated on a specific set of hydrogen supply conditions and fleet tasks; scalability to large-scale continental corridors requires further analysis.

## Archivist Review

The paper proposes a specialized multi-agent reinforcement learning method (HIRM-HAPPO) for hydrogen fuel-cell vehicle corridor coordination. While effective for this specific application in operations research, it represents a domain-specific combination of multi-agent reinforcement learning and inventory routing rather than a reusable core machine learning architectural primitive or foundational paradigm. Therefore, it has been rejected in accordance with our high bar for general reusability.

### Rejected Candidates
- [concept] Hydrogen Inventory-Recovery Marginal-credit Heterogeneous-Agent Proximal Policy Optimization (`hirm-happo`) - paper_local: This method is tightly specialized to hydrogen refueling and heavy goods vehicle corridor operations, making it too domain-specific and paper-local for permanent vault inclusion.

## Links

- [Abstract](https://arxiv.org/abs/2612.30491)
- [PDF](https://arxiv.org/pdf/2612.30491)

