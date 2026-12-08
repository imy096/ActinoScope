# ActinoScope — important warnings, limitations and responsible research use

**Status:** Beta 1, version 0.6.0.dev23. The current Windows RC2 is an internal candidate, not an approved public installer. Read this page before interpreting results or attempting to obtain the software.

## Scientific interpretation

ActinoScope is research software for organizing and reviewing computational evidence. Genome annotations, predicted biosynthetic gene clusters (BGCs), protein/domain matches, enzyme candidates and natural-product associations are hypotheses informed by algorithms and reference resources. They are not proof of gene expression, enzyme activity, pathway function, metabolite production, chemical structure or novelty.

- A predicted BGC does not prove that a metabolite is produced.
- A similarity match does not prove that the same compound is made.
- A missing database match does not establish novelty.
- A missing BGC prediction does not establish absence of a pathway.
- A QC-only run or dry run is not a completed annotation/BGC analysis.
- A tool-version probe does not establish database completeness, compatibility or scientific correctness.

ActinoScope is not for clinical diagnosis, treatment selection, clinical decision-making or safety-critical use. Independent scientific review and, where appropriate, experimental validation are required.

## Current automated verification

The latest portable regression workflow for the current source candidate completed successfully:

| Job | Result |
| --- | --- |
| Windows portable unit and mocked-tool integration tests | 357 passed, 17 skipped |
| Ubuntu portable unit and mocked-tool integration tests | 363 passed, 11 skipped |
| Raw-pipeline integration tests | 15 passed |

The skipped tests remain skips. They include historical installer tests whose versioned artifacts are not present in the current source snapshot, WSL-helper tests unavailable in the filtered/native Windows context, and operating-system-specific tests. Mocked WSL tests do not prove real WSL acceptance.

A Windows distribution workflow separately builds the offline application wheelhouse, checks installed imports and local GUI health, validates installer scripts, compiles the launcher, creates checksum/provenance files, and exercises installation/start/uninstallation on a clean GitHub-hosted Windows runner. This is packaging evidence, not scientific validation or proof of installation on every independent computer.

## Outstanding acceptance gates

- Installation and launch on an independent user's physical Windows computer.
- Real WSL execution with the user's configured scientific tools.
- Verification of the actual reference databases and their compatibility.
- A complete new-genome annotation-to-BGC run on suitable hardware, with output and scientific review.
- Acceptance of optional specialist integrations individually.
- Final security, dependency, copyright-holder and distribution-license approval.

Do not describe the current candidate as a fully validated general-release scientific product.

## Hardware and storage

Genome annotation, BGC prediction and reference comparisons can require substantial memory, CPU time and many gigabytes of storage. 16 GB RAM is a planning baseline for many genome-scale workflows, not a guarantee. Actual needs depend on the genome, selected tools, parameters, database versions and available resources.

Insufficient resources can cause long runtimes, swapping, failed jobs, incomplete output or full disks. Preserve logs and partial-run status; do not interpret incomplete output as a successful analysis.

## Installation, privacy and security

- No approved public installer is available yet. Use only an official, versioned release when one is published.
- Verify the exact downloaded ZIP's SHA-256 checksum against the checksum published for that release.
- The local UI is intended to bind to 127.0.0.1. Do not expose its port to the internet or public networks.
- Project inputs and outputs are stored locally in the configured workspace by default; they are not automatically synchronized to GitHub.
- Treat unpublished genomes and research results as potentially confidential.
- Check the network and data-handling behaviour of external tools independently.
- Keep backups of important projects. A checksum manifest is not a backup.

## Third-party tools, databases and licensing

The Windows package does not bundle WSL2/Ubuntu, scientific command-line tools or their reference databases. These components and data have separate licenses, access terms, security requirements and citation obligations. Their presence in the interface does not mean ActinoScope may redistribute them.

The public repository's current license terms and the proposed license draft must be read according to their stated status. A draft is not an effective license. The source-available non-commercial model is not an OSI-approved open-source license, and the applicable release terms must be finalized before a public software distribution.

## Reporting research

Retain:
- Genome accession, assembly version and quality notes.
- ActinoScope version and build identifier.
- Selected modules, command lines, parameters and thresholds.
- External tool versions and reference database releases.
- Run manifests, logs, warnings, errors and output checksums.
- Independent controls or validation evidence, where relevant.

Beta testing and successful software checks are not scientific certification.
