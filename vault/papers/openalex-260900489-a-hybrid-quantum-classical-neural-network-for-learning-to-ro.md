---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A hybrid quantum-classical neural network for learning to route"
description: "This paper investigates hybrid quantum-classical neural networks for learning routing heuristics on the capacitated vehicle routing problem and its time-window variant. By replacing attention-based routing model modules (such as encoder feed-forward layers) with small four-qubit quantum neural networks, the authors achieve a 56.6% parameter reduction while preserving solution quality within approximately 0.5% of classical baselines. However, the study finds no systematic quantum-specific advantage over width-matched classical bottlenecks, identifying the approach primarily as a viable hybrid compression strategy."
resource: "https://arxiv.org/abs/2609.00489"
tags:
  - "machine-learning"
  - "combinatorial-optimization"
  - "vehicle-routing-problem"
timestamp: "2026-12-05T14:01:08Z"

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
  - name: "quantum-specific-advantages-routing"
    description: "Investigate whether quantum-specific properties, such as specialized inductive biases, enhanced sample efficiency, or hardware execution advantages, can provide tangible benefits over equally compact classical components in neural combinatorial optimization tasks."
skill: "GeneralMLSkill"
processed_at: "2026-12-05T14:01:08Z"
created_at: "2026-12-05T14:01:08Z"
---

# A hybrid quantum-classical neural network for learning to route

**Authors**: Marcus Ritt, Alexsandro Santos da Rosa Júnior, Marcos Vinicius Reballo, Cesar Augusto do Amaral, Fernando Augusto Caletti de Barros
**Date**: 2026-11-23
**Paper ID**: [openalex:2609.00489](https://arxiv.org/abs/2609.00489)

## Summary

This paper investigates hybrid quantum-classical neural networks for learning routing heuristics on the capacitated vehicle routing problem and its time-window variant. By replacing attention-based routing model modules (such as encoder feed-forward layers) with small four-qubit quantum neural networks, the authors achieve a 56.6% parameter reduction while preserving solution quality within approximately 0.5% of classical baselines. However, the study finds no systematic quantum-specific advantage over width-matched classical bottlenecks, identifying the approach primarily as a viable hybrid compression strategy.

## Key Contributions

- Investigated four-qubit quantum neural networks as parameter-heavy module replacements in attention-based routing models for the capacitated vehicle routing problem (CVRP) and CVRPTW.
- Demonstrated that replacing encoder feed-forward modules with QNNs reduces model parameters by 56.6% while maintaining solution quality within 0.5% mean route length differences.
- Showed that replacing both encoder feed-forward and attention output projections increases parameter reduction to 63.2% but incurs larger performance gaps on larger instances.
- Concluded that QNN bottlenecks act as a viable hybrid-module compression strategy without showing a quantum-specific advantage over width-matched classical controls.

## Limitations

The study does not demonstrate a systematic quantum-specific performance advantage over classical bottlenecks, and dual-module replacement leads to larger performance gaps on larger routing instances.

## Open Questions & Future Work

- [[quantum-specific-advantages-routing]]

## Archivist Review

Applied strict scarcity and deduplication criteria. The open question candidate regarding quantum-specific benefits in routing is a duplicate of the existing vault entry 'quantum-specific-advantages-routing', so it was rejected in favor of the existing canonical note. No concepts or datasets met the threshold for permanent archival.

### Approved Open Questions
- Quantum-Specific Benefits in Routing: Determines whether hybrid quantum-classical architectures can genuinely outperform classical compressed models or if performance parity persists across quantum advantages.

### Rejected Candidates
- [open_question] Quantum-Specific Benefits in Routing (`quantum-specific-benefits-in-routing`) - duplicate_existing: A nearly identical open question already exists in the vault under the slug 'quantum-specific-advantages-routing'.

## Links

- [Abstract](https://arxiv.org/abs/2609.00489)
- [PDF](https://arxiv.org/pdf/2609.00489)

