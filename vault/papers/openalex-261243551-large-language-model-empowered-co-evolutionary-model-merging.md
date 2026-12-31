---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Large Language Model-Empowered Co-Evolutionary Model Merging for Neural Vehicle Routing Solvers"
description: "Neural Combinatorial Optimization for multi-task Vehicle Routing Problems often struggles with negative transfer between specialization and generalization. To address this, the authors propose Large Language Model-Empowered Co-Evolutionary Model Merging (CEMM), a framework that co-evolves merging algorithms and source models. Experiments across five VRP variants and two backbones show that CEMM outperforms traditional multi-task learning and existing model-merging baselines."
resource: "https://arxiv.org/abs/2612.43551"
tags:
  - "vehicle-routing-problem"
  - "neural-routing-solver"
  - "operations-research"
  - "machine-learning"
timestamp: "2026-12-31T12:50:29Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Zikang Yu"
  - literal: "Jiahai Wang"
  - literal: "Jinbiao Chen"
  - literal: "Zhanhong Fang"
  - literal: "Junyi Luo"
  - literal: "Yi Chen"
issued:
  date-parts:
    - [2026, 12, 27]

# Domain-specific custom fields
paper_id: "2612.43551"
paper_source: "openalex"
architectures:
  []
concepts:
  - name: "co-evolutionary-model-merging"
    description: "A framework that co-evolves merging algorithms and source models using LLMs and task-wise marginal contributions to balance specialization and generalization in neural vehicle routing solvers."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-31T12:50:29Z"
created_at: "2026-12-31T12:50:29Z"
---

# Large Language Model-Empowered Co-Evolutionary Model Merging for Neural Vehicle Routing Solvers

**Authors**: Zikang Yu, Jiahai Wang, Jinbiao Chen, Zhanhong Fang, Junyi Luo, Yi Chen
**Date**: 2026-12-27
**Paper ID**: [openalex:2612.43551](https://arxiv.org/abs/2612.43551)

## Summary

Neural Combinatorial Optimization for multi-task Vehicle Routing Problems often struggles with negative transfer between specialization and generalization. To address this, the authors propose Large Language Model-Empowered Co-Evolutionary Model Merging (CEMM), a framework that co-evolves merging algorithms and source models. Experiments across five VRP variants and two backbones show that CEMM outperforms traditional multi-task learning and existing model-merging baselines.

## Key Contributions

- Proposes Large Language Model (LLM)-Empowered Co-Evolutionary Model Merging (CEMM) to co-evolve merging algorithms and source models for neural vehicle routing solvers.
- Uses LLMs to generate merging programs tailored to evolving neural combinatorial optimization models based on task-wise marginal contributions.
- Maintains a dual-role population using task-wise objectives to preserve specialized capabilities while improving generalist performance across vehicle routing variants.

## Key Concepts

- [[co-evolutionary-model-merging]]: A framework that co-evolves merging algorithms and source models using LLMs and task-wise marginal contributions to balance specialization and generalization in neural vehicle routing solvers.

## Archivist Review

The concept 'co-evolutionary-model-merging' already exists in the vault (under synonymous/matching naming) and captures the core technical mechanism well, so it is approved. The open question regarding efficient LLM-driven evolution methods is rejected as standard computational/efficiency future work without a specific unresolved technical bottleneck. No datasets were proposed or approved.

### Approved Concepts
- Co-Evolutionary Model Merging: CEMM introduces a co-evolutionary framework for model merging and source models guided by LLMs to balance specialization and generalization in neural vehicle routing solvers.

### Rejected Candidates
- [open_question] Efficient LLM-Driven Evolution Methods (`efficient-llm-driven-evolution-methods`) - not_novel: Standard boilerplate future work calling for reducing computational overhead and improving efficiency of an LLM-driven search process.

## Links

- [Abstract](https://arxiv.org/abs/2612.43551)
- [PDF](https://arxiv.org/pdf/2612.43551)

