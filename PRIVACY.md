# Fulcrum Lite privacy policy

Last updated: 2026-12-12

Fulcrum Lite is an open-source Claude Code plugin made only of instructions (a skill). It contains
no program, runs no server, and has no service, account or backend. The author receives no data
from you.

## What it reads

When you ask a question, Claude runs read-only commands that you approve: AWS CLI commands against
the AWS account your AWS CLI is signed in to. It can read:

- MSK cluster details: name, state, Kafka version, brokers and endpoints, broker configuration,
  recent operations.
- Topic metadata: names, partitions, replicas, in-sync replicas and topic configuration.
- Consumer group names and lag, as reported by CloudWatch.
- MSK Connect connector status: state, capacity, error messages and recent error log lines.
  Secret-looking configuration values are masked.
- CloudWatch metrics for the cluster and connectors: lag, partition health, CPU, memory, disk and
  throughput.
- Glue Schema Registry registries, schema names, versions, definitions, metadata, tags and
  compatibility, and schema files you point it to on your machine.

It never reads Kafka message contents, and it does not collect names, email addresses or other
personal data.

## Credentials

The AWS CLI uses its own configuration on your machine. Fulcrum Lite never asks for, stores or
prints secret keys or passwords, and the skill tells Claude not to read files under `~/.aws`.

## Where data goes

Requests go only to AWS in your own account, through the AWS CLI. Command output is returned to your Claude Code session, where it is handled under your
agreement with Anthropic. Fulcrum Lite sends no analytics or telemetry, contacts no other service,
and stores nothing.

## Contact

Questions or issues: https://github.com/rmavuluri/fulcrum-lite/issues
