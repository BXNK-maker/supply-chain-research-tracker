---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A hybrid quantum-classical neural network for learning to route"
description: "This paper investigates hybrid quantum-classical neural networks for learning routing heuristics, specifically replacing parameter-heavy modules in attention-based routing models with four-qubit quantum neural networks (QNNs). Evaluated on the capacitated vehicle routing problem (CVRP) and its time window variant (CVRPTW) with 10 to 100 customers, replacing encoder feed-forward modules achieved a 56.6% parameter reduction while maintaining near-identical solution quality (within 0.5% mean route length). Although replacing both feed-forward modules and attention output projections increased parameter reduction to 63.2%, it introduced larger performance gaps on larger instances without demonstrating a systematic quantum advantage over classical width-matched controls."
resource: "https://arxiv.org/abs/2609.00489"
tags:
  - "quantum-reinforcement-learning"
  - "vehicle-routing-problem"
  - "combinatorial-optimization"
timestamp: "2026-11-30T16:31:35Z"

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
  - name: "quantum-specific-benefits-in-routing"
    description: "Investigate whether quantum-specific properties—such as inductive bias, sample efficiency, or hardware execution—can provide a performance or generalization benefit unavailable to an equally compact classical component in neural combinatorial optimization."
skill: "GeneralMLSkill"
processed_at: "2026-11-30T16:31:35Z"
created_at: "2026-11-30T16:31:35Z"
---

# A hybrid quantum-classical neural network for learning to route

**Authors**: Marcus Ritt, Alexsandro Santos da Rosa Júnior, Marcos Vinicius Reballo, Cesar Augusto do Amaral, Fernando Augusto Caletti de Barros
**Date**: 2026-11-23
**Paper ID**: [openalex:2609.00489](https://arxiv.org/abs/2609.00489)

## Summary

This paper investigates hybrid quantum-classical neural networks for learning routing heuristics, specifically replacing parameter-heavy modules in attention-based routing models with four-qubit quantum neural networks (QNNs). Evaluated on the capacitated vehicle routing problem (CVRP) and its time window variant (CVRPTW) with 10 to 100 customers, replacing encoder feed-forward modules achieved a 56.6% parameter reduction while maintaining near-identical solution quality (within 0.5% mean route length). Although replacing both feed-forward modules and attention output projections increased parameter reduction to 63.2%, it introduced larger performance gaps on larger instances without demonstrating a systematic quantum advantage over classical width-matched controls.

## Key Contributions

- Investigated four-qubit quantum neural networks (QNNs) as replacements for encoder feed-forward modules and attention output projections in attention-based neural routing models for the capacitated vehicle routing problem (CVRP) and CVRPTW.
- Demonstrated that encoder feed-forward replacement reduces model parameters by 56.6% while maintaining solution quality within approximately 0.5% mean route length differences compared to classical bottlenecks.
- Showed that replacing both encoder feed-forward modules and attention output projections achieves a 63.2% parameter reduction, though with larger performance gaps on larger problem instances.
- Found no systematic quantum-specific performance advantage over width-matched classical bottlenecks, identifying the approach primarily as a viable hybrid-module compression strategy.

## Limitations

Quantum neural networks do not systematically outperform width-matched classical controls, and larger problem instances or dual replacements lead to noticeable performance gaps.

## Open Questions & Future Work

- [[quantum-specific-benefits-in-routing]]

## Archivist Review

Approved the open question regarding quantum-specific benefits in combinatorial routing models as it targets a fundamental and unresolved architectural question in quantum machine learning. No concepts or datasets met the strict reusability and novelty criteria.

### Approved Open Questions
- Quantum-Specific Benefits in Routing: This question addresses the core justification for exploring quantum machine learning in combinatorial optimization by asking whether genuine quantum advantages exist beyond classical parameter compression.

### Rejected Candidates
- [open_question] Quantum-Specific Benefits in Routing (`quantum-specific-benefits-in-routing`) - other: This candidate was evaluated and approved as an open question.

## Links

- [Abstract](https://arxiv.org/abs/2609.00489)
- [PDF](https://arxiv.org/pdf/2609.00489)

