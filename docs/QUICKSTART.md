# ActinoScope — quick start

**Status:** Beta 1, version 0.6.0.dev23. The current Windows RC2 is an internal candidate. There is no approved public installer yet.

## Before you begin

Read the [full researcher user guide](HOW_USERS_CAN_USE_ACTINOSCOPE.md), [Windows requirements](INSTALL_WINDOWS.md) and [scientific limitations](IMPORTANT_WARNINGS.md).

Do not use an old draft/pre-release archive as though it were the current RC2. The private internal candidate is not a public download. The GitHub-generated “Source code (zip)” is not a Windows installer.

## First project workflow

When an approved installer is published:

1. Download the explicitly named Windows installation archive from the official [Releases page](https://github.com/imy096/ActinoScope/releases).
2. Verify the SHA-256 checksum for that exact archive and follow the instructions included with that release.
3. Start ActinoScope from its installed launcher. The graphical interface opens in a browser but is intended to remain local to your computer.
4. Open **Start Analysis** and choose **Start a New Analysis**.
5. Create a project name and strain identifier. Confirm the local project workspace shown in the form.
6. Choose **Raw genome** for a FASTA input that will be annotated with Bakta, or **Prepared** for a matching genome FASTA, GFF3 and protein FASTA set.
7. Select only the modules whose executables, reference databases and configuration have been checked.
8. Review all settings and explicitly submit the run. Uploading files or selecting modules alone does not start an analysis.
9. Monitor the job, inspect the run manifest and logs, and review the outputs actually generated.
10. Preserve the assembly accession/version, tool and database versions, parameters, warnings and output checksums.

## Important

- The guided form handles one strain. Multi-strain comparisons use the advanced YAML project workflow.
- A dry run is a plan, not an executed scientific analysis.
- A QC-only run is not a complete annotation/BGC workflow.
- BGC, enzyme and natural-product outputs are computational evidence, not experimental confirmation.
- Real WSL/database and complete new-genome scientific acceptance remain outstanding for the current candidate.
- Keep the local UI bound to 127.0.0.1. Do not expose it to a public network.

See the [full user guide](HOW_USERS_CAN_USE_ACTINOSCOPE.md) for the module map, prepared/raw inputs, outputs, specialist tools, troubleshooting and evidence interpretation.
