---
name: getting-started
description: Show what Fulcrum Lite can do and check whether the user's machine and AWS account are set up for it, using only read-only commands. Use when the user asks what Fulcrum Lite (or this Kafka / MSK plugin) can do, how to set it up or get started, what they can ask, or why it isn't working, and on first use.
when_to_use: 'Examples: "what can Fulcrum Lite do?", "how do I set up Fulcrum Lite?", "check my Fulcrum Lite setup", "why can''t you see my Kafka cluster?", "what can I ask about MSK?"'
---

# Getting started with Fulcrum Lite

Do two things: show the user what they can ask, then (if they agree) check their setup and report
what works and what's missing. Everything here is read-only. The question-answering itself is done
by the `kafka-insights` skill; its reference files are in `../kafka-insights/`.

## 1. Show what they can ask

Show this list (keep the wording short; adapt the examples if the user mentioned their own topic,
group or registry names):

| Area | Example questions | Needs |
|---|---|---|
| Clusters and brokers | "List my MSK clusters" · "Is my cluster healthy?" · "Which broker has the most disk used?" · "When will the disk fill up?" · "What's in the broker config?" | AWS CLI |
| Topics | "How many partitions does orders have?" · "Is payments under-replicated?" · "Which topics have non-default settings?" · "How busy is clickstream?" | AWS CLI (MSK topic APIs); throughput needs per-topic monitoring |
| Consumer groups | "Which consumer group is lagging?" · "Is billing's lag growing?" · "Is billing stuck or just slow?" | AWS CLI (CloudWatch lag metrics) |
| Connectors | "Is my S3 sink connector running?" · "Why did the Debezium connector fail?" | AWS CLI (MSK Connect) |
| Glue schemas | "What schemas are in the payments registry?" · "What changed in OrderCreated v3 to v4?" · "Would this new schema break consumers?" · "Which topics have no schema?" | AWS CLI |

Then say: everything is read-only, Claude Code asks before each command runs, and nothing reads
Kafka messages. Offer to check their setup now.

## 2. Check the setup (only if the user agrees)

Ask for the region and AWS profile first if they aren't known (`aws configure list` shows the
defaults). Add `--region <region>` and `--profile <name>` if given, plus
`--output json --no-cli-pager`, to every `aws` command. Run the checks in order, and skip the
ones that can't work after an earlier failure (for example, everything after a failed sign-in).

```
aws --version
aws configure list
aws sts get-caller-identity
aws kafka list-clusters-v2 --max-results 10 --query "ClusterInfoList[].{Name:ClusterName,Type:ClusterType,State:State,Arn:ClusterArn}"
```

If there is more than one cluster, ask which one to check. Then, for that cluster:

```
aws kafka describe-cluster-v2 --cluster-arn <cluster-arn> --query "ClusterInfo.{State:State,Type:ClusterType,Version:Provisioned.CurrentBrokerSoftwareInfo.KafkaVersion,Brokers:Provisioned.NumberOfBrokerNodes,Monitoring:Provisioned.EnhancedMonitoring,Auth:Provisioned.ClientAuthentication}"
aws kafka list-topics --cluster-arn <cluster-arn> --max-results 1
aws cloudwatch list-metrics --namespace AWS/Kafka --metric-name SumOffsetLag --dimensions Name="Cluster Name",Value=<cluster-name> --max-items 5
aws glue list-registries --max-results 5
aws kafkaconnect list-connectors --max-results 5
```

## 3. Report

One table, one row per check, with ✅ works, ⚠️ works with a limit, or ❌ doesn't work, and a
short "what it means / how to fix" column. Then a one-line summary of which question areas work
right now. Common results:

| Result | Meaning and fix |
|---|---|
| `aws` not found | Install AWS CLI v2: https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html |
| `get-caller-identity` fails (expired token, no credentials) | Sign in first, for example `aws sso login --profile <name>` (the user runs it) |
| `AccessDenied` on any command | The identity is missing that action. Name the action from the error and point to `iam/fulcrum-lite-readonly-policy.json` in the plugin (also at https://github.com/rmavuluri/fulcrum-lite/blob/main/iam/fulcrum-lite-readonly-policy.json) |
| No clusters | Wrong region or account. Ask which region the cluster is in and check there |
| `list-topics` unsupported for the cluster | The MSK topic APIs don't support this cluster type or Kafka version. Health and lag still work through CloudWatch |
| No `SumOffsetLag` metrics | No consumer group has committed offsets recently, or the cluster doesn't report lag yet |
| Enhanced monitoring `DEFAULT` | Per-broker and per-topic throughput metrics are limited. `PER_BROKER` or `PER_TOPIC_PER_BROKER` adds them (a cluster change the user would make, at extra CloudWatch cost) |
| No registries / no connectors | Fine if they don't use Glue or MSK Connect |

Finish with two or three example questions that will work for them right now, using their real
cluster, registry or connector names.

## Rules

- Read-only only: the commands above, nothing else. Never install software, sign in, edit files or
  change AWS or Kafka resources. Give the user the command when something is theirs to run.
- AWS CLI only: never connect to Kafka brokers or Connect workers, and never run Kafka client
  tools or other network tools.
- Never print secrets: don't read files under `~/.aws`.
- Never read Kafka messages.
- One plain command per call: no `;` or `&&` chains, loops or shell variables. Run independent
  checks as separate calls in parallel.
