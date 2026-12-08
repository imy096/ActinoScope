# ActinoScope — release readiness and acceptance record

**Report date:** 2026-12-09  
**Application version:** 0.6.0.dev23 (Beta 1)  
**Current Windows candidate:** Internal RC2  
**Public distribution decision:** **NO-GO — no approved public installer or general-availability release**

This record distinguishes automated software/packaging checks from scientific, portability, legal and distribution acceptance. A successful CI workflow does not certify a scientific result or authorize public redistribution.

## Repository and integration state

- Public documentation/distribution repository: [imy096/ActinoScope](https://github.com/imy096/ActinoScope).
- Development source repository: private [imy096/ActinoScope-Source](https://github.com/imy096/ActinoScope-Source).
- The Windows Internal RC2 changes were integrated by merging PR #7 into the private finalization branch only: [PR #7](https://github.com/imy096/ActinoScope-Source/pull/7).
- The separate author-review integration PR #5 remains a draft and unmerged. It is not a public software release or manuscript acceptance.
- The public repository contains documentation and release information; the current source remains private.

## Latest automated verification

### Portable regression workflow

Workflow [48187214574](https://github.com/imy096/ActinoScope-Source/actions/runs/48187214574) completed successfully on the current private finalization head (cc8ffca06f6775f8ced4d3fca63cd2c70bdb42d1):

| Job | Result |
| --- | --- |
| Windows portable unit and mocked-tool integration tests | **357 passed, 17 skipped** |
| Ubuntu portable unit and mocked-tool integration tests | **363 passed, 11 skipped** |
| Raw-pipeline integration tests | **15 passed** |

Skipped tests are not passes. They include historical installer tests whose matching versioned artifacts are not present in the current source snapshot, WSL-helper tests unavailable in the filtered/native Windows context, and operating-system-specific tests. Mocked WSL helpers do not establish real WSL execution.

### Windows distribution candidate

Windows distribution workflow [48184861975](https://github.com/imy096/ActinoScope-Source/actions/runs/48184861975) completed successfully on source commit:

14c21031f120650caf63778d68b0e16b25c5d055

The workflow passed:

- Application wheel build and offline wheelhouse installation/import checks.
- Presence of the Streamlit 1.68 sidebar visibility/clickability correction in the packaged wheel.
- Local GUI health on loopback.
- PowerShell installer/uninstaller syntax validation.
- Windows launcher compilation.
- Build provenance generation and archive checksum verification.
- Clean GitHub-hosted Windows runner installation, launcher start and uninstallation.
- Research-project preservation sentinel checks.

**Package integrity:** 43 manifest-listed files verified.  
**Internal artifact:** ActinoScope-Windows-Internal-RC2, artifact ID 16226839519.  
**ZIP SHA-256:** 47f768d271a877b6c4274af726fc9a429369a1ec5c3fa44522893a36806fec41.

The artifact is stored in the private source repository's GitHub Actions artifacts and is not a public download. The ZIP checksum is distinct from the GitHub artifact-store digest and from the application-wheel checksum.

## What the successful workflows establish

They provide evidence that the selected automated tests pass, the application wheel can be installed from the offline wheelhouse, the local GUI starts on loopback, the Windows installer scripts parse, the launcher compiles, packaged files match their recorded checksums, and the install/start/uninstall sequence works on the GitHub-hosted Windows runner.

They do **not** establish:

1. Installation and launch on an independent researcher's physical Windows computer.
2. Real WSL2/Ubuntu execution with the target user's installed tools and environments.
3. Completeness or compatibility of Bakta, antiSMASH, Pfam, MIBiG or other reference databases.
4. A complete new-genome annotation-to-BGC end-to-end scientific run on suitable hardware.
5. Native hmmscan execution through the current application as an accepted workflow.
6. Acceptance of every optional specialist integration, including BiG-SCAPE and all comparison paths.
7. Experimental confirmation of predicted enzymes, pathways, natural products, compound structures or novelty.
8. Completion of the actual owner-data antiSMASH/MIBiG audit against the frozen JSON/GenBank and canonical TSV files.
9. Security, legal, licensing, copyright or journal approval for distribution.

## Scientific and operational acceptance still required

Before making broader scientific claims:

- Run a permitted, documented bacterial genome through the intended core workflow on suitable hardware.
- Verify the actual Bakta and antiSMASH versions and databases used.
- Inspect the generated annotation, GenBank, BGC predictions, normalized tables, run manifests, logs, warnings and checksums.
- Review the results scientifically and document limitations.
- Test the real WSL commands and paths on the target user's computer.
- Test installation on a separate clean Windows machine.
- Accept or explicitly exclude optional modules individually.
- Keep QC-only, dry-run, mocked-tool and historical-report checks separate from full scientific acceptance.

A tool-version probe or the presence of database files is not a database compatibility test. A dry run is an execution plan, not an executed scientific result. A report-verification PASS is limited to the files and checks named in that report.

## Ownership, license and journal gates

The public repository's default branch contains the current license document. A proposed v1.1 source-available non-commercial research and education license is under [draft PR #1](https://github.com/imy096/ActinoScope/pull/1) and is **not effective**. Do not treat a draft as permission to use, distribute or modify an unreleased package.

The proposed non-commercial restriction is not an OSI-approved open-source license. The project must use accurate “source-available” wording if that proposal is adopted.

Before public source or binary distribution:

1. Confirm the actual copyright holder and all contributor rights.
2. Review employment, consultancy, institutional and other contractual IP obligations.
3. Obtain any required written institutional authorization; the stated research affiliation alone does not prove institutional ownership or endorsement.
4. Complete qualified legal review of the final license.
5. Audit the exact versions and licenses of bundled Python dependencies, launcher components and any third-party materials.
6. Confirm whether the target journal's software/data availability policy is compatible with the proposed source-access restrictions.
7. Obtain written editorial guidance on reviewer access during peer review and public source access after acceptance where required.
8. Include the effective license and required notices in every designated distribution archive.
9. Decide whether code signing is required for the intended Windows distribution.
10. Publish the final artifact only with its exact SHA-256 checksum, build provenance, installation instructions and limitations.

## Current decision

**Public release: NO-GO.** The automated software and packaging candidate has passed the latest recorded CI workflows, and the Windows RC2 has been integrated into the private finalization branch. The independent physical-PC test, real WSL/database acceptance, complete scientific end-to-end acceptance, actual-data audit, ownership/licensing approvals and journal-compatibility guidance remain unresolved.

The current artifact must remain internal. Do not advertise the project as a fully validated scientific product or distribute the internal RC2 ZIP publicly.
