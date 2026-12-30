---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Agentic Program Discovery with Local LLMs for Intermittent Spare-Part Demand Forecasting"
description: "This paper investigates whether a local LLM agent can autonomously discover forecasting rules for intermittent spare-part demand, where most items record zero demand in most periods. Evaluated on three real-world automotive and aircraft spare-part collections, the agent produces short, interpretable programs that compete effectively with classical smoothing, state-space models, Tweedie Gaussian processes, and neural forecasters while requiring lower computational overhead. Additionally, the authors uncover a fundamental evaluation flaw in standard item-by-item root scaled error metrics—where an unfitted median baseline outperforms all fitted models—and introduce two alternative aggregations to address it."
resource: "https://arxiv.org/abs/2612.43594"
tags:
  - "demand-forecasting"
  - "time-series"
  - "inventory-management"
timestamp: "2026-12-30T12:34:45Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Rafet Sifa"
  - literal: "Thiago Bell"
  - literal: "Tobias Deußer"
  - literal: "David Berghaus"
issued:
  date-parts:
    - [2026, 12, 27]

# Domain-specific custom fields
paper_id: "2612.43594"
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
processed_at: "2026-12-30T12:34:45Z"
created_at: "2026-12-30T12:34:45Z"
---

# Agentic Program Discovery with Local LLMs for Intermittent Spare-Part Demand Forecasting

**Authors**: Rafet Sifa, Thiago Bell, Tobias Deußer, David Berghaus
**Date**: 2026-12-27
**Paper ID**: [openalex:2612.43594](https://arxiv.org/abs/2612.43594)

## Summary

This paper investigates whether a local LLM agent can autonomously discover forecasting rules for intermittent spare-part demand, where most items record zero demand in most periods. Evaluated on three real-world automotive and aircraft spare-part collections, the agent produces short, interpretable programs that compete effectively with classical smoothing, state-space models, Tweedie Gaussian processes, and neural forecasters while requiring lower computational overhead. Additionally, the authors uncover a fundamental evaluation flaw in standard item-by-item root scaled error metrics—where an unfitted median baseline outperforms all fitted models—and introduce two alternative aggregations to address it.

## Key Contributions

- Demonstrates that local LLM agents can autonomously discover short, readable forecasting programs for intermittent spare-part demand.
- Shows that discovered programs are competitive with Croston-type smoothing, state-space models, Tweedie Gaussian processes, and global neural forecasters at lower computational cost.
- Identifies a systematic flaw in standard item-by-item root scaled error evaluation where a zero-parameter median baseline outperforms all fitted forecasters, and proposes two alternative aggregations to resolve it.

## Archivist Review

Applied strict selectivity standards. The paper's primary contribution (agentic program discovery using local LLMs for intermittent demand forecasting) is an interesting empirical application, but does not introduce a standalone reusable algorithmic concept distinct enough for the vault. The open question regarding downstream inventory outcomes is standard future work in demand forecasting rather than a sharp unresolved methodological bottleneck.

### Rejected Candidates
- [open_question] Inventory Outcome Evaluation (`inventory-outcome-evaluation`) - low_impact: Too broad and standard for demand forecasting and supply chain literature, lacking a sharp technical mechanism for vault inclusion.

## Links

- [Abstract](https://arxiv.org/abs/2612.43594)
- [PDF](https://arxiv.org/pdf/2612.43594)

