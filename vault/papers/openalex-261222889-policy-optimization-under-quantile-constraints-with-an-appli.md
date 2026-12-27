---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Policy optimization under quantile constraints with an application to medical supply procurement for camps for forcibly displaced people"
description: "This paper addresses the challenging problem of optimizing medical supply procurement for forcibly displaced people's camps under long lead times and stochastic population dynamics. The authors propose a causal framework combining displacement and morbidity drivers with camp operations to forecast and optimize medical demand. By formulating policy optimization as minimizing ordered supplies subject to quantile constraints on potential untreated cases, the method provides rigorous uncertainty control. A gradient-based optimization methodology is developed and evaluated across four conflict-displacement scenarios involving 100 morbidities, outperforming current UNHCR protocols."
resource: "https://arxiv.org/abs/2612.22889"
tags:
  - "demand-forecasting"
  - "stochastic-demands"
  - "reinforcement-learning"
timestamp: "2026-12-27T11:35:32Z"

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
processed_at: "2026-12-27T11:35:32Z"
created_at: "2026-12-27T11:35:32Z"
---

# Policy optimization under quantile constraints with an application to medical supply procurement for camps for forcibly displaced people

**Authors**: Dan Cunha, Muhammad Hamid Zaman
**Date**: 2026-12-14
**Paper ID**: [openalex:2612.22889](https://arxiv.org/abs/2612.22889)

## Summary

This paper addresses the challenging problem of optimizing medical supply procurement for forcibly displaced people's camps under long lead times and stochastic population dynamics. The authors propose a causal framework combining displacement and morbidity drivers with camp operations to forecast and optimize medical demand. By formulating policy optimization as minimizing ordered supplies subject to quantile constraints on potential untreated cases, the method provides rigorous uncertainty control. A gradient-based optimization methodology is developed and evaluated across four conflict-displacement scenarios involving 100 morbidities, outperforming current UNHCR protocols.

## Key Contributions

- Developed a causal framework combining displacement, morbidity, and camp operational models for medical-demand forecasting and supply optimization under stochastic uncertainty.
- Formulated policy optimization as minimizing ordered medical supplies subject to a quantile constraint on potential untreated cases.
- Introduced a gradient-based methodology for scaling medical supply optimization to large numbers of potential morbidities under delayed delivery interventions.
- Demonstrated superiority over current UNHCR protocols across four conflict-displacement scenarios involving 100 morbidities.

## Limitations

The abstract mentions reliance on population-level monthly data and long lead times with delayed deliveries, but does not state specific algorithmic limitations.

## Archivist Review

Applied strict standards for the ML knowledge vault. The open question regarding operational constraints in medical procurement is domain-specific to humanitarian supply chains and lacks broader cross-cutting machine learning methodology impact.

### Rejected Candidates
- [open_question] Operational Constraints in Medical Procurement (`operational-constraints-medical-procurement`) - low_impact: This is a domain-specific extension request for humanitarian supply chain logistics rather than a foundational ML research bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2612.22889)
- [PDF](https://arxiv.org/pdf/2612.22889)

