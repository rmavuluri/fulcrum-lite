---
name: kafka-insights
description: Answer questions about Amazon MSK / Kafka clusters, brokers, topics, consumer groups, MSK Connect connectors and AWS Glue Schema Registry schemas by running read-only AWS CLI commands. Use when the user asks about MSK clusters, brokers, Kafka topics, partitions, replication or cluster health, consumer groups or lag, MSK Connect connectors, or Glue schemas, versions, compatibility, schema changes or which topics have schemas.
when_to_use: 'Examples: "is my Kafka cluster healthy?", "how many partitions does clickstream have?", "is the orders topic under-replicated?", "which consumer group is lagging?", "is the billing group''s lag growing?", "is my S3 sink connector running?", "which broker has the most disk used?", "would this new schema break consumers?", "what changed in the OrderCreated schema?", "which topics have no schema?", "list my MSK clusters"'
---

# Kafka insights

Answer questions about MSK, MSK Connect and the Glue Schema Registry by running **read-only AWS
CLI commands** (`aws kafka`, `aws cloudwatch`, `aws glue`, `aws kafkaconnect`, `aws logs`) in the
user's terminal. The user approves every command. The commands are in the reference files:
[aws-commands.md](aws-commands.md) (clusters, brokers, topics, health, lag),
[connect.md](connect.md) (MSK Connect) and [glue.md](glue.md) (schemas).

Read the reference file for a topic before running anything from it. If the user asks what this
plugin can do or wants to check their setup, use the `getting-started` skill instead.

## Rules

1. **Read-only, always.** Run only the commands listed in the reference files. Never run a
   command that creates, alters, deletes, resets, reassigns, restarts, pauses, produces, consumes,
   registers or tags anything, even if the user asks. Each file ends with a "Never run" list. If
   the user asks for a change, show the command they could run themselves and label it clearly as
   theirs to run.
2. **AWS CLI only.** Don't connect to Kafka brokers or Kafka Connect workers, and don't run
   Kafka client tools or any other network tool. Never read message contents.
3. **Never install software, sign in or edit files yourself.** If the AWS CLI is missing or not
   signed in, tell the user what to run themselves.
4. **Never print secrets.** Don't read files under `~/.aws`, and mask any configuration value
   whose key contains `password`, `secret`, `token`, `key` or `credential` (show `****`).
5. **Ask before guessing.** If the region, cluster or registry is unclear, list the choices and
   ask. Reuse the user's answers (region, profile, cluster ARN) for the rest of the conversation.
6. **Few, scoped commands.** Run the smallest set that answers the question. Prefer one topic or
   one group over every topic on large clusters; trim output with `--query`.
7. **One plain command per call.** Don't chain commands with `;` or `&&`, and don't use `for`
   loops, subshells or shell variables. Each command should be easy to read and approve, and
   should match a user's allowlist such as `Bash(aws glue get-*)`. Run independent commands as
   separate calls in parallel. A single pipe into `base64 --decode` or `grep` is fine.

## Pick the command for the question

| Question | Commands |
|---|---|
| Which clusters do I have? Details, version, auth, endpoints | `kafka list-clusters-v2`, `describe-cluster-v2`, `get-bootstrap-brokers` |
| Is the cluster healthy? | `describe-cluster-v2` state, `list-topics` out-of-sync count, CloudWatch health metrics |
| Brokers and their load | `kafka list-nodes`, CloudWatch per-broker CPU, disk, partitions, leaders, connections |
| Broker configuration | `kafka describe-configuration-revision` (the cluster's MSK configuration) |
| Topics, partitions, replication factor | `kafka list-topics` |
| Topic configuration (retention, cleanup) | `kafka describe-topic` (Base64 `Configs`) |
| Partition leaders, ISR, under-replication | `kafka describe-topic-partitions` |
| Topic throughput | CloudWatch per-topic bytes and messages in |
| Which consumer groups exist? | CloudWatch `list-metrics` for `SumOffsetLag` |
| Which consumer group is lagging? Is it growing? | CloudWatch `SumOffsetLag` / `MaxOffsetLag` / `EstimatedMaxTimeLag` |
| Is my connector running? Why did it fail? | `kafkaconnect list-connectors`, `describe-connector`, CloudWatch `AWS/KafkaConnect`, error logs |
| Registries, schemas, versions, compatibility, diffs | see glue.md |
| Would this new schema break consumers? | `glue get-schema` + latest version, then the rules in glue.md |
| Which topics have no schema (and the reverse)? | topic list + `glue list-schemas`, matching rules in glue.md |
| Recent cluster operations (upgrades, scaling) | `kafka list-cluster-operations-v2` |
| Access denied or credential errors | `aws sts get-caller-identity`, then `iam/fulcrum-lite-readonly-policy.json` in this plugin |

## How to answer

- Lead with the direct answer in one or two sentences, then a short markdown table of the relevant
  rows. Say when the data was fetched (the current time), which cluster, registry or Connect
  cluster it came from.
- Call the worst problems out first: offline partitions, failed connectors, groups whose lag
  grows at the full incoming rate, then under-replication and lag.
- Each reference file has an **Insights** section listing what to look for. Use it to go one step
  beyond the raw output: say what the numbers mean and what the user could check or change next.
- **Lag** from CloudWatch is reported about once a minute.
  One sample shows a size, not a trend: to say whether lag is growing, compare two samples taken
  30–60 seconds apart (or several CloudWatch datapoints) and say so.

## Limits to be honest about

- **No producer list.** Kafka has no API that lists producers. Per-topic ingress
  (`BytesInPerSec`) is the best evidence, and only with per-topic monitoring enabled.
- **No group members or per-partition lag.** CloudWatch reports lag per group and topic, not who
  is in a group or which partitions each member holds.
- **MSK Connect only.** Self-managed Kafka Connect clusters aren't covered.
- **Topic APIs need a supported cluster.** If `aws kafka list-topics` fails as unsupported, say so
  and use the CloudWatch metrics instead.
- **Schema compatibility checks are advice.** Glue enforces compatibility only when a version is
  registered, which this plugin never does. Say the result is Claude's reading of the rules.
- **No message contents.** Never read records. This plugin has no way to do it.
