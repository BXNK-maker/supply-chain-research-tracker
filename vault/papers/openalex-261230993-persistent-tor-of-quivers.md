---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Persistent Tor of Quivers"
description: "The paper introduces the persistent Tor of quivers, a novel topological invariant that produces a stability-guaranteed barcode by tracking the Tor groups of path algebras as measurement tolerances vary. The authors prove theoretical stability under data perturbations and show how low-degree bars correspond to parallel path cycles and independent algebraic relations. An application to quantum gate calibration illustrates how long bars of degree two recover exact matrix identities and quantify their violations in a basis-independent manner."
resource: "https://arxiv.org/abs/2612.30993"
tags:
  - "algebraic-topology"
  - "topological-data-analysis"
timestamp: "2026-12-24T12:07:06Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Kaiyue He"
  - literal: "Guo-Wei Wei"
issued:
  date-parts:
    - [2026, 12, 18]

# Domain-specific custom fields
paper_id: "2612.30993"
paper_source: "openalex"
architectures:
  []
concepts:
  - name: "persistent-tor-of-quivers"
    description: "A stability-guaranteed barcode derived from tracking Tor groups of path algebras of quivers across varying tolerances."
datasets:
  []
open_questions:
  - name: "higher-degree-persistent-tor-characterization"
    description: "Extend the explicit algebraic characterization and interpretation of persistent Tor barcodes and persistence modules to degrees greater than two, providing concrete structural descriptions analogous to those available for degrees one and two."
skill: "GeneralMLSkill"
processed_at: "2026-12-24T12:07:06Z"
created_at: "2026-12-24T12:07:06Z"
---

# Persistent Tor of Quivers

**Authors**: Kaiyue He, Guo-Wei Wei
**Date**: 2026-12-18
**Paper ID**: [openalex:2612.30993](https://arxiv.org/abs/2612.30993)

## Summary

The paper introduces the persistent Tor of quivers, a novel topological invariant that produces a stability-guaranteed barcode by tracking the Tor groups of path algebras as measurement tolerances vary. The authors prove theoretical stability under data perturbations and show how low-degree bars correspond to parallel path cycles and independent algebraic relations. An application to quantum gate calibration illustrates how long bars of degree two recover exact matrix identities and quantify their violations in a basis-independent manner.

## Key Contributions

- Introduced the persistent Tor of quivers, yielding a stability-guaranteed barcode that tracks path algebra relations across varying tolerances.
- Proved stability of the persistent Tor barcode under perturbations of the data, demonstrating it is not determined solely by the numbers of path classes.
- Demonstrated application in quantum gate calibration where degree-two long bars recover exact matrix identities and provide a basis-independent measure of violation.

## Limitations

The abstract outlines applications to freight transport, materials synthesis, and quantum simulation, but detailed numerical evaluation is limited to a quantum gate calibration example.

## Open Questions & Future Work

- [[higher-degree-persistent-tor-characterization]]

## Key Concepts

- [[persistent-tor-of-quivers]]: A stability-guaranteed barcode derived from tracking Tor groups of path algebras of quivers across varying tolerances.

## Archivist Review

Approved the primary mathematical framework 'Persistent Tor of Quivers' and its natural open question on higher-degree characterization, as both represent foundational contributions to topological data analysis that are distinct and reusable.

### Approved Concepts
- Persistent Tor of Quivers: It introduces a novel multi-scale homological invariant combining quiver representations with persistent homology to track path algebra relations across tolerances.

### Approved Open Questions
- Higher-Degree Persistent Tor Characterization: Understanding higher-degree persistent Tor groups is crucial for fully characterizing multi-step algebraic relations and higher-order obstructions in quiver representations and applied topological data analysis.

## Links

- [Abstract](https://arxiv.org/abs/2612.30993)
- [PDF](https://arxiv.org/pdf/2612.30993)

