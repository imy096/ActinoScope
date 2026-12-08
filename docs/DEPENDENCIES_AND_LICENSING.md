# ActinoScope — dependencies, licenses and redistribution guidance

**Status:** The current Windows RC2 is an internal candidate only. The proposed v1.1 non-commercial source-available license is a draft and is not yet effective.

## What the Windows candidate contains

The internal Windows candidate contains the launcher, ActinoScope application wheel, offline Python/UI dependency wheelhouse, installer/uninstaller scripts, build provenance and SHA-256 integrity metadata.

It does **not** bundle WSL2/Ubuntu, the Linux scientific executables or their large reference databases. These are separately installed and configured by the researcher or their institution.

The exact candidate workflow records the source commit and wheel/UI hashes in BUILD_INFO.json and checks archive-relative files using SHA256SUMS.txt. The most recent internal archive contains 43 manifest-checked files. These integrity checks do not grant redistribution rights.

## External components requiring review

| Component | Role | Required review |
| --- | --- | --- |
| Python 3.11 | Application runtime | Runtime distribution and installer/bootstrap terms |
| Streamlit | Local browser UI | Version, license notices and security advisories |
| Biopython, PyYAML, Pillow, pandas, NumPy and other Python packages | Application dependencies | Exact shipped wheel inventory, licenses and security review |
| Bakta | Genome annotation | Tool and database licenses, compatible database release |
| antiSMASH | BGC prediction | Version, database and data redistribution terms |
| GECCO | Independent BGC prediction | Environment, software and reference-data terms |
| BLAST+, HMMER/Pfam, MMseqs2 | Similarity and profile evidence | Version-specific licenses and data provenance |
| MAFFT, IQ-TREE2 | Alignment and phylogeny | Version-specific license and citation review |
| BiG-SCAPE | Optional BGC family grouping | License, optional dependency and scientific acceptance review |
| C# Windows launcher | Local application launcher | Build provenance, runtime dependencies and signing/reputation review |

This is a review checklist, not a declaration that every component or database may be redistributed. Check the exact license and terms from each upstream publisher. Database access and redistribution rights may differ from the associated software license.

## ActinoScope license status

The default public branch contains a proprietary research-use license document that applies only to a software package explicitly distributed with that license. A proposed v1.1 license would permit eligible non-commercial research and education while requiring prior written permission for commercial use.

The v1.1 proposal is in a **draft pull request**. It is not effective and must not be treated as the operative distribution license. The proposal is not OSI-approved open source because it restricts commercial use. The final ownership, contributor permissions, institutional/contractual rights, third-party rights and legal review must be resolved before release.

The stated FLORET Center research affiliation does not, by itself, establish institutional ownership or endorsement. Confirm the actual rights holder and any relevant agreements.

The proposed license may also need written compatibility guidance from the target journal before the source-access and reviewer-access model is finalized.

## Release audit

Before a public software distribution:

1. Confirm the actual copyright holder and all contributor permissions.
2. Review employment, consultancy, institutional and other contractual IP obligations.
3. Obtain any required written institutional authorization.
4. Approve the final license and identify exactly which source and binary artifacts it covers.
5. Produce a complete software bill of materials and license notices for the exact shipped versions.
6. Verify external tool and database access/redistribution terms.
7. Review security, installer behavior, secrets, code signing and checksum publication.
8. Include the effective ActinoScope license and third-party notices inside the designated release archive.
9. Ensure the public documentation accurately states what is bundled and what users must install separately.
10. Complete independent installation and scientific acceptance appropriate to the claims made.

See [release readiness](RELEASE_READINESS.md), [Windows installation requirements](INSTALL_WINDOWS.md) and the [researcher user guide](HOW_USERS_CAN_USE_ACTINOSCOPE.md).
