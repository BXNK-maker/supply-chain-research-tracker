---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A hybrid quantum-classical neural network for learning to route"
description: "This paper investigates hybrid quantum-classical neural networks for learning routing heuristics, replacing parameter-heavy modules in attention-based models for the capacitated vehicle routing problem (CVRP) and its time-window variant (CVRPTW). Using four-qubit quantum neural networks (QNNs) as substitutes for encoder feed-forward modules and attention output projections, the authors demonstrate a parameter reduction of up to 56.6% with negligible degradation in solution quality (mean route length differences within 0.5%). However, the QNN bottlenecks do not systematically outperform width-matched classical controls, indicating that the approach serves as a viable compression strategy rather than demonstrating a quantum-specific advantage."
resource: "https://arxiv.org/abs/2609.00489"
tags:
  - "combinatorial-optimization"
  - "machine-learning"
  - "quantum-reinforcement-learning"
  - "nisq-systems"
timestamp: "2026-12-03T04:35:44Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Marcus Ritt"
  - literal: "Alexsandro Santos da Rosa Júnior"
  - literal: "Marcos Vinicius Reballo"
  - literal: "Cesar Augusto do Amaral"
  - literal: "Fernando Augusto Caletti de Barros"
issued:
  date-parts:
    - [2026, 11, 23]

# Domain-specific custom fields
paper_id: "2609.00489"
paper_source: "openalex"
architectures:
  []
concepts:
  - name: "hybrid-quantum-classical-neural-network-for-routing"
    description: "A hybrid quantum-classical neural network architecture that replaces parameter-heavy modules in attention-based routing models with small quantum neural networks."
datasets:
  []
open_questions:
  - name: "quantum-specific-advantages-routing"
    description: "Investigate whether quantum-specific properties—such as inductive bias, sample efficiency, or hardware execution—can provide a benefit unavailable to an equally compact classical component when scaling hybrid quantum-classical neural networks to larger routing problems."
skill: "GeneralMLSkill"
processed_at: "2026-12-03T04:35:44Z"
created_at: "2026-12-03T04:35:44Z"
---

# A hybrid quantum-classical neural network for learning to route

**Authors**: Marcus Ritt, Alexsandro Santos da Rosa Júnior, Marcos Vinicius Reballo, Cesar Augusto do Amaral, Fernando Augusto Caletti de Barros
**Date**: 2026-11-23
**Paper ID**: [openalex:2609.00489](https://arxiv.org/abs/2609.00489)

## Summary

This paper investigates hybrid quantum-classical neural networks for learning routing heuristics, replacing parameter-heavy modules in attention-based models for the capacitated vehicle routing problem (CVRP) and its time-window variant (CVRPTW). Using four-qubit quantum neural networks (QNNs) as substitutes for encoder feed-forward modules and attention output projections, the authors demonstrate a parameter reduction of up to 56.6% with negligible degradation in solution quality (mean route length differences within 0.5%). However, the QNN bottlenecks do not systematically outperform width-matched classical controls, indicating that the approach serves as a viable compression strategy rather than demonstrating a quantum-specific advantage.

## Key Contributions

- Evaluated four-qubit quantum neural networks as replacements for encoder feed-forward modules and attention output projections in attention-based vehicle routing models.
- Demonstrated that encoder feed-forward replacement reduces model parameters by 56.6% on CVRP and CVRPTW instances with 10 to 100 customers while maintaining mean route lengths within approximately 0.5% of classical counterparts.
- Found that replacing both encoder feed-forward and attention output projections increases parameter reduction to 63.2% but causes larger performance gaps on larger instances.
- Established that quantum neural network bottlenecks maintain competitive solution quality without exhibiting a systematic quantum advantage over width-matched classical bottlenecks.

## Limitations

The evaluated quantum neural networks do not systematically outperform classical controls, and replacing attention output projections leads to noticeable performance degradation on larger routing instances.

## Open Questions & Future Work

- [[quantum-specific-advantages-routing]]

## Key Concepts

- [[hybrid-quantum-classical-neural-network-for-routing]]: A hybrid quantum-classical neural network architecture that replaces parameter-heavy modules in attention-based routing models with small quantum neural networks.

## Archivist Review

Applied strict standards by approving only the primary hybrid architecture concept and the central open question regarding quantum advantage in routing. No datasets qualified for standalone vault notes, and all criteria regarding sparsity and non-duplication were strictly observed.

### Approved Concepts
- Hybrid Quantum-Classical Neural Network for Routing: Introduces a methodology for integrating small quantum neural networks into attention-based neural combinatorial optimization models to compress parameter counts while retaining solution quality.

### Approved Open Questions
- Quantum-Specific Advantages in Routing: Determining whether quantum neural networks offer genuine quantum-specific advantages over capacity-matched classical counterparts is crucial for justifying their use in resource-constrained machine learning architectures.

## Links

- [Abstract](https://arxiv.org/abs/2609.00489)
- [PDF](https://arxiv.org/pdf/2609.00489)

