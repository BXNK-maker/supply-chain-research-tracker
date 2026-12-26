---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Policy optimization under quantile constraints with an application to medical supply procurement for camps for forcibly displaced people"
description: "This paper addresses medical supply procurement and demand forecasting for camps of forcibly displaced people facing long lead times and high stochasticity in population flows. The authors propose a causal framework combining displacement, morbidity, and operational models to identify forecasted quantiles of untreated cases within a Markov setting. They formulate a policy optimization problem to minimize medical supplies under quantile constraints and develop a gradient-based methodology to handle large-scale morbidities. Evaluations across four conflict-displacement scenarios demonstrate the effectiveness of uncertainty control using quantile constraints compared to current UNHCR protocols."
resource: "https://arxiv.org/abs/2612.22889"
tags:
  - "demand-forecasting"
  - "stochastic-demands"
  - "time-series"
timestamp: "2026-12-26T11:28:29Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Dan Cunha"
  - literal: "Muhammad Hamid Zaman"
issued:
  date-parts:
    - [2026, 12, 14]

# Domain-specific custom fields
paper_id: "2612.22889"
paper_source: "openalex"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  - name: "extending-supply-chain-constraints-humanitarian-logistics"
    description: "Future work should extend the proposed causal policy optimization framework to incorporate storage space limitations, stochastic delivery times and route disruptions from regional conflicts, medication decay and expiration date distributions (such as first-expire first-out protocols), pharmacy appointment capacity limits, and procurement budgets paired with varying medical importance weights across different drugs."
skill: "GeneralMLSkill"
processed_at: "2026-12-26T11:28:29Z"
created_at: "2026-12-26T11:28:29Z"
---

# Policy optimization under quantile constraints with an application to medical supply procurement for camps for forcibly displaced people

**Authors**: Dan Cunha, Muhammad Hamid Zaman
**Date**: 2026-12-14
**Paper ID**: [openalex:2612.22889](https://arxiv.org/abs/2612.22889)

## Summary

This paper addresses medical supply procurement and demand forecasting for camps of forcibly displaced people facing long lead times and high stochasticity in population flows. The authors propose a causal framework combining displacement, morbidity, and operational models to identify forecasted quantiles of untreated cases within a Markov setting. They formulate a policy optimization problem to minimize medical supplies under quantile constraints and develop a gradient-based methodology to handle large-scale morbidities. Evaluations across four conflict-displacement scenarios demonstrate the effectiveness of uncertainty control using quantile constraints compared to current UNHCR protocols.

## Key Contributions

- Introduced a causal framework combining displacement and morbidity drivers with medical operations for demand forecasting and inventory optimization.
- Formulated policy optimization to minimize medical orders under quantile constraints guaranteeing zero untreated cases under future delivery interventions.
- Developed a gradient-based methodology to scale optimization for large numbers of potential morbidities under stochastic conflict and climate scenarios.

## Limitations

None explicitly stated in the abstract.

## Open Questions & Future Work

- [[extending-supply-chain-constraints-humanitarian-logistics]]

## Archivist Review

Applied strict selection criteria, approving no concepts since none represent generalizable machine learning mechanisms or structural paradigms. The open question was evaluated and rejected for being an application-specific domain extension rather than a broad machine learning or optimization bottleneck.

### Approved Open Questions

### Rejected Candidates
- [open_question] Extending Humanitarian Supply Chain Constraints (`extending-supply-chain-constraints-humanitarian-logistics`) - low_impact: The open question requests extensions into operational storage, shelf-life, and budgeting constraints which are largely application-specific domain extensions rather than a broad methodological bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2612.22889)
- [PDF](https://arxiv.org/pdf/2612.22889)

