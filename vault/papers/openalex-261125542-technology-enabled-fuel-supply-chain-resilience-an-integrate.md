---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Technology-Enabled Fuel Supply Chain Resilience: An Integrated Information System for Real-Time Monitoring and Decision Support"
description: "This study evaluates and extends a transactional information system for fuel logistics to improve data reliability, monitoring, and decision support. By comparing a reconstructed baseline (R0) against a revised SQL Server implementation (R1) across twelve scenarios using synthetic transactions and public US energy data, the authors demonstrate significant reductions in data integration defect rates. Furthermore, the work distinguishes experimentally measured information-system performance from simulated organizational outcomes, highlighting the value of traceable inventory records and automated recovery controls."
resource: "https://arxiv.org/abs/2611.25542"
tags:
  - "demand-forecasting"
  - "time-series"
timestamp: "2026-12-03T04:31:34Z"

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
processed_at: "2026-12-03T04:31:34Z"
created_at: "2026-12-03T04:31:34Z"
---

# Technology-Enabled Fuel Supply Chain Resilience: An Integrated Information System for Real-Time Monitoring and Decision Support

**Authors**: Mohamed Loutis, Esma Aimeur
**Date**: 2026-11-19
**Paper ID**: [openalex:2611.25542](https://arxiv.org/abs/2611.25542)

## Summary

This study evaluates and extends a transactional information system for fuel logistics to improve data reliability, monitoring, and decision support. By comparing a reconstructed baseline (R0) against a revised SQL Server implementation (R1) across twelve scenarios using synthetic transactions and public US energy data, the authors demonstrate significant reductions in data integration defect rates. Furthermore, the work distinguishes experimentally measured information-system performance from simulated organizational outcomes, highlighting the value of traceable inventory records and automated recovery controls.

## Key Contributions

- Evaluated and extended a transactional information system for fuel logistics, comparing a source-derived baseline (R0) with a revised SQL Server system (R1) across twelve scenarios.
- Demonstrated that the revised system (R1) decreased data integration defect rates from 2.90-3.46% down to 0.14-0.49% on comparable data feeds.
- Introduced stock-movement records, automated alerts, and recovery controls to support fuel supply chain resilience and early exception detection.

## Limitations

Demand forecasting methods did not significantly outperform the previous-year mean, and simulated organizational improvements in manual workload and replenishment delays depended on modelling assumptions rather than operational settings.

## Archivist Review

Strictly applied systems evaluation study on fuel supply chain information systems. The single candidate open question is too paper-local to justify a permanent vault entry.

### Rejected Candidates
- [open_question] Operational and User Evaluation (`operational-user-evaluation-fuel-is`) - paper_local: Paper-local operational evaluation question focused specifically on fuel information systems rather than a broadly reusable machine learning research bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2611.25542)
- [PDF](https://arxiv.org/pdf/2611.25542)

