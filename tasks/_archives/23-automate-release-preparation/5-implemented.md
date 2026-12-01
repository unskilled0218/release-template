# Implementation

Publication inspects Buildx before source verification. If a readable platform list lacks AMD64 or ARM64, publication runs the binfmt installer once on the selected Docker host and inspects the builder again. Failed setup or unconfirmed platform support stops publication. Validation remains local.

Updated the platform guide, diagnostics, and template metadata for 0.8.0. Version selection and release-note generation are not automated.

## Verification

- Bash syntax checks, `./scripts/release.sh --validate`, and `git diff --check` passed.
- The full test run passed 129 of 130 cases. One fixture appended an ignore pattern to a file without a trailing newline; its secret file was therefore untracked rather than ignored. Fixed the fixture separator and reran the failing case successfully.
- All five focused platform checks passed, including the failed-reinspection case added after full-suite discovery. No live Docker operation or publication was performed.
