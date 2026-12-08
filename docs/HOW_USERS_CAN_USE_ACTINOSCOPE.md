# ActinoScope — researcher user guide

**Application line:** Beta 1, package version 0.6.0.dev23  
**Current distribution state:** Internal Windows RC2 candidate; no approved public installer or general-availability release.  
**Repository:** This public repository contains documentation and release information. The development source is maintained separately in a private repository.

> This guide explains the intended application workflow and the capabilities visible in the current source. It is not permission to download or redistribute an internal build, and it is not a claim that every scientific module has passed end-to-end validation.

## 1. What ActinoScope is

ActinoScope is a local-first bioinformatics research workspace for bacterial genome projects. It helps researchers organize genome inputs, select supported computational analyses, inspect biosynthetic gene-cluster (BGC) and protein/domain evidence, compare prepared strain datasets, and retain technical provenance for each run.

The graphical interface is displayed in a web browser, but the application is intended to run locally on the researcher's Windows computer. The Python/Streamlit process, project files and configured command-line analyses run on that computer or in its configured WSL environment. It is not a hosted multi-user analysis service.

ActinoScope is an orchestration, project-management and evidence-review layer. It does not replace the underlying scientific programs or their reference databases. Depending on the selected workflow, users may configure tools such as Bakta, antiSMASH, GECCO, BLAST+, HMMER/Pfam, MMseqs2, MAFFT, IQ-TREE2 and BiG-SCAPE.

ActinoScope is not a preloaded genome catalogue. Researchers supply their own genome assemblies, annotation files and permitted reference resources.

## 2. What the application can help you do

### 2.1 Genome input and annotation

- Accept a bacterial genome FASTA file in the guided workflow.
- Use a raw-genome route in which Bakta is the required annotation stage.
- Use a prepared-input route with existing genome FASTA, GFF3 and protein FASTA files.
- Reuse supplied antiSMASH GenBank annotations in prepared mode when selected.
- Validate input consistency and normalize prepared gene/BGC records for downstream review.

### 2.2 BGC and protein evidence

Depending on the selected modules and configured tools, ActinoScope can organize or inspect:

- antiSMASH BGC predictions.
- GECCO independent BGC predictions.
- HMMER profile-search and Pfam-domain evidence.
- Protein similarity and reference-comparison evidence.
- BGC-associated protein tables, genomic neighbourhoods and cross-caller review.
- MIBiG reference-screening and natural-product context reports where the required local references and configuration are available.

A predicted region, domain match or similarity hit is a computational observation. It does not prove that a pathway is expressed, an enzyme is active, or a compound is produced.

### 2.3 Comparative and specialist workflows

The advanced project workflow supports configured multi-strain projects and can connect to comparative BGC, MIBiG, curated-reference, BiG-SCAPE and sequence-analysis steps. Standalone specialist tools include MMseqs2 protein clustering and MAFFT plus IQ-TREE2 protein phylogeny.

These specialist workflows have their own input, executable, reference-database and hardware requirements. They are not all part of the simple guided upload form, and their presence in the interface does not mean every optional integration has passed independent end-to-end acceptance.

### 2.4 Reproducibility and project review

The software records project/run configuration, input and output references, tool steps, logs and manifests. Applicable workflows can record SHA-256 checksums and provide read-only inspection or verification of saved reports. A checksum PASS establishes file-integrity consistency for the checked files; it does not establish biological correctness.

## 3. Availability and how to obtain the software

At present, the public GitHub repository provides documentation, not an approved public installer.

- Read the [project README](../README.md), [scientific limitations](IMPORTANT_WARNINGS.md), [installation requirements](INSTALL_WINDOWS.md) and this guide.
- The current Windows Internal RC2 artifact is held in the private development repository and must not be treated as a public download.
- Do not use an old draft/pre-release archive as though it were the current RC2.
- Do not treat GitHub's automatically generated “Source code (zip)” or “Source code (tar.gz)” links as a Windows installer.
- When an approved public distribution is published, the maintainer will attach the exact Windows installation archive, installation guide, release notes and matching SHA-256 checksum to the official [GitHub Releases page](https://github.com/imy096/ActinoScope/releases).

A public repository page is not itself a downloadable application, and a GitHub Release is not a cloud-hosted version of ActinoScope.

## 4. Computer and scientific prerequisites

The current Windows distribution candidate is designed for:

- 64-bit Windows 10 or Windows 11.
- A writable user account and sufficient free storage.
- An isolated Python 3.11 runtime supplied by the internal Windows candidate. The internal installer may need internet access to bootstrap the official Python runtime if it is not already available.
- WSL2 with an Ubuntu distribution for the Linux-based scientific tools used by a selected workflow.
- Separately installed scientific executables and compatible reference databases.

The Windows package does not bundle WSL2/Ubuntu, Bakta, antiSMASH, GECCO, BLAST+, HMMER, MMseqs2, MAFFT, IQ-TREE2, BiG-SCAPE or their large scientific databases. Each external component and database remains subject to its own version, license, access and citation requirements.

For planning, 16 GB RAM is a reasonable baseline for many genome-scale workflows, not a guarantee. Actual requirements depend on genome size, tool settings, database size, threads and available memory. Large databases can require many gigabytes of disk space.

## 5. Understanding the main interface

The current interface has five primary navigation areas:

| Area | Purpose |
| --- | --- |
| Projects | Browse projects saved in the local workspace. |
| Start Analysis | Begin the guided genome-analysis workflow. |
| Reports | Browse report collections already present on the computer. |
| Verification | Run applicable read-only checks on existing reports and recorded files. |
| Documentation | Open the built-in help and module descriptions. |

The “More scientific tools” section provides additional pages:

- Run monitor — inspect queued, running, completed or failed jobs and their logs.
- Enzyme discovery — review protein/domain evidence and available enzyme-priority tables.
- Natural products — inspect BGC and reference-context evidence.
- Modules & workflows — view the available workflow families and their prerequisites.
- Advanced tools — access specialist project, comparison, evidence-review and sequence-analysis functions.
- About and Help / How to use — review the application's scope and built-in guidance.
- Projects & runs — explore saved project runs and associated evidence.

The project selector and search field in the header refer to local projects. They do not search a remote database or upload project files to GitHub.

**Important about Reports:** a fresh installation may have no previous report collections to show. Some development computers contain historical MA15 reports. Those are pre-existing research outputs on that computer, not bundled demonstration results and not evidence generated from a new user's genome.

## 6. Guided workflow: from genome files to a run

The guided form is designed around one strain at a time. Multi-strain projects use the advanced YAML project workflow.

### Step 1 — Start a new analysis

Open Start Analysis and choose Start a New Analysis or Import data. Confirm that you are working in the correct local project workspace.

The default workspace is the “ActinoScope Projects” folder inside the current Windows user's home directory. The form displays the actual path and allows the researcher to choose another local folder.

### Step 2 — Name the project and strain

Provide:

- A project name.
- A strain identifier.
- A genome assembly with known provenance.
- The organism, strain, assembly accession/version and source in the project's accompanying records.

Use an input file that you are authorized to analyse. Preserve the original assembly and its provenance.

### Step 3 — Choose the annotation source

There are two guided input modes.

**Raw genome — annotate with Bakta**

- Supply a genome FASTA file.
- Bakta annotation is required by the guided raw-genome route.
- Configure the Bakta executable and compatible database.
- Select any additional supported modules that are appropriate for the project.

**Prepared annotations — use existing files**

- Supply the genome FASTA.
- Supply the existing GFF3 annotation.
- Supply the matching protein FASTA.
- Optionally supply an antiSMASH GenBank file if you want the guided workflow to reuse those BGC annotations.
- Bakta is not run in prepared mode.

The genome, GFF3 and protein FASTA must refer to the same assembly/annotation set. Do not combine files from unrelated assemblies or versions.

### Step 4 — Select analysis modules

The guided form exposes the following choices:

| Module | Role | Additional requirement |
| --- | --- | --- |
| Bakta | Genome annotation in raw mode | Bakta executable and compatible database |
| antiSMASH | BGC prediction or reuse of supplied BGC annotations | antiSMASH executable/database in raw mode; GenBank input when reusing prepared results |
| GECCO | Independent BGC prediction | GECCO executable and its configured environment |
| Pfam hmmscan | Proteome-wide profile-database scan | Prepared/pressed Pfam database base path |
| HMMER hmmsearch | Search proteins against selected curated HMM profiles | Curated HMM profile file |

The guided form checks key input and configuration requirements before submission. Do not enable a module unless its required files, executable and database are available and appropriate for the selected input mode.

The advanced workflow contains further specialist functions, including configured BLASTP/MIBiG comparisons, BiG-SCAPE and standalone sequence analyses. These should be used only after their specific prerequisites and validation status have been checked.

### Step 5 — Configure tools and resources

Use the advanced tool-configuration disclosure only when you know the required executable and database paths. Windows installations that invoke Linux tools through WSL may need an explicit command prefix and WSL path mode.

Do not copy a developer's personal WSL username, home directory, drive letter, environment path or database location into your own configuration. Use paths from your own computer and verify them before submitting a run.

Choose a thread count appropriate for your hardware. More threads do not guarantee faster execution if memory or disk I/O is the limiting factor.

### Step 6 — Submit the run deliberately

Review the project name, strain identifier, input files, selected modules, workspace and tool configuration.

The guided form does not start analysis merely because files are uploaded or checkboxes are selected. A run is submitted only when the researcher explicitly presses the launch/submit control.

Uploaded inputs are copied into a new timestamped input folder. The workflow is designed to avoid overwriting existing scientific results.

### Step 7 — Monitor the job

Open Run monitor to inspect the submitted job and its state. Depending on the workflow, the job may be queued, starting, running, completed, failed or cancelled.

Review the log and manifest for the actual steps that ran. A planned/dry-run step is not an executed tool. A partial or review-required result must not be reported as a completed scientific analysis.

Failed or interrupted jobs may be retried as a new run where the job manager permits it. A retry should be reviewed as a separate run; do not assume that partial outputs from the previous attempt are complete.

### Step 8 — Inspect and verify outputs

Use Projects & runs to locate the project manifest and reviewable artifacts. The result explorer can preview supported tables, JSON and text files and download the original artifact where the in-browser size limit permits.

Typical files, when generated by the selected workflow, include:

- run_manifest.json — run status, inputs, configured tools, execution steps and provenance.
- discovery_summary.json — summary of the generated discovery report.
- discovery_candidates.tsv — candidate evidence table.
- enzyme_domain_evidence.tsv — protein/domain evidence.
- enzyme_neighborhoods.tsv — genomic-neighbourhood context.
- Caller-specific and normalized tables, logs, project manifests and checksum records.

Not every run produces every file. Use the manifest and actual output directory to determine which modules executed and which outputs exist.

## 7. Specialist workflows and terminology

### 7.1 HMMER: hmmsearch and hmmscan

These are different modes and should not be confused:

- hmmsearch uses a selected HMM profile set against protein sequences.
- hmmscan scans protein sequences against a profile-HMM database such as Pfam.

The required input database/profile differs. Preserve the HMMER version, database release, threshold mode and command log. A profile hit is domain evidence, not proof of enzyme activity.

The current source also supports importing an externally completed HMMscan domtblout into a separate derived report for review. That operation is designed to preserve the source run; the imported output must still be checked against the correct protein FASTA and its provenance.

### 7.2 MIBiG and natural-product context

MIBiG comparison requires a compatible local reference release and the appropriate input/configuration. A similarity match can help prioritize a candidate for review. It does not establish that the user's organism produces the reference compound or that the pathway is complete.

A missing match is not proof of novelty. Reference coverage, release version, thresholds and input scope all affect the result.

### 7.3 Multi-strain comparison

The guided form handles one strain. To compare multiple strains, use the advanced project workflow with a YAML configuration defining each strain, its prepared inputs, tools, references and output directories.

Comparative protein similarity, reciprocal-best-hit relationships, gene order and BGC feature profiles are evidence layers. They do not by themselves establish experimentally validated orthology or identical biological function.

### 7.4 BiG-SCAPE

BiG-SCAPE is an optional specialist BGC-family/network workflow. It requires suitable antiSMASH region/cluster input and its own configured dependencies, including the relevant Pfam resource. It is not automatically enabled by the guided form and should not be described as a validated core feature without separate acceptance.

### 7.5 MMseqs2 and protein phylogeny

- MMseqs2 clustering groups proteins according to configured sequence-identity and coverage settings.
- MAFFT plus IQ-TREE2 provides a protein alignment and phylogenetic inference workflow.
- The phylogeny input should be a selected homologous protein set, with at least three sequences, not an arbitrary mixed proteome.

Record the input selection, parameters, software versions and logs.

### 7.6 Verification and provenance

Verification pages and CLI inspection commands can check saved files, recorded hashes, manifests and report completeness. Read-only verification does not rerun the scientific workflow.

A PASS applies only to the named check. It does not certify the scientific assumptions, reference database quality, enzyme activity, compound identity or biological interpretation.

## 8. Command-line reference

The installed Python package also exposes the actino-bgc command-line interface. The exact command availability depends on the installed package and configured environment.

Common command families include:

| Command | Purpose |
| --- | --- |
| actino-bgc doctor | Probe configured external tools and versions. |
| actino-bgc doctor --wsl --wsl-distribution Ubuntu | Also probe the configured WSL distribution. |
| actino-bgc validate --config PROJECT.yaml | Validate configured strain inputs. |
| actino-bgc normalize --config PROJECT.yaml | Validate and normalize prepared annotation inputs. |
| actino-bgc run --config PROJECT.yaml --dry-run | Build a per-strain execution plan without running external tools. |
| actino-bgc project-run --config PROJECT.yaml --dry-run | Plan a multi-strain project workflow. |
| actino-bgc inspect-run --run-dir RUN_FOLDER --verify-hashes | Inspect a run and recompute recorded file hashes. |
| actino-bgc report --run-dir RUN_FOLDER | Rebuild supported reports from an existing run. |
| actino-bgc mmseqs-cluster ... | Run configured MMseqs2 protein clustering. |
| actino-bgc phylogeny ... | Run configured MAFFT/IQ-TREE2 protein phylogeny. |

Use the installed command's --help output for the exact arguments and options. A dry run is a plan, not a completed analysis. A doctor report is an executable/version probe, not a database-compatibility test.

## 9. Interpreting results responsibly

Keep these distinctions clear:

- Annotation is a computational prediction of gene features and functions.
- antiSMASH and GECCO report predicted BGC regions under their respective algorithms and settings.
- HMMER/Pfam matches provide profile/domain evidence.
- BLASTP and MIBiG matches provide sequence-similarity/reference context.
- Cross-strain similarity and gene-order evidence help organize comparisons.
- A report-verification PASS establishes only the technical checks performed.

None of these alone demonstrates transcription, translation, enzyme activity, substrate specificity, pathway expression, metabolite production, chemical structure or novelty.

No-hit results are not biological negatives. A BGC prediction is not proof of a compound. A similarity match is not proof that the same product is made. Independent biological and, where relevant, experimental validation is necessary before making strong claims.

ActinoScope is not for clinical diagnosis, treatment selection, clinical decision-making or safety-critical use.

## 10. Data, privacy and security

- The intended GUI endpoint is local loopback, normally 127.0.0.1. Do not expose the Streamlit port to the internet, public networks or unauthenticated tunnels.
- Project inputs and outputs are stored locally in the configured workspace by default. They are not automatically synchronized to GitHub.
- Treat unpublished genomes, assemblies, metadata and results as potentially confidential.
- Do not upload restricted data to public issues, screenshots, shared folders or third-party services without permission.
- Check the network and data-handling behaviour of external tools and databases independently; “local-first” does not mean every third-party tool is necessarily offline.
- Back up important projects and outputs. A checksum manifest is not a backup.
- Do not post passwords, tokens, private file paths or confidential research data in public support requests.

## 11. Troubleshooting

| Problem | What to check |
| --- | --- |
| No public download is visible | No public installer has been approved yet. Read the release page for an actual published release; do not use draft assets or source-code ZIPs as installers. |
| Local browser does not open | Confirm the launcher is running and check whether another process is using port 8501. Use only the local 127.0.0.1 address. |
| FASTA upload is rejected | Check that the file is non-empty, has a FASTA header beginning with >, is a supported FASTA suffix and is not a damaged gzip file. |
| Prepared input is rejected | Confirm that genome FASTA, GFF3 and protein FASTA are all supplied and belong to the same assembly/annotation. |
| Bakta is unavailable | Check the configured command, WSL distribution, environment and compatible Bakta database. |
| antiSMASH or GECCO is unavailable | Check that the selected tool is installed in the configured native/WSL context and that its command prefix and database are correct. |
| Pfam hmmscan reports a missing database | Supply the correct pressed Pfam database base path and verify the database files. |
| hmmsearch reports missing profiles | Supply the curated HMM profile file expected by the selected workflow. |
| Tool version probe passes but analysis fails | A version probe does not validate database completeness, compatibility, memory requirements or correct output generation. Inspect the run log and manifest. |
| Run is DRY_RUN_PLANNED, QC_ONLY or REVIEW_REQUIRED | Do not call it a completed full scientific analysis. Inspect the manifest, validation warnings and executed steps. |
| Results are incomplete or a job failed | Preserve the run directory and logs, inspect failed steps and missing outputs, and retry only as a new run where appropriate. |
| Verification reports a mismatch | Stop interpretation of that report, preserve the original files and investigate the exact input/output hashes and provenance. |

For a support request, include the application version, Windows/WSL versions, hardware summary, selected modules, external tool/database versions and a sanitized log. Never attach confidential genome files or credentials to a public issue.

## 12. Citation and reporting

When an approved version is available, cite the exact ActinoScope version used and identify the input genome assembly, selected modules, software versions, reference database releases, parameters and relevant run identifiers. Cite the actual upstream scientific tools and databases used in the analysis.

No DOI or peer-reviewed software validation is claimed unless an official record is published. See the [citation information](../CITATION.cff) and the [citation guide](CITATION.md) and [scientific scope](SCIENTIFIC_SCOPE.md).

## 13. Current validation status

The latest private development work includes passing automated Windows and Ubuntu portable regression jobs [48187214574](https://github.com/imy096/ActinoScope-Source/actions/runs/48187214574), raw-pipeline integration tests, and a Windows packaging workflow that exercises installation, local GUI startup, checksums and uninstallation on a clean GitHub-hosted Windows runner.

These checks are useful but have limits. They do not replace installation on an independent user's computer, real WSL execution, scientific database compatibility checks or a complete new-genome end-to-end analysis on suitable hardware. Optional integrations also have different acceptance states.

The internal Windows RC2 remains a private candidate. No public installer, stable general-availability release or permission to redistribute the internal artifact is granted by this documentation. See the [release-readiness record](RELEASE_READINESS.md) for the current gates.
