<p align="center"><img src="assets/actinoscope-botanical-emblem.png" alt="ActinoScope botanical DNA and actinomycete emblem" width="380"></p>

# ActinoScope

**From bacterial genomes to enzymes and natural products**

ActinoScope is a **local-first research workspace** for organizing bacterial genome analyses, validating sequence inputs, exploring biosynthetic gene cluster (BGC) and enzyme-related evidence, comparing prepared strain datasets, and reviewing reproducible computational outputs. Its Windows launcher starts a local Python/Streamlit interface; scientific analyses depend on separately configured command-line tools, reference databases and suitable hardware.

> **Status — Beta 1, version 0.6.0.dev23.** A Windows Internal RC2 candidate has passed its current GitHub-hosted packaging workflow, and the latest portable regression workflow passed. The candidate remains private. **No approved public installer or general-availability release has been published.**

The public ActinoScope repository hosts documentation and release information. The development source remains in a separate private repository.

## Current automated evidence

The latest portable regression workflow [48187214574](https://github.com/imy096/ActinoScope-Source/actions/runs/48187214574) completed successfully:

| Job | Result |
| --- | --- |
| Windows portable tests | 357 passed, 17 skipped |
| Ubuntu portable tests | 363 passed, 11 skipped |
| Raw-pipeline integration | 15 passed |

The skipped tests remain skips. They include historical installer tests whose archived artifacts are not in the current source snapshot, WSL-helper tests that are unavailable in the filtered/native Windows context, and operating-system-specific tests. Mocked WSL tests do not prove real WSL/database acceptance.

The Windows Internal RC2 packaging workflow also passed for its recorded source commit. It built and installed the offline wheelhouse, checked the local GUI on loopback, validated installer scripts, compiled the launcher, generated a 43-file SHA-256 manifest, and passed clean GitHub-hosted Windows runner install/start/uninstall checks with research-data preservation sentinels.

These results demonstrate successful automated software and packaging checks. They do **not** establish installation on every independent computer, real WSL/database compatibility, complete new-genome scientific execution, experimental validation, or release approval.

## For researchers: start here

- **[Comprehensive researcher user guide](docs/HOW_USERS_CAN_USE_ACTINOSCOPE.md)** — what the tool does, the interface, raw/prepared inputs, module choices, project workflow, specialist tools, outputs, troubleshooting and interpretation.
- **[Quick start](docs/QUICKSTART.md)** — concise workflow overview.
- **[Windows requirements and availability](docs/INSTALL_WINDOWS.md)** — prerequisites and current download status.
- **[Important warnings and scientific limitations](docs/IMPORTANT_WARNINGS.md)** — accuracy, privacy, hardware, validation and responsible use.
- **[Scientific scope](docs/SCIENTIFIC_SCOPE.md)** — checked capabilities and outstanding scientific acceptance.
- **[Release readiness](docs/RELEASE_READINESS.md)** — exact CI evidence and remaining release gates.
- **[Dependencies and licensing](docs/DEPENDENCIES_AND_LICENSING.md)** — external tools, databases and distribution restrictions.

Also see [Security](SECURITY.md), [Support](SUPPORT.md), [Changelog](CHANGELOG.md) and [Citation information](CITATION.cff).

## Download and release policy

**There is no approved public installer to download here yet.** The internal RC2 archive is not a public download and must not be redistributed. Do not treat the GitHub-generated “Source code (zip)” or “Source code (tar.gz)” links as Windows installers. The [Releases page](https://github.com/imy096/ActinoScope/releases) will be updated when an approved, versioned software release is actually published with its installation guide and exact SHA-256 checksum.

## Research integrity

Genome annotations, BGC predictions, enzyme assignments and natural-product hypotheses are **computational evidence**, not demonstrated biochemical activities or experimentally confirmed compounds. Researchers should report the input assembly, software versions, selected tools, parameters, reference databases and evidence limitations. ActinoScope is **not for clinical or diagnostic use**.

## Licensing and ownership status

The default branch currently contains a proprietary research-use license document for software packages explicitly designated as distributed under those terms. A proposed v1.1 source-available non-commercial research and education license is under [draft PR #1](https://github.com/imy096/ActinoScope/pull/1) and is not yet effective. See the [current license document](ACTINOSCOPE_RESEARCH_USE_LICENSE.md) and [proposed v1.1 draft](https://github.com/imy096/ActinoScope/blob/licensing-model-v1-1-draft/ACTINOSCOPE_RESEARCH_USE_LICENSE.md). The proposed non-commercial restriction means it must not be described as OSI-approved open source. The final rights holder, contributor permissions, institutional/contractual position, third-party licenses and journal compatibility require resolution before a public software distribution.

The developer is **Imene Maallem**. The stated research affiliation is **FLORET Center for Advanced Genomics and Bioinformatics Research, Nigeria**; affiliation alone does not establish institutional ownership, sponsorship or endorsement.

No DOI, code-signing certificate, public installer or general scientific validation is claimed at this stage.
