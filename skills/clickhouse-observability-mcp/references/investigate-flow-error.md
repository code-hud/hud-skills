# Investigate Flow Errors with Hud (ClickHouse)

> **Read [data-model.md](data-model.md) first** and apply it as you investigate.

Use this playbook to investigate errors in a service's flows. Narrow them down by time, status code, exception or function.

## Investigation essentials

- Use **metrics** for error _rates, counts, and trends_, and **forensics** (`<db>.otel_logs`) for _why it failed / what threw / what payload arrived_.
- **Always separate two error rates**:
  - **Total flow error rate** = errored runs / runs — how broken the flow is overall. The errored runs are the `issues` counter alone: it already applies each flow type's definition of "errored". The runs are `duration_count` (exact, flows are not sampled), except **SQS, which divides by messages**.
  - **Per-issue error rate** — a single flow often mixes several distinct **issues** (`fingerprint`), each with its own exception and root cause. Decompose the total per `fingerprint`.
- Identify a forensic record by `Timestamp`, `ServiceName`, `flow` and `forensic_type` (`error`, `duration` or `baseline`).
- Always filter `forensic_type` to the types you need: `error` to cluster errors, plus `baseline` records of the same flow as healthy controls when the failing shape isn't obvious.

## Workflow

1. Find the affected flows and their total error rate, then decompose each into per-issue counts by `fingerprint` (query 1).
2. If the errors started at a specific time, find when with an hourly series, and switch to `endpoint_metrics_union` for sub-hour buckets around it.
3. Cluster the error forensics by fingerprint and pull 2–3 `error` records per dominant fingerprint (queries 2 and 3).
4. Inspect `Body` (`context`, `exceptions`, `outbounds`, `context.machine_metrics`) and compare against a `baseline` record of the same flow if needed to isolate the root cause.

## Query Examples (`run_select_query`)

### 1. Flow error rate — total vs per-issue

Total error rate per flow (HTTP counts only 5xx outcomes; SQS divides by messages):

```sql
SELECT flow, flow_type, sum(duration_count) AS runs, sum(messages) AS total_messages,
  sumIf(issues, flow_type != 'http' OR startsWith(framework_result, '5')) AS errored,
  round(100 * errored / nullIf(if(flow_type = 'sqs', total_messages, toFloat64(runs)), 0), 2) AS error_rate_pct
FROM <db>.endpoint_metrics_lean_1h
WHERE env = 'production' AND service = '<service>' AND hour >= now() - INTERVAL 1 DAY
GROUP BY flow, flow_type HAVING runs > 0 ORDER BY errored DESC LIMIT 20
```

For the share of HTTP runs that returned a 5xx, use `sumIf(duration_count, startsWith(status_code, '5')) / sum(duration_count)` on the same table. For sub-hour buckets, run the same on `endpoint_metrics_union` (filtering on `t`), where `sum(calls)` is the runs.

Per-issue breakdown for one flow, with each issue's share of the flow's runs:

```sql
SELECT fingerprint, framework_result, caught, sum(issues) AS occurrences,
  round(100 * occurrences / (
    SELECT sum(duration_count) FROM <db>.endpoint_metrics_lean_1h
    WHERE env = 'production' AND service = '<service>' AND flow = 'http|<path>|post'
      AND hour >= now() - INTERVAL 1 DAY), 2) AS issue_rate_pct
FROM <db>.endpoint_metrics_lean_1h
WHERE env = 'production' AND service = '<service>' AND flow = 'http|<path>|post'
  AND hour >= now() - INTERVAL 1 DAY AND fingerprint != ''
GROUP BY fingerprint, framework_result, caught ORDER BY occurrences DESC LIMIT 20
```

To narrow down by function, rank function error rates; the denominator is the exact `calls` (the duration histogram is sampled). Add `flow` to scope it to one flow:

```sql
SELECT function, file, sum(calls) AS total_calls, sum(errors) AS total_errors,
  round(100 * total_errors / nullIf(total_calls, 0), 2) AS error_rate_pct
FROM <db>.function_metrics_lean_1h
WHERE env = 'production' AND service = '<service>' AND hour >= now() - INTERVAL 1 DAY
GROUP BY function, file HAVING total_calls > 0 ORDER BY total_errors DESC LIMIT 20
```

### 2. Cluster errors into signatures (`<db>.otel_logs`)

```sql
SELECT fingerprint, flow,
  any(JSONExtractString(Body, 'exceptions', 1, 'name')) AS exception,
  left(any(JSONExtractString(Body, 'exceptions', 1, 'message')), 200) AS message,
  count() AS forensics, max(Timestamp) AS last_seen
FROM <db>.otel_logs
WHERE EventName = 'hud.forensic' AND forensic_type = 'error'
  AND env = 'production' AND ServiceName = '<service>' AND Timestamp >= now() - INTERVAL 1 HOUR
GROUP BY fingerprint, flow
ORDER BY forensics DESC LIMIT 20
```

### 3. Pull forensic records for a flow & compare with a `baseline` control

```sql
SELECT Timestamp, forensic_type, fingerprint,
  JSONExtractString(Body, 'exceptions', 1, 'name') AS exc_name,
  JSONExtractString(Body, 'exceptions', 1, 'message') AS exc_message,
  Body
FROM <db>.otel_logs
WHERE EventName = 'hud.forensic' AND forensic_type IN ('error', 'baseline')
  AND env = 'production' AND ServiceName = '<service>' AND flow = 'http|<path>|post'
  AND Timestamp >= now() - INTERVAL 7 DAY
ORDER BY Timestamp DESC LIMIT 6
```

To pin one issue, query its `error` records with `AND fingerprint = '<fingerprint>'`, and the `baseline` controls separately (they have no fingerprint).

If an MCP response truncates a long `Body`, inspect `length(Body)` and read chunks via `substring(Body, <start>, 2000)`.
