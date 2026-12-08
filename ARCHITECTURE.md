<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN-QC-COMPILER — repository foundation
-->

# Architecture

## Current executable surface

The checkout contains:

- repository validation tooling;
- dedicated tests;
- workflow definitions;
- native documentation.

No domain component of SCPN QC Compiler is implemented yet. The metadata keeps domain capabilities, claims and qualified record formats empty.

## Intended data flow

1. **Read.** A program is read from an interchange format with its version and source.
2. **Map.** Logical qubits are mapped to the target's topology and native gates.
3. **Generate.** The compiled program is written with its target and settings.
4. **Check.** Source and compiled outcomes are compared on non-symmetric inputs, with the measurement mapping.

## Ownership

**This project owns** the planned SCPN QC Compiler records and their boundary rules.

**Owned elsewhere:**

| Responsibility | Owner |
|---|---|
| budgets and runtime primitives | SCPN QC Core |
| reference simulation | SCPN QC Sim |
| execution on quantum hardware | SCPN QC HAL |

## Interpretation

- **Meaning first.** A compiled program is correct only if it keeps the source's measurement semantics.
- **Targets are explicit.** No program is compiled for an implied device.

Read [the documentation architecture](docs/ARCHITECTURE.md) for the planned records, domain rules and schema identifiers.
