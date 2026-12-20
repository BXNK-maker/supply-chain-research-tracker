---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Policy optimization under quantile constraints with an application to medical supply procurement for camps for forcibly displaced people"
description: "This paper addresses the complex problem of medical supply procurement for camps for forcibly displaced people by proposing a causal framework that combines displacement, morbidity, and camp operational models. The authors formulate demand forecasting and supply optimization under quantile constraints within a Markov setting, ensuring uncertainty control over potential untreated cases despite coarse, population-level monthly data. A gradient-based optimization methodology is developed and evaluated across multiple conflict-displacement scenarios involving 100 morbidities, outperforming current UNHCR protocols."
resource: "https://arxiv.org/abs/2612.22889"
tags:
  - "demand-forecasting"
  - "stochastic-demands"
  - "time-series"
timestamp: "2026-12-20T10:34:36Z"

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
  - name: "operational-constraints-medical-supply-optimization"
    description: "Future research should extend the medical supply optimization framework to incorporate additional operational constraints common in humanitarian logistics, such as stochastic delivery times affected by regional conflicts, storage space limitations, medication decay and expiration date tracking (e.g., first-expire-first-out protocols), pharmacy appointment capacity limits, procurement budgets, and varying degrees of medical importance across different drugs."
skill: "GeneralMLSkill"
processed_at: "2026-12-20T10:34:36Z"
created_at: "2026-12-20T10:34:36Z"
---

# Policy optimization under quantile constraints with an application to medical supply procurement for camps for forcibly displaced people

**Authors**: Dan Cunha, Muhammad Hamid Zaman
**Date**: 2026-12-14
**Paper ID**: [openalex:2612.22889](https://arxiv.org/abs/2612.22889)

## Summary

This paper addresses the complex problem of medical supply procurement for camps for forcibly displaced people by proposing a causal framework that combines displacement, morbidity, and camp operational models. The authors formulate demand forecasting and supply optimization under quantile constraints within a Markov setting, ensuring uncertainty control over potential untreated cases despite coarse, population-level monthly data. A gradient-based optimization methodology is developed and evaluated across multiple conflict-displacement scenarios involving 100 morbidities, outperforming current UNHCR protocols.

## Key Contributions

- Proposes a causal framework combining displacement and morbidity drivers with camp medical operations to address medical-demand forecasting and optimization under severe data constraints.
- Provides identification of forecasted quantiles of potential untreated cases within a Markov setting.
- Formulates medical supply optimization as minimizing ordered supplies subject to a zero-quantile constraint on potential untreated cases under shift interventions.
- Develops a gradient-based methodology to scale optimization for large numbers of potential morbidities and validates it across four conflict-displacement scenarios involving 100 morbidities.

## Open Questions & Future Work

- [[operational-constraints-medical-supply-optimization]]

## Archivist Review

Applied strict reusability and deduplication standards. The open question on operational constraints in medical supply optimization duplicates or closely mirrors existing humanitarian routing and logistics uncertainty questions in the vault. Therefore, no concepts or open questions were approved.

### Approved Open Questions

### Rejected Candidates
- [open_question] Operational Constraints in Medical Supply Optimization (`operational-constraints-medical-supply-optimization`) - duplicate_existing: Already covered by existing humanitarian supply chain and uncertainty-aware routing/scheduling questions in the vault.

## Links

- [Abstract](https://arxiv.org/abs/2612.22889)
- [PDF](https://arxiv.org/pdf/2612.22889)

