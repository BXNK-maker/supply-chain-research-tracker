---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "The Organization of Reserve Capacity"
description: "This paper studies a game-theoretic model where organizations jointly choose reserve capacity and directed relationships to access others' reserves. The authors find that strict Nash equilibria naturally form a core-periphery structure, with core entities holding greater reserves and peripheral entities depending on external links. Furthermore, the analysis reveals counterintuitive comparative statics, such as higher ordinary returns increasing aggregate reserves despite heightened individual shortage exposure, and examines the implications for reserve subsidies under fixed versus adjustable network links."
resource: "https://arxiv.org/abs/2612.24960"
tags:
  - "game-theory"
  - "network-analysis"
timestamp: "2026-12-27T11:35:22Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Luiz Carpizo"
  - literal: "Timo Hiller"
issued:
  date-parts:
    - [2026, 12, 15]

# Domain-specific custom fields
paper_id: "2612.24960"
paper_source: "openalex"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  - name: "simultaneous-shocks-resource-contention"
    description: "Investigate how extending the model to incorporate simultaneous requests for reserve capacities by multiple shocked organizations, rather than assuming independent rare local events, alters the endogenous formation of core-periphery networks and systemic resilience."
skill: "GeneralMLSkill"
processed_at: "2026-12-27T11:35:22Z"
created_at: "2026-12-27T11:35:22Z"
---

# The Organization of Reserve Capacity

**Authors**: Luiz Carpizo, Timo Hiller
**Date**: 2026-12-15
**Paper ID**: [openalex:2612.24960](https://arxiv.org/abs/2612.24960)

## Summary

This paper studies a game-theoretic model where organizations jointly choose reserve capacity and directed relationships to access others' reserves. The authors find that strict Nash equilibria naturally form a core-periphery structure, with core entities holding greater reserves and peripheral entities depending on external links. Furthermore, the analysis reveals counterintuitive comparative statics, such as higher ordinary returns increasing aggregate reserves despite heightened individual shortage exposure, and examines the implications for reserve subsidies under fixed versus adjustable network links.

## Key Contributions

- Proposes a game-theoretic model of reserve capacity and directed access relationships among organizations.
- Demonstrates that every strict Nash equilibrium exhibits a core-periphery structure where core organizations hold more reserves and peripheral organizations rely on external access.
- Shows that in a weighted-star equilibrium, higher returns to ordinary activity can increase aggregate reserves while exposing individual organizations to shortages.
- Analyzes how endogenous link weight adjustments alter the optimal reserve subsidy compared to fixed network structures.

## Open Questions & Future Work

- [[simultaneous-shocks-resource-contention]]

## Archivist Review

Applied high selectivity: no new core ML concepts or datasets were warranted. The open question was reviewed but considered too domain-specific to game-theoretic network economics for permanent vault storage.

### Approved Open Questions
- Simultaneous Shocks and Resource Contention: Extending the framework to handle simultaneous multi-node shocks is crucial for applying these network formation models to high-stress scenarios like systemic financial contagion or widespread disaster events where resource contention becomes paramount.

### Rejected Candidates
- [open_question] Simultaneous Shocks and Resource Contention (`simultaneous-shocks-resource-contention`) - low_impact: The open question is well-formulated but pertains specifically to network game-theoretic models of reserve capacity rather than broad ML methodology or optimization architectures.

## Links

- [Abstract](https://arxiv.org/abs/2612.24960)
- [PDF](https://arxiv.org/pdf/2612.24960)

