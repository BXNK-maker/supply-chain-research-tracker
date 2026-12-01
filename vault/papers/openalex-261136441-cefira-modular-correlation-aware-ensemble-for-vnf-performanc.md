---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "CEFIRA: Modular Correlation-Aware Ensemble for VNF Performance Forecasting in Computing Continuum"
description: "Accurate VNF performance forecasting is challenging due to complex inter-metric correlations, topological dependencies, and real-world failures. This paper proposes CEFIRA, a modular correlation-aware ensemble framework that combines intra-VNF residual learning, topology-aware message passing with crash-aware gating, and heterogeneous temporal forecasting. Evaluated on containerized Service Function Chain testbeds, CEFIRA achieves an average R2 of up to 0.98, with crash-aware gating yielding error reductions of up to 22% on high-crash-rate VNFs."
resource: "https://arxiv.org/abs/2611.36441"
tags:
  - "time-series"
  - "demand-forecasting"
  - "machine-learning"
timestamp: "2026-12-01T23:25:19Z"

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
    description: "A modular correlation-aware ensemble model for Virtual Network Function performance and resource demand forecasting in computing continua."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-01T23:25:19Z"
created_at: "2026-12-01T23:25:19Z"
---

# CEFIRA: Modular Correlation-Aware Ensemble for VNF Performance Forecasting in Computing Continuum

**Authors**: Milad Rafiee, Andres Ocampo-Palacio, Amir Taherkordi, Özgü Alay
**Date**: 2026-11-26
**Paper ID**: [openalex:2611.36441](https://arxiv.org/abs/2611.36441)

## Summary

Accurate VNF performance forecasting is challenging due to complex inter-metric correlations, topological dependencies, and real-world failures. This paper proposes CEFIRA, a modular correlation-aware ensemble framework that combines intra-VNF residual learning, topology-aware message passing with crash-aware gating, and heterogeneous temporal forecasting. Evaluated on containerized Service Function Chain testbeds, CEFIRA achieves an average R2 of up to 0.98, with crash-aware gating yielding error reductions of up to 22% on high-crash-rate VNFs.

## Key Contributions

- Proposed CEFIRA, a modular correlation-aware ensemble model that jointly captures intra-VNF performance correlations, inter-VNF topological dependencies, and heterogeneous temporal dynamics.
- Designed a topology-aware gated message-passing module that utilizes a binary crash indicator to suppress corrupted signals from crashing or recovering neighbors.
- Evaluated on a containerized SFC testbed across two topologies under non-shared and shared-VNF configurations, achieving an average R2 of up to 0.98.
- Demonstrated that crash-aware gating achieves error reductions of up to 22% on high-crash-rate VNFs.

## Key Concepts

- [[cefira]]: A modular correlation-aware ensemble model for Virtual Network Function performance and resource demand forecasting in computing continua.

## Archivist Review

Approved CEFIRA as a distinctive concept for modular VNF performance forecasting with crash-aware message passing. The open question was rejected because evaluating downstream autoscaling loops is a routine applied integration step rather than an architectural or algorithmic blocker. No standalone dataset candidates were present.

### Approved Concepts
- CEFIRA: It introduces a modular correlation-aware ensemble framework for VNF performance forecasting that models intra-VNF correlations, inter-VNF topological dependencies, and crash-aware gating.

### Rejected Candidates
- [open_question] End-to-End Proactive Autoscaling Evaluation (`end-to-end-proactive-autoscaling-evaluation`) - low_impact: This open question is a standard pipeline integration study rather than a fundamental theoretical or methodological bottleneck in machine learning.

## Links

- [Abstract](https://arxiv.org/abs/2611.36441)
- [PDF](https://arxiv.org/pdf/2611.36441)

