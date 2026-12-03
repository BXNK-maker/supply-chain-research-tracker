---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "CEFIRA: Modular Correlation-Aware Ensemble for VNF Performance Forecasting in Computing Continuum"
description: "Accurate VNF performance forecasting in cloud-native environments is challenging due to metric interdependencies, topological constraints, and node failures. This paper introduces CEFIRA, a modular ensemble model featuring a residual module for intra-VNF correlations, a topology-aware gated message-passing module with crash-aware gating, and a heterogeneous temporal forecasting module. Evaluated on a containerized SFC testbed, CEFIRA achieves an average R2 of up to 0.98 and significantly reduces forecasting error under high-crash-rate conditions."
resource: "https://arxiv.org/abs/2611.36441"
tags:
  - "time-series"
  - "demand-forecasting"
  - "machine-learning"
timestamp: "2026-12-03T04:35:38Z"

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
    description: "A modular correlation-aware ensemble model for VNF performance forecasting that jointly captures intra-VNF metric correlations, inter-VNF topological dependencies, and crash failures."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-03T04:35:38Z"
created_at: "2026-12-03T04:35:38Z"
---

# CEFIRA: Modular Correlation-Aware Ensemble for VNF Performance Forecasting in Computing Continuum

**Authors**: Milad Rafiee, Andres Ocampo-Palacio, Amir Taherkordi, Özgü Alay
**Date**: 2026-11-26
**Paper ID**: [openalex:2611.36441](https://arxiv.org/abs/2611.36441)

## Summary

Accurate VNF performance forecasting in cloud-native environments is challenging due to metric interdependencies, topological constraints, and node failures. This paper introduces CEFIRA, a modular ensemble model featuring a residual module for intra-VNF correlations, a topology-aware gated message-passing module with crash-aware gating, and a heterogeneous temporal forecasting module. Evaluated on a containerized SFC testbed, CEFIRA achieves an average R2 of up to 0.98 and significantly reduces forecasting error under high-crash-rate conditions.

## Key Contributions

- CEFIRA jointly models intra-VNF performance correlations, inter-VNF topological dependencies, and heterogeneous temporal dynamics for VNF resource demand forecasting.
- A topology-aware gated message-passing module incorporates a binary crash indicator to suppress corrupted signals from crashing or recovering neighbors in service function chains.
- Evaluated on a containerized SFC testbed across two topologies under non-shared and shared-VNF configurations, achieving an average R2 of up to 0.98.
- Crash-aware gating achieves error reductions of up to 22% on high-crash-rate VNFs compared to standard message-passing approaches.

## Key Concepts

- [[cefira]]: A modular correlation-aware ensemble model for VNF performance forecasting that jointly captures intra-VNF metric correlations, inter-VNF topological dependencies, and crash failures.

## Archivist Review

The CEFIRA concept is approved as a domain-specific modular ensemble for cloud-native VNF performance forecasting. The open question regarding proactive autoscaling integration is rejected as standard downstream application future work.

### Approved Concepts
- CEFIRA: It introduces a modular correlation-aware ensemble architecture specifically designed for VNF performance forecasting in service function chains, handling topology, intra-VNF metrics, and crash failures.

### Rejected Candidates
- [open_question] Proactive Autoscaling System Integration (`proactive-autoscaling-integration`) - not_novel: Boilerplate future work suggesting the integration of model forecasts into downstream resource management systems.

## Links

- [Abstract](https://arxiv.org/abs/2611.36441)
- [PDF](https://arxiv.org/pdf/2611.36441)

