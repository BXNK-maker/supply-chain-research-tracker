---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A Constant-Factor Approximation for Economic Lot Scheduling"
description: "The economic lot scheduling problem asks how multiple commodities sharing a common machine should be produced to meet continuous demand while minimizing setup and inventory holding costs. This paper presents the first constant-factor approximation algorithm for the general problem relative to unrestricted dynamic policies, without relying on restrictive parametric assumptions. The approach relies on a novel convex relaxation capturing machine-time competition, paired with a priority-based scheduling rule and a polynomial-size policy description."
resource: "https://arxiv.org/abs/2611.38259"
tags:
  - "approximation-algorithms"
  - "stochastic-demands"
  - "demand-forecasting"
timestamp: "2026-12-03T04:36:29Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Danny Segev"
issued:
  date-parts:
    - [2026, 11, 27]

# Domain-specific custom fields
paper_id: "2611.38259"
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
processed_at: "2026-12-03T04:36:29Z"
created_at: "2026-12-03T04:36:29Z"
---

# A Constant-Factor Approximation for Economic Lot Scheduling

**Authors**: Danny Segev
**Date**: 2026-11-27
**Paper ID**: [openalex:2611.38259](https://arxiv.org/abs/2611.38259)

## Summary

The economic lot scheduling problem asks how multiple commodities sharing a common machine should be produced to meet continuous demand while minimizing setup and inventory holding costs. This paper presents the first constant-factor approximation algorithm for the general problem relative to unrestricted dynamic policies, without relying on restrictive parametric assumptions. The approach relies on a novel convex relaxation capturing machine-time competition, paired with a priority-based scheduling rule and a polynomial-size policy description.

## Key Contributions

- Proposes the first constant-factor approximation algorithm for the general economic lot scheduling problem without relying on parametric assumptions.
- Develops a novel convex relaxation capturing the inventory consequences of machine time competition.
- Combines the convex relaxation with a priority-based scheduling rule and a polynomial-size description to recover production decisions efficiently.

## Archivist Review

Strictly applied the high-selectivity standard. The concept is a specialized operations research technique rather than a broad ML primitive, and the open question is solved by the paper itself. Therefore, both candidates are rejected.

### Rejected Candidates
- [concept] Economic Lot Scheduling Convex Relaxation (`economic-lot-scheduling-convex-relaxation`) - not_reusable: This is a specialized convex relaxation technique tightly coupled to a single classical operations research problem, lacking broader general machine learning methodology reusability.
- [open_question] Constant-Factor Approximation for Economic Lot Scheduling (`constant-factor-approximation-economic-lot-scheduling`) - paper_local: The open question has been resolved by the paper itself rather than standing as an open research direction for future exploration.

## Links

- [Abstract](https://arxiv.org/abs/2611.38259)
- [PDF](https://arxiv.org/pdf/2611.38259)

