# Analyze Deployment Impact with Hud (ClickHouse)

> **Read [data-model.md](data-model.md) first** and apply it when comparing before vs after a deploy.

Investigate whether a deployment caused latency degradation or elevated errors by comparing telemetry across the deploy boundary.

## Critical Warning

**Do not automatically blame deployments.** Coincident changes often have unrelated causes:

- Traffic spikes or input mix shifts
- Host resource exhaustion (CPU, event loop, memory)
- External dependency slowdowns or errors
- Cold-cache warmup after container restart

**Always verify** that the affected functions actually belong to the deploy (a new `deployment` value or a new `content_hash`), run inside the degraded flow, and logically match the code change.

## Workflow

1. Identify the deploy boundary and the function versions it introduced, from `deployments` and `function_versions` (query 1).
2. Compare each flow's runs, p90 and error rate before vs after (query 2).
3. Rank the changed functions by p90 and error rate, old vs new `content_hash` (query 3).
4. Confirm the suspect functions ran under the degraded `flow` (add `flow` to query 3's grouping).
5. Rule out host saturation with `process_metrics` over the same window, and inspect `error` and `duration` forensics after the deploy to confirm the failing/slow mechanism (query 4).

## Query Examples (`run_select_query`)

### 1. Find the deploy boundary

The service's deployments, newest first; `started` is the deploy time (no rows when the app doesn't set `deployment.id`):

```sql
SELECT deployment, min(first_seen) AS started, max(last_seen) AS last_report
FROM <db>.deployments
WHERE env = 'production' AND service = '<service>'
GROUP BY deployment ORDER BY started DESC LIMIT 20
```

The function versions that deploy introduced (without `deployment.id`, use `HAVING first_call >= <deploy_time>`):

```sql
SELECT function, file, content_hash, min(first_seen) AS first_call, argMinMerge(first_deployment) AS introduced_by
FROM <db>.function_versions
WHERE env = 'production' AND service = '<service>'
GROUP BY function, file, content_hash
HAVING introduced_by = '<deployment>'
ORDER BY first_call LIMIT 100
```

### 2. Compare flows before vs after

With `deployment` set, group the hourly table by it (old vs new deploy, no time-window overlap):

```sql
SELECT flow, deployment, min(hour) AS first_seen, sum(duration_count) AS runs,
  arraySum(mapValues(sumMap(buckets))) AS samples,
  round(1e3 * hud_duration_quantile(0.9, sumMap(buckets)), 1) AS p90_ms,
  sumIf(issues, flow_type != 'http' OR startsWith(framework_result, '5')) AS errored,
  round(100 * errored / nullIf(runs, 0), 2) AS error_rate_pct
FROM <db>.endpoint_metrics_lean_1h
WHERE env = 'production' AND service = '<service>' AND hour >= <deploy_time> - INTERVAL 1 DAY
GROUP BY flow, deployment HAVING runs > 0 ORDER BY flow, first_seen LIMIT 100
```

Without it, split the export-grain view at the deploy time, over the same few hours on each side:

```sql
SELECT flow, if(t >= <deploy_time>, 'after', 'before') AS period, sum(calls) AS runs,
  arraySum(mapValues(sumMap(buckets))) AS samples,
  round(1e3 * hud_duration_quantile(0.9, sumMap(buckets)), 1) AS p90_ms,
  sumIf(issues, flow_type != 'http' OR startsWith(framework_result, '5')) AS errored,
  round(100 * errored / nullIf(runs, 0), 2) AS error_rate_pct
FROM <db>.endpoint_metrics_union
WHERE env = 'production' AND service = '<service>'
  AND t >= <deploy_time> - INTERVAL 3 HOUR AND t < <deploy_time> + INTERVAL 3 HOUR
GROUP BY flow, period HAVING runs > 0 ORDER BY flow, period LIMIT 100
```

For SQS flows divide `errored` by `sum(messages)` instead of the runs. Compare p90 only where both sides have enough `samples`.

### 3. Function p90 and error rate by `content_hash`

```sql
SELECT function, file, content_hash, min(hour) AS first_seen,
  sum(calls) AS total_calls, round(100 * sum(errors) / nullIf(total_calls, 0), 2) AS error_rate_pct,
  arraySum(mapValues(sumMap(buckets))) AS samples,
  round(1e3 * hud_duration_quantile(0.9, sumMap(buckets)), 1) AS p90_ms
FROM <db>.function_metrics_1h
WHERE env = 'production' AND service = '<service>' AND hour >= <deploy_time> - INTERVAL 1 DAY
GROUP BY function, file, content_hash HAVING total_calls > 0
ORDER BY function, file, first_seen LIMIT 100
```

A function with two `content_hash` rows changed in the deploy; compare its old and new row. Add `flow` to the grouping to confirm it ran in the degraded flow.

### 4. Forensics after the deploy time (`<db>.otel_logs`)

```sql
SELECT forensic_type, flow, fingerprint, count() AS forensics
FROM <db>.otel_logs
WHERE EventName = 'hud.forensic' AND forensic_type IN ('error', 'duration')
  AND env = 'production' AND ServiceName = '<service>'
  AND Timestamp >= <deploy_time> AND Timestamp < <deploy_time> + INTERVAL 6 HOUR
GROUP BY forensic_type, flow, fingerprint
ORDER BY forensics DESC LIMIT 20
```

With `deployment` set, add `deployment` to the grouping (or `AND deployment = '<deployment>'`) to keep only the new deploy's sessions.

A fingerprint that appears only after the deploy is a strong lead; check it in the metrics too (`fingerprint` on `endpoint_metrics_lean_1h`, `min(hour)`), since forensics are sampled.
