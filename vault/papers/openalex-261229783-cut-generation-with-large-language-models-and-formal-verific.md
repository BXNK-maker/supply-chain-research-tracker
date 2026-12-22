---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Cut Generation with Large Language Models and Formal Verification"
description: "This paper introduces the Neuro-Symbolic Cut Generation (NSCG) framework, which uses large language models to propose new cutting plane families and separation algorithms for mixed-integer programming while leveraging the Lean 4 proof assistant for formal verification. By mathematically certifying cut validity and separator correctness before passing them to commercial solvers like Gurobi, NSCG automates a traditionally expert-driven task. Experiments on the capacitated vehicle routing problem and maximum edge-disjoint paths problem demonstrate that NSCG-generated certified cuts improve solver efficiency and achieve competitiveness with established problem-specific separators."
resource: "https://arxiv.org/abs/2612.29783"
tags:
  - "combinatorial-optimization"
  - "machine-learning"
timestamp: "2026-12-22T12:33:13Z"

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
    description: "A framework that combines large language models to propose cutting planes and separation algorithms with formal verification to ensure mathematical validity."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-22T12:33:13Z"
created_at: "2026-12-22T12:33:13Z"
---

# Cut Generation with Large Language Models and Formal Verification

**Authors**: Yuan Sun, Andreas T Ernst, Xiaodong Li, Angus Kenny, Simon Bowly
**Date**: 2026-12-17
**Paper ID**: [openalex:2612.29783](https://arxiv.org/abs/2612.29783)

## Summary

This paper introduces the Neuro-Symbolic Cut Generation (NSCG) framework, which uses large language models to propose new cutting plane families and separation algorithms for mixed-integer programming while leveraging the Lean 4 proof assistant for formal verification. By mathematically certifying cut validity and separator correctness before passing them to commercial solvers like Gurobi, NSCG automates a traditionally expert-driven task. Experiments on the capacitated vehicle routing problem and maximum edge-disjoint paths problem demonstrate that NSCG-generated certified cuts improve solver efficiency and achieve competitiveness with established problem-specific separators.

## Key Contributions

- Proposes the Neuro-Symbolic Cut Generation (NSCG) framework to automate the discovery of cutting plane families and separation algorithms for mixed-integer programming.
- Integrates large language models with the Lean 4 formal verification assistant to mathematically certify the validity of generated cuts and the correctness of separation algorithms.
- Demonstrates that NSCG-generated cuts improve Gurobi's solving efficiency on the capacitated vehicle routing problem and the maximum edge-disjoint paths problem.
- Shows that solver-refined NSCG cut families achieve competitiveness with well-established domain-specific separators for the capacitated vehicle routing problem.

## Key Concepts

- [[neuro-symbolic-cut-generation]]: A framework that combines large language models to propose cutting planes and separation algorithms with formal verification to ensure mathematical validity.

## Archivist Review

Approved the central neuro-symbolic cut generation framework concept because it combines LLMs with formal theorem proving for mixed-integer programming in a reusable and distinctive manner. No datasets or open questions met the strict standalone criteria.

### Approved Concepts
- Neuro-Symbolic Cut Generation: Introduces a novel neuro-symbolic framework combining LLMs for cut generation with formal verification via Lean 4 for mixed-integer programming.

## Links

- [Abstract](https://arxiv.org/abs/2612.29783)
- [PDF](https://arxiv.org/pdf/2612.29783)

