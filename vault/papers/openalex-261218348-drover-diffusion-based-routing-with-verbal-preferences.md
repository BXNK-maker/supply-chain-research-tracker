---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "DROVER: Diffusion-Based Routing with Verbal Preferences"
description: "The paper introduces DROVER, a discrete diffusion solver for Preference-Conditioned Combinatorial Optimization (PCond-CO) that handles natural-language verbal preferences in vehicle routing problems. Using combinatorial reference guidance (CRG), DROVER generates solutions sensitive to textual preferences without checking constraints during construction. Experiments on TSP and CVRP demonstrate high success rates and massive speedups over large language model baselines, alongside robust zero-shot generalization to unseen preference types."
resource: "https://arxiv.org/abs/2612.18348"
tags:
  - "routing-solver"
  - "neural-routing-solver"
  - "vehicle-routing-problem"
  - "machine-learning"
timestamp: "2026-12-16T15:52:13Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Jesse van Remmerden"
  - literal: "Yaoxin Wu"
  - literal: "Yingqian Zhang"
  - literal: "Zaharah Allah Bukhsh"
issued:
  date-parts:
    - [2026, 12, 11]

# Domain-specific custom fields
paper_id: "2612.18348"
paper_source: "openalex"
architectures:
  []
concepts:
  - name: "preference-conditioned-combinatorial-optimization"
    description: "A problem formulation where natural-language preferences specify which structurally feasible solutions of a combinatorial optimization problem are acceptable."
  - name: "combinatorial-reference-guidance"
    description: "A guidance mechanism for discrete diffusion models that uses combinatorial reference predictions to guide generation based on verbal preferences."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-16T15:52:13Z"
created_at: "2026-12-16T15:52:13Z"
---

# DROVER: Diffusion-Based Routing with Verbal Preferences

**Authors**: Jesse van Remmerden, Yaoxin Wu, Yingqian Zhang, Zaharah Allah Bukhsh
**Date**: 2026-12-11
**Paper ID**: [openalex:2612.18348](https://arxiv.org/abs/2612.18348)

## Summary

The paper introduces DROVER, a discrete diffusion solver for Preference-Conditioned Combinatorial Optimization (PCond-CO) that handles natural-language verbal preferences in vehicle routing problems. Using combinatorial reference guidance (CRG), DROVER generates solutions sensitive to textual preferences without checking constraints during construction. Experiments on TSP and CVRP demonstrate high success rates and massive speedups over large language model baselines, alongside robust zero-shot generalization to unseen preference types.

## Key Contributions

- Formalizes Preference-Conditioned Combinatorial Optimization (PCond-CO) to integrate natural-language preferences into vehicle routing problems.
- Introduces DROVER, a discrete diffusion solver using combinatorial reference guidance (CRG) to generate preference-compliant routes without explicit runtime checking.
- Achieves 98-100% and 80-96% preference-feasible success rates on TSP and CVRP condition types respectively, outperforming LLM and diffusion baselines.
- Demonstrates strong zero-shot generalization on unseen TSP condition types, achieving 87-90% success rates compared to 0% for standard diffusion baselines.

## Limitations

CVRP success rate drops to 80-96%, indicating room for improvement on more complex vehicle routing constraints.

## Key Concepts

- [[preference-conditioned-combinatorial-optimization]]: A problem formulation where natural-language preferences specify which structurally feasible solutions of a combinatorial optimization problem are acceptable.
- [[combinatorial-reference-guidance]]: A guidance mechanism for discrete diffusion models that uses combinatorial reference predictions to guide generation based on verbal preferences.

## Archivist Review

Approved two foundational concepts representing the novel problem formulation of preference-conditioned combinatorial optimization and the associated discrete diffusion guidance mechanism. Rejected the model-specific name DROVER in accordance with policy against paper-local system names. No standalone datasets or open questions met the rigorous scarcity and novelty criteria.

### Approved Concepts
- Preference-Conditioned Combinatorial Optimization: Formalizes the novel problem setting of combining natural language verbal preferences with combinatorial optimization solvers.
- Combinatorial Reference Guidance: Provides a novel guidance mechanism for discrete diffusion models using reference predictions without checking constraints during construction.

### Rejected Candidates
- [concept] DROVER (`drover`) - subcomponent_of_broader_mechanism: DROVER is the name of the proposed model/architecture for this specific paper, not a distinct modular concept.

## Links

- [Abstract](https://arxiv.org/abs/2612.18348)
- [PDF](https://arxiv.org/pdf/2612.18348)

