# Fulcrum Lite

Ask Claude about your Amazon MSK (Kafka) clusters, consumer groups, MSK Connect connectors and AWS
Glue Schema Registry in plain English.

Fulcrum Lite is a skills-only Claude Code plugin. When you ask a question, Claude runs
**read-only AWS CLI commands** in your terminal, you approve each one, and Claude turns the output
into a direct answer. There is no server, nothing runs in the background, and the only thing you
install is the AWS CLI.

> Want a packaged MCP server instead of CLI commands? See the full
> [Fulcrum](https://github.com/rmavuluri/fulcrum) plugin.

## How it works

```
You ask a question  →  Claude picks read-only AWS CLI commands  →  you approve each one
                    →  the AWS CLI calls AWS in your account    →  Claude explains the result
```

- Everything goes through the **AWS CLI** you already have: `aws kafka`, `aws cloudwatch`,
  `aws kafkaconnect`, `aws logs` and `aws glue`.
- It never connects to your Kafka brokers or any other server, so it works from any machine where
  the AWS CLI works. You don't need VPN or VPC access.
- It only reads. It never creates, changes or deletes anything.

## Setup (about 5 minutes)

You need Claude Code (terminal, desktop app or IDE extension). Claude on the web or mobile has no
local terminal, so it can't run the AWS CLI.

### Step 1. Install the AWS CLI v2

Follow the [AWS install guide](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html),
then check it:

```bash
aws --version
```

### Step 2. Sign in to the AWS account that has your MSK cluster

Use whatever you normally use: a named profile, IAM Identity Center (SSO) or environment
variables. For example, with SSO:

```bash
aws sso login --profile my-profile
```

Check that it works and shows the right account:

```bash
aws sts get-caller-identity --profile my-profile
```

### Step 3. Give that identity read-only permissions

Create an IAM policy from
[`iam/fulcrum-lite-readonly-policy.json`](iam/fulcrum-lite-readonly-policy.json) and attach it to
the user, group or role you signed in with (or add it to your IAM Identity Center permission set).
Every action in it is a read.

- You can narrow `Resource` to your own clusters, topics, connectors and registries.
- You only need the parts for the features you use. For example, leave out Glue if you don't use
  the Schema Registry.
- The [user guide](docs/USER_GUIDE.md#iam-permissions-explained) explains each permission.

### Step 4. Install the plugin

In Claude Code, run `/plugin`, search for **Fulcrum Lite** and install it. Or add it from GitHub:

```
/plugin marketplace add rmavuluri/fulcrum-lite
/plugin install fulcrum-lite@fulcrum-lite-marketplace
```

### Step 5. Check your setup

In Claude Code, run:

```
/fulcrum-lite:getting-started
```

Or just ask *"What can Fulcrum Lite do?"*. Claude shows what you can ask. If you say yes, it
checks your setup with read-only commands: AWS CLI, sign-in, region, clusters, permissions,
CloudWatch lag metrics, Glue and MSK Connect. You get a table of what works and how to fix
anything that doesn't.

## Using it

Just ask in plain English. Claude uses the `kafka-insights` skill automatically when you ask about
MSK, Kafka, consumer lag, connectors or Glue schemas. You can also call it directly with
`/fulcrum-lite:kafka-insights`.

**Tell Claude your region and profile once**, for example:

> I'm in us-east-1 with the my-profile AWS profile. Is my Kafka cluster healthy?

Claude reuses them for the rest of the conversation. If you have more than one cluster or
registry, it asks which one you mean.

**Approve each command.** Claude Code shows every command before it runs. They're all `list`,
`describe` or `get` commands. If you get tired of approving the same ones, you can allow them in
your Claude Code permission settings, for example `Bash(aws kafka list-*)` or
`Bash(aws glue get-*)`. The plugin itself pre-approves nothing.

**Read the answer.** Claude leads with the direct answer, then a short table with the evidence,
the cluster or registry it came from, and when the data was fetched. It calls out the worst
problems first and suggests what to check next.

**Want to change something?** The plugin never makes changes. When a fix needs one, such as a
new schema compatibility mode, Claude shows you the command and labels it as yours to run.

## Step-by-step examples

Each example shows what to type, which commands Claude asks to run (you approve each one), what
the answer looks like, and good follow-up questions. Answers are shortened, and the cluster,
topic and group names are examples; yours will match your account.

### Example 1: Start a session

**1. Set the context in your first message.** Name the region, the profile and, if you have
several, the cluster:

> I'm in us-east-1 with the my-profile AWS profile. My cluster is orders-prod. List my MSK
> clusters first.

**2. Approve the commands.** Claude checks who you're signed in as, then lists the clusters:

```
aws sts get-caller-identity --profile my-profile
aws kafka list-clusters-v2 --region us-east-1 --profile my-profile --query "ClusterInfoList[].{Name:ClusterName,Arn:ClusterArn,Type:ClusterType,State:State}"
```

**3. Read the answer.** You get a table of clusters with their state and type. Claude remembers
the region, profile and cluster for the rest of the conversation, so later questions can be short.

### Example 2: Daily health check

**1. Ask:**

> Is orders-prod healthy? Any under-replicated partitions or broker skew?

**2. Approve the commands.** Claude reads the cluster state, then the health metrics from
CloudWatch:

```
aws kafka describe-cluster-v2 --cluster-arn <cluster-arn>
aws cloudwatch list-metrics --namespace AWS/Kafka --dimensions Name="Cluster Name",Value=orders-prod --query "Metrics[].MetricName" --output text
aws cloudwatch get-metric-statistics --namespace AWS/Kafka --metric-name UnderReplicatedPartitions ...
```

**3. Read the answer:**

> **orders-prod is healthy.** No partitions are offline, under-replicated or under min ISR, and
> load is spread evenly.
>
> | Check | Value | Status |
> |---|---|---|
> | Cluster state | `ACTIVE`, Kafka 3.9.x, 3 brokers | ✅ |
> | Offline partitions | 0 | ✅ |
> | Active controllers | 1 | ✅ |
> | Under-replicated / under min ISR | 0 on every broker | ✅ |
> | Data disk used | 41% / 43% / 40% | ✅ |

**4. Follow up:**

- "How fast is disk growing? When will it reach 85%?"
- "Are partition leaders balanced across brokers?"
- "Did any cluster operations run this week?"

### Example 3: A consumer group is lagging. Is it stuck or just slow?

**1. Ask:**

> Which consumer groups are lagging on orders-prod, and is the lag growing?

**2. Approve the commands.** Claude finds the groups that report lag, then reads their lag and
the topic's incoming message rate over the same window:

```
aws cloudwatch list-metrics --namespace AWS/Kafka --metric-name SumOffsetLag --dimensions Name="Cluster Name",Value=orders-prod
aws cloudwatch get-metric-statistics --namespace AWS/Kafka --metric-name SumOffsetLag --dimensions Name="Cluster Name",Value=orders-prod Name="Consumer Group",Value=orders-billing Name=Topic,Value=orders --start-time <start> --end-time <end> --period 60 --statistics Maximum
aws cloudwatch get-metric-statistics --namespace AWS/Kafka --metric-name MessagesInPerSec ...
```

**3. Read the answer:**

> **`orders-billing` isn't consuming at all.** Its lag grows at the same rate messages arrive on
> `orders`. `payments-ledger` is fine.
>
> | Group | Topic | Lag 10:15 | Lag 10:45 | Trend |
> |---|---|---|---|---|
> | `orders-billing` | orders | 868,596 | **1,101,965** | ↑ about 8,400/min, the full incoming rate |
> | `payments-ledger` | payments | 98 | 120 | Steady |
>
> Lag rising at the full incoming rate means the group is stuck or has no running consumers. If
> it rose more slowly, the group would be consuming, just too slowly. Check that the
> `orders-billing` consumers are running and look at their logs.

**4. Follow up:**

- "Show lag for orders-billing over the last 6 hours."
- "Did lag start rising at the same time as a cluster operation?"
- After you restart the consumers: "Is orders-billing catching up now?"

### Example 4: A connector failed

**1. Ask:**

> Is my s3-sink connector running? If not, why did it fail?

**2. Approve the commands.** Claude finds the connector, reads its state and, if worker logs go
to CloudWatch Logs, the recent error lines:

```
aws kafkaconnect list-connectors --connector-name-prefix s3-sink --query "connectors[].{Name:connectorName,State:connectorState,Arn:connectorArn,Created:creationTime}"
aws kafkaconnect describe-connector --connector-arn <connector-arn>
aws logs filter-log-events --log-group-name <log-group> --start-time <epoch-millis> --filter-pattern ERROR --max-items 20 --query "events[].message"
```

**3. Read the answer.** You get the state (for example `FAILED`), the reason AWS gives, a summary
of the error (the exception and its message, not the raw stack trace) and the likely cause, such
as missing S3 permissions or a wrong converter. Secret-looking settings are masked.

**4. Follow up:**

- "Is the s3-sink consumer group keeping up?" (a sink connector reads as the group
  `connect-<connector-name>`)
- "Which plugin and Kafka Connect version does it use?"

### Example 5: Before you deploy a schema change

**1. Ask, pointing at the new schema file on your machine:**

> Would ./schemas/order-created-v5.avsc break consumers of OrderCreated in the payments registry?

**2. Approve the commands.** Claude reads the schema's compatibility mode and latest version, and
asks Glue whether the new file is valid. Nothing is registered:

```
aws glue get-schema --schema-id RegistryName=payments,SchemaName=OrderCreated
aws glue get-schema-version --schema-id RegistryName=payments,SchemaName=OrderCreated --schema-version-number LatestVersion=true
aws glue check-schema-version-validity --data-format AVRO --schema-definition file://schemas/order-created-v5.avsc
```

**3. Read the answer.** Claude compares the new schema with the latest version under the
schema's compatibility mode, and lists each change: fields added, removed, renamed or retyped, and
missing defaults. Then it says whether consumers would break and why. This is Claude's reading of
the rules; Glue decides only when the version is registered.

**4. Follow up:**

- "What changed in OrderCreated between v3 and v4?"
- "Is BACKWARD the right compatibility mode for this schema?" If a change is needed, Claude shows
  the command for you to run.

### Example 6: Find topics without schemas

**1. Ask:**

> Which topics on orders-prod have no schema in the payments registry, and which schemas have
> no topic?

**2. Approve the commands.**

```
aws kafka list-topics --cluster-arn <cluster-arn>
aws glue list-schemas --registry-id RegistryName=payments
```

**3. Read the answer.** Two lists: topics with no matching schema, and schemas with no matching
topic. Internal topics (names starting with `__`, Connect and Streams internals) are left out,
and Claude says how it matched names, for example `orders` to `orders-value`.

### Tips to get the most out of it

- **Be specific.** Name the cluster, topic, group, connector or registry, and a time window
  ("over the last 6 hours"). You get fewer commands and a sharper answer.
- **Ask follow-ups in the same conversation.** Claude keeps the region, profile and names, and
  builds on what it already found.
- **Ask about trends, not just numbers.** "Is the lag growing?" or "When will the disk fill up?"
  makes Claude compare samples over time instead of reading one value.
- **Ask what to do next.** "What should I check next?" or "What could cause this?" uses the
  insights built into the skill.
- **Run `/fulcrum-lite:getting-started` when something fails.** It finds missing permissions,
  the wrong region or an expired sign-in.
- **Allow the commands you approve often.** Adding rules such as `Bash(aws kafka list-*)`,
  `Bash(aws kafka describe-*)`, `Bash(aws cloudwatch get-*)` and `Bash(aws glue get-*)` to your
  Claude Code permission settings saves clicks. They're all read-only, but it's your choice; the
  plugin pre-approves nothing.
- **One account and region per conversation.** If you switch, say so clearly ("now use
  eu-west-1 with the prod profile").

## What you can ask

| Area | Example questions |
|---|---|
| Clusters and brokers | "List my MSK clusters" · "Is my Kafka cluster healthy?" · "Which broker has the most disk used?" · "Are partition leaders balanced?" · "When will the disk fill up?" · "What's in the cluster's broker config?" · "What operations ran on the cluster this week?" |
| Topics | "How many partitions does clickstream have?" · "Is the orders topic under-replicated?" · "What's the retention on orders?" · "Which topics have non-default settings?" · "How busy is the payments topic?" |
| Consumer groups | "Which consumer group is lagging?" · "Is the billing group's lag growing?" · "Is billing stuck or just slow?" · "Show lag for billing over the last hour" |
| MSK Connect | "List my connectors" · "Is my S3 sink connector running?" · "Why did the Debezium connector fail?" · "Is the sink connector keeping up?" |
| Glue Schema Registry | "What schemas are in the payments registry?" · "What changed in OrderCreated between v3 and v4?" · "Would the schema in ./order-v5.avsc break consumers?" · "Which topics have no schema?" · "Which schemas use compatibility NONE?" |

The [user guide](docs/USER_GUIDE.md) has more questions and real sample answers.

## What it can't do

These limits come from using only the AWS CLI:

| You want | What Fulcrum Lite does instead |
|---|---|
| Who is in a consumer group, and which partitions each member has | Shows lag per group and topic from CloudWatch, and whether the group looks stuck or just slow |
| Lag that updates every second | CloudWatch lag, reported about once a minute |
| Self-managed Kafka Connect (outside MSK Connect) | Covers MSK Connect only. A sink connector's consumer group lag still shows in CloudWatch |
| A list of producers | Kafka has no API for this. Per-topic incoming bytes and messages are the closest evidence (needs per-topic enhanced monitoring) |
| Reading or replaying messages | Never, by design |
| A guaranteed schema compatibility verdict | Claude's reading of the rules. Glue decides only when a version is registered, which this plugin never does |

Some other limits depend on the cluster:

- The MSK topic APIs (`list-topics`, `describe-topic`, `describe-topic-partitions`) need a cluster
  type and Kafka version that supports them. If they don't, health and lag still work through
  CloudWatch.
- Per-broker and per-topic throughput need enhanced monitoring (`PER_BROKER` or
  `PER_TOPIC_PER_BROKER`) on the cluster, which has a CloudWatch cost.

## Troubleshooting

| Problem | Fix |
|---|---|
| `aws: command not found` | Install the AWS CLI v2 (step 1). |
| Expired token, or unable to locate credentials | Sign in again, for example `aws sso login --profile my-profile`. |
| `AccessDenied` / not authorized to perform an action | Attach the read-only policy (step 3), or add the action named in the error. |
| "No clusters found" but you have one | Wrong region or account. Tell Claude the region, and check `aws sts get-caller-identity`. |
| No lag for a consumer group | MSK reports lag only for groups that commit offsets to Kafka, with about a minute's delay. |

Running `/fulcrum-lite:getting-started` finds most of these for you. More in the
[user guide](docs/USER_GUIDE.md#troubleshooting).

## Safety

- **Read-only.** It runs only AWS CLI `list`, `describe` and `get` commands, and refuses to create,
  alter, delete, reset offsets, reassign partitions, restart connectors or change anything, even
  if asked.
- **You approve every command.** Claude Code asks before each one runs.
- **AWS only.** It talks only to AWS in your own account through the AWS CLI, never to your brokers
  or any other server. It sends no telemetry.
- **No secrets, no messages.** It never reads files under `~/.aws`, never reads Kafka messages, and
  masks secret-looking values in connector configurations.

## Version 0.2.3

0.2.3 uses only the AWS CLI. Next to 0.1.0 it adds the `getting-started` skill, the user guide,
MSK Connect, MSK configuration revisions, per-broker metrics, more Glue reads, and insights such as
telling a stuck consumer group from a slow one. See [CHANGELOG.md](CHANGELOG.md).

## License

MIT. See [LICENSE](LICENSE). Privacy: [PRIVACY.md](PRIVACY.md).
