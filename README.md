# publisher-gradle-plugin

[![Latest Release](https://img.shields.io/github/v/release/SemRels/publisher-gradle-plugin?label=version&color=blue)](https://github.com/SemRels/publisher-gradle-plugin/releases/latest)
[![CI](https://github.com/SemRels/publisher-gradle-plugin/actions/workflows/ci.yml/badge.svg)](https://github.com/SemRels/publisher-gradle-plugin/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/SemRels/publisher-gradle-plugin)](LICENSE)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/SemRels/publisher-gradle-plugin/badge)](https://scorecard.dev/viewer/?uri=github.com/SemRels/publisher-gradle-plugin)
[![REUSE status](https://api.reuse.software/badge/github.com/SemRels/publisher-gradle-plugin)](https://api.reuse.software/info/github.com/SemRels/publisher-gradle-plugin)

Publishes one Gradle project to the Gradle Plugin Portal using its `gradlew`
wrapper and `publishPlugins` task. Java, the wrapper, and the Gradle Plugin
Publish plugin must be configured beforehand.

This plugin is distributed as the standalone Go binary
`semrel-plugin-publisher-gradle-plugin`. Semrel executes the binary as a
subprocess, provides plugin configuration through `SEMREL_PLUGIN_*` environment
variables, provides release context through `SEMREL_*` environment variables,
reads standard output, and treats exit code `0` as success and any non-zero exit
code as failure. Install the binary in `~/.semrel/plugins/` or anywhere on your
`$PATH`.

## Installation

```sh
semrel plugin install @semrel/publisher-gradle-plugin
```

This installs the binary from the registry and records its checksums in
`.semrel.lock`. See the [plugin documentation] for configuration, prerequisites,
and dry-run behavior.

### Binary

```bash
go install github.com/SemRels/publisher-gradle-plugin/cmd/plugin@latest
```

### Docker

Pre-built, multi-platform images (linux/amd64, linux/arm64) are published to the
GitHub Container Registry on every release:

```bash
docker pull ghcr.io/semrels/publisher-gradle-plugin:latest
```

The image contains only the plugin binary (distroless, no shell, Java or
Gradle), so it cannot run the project's `gradlew`. Use the native binary in an
environment where the project builds, or use the image as a base for your own
image that adds a JDK.

Images are signed with [cosign](https://github.com/sigstore/cosign) and include
a full SBOM attestation. Verify the signature:

```bash
cosign verify ghcr.io/semrels/publisher-gradle-plugin:latest \
  --certificate-identity-regexp 'https://github.com/SemRels/publisher-gradle-plugin/.github/workflows/container.yml.*' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

## Configuration

```yaml
plugins:
  - uses: "@semrel/publisher-gradle-plugin"
    phase: release
    args:
      dir: .
      project: ":plugin"
```

## Options

Every option can be set as an entry under `args` in `.semrel.yaml`. semrel
passes each entry to the plugin as the environment variable shown in the table,
so you can also set that variable directly (for example in your CI environment)
instead of using `args`.

| Argument | Environment variable | Required | Description | Default |
| --- | --- | --- | --- | --- |
| `dir` | `SEMREL_PLUGIN_DIR` | Optional | Project directory; must contain an executable `gradlew`. | `.` |
| `project` | `SEMREL_PLUGIN_PROJECT` | Optional | Absolute Gradle project path to publish, for example `:plugin`. `:` selects the root project. | root project |

## Credentials and behavior

Configure Plugin Portal credentials through `GRADLE_PUBLISH_KEY` and
`GRADLE_PUBLISH_SECRET` or Gradle properties, not command-line arguments.

Before publishing, Gradle evaluates the project and its `version` property is
compared with the release version. The build must not independently override the
publication version. Evaluation and publishing execute project build code. With
`SEMREL_DRY_RUN=true` the plugin only checks the wrapper and previews the
command; it does not run Gradle or check the evaluated version.

## `SEMREL_*` release context used

| Variable | Description |
| --- | --- |
| `SEMREL_VERSION` | Release version; a leading `v` is removed. |
| `SEMREL_NEXT_VERSION` | Fallback for `SEMREL_VERSION` when that is empty. |
| `SEMREL_DRY_RUN` | Boolean (`true`/`false`); when true the command is previewed instead of executed. |

## License

Apache-2.0

[plugin documentation]: https://www.semrel.io/plugins/publishers/publisher-gradle-plugin/
