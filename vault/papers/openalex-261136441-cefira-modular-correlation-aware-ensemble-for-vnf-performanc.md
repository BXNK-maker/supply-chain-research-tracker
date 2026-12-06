---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "CEFIRA: Modular Correlation-Aware Ensemble for VNF Performance Forecasting in Computing Continuum"
description: "Accurate Virtual Network Function (VNF) performance forecasting is challenging due to complex inter-metric correlations, topological dependencies in Service Function Chains (SFCs), and failures. This paper proposes CEFIRA, a modular correlation-aware ensemble model that utilizes a residual module for intra-VNF metrics, a topology-aware gated message-passing module with binary crash indicators, and a heterogeneous temporal forecasting module. Evaluated on containerized SFC testbeds, CEFIRA achieves an average R2 of up to 0.98, with crash-aware gating yielding up to 22% error reduction on high-crash-rate VNFs."
resource: "https://arxiv.org/abs/2611.36441"
tags:
  - "time-series"
  - "demand-forecasting"
timestamp: "2026-12-06T14:12:45Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Milad Rafiee"
  - literal: "Andres Ocampo-Palacio"
  - literal: "Amir Taherkordi"
  - literal: "Özgü Alay"
issued:
  date-parts:
    - [2026, 11, 26]

# Domain-specific custom fields
paper_id: "2611.36441"
paper_source: "openalex"
architectures:
  []
concepts:
  - name: "cefira"
    description: "A modular correlation-aware ensemble model for VNF performance forecasting that jointly captures intra-VNF correlations, inter-VNF topological dependencies, and heterogeneous temporal dynamics under failure conditions."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-06T14:12:45Z"
created_at: "2026-12-06T14:12:45Z"
---

# CEFIRA: Modular Correlation-Aware Ensemble for VNF Performance Forecasting in Computing Continuum

**Authors**: Milad Rafiee, Andres Ocampo-Palacio, Amir Taherkordi, Özgü Alay
**Date**: 2026-11-26
**Paper ID**: [openalex:2611.36441](https://arxiv.org/abs/2611.36441)

## Summary

Accurate Virtual Network Function (VNF) performance forecasting is challenging due to complex inter-metric correlations, topological dependencies in Service Function Chains (SFCs), and failures. This paper proposes CEFIRA, a modular correlation-aware ensemble model that utilizes a residual module for intra-VNF metrics, a topology-aware gated message-passing module with binary crash indicators, and a heterogeneous temporal forecasting module. Evaluated on containerized SFC testbeds, CEFIRA achieves an average R2 of up to 0.98, with crash-aware gating yielding up to 22% error reduction on high-crash-rate VNFs.

## Key Contributions

- CEFIRA achieves an average R2 of up to 0.98 across containerized Service Function Chain (SFC) testbed configurations.
- Crash-aware gating achieves error reductions of up to 22% on high-crash-rate VNFs by suppressing corrupted signals from failing or recovering neighbors.
- Jointly models Intra-VNF performance metrics correlations, Inter-VNF topological dependencies, and heterogeneous temporal dynamics.

## Key Concepts

- [[cefira]]: A modular correlation-aware ensemble model for VNF performance forecasting that jointly captures intra-VNF correlations, inter-VNF topological dependencies, and heterogeneous temporal dynamics under failure conditions.

## Archivist Review

Approved CEFIRA as a distinctive modular framework for VNF forecasting and crash-aware message gating. Rejected the open question because evaluating downstream autoscaling is a routine application task rather than a foundational research bottleneck.

### Approved Concepts
- CEFIRA: CEFIRA is the central framework introduced in the paper, combining intra-VNF correlations, topology-aware message passing with crash-aware gating, and heterogeneous temporal forecasting for VNF performance prediction in service function chains.

### Rejected Candidates
- [open_question] End-to-End Proactive Autoscaling Evaluation (`proactive-autoscaling-end-to-end-evaluation`) - low_impact: This is a standard downstream integration task (using forecasts for autoscaling) rather than an explicit unresolved fundamental research question.

## Links

- [Abstract](https://arxiv.org/abs/2611.36441)
- [PDF](https://arxiv.org/pdf/2611.36441)

