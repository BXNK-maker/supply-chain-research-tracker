---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Policy optimization under quantile constraints with an application to medical supply procurement for camps for forcibly displaced people"
description: "This paper proposes a causal framework for medical supply forecasting and optimization in camps for forcibly displaced people, where orders have long lead times and high demand uncertainty. The methodology combines displacement and morbidity models with camp operations, identifying forecasted quantiles of untreated cases in a Markov setting. The optimization minimizes ordered supplies under strict quantile constraints using a gradient-based approach for scaling across numerous morbidities. Simulations across four conflict-displacement scenarios demonstrate the superiority of quantile-based constraints over UNHCR protocols."
resource: "https://arxiv.org/abs/2612.22889"
tags:
  - "demand-forecasting"
  - "stochastic-demands"
  - "control-theory"
timestamp: "2026-12-18T11:09:39Z"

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
processed_at: "2026-12-18T11:09:39Z"
created_at: "2026-12-18T11:09:39Z"
---

# Policy optimization under quantile constraints with an application to medical supply procurement for camps for forcibly displaced people

**Authors**: Dan Cunha, Muhammad Hamid Zaman
**Date**: 2026-12-14
**Paper ID**: [openalex:2612.22889](https://arxiv.org/abs/2612.22889)

## Summary

This paper proposes a causal framework for medical supply forecasting and optimization in camps for forcibly displaced people, where orders have long lead times and high demand uncertainty. The methodology combines displacement and morbidity models with camp operations, identifying forecasted quantiles of untreated cases in a Markov setting. The optimization minimizes ordered supplies under strict quantile constraints using a gradient-based approach for scaling across numerous morbidities. Simulations across four conflict-displacement scenarios demonstrate the superiority of quantile-based constraints over UNHCR protocols.

## Key Contributions

- Developed a causal framework combining displacement, morbidity, and camp medical operation models for demand forecasting and optimization under long lead times.
- Derived identification of forecasted quantiles of potential untreated cases within a Markov setting.
- Formulated an optimization problem to minimize ordered medical supplies subject to zero-quantile constraints on untreated cases under delayed-delivery shift interventions.
- Designed a gradient-based methodology to scale medical supply optimization to handle large numbers of potential morbidities.

## Archivist Review

The paper presents an important humanitarian application of policy optimization under quantile constraints and causal inference. However, the candidate open questions are domain-specific to humanitarian logistics and supply chain management rather than foundational machine learning research questions. No concepts or datasets met the rigorous criteria for permanent vault inclusion.

### Rejected Candidates
- [open_question] Individual-Level Data Collection for Displaced Populations (`individual-level-data-collection-displaced-populations`) - low_impact: This question is specific to humanitarian operations and data collection ethics rather than a broadly reusable machine learning or algorithmic bottleneck.
- [open_question] Operational Constraints in Medical Supply Optimization (`operational-constraints-medical-supply-optimization`) - low_impact: This focuses on domain-specific inventory management details (like medication expiration dates and storage) rather than a general algorithmic or modeling research question.

## Links

- [Abstract](https://arxiv.org/abs/2612.22889)
- [PDF](https://arxiv.org/pdf/2612.22889)

