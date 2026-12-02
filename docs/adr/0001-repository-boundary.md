<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN-QC-COMPILER — repository construction preview
-->
# Repository boundary

Status: proposed construction profile.

Circuit compilation, interchange, target mapping and validation of program and measurement semantics across representations.

Bind a program digest to a native circuit, timing constraints, qubit map and a supplier profile, then submit the file to an offline HAL consumer.

Acceptance requires this independent check: Compare outcomes for a non-symmetric input under permutation. Preserve classical bits, measurement semantics and global-phase equivalence where appropriate; reject a wrong target.
