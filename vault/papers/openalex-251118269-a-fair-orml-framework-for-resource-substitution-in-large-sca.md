---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A Fair OR–ML Framework for Resource Substitution in Large-Scale Networks"
description: "This paper introduces a generic OR-ML framework for solving the resource substitution problem in large-scale logistics networks under fairness and decentralized preference constraints. The framework integrates operations research models for network imbalance mitigation with machine learning models that learn historical substitution patterns, guide decision-space exploration, and dynamically filter resources. Evaluated on the network of a major package delivery company, the approach achieves an 80% model size reduction and a 90% decrease in execution time while preserving solution quality in a rolling-horizon setting."
resource: "https://arxiv.org/abs/2511.18269"
tags:
  - "operations-research"
  - "machine-learning"
  - "resource-allocation"
  - "logistics"
  - "supply-chain-disruptions"
timestamp: "2027-01-01T13:21:26Z"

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
    description: "A generic framework combining operations research and machine learning to enable fair resource substitution in large-scale logistics networks."
datasets:
  []
open_questions:
  - name: "stochastic-uncertainty-and-distributed-resource-substitution"
    description: "Future work includes incorporating stochastic demand and supply uncertainties, exploring adaptive online learning approaches, and developing distributed implementations to further enhance scalability and operational flexibility in large-scale, real-time settings."
skill: "GeneralMLSkill"
processed_at: "2027-01-01T13:21:26Z"
created_at: "2027-01-01T13:21:26Z"
---

# A Fair OR–ML Framework for Resource Substitution in Large-Scale Networks

**Authors**: Ved Mohan, El Mehdi Er Raqabi, Pascal Van Hentenryck
**Date**: 2026-12-24
**Paper ID**: [openalex:2511.18269](https://arxiv.org/abs/2511.18269)

## Summary

This paper introduces a generic OR-ML framework for solving the resource substitution problem in large-scale logistics networks under fairness and decentralized preference constraints. The framework integrates operations research models for network imbalance mitigation with machine learning models that learn historical substitution patterns, guide decision-space exploration, and dynamically filter resources. Evaluated on the network of a major package delivery company, the approach achieves an 80% model size reduction and a 90% decrease in execution time while preserving solution quality in a rolling-horizon setting.

## Key Contributions

- Proposes a generic operations research and machine learning (OR-ML) framework to address the resource substitution problem in large-scale logistics networks while accounting for fairness and decentralized preferences.
- The ML component learns historical substitution patterns and operational preferences to dynamically select the top-κ resources for each network arc, enhancing computational efficiency.
- Achieves an 80% reduction in model size and a 90% decrease in execution time compared to state-of-the-art methods while maintaining solution quality on a large-scale package delivery network.
- Demonstrates robust rolling-horizon deployment capability, continuously maintaining high-quality and fair recommendations over successive planning periods.

## Open Questions & Future Work

- [[stochastic-uncertainty-and-distributed-resource-substitution]]

## Key Concepts

- [[fair-or-ml-framework-for-resource-substitution]]: A generic framework combining operations research and machine learning to enable fair resource substitution in large-scale logistics networks.

## Archivist Review

The review strictly applied the scarcity and novelty standards. The core framework for fair OR-ML resource substitution was approved as a reusable paradigm, while the open question regarding stochastic uncertainty and real-time distributed implementation was accepted for addressing a clear methodological limitation in large-scale logistics networks.

### Approved Concepts
- Fair OR-ML Framework for Resource Substitution: Presents a novel integrated paradigm combining operations research and machine learning to address resource substitution and fairness in large-scale logistics networks.

### Approved Open Questions
- Stochastic Demand and Distributed Real-Time Implementation: Extending the static deterministic resource substitution framework to handle uncertainty and distributed real-time environments is crucial for practical deployment in volatile industrial logistics settings.

## Links

- [Abstract](https://arxiv.org/abs/2511.18269)
- [PDF](https://arxiv.org/pdf/2511.18269)

