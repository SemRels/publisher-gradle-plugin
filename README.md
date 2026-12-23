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
`semrel-plugin-publisher-gradle-plugin`. semrel starts the binary and talks to
it over the semrel gRPC plugin protocol (see [Protocol](#protocol)). Install the
binary in `~/.semrel/plugins/` or anywhere on your `$PATH`.

## Protocol

This plugin speaks only the semrel gRPC plugin protocol
([ADR-001](https://github.com/SemRels/semrel/blob/main/docs/adr/ADR-001-grpc-plugin-transport.md),
hashicorp/go-plugin) and implements the `PublisherPlugin` service. It requires
a semrel core with gRPC plugin support
([SemRels/semrel#432](https://github.com/SemRels/semrel/pull/432)); the legacy
env/stdout/exit-code protocol is no longer supported.

Running the binary directly prints a hint and exits with code `2`;
`--version` prints the plugin name and version. `Publish` returns the published
project as `<project-path>@<version>` in `published`.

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
passes `args` to the plugin in the gRPC release context. You can also set the
environment variable shown in the table directly (for example in your CI
environment); `args` take precedence over the environment variable.

| Argument | Environment variable | Required | Description | Default |
| --- | --- | --- | --- | --- |
| `dir` | `SEMREL_PLUGIN_DIR` | Optional | Project directory; must contain an executable `gradlew`. | `.` |
| `project` | `SEMREL_PLUGIN_PROJECT` | Optional | Absolute Gradle project path to publish, for example `:plugin`. `:` selects the root project. | root project |

## Credentials and behavior

Configure Plugin Portal credentials through `GRADLE_PUBLISH_KEY` and
`GRADLE_PUBLISH_SECRET` or Gradle properties, not command-line arguments.

Before publishing, Gradle evaluates the project and its `version` property is
compared with the release version. The build must not independently override the
publication version. Evaluation and publishing execute project build code. In
dry-run mode the plugin only checks the wrapper and previews the
command; it does not run Gradle or check the evaluated version.

## Release context used

The plugin reads the release context from the gRPC request, never from the
process environment:

| Field | Description |
| --- | --- |
| `version` | Release version; a leading `v` is removed. |
| `next_version` | Fallback for `version` when that is empty. |
| `dry_run` | When true the command is previewed instead of executed. |

## Testing

Call the plugin through semrel instead of running the binary directly:

```sh
semrel plugin call semrel-plugin-publisher-gradle-plugin --phase release \
  --version 1.2.3 --dry-run --arg dir=. --arg project=:plugin
```

## License

Apache-2.0

[plugin documentation]: https://www.semrel.io/plugins/publishers/publisher-gradle-plugin/
