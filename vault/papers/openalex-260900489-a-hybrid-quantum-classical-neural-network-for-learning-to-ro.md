---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A hybrid quantum-classical neural network for learning to route"
description: "This paper investigates hybrid quantum-classical neural networks for learning routing heuristics, specifically replacing parameter-heavy modules in attention-based routing models for the capacitated vehicle routing problem (CVRP) and its time-window variant (CVRPTW). The authors evaluate four-qubit quantum neural networks as replacements for encoder feed-forward modules and attention output projections on instances with 10 to 100 customers. Results indicate that encoder feed-forward replacement achieves a 56.6% parameter reduction with negligible impact on solution quality (mean route length difference within 0.5%), though no quantum-specific performance advantage over width-matched classical controls is observed."
resource: "https://arxiv.org/abs/2609.00489"
tags:
  - "quantum-reinforcement-learning"
  - "combinatorial-optimization"
  - "neural-routing-solver"
  - "nisq-systems"
  - "machine-learning"
timestamp: "2026-12-01T23:25:24Z"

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
  []
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-01T23:25:24Z"
created_at: "2026-12-01T23:25:24Z"
---

# A hybrid quantum-classical neural network for learning to route

**Authors**: Marcus Ritt, Alexsandro Santos da Rosa Júnior, Marcos Vinicius Reballo, Cesar Augusto do Amaral, Fernando Augusto Caletti de Barros
**Date**: 2026-11-23
**Paper ID**: [openalex:2609.00489](https://arxiv.org/abs/2609.00489)

## Summary

This paper investigates hybrid quantum-classical neural networks for learning routing heuristics, specifically replacing parameter-heavy modules in attention-based routing models for the capacitated vehicle routing problem (CVRP) and its time-window variant (CVRPTW). The authors evaluate four-qubit quantum neural networks as replacements for encoder feed-forward modules and attention output projections on instances with 10 to 100 customers. Results indicate that encoder feed-forward replacement achieves a 56.6% parameter reduction with negligible impact on solution quality (mean route length difference within 0.5%), though no quantum-specific performance advantage over width-matched classical controls is observed.

## Key Contributions

- Investigated four-qubit quantum neural networks as replacements for encoder feed-forward modules and attention output projections in attention-based routing models for CVRP and CVRPTW.
- Demonstrated that replacing encoder feed-forward modules reduces model parameters by 56.6% while keeping differences in mean route length to approximately 0.5% or less.
- Showed that replacing both encoder feed-forward and attention output projections achieves a 63.2% parameter reduction, though performance gaps widen for larger instances.

## Limitations

Quantum neural networks do not systematically outperform width-matched classical bottleneck controls, showing no quantum-specific advantage on the evaluated instances.

## Archivist Review

The proposed concept of hybrid quantum-classical neural networks for routing is too specialized to vehicle routing tasks combined with NISQ architectures, and the open question heavily overlaps with existing vault entries on quantum optimization benefits. Therefore, both candidates are rejected to maintain vault quality.

### Rejected Candidates
- [concept] Hybrid Quantum-Classical Neural Network for Routing (`hybrid-quantum-classical-neural-network-for-routing`) - paper_local: Too paper-local and combines niche quantum components with standard vehicle routing.
- [open_question] Quantum-Specific Advantages in Routing (`quantum-routing-hardware-advantage`) - duplicate_existing: Similar to existing quantum-specific open questions in routing optimization and overly specialized to near-term quantum heuristic modules.

## Links

- [Abstract](https://arxiv.org/abs/2609.00489)
- [PDF](https://arxiv.org/pdf/2609.00489)

