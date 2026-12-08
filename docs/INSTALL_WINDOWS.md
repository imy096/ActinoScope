# ActinoScope — Windows installation and prerequisites

**Application line:** Beta 1, version 0.6.0.dev23  
**Distribution state:** The current Windows Internal RC2 is a private test candidate. No approved public installer or general-availability release is available from this repository.

## Download status

Do not download or redistribute the private RC2 artifact. Do not use an old draft/pre-release package as though it were the current candidate. The GitHub-generated “Source code (zip)” and “Source code (tar.gz)” links are repository snapshots, not Windows installers.

When an approved release is published, obtain the explicitly named Windows installation archive from the official [Releases page](https://github.com/imy096/ActinoScope/releases). Follow the installation guide shipped with that exact release and verify the SHA-256 checksum for the downloaded ZIP. Do not substitute an application-wheel checksum or an artifact-store digest for the ZIP checksum.

## Intended system requirements

- 64-bit Windows 10 or Windows 11.
- A writable user account and sufficient free storage.
- An isolated Python 3.11 runtime is used by the current Windows candidate. The internal installer can bootstrap the official Python runtime if needed; exact prerequisites will be stated in the approved release notes.
- WSL2 with an Ubuntu distribution for supported Linux-based scientific tools.
- Separate installations of the tools and reference databases required by the selected analysis modules.
- Adequate RAM and disk space. 16 GB RAM is a planning baseline for many genome-scale workflows, not a guarantee that every analysis will complete.

## External scientific dependencies

The Windows application package does not include WSL2/Ubuntu, Bakta, antiSMASH, GECCO, BLAST+, HMMER/Pfam, MMseqs2, MAFFT, IQ-TREE2, BiG-SCAPE or their large reference databases.

Users must install and configure the components needed for their selected workflow and follow each upstream project's license, database-access and citation requirements. Executable detection alone does not prove that a reference database is complete or compatible.

## Local operation and data

ActinoScope starts a local Streamlit interface in the browser. The intended address is 127.0.0.1, normally on port 8501. Do not expose that port to the internet, public networks or unauthenticated tunnels.

The default workspace is the “ActinoScope Projects” folder inside the Windows user's home directory. Confirm the actual workspace path shown in the application. Back up valuable research projects independently.

## Acceptance limitations

The current development process has passing automated Windows and Ubuntu regression jobs, raw-pipeline integration tests and a Windows packaging workflow that checks installation, local GUI startup, archive integrity and uninstallation on a clean GitHub-hosted Windows runner.

These tests do not replace:
- Installation on an independent user's physical computer.
- Real WSL execution with the user's scientific tools.
- Reference-database completeness and compatibility checks.
- A complete new-genome annotation-to-BGC scientific run on suitable hardware.
- Final software ownership, licensing, dependency and distribution approval.

See [release readiness](RELEASE_READINESS.md) before relying on the software for research.
