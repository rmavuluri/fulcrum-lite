# Changelog

All notable changes to this plugin are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[Semantic Versioning](https://semver.org/). The version in `.claude-plugin/plugin.json` must
match the newest entry.

## [Unreleased]

## [0.2.3] - 2026-12-12

### Removed

- The optional Kafka admin tier (Tier 2) and reads from self-managed Kafka Connect. Fulcrum Lite
  now uses only read-only AWS CLI commands and never connects to brokers or other servers.
  Consumer lag comes from CloudWatch; connectors are covered through MSK Connect.
- The IAM policy no longer includes the data-plane actions that only Tier 2 needed.

### Changed

- 0.2.2 was not accepted by the plugin directory, so 0.2.3 is the first public release of the
  0.2 features: the `getting-started` skill, the user guide, MSK Connect, MSK configuration
  revisions, per-broker metrics, more Glue reads and the Insights sections.

## [0.2.2] - 2026-11-20

Not published by the plugin directory. See 0.2.3.

## [0.2.1] - 2026-11-20

Not published by the plugin directory. See 0.2.3.

## [0.2.0] - 2026-11-20

Not published by the plugin directory. See 0.2.3.

## [0.1.0] - 2026-11-15

### Added

- `kafka-insights` skill: read-only AWS CLI commands for MSK clusters, brokers, topics and
  partitions, cluster health, CloudWatch consumer lag and throughput, and Glue Schema Registry
  registries, schemas, versions and diffs.
- Read-only IAM policy in `iam/`.

[Unreleased]: https://github.com/rmavuluri/fulcrum-lite/compare/v0.2.2...HEAD
[0.2.2]: https://github.com/rmavuluri/fulcrum-lite/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/rmavuluri/fulcrum-lite/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/rmavuluri/fulcrum-lite/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/rmavuluri/fulcrum-lite/releases/tag/v0.1.0
