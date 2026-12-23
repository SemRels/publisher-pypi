<!-- SPDX-License-Identifier: Apache-2.0 -->
<!-- SPDX-FileCopyrightText: 2026 The semrel Authors -->

# publisher-pypi

[![Latest Release](https://img.shields.io/github/v/release/SemRels/publisher-pypi?label=version&color=blue)](https://github.com/SemRels/publisher-pypi/releases/latest)
[![CI](https://github.com/SemRels/publisher-pypi/actions/workflows/ci.yml/badge.svg)](https://github.com/SemRels/publisher-pypi/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/SemRels/publisher-pypi)](LICENSE)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/SemRels/publisher-pypi/badge)](https://scorecard.dev/viewer/?uri=github.com/SemRels/publisher-pypi)
[![REUSE status](https://api.reuse.software/badge/github.com/SemRels/publisher-pypi)](https://api.reuse.software/info/github.com/SemRels/publisher-pypi)

PyPI publisher plugin for semrel. It builds Python source and wheel
distributions with `python -m build` and uploads them with `twine upload`.

This plugin is distributed as a standalone Go binary that semrel starts and
talks to over the semrel gRPC plugin protocol. It reads the release context
(version, dry-run, ...) from semrel and its settings from `args:` in
`.semrel.yaml`.

## Protocol

The plugin speaks only the semrel gRPC plugin protocol
([ADR-001](https://github.com/SemRels/semrel/blob/main/docs/adr/ADR-001-grpc-plugin-transport.md),
hashicorp/go-plugin). It requires a semrel core with gRPC plugin support
([SemRels/semrel#432](https://github.com/SemRels/semrel/pull/432)). The legacy
`SEMREL_*` environment/stdout/exit-code protocol is no longer supported:
running the binary directly prints a hint and exits with code 2. Use
`plugin --version` to print the plugin version.

## Installation

```sh
semrel plugin install @semrel/publisher-pypi
```

This installs the binary from the registry and records its checksums in
`.semrel.lock`. See the [plugin documentation] for configuration, prerequisites,
and dry-run behavior.

### Binary

```bash
go install github.com/SemRels/publisher-pypi/cmd/plugin@latest
```

### Docker

Pre-built multi-platform images are published to the GitHub Container Registry
on every release:

```bash
docker pull ghcr.io/semrels/publisher-pypi:latest
```

## What it does

1. Detects `python` or `python3` on `PATH`
2. Runs `python -m build` in the configured project directory
3. Enumerates `dist/*`
4. Uploads the files with `twine upload` using a PyPI API token

Dry-run mode still runs the build step so CI can verify packaging metadata
without publishing anything.

> Future enhancement: PyPI Trusted Publishing via OIDC is intentionally out of scope for the first version. In practice that flow is tightly coupled to CI providers such as GitHub Actions and usually uses `pypa/gh-action-pypi-publish` rather than generic `twine` subprocess execution.

## Configuration

```yaml
plugins:
  - uses: "@semrel/publisher-pypi"
    phase: release
    args:
      pypi_token: "${PYPI_API_TOKEN}"
      # Optional for TestPyPI
      # pypi_repository_url: "https://test.pypi.org/legacy/"
```

## Options

Every option can be set as an entry under `args` in `.semrel.yaml`. You can
also set the environment variable shown in the table in the environment semrel
runs in (for example as a CI secret). `args` take precedence over the
environment variable.

| Argument | Environment variable | Required | Description | Default |
| --- | --- | --- | --- | --- |
| `pypi_token` | `SEMREL_PLUGIN_PYPI_TOKEN` | Yes, unless dry-run | PyPI API token used as `TWINE_PASSWORD`. | _none_ |
| `pypi_repository_url` | `SEMREL_PLUGIN_PYPI_REPOSITORY_URL` | Optional | Repository URL passed to `twine upload --repository-url`. Use `https://test.pypi.org/legacy/` for TestPyPI. | PyPI default |
| `workdir` | `SEMREL_PLUGIN_WORKDIR` | Optional | Project directory where `python -m build` and `dist/` are evaluated. | `.` |
| `python_bin` | `SEMREL_PLUGIN_PYTHON_BIN` | Optional | Override the detected Python executable. | `python` or `python3` |
| `twine_bin` | `SEMREL_PLUGIN_TWINE_BIN` | Optional | Override the `twine` executable name. | `twine` |

## Release context used

| Field | Description |
| --- | --- |
| version | Resolved release version for the current run. |
| dry-run | When `true`, build runs but upload is skipped and planned artifacts are reported. |

The `Publish` response lists the uploaded distribution files in `published`.

## Example behavior

Standard PyPI release with semrel (`PYPI_API_TOKEN` set in CI):

```yaml
plugins:
  - uses: "@semrel/publisher-pypi"
    phase: release
    args:
      pypi_token: "${PYPI_API_TOKEN}"
```

Try the plugin manually with `semrel plugin call`:

```bash
# Dry run: builds the distributions, skips the upload
semrel plugin call publisher-pypi --phase release --version 1.2.3 --dry-run

# TestPyPI release
SEMREL_PLUGIN_PYPI_TOKEN=pypi-... \
semrel plugin call publisher-pypi --phase release --version 1.2.3 \
  --arg pypi_repository_url=https://test.pypi.org/legacy/
```

## Development

```bash
go build ./cmd/plugin
go test ./...
```

## License

Apache-2.0

[plugin documentation]: https://www.semrel.io/plugins/publishers/publisher-pypi/
