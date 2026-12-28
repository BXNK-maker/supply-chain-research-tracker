---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Policy optimization under quantile constraints with an application to medical supply procurement for camps for forcibly displaced people"
description: "This paper introduces a causal policy optimization framework for medical supply procurement in camps for forcibly displaced people, where long lead times and high stochasticity in population dynamics and morbidity present severe operational challenges. The authors formulate demand forecasting and inventory optimization by bounding the quantile of potential untreated cases through a Markov setting and applying a delayed shift intervention. A gradient-based optimization methodology is developed and evaluated on 100 morbidities across four conflict-displacement scenarios, comparing favorably against current UNHCR protocols."
resource: "https://arxiv.org/abs/2612.22889"
tags:
  - "demand-forecasting"
  - "stochastic-demands"
  - "logistics"
timestamp: "2026-12-28T13:59:03Z"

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
processed_at: "2026-12-28T13:59:03Z"
created_at: "2026-12-28T13:59:03Z"
---

# Policy optimization under quantile constraints with an application to medical supply procurement for camps for forcibly displaced people

**Authors**: Dan Cunha, Muhammad Hamid Zaman
**Date**: 2026-12-14
**Paper ID**: [openalex:2612.22889](https://arxiv.org/abs/2612.22889)

## Summary

This paper introduces a causal policy optimization framework for medical supply procurement in camps for forcibly displaced people, where long lead times and high stochasticity in population dynamics and morbidity present severe operational challenges. The authors formulate demand forecasting and inventory optimization by bounding the quantile of potential untreated cases through a Markov setting and applying a delayed shift intervention. A gradient-based optimization methodology is developed and evaluated on 100 morbidities across four conflict-displacement scenarios, comparing favorably against current UNHCR protocols.

## Key Contributions

- Proposed a causal framework combining displacement, morbidity, and camp medical operations models for medical demand forecasting and optimization under stochastic arrivals and departures.
- Derived identification of forecasted quantiles of potential untreated cases within a Markov setting.
- Formulated medical supply optimization as minimizing ordered quantities subject to a zero-quantile constraint on potential untreated cases under a delayed shift intervention.
- Developed a gradient-based methodology to scale optimization to large numbers of potential morbidities, demonstrated on 100 morbidities across four conflict-displacement scenarios.

## Links

- [Abstract](https://arxiv.org/abs/2612.22889)
- [PDF](https://arxiv.org/pdf/2612.22889)

