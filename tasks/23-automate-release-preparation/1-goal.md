# Goal

## Command

- Update script to run if playform is missing
  ```bash
  docker run --privileged --rm tonistiigi/binfmt --install amd64,arm64
  docker buildx inspect --bootstrap
  ```

- Update script to update version and create docs when release
  - VERSION
  - scripts/release.json
  - docs/release/<version>.md
    - Use commit history since last release

## Goal

- When Buildx reports that `linux/amd64` or `linux/arm64` is missing, have `scripts/release.sh` run the two commands above and verify both platforms before building.
- At release time, update `VERSION`, generate `docs/release/<version>.md` from commits since the previous release, and point `scripts/release.json` at those notes.

## Suggestions

Decide how the script selects the next version: accept an explicit version or apply a default bump.
