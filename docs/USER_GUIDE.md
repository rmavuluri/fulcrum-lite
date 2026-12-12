# Fulcrum Lite user guide

Fulcrum Lite lets you ask Claude about your Amazon MSK (Kafka) clusters, consumer groups,
MSK Connect connectors and AWS Glue Schema Registry in plain English. Claude answers by running
read-only AWS CLI commands in your terminal, and you approve each one.

- [Install](#install)
- [Quick start](#quick-start)
- [How it works](#how-it-works)
- [Set up the AWS CLI](#set-up-the-aws-cli)
- [Set up MSK Connect logs (optional)](#set-up-msk-connect-logs-optional)
- [What you can ask](#what-you-can-ask)
- [Troubleshooting](#troubleshooting)
- [IAM permissions explained](#iam-permissions-explained)
- [Safety and privacy](#safety-and-privacy)
- [FAQ](#faq)

## Install

In Claude Code, run `/plugin`, search for **Fulcrum Lite** and install it. Or:

```
/plugin marketplace add rmavuluri/fulcrum-lite
/plugin install fulcrum-lite@fulcrum-lite-marketplace
```

Fulcrum Lite runs commands on your machine, so use it in Claude Code (terminal, desktop app or
IDE). On Claude for web or mobile there's no local terminal, so it can't reach your AWS account.

## Quick start

1. Make sure the AWS CLI is signed in to the account with your cluster (`aws sts get-caller-identity`).
2. In Claude Code, run `/fulcrum-lite:getting-started`, or ask *"What can Fulcrum Lite do?"*.
   Claude shows what you can ask and, if you agree, checks your setup: sign-in, region, clusters,
   permissions, CloudWatch lag metrics, Glue and MSK Connect. You get
   a table of what works and how to fix what doesn't.
3. Ask a question, for example *"Is my Kafka cluster in us-east-1 healthy?"*. Tell Claude your
   region and profile once; it reuses them for the rest of the conversation.

## How it works

Claude runs read-only AWS CLI commands (`aws kafka`, `aws cloudwatch`, `aws glue`,
`aws kafkaconnect`, `aws logs`) and reads the answers. It never connects to your brokers or any
other server, so it works from anywhere the AWS CLI does.

| Area | Where the data comes from |
|---|---|
| Clusters, brokers, configuration | MSK APIs |
| Topics, partitions, replication, topic configs | MSK topic APIs |
| Health, broker load, disk, throughput | CloudWatch `AWS/Kafka` metrics |
| Consumer group lag | CloudWatch lag metrics, about once a minute |
| Connectors | MSK Connect APIs, CloudWatch `AWS/KafkaConnect`, CloudWatch Logs |
| Schemas | Glue Schema Registry APIs |

## Set up the AWS CLI

1. Install [AWS CLI v2](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html).
2. Sign in the usual way: a named profile, IAM Identity Center (`aws sso login --profile <name>`),
   or environment variables.
3. Give that identity read-only permissions with
   [`iam/fulcrum-lite-readonly-policy.json`](../iam/fulcrum-lite-readonly-policy.json): create a
   customer managed policy from the file and attach it to your user, group or role (or add it to
   your Identity Center permission set). You can narrow `Resource` to your own clusters,
   registries and connectors.
4. Optional, for richer broker and topic metrics: turn on enhanced monitoring
   (`PER_BROKER` or `PER_TOPIC_PER_BROKER`) on the cluster. This has a CloudWatch cost.

## Set up MSK Connect logs (optional)

Nothing extra is needed for connector state and metrics. For error details, enable worker log
delivery to CloudWatch Logs on the connector.

## What you can ask

### Clusters and brokers
- "List my MSK clusters" · "Describe the orders cluster"
- "Is my Kafka cluster healthy?" (state, offline and under-replicated partitions, controller,
  CPU, disk)
- "Which broker has the most disk used?" · "Are partition leaders balanced?"
- "How fast is disk growing? When will it fill up?"
- "What's in the cluster's broker configuration?" · "Is auto topic creation on?"
- "What operations ran on the cluster this week?"

### Topics
- "How many partitions does clickstream have?" · "What's the retention on orders?"
- "Is the payments topic under-replicated?" · "Are any partitions offline?"
- "Which topics have non-default settings?" · "Which topics have replication factor 1?"
- "How busy is the events topic?" (needs per-topic monitoring)

### Consumer groups
- "Which consumer group is lagging?" · "Show lag for billing over the last hour"
- "Is the billing group's lag growing?"
- "Is the billing group stuck, or just slow?"

### Connectors
- "Is my S3 sink connector running?" · "List my MSK Connect connectors"
- "Why did the Debezium connector fail?" (state, error, recent error logs)
- "Is the sink connector keeping up?" (its consumer group lag)

### Glue Schema Registry
- "What schemas are in the payments registry?" · "What's the compatibility mode of OrderCreated?"
- "What changed in OrderCreated between v3 and v4?"
- "Would the schema in ./order-v5.avsc break consumers?"
- "Which topics have no schema? Which schemas have no topic?"
- "Which schemas use compatibility NONE?"

## Sample answers

These are real answers from a test cluster (2 × `kafka.t3.small`, Kafka 3.9, IAM auth), signed
in with only the plugin's read-only policy. They're shortened; names are the test cluster's own.

### "Is my Kafka cluster fulcrum-lite-test healthy? Any under-replicated partitions or broker skew?"

> Yes, **fulcrum-lite-test is healthy.** No partitions are under-replicated, under min ISR or
> offline, and the load is spread almost evenly across the two brokers.
>
> | Check | Value | Status |
> |---|---|---|
> | Cluster state | `ACTIVE` (Kafka 3.9.x, 2 × `kafka.t3.small`) | ✅ |
> | Offline partitions | 0 | ✅ |
> | Active controllers | 1 | ✅ |
> | `UnderReplicatedPartitions` / `UnderMinIsrPartitionCount`, both brokers | 0 throughout | ✅ |
>
> | Metric | Broker 1 | Broker 2 | Skew |
> |---|---|---|---|
> | Partition replicas | 65 | 65 | none |
> | Leaders | 32 | 33 | 1, as close to even as possible |
> | Data disk used % | 4.95 | 4.95 | none |
>
> 65 replicas per broker is far below the roughly 300 AWS recommends as a maximum for
> `kafka.t3.small`. With only 2 brokers and replication factor 2, losing either broker leaves
> every partition under-replicated. That's fine for a test cluster, but production usually has 3.

### "Which consumer group is lagging, and is the lag growing?"

> **`orders-archiver` and `orders-billing` are both lagging badly on `orders`. Their lag grows
> at about the same rate messages are produced, so neither group is consuming at all.**
> `payments-ledger` is mostly fine.
>
> | Group | Topic | Lag 10:15 | Lag 10:45 | Trend |
> |---|---|---|---|---|
> | `orders-archiver` | orders | 929,070 | **1,174,038** | ↑ ~9,000/min while producers are active; never falls |
> | `orders-billing` | orders | 868,596 | **1,101,965** | ↑ ~8,400/min while producers are active; never falls |
> | `payments-ledger` | payments | 98 | 3,081 | Steady near 100, rising in the last minute |
>
> `orders` received about 9,000 messages a minute, matching how fast lag grew. When producers
> went quiet, lag stayed flat instead of falling. CloudWatch can't show group members, so check
> that the consumers for these groups are running.

### "What changed in the orders-value schema? Is the compatibility mode safe?"

> Three versions exist, and each one only adds an optional field. Nothing has been removed or
> renamed. `BACKWARD` is acceptable today, but it's the weakest useful mode.
>
> | Version | Change |
> |---|---|
> | v1 | First version: `order_id: string`, `amount: double` |
> | v2 | **Added** `currency: string`, default `"USD"` |
> | v3 (latest) | **Added** `customer_id: ["null","string"]`, default `null` |
>
> `BACKWARD` only compares a new version with the one before it, and still allows removing
> fields. Your changes already meet `FULL_ALL`, so you could switch to it and lose nothing. This
> plugin is read-only, so here is the command for you to run yourself:
>
> ```bash
> aws glue update-schema --schema-id RegistryName=fulcrum-lite-test,SchemaName=orders-value --compatibility FULL_ALL
> ```

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| "aws: command not found" | Install AWS CLI v2. |
| Expired token / unable to locate credentials | Sign in again, for example `aws sso login --profile <name>`. |
| `AccessDenied` / not authorized to perform `<action>` | Your identity lacks that action. Attach the plugin's IAM policy, or add the named action. |
| "No clusters" but you have one | Wrong region or account. Tell Claude the region, and check `aws sts get-caller-identity`. |
| `list-topics` not supported | The MSK topic APIs don't support this cluster type or Kafka version. Health and lag still work. |
| No lag for a consumer group in CloudWatch | MSK publishes lag only for groups that commit offsets to Kafka, and with some delay. Groups that store offsets elsewhere won't appear. |
| No per-topic throughput | Enable `PER_TOPIC_PER_BROKER` enhanced monitoring on the cluster. |
| Topic API fails with an authorization error on an IAM cluster | Your identity lacks `kafka-cluster:Connect`, `DescribeTopic` or `DescribeTopicDynamicConfiguration`. |

Running `/fulcrum-lite:getting-started` checks most of these for you.

## IAM permissions explained

Everything in [`iam/fulcrum-lite-readonly-policy.json`](../iam/fulcrum-lite-readonly-policy.json)
is read-only. You only need the groups for the features you use.

| Group | Actions | Used for |
|---|---|---|
| MSK | `kafka:ListClustersV2`, `DescribeClusterV2`, `ListNodes`, `GetBootstrapBrokers`, `ListClusterOperationsV2` | Clusters, brokers, endpoints, recent operations |
| MSK configuration | `kafka:DescribeConfiguration`, `DescribeConfigurationRevision` | The cluster's broker configuration |
| MSK topics | `kafka:ListTopics`, `DescribeTopic`, `DescribeTopicPartitions` | Topics, partitions, replication |
| Kafka data plane (IAM auth only) | `kafka-cluster:Connect`, `DescribeCluster`, `DescribeTopic`, `DescribeTopicDynamicConfiguration` | The MSK topic APIs on IAM-auth clusters |
| MSK Connect | `kafkaconnect:List*` / `Describe*` for connectors, custom plugins and worker configurations | Connector state, capacity, plugins |
| CloudWatch Logs | `logs:FilterLogEvents` | Recent MSK Connect error log lines |
| Glue | `glue:ListRegistries`, `GetRegistry`, `ListSchemas`, `GetSchema`, `ListSchemaVersions`, `GetSchemaVersion`, `GetSchemaVersionsDiff`, `GetSchemaByDefinition`, `CheckSchemaVersionValidity`, `QuerySchemaVersionMetadata`, `GetTags` | Registries, schemas, versions, diffs, checks |
| CloudWatch | `cloudwatch:ListMetrics`, `GetMetricStatistics`, `GetMetricData` | Health, broker, lag and connector metrics |

## Safety and privacy

- **Read-only.** Claude runs only AWS CLI `list`, `describe` and `get` commands. The skill blocks creating, altering or
  deleting anything, resetting offsets, reassigning partitions, and restarting or pausing
  connectors, even if asked.
- **You approve every command.** The plugin pre-approves nothing.
- **No message contents.** It never consumes or produces Kafka records.
- **No secrets.** It never reads `~/.aws`, and masks secret-looking values in connector
  configurations.
- **No backend.** Requests go only to your AWS account, through the AWS CLI.
  See [PRIVACY.md](../PRIVACY.md).

## FAQ

**Does it change anything in my cluster?** No. Every command is read-only, and Claude Code shows
you each one before it runs.

**Can it show consumer group members or self-managed Kafka Connect?** No. It uses only the AWS
CLI, which reports lag per group and topic and covers MSK Connect.

**Does it cost anything?** The plugin is free. Its AWS API calls are small; CloudWatch metric
reads are billed per request beyond the CloudWatch free tier, which normal use rarely exceeds.

**Does it work with MSK Serverless?** Cluster details and CloudWatch metrics work. Some MSK topic
APIs and broker-level details don't apply to Serverless; Claude says when a command isn't
supported.

**Can it read or replay messages?** No, by design.

**Where do I report a problem?** https://github.com/rmavuluri/fulcrum-lite/issues
