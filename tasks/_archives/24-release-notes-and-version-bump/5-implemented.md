# Implementation

The shipped schema 2 configuration publishes the current `VERSION` from a clean, synchronized `main`. The preparation commit contains generated notes under `docs/release/` and their configuration pointer. After publication and package verification, a second commit advances only `VERSION` to the next minor, patch zero. Both are pushed to `main`. Schema 1 keeps its manual behavior.

The script builds metadata commits using a private Git index. Each push checks the expected parent and confirms the exact remote tip before advancing the checkout. An immediate rerun at a verified bump has nothing to publish. See the [operator recovery steps](../../../docs/release-process.md#source-commit-recovery) for interruptions between remote acceptance and local fast-forward.

Verification: all 133 tests discovered at the start of the full run passed. All five automatic-release integration tests passed on the final implementation, including three added after discovery. These use temporary bare Git repositories and fake service ports. Bash syntax, `--validate`, documentation file links, and `git diff --check` also passed. No live publication or production source push was performed.
