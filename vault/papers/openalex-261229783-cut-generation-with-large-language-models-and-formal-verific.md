---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Cut Generation with Large Language Models and Formal Verification"
description: "This paper introduces the Neuro-Symbolic Cut Generation (NSCG) framework, which leverages large language models to propose new cutting planes and separation algorithms for mixed-integer programming, while using the Lean 4 theorem prover to formally verify their mathematical validity. The framework ensures that only certified, valid cuts are passed to solvers like Gurobi. Experiments on the capacitated vehicle routing problem and the maximum edge-disjoint paths problem demonstrate that NSCG automatically generates effective cuts that improve solver efficiency, matching well-established human-designed separators after refinement."
resource: "https://arxiv.org/abs/2612.29783"
tags:
  - "operations-research"
  - "mixed-integer-linear-programming"
  - "vehicle-routing-problem"
timestamp: "2026-12-31T12:55:03Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Yuan Sun"
  - literal: "Andreas T Ernst"
  - literal: "Xiaodong Li"
  - literal: "Angus Kenny"
  - literal: "Simon Bowly"
  - literal: "Yuan Sun, Andreas T Ernst, Xiaodong Li, Angus Kenny, Simon Bowly"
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
    description: "A neuro-symbolic framework that uses large language models to propose cutting planes and formal proof assistants to verify their validity for mixed-integer programming."
datasets:
  []
open_questions:
  - name: "formal-guarantees-for-cut-strength-and-separation-quality"
    description: "Extend formal proof obligations beyond mere validity and violation checking to encompass cut strength and separation quality. Future work needs to formalize properties such as whether a cut family contains known strong families (e.g., rounded capacity cuts) or defines facets of the integer hull, and whether a separator is guaranteed to find a violated member whenever one exists within a specified subset of the family."
skill: "GeneralMLSkill"
processed_at: "2026-12-31T12:55:03Z"
created_at: "2026-12-31T12:55:03Z"
---

# Cut Generation with Large Language Models and Formal Verification

**Authors**: Yuan Sun, Andreas T Ernst, Xiaodong Li, Angus Kenny, Simon Bowly, Yuan Sun, Andreas T Ernst, Xiaodong Li, Angus Kenny, Simon Bowly
**Date**: 2026-12-17
**Paper ID**: [openalex:2612.29783](https://arxiv.org/abs/2612.29783)

## Summary

This paper introduces the Neuro-Symbolic Cut Generation (NSCG) framework, which leverages large language models to propose new cutting planes and separation algorithms for mixed-integer programming, while using the Lean 4 theorem prover to formally verify their mathematical validity. The framework ensures that only certified, valid cuts are passed to solvers like Gurobi. Experiments on the capacitated vehicle routing problem and the maximum edge-disjoint paths problem demonstrate that NSCG automatically generates effective cuts that improve solver efficiency, matching well-established human-designed separators after refinement.

## Key Contributions

- Developed the Neuro-Symbolic Cut Generation (NSCG) framework, combining large language models for cut family proposal with Lean 4 for formal mathematical verification.
- Demonstrated automated generation of valid, certified cutting planes and separation algorithms for the capacitated vehicle routing problem (CVRP) and the maximum edge-disjoint paths problem.
- Showed that Gurobi solves CVRP and maximum edge-disjoint paths more efficiently when augmented with NSCG-generated cuts.
- Achieved competitive performance with well-established separators for the CVRP after solver feedback refinement.

## Limitations

Relying on LLM proposal and formal verification requires iterative refinement and significant compute, and scalability to highly complex or unstructured MIP problems remains to be explored.

## Open Questions & Future Work

- [[formal-guarantees-for-cut-strength-and-separation-quality]]

## Key Concepts

- [[neuro-symbolic-cut-generation]]: A neuro-symbolic framework that uses large language models to propose cutting planes and formal proof assistants to verify their validity for mixed-integer programming.

## Archivist Review

Approved the core Neuro-Symbolic Cut Generation concept and the open question regarding formal guarantees for cut strength, as both represent novel methodological contributions and substantive research bottlenecks in neuro-symbolic mixed-integer programming. No datasets met the strict novelty and standalone criteria.

### Approved Concepts
- Neuro-Symbolic Cut Generation: Introduces a novel framework combining large language models and formal verification (Lean 4) to automatically discover and certify cutting planes and separation algorithms for mixed-integer programming.

### Approved Open Questions
- Formal Guarantees for Cut Strength: Formalizing cut strength and separation guarantees is critical for bridging the gap between theoretical correctness and algorithmic efficiency in neuro-symbolic mixed-integer programming solvers, ensuring that formally verified cuts are also high-performing.

## Links

- [Abstract](https://arxiv.org/abs/2612.29783)
- [PDF](https://arxiv.org/pdf/2612.29783)

