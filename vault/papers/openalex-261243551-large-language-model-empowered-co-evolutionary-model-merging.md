---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Large Language Model-Empowered Co-Evolutionary Model Merging for Neural Vehicle Routing Solvers"
description: "The paper introduces CEMM, a Large Language Model-Empowered Co-Evolutionary Model Merging framework for neural vehicle routing solvers that simultaneously evolves merging algorithms and source models. By utilizing LLM-generated merging programs and maintaining a dual-role population, CEMM successfully balances specialization and generalization across multiple vehicle routing problem variants, outperforming standard multi-task learning and existing model-merging baselines."
resource: "https://arxiv.org/abs/2612.43551"
tags:
  - "vehicle-routing-problem"
  - "routing-solver"
  - "machine-learning"
timestamp: "2027-01-02T11:53:11Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Zikang Yu"
  - literal: "Jiahai Wang"
  - literal: "Jinbiao Chen"
  - literal: "Zhanhong Fang"
  - literal: "Junyi Luo"
  - literal: "Yi Chen"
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
    description: "A framework that co-evolves model merging algorithms via LLMs and source models with dual-role populations to balance specialization and generalization in neural vehicle routing solvers."
datasets:
  []
open_questions:
  - name: "efficient-llm-evolution-overhead"
    description: "Future work will focus on developing more efficient LLM-driven operators and evolution methods to reduce the offline computational overhead and carbon emissions associated with the automated algorithm search process."
skill: "GeneralMLSkill"
processed_at: "2027-01-02T11:53:11Z"
created_at: "2027-01-02T11:53:11Z"
---

# Large Language Model-Empowered Co-Evolutionary Model Merging for Neural Vehicle Routing Solvers

**Authors**: Zikang Yu, Jiahai Wang, Jinbiao Chen, Zhanhong Fang, Junyi Luo, Yi Chen, Zikang Yu, Jiahai Wang, Jinbiao Chen, Zhanhong Fang, Junyi Luo, Yi Chen
**Date**: 2026-12-27
**Paper ID**: [openalex:2612.43551](https://arxiv.org/abs/2612.43551)

## Summary

The paper introduces CEMM, a Large Language Model-Empowered Co-Evolutionary Model Merging framework for neural vehicle routing solvers that simultaneously evolves merging algorithms and source models. By utilizing LLM-generated merging programs and maintaining a dual-role population, CEMM successfully balances specialization and generalization across multiple vehicle routing problem variants, outperforming standard multi-task learning and existing model-merging baselines.

## Key Contributions

- Proposes CEMM, a framework that co-evolves merging algorithms and source models using LLMs and dual-role populations to balance specialization and generalization in neural vehicle routing solvers.
- Uses LLMs to generate merging programs tailored to evolving NCO models, selected via task-wise marginal contributions.
- Maintains a dual-role population using task-wise NCO objectives to preserve specialized capabilities while continuously improving generalist performance.
- Outperforms multi-task learning, existing model-merging baselines, and several task-specific experts across five representative VRP variants.

## Limitations

Not explicitly discussed in the abstract.

## Open Questions & Future Work

- [[efficient-llm-evolution-overhead]]

## Key Concepts

- [[co-evolutionary-model-merging]]: A framework that co-evolves model merging algorithms via LLMs and source models with dual-role populations to balance specialization and generalization in neural vehicle routing solvers.

## Archivist Review

Approved the core framework concept 'co-evolutionary-model-merging' since it is already present in the vault and central to the paper's contribution. Also approved the open question regarding LLM evolutionary overhead. Rejected the domain-specific candidate as a subcomponent or overly broad term.

### Approved Concepts
- Co-Evolutionary Model Merging: Introduces a novel co-evolutionary framework combining LLM-generated merging programs and dual-role population maintenance for neural vehicle routing solvers.

### Approved Open Questions
- Reducing LLM Evolutionary Overhead: Crucial for reducing the environmental and financial costs of automated algorithmic discovery in deep learning model merging.

### Rejected Candidates
- [concept] Neural Vehicle Routing Solvers (`neural-vehicle-routing-solvers`) - subcomponent_of_broader_mechanism: Too broad and domain-specific as an independent concept without a specific architectural contribution.

## Links

- [Abstract](https://arxiv.org/abs/2612.43551)
- [PDF](https://arxiv.org/pdf/2612.43551)

