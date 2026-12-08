# ActinoScope changelog

## Beta 1 — 0.6.0.dev23 (internal Windows RC2 candidate; not publicly released)

- Added a Windows internal distribution candidate with an isolated Python 3.11 runtime, offline Python/UI wheelhouse, desktop/start-menu launcher and explicit-confirmation uninstaller.
- Added SHA-256 verification for the packaged files, archive-relative checksums, ZIP checksum sidecar and BUILD_INFO.json build provenance.
- Corrected the Streamlit 1.68 collapsed-sidebar control so the left navigation can be opened and closed while preserving the page header.
- Updated launcher behavior so an already-running local Streamlit service can still be opened in the local browser.
- Kept the default project workspace under the user's home directory, outside the removable application installation folder.
- Added a Windows distribution workflow that builds the package, checks offline imports and local GUI health, validates installer scripts, compiles the launcher, and exercises clean-runner install/start/uninstall with project-data preservation checks.
- The current portable regression workflow [48187214574](https://github.com/imy096/ActinoScope-Source/actions/runs/48187214574) passed: Windows 357 passed / 17 skipped; Ubuntu 363 passed / 11 skipped; raw-pipeline integration 15 passed.
- The current Windows Internal RC2 packaging workflow passed on its recorded source commit and generated a checksum-verified internal candidate archive.

### Still pending before public distribution

- Independent installation on a separate user's physical Windows computer.
- Real WSL execution and scientific tool/database compatibility acceptance.
- Complete new-genome annotation-to-BGC end-to-end scientific acceptance.
- Acceptance of optional integrations and remaining skipped-test disposition.
- Actual copyright-holder, contributor, institutional and third-party rights review.
- Effective distribution license, journal compatibility guidance and final security/distribution review.
- Approval and publication of an official GitHub Release.

The internal RC2 archive is not a public download and must not be redistributed. See [release readiness](docs/RELEASE_READINESS.md).
