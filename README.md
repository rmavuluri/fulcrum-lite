# Fulcrum Lite

Ask Claude about your Amazon MSK (Kafka) clusters, consumer groups, MSK Connect connectors and AWS Glue Schema
Registry in plain English. Fulcrum Lite is a skills-only Claude Code plugin: Claude answers by
running **read-only AWS CLI commands** in your terminal, and you approve each one. There is no
server and nothing to install besides the AWS CLI.

> Want a packaged MCP server instead of CLI commands? See the full
> [Fulcrum](https://github.com/rmavuluri/fulcrum) plugin.

## What you can ask

- **Clusters and brokers:** "List my MSK clusters", "Is my Kafka cluster healthy?", "Which broker
  has the most disk used?", "Are partition leaders balanced?", "What's in the cluster's broker config?",
  "When will the disk fill up?"
- **Topics:** "How many partitions does clickstream have?", "Is the orders topic under-replicated?",
  "Which topics have non-default settings?", "How busy is the payments topic?"
- **Consumer groups:** "Which consumer group is lagging?", "Is the billing group's lag growing?",
  "Is billing stuck or just slow?"
- **MSK Connect:** "Is my S3 sink connector running?", "Why did the Debezium connector fail?"
- **Glue Schema Registry:** "What schemas are in the payments registry?", "What changed in
  OrderCreated between v3 and v4?", "Would this new schema break consumers?", "Which topics have no
  schema?", "Which schemas have compatibility NONE?"

## Requirements

- [AWS CLI v2](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html),
  signed in to the account that owns the cluster (a profile, SSO or environment variables). Tell
  Claude which region and profile to use.
- Read-only IAM permissions: [`iam/fulcrum-lite-readonly-policy.json`](iam/fulcrum-lite-readonly-policy.json).
  Narrow `Resource` to your clusters, topics, connectors and registries if you like. The
  `kafka-cluster:*` actions are needed by the MSK topic APIs on clusters that use IAM access control.
- The MSK topic APIs (`list-topics`, `describe-topic`, `describe-topic-partitions`) need a
  cluster type and Kafka version that supports them. Per-topic throughput needs per-topic
  enhanced monitoring.

## Install

From the Claude plugin directory (search for **Fulcrum Lite**), or:

```
/plugin marketplace add rmavuluri/fulcrum-lite
/plugin install fulcrum-lite@fulcrum-lite-marketplace
```

Then run `/fulcrum-lite:getting-started` (or ask *"What can Fulcrum Lite do?"*): Claude shows
what you can ask and, if you agree, checks your setup and tells you what works and how to fix what
doesn't. After that, just ask questions, or invoke the skill with `/fulcrum-lite:kafka-insights`.

The full **[user guide](docs/USER_GUIDE.md)** covers setup, every kind of question,
troubleshooting and each IAM permission.

## Safety

- Read-only by design. The skill runs only AWS CLI `list`, `describe` and `get` commands. It
  refuses to create, alter, delete, reset offsets, reassign partitions, restart connectors or
  change anything.
- Claude Code asks you before each command runs. The plugin pre-approves nothing.
- It talks only to AWS through the AWS CLI: never to your brokers or any other server. It never
  reads Kafka messages, never reads files under `~/.aws`, and masks secret-looking values in
  connector configurations.

## Limits

- Kafka has no API that lists producers; per-topic ingress is the closest evidence.
- Schema compatibility checks are Claude's reading of the rules. Glue decides only when a version is
  registered, which this plugin never does.
- Consumer group members and per-partition lag aren't available: CloudWatch reports lag per group
  and topic.
- Self-managed Kafka Connect clusters aren't covered; MSK Connect is.

## License

MIT. See [LICENSE](LICENSE). Privacy: [PRIVACY.md](PRIVACY.md).
