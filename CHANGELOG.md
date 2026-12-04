# Changelog — `armature-aws`

All notable changes to this crate will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this crate adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Earlier changes are recorded in the workspace [`CHANGELOG.md`](../CHANGELOG.md).

## [Unreleased]

## [0.3.0] - 2026-12-04

### Changed

- `parking_lot` is now optional, enabled only by the service features that use it, so a build with no services enabled no longer compiles it.
- Raised the MSRV to Rust 1.100 (`rust-version = "1.100"`); the CI MSRV job now checks on 1.100.0.

### Removed

- Dropped unused dependencies: `async-trait`, `aws-sdk-ecr`, `aws-sdk-ecs`, `aws-sdk-elasticache`, `aws-sdk-eventbridge`, `aws-sdk-rds`.
- **Breaking:** removed the no-op features `eventbridge`, `ecs`, `ecr`, `rds` and `elasticache` (they enabled an SDK client the crate never used; also dropped from `messaging`, `compute` and `all`).

## [0.2.3] - 2026-10-29

### Changed

- CI: actions pinned to commit SHAs, a least-privilege `GITHUB_TOKEN`, and Dependabot for actions.

## [0.2.2] - 2026-09-15

### Changed

- AWS SDK dependencies bumped: `aws-config` 1.8→1.12, `aws-credential-types` 1.2→1.3, `aws-types` 1.3→1.6, and every optional `aws-sdk-*` client to one release short of its newest (e.g. `aws-sdk-s3` 1.122→1.146). Newer `aws-sdk-*` releases require `aws-smithy-types` 1.7, whose reshaped `Document::Object` does not compile against the `aws-smithy-json` 0.63 that `aws-config` 1.12 still depends on. These crates are re-exported, so dependents must allow these minimums.
- A direct `aws-smithy-types >=1.6.3, <1.7` requirement keeps a fresh resolve on the SDK releases held back above; without it the resolver picks `aws-sdk-*`/`aws-runtime` releases that need `aws-smithy-types` 1.7 and fail to build against `aws-config` 1.12.
- AWS SDK dependencies no longer enable their default features, dropping the SDK's legacy hyper-0.14 client and its `h2 0.3` (RUSTSEC-2026-0258); the hyper-1 `default-https-client` and `rt-tokio` (plus `sigv4a`/`http-1x` where the SDK enabled them by default) are kept.
- The MSRV CI job also checks `--all-features`, so the optional AWS SDK dependencies are built on the MSRV toolchain.

