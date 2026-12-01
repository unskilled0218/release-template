# Goal

## Command

- Update script to update version and create docs when release
  - VERSION
  - scripts/release.json
  - docs/release/<version>.md
    - Use commit history since last release

- rule
  - update minor and reset patch after rlease
  - Only user can update major
    - ex) release with `0.5.34` then update version to `0.6.0`

## Goal

Release the version in `VERSION`. Generate `docs/release/<version>.md` from commits since the previous release and point `scripts/release.json` at those notes for publication. After a successful release, increment the minor version in `VERSION` and reset the patch to zero. For example, publish and document `0.5.34`, then set `VERSION` to `0.6.0`. Only the user changes the major version.

## Suggestions

Make the version bump happen exactly once per published release, including when a release is retried.
