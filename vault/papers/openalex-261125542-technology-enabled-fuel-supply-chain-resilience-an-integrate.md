---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Technology-Enabled Fuel Supply Chain Resilience: An Integrated Information System for Real-Time Monitoring and Decision Support"
description: "This study evaluates and extends a transactional information system for fuel supply chain logistics to enhance real-time monitoring and decision support. By comparing a source-derived baseline (R0) with a revised SQL Server system (R1) across twelve scenarios, the authors demonstrate significant reductions in integration defect rates alongside the introduction of stock-movement records, automated alerts, and recovery controls. While technical data integration and reporting accuracy improved, national weekly demand forecasting did not significantly outperform the previous-year baseline, and organizational benefits from simulations relied heavily on modelling assumptions."
resource: "https://arxiv.org/abs/2611.25542"
tags:
  - "demand-forecasting"
  - "time-series"
timestamp: "2026-11-30T16:27:25Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Mohamed Loutis"
  - literal: "Esma Aimeur"
issued:
  date-parts:
    - [2026, 11, 19]

# Domain-specific custom fields
paper_id: "2611.25542"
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
processed_at: "2026-11-30T16:27:25Z"
created_at: "2026-11-30T16:27:25Z"
---

# Technology-Enabled Fuel Supply Chain Resilience: An Integrated Information System for Real-Time Monitoring and Decision Support

**Authors**: Mohamed Loutis, Esma Aimeur
**Date**: 2026-11-19
**Paper ID**: [openalex:2611.25542](https://arxiv.org/abs/2611.25542)

## Summary

This study evaluates and extends a transactional information system for fuel supply chain logistics to enhance real-time monitoring and decision support. By comparing a source-derived baseline (R0) with a revised SQL Server system (R1) across twelve scenarios, the authors demonstrate significant reductions in integration defect rates alongside the introduction of stock-movement records, automated alerts, and recovery controls. While technical data integration and reporting accuracy improved, national weekly demand forecasting did not significantly outperform the previous-year baseline, and organizational benefits from simulations relied heavily on modelling assumptions.

## Key Contributions

- Evaluated and extended a transactional information system for fuel supply chain resilience across twelve evaluation scenarios using synthetic transactions and public US energy data.
- Demonstrated that the revised SQL Server system (R1) reduced integration defect rates from 2.90-3.46 percent (R0 baseline) to 0.14-0.49 percent.
- Introduced stock-movement records, automated alerts, and recovery controls into the fuel logistics architecture.
- Distinguished experimentally measured information-system performance improvements from simulated organizational outcomes in supply chain disruption scenarios.

## Limitations

Demand forecasting methods did not significantly outperform the previous-year mean, and simulated organizational improvements in manual workload and replenishment delays depended heavily on modelling assumptions rather than operational observations.

## Archivist Review

All candidate items were reviewed against vault standards. The single proposed open question represents routine application-level future work (deploying in operational settings and adding features) rather than a foundational or widely applicable ML research bottleneck. Therefore, no items were approved for the permanent vault.

### Rejected Candidates
- [open_question] Operational Evaluation and Automatic Measurements (`operational-user-evaluation-and-automatic-measurements`) - other: Boilerplate future work requesting operational deployment and feature extensions without addressing a core algorithmic bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2611.25542)
- [PDF](https://arxiv.org/pdf/2611.25542)

