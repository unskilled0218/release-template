# Container release template

- [Container release template](#container-release-template)
  - [Use](#use)
  - [Development](#development)

Publish one AMD64/ARM64 container image under the plain version tag and `latest` and link its package to a Gitea repository. If the builder lacks a target platform, publication runs a privileged emulation installer on the selected Docker host.

## Use

Follow [configuration and credentials](docs/bash-configuration.md). When copying the template, replace the sample Dockerfile, Git remote, and target/login settings in `scripts/release.json`. Store your token privately in `~/.config/token/git`.

```sh
./scripts/release.sh --validate
./scripts/release.sh
```

Use clean, already-pushed `main` and exclude other writers. The default workflow pushes generated release notes to `main`, publishes the current `VERSION`, then pushes the next minor version (for example, `0.5.34` becomes `0.6.0`). Only you change the major version. Read the [release checklist](docs/release-process.md) and [recovery rules](docs/bash-publication.md) first.

Only the Bash workflow is supported. It does not migrate old transactions, update itself, delete images, or reassign packages. Verification is local only; see [known limits](docs/bash-publication.md#known-limits).

## Development

Requires Bash and Python 3.11+ on Linux/POSIX. Publication also needs Git, curl, Docker Buildx, and filesystem locks. No jq, Node, or Python packages are needed.

```sh
python3 -B -m unittest discover -s tests -v
for script in scripts/*.sh; do bash -n "$script"; done
./scripts/release.sh --validate
```

`VERSION` identifies the next version to publish. After publication, `scripts/release.json` points to the notes for the version just released. See [verification](docs/verification.md), [image usage](docs/image-usage.md), and [platform preparation](docs/platform-preparation.md).
