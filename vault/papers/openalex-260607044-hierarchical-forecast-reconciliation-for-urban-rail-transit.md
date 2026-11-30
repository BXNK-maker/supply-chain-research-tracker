---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Hierarchical forecast reconciliation for urban rail transit demand prediction under operational disruptions"
description: "This paper develops a hierarchical forecast reconciliation framework with a neural Fully Connected Reconciler (FCR) to predict passenger demand across origin-destination (OD) and station levels in urban rail transit systems. By mapping incoherent base forecasts to structurally coherent predictions, FCR enforces exact conservation constraints and improves accuracy across one-step, multi-step, and disruption forecasting settings. Benchmarked on smart-card data from the Copenhagen S-train system, the proposed approach outperforms classical and machine-learning reconciliation baselines under both regular and disrupted operating conditions."
resource: "https://arxiv.org/abs/2606.07044"
tags:
  - "time-series"
  - "demand-forecasting"
timestamp: "2026-11-30T16:31:48Z"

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
  []
datasets:
  []
open_questions:
  - name: "scalable-structurally-constrained-neural-reconciliation"
    description: "For larger networks, developing structurally constrained neural reconciler variants in which each reconciled OD flow depends only on its own base forecast together with the base forecasts for the corresponding origin outflow and destination inflow is proposed to reduce parameter growth from O(N^4) to O(N^2)."
skill: "GeneralMLSkill"
processed_at: "2026-11-30T16:31:48Z"
created_at: "2026-11-30T16:31:48Z"
---

# Hierarchical forecast reconciliation for urban rail transit demand prediction under operational disruptions

**Authors**: Dang Viet Anh Nguyen, Alma Fazlagic, Kristine Pryds Loft, Filipe Rodrigues
**Date**: 2026-11-24
**Paper ID**: [openalex:2606.07044](https://arxiv.org/abs/2606.07044)

## Summary

This paper develops a hierarchical forecast reconciliation framework with a neural Fully Connected Reconciler (FCR) to predict passenger demand across origin-destination (OD) and station levels in urban rail transit systems. By mapping incoherent base forecasts to structurally coherent predictions, FCR enforces exact conservation constraints and improves accuracy across one-step, multi-step, and disruption forecasting settings. Benchmarked on smart-card data from the Copenhagen S-train system, the proposed approach outperforms classical and machine-learning reconciliation baselines under both regular and disrupted operating conditions.

## Key Contributions

- Developed a hierarchical forecast reconciliation framework using a neural Fully Connected Reconciler (FCR) to map incoherent base forecasts to coherent station- and OD-level demand predictions with exact structural consistency.
- Demonstrated that FCR achieves the lowest one-step error across OD, station, and full-hierarchy levels compared to classical and machine-learning reconciliation methods on Copenhagen S-train smart-card data.
- Showed that under operational disruptions such as train delays and destination cancellations, FCR reduces OD MSE by 5-6%, outperforming traditional MinT-Sample variants.

## Limitations

Evaluated on a 12-station subnetwork of the Copenhagen S-train system; scalability to larger metropolitan transit networks requires further investigation.

## Open Questions & Future Work

- [[scalable-structurally-constrained-neural-reconciliation]]

## Archivist Review

All concepts and datasets were rejected as either paper-local implementation details or regional datasets. One open question addressing the complexity and scalability of neural reconciliation architectures for hierarchical transit demand was approved.

### Approved Open Questions
- Scalable Structurally Constrained Neural Reconciliation: Scaling hierarchical reconciliation to city-scale transit networks is critical for practical deployment, as quadratic parameter growth limits applicability to larger urban rail transit systems.

### Rejected Candidates
- [dataset] Copenhagen S-train system Rejsekort smart-card data (`copenhagen-s-train-system-rejsekort-smart-card-data`) - paper_local: Local transit network subnetwork dataset without broad general reuse across machine learning literature.

## Links

- [Abstract](https://arxiv.org/abs/2606.07044)
- [PDF](https://arxiv.org/pdf/2606.07044)

