---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Hierarchical forecast reconciliation for urban rail transit demand prediction under operational disruptions"
description: "This paper introduces a hierarchical forecast reconciliation framework using a neural Fully Connected Reconciler (FCR) to ensure exact structural consistency between station-level and origin-destination (OD) demand predictions in urban rail transit systems. Evaluated on a Copenhagen S-train subnetwork dataset under both regular and disrupted conditions, FCR outperforms classical and machine-learning reconciliation methods such as MinT variants. The framework successfully maintains structural coherence and reduces OD forecasting error during train delays and cancellations."
resource: "https://arxiv.org/abs/2606.07044"
tags:
  - "demand-forecasting"
  - "time-series"
  - "machine-learning"
timestamp: "2026-12-05T14:01:21Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Dang Viet Anh Nguyen"
  - literal: "Alma Fazlagic"
  - literal: "Kristine Pryds Loft"
  - literal: "Filipe Rodrigues"
issued:
  date-parts:
    - [2026, 11, 24]

# Domain-specific custom fields
paper_id: "2606.07044"
paper_source: "openalex"
architectures:
  []
concepts:
  - name: "fully-connected-reconciler"
    description: "A neural reconciliation architecture that maps incoherent base forecasts to structurally coherent hierarchical predictions by construction."
datasets:
  []
open_questions:
  - name: "scalable-structural-reconciliation-architecture"
    description: "Extending the fully connected reconciler architecture to scale efficiently to substantially larger rail networks by reducing parameter growth from O(N^4) to O(N^2) through structurally constrained variants remains an important direction for future work."
skill: "GeneralMLSkill"
processed_at: "2026-12-05T14:01:21Z"
created_at: "2026-12-05T14:01:21Z"
---

# Hierarchical forecast reconciliation for urban rail transit demand prediction under operational disruptions

**Authors**: Dang Viet Anh Nguyen, Alma Fazlagic, Kristine Pryds Loft, Filipe Rodrigues
**Date**: 2026-11-24
**Paper ID**: [openalex:2606.07044](https://arxiv.org/abs/2606.07044)

## Summary

This paper introduces a hierarchical forecast reconciliation framework using a neural Fully Connected Reconciler (FCR) to ensure exact structural consistency between station-level and origin-destination (OD) demand predictions in urban rail transit systems. Evaluated on a Copenhagen S-train subnetwork dataset under both regular and disrupted conditions, FCR outperforms classical and machine-learning reconciliation methods such as MinT variants. The framework successfully maintains structural coherence and reduces OD forecasting error during train delays and cancellations.

## Key Contributions

- Develops a neural Fully Connected Reconciler (FCR) that maps incoherent base forecasts to structurally coherent hierarchical predictions by construction.
- Demonstrates that FCR achieves lower one-step error than classical and machine-learning-based MinT variants at OD, station, and full-hierarchy levels.
- Shows that FCR reduces origin-destination Mean Squared Error by 5-6% under train delays and destination-side cancellations.

## Limitations

Study is evaluated on a single 12-station subnetwork of the Copenhagen S-train system.

## Open Questions & Future Work

- [[scalable-structural-reconciliation-architecture]]

## Key Concepts

- [[fully-connected-reconciler]]: A neural reconciliation architecture that maps incoherent base forecasts to structurally coherent hierarchical predictions by construction.

## Archivist Review

Applied strict selectivity standards: approved the core neural reconciliation architecture as a reusable concept and retained the explicit scaling bottleneck as an open question. No datasets met the criteria for standalone architectural importance or general cross-paper reuse beyond this specific regional evaluation.

### Approved Concepts
- Fully Connected Reconciler: Serves as the core neural framework for enforcing structural coherence across hierarchical transit demand levels.

### Approved Open Questions
- Scalable Structural Reconciliation Architectures: Parameter scaling is a critical bottleneck for deploying hierarchical forecast reconciliation in large-scale metropolitan transit systems with dozens or hundreds of stations.

## Links

- [Abstract](https://arxiv.org/abs/2606.07044)
- [PDF](https://arxiv.org/pdf/2606.07044)

