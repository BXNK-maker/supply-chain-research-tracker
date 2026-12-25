---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Keeping the Core: Dynamic Fair and Stable Cost Sharing for Freight Forwarding"
description: "This paper introduces the Dynamic Stable and Fair Allocation Problem (DSFAP) to allocate costs fairly, stably, and consistently among independent logistics providers joining a freight-forwarding platform over time. The authors propose a two-stage rule—minimizing subsidies via a linear program followed by Shapley-value tie-breaking via a quadratic program—that guarantees coalitional stability without combinatorial coalition enumeration by leveraging factor graph inference on tradelane structures. Empirical evaluations on synthetic freight platforms with up to 1,280 providers demonstrate that the method achieves high stability with minimal closing subsidies (1-7% of total cost) and outperforms traditional sequential-Shapley, fairest-core, and online baseline methods."
resource: "https://arxiv.org/abs/2612.21596"
tags:
  - "cost-sharing"
  - "game-theory"
  - "network-analysis"
timestamp: "2026-12-25T11:54:18Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Shih-Fen Cheng"
  - literal: "Pang-Jin Tan"
  - literal: "Shih-Fen Cheng"
  - literal: "Pang-Jin Tan"
issued:
  date-parts:
    - [2026, 12, 14]

# Domain-specific custom fields
paper_id: "2612.21596"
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
processed_at: "2026-12-25T11:54:18Z"
created_at: "2026-12-25T11:54:18Z"
---

# Keeping the Core: Dynamic Fair and Stable Cost Sharing for Freight Forwarding

**Authors**: Shih-Fen Cheng, Pang-Jin Tan, Shih-Fen Cheng, Pang-Jin Tan
**Date**: 2026-12-14
**Paper ID**: [openalex:2612.21596](https://arxiv.org/abs/2612.21596)

## Summary

This paper introduces the Dynamic Stable and Fair Allocation Problem (DSFAP) to allocate costs fairly, stably, and consistently among independent logistics providers joining a freight-forwarding platform over time. The authors propose a two-stage rule—minimizing subsidies via a linear program followed by Shapley-value tie-breaking via a quadratic program—that guarantees coalitional stability without combinatorial coalition enumeration by leveraging factor graph inference on tradelane structures. Empirical evaluations on synthetic freight platforms with up to 1,280 providers demonstrate that the method achieves high stability with minimal closing subsidies (1-7% of total cost) and outperforms traditional sequential-Shapley, fairest-core, and online baseline methods.

## Key Contributions

- Formulated the Dynamic Stable and Fair Allocation Problem (DSFAP) to address fairness, stability, and consistency in dynamic freight forwarding cost sharing.
- Proposed a two-stage rule combining a linear program for total subsidy minimization and a quadratic program for Shapley value tie-breaking.
- Demonstrated scalable stability certification by framing coalition verification as inference on a tradelane factor graph.
- Showed on synthetic platforms up to 1,280 providers that the approach requires minimal closing subsidies (1-7%) while outperforming sequential-Shapley, fairest-core, cost-of-stability, and online marginal-cost baselines.

## Archivist Review

Applied strict filtering standards. The concept of dynamic stable and fair allocation is already represented in the vault by dynamic-stable-and-fair-allocation-problem. The open question candidate was rejected as a broad catch-all future work list. No new permanent vault notes are warranted.

### Rejected Candidates
- [open_question] Strategic and Structural Extensions in Dynamic Cost Sharing (`strategic-and-structural-extensions-in-dynamic-cost-sharing`) - generic: The proposed open question is a broad catch-all list of future work directions (departures, misreporting, false-name participation, and strategic arrival timing) rather than a tightly scoped, standalone technical bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2612.21596)
- [PDF](https://arxiv.org/pdf/2612.21596)

