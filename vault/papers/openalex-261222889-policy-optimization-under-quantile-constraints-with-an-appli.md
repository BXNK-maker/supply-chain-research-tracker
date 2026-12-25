---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Policy optimization under quantile constraints with an application to medical supply procurement for camps for forcibly displaced people"
description: "This paper develops a causal framework and gradient-based policy optimization method for medical supply procurement in camps for forcibly displaced people under stochastic displacement and morbidity drivers. The approach minimizes ordered supplies subject to quantile constraints on untreated cases, ensuring uncertainty control over long lead times and delayed delivery interventions. Evaluations across four conflict-displacement scenarios demonstrate the effectiveness of quantile-based constraints compared to standard protocols."
resource: "https://arxiv.org/abs/2612.22889"
tags:
  - "demand-forecasting"
  - "stochastic-demands"
  - "time-series"
timestamp: "2026-12-25T11:58:00Z"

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
processed_at: "2026-12-25T11:58:00Z"
created_at: "2026-12-25T11:58:00Z"
---

# Policy optimization under quantile constraints with an application to medical supply procurement for camps for forcibly displaced people

**Authors**: Dan Cunha, Muhammad Hamid Zaman
**Date**: 2026-12-14
**Paper ID**: [openalex:2612.22889](https://arxiv.org/abs/2612.22889)

## Summary

This paper develops a causal framework and gradient-based policy optimization method for medical supply procurement in camps for forcibly displaced people under stochastic displacement and morbidity drivers. The approach minimizes ordered supplies subject to quantile constraints on untreated cases, ensuring uncertainty control over long lead times and delayed delivery interventions. Evaluations across four conflict-displacement scenarios demonstrate the effectiveness of quantile-based constraints compared to standard protocols.

## Key Contributions

- Introduces a causal framework combining displacement and morbidity drivers with medical operations models for demand forecasting and inventory optimization under uncertainty.
- Formulates supply optimization to minimize medical orders subject to a zero-quantile constraint on potential untreated cases under delayed interventions.
- Develops a gradient-based methodology to scale optimization to large numbers of potential morbidities under stochastic displacement scenarios.

## Archivist Review

Applied strict filtering standards, rejecting the domain-specific open question regarding humanitarian logistics operational constraints as application-bound future work. No concepts or datasets met the bar for standalone vault notes.

### Rejected Candidates
- [open_question] Operational Constraints in Medical Procurement (`operational-constraints-medical-procurement`) - low_impact: Extending humanitarian logistics to include specific operational constraints like expiration dates represents application-specific future extensions rather than a foundational open research question for the ML vault.

## Links

- [Abstract](https://arxiv.org/abs/2612.22889)
- [PDF](https://arxiv.org/pdf/2612.22889)

