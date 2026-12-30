---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A Fair OR–ML Framework for Resource Substitution in Large-Scale Networks"
description: "This paper introduces an Operations Research and Machine Learning (OR-ML) framework to solve the resource substitution problem in large-scale logistics networks while incorporating fairness and individual scheduler preferences. The OR component models network imbalance and fairness, while the ML component uses historical data to learn substitution patterns, guide exploration, and dynamically prune the search space by selecting top-kappa resources per arc. Applied to a major package delivery company's network, the framework achieves an 80% reduction in model size and a 90% decrease in execution time compared to state-of-the-art methods."
resource: "https://arxiv.org/abs/2511.18269"
tags:
  - "operations-research"
  - "logistics"
  - "resource-allocation"
  - "machine-learning"
timestamp: "2026-12-30T12:29:43Z"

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
  - name: "resource-substitution-problem"
    description: "An optimization problem aimed at determining the minimum number of resource substitutions from an initial assignment to minimize overall network imbalance."
datasets:
  []
open_questions:
  - name: "stochastic-uncertainty-online-learning-resource-substitution"
    description: "Future work should extend the current resource substitution and balancing framework by incorporating stochastic demand and supply uncertainties, exploring adaptive online learning approaches, and developing distributed implementations to further enhance scalability and operational flexibility in large-scale, real-time settings."
skill: "GeneralMLSkill"
processed_at: "2026-12-30T12:29:43Z"
created_at: "2026-12-30T12:29:43Z"
---

# A Fair OR–ML Framework for Resource Substitution in Large-Scale Networks

**Authors**: Ved Mohan, El Mehdi Er Raqabi, Pascal Van Hentenryck
**Date**: 2026-12-24
**Paper ID**: [openalex:2511.18269](https://arxiv.org/abs/2511.18269)

## Summary

This paper introduces an Operations Research and Machine Learning (OR-ML) framework to solve the resource substitution problem in large-scale logistics networks while incorporating fairness and individual scheduler preferences. The OR component models network imbalance and fairness, while the ML component uses historical data to learn substitution patterns, guide exploration, and dynamically prune the search space by selecting top-kappa resources per arc. Applied to a major package delivery company's network, the framework achieves an 80% reduction in model size and a 90% decrease in execution time compared to state-of-the-art methods.

## Key Contributions

- Proposed a generic Operations Research and Machine Learning (OR-ML) framework for fair resource substitution in large-scale logistics networks.
- Combined fairness constraints and individual scheduler preferences into the resource substitution optimization model.
- Leveraged machine learning on historical data to learn substitution patterns, guide decision space exploration, and dynamically select top-kappa resources per arc.
- Achieved an 80% reduction in model size and a 90% decrease in execution time compared to state-of-the-art methods while maintaining solution quality on a large package delivery network.

## Open Questions & Future Work

- [[stochastic-uncertainty-online-learning-resource-substitution]]

## Key Concepts

- [[resource-substitution-problem]]: An optimization problem aimed at determining the minimum number of resource substitutions from an initial assignment to minimize overall network imbalance.

## Archivist Review

Approved the core problem concept of resource substitution and the corresponding open question on stochastic uncertainty and online learning in logistics networks. No datasets met the naming and standalone reusability criteria.

### Approved Concepts
- Resource Substitution Problem: Core operational problem modeled and solved in the paper via an OR-ML framework for large-scale logistics networks.

### Approved Open Questions
- Stochastic Uncertainty and Online Learning: Extending the hybrid OR-ML framework to handle real-world uncertainty and distributed architectures is critical for real-time industrial deployment.

## Links

- [Abstract](https://arxiv.org/abs/2511.18269)
- [PDF](https://arxiv.org/pdf/2511.18269)

