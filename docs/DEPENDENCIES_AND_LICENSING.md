# ActinoScope — dependencies, licenses and redistribution guidance

**Status:** Distribution-readiness checklist for an unpublished private Beta 1 candidate. The proposed non-commercial research license is a draft and is not yet effective.

## Software distribution is not the same as installation

The currently tested ZIP contains the Windows launcher, an ActinoScope Python wheel, 36 dependency wheels, installation scripts and hash metadata. It **does not** bundle WSL2 Ubuntu, the Linux scientific executables, or their large scientific reference databases.

These scientific resources are typically installed separately by users or provisioned by institutional infrastructure.

## External components to review

| Component | Role | Check before public release |
| --- | --- | --- |
| Python 3.11 | Runtime used for isolated Windows installation | Supported platform and redistribution claims |
| Streamlit | Local browser UI | Version, license notices and vulnerabilities |
| Biopython, NumPy, pandas, PyArrow, Pillow, PyYAML, etc. | Application dependencies | Exact wheel inventory, source/license notices and security review |
| Bakta | Bacterial genome annotation | Correct executable, compatible database release and tool/database licensing |
| antiSMASH | BGC analysis | Correct version, prepared databases, and third-party data/licensing requirements |
| GECCO | BGC analysis option | Environment, tool and data licensing |
| BLAST+, MMseqs2, MAFFT, IQ-TREE2, HMMER | Comparative analysis and homology tools | Tool compatibility, licenses and dataset provenance |
| BiG-SCAPE | Optional BGC family grouping | Optional installation and scientific acceptance; not part of the validated core |
| C# Windows launcher | Opens local application | Provenance, runtime dependencies and signing/reputation checks |

**This is an audit checklist, not a declaration that any specific component or its data may be redistributed.** Check actual license files/version-specific conditions from the corresponding upstream publishers. Do not assume research-use availability automatically permits bundling, repackaging or commercial distribution.

## Proposed ActinoScope licensing model

The developer's selected direction is **source-available software for non-commercial research and education, with prior written permission required for every commercial use**.

The proposed policy is documented in [ActinoScope Non-Commercial Research and Education License](../ACTINOSCOPE_RESEARCH_USE_LICENSE.md). Its version 1.1 text is a **draft for review, not an operative license**.

The intended non-commercial permission covers eligible individual researchers, academic and educational institutions, public research bodies, and non-profit organizations when their use is solely for internal research, teaching, education, or evaluation and is not performed for or primarily intended to benefit a commercial entity.

**Commercial permission is required before use begins** by pharmaceutical, biotechnology, contract-research, consulting, and other for-profit organizations. This includes internal research, feasibility studies, trials, evaluation, sponsored or commissioned work, product or service development, commercial integration, paid services, and redistribution. A no-fee trial is not automatically non-commercial.

ActinoScope is intended as downloadable, locally installed Windows desktop software. Its graphical interface runs locally and its scientific workflows depend on separately configured local/WSL tools and databases. **No hosted online analysis service is part of the current project scope.** Any future change to that scope would require a separate owner decision, licensing review and service-specific terms.

This model is **not OSI-approved open source** because it restricts commercial use. Use “source-available for non-commercial research and education”, not “open source”, unless the licensing decision changes to an OSI-approved license.

The current default-branch license remains applicable until a final approved license is merged and included in a designated release. Do not treat the draft or a public GitHub repository as authorization to use, redistribute, host, or commercialize an unreleased package.

The developer identifies **Imene Maallem** as author and FLORET Center as a **research affiliation**, not necessarily owner. Confirm all contributor, employment, institutional, and third-party rights before publication or distribution.

## Release audit

Before release:

1. Establish author/ownership details and any applicable contractual restrictions.
2. Obtain confirmation that all contributors have granted the necessary rights.
3. Approve a final license and specify exactly which source and binary artifacts it covers.
4. Capture a complete Software Bill of Materials (SBOM) and licenses for the **exact** shipped versions.
5. Verify external tool/database licenses and make clear whether users must obtain them independently.
6. Verify checksum and malware/security inspection of final package.
7. Verify accurate public instructions, limitations and support policy.
8. Confirm that the final installer, documentation and release notes accurately describe a local Windows desktop application and do not imply that scientific tools or databases are bundled when they are not.

See [Release readiness](RELEASE_READINESS.md) and [Windows installation](INSTALL_WINDOWS.md). Obtain qualified legal review of the final license and ownership position before public source or binary distribution.
