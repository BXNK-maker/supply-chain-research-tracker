---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A Fair OR–ML Framework for Resource Substitution in Large-Scale Networks"
description: "This paper presents a generic operations research and machine learning (OR-ML) framework to solve the resource substitution problem in large-scale logistics networks while incorporating fairness and decentralized scheduler preferences. The OR component models the minimization of network imbalances under fairness constraints, while the ML component leverages historical data to learn operational preferences and dynamically prune the decision space via top-kappa resource selection. Evaluated on the network of a major package delivery company, the framework reduces model size by 80% and execution time by 90% compared to state-of-the-art baselines while maintaining solution quality in a rolling-horizon setting."
resource: "https://arxiv.org/abs/2511.18269"
tags:
  - "operations-research"
  - "machine-learning"
  - "resource-allocation"
  - "logistics"
  - "supply-chain-disruptions"
timestamp: "2027-01-02T11:53:22Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Ved Mohan"
  - literal: "El Mehdi Er Raqabi"
  - literal: "Pascal Van Hentenryck"
issued:
  date-parts:
    - [2026, 12, 24]

# Domain-specific custom fields
paper_id: "2511.18269"
paper_source: "openalex"
architectures:
  []
concepts:
  - name: "fair-or-ml-framework-for-resource-substitution"
    description: "A generic framework combining operations research and machine learning to achieve fair, computationally efficient resource substitution in large-scale logistics networks."
datasets:
  []
open_questions:
  - name: "stochastic-uncertainty-and-distributed-resource-substitution"
    description: "Future research directions include incorporating stochastic demand and supply uncertainties into the optimization models, exploring adaptive online learning approaches to update ML models and dynamic parameters continuously, and developing distributed implementation strategies to further enhance scalability and operational flexibility in large-scale, real-time settings."
skill: "GeneralMLSkill"
processed_at: "2027-01-02T11:53:22Z"
created_at: "2027-01-02T11:53:22Z"
---

# A Fair OR–ML Framework for Resource Substitution in Large-Scale Networks

**Authors**: Ved Mohan, El Mehdi Er Raqabi, Pascal Van Hentenryck
**Date**: 2026-12-24
**Paper ID**: [openalex:2511.18269](https://arxiv.org/abs/2511.18269)

## Summary

This paper presents a generic operations research and machine learning (OR-ML) framework to solve the resource substitution problem in large-scale logistics networks while incorporating fairness and decentralized scheduler preferences. The OR component models the minimization of network imbalances under fairness constraints, while the ML component leverages historical data to learn operational preferences and dynamically prune the decision space via top-kappa resource selection. Evaluated on the network of a major package delivery company, the framework reduces model size by 80% and execution time by 90% compared to state-of-the-art baselines while maintaining solution quality in a rolling-horizon setting.

## Key Contributions

- Proposes an integrated OR-ML framework to model and solve the resource substitution problem in decentralized large-scale networks under fairness considerations.
- Employs machine learning to learn operational preferences and historical patterns, dynamically filtering top-kappa resources for each network arc to guide decision space exploration.
- Achieves an 80% reduction in model size and a 90% decrease in execution time compared to state-of-the-art methods on real-world package delivery network data while preserving solution quality.
- Demonstrates robust rolling-horizon deployment capability, sustaining high-quality, fair recommendations across successive planning periods.

## Limitations

The abstract does not explicitly state major theoretical or empirical limitations, though performance depends on historical data quality for learning operational preferences.

## Open Questions & Future Work

- [[stochastic-uncertainty-and-distributed-resource-substitution]]

## Key Concepts

- [[fair-or-ml-framework-for-resource-substitution]]: A generic framework combining operations research and machine learning to achieve fair, computationally efficient resource substitution in large-scale logistics networks.

## Archivist Review

Approved the central framework concept and its corresponding open research question on stochastic/distributed extensions, both of which already have matching canonical entries in the vault. No datasets were provided or warranted.

### Approved Concepts
- Fair OR-ML Framework for Resource Substitution: It introduces a novel integration of operations research and machine learning specifically designed to handle fair resource substitution and decentralized preferences in large-scale logistics networks.

### Approved Open Questions
- Stochastic and Distributed Resource Substitution: Extending the static deterministic resource substitution framework to handle stochastic uncertainty and distributed execution is critical for real-world applicability in dynamic logistics environments.

## Links

- [Abstract](https://arxiv.org/abs/2511.18269)
- [PDF](https://arxiv.org/pdf/2511.18269)

