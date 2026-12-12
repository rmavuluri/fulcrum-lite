# Connectors: MSK Connect

Read MSK Connect, the AWS-managed Kafka Connect service, with the AWS CLI. A quick
`aws kafkaconnect list-connectors` shows whether the user has any connectors in the region.
Self-managed Kafka Connect clusters (on EC2, ECS, EKS or elsewhere) aren't covered: say so, and
suggest checking their consumer group lag in CloudWatch (see Insights below).

## MSK Connect (AWS CLI)

Add `--region <region>` (and `--profile <name>`) and `--output json --no-cli-pager` to each.

```
aws kafkaconnect list-connectors [--connector-name-prefix <prefix>] --query "connectors[].{Name:connectorName,State:connectorState,Arn:connectorArn,Created:creationTime}"
aws kafkaconnect describe-connector --connector-arn <connector-arn>
aws kafkaconnect list-custom-plugins
aws kafkaconnect describe-custom-plugin --custom-plugin-arn <plugin-arn>
aws kafkaconnect list-worker-configurations
aws kafkaconnect describe-worker-configuration --worker-configuration-arn <arn>
```

- `connectorState` is `RUNNING`, `CREATING`, `UPDATING`, `DELETING` or `FAILED`.
  `stateDescription` explains a failure.
- `describe-connector` also shows the capacity (provisioned workers or auto scaling min/max
  workers and MCUs), the Kafka cluster and its auth, the plugin, the Kafka Connect version, and
  `logDelivery` (where worker logs go).
- `connectorConfiguration` and the worker configuration's `propertiesFileContent` (Base64) can
  hold secrets. Show only the keys that matter (`connector.class`, `tasks.max`, `topics`, converters,
  `errors.*`), and mask any value whose key contains `password`, `secret`, `token`, `key` or
  `credential`.

### Metrics

```
aws cloudwatch list-metrics --namespace AWS/KafkaConnect --dimensions Name=ConnectorName,Value=<connector-name> --query "Metrics[].MetricName" --output text
```

Then read values with `get-metric-statistics` (same form as in aws-commands.md, namespace
`AWS/KafkaConnect`, dimension `ConnectorName`). Look for task counts (running versus errored),
CPU and memory use, worker count, and record rates (source poll rate, sink send rate). Use the
metric names `list-metrics` returns rather than guessing.

### Error logs

If `logDelivery.workerLogDelivery.cloudWatchLogs` is enabled, read only recent error lines:

```
aws logs filter-log-events --log-group-name <log-group> --start-time <epoch-millis> --filter-pattern ERROR --max-items 20 --query "events[].message"
```

Summarize the errors (exception class, failing task, the main message). Don't repeat record
contents if a log line happens to include them. If logs go to S3 or Firehose, say where and that
this plugin doesn't read them.

## Insights

- **Failed first:** connectors in `FAILED`, then connectors stuck in `CREATING` or `UPDATING`,
  then task errors in the metrics or logs.
- **Common failure causes** to suggest from the error text: authentication or authorization to
  the source or sink, a missing topic with auto-create off, serialization errors (wrong converter
  or schema registry settings, often `DataException` or `SerializationException`), a missing
  plugin class, and network timeouts to the external system.
- **Throughput and lag:** a sink connector is a consumer group, normally named
  `connect-<connector-name>`. Check its lag with the CloudWatch lag metrics in aws-commands.md.
- **Capacity:** MSK Connect at its maximum workers with high CPU or memory needs more capacity;
  `tasks.max` higher than the topic's partition count leaves sink tasks idle.

## Never run

- `aws kafkaconnect` `create-*`, `update-*`, `delete-*` or any command that changes state.
