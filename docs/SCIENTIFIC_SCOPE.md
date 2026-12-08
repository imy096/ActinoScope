# ActinoScope — scientific scope and validation status

ActinoScope is a local-first workspace for organizing bacterial genome projects, validating inputs, connecting selected computational tools and reviewing BGC/protein/reference evidence. The package is version 0.6.0.dev23 (Beta 1). Its current Windows RC2 is an internal candidate, not a public release.

## What the software is designed to support

- Raw bacterial genome FASTA input with Bakta annotation in the guided workflow.
- Prepared input using a genome FASTA, GFF3 and protein FASTA, with optional supplied antiSMASH GenBank.
- Optional antiSMASH and GECCO BGC prediction, and HMMER/Pfam evidence where the required tools and profiles/databases are configured.
- Project and job management, local input snapshots, manifests, logs and result exploration.
- Prepared-input normalization and evidence review.
- Advanced multi-strain project workflows, BGC comparison and MIBiG reference workflows where the relevant configuration, tools and reference data are available.
- Specialist sequence analysis and report-verification functions.

The presence of a module in the interface or source does not mean it has passed independent end-to-end acceptance. Optional modules have distinct prerequisites and validation states.

## Latest automated software verification

The latest portable regression workflow [48187214574](https://github.com/imy096/ActinoScope-Source/actions/runs/48187214574) completed successfully:

- Windows portable tests: **357 passed, 17 skipped**.
- Ubuntu portable tests: **363 passed, 11 skipped**.
- Raw-pipeline integration tests: **15 passed**.

Skipped tests remain skips and must not be counted as passes. Some historical installer tests require archived artifacts not included in the current source snapshot. Some WSL-helper tests run with mocked paths or are unavailable in the native Windows test context.

The Windows Internal RC2 packaging workflow also passed for its recorded source commit. It verified offline wheel installation/imports, local Streamlit health on loopback, PowerShell syntax, launcher compilation, 43 packaged-file checksums and clean GitHub-hosted Windows runner install/start/uninstall with preservation sentinels.

## What has not yet been scientifically accepted

- A complete fresh bacterial genome processed end-to-end through annotation, BGC prediction and downstream review on suitable hardware.
- Real WSL execution and compatibility of the target computer's installed tools and reference databases.
- Independent clean installation on a separate researcher's physical Windows computer.
- Native hmmscan execution through the current application as a fully accepted workflow.
- Independent acceptance of every optional specialist integration.
- Experimental confirmation of any predicted enzyme activity, pathway, metabolite production, chemical structure or novelty.

A successful dry run demonstrates execution planning, not scientific execution. A successful tool-version probe does not establish database completeness or compatibility. A checksum PASS establishes only file integrity for the files that were checked.

## Interpretation

antiSMASH/GECCO predictions, HMMER/Pfam hits, BLASTP/MIBiG similarity, cross-strain comparisons and domain/neighbourhood evidence should be interpreted within their stated inputs, algorithms, parameters and reference releases. They are prioritization and review evidence, not experimental confirmation.

A missing match is not proof of absence or novelty. A predicted BGC is not proof of a product. Similarity is not proof of experimentally validated orthology or enzyme function.

## Responsible use

ActinoScope is research software, not a clinical, diagnostic, regulatory or safety-critical decision system. Preserve input assembly identifiers, tool versions, database releases, parameters, manifests, logs, warnings and output checksums. Perform independent scientific review and experimental validation where appropriate.

See the [comprehensive researcher guide](HOW_USERS_CAN_USE_ACTINOSCOPE.md), [important warnings](IMPORTANT_WARNINGS.md) and [release-readiness record](RELEASE_READINESS.md).
