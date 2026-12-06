<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN-QC-COMPILER — repository foundation
-->

# Repository architecture

## Current executable tooling

**What it contains:** the repository's metadata, source-provenance, workflow, dependency-alignment, documentation, inventory and preflight controls.

**What each control does:** it inspects its fixed, declared local scope.

**What received metadata cannot do:** select another acceptance policy or grant domain authority.

Foundation qualification is in progress.

## Intended domain boundaries

| Record | Responsibility | Required evidence |
| --- | --- | --- |
| Program interchange | A program in an interchange format with its version and source | Format, version and source digest |
| Target description | The device topology, native gates and constraints a program is compiled for | Topology and gate set with their source |
| Compiled program | The program after mapping and code generation, with its target | Target identity and compiler settings |
| Measurement mapping | Which classical bit receives which measured qubit, before and after compilation | Bit order before and after |
| Equivalence check | A comparison of source and compiled program outcomes | Non-symmetric inputs and permutation-aware comparison |

## Isolation

- **External compilers at a boundary.** Each external compiler is recorded with its version; its output is checked, not trusted.
- **Dependencies.** A dependency between the group's repositories is a pinned local release (a wheel and its digest), never a sibling path or an editable install, and it points one way only.

## Planned record schemas

- `scpn_qc_compiler.program_interchange.v1`
- `scpn_qc_compiler.target_description.v1`
- `scpn_qc_compiler.compiled_program.v1`
- `scpn_qc_compiler.measurement_mapping.v1`
- `scpn_qc_compiler.equivalence_check.v1`

These are planned identifiers. None of them is registered or qualified here.

Read [validation tooling](validation-tooling.md) for the executable repository interfaces.
