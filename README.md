<p align="center"><img src="assets/actinoscope-botanical-emblem.png" alt="ActinoScope botanical DNA and actinomycete emblem" width="380"></p>

# ActinoScope

**From bacterial genomes to enzymes and natural products**

ActinoScope is a **local-first research workspace** for organizing bacterial genome analyses, validating sequence inputs, exploring biosynthetic gene cluster (BGC) and enzyme-related evidence, and reviewing reproducible computational outputs. Its Windows launcher starts a local Python/Streamlit interface; scientific analyses depend on separately configured command-line tools, reference databases, and suitable hardware.

> **Status — Beta 1 private test candidate, version `0.6.0.dev23`. No public installer or general-availability release has been published.** This public repository currently hosts documentation and release information. The owner intends to prepare a public source-available research distribution after intellectual-property, dependency, security, and release-readiness reviews. The development source remains private during that review.

## Current evidence

- Windows launcher, local graphical startup, isolated install and a corrected Windows job/process probe passed development-machine tests.
- A 37-wheel offline Python package passed ZIP integrity and individual wheel checksum verification.
- Three current user-interface source files matched the application wheel byte-for-byte.
- A synthetic, small-genome **QC-only** execution and a scientific dry run passed.
- The broader test suite reported **256 passed, 37 failed, 1 skipped**. The failures include historical UI/installer expectations and Windows/WSL portability, and remain to be classified or resolved.
- WSL tool versions and large antiSMASH database component directories were detected, but **a complete fresh-genome Bakta-to-antiSMASH run has not passed scientific acceptance**, and database readiness has not been established by complete tool preflight.
- Installation on a second clean Windows computer is still unverified.

These results demonstrate partial functional readiness, **not** general scientific validity, support for every optional tool, or release approval.

## For researchers: start here

- **[How to get, install, and use ActinoScope](docs/HOW_USERS_CAN_USE_ACTINOSCOPE.md)** — current availability, private-test setup, first analysis, and troubleshooting.
- **[Important warnings and scientific limitations](docs/IMPORTANT_WARNINGS.md)** — accuracy, privacy, hardware, licensing, and research interpretation.
- **[What are GitHub Releases?](docs/GITHUB_RELEASES_EXPLAINED.md)** — exactly how a future software download will work and why “Source code (zip)” is not an installer.

## Additional documentation

- [Windows installation requirements and private-test procedure](docs/INSTALL_WINDOWS.md)
- [Quick start and checked workflows](docs/QUICKSTART.md)
- [Scientific scope, evidence, and limitations](docs/SCIENTIFIC_SCOPE.md)
- [Beta 1 release-readiness checklist](docs/RELEASE_READINESS.md)
- [Beta 1 release-note draft](docs/BETA1_RELEASE_NOTES_DRAFT.md)
- [Software dependencies and licensing considerations](docs/DEPENDENCIES_AND_LICENSING.md)
- [Citation status](docs/CITATION.md)
- [Security](SECURITY.md) · [Support](SUPPORT.md) · [Changelog](CHANGELOG.md)

## Download and release policy

**There is no approved public installer to download here yet.** Do not download or redistribute development binaries from unofficial sources. A public release requires a distributable installer or test-kit archive, accurately documented prerequisites, a third-party license review, release-critical acceptance evidence, and published checksums. The GitHub *Releases* section will be updated only when a release has actually been created.

The developer is **Imene Maallem**. The stated research affiliation is **FLORET Center for Advanced Genomics and Bioinformatics Research, Nigeria**; affiliation alone does not imply institutional ownership or endorsement.

## Research integrity

Genome annotations, predicted BGCs, enzyme assignments, and natural-product hypotheses are **computational outputs**, not demonstrated biochemical activities or experimentally confirmed compounds. Researchers must report the input assembly, software versions, tool options, reference databases, and evidence limitations. ActinoScope is **not for clinical or diagnostic use**.

## Proposed licensing direction — draft for review

The developer has selected a **source-available, free-for-non-commercial-research and education model**. Commercial use requires **prior written permission**, including internal research or evaluation by pharmaceutical, biotechnology, contract-research, and other for-profit organizations. The same permission requirement applies to commercial integration, paid services, and commercial redistribution.

The proposed policy is documented in [ActinoScope Non-Commercial Research and Education License](ACTINOSCOPE_RESEARCH_USE_LICENSE.md). **Version 1.1 is a draft and is not yet effective.** It must undergo ownership, contributor-rights, third-party dependency, and legal review before adoption. The current published license terms remain the terms on the default branch until an approved change is merged and attached to a designated release.

This is **not an OSI-approved open-source license**. Do not describe ActinoScope as “open source” while commercial use is restricted. The intended description is “source-available software for non-commercial research and education”.

The owner intends to operate an official online research service for non-commercial scientific use. The service is not yet available. Third-party public hosting and all commercial use require separate written authorization. Access to any future hosted service will also be governed by its privacy, data-retention, security, and acceptable-use terms.

A public source-code release is planned only after source ownership, contributor permissions, third-party licenses, secrets, security, and scientific release-readiness have been reviewed. Public visibility of code does not grant unrestricted redistribution or commercial rights.
