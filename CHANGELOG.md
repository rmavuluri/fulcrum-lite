# Changelog

All notable changes to this plugin are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[Semantic Versioning](https://semver.org/). The version in `.claude-plugin/plugin.json` must
match the newest entry.

## [Unreleased]

## [0.2.4] - 2026-12-12

First published 0.2 release. Everything 0.1.0 does still works the same way, with the same
commands and IAM actions; the policy only adds actions for the new features.

### Added

- `getting-started` skill: shows what you can ask and runs a read-only setup check (AWS CLI,
  sign-in, region, clusters, permissions, CloudWatch lag metrics, Glue and MSK Connect).
- User guide in `docs/USER_GUIDE.md`, and a README with step-by-step setup and worked examples.
- MSK Connect: connector state, failure reason, capacity, plugins and `AWS/KafkaConnect` metrics.
- MSK configuration revisions (broker settings) and per-broker CloudWatch metrics.
- Glue: registry details, tags, version metadata, compatibility rules for Avro, JSON Schema and
  Protobuf, checks of a pasted schema against the latest version, and matching topics to schemas.
- Insights sections, including telling a stuck consumer group from a slow one.
- One plain AWS CLI command per call, so each is easy to read and approve.

## [0.2.3] - 2026-12-12

Not published by the plugin directory. See 0.2.4.

## [0.2.2] - 2026-11-20

Not published by the plugin directory. See 0.2.4.

## [0.2.1] - 2026-11-20

Not published by the plugin directory. See 0.2.4.

## [0.2.0] - 2026-11-20

Not published by the plugin directory. See 0.2.4.

## [0.1.0] - 2026-11-15

### Added

- `kafka-insights` skill: read-only AWS CLI commands for MSK clusters, brokers, topics and
  partitions, cluster health, CloudWatch consumer lag and throughput, and Glue Schema Registry
  registries, schemas, versions and diffs.
- Read-only IAM policy in `iam/`.

[Unreleased]: https://github.com/rmavuluri/fulcrum-lite/compare/v0.2.4...HEAD
[0.2.4]: https://github.com/rmavuluri/fulcrum-lite/compare/v0.2.3...v0.2.4
[0.2.3]: https://github.com/rmavuluri/fulcrum-lite/compare/v0.2.2...v0.2.3
[0.2.2]: https://github.com/rmavuluri/fulcrum-lite/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/rmavuluri/fulcrum-lite/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/rmavuluri/fulcrum-lite/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/rmavuluri/fulcrum-lite/releases/tag/v0.1.0
