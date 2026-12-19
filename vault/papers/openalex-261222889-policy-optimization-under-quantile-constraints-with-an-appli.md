---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Policy optimization under quantile constraints with an application to medical supply procurement for camps for forcibly displaced people"
description: "Optimizing medical supply procurement for camps for forcibly displaced people is challenging due to long lead times, stochastic drivers of displacement, and coarse population-level data. This paper develops a causal framework and gradient-based policy optimization methodology under quantile constraints to minimize ordered medical supplies while bounding untreated cases. Evaluated across simulation scenarios with 100 morbidities, the approach demonstrates significant improvements over current UNHCR protocols in uncertainty control and resource efficiency."
resource: "https://arxiv.org/abs/2612.22889"
tags:
  - "demand-forecasting"
  - "stochastic-demands"
  - "control-theory"
timestamp: "2026-12-19T10:35:52Z"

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
processed_at: "2026-12-19T10:35:52Z"
created_at: "2026-12-19T10:35:52Z"
---

# Policy optimization under quantile constraints with an application to medical supply procurement for camps for forcibly displaced people

**Authors**: Dan Cunha, Muhammad Hamid Zaman
**Date**: 2026-12-14
**Paper ID**: [openalex:2612.22889](https://arxiv.org/abs/2612.22889)

## Summary

Optimizing medical supply procurement for camps for forcibly displaced people is challenging due to long lead times, stochastic drivers of displacement, and coarse population-level data. This paper develops a causal framework and gradient-based policy optimization methodology under quantile constraints to minimize ordered medical supplies while bounding untreated cases. Evaluated across simulation scenarios with 100 morbidities, the approach demonstrates significant improvements over current UNHCR protocols in uncertainty control and resource efficiency.

## Key Contributions

- Proposes a causal framework for combining displacement and morbidity models to address medical-demand forecasting and supply optimization under long lead times.
- Provides identification of forecasted quantiles of potential untreated cases within a Markov setting.
- Formulates the medical supply optimization problem as minimizing ordered supplies subject to a zero-quantile constraint on potential untreated cases under delayed interventions.
- Develops a gradient-based methodology to scale optimization to large numbers of potential morbidities and demonstrates its efficacy on 100 morbidities across four conflict-displacement scenarios.

## Archivist Review

No major novel standalone architectural concepts or critical named benchmark datasets warranting vault notes were identified in this policy optimization paper.

## Links

- [Abstract](https://arxiv.org/abs/2612.22889)
- [PDF](https://arxiv.org/pdf/2612.22889)

