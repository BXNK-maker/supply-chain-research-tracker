---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "CEFIRA: Modular Correlation-Aware Ensemble for VNF Performance Forecasting in Computing Continuum"
description: "The paper introduces CEFIRA, a modular correlation-aware ensemble framework for VNF performance forecasting in computing continua. CEFIRA comprises three dedicated modules: a residual module for intra-VNF metric correlations, a topology-aware gated message-passing module that uses binary crash indicators to handle node failures, and a heterogeneous temporal forecasting module. Evaluated on containerized Service Function Chain (SFC) testbeds, CEFIRA achieves an average R2 of up to 0.98 and up to 22% error reduction on high-crash-rate VNFs."
resource: "https://arxiv.org/abs/2611.36441"
tags:
  - "time-series"
  - "demand-forecasting"
timestamp: "2026-12-05T14:00:27Z"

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
    description: "A modular correlation-aware ensemble framework for VNF resource demand and performance forecasting in computing continua."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-05T14:00:27Z"
created_at: "2026-12-05T14:00:27Z"
---

# CEFIRA: Modular Correlation-Aware Ensemble for VNF Performance Forecasting in Computing Continuum

**Authors**: Milad Rafiee, Andres Ocampo-Palacio, Amir Taherkordi, Özgü Alay
**Date**: 2026-11-26
**Paper ID**: [openalex:2611.36441](https://arxiv.org/abs/2611.36441)

## Summary

The paper introduces CEFIRA, a modular correlation-aware ensemble framework for VNF performance forecasting in computing continua. CEFIRA comprises three dedicated modules: a residual module for intra-VNF metric correlations, a topology-aware gated message-passing module that uses binary crash indicators to handle node failures, and a heterogeneous temporal forecasting module. Evaluated on containerized Service Function Chain (SFC) testbeds, CEFIRA achieves an average R2 of up to 0.98 and up to 22% error reduction on high-crash-rate VNFs.

## Key Contributions

- Proposed CEFIRA, a modular correlation-aware ensemble framework for VNF resource demand forecasting that jointly captures intra-VNF metric correlations, inter-VNF topological dependencies, and heterogeneous temporal dynamics.
- Introduced a topology-aware gated message-passing module that utilizes a binary crash indicator to suppress corrupted signals from crashing or recovering neighbors.
- Achieved an average R2 of up to 0.98 on containerized SFC testbeds across multiple topologies and configurations, with crash-aware gating yielding up to 22% error reductions on high-crash-rate VNFs.

## Key Concepts

- [[cefira]]: A modular correlation-aware ensemble framework for VNF resource demand and performance forecasting in computing continua.

## Archivist Review

We applied rigorous screening to approve only the overarching core framework (CEFIRA) while rejecting paper-local subcomponents like crash-aware gating. No standalone datasets or open questions met the high bar for vault inclusion.

### Approved Concepts
- CEFIRA: CEFIRA is the core modular correlation-aware ensemble framework introduced in the paper for VNF performance forecasting in computing continua.

### Rejected Candidates
- [concept] Crash-Aware Gating (`crash-aware-gating`) - subcomponent_of_broader_mechanism: Subcomponent of the broader CEFIRA architecture rather than a standalone general methodology.

## Links

- [Abstract](https://arxiv.org/abs/2611.36441)
- [PDF](https://arxiv.org/pdf/2611.36441)

