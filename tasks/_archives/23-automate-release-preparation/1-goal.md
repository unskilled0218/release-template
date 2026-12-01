# Goal

## Command

- Update script to run if playform is missing
  ```bash
  docker run --privileged --rm tonistiigi/binfmt --install amd64,arm64
  docker buildx inspect --bootstrap
  ```

## Goal

- When Buildx reports that `linux/amd64` or `linux/arm64` is missing, have `scripts/release.sh` run the two commands above and verify both platforms before building.

## Suggestions

Run binfmt setup only after a successful Buildx inspection reports a missing platform. A failed inspection may indicate a Docker connection problem.
