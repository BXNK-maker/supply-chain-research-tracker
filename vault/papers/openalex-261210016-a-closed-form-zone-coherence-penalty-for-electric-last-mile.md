---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A closed-form zone coherence penalty for electric last-mile routing with nonlinear partial recharging"
description: "This paper proposes a closed-form zone coherence penalty for electric last-mile vehicle routing with nonlinear partial recharging, designed to encourage drivers to stay within operator-defined zones while respecting battery constraints. Embedded within an electric vehicle routing problem solved via a memetic algorithm featuring a unified Split decoder, the penalty effectively prices zone transitions and re-entries. Evaluations on Amazon Last Mile Routing Research Challenge and Schneider benchmark instances demonstrate that the approach aligns closely with MILP optima, reduces zone transitions, and handles complex battery and recharging constraints efficiently."
resource: "https://arxiv.org/abs/2612.10016"
tags:
  - "vehicle-routing-problem"
  - "last-mile-delivery"
  - "evolutionary-algorithms"
timestamp: "2026-12-10T20:38:30Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Catalina J. Villalba"
issued:
  date-parts:
    - [2026, 12, 6]

# Domain-specific custom fields
paper_id: "2612.10016"
paper_source: "openalex"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-10T20:38:30Z"
created_at: "2026-12-10T20:38:30Z"
---

# A closed-form zone coherence penalty for electric last-mile routing with nonlinear partial recharging

**Authors**: Catalina J. Villalba
**Date**: 2026-12-06
**Paper ID**: [openalex:2612.10016](https://arxiv.org/abs/2612.10016)

## Summary

This paper proposes a closed-form zone coherence penalty for electric last-mile vehicle routing with nonlinear partial recharging, designed to encourage drivers to stay within operator-defined zones while respecting battery constraints. Embedded within an electric vehicle routing problem solved via a memetic algorithm featuring a unified Split decoder, the penalty effectively prices zone transitions and re-entries. Evaluations on Amazon Last Mile Routing Research Challenge and Schneider benchmark instances demonstrate that the approach aligns closely with MILP optima, reduces zone transitions, and handles complex battery and recharging constraints efficiently.

## Key Contributions

- Proposed a closed-form zone coherence penalty with a single weight that counts zone transitions and re-entries to price intra-route transitions and reward inter-route zone boundary cuts in electric vehicle routing.
- Integrated the zone coherence penalty, battery constraints, and nonlinear partial recharging within an E-VRPTW solved by a memetic algorithm with a unified Split decoder.
- Evaluated on Amazon Last Mile Routing Research Challenge (ALMRRC) and Schneider benchmark instances, matching MILP optima and incumbents on small instances within 0.41% cost while feasibly solving 76 of 92 Schneider instances.
- Demonstrated that moderate penalty weights close 61% of the gap to the penalty's single-route lower bound at under 4% extra travel, and reduced zone transitions from 34.5 to 22.6 per solution across 25 routes.

## Archivist Review

No concepts or datasets met the rigorous criteria for standalone vault notes.

## Links

- [Abstract](https://arxiv.org/abs/2612.10016)
- [PDF](https://arxiv.org/pdf/2612.10016)

