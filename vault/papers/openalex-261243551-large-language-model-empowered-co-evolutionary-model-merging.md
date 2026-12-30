---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Large Language Model-Empowered Co-Evolutionary Model Merging for Neural Vehicle Routing Solvers"
description: "The paper introduces CEMM, a framework that uses Large Language Models to co-evolve merging algorithms and source models for multi-task Vehicle Routing Problems, addressing the tradeoff between specialization and generalization in Neural Combinatorial Optimization. By combining LLM-generated merging programs with a dual-role population mechanism, CEMM successfully synthesizes unified generalist models without retraining while preserving task-specific capabilities. Experiments across five representative VRP variants show that CEMM outperforms existing multi-task learning and model-merging baselines."
resource: "https://arxiv.org/abs/2612.43551"
tags:
  - "vehicle-routing-problem"
  - "machine-learning"
  - "operations-research"
timestamp: "2026-12-30T12:28:26Z"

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
    description: "A framework that jointly co-evolves merging algorithms and source models using LLMs and dual-role populations for neural vehicle routing solvers."
datasets:
  []
open_questions:
  - name: "efficient-llm-operators-for-model-merging"
    description: "Investigate more efficient LLM-driven operators and search strategies to reduce the computational overhead and carbon emissions associated with the offline evolutionary process of discovering model merging algorithms."
skill: "GeneralMLSkill"
processed_at: "2026-12-30T12:28:26Z"
created_at: "2026-12-30T12:28:26Z"
---

# Large Language Model-Empowered Co-Evolutionary Model Merging for Neural Vehicle Routing Solvers

**Authors**: Zikang Yu, Jiahai Wang, Jinbiao Chen, Zhanhong Fang, Junyi Luo, Yi Chen
**Date**: 2026-12-27
**Paper ID**: [openalex:2612.43551](https://arxiv.org/abs/2612.43551)

## Summary

The paper introduces CEMM, a framework that uses Large Language Models to co-evolve merging algorithms and source models for multi-task Vehicle Routing Problems, addressing the tradeoff between specialization and generalization in Neural Combinatorial Optimization. By combining LLM-generated merging programs with a dual-role population mechanism, CEMM successfully synthesizes unified generalist models without retraining while preserving task-specific capabilities. Experiments across five representative VRP variants show that CEMM outperforms existing multi-task learning and model-merging baselines.

## Key Contributions

- Proposes Large Language Model-Empowered Co-Evolutionary Model Merging (CEMM) to co-evolve merging algorithms and source models for multi-task Neural Combinatorial Optimization.
- Employs LLMs to generate merging programs tailored to evolving perturbation-sensitive NCO models, selected via task-wise marginal contributions.
- Maintains a dual-role population using task-wise NCO objectives to preserve specialized capabilities while continuously improving generalist performance.
- Demonstrates superior performance over multi-task learning, model-merging baselines, and task-specific experts across five VRP variants and two NCO backbones.

## Open Questions & Future Work

- [[efficient-llm-operators-for-model-merging]]

## Key Concepts

- [[co-evolutionary-model-merging]]: A framework that jointly co-evolves merging algorithms and source models using LLMs and dual-role populations for neural vehicle routing solvers.

## Archivist Review

Approved the central methodology concept 'Co-Evolutionary Model Merging' and its primary computational efficiency open question, adhering strictly to the scarcity and novelty guidelines.

### Approved Concepts
- Co-Evolutionary Model Merging: Introduces a novel co-evolutionary framework for model merging that jointly evolves merging algorithms via LLMs and source models for NCO.

### Approved Open Questions
- Efficient LLM-Driven Evolution Operators: Reducing computational overhead is critical for making LLM-empowered evolutionary model merging practical and environmentally sustainable at scale.

## Links

- [Abstract](https://arxiv.org/abs/2612.43551)
- [PDF](https://arxiv.org/pdf/2612.43551)

