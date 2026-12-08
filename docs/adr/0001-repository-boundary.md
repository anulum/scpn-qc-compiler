<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN-QC-COMPILER — repository foundation
-->

# Decision: keep compilation, interchange and semantic checks in SCPN QC Compiler

## Context

Compilation sits between every program and every device. Scattered across simulation and hardware code, its semantic checks are skipped or duplicated. One compiler package with explicit targets and equivalence checks makes the meaning of a compiled program a tested property.

## Decision

**What SCPN QC Compiler owns:**

- program interchange;
- target description;
- compiled program;
- measurement mapping;
- equivalence check.

**What it imports:** only SCPN QC Core and SCPN QC Sim, for primitives and reference simulation.

**Owned elsewhere:**

| Responsibility | Owner |
|---|---|
| budgets and runtime primitives | SCPN QC Core |
| reference simulation | SCPN QC Sim |
| execution on quantum hardware | SCPN QC HAL |

## Consequences

**What can be qualified now:** repository governance and validation tooling, before domain code exists.

**What it cannot qualify:** unimplemented schemas, checks or records.

**Architectural consequences:**

- Every compiled program records its target and settings.
- Measurement mapping is checked, not assumed.
- A dependency between the group's repositories is a pinned local release (a wheel and its digest), never a sibling path or an editable install, and it points one way only.
