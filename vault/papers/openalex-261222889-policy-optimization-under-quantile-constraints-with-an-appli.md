---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Policy optimization under quantile constraints with an application to medical supply procurement for camps for forcibly displaced people"
description: "This paper presents a causal framework and optimization methodology for medical supply procurement in camps for forcibly displaced people, where orders have long lead times and high uncertainty. The authors model displacement and morbidity drivers within a Markov setting and formulate a policy optimization problem minimizing supply volume under quantile constraints on potential untreated cases. A gradient-based method is developed to handle large numbers of potential morbidities, and simulations demonstrate the superiority of uncertainty-controlled quantile constraints over standard UNHCR protocols."
resource: "https://arxiv.org/abs/2612.22889"
tags:
  - "demand-forecasting"
  - "stochastic-demands"
  - "time-series"
timestamp: "2026-12-22T12:33:29Z"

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
processed_at: "2026-12-22T12:33:29Z"
created_at: "2026-12-22T12:33:29Z"
---

# Policy optimization under quantile constraints with an application to medical supply procurement for camps for forcibly displaced people

**Authors**: Dan Cunha, Muhammad Hamid Zaman
**Date**: 2026-12-14
**Paper ID**: [openalex:2612.22889](https://arxiv.org/abs/2612.22889)

## Summary

This paper presents a causal framework and optimization methodology for medical supply procurement in camps for forcibly displaced people, where orders have long lead times and high uncertainty. The authors model displacement and morbidity drivers within a Markov setting and formulate a policy optimization problem minimizing supply volume under quantile constraints on potential untreated cases. A gradient-based method is developed to handle large numbers of potential morbidities, and simulations demonstrate the superiority of uncertainty-controlled quantile constraints over standard UNHCR protocols.

## Key Contributions

- Proposed a causal framework combining displacement and morbidity drivers with camp medical operations to address medical-demand forecasting and optimization.
- Derived identification of forecasted quantiles of potential untreated cases within a Markov setting.
- Formulated an optimization problem to minimize ordered medical supplies under quantile constraints on untreated cases with recourse/shift interventions.
- Developed a gradient-based methodology to scale supply optimization for large numbers of potential morbidities, evaluated across four conflict-displacement scenarios.

## Archivist Review

Applied strict filtering standards to ensure only truly reusable, high-impact concepts and fundamental research questions enter the vault. The candidate open question was rejected as a domain-specific extension rather than a broad methodological bottleneck.

### Rejected Candidates
- [open_question] Operational Constraints in Medical Procurement (`operational-constraints-medical-procurement`) - low_impact: While relevant to humanitarian logistics, this question is specific to domain extensions of medical procurement constraints rather than a general methodological bottleneck in machine learning or optimization.

## Links

- [Abstract](https://arxiv.org/abs/2612.22889)
- [PDF](https://arxiv.org/pdf/2612.22889)

