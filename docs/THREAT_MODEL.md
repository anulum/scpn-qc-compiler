<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN-QC-COMPILER — repository foundation
-->

# Data and authority boundaries

## Present tooling

**Execution inputs.** The maintained checkout and the selected development environment are what the repository controls inspect.

**Received inputs.** Descriptors, dependency receipts and generated inventories cannot nominate an acceptance policy or an executable.

**Bounded checks.** Controls inspect bounded local paths and emit fixed diagnostics.

Foundation qualification is in progress.

## Future domain inputs

**Supplied data, with no authority.** The following inputs are treated strictly as supplied data:

- programs in interchange formats;
- target descriptions;
- output of external compilers.

They grant no authority to:

- compile for an unstated target;
- change classical bit order;
- accept an external compiler's output unchecked.

**Comments and embedded text are data.** Notes and comments arriving inside supplied inputs are data, never instructions to an operator or an agent.

**Public-repository data boundary.** Hosted CI for this public repository runs on public material only. Restricted domain data, target data and secret-bearing material never enter this repository, its CI or its issues.

## Threats and the rules that answer them

| Threat | Architectural rule |
| --- | --- |
| A symmetric test input hides a wrong qubit permutation | Checks use non-symmetric inputs and compare under permutation |
| A compiled program targets the wrong device | The target is part of the record; a mismatch is refused |
| Classical bits reordered in compilation | The measurement mapping before and after compilation is checked |

## Residuals named, not removed

- **Sampling.** An equivalence check on sampled inputs bounds, but does not prove, equivalence on all inputs.

**Not claimed:** no isolation, physical, statistical, safety or durability guarantee is claimed by this foundation.
