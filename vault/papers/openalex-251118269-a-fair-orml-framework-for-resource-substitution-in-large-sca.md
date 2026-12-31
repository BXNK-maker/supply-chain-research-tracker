---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A Fair OR–ML Framework for Resource Substitution in Large-Scale Networks"
description: "This paper introduces a combined operations research and machine learning framework to address the resource substitution problem in large-scale logistics networks under fairness and decentralized constraints. The OR component optimizes resource allocations to minimize network imbalances, while the ML component learns historical patterns and operational preferences to filter top resources and accelerate decision-making. Evaluated on the network of a major package delivery company, the approach achieves an 80% reduction in model size and a 90% decrease in execution time compared to existing baselines. Furthermore, the framework operates effectively in rolling-horizon deployments, producing balanced and fair recommendations over successive planning periods."
resource: "https://arxiv.org/abs/2511.18269"
tags:
  - "operations-research"
  - "machine-learning"
  - "resource-allocation"
  - "logistics"
timestamp: "2026-12-31T12:50:42Z"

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
  []
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-31T12:50:42Z"
created_at: "2026-12-31T12:50:42Z"
---

# A Fair OR–ML Framework for Resource Substitution in Large-Scale Networks

**Authors**: Ved Mohan, El Mehdi Er Raqabi, Pascal Van Hentenryck
**Date**: 2026-12-24
**Paper ID**: [openalex:2511.18269](https://arxiv.org/abs/2511.18269)

## Summary

This paper introduces a combined operations research and machine learning framework to address the resource substitution problem in large-scale logistics networks under fairness and decentralized constraints. The OR component optimizes resource allocations to minimize network imbalances, while the ML component learns historical patterns and operational preferences to filter top resources and accelerate decision-making. Evaluated on the network of a major package delivery company, the approach achieves an 80% reduction in model size and a 90% decrease in execution time compared to existing baselines. Furthermore, the framework operates effectively in rolling-horizon deployments, producing balanced and fair recommendations over successive planning periods.

## Key Contributions

- Proposes a generic OR-ML framework for fair resource substitution in large-scale logistics networks, combining optimization models with machine learning to respect local preferences and fairness.
- Employs machine learning to learn historical substitution patterns and operational preferences, guiding intelligent exploration and dynamically selecting top-kappa resources for each network arc.
- Achieves an 80% reduction in model size and a 90% decrease in execution time compared to state-of-the-art methods while maintaining high solution quality.
- Demonstrates robust performance in a rolling-horizon setting on the network of a major package delivery company, providing fair recommendations over successive planning periods.

## Archivist Review

The paper presents a hybrid OR-ML framework for resource substitution in logistics networks. No distinct novel concepts or non-boilerplate open questions met the rigorous scarcity and reusability standards of the vault.

### Rejected Candidates
- [open_question] Stochastic and Distributed Resource Substitution (`stochastic-online-distributed-resource-substitution`) - not_reusable: The proposed question is standard boilerplate future work mentioning stochastic demand, online learning, and distributed implementations without identifying a distinct, specific technical bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2511.18269)
- [PDF](https://arxiv.org/pdf/2511.18269)

