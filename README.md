<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN-QC-COMPILER — repository foundation
-->

<p align="center">
  <img src="docs/assets/scpn_qc_compiler_header.png" width="1280" alt="SCPN QC Compiler — a logical circuit is routed to a device topology with its measurement mapping preserved">
</p>

# SCPN QC Compiler

[![Repository correctness](https://github.com/anulum/scpn-qc-compiler/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/anulum/scpn-qc-compiler/actions/workflows/ci.yml)
[![Sponsor](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/anulum)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-anulum-ffdd00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/anulum)
[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25049876.svg)](https://doi.org/10.5281/zenodo.25049876)

SCPN QC Compiler is being built as the compiler of the SCPN quantum computing repositories: circuit compilation, interchange formats, target mapping and the validation of program and measurement semantics across representations. It covers:

- compiler front ends and the interchange formats they read and write;
- target descriptions and the mapping of logical qubits to a device topology;
- code generation and the register of external compilers at its boundary;
- checks that a compiled program keeps the classical bits, the measurement mapping and the meaning of the source.

SCPN QC Compiler is part of the **SCPN Quantum Computing Systems** group (SCPN-QUANTUM-COMPUTING-SYSTEMS). The [group and project map](https://github.com/anulum/scpn-quantum-control/blob/main/docs/ecosystem.md) shows the group's repositories, their dependencies and where this repository sits.

**What this checkout holds:** repository validation tooling and documentation only. Full foundation qualification is in progress.

There is no compile or translate command, no registered record format, and no compiled program or equivalence check.

**What does not exist yet:**

- a compiler front end or its CI;
- a target description or compiled-program record;
- an equivalence check;
- a registered record schema;
- any source moved from SCPN Quantum Control.

## Boundary

**What this project owns:**

| Record | Scope |
|---|---|
| Program interchange | A program in an interchange format with its version and source |
| Target description | The device topology, native gates and constraints a program is compiled for |
| Compiled program | The program after mapping and code generation, with its target |
| Measurement mapping | Which classical bit receives which measured qubit, before and after compilation |
| Equivalence check | A comparison of source and compiled program outcomes |

**Static imports:** only SCPN QC Core and SCPN QC Sim, for primitives and reference simulation. A dependency between the group's repositories is a pinned local release (a wheel and its digest), never a sibling path or an editable install, and it points one way only.

**Records read without importing their code:**

| Source | Records consumed |
|---|---|
| SCPN Quantum Control releases | existing compiled programs and interchange output at a pinned release, by digest, for parity checks |

**Downstream:** SCPN QC HAL and SCPN QC QNode import it; toolchain users read its interchange records.

**Explicit non-claims and operating boundaries:**

- A program compiled for a different target is refused, not silently remapped.
- Classical bits and the measurement mapping are preserved; a compiled program that changes them fails its check.
- Global-phase equivalence is accepted only where the program's semantics allow it.
- Source moves here from SCPN Quantum Control only through a reviewed, history-preserving extraction with a written rollback plan.

## Current tooling

Repository controls inspect:

- metadata and source attribution;
- workflows and dependency alignment;
- native documentation and repository inventory;
- preflight orchestration.

Metadata declares architecture-only maturity with empty implemented domain capability and claim inventories.

- Use the exact environment in [Contributing](CONTRIBUTING.md).
- Full CI and preflight belong in CI or in an explicitly admitted pre-push environment.
- See [Validation](VALIDATION.md) for the maintained validation scope.

## Intended evidence

Every compiled program will be compared with its source on non-symmetric inputs under qubit permutation, with the classical bits and measurement mapping checked explicitly.

None of the planned record schemas is registered or qualified by this foundation.

## Documentation and support

Read [Architecture](ARCHITECTURE.md), [support](SUPPORT.md), [security reporting](SECURITY.md) and [citation metadata](CITATION.cff).

Every release's source archive is deposited on Zenodo under the concept DOI [10.5281/zenodo.25049876](https://doi.org/10.5281/zenodo.25049876), which resolves to the newest version.

**Not claimed:**

- a hosted service or a released package;
- a public CI status;
- a compiled program, a target description or an equivalence check.

## Licence

Source is licensed under [AGPL-3.0-or-later](LICENSE). A commercial licence is available through the contact in [NOTICE](NOTICE.md).

<p align="center">
  <a href="https://www.anulum.li">
    <img src="docs/assets/protoscience_logo.png" height="44" alt="PROTOSCIENCE">
  </a>
  <br><br>
  <a href="https://www.anulum.li">
    <img src="docs/assets/brand/anulum_aaa_transparent.png" height="70" alt="ANULUM">
  </a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://www.anulum.li">
    <img src="docs/assets/fortis_studio_logo.jpg" height="70" alt="Fortis Studio">
  </a>
  <br>
  <em>Developed by <a href="https://www.anulum.li">ANULUM</a> / Fortis Studio under PROTOSCIENCE</em>
</p>

## Text and data mining reservation

The rightsholder, Miroslav Šotek (ANULUM), expressly reserves the use of the
works in this repository for text and data mining, including the collection of
this content for, and its use in, training, fine-tuning or evaluating machine
learning and artificial intelligence models, in accordance with Article 4(3) of
Directive (EU) 2019/790 and the national provisions transposing it.

No permission for such use has been granted beyond what the licence in
`LICENSE` grants. This reservation does not change that licence: uses the
licence permits remain permitted on its terms, including its attribution and
share-alike conditions.

Reservation made on 2026-12-02. Requests for permission: contact the
rightsholder through the contact listed in this repository.
