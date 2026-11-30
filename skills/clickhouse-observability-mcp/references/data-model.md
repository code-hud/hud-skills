# Hud Runtime Data Schema (ClickHouse / ClickStack data plane)

Hud's runtime sensor collects flow- and function-level metrics, errors, and execution
traces from your services. The Hud OTel collector writes all of it into **one ClickHouse
database** (`hud_otel` unless your admin chose another name), and you read both kinds with
**SQL** through the ClickHouse MCP's read-only query tool (`run_select_query` or equivalent):

- **Metrics** (runs, errors, latency, process health) live in **aggregated tables**
  (`endpoint_*`, `function_*`, `process_metrics*`), summed by the collector's materialized views.
  Use for "how often / how fast / how many errors", trends, and rates.
- **Forensics** (per-request execution traces for errors, slow requests and healthy baselines)
  live in **`otel_logs`**. The full trace — request/response
  bodies, params, stacks, outbound calls — is in the record's `Body`. Use for "why did it fail / what threw".

**Resolve the database and tables before you query.** Find the database holding
`endpoint_durations` and `otel_logs` (default `hud_otel`) with one query:
`SELECT database, name FROM system.tables WHERE name = 'endpoint_durations' OR name ILIKE '%otel_logs%'`.
Use it as `<db>` below and keep it for the whole investigation. Prefer this over a table-listing
tool that returns every table's full DDL, which is large for these wide tables. `otel_logs` is the collector's
default name for the log table; if the database lists it under another name, use that name
wherever this skill says `otel_logs`.
`DESCRIBE TABLE <db>.<table>` gives exact column names.

## Core Concepts

Every row is identified by **readable string columns** — scope and correlate by these:

- **Functions**: `function` + `file`. `content_hash` is the per-version id (a body edit / deployment = new value). The calling function is `caller` + `caller_file`. Instrumented third-party functions carry `hud.function.third_party_module` in the `attributes` map.
- **Flows**: entry points; `flow_type` is the kind of entry point (e.g. `http`, `graphql`, `kafka`, `sqs`). **Always identified by `flow`** (e.g. `http|/users/:id|get`). Queue flows also have `destination` (the topic/queue).
- **Services**: `service`; `instance` is the SDK session (one per process) and `pod` its Kubernetes pod when known; environment is `env`.
- **Deployments**: `deployment` is the app's configured deployment id (e.g. a commit sha), **the same value across every function in one deployment**, empty when the app doesn't set it. Never surface its value. Each `content_hash` marks a different deployed version of one function.
- **Issues (errors)**: a group of errors sharing a signature, the 16-hex **`fingerprint`** (e.g. `e2a5edce718cf0e9`) on the flow tables and forensic records alike. A function's escaped exception class is `error_type` on `function_metrics_1h` and `function_counters`.

## Query Rules

- Every query MUST be scoped by **environment**, **service** and **time** (plus any other relevant dimension: flow, function). **Always pin one environment** (`env`, on metrics and forensics alike), defaulting to `production` unless the user asked for another; the sole exception is when you're **explicitly comparing across services or environments**, where that dimension becomes a `GROUP BY` instead of a fixed filter. Under-filtering returns INCORRECT data (rows from different services or environments summed together). Every table is sorted by `env` and service first, so these filters are also what makes queries fast.
- Always add a `LIMIT`, and never select `Body` across many forensic rows — aggregate, or pick a few records first.
- Metric rows are **deltas**: each holds what happened since the previous export. Aggregate them with **`sum(...)`** (`sumMap(buckets)` for histograms), never `rate()`, `increase()` or a last value. Exports run every 5 minutes by default, so bucket time by at least that, and expect the last few minutes to be missing.
- **Identity, scoping & matching** — scope and correlate across metrics and forensics by **shared VALUES**. There are no numeric row ids. **Match by service and flow first** — they're the primary correlation key and the scope every query should carry; the error **`fingerprint`** is the second key. Correlate by value:
  - flow (**primary**): metrics `service` + `flow` ⇔ forensics `ServiceName` + `flow`.
  - error (**secondary**): metrics `fingerprint` ⇔ forensics `fingerprint`. The exception class lives in `Body` / `LogAttributes['hud.issue.sources']`, not in a metric column.
  - function: metrics `function` + `file` ⇔ the throwing function in forensics `Body` (`exceptions[].executionFlow[].function`) or `LogAttributes['hud.issue.sources']`.
  - deployment / session: metrics `deployment` / `instance` ⇔ forensics `deployment` / `ResourceAttributes['service.instance.id']`.
- Never query by flow or function name without a service — the same name can exist in several services.

---

# Part A — Metrics

## Choosing a table

| Table                                                     | Time column  | Kept                     | Holds                                                                                          | Use when / missing                                                                                        |
| --------------------------------------------------------- | ------------ | ------------------------ | ---------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `endpoint_durations`                                      | `t` (export) | 30 days                  | runs, durations, queue latency (`e2e_*`)                                                       | sub-hour buckets over a window of up to a few hours (e.g. around a deployment)                            |
| `endpoint_counters`                                       | `t` (export) | 30 days                  | issues (by `fingerprint`), messages, calling runs                                              | sub-hour buckets over a window of up to a few hours                                                       |
| `endpoint_metrics_union`                                  | `t` (export) | 30 days                  | both of the above in one view, plus `calls`                                                    | sub-hour buckets over up to a few hours, when you need duration metrics and counters together             |
| `endpoint_metrics_1h`                                     | `hour`       | 90 days                  | runs, durations, issues, messages, calling runs, per hour                                      | when you need the session (`instance`)                                                                    |
| `endpoint_metrics_lean_1h`                                | `hour`       | 180 days                 | the same, per hour                                                                             | **default for exploring flows**; no `instance`                                                            |
| `function_durations`                                      | `t` (export) | 30 days                  | sampled durations                                                                              | sub-hour buckets over a window of up to a few hours                                                       |
| `function_counters`                                       | `t` (export) | 30 days                  | exact calls, errors (by `error_type`)                                                          | sub-hour buckets over a window of up to a few hours                                                       |
| `function_metrics_1h`                                     | `hour`       | 90 days                  | calls, errors, sampled durations, per hour                                                     | when you need the caller (`caller`, `caller_file`), version (`content_hash`) or `error_type`              |
| `function_metrics_lean_1h`                                | `hour`       | 180 days                 | the same, per hour                                                                             | **default for exploring functions**; no `caller`, `content_hash` or `error_type`                          |
| `process_metrics` / `process_metrics_1h`                  | `t` / `hour` | 30 / 90 days             | CPU, memory, event loop, uptime per `instance` / `pod`                                         | "was the host saturated"; the hourly table by default, the export table for a window of up to a few hours |
| `endpoints`, `functions`                                  | —            | 180 days since last seen | when each flow / function was last seen (no metrics)                                           | when a flow or function was last seen                                                                     |
| `deployments`                                             | —            | 365 days since last seen | each deployment of a service: first session start, last report                                 | finding deployments and their times                                                                       |
| `function_versions`                                       | —            | 180 days since last seen | each function version (`content_hash`): first and last call, the deployment that introduced it | finding which functions a deployment changed                                                              |
| `otel_metrics_sum`, `_gauge`, `_exponential_histogram`, … | `TimeUnix`   | 3 days                   | raw OTLP points, as the SDK sent them                                                          | metrics no other table has (CPU limit, CPU time, V8 heap)                                                 |

**Pick the table by range, grain and the columns you need.** Explore with the `_lean_1h` tables;
switch to `_1h` only when you need the additional info it keeps (see the table). Read the export-grain tables only for a window of up to a few hours that needs finer than hourly buckets. At that grain, read
`endpoint_metrics_union` to compute an error rate (issues over runs) in one query. Hourly tables hold the hour a point **ended** in. Their numeric columns are plain sums, so `sum(duration_count)` works on every table; only the hourly `attributes` column is an aggregate state (see "Which other attributes did the runs have?").

## Columns

### Flow tables (`endpoint_*`)

The `endpoint_*` tables hold the metrics of every flow, not only HTTP endpoints. Users often say "endpoint" for any flow.

**`endpoint_metrics_lean_1h`** (the default) — `hour, env, service, flow, flow_type, method, route, status_code, end_reason, destination, deployment` and:

- `duration_count` — runs. **Flows are not sampled, so this is the exact number of runs.** Errored HTTP runs are those with a 5xx `status_code` (a string, e.g. `'500'`; empty when unknown).
- `duration_sum` (seconds) and `buckets` (the duration histogram, see "How busy and how slow is a flow?").
- `e2e_count`, `e2e_sum`, `e2e_buckets` — queue latency, from a message's publish/enqueue until its flow ended (Kafka, SQS, queues; zero for other flows).
- `issues` with `fingerprint`, `framework_result` (e.g. `'500'`, `'404'`), `caught` (`'true'` / `'false'`) and `user_error`: errored runs, counted **once per run under its fingerprint**. "Errored" is flow-type-specific and **includes framework-caught HTTP 4xx**, so split by `framework_result` before calling something a server error. `status_code` is empty on issue rows — `framework_result` is the outcome. Rows without an issue have `fingerprint = ''` and `issues = 0`, so `sum(issues)` gives 0 for error-free hours; filter `fingerprint != ''` only when grouping by fingerprint.
- `messages` with `destination`: messages handled by batch and queue flows.
- `runs_by_caller` (calling runs) with `status_code`, `parent_service` / `parent_flow` (the flow that called this one) and `root_service` / `root_flow` (the flow that started the chain); `parent_multiple` / `root_multiple` = `'true'` when ambiguous.

**`endpoint_metrics_1h`** — the same, plus `instance` (the session).

**Export grain** (`t` instead of `hour`, with `instance`): `endpoint_durations` holds the runs and latency columns, and `endpoint_counters` the `issues`, `messages` and `runs_by_caller` counters, one counter per row with `''` in the columns of the other counters. `endpoint_metrics_union` is a view that `UNION ALL`s the two, so runs, issues, messages and calling runs are read from one place: duration rows have `''` / 0 in the counter columns and counter rows the reverse, so just `sum` over both. It adds **`calls`** — the runs (`duration_count` on duration rows, 0 on counter rows) — so `sum(calls)` counts runs like in the function tables; averages stay `duration_sum / duration_count`. On counter rows `status_code` is the calling runs' status, so count 5xx runs as `sumIf(calls, startsWith(status_code, '5'))`, never `countIf`. Filters on `t` and the key columns reach both tables, so scope it like any table.

### Function tables

**`function_metrics_lean_1h`** (the default) — `hour, env, service, function, file, flow, deployment` and:

- `calls` — exact invocations; the traffic measure and the denominator for function error rate.
- `errors` — invocations an exception escaped.
- `duration_count`, `duration_sum` (seconds), `buckets`. Durations are **sampled**, so `duration_count` can be below `calls`; use it for latency, never for traffic.

**`function_metrics_1h`** — the same, plus `caller` / `caller_file` (the calling function), `content_hash` (the version) and `error_type` (the escaped exception class, e.g. `TypeError`; `''` on call rows).

**Export grain** (`t` instead of `hour`, with the `_1h` keys): `function_counters` holds `calls` and `errors` (with `error_type`), and `function_durations` the duration columns.

### Deployment tables

`deployments` — `env, service, deployment`, `first_seen` (when the deployment's earliest session started) and `last_seen` (its latest report). `function_versions` — `env, service, function, file, content_hash`, `first_seen` / `last_seen` (its first and last call) and `first_deployment` (the deployment of its first call, the one that introduced it). Rows merge in the background, so always aggregate: `min(first_seen)`, `max(last_seen)` and `argMinMerge(first_deployment)`, grouped by the key columns. When the app doesn't set `deployment`, `deployments` has no rows and `first_deployment` is `''`.

### Metadata tables

`endpoints` — `env, service, flow, last_seen`: every flow seen in the last 180 days (a service that sends process metrics also has a row with an empty `flow`). `functions` — `env, service, flow, function, last_seen`: every function seen, per flow. Use them only for when something was last seen, read with `max(last_seen)` grouped by the key columns.

### Process tables

`process_metrics` — per session (`instance`) and `pod`: `cpu_sum / cpu_count` (average CPU utilization, 0..1) and `cpu_max`; `memory_sum / memory_count` and `memory_max` (bytes) vs `memory_limit`; `elu_sum / elu_count` and `elu_max` (Node event loop utilization, 0..1); `uptime` (seconds, so the session started at `last_seen - uptime`). Use it to answer "was the host saturated". Metrics no table reads (CPU limit, CPU time, V8 heap) are only in the raw `otel_metrics_*` tables, for 3 days, by `ServiceName`, `MetricName`, `TimeUnix` and `Value`.

## Queries by question

For error rates and the issues behind them, follow [investigate-flow-error.md](investigate-flow-error.md); for what a deployment changed, [analyze-deployment-impact.md](analyze-deployment-impact.md).

### How busy and how slow is a flow?

`hud_duration_quantile(q, sumMap(buckets))` returns seconds. Define it in the query's `WITH` clause, as below, so it works on any server:

```sql
WITH (q, buckets) -> if(empty(buckets), nan,
  arrayFirst((v, c) -> c >= q * arrayCumSum(mapValues(buckets))[-1],
    arrayMap((k, n, c) -> exp2((k + 1 - (c - q * arrayCumSum(mapValues(buckets))[-1]) / n) / 4),
      mapKeys(buckets), mapValues(buckets), arrayCumSum(mapValues(buckets))),
    arrayCumSum(mapValues(buckets)))) AS hud_duration_quantile
SELECT flow, sum(duration_count) AS runs,
  arraySum(mapValues(sumMap(buckets))) AS samples,
  round(1e3 * sum(duration_sum) / nullIf(runs, 0), 1) AS avg_ms,
  round(1e3 * hud_duration_quantile(0.5, sumMap(buckets)), 1) AS p50_ms,
  round(1e3 * hud_duration_quantile(0.9, sumMap(buckets)), 1) AS p90_ms,
  round(1e3 * hud_duration_quantile(0.99, sumMap(buckets)), 1) AS p99_ms
FROM <db>.endpoint_metrics_lean_1h
WHERE env = '<env>' AND service = '<service>' AND hour >= now() - INTERVAL 1 DAY
GROUP BY flow ORDER BY runs DESC LIMIT 50
```

`buckets` maps a bucket index `k` to the runs in `(2^(k/4), 2^((k+1)/4)]` seconds, so any grain answers percentiles at about ±9%; `hud_duration_quantile` interpolates within the bucket that holds the quantile.

- **A percentile is only as good as its sample**, the bucket total `samples`. Always report it next to the percentile, and don't rank, compare or alert on a percentile with too few samples: a P50 of 2 runs, or a P99 of fewer than ~100, is noise — widen the time range or the scope instead.
- `samples` can be below `duration_count`: runs too short for the smallest bucket are counted in `duration_count` but not in `buckets`.
- `hud_attribute_count` is a function your ClickHouse admin creates with the Hud setup. If a query fails with `UNKNOWN_FUNCTION`, ask them to run it.

### How slow is a function?

Same as flows, from `function_metrics_lean_1h`. The histogram is sampled, so take the average from `duration_sum / duration_count` (not `/ calls`), and check `samples` before trusting a percentile:

```sql
WITH (q, buckets) -> if(empty(buckets), nan,
  arrayFirst((v, c) -> c >= q * arrayCumSum(mapValues(buckets))[-1],
    arrayMap((k, n, c) -> exp2((k + 1 - (c - q * arrayCumSum(mapValues(buckets))[-1]) / n) / 4),
      mapKeys(buckets), mapValues(buckets), arrayCumSum(mapValues(buckets))),
    arrayCumSum(mapValues(buckets)))) AS hud_duration_quantile
SELECT function, file, sum(duration_count) AS sampled_calls,
  arraySum(mapValues(sumMap(buckets))) AS samples,
  round(1e3 * sum(duration_sum) / nullIf(sampled_calls, 0), 2) AS avg_ms,
  round(1e3 * hud_duration_quantile(0.5, sumMap(buckets)), 2) AS p50_ms,
  round(1e3 * hud_duration_quantile(0.9, sumMap(buckets)), 2) AS p90_ms,
  round(1e3 * hud_duration_quantile(0.99, sumMap(buckets)), 2) AS p99_ms
FROM <db>.function_metrics_lean_1h
WHERE env = '<env>' AND service = '<service>' AND hour >= now() - INTERVAL 1 DAY
GROUP BY function, file ORDER BY sampled_calls DESC LIMIT 50
```

Add `flow` to the grouping for a function's latency inside one flow, or (on `function_metrics_1h`) `caller, caller_file` per call site. For traffic, add `sum(calls)` from the same table.

### How does a metric change over time?

Bucket by at least the export interval and fill the gaps yourself:

```sql
SELECT toStartOfInterval(t, INTERVAL 5 MINUTE) AS ts, sum(duration_count) AS runs
FROM <db>.endpoint_durations
WHERE env = '<env>' AND service = '<service>' AND flow = '<flow>' AND t >= now() - INTERVAL 6 HOUR
GROUP BY ts ORDER BY ts WITH FILL STEP INTERVAL 5 MINUTE
```

### Which other attributes did the runs have?

`endpoint_durations`, `function_durations` and their hourly tables also keep every attribute the
SDK sends that has no column of its own (e.g. `telemetry.sdk.version`, `hud.function.kind`, `cloud.region`)
in `attributes` (up to 1000 values each) and the runs/calls per value in `attribute_counts`:

```sql
SELECT k AS attribute, v AS value, hud_attribute_count(k, v, counts) AS runs
FROM (
  SELECT groupUniqArrayArrayMapMerge(1000)(attributes) AS vals, sumMap(attribute_counts) AS counts
  FROM <db>.function_metrics_lean_1h
  WHERE env = '<env>' AND service = '<service>' AND hour >= now() - INTERVAL 1 DAY
)
ARRAY JOIN mapKeys(vals) AS k, mapValues(vals) AS vs
ARRAY JOIN vs AS v
ORDER BY attribute, runs DESC
LIMIT 200
```

On the export-grain tables use `groupUniqArrayArrayMap(1000)(attributes)` instead of `…Merge`. Values sharing a hash bucket add up, so the counts are an upper bound.

---

# Part B — Forensics (`otel_logs`)

Forensic records are rows of `<db>.otel_logs` with **`EventName = 'hud.forensic'`**; the table also
holds any other logs sent through the collector, so always filter on it. A record's kind is
**`forensic_type`** — `error` (failed flow), `duration` (slow flow), or `baseline` (healthy-run
control sample); filter on the types you need.

## Forensic record fields

Each record is one sampled flow. The fields below are columns or map lookups; everything else
(exception class, throwing function, stack, outbounds, machine metrics) lives in `Body` (see below).
Map values are **strings** (`'500'`, `'true'`). `env`, `deployment`, `flow`, `forensic_type` and
`fingerprint` are columns copied from the maps, with the same values as the metric tables' columns, so
filter and join on them (e.g. `JOIN endpoints` on `env`, service and `flow`).

| Field                                                                                               | Description                                                                                                                                                 |
| --------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Timestamp`                                                                                         | Flow start, `DateTime64(9)`; scope by it. Flow end = `Timestamp` + `Body.duration` (nanoseconds).                                                           |
| `forensic_type`                                                                                     | Why the flow was sampled — `error`, `duration` or `baseline`.                                                                                               |
| `env`                                                                                               | Environment.                                                                                                                                                |
| `ServiceName`                                                                                       | Service.                                                                                                                                                    |
| `flow` (+ `LogAttributes['code.flow.type']`)                                                        | Flow identifier. Always populated — **always include it.**                                                                                                  |
| `deployment` / `ResourceAttributes['service.instance.id']`                                          | Deployment and session.                                                                                                                                     |
| `LogAttributes['http.response.status_code']`                                                        | HTTP status — split server errors from framework-caught 4xx.                                                                                                |
| `fingerprint`                                                                                       | Error signature id (error forensics only).                                                                                                                  |
| `LogAttributes['hud.issue.sources']`                                                                | The error's `ExceptionClass@file:function` entries, as a JSON array string — the throwing class + function.                                                 |
| `LogAttributes['hud.issue.framework_result']` / `['hud.issue.caught']` / `['hud.issue.user_error']` | Framework outcome (e.g. `500`), whether the error was caught, and the user-reported error message.                                                          |
| `TraceId`                                                                                           | The flow's OpenTelemetry/W3C trace id when the app runs under an external tracer; empty otherwise. Use it to find the same request in your traces and logs. |
| `Body`                                                                                              | The full investigation as a **JSON string** (see below).                                                                                                    |

## Reading the forensic `Body`

`Body` is the whole investigation serialized as JSON with a stable shape. Read values with
`JSONExtractString` / `JSONExtractFloat` / `JSONExtractRaw` and a path of keys and **1-based** array
indexes, e.g. `JSONExtractString(Body, 'exceptions', 1, 'name')`. Use this map to go straight to the key that answers your question:

| To answer…                                             | Read in `Body`                                                                                                                                |
| ------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------- |
| Which flow failed, and how?                            | `context.type` · `context.method` · `context.route` · `context.status_code`                                                                   |
| What did the caller send and get back?                 | `context.request_body` · `context.query` · `context.params` · `context.response_body`                                                         |
| What threw, and where in the code?                     | `exceptions[].name` · `.message` · `.stackTrace` · `.executionFlow[]`; `totalExceptionsCount` (`exceptions[]` empty for framework-caught 4xx) |
| Did a dependency cause it (DB/API call, its duration)? | `outbounds[]` · `totalOutboundsCount` (+ `outboundAggregation`)                                                                               |
| Was the host unhealthy at the time?                    | `context.machine_metrics` (`cpu_usage`, `memory_usage`, `event_loop_utilization`) · `context.system_info`                                     |
| Was it caught, and by what?                            | `caught` · `errorBreakdown.framework_result`                                                                                                  |
| How long did it take?                                  | `duration` (**nanoseconds**: `JSONExtractFloat(Body, 'duration') / 1e6` is ms)                                                                |

Notes: in each `executionFlow`, index `1` is where the error occurred and the last entry is the top
caller; a frame's `function` and `caller` are objects keyed by `code.function.name` and
`code.file.path`, so the throwing function is
`JSONExtractString(Body, 'exceptions', 1, 'executionFlow', 1, 'function', 'code.function.name')`;
`exceptions` can hold several entries (`JSONLength(Body, 'exceptions')`); not every forensic has `outbounds`.

If a key isn't where the map says (SDK/version drift), pull one record and list its keys before going deeper:

```sql
SELECT kv.1 AS key, left(kv.2, 200) AS value
FROM (SELECT Body FROM <db>.otel_logs
      WHERE EventName = 'hud.forensic' AND env = '<env>' AND ServiceName = '<service>'
        AND Timestamp >= now() - INTERVAL 1 DAY AND fingerprint = '<fingerprint>'
      ORDER BY Timestamp DESC LIMIT 1)
ARRAY JOIN JSONExtractKeysAndValuesRaw(Body) AS kv
```

Go one level down with `JSONExtractKeysAndValuesRaw(Body, 'context')` (or any other path).

## Querying forensics

To cluster error forensics into issues, pull records and compare them with `baseline` controls, follow [investigate-flow-error.md](investigate-flow-error.md). Get error and traffic frequency from the metrics, not from forensics: forensics are a **sampled** subset.
