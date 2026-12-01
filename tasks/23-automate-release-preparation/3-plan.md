# Plan

1. Parse Buildx platform advertisements in the existing Python helper. In the Bash publication path, install `amd64,arm64` emulation once if a required architecture is absent. Bootstrap and check the same builder again before continuing.
2. Keep `--validate` local. Document the host change, its timing, and recovery in the release guides and diagnostics.
3. Exercise the publication path with fake Docker for ready, repaired, and still-incomplete builders. Run Bash syntax checks, configuration validation, and the release tests.
