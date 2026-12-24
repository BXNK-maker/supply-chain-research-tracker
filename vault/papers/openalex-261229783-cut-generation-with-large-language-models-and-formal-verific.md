---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Cut Generation with Large Language Models and Formal Verification"
description: "The paper introduces the Neuro-Symbolic Cut Generation (NSCG) framework, which automates the discovery of cutting planes and separation algorithms for mixed integer programming solvers. By leveraging large language models to propose cut families and Lean 4 to formally verify their mathematical validity and separation properties, NSCG ensures that only certified cuts reach the solver. Evaluated on the capacitated vehicle routing problem and the maximum edge-disjoint paths problem, the framework improves solver efficiency and matches well-established separators after refinement."
resource: "https://arxiv.org/abs/2612.29783"
tags:
  - "machine-learning"
  - "routing-solver"
  - "combinatorial-optimization"
timestamp: "2026-12-24T12:10:48Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Yuan Sun"
  - literal: "Andreas T Ernst"
  - literal: "Xiaodong Li"
  - literal: "Angus Kenny"
  - literal: "Simon Bowly"
issued:
  date-parts:
    - [2026, 12, 17]

# Domain-specific custom fields
paper_id: "2612.29783"
paper_source: "openalex"
architectures:
  []
concepts:
  - name: "neuro-symbolic-cut-generation"
    description: "A neuro-symbolic framework that uses large language models to propose cutting planes and separation algorithms, verified formally via Lean 4 before integration into mixed integer programming solvers."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-24T12:10:48Z"
created_at: "2026-12-24T12:10:48Z"
---

# Cut Generation with Large Language Models and Formal Verification

**Authors**: Yuan Sun, Andreas T Ernst, Xiaodong Li, Angus Kenny, Simon Bowly
**Date**: 2026-12-17
**Paper ID**: [openalex:2612.29783](https://arxiv.org/abs/2612.29783)

## Summary

The paper introduces the Neuro-Symbolic Cut Generation (NSCG) framework, which automates the discovery of cutting planes and separation algorithms for mixed integer programming solvers. By leveraging large language models to propose cut families and Lean 4 to formally verify their mathematical validity and separation properties, NSCG ensures that only certified cuts reach the solver. Evaluated on the capacitated vehicle routing problem and the maximum edge-disjoint paths problem, the framework improves solver efficiency and matches well-established separators after refinement.

## Key Contributions

- Introduces the Neuro-Symbolic Cut Generation (NSCG) framework, combining large language models for cut family and separator proposal with Lean 4 for formal verification of validity.
- Demonstrates that automatically generated and certified cuts can be integrated into Gurobi to solve the capacitated vehicle routing problem and the maximum edge-disjoint paths problem more efficiently than default solvers.
- Shows that solver feedback refinement enables NSCG to produce cut families competitive with well-established separators for the capacitated vehicle routing problem.

## Key Concepts

- [[neuro-symbolic-cut-generation]]: A neuro-symbolic framework that uses large language models to propose cutting planes and separation algorithms, verified formally via Lean 4 before integration into mixed integer programming solvers.

## Archivist Review

Applied strict selectivity standards: Neuro-Symbolic Cut Generation is approved as it is already present in the vault as an existing concept, while the open question was rejected as a paper-local future work extension regarding specific proof obligations rather than a major foundational open bottleneck.

### Approved Concepts
- Neuro-Symbolic Cut Generation: Introduces an automated framework combining large language models for cut proposal with formal verification via Lean 4 for cutting plane generation in mixed integer programming.

## Links

- [Abstract](https://arxiv.org/abs/2612.29783)
- [PDF](https://arxiv.org/pdf/2612.29783)

