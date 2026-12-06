---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A hybrid quantum-classical neural network for learning to route"
description: "This paper investigates hybrid quantum-classical neural networks by replacing parameter-heavy modules in attention-based neural routing models with small four-qubit quantum neural networks (QNNs). Evaluated on the capacitated vehicle routing problem (CVRP) and its time window variant (CVRPTW) with 10 to 100 customers, replacing encoder feed-forward layers reduces parameters by 56.6% while keeping solution quality within 0.5% of classical counterparts. However, the study finds no systematic quantum advantage over width-matched classical bottlenecks, framing QNNs as a viable module compression strategy."
resource: "https://arxiv.org/abs/2609.00489"
tags:
  - "machine-learning"
  - "combinatorial-optimization"
  - "vehicle-routing-problem"
  - "nisq-systems"
timestamp: "2026-12-06T14:12:51Z"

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
processed_at: "2026-12-06T14:12:51Z"
created_at: "2026-12-06T14:12:51Z"
---

# A hybrid quantum-classical neural network for learning to route

**Authors**: Marcus Ritt, Alexsandro Santos da Rosa Júnior, Marcos Vinicius Reballo, Cesar Augusto do Amaral, Fernando Augusto Caletti de Barros
**Date**: 2026-11-23
**Paper ID**: [openalex:2609.00489](https://arxiv.org/abs/2609.00489)

## Summary

This paper investigates hybrid quantum-classical neural networks by replacing parameter-heavy modules in attention-based neural routing models with small four-qubit quantum neural networks (QNNs). Evaluated on the capacitated vehicle routing problem (CVRP) and its time window variant (CVRPTW) with 10 to 100 customers, replacing encoder feed-forward layers reduces parameters by 56.6% while keeping solution quality within 0.5% of classical counterparts. However, the study finds no systematic quantum advantage over width-matched classical bottlenecks, framing QNNs as a viable module compression strategy.

## Key Contributions

- Investigated four-qubit quantum neural networks (QNNs) as module replacements within attention-based routing models for the capacitated vehicle routing problem (CVRP) and CVRPTW.
- Demonstrated that replacing encoder feed-forward modules with QNNs reduces model parameters by 56.6% while maintaining mean route length differences within 0.5% of classical controls.
- Showed that replacing both encoder feed-forward modules and attention output projections increases parameter reduction to 63.2% but widens performance gaps on larger instances.
- Found no systematic quantum advantage over width-matched classical bottlenecks, identifying quantum modules primarily as viable compression strategies.

## Limitations

Quantum neural networks do not systematically outperform width-matched classical bottlenecks and exhibit larger performance degradation on larger routing instances when multiple modules are replaced.

## Archivist Review

We reviewed the candidate concept and open question. The concept is too paper-local to routing model module replacement, and the open question is a duplicate of quantum-specific-advantages-routing already present in the vault. Therefore, no new notes are approved.

### Rejected Candidates
- [concept] Hybrid Quantum-Classical Neural Network for Routing (`hybrid-quantum-classical-neural-network-for-routing`) - paper_local: Too paper-local and specific to routing model compression with QNNs; does not represent a broadly recurring foundational ML paradigm.
- [open_question] Quantum-Specific Benefits in Routing (`quantum-specific-benefits-routing`) - duplicate_existing: Overlaps with existing vault question quantum-specific-advantages-routing.

## Links

- [Abstract](https://arxiv.org/abs/2609.00489)
- [PDF](https://arxiv.org/pdf/2609.00489)

