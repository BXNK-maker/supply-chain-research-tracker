---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Keeping the Core: Dynamic Fair and Stable Cost Sharing for Freight Forwarding"
description: "This paper introduces the Dynamic Stable and Fair Allocation Problem (DSFAP) for logistics platforms where independent providers pool shipments over shared tradelanes. The authors propose a two-stage computational rule using linear and quadratic programming, backed by tradelane factor graph inference, to achieve fair, stable, and consistent cost-sharing dynamically as providers join. Experiments on synthetic freight platforms with up to 1,280 providers show that the method runs efficiently, requires minimal subsidies (1-7%), and outperforms existing baseline rules."
resource: "https://arxiv.org/abs/2612.21596"
tags:
  - "combinatorial-optimization"
  - "game-theory"
  - "cost-sharing"
  - "dynamic-pricing"
timestamp: "2026-12-17T11:23:29Z"

# CSL-compatible fields (Retained as custom)
author:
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
  - name: "dynamic-stable-and-fair-allocation-problem"
    description: "A dynamic cost-sharing framework where providers pay their Shapley cost minus the smallest non-negative subsidy required to restore stability and consistency."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-17T11:23:29Z"
created_at: "2026-12-17T11:23:29Z"
---

# Keeping the Core: Dynamic Fair and Stable Cost Sharing for Freight Forwarding

**Authors**: Shih-Fen Cheng, Pang-Jin Tan
**Date**: 2026-12-14
**Paper ID**: [openalex:2612.21596](https://arxiv.org/abs/2612.21596)

## Summary

This paper introduces the Dynamic Stable and Fair Allocation Problem (DSFAP) for logistics platforms where independent providers pool shipments over shared tradelanes. The authors propose a two-stage computational rule using linear and quadratic programming, backed by tradelane factor graph inference, to achieve fair, stable, and consistent cost-sharing dynamically as providers join. Experiments on synthetic freight platforms with up to 1,280 providers show that the method runs efficiently, requires minimal subsidies (1-7%), and outperforms existing baseline rules.

## Key Contributions

- Formulated the Dynamic Stable and Fair Allocation Problem (DSFAP) to ensure fairness, stability, and consistency in dynamic graphical cost-sharing games.
- Developed a two-stage rule combining a linear program for subsidy minimization and a quadratic program for Shapley value tie-breaking.
- Leveraged tradelane factor graphs to verify stability without enumerating coalitions, enabling scalable computation in seconds to minutes for up to 1,280 providers.
- Demonstrated via synthetic freight platforms that the proposed method requires small average subsidies (1-7% of total cost) while outperforming sequential-Shapley, fairest-core, cost-of-stability, and online marginal-cost baselines.

## Limitations

Computation time scales with graph width and can take up to 20 to 33 minutes for larger or densely connected tradelane configurations.

## Key Concepts

- [[dynamic-stable-and-fair-allocation-problem]]: A dynamic cost-sharing framework where providers pay their Shapley cost minus the smallest non-negative subsidy required to restore stability and consistency.

## Archivist Review

Approved the central problem formulation (DSFAP) as it defines a novel and reusable multi-agent game-theoretic cost-sharing framework. No other concepts or open questions met the rigorous standard for standalone vault notes.

### Approved Concepts
- Dynamic Stable and Fair Allocation Problem (DSFAP): Core problem formulation central to achieving dynamic fairness, stability, and consistency in graphical freight-forwarding cost games.

## Links

- [Abstract](https://arxiv.org/abs/2612.21596)
- [PDF](https://arxiv.org/pdf/2612.21596)

