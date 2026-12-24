---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Policy optimization under quantile constraints with an application to medical supply procurement for camps for forcibly displaced people"
description: "This paper proposes a causal framework and gradient-based optimization methodology for medical supply procurement in camps for forcibly displaced people, where orders must be placed months in advance amidst stochastic displacement and morbidity drivers. The authors formulate the procurement task as minimizing ordered supplies subject to quantile constraints on untreated cases under delayed shift interventions. Evaluated via simulations across 100 morbidities and four conflict scenarios, the approach demonstrates superior uncertainty control compared to existing UNHCR protocols."
resource: "https://arxiv.org/abs/2612.22889"
tags:
  - "demand-forecasting"
  - "stochastic-demands"
timestamp: "2026-12-24T12:10:53Z"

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
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-24T12:10:53Z"
created_at: "2026-12-24T12:10:53Z"
---

# Policy optimization under quantile constraints with an application to medical supply procurement for camps for forcibly displaced people

**Authors**: Dan Cunha, Muhammad Hamid Zaman
**Date**: 2026-12-14
**Paper ID**: [openalex:2612.22889](https://arxiv.org/abs/2612.22889)

## Summary

This paper proposes a causal framework and gradient-based optimization methodology for medical supply procurement in camps for forcibly displaced people, where orders must be placed months in advance amidst stochastic displacement and morbidity drivers. The authors formulate the procurement task as minimizing ordered supplies subject to quantile constraints on untreated cases under delayed shift interventions. Evaluated via simulations across 100 morbidities and four conflict scenarios, the approach demonstrates superior uncertainty control compared to existing UNHCR protocols.

## Key Contributions

- Developed a causal framework combining displacement, morbidity, and camp operational models to address medical demand forecasting and optimization under stochastic conflict and climate drivers.
- Formulated medical supply optimization as minimizing ordered supplies subject to a zero-quantile constraint on potential untreated cases under delayed-delivery interventions.
- Introduced a gradient-based methodology to scale optimization to handle large numbers of potential morbidities under delayed-delivery shift interventions.
- Demonstrated through simulation across 100 morbidities and four conflict-displacement scenarios that quantile-based constraints improve uncertainty control compared to current UNHCR protocols.

## Limitations

Evaluated on simulated scenarios; real-world deployment challenges regarding coarse population-level monthly data collection remain.

## Archivist Review

The paper addresses medical supply procurement for displaced people using causal framework and quantile constraints. The proposed open question is highly domain-specific to humanitarian logistics and does not represent a broadly reusable ML research bottleneck, so it was rejected to maintain vault standards.

### Rejected Candidates
- [open_question] Operational Constraints in Medical Procurement (`operational-constraints-medical-procurement`) - low_impact: The question focuses heavily on domain-specific logistical details of refugee camp medical supply chains rather than a broadly reusable machine learning or algorithmic research bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2612.22889)
- [PDF](https://arxiv.org/pdf/2612.22889)

