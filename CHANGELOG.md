# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog 2.0.0](https://keepachangelog.com/en/2.0.0/), and this project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html) over the inputs and outputs declared in `action.yml`.

## [Unreleased]

## [1.1.0] - 2026-12-15

### Changed

- Updated SkillSpector from 2.12.0 to 2.13.8 (installed from PyPI with hashes verified against the GitHub release) and upgraded all lockfile dependencies.
- Updated `astral-sh/setup-uv` to v10.4.2 (with `uv` 0.13.12 and `require-checksums: true`), `step-security/harden-runner` to v2.24.0, `ossf/scorecard-action` to v2.6.0, `github/codeql-action` to v4.39.7, and `zizmor` to 1.33.1.

### Fixed

- Redirected `skillspector scan` stdout to the report file in `scan.sh` instead of passing `--output`, keeping Windows runners working with SkillSpector 2.13.8.

### Security

- Resolved Dependabot alerts in `certifi` (GHSA-6q48-6c7w-9gw2), `langgraph`, and `langgraph-sdk` (GHSA-3fx2-cqw9-xr3c).
- Removed vulnerable transitive dependency `orjson` (PYSEC-2026-4403, PYSEC-2026-4404, PYSEC-2026-4405, PYSEC-2026-4406) by upgrading `langsmith` and `langgraph-sdk` to releases using `meteorjson`.
- Updated `github/codeql-action/upload-sarif` to v4.39.7 (GHSA-r4rr-x8p7-qv2x).

## [1.0.0] - 2026-09-28

### Added

- The action installs SkillSpector 2.12.0 from a hash-locked lockfile and scans each skill under `path`, with `baseline`, `llm`, `fail-on-findings`, `fail-on-incomplete`, and `scan` inputs and `version` and `report-dir` outputs.

[Unreleased]: https://github.com/svyatov/setup-skillspector/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/svyatov/setup-skillspector/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/svyatov/setup-skillspector/releases/tag/v1.0.0
