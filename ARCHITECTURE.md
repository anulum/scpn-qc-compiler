<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN-QC-COMPILER — repository construction preview
-->
# Architecture

Circuit compilation, interchange, target mapping and validation of program and measurement semantics across representations.

Source layout: `src/scpn_qc_compiler`. Planned direct package dependencies: SCPN-QC-CORE, SCPN-QC-SIM.

Bind a program digest to a native circuit, timing constraints, qubit map and a supplier profile, then submit the file to an offline HAL consumer.

See [boundary decision](docs/adr/0001-repository-boundary.md).
