---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Persistent Tor of Quivers"
description: "The authors introduce the persistent Tor of quivers, a topological data analysis framework that tracks the Tor groups of path algebras as tolerance parameters vary. They prove stability under data perturbations and characterize bars in degrees one and two in terms of graph cycles and path relations. An application to quantum gate calibration demonstrates how long degree-two bars recover exact matrix identities and measure their violations basis-independently."
resource: "https://arxiv.org/abs/2612.30993"
tags:
  - "algebraic-topology"
  - "topological-data-analysis"
timestamp: "2026-12-27T11:34:29Z"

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
    description: "A topological data analysis method that tracks Tor groups of path algebras across varying tolerances to yield a stable barcode for quiver network data."
datasets:
  []
open_questions:
  - name: "higher-degree-persistent-tor-quivers"
    description: "Investigate and establish explicit descriptions, vanishing criteria, and structural properties for the persistent Tor groups of quivers in homological degrees strictly higher than two, extending beyond the known characterizations available for degrees one and two."
skill: "GeneralMLSkill"
processed_at: "2026-12-27T11:34:29Z"
created_at: "2026-12-27T11:34:29Z"
---

# Persistent Tor of Quivers

**Authors**: Kaiyue He, Guo-Wei Wei
**Date**: 2026-12-18
**Paper ID**: [openalex:2612.30993](https://arxiv.org/abs/2612.30993)

## Summary

The authors introduce the persistent Tor of quivers, a topological data analysis framework that tracks the Tor groups of path algebras as tolerance parameters vary. They prove stability under data perturbations and characterize bars in degrees one and two in terms of graph cycles and path relations. An application to quantum gate calibration demonstrates how long degree-two bars recover exact matrix identities and measure their violations basis-independently.

## Key Contributions

- Introduces persistent Tor of quivers, yielding a stable barcode that tracks Tor groups of path algebras as tolerance grows.
- Proves that the resulting barcode is stable under perturbations of the data and not determined solely by the numbers of path classes.
- Characterizes degree-one bars as graph cycles formed by two parallel paths and degree-two bars as independent relations between paths.
- Demonstrates an application to quantum gate calibration, recovering exact matrix identities and measuring their violations in a basis-independent manner.

## Open Questions & Future Work

- [[higher-degree-persistent-tor-quivers]]

## Key Concepts

- [[persistent-tor-of-quivers]]: A topological data analysis method that tracks Tor groups of path algebras across varying tolerances to yield a stable barcode for quiver network data.

## Archivist Review

Approved the central concept 'persistent-tor-of-quivers' and the open question regarding higher-degree persistent Tor groups as they represent novel, highly reusable algebraic-topological contributions. No datasets or other candidates were presented.

### Approved Concepts
- Persistent Tor of Quivers: Introduces a novel topological data analysis tool combining quiver representations and Tor groups across tolerances to analyze network data.

### Approved Open Questions
- Higher Degree Persistent Tor: Degrees 1 and 2 are fully resolved via Webb's exact sequence and change of rings, but understanding degrees ≥ 3 is critical for a complete homological characterization of higher-dimensional persistence in quiver representations and algebraic topology of path categories.

## Links

- [Abstract](https://arxiv.org/abs/2612.30993)
- [PDF](https://arxiv.org/pdf/2612.30993)

