---
name: clickhouse-observability-mcp
description: Use when investigating production errors, slow endpoints or flows (queues, GraphQL, etc.), or deployment regressions with runtime-sensor data (metric tables and otel_logs forensics in ClickHouse) through the ClickHouse Cloud remote MCP server.
---

# Runtime sensor data on ClickHouse

Everything this skill needs is in this folder. It does not load instructions from
anywhere else.

## Playbooks

**Always start with [references/data-model.md](references/data-model.md)** — it describes how to
use Hud's data in ClickHouse — then open the playbook that matches the task.

| Task                                                    | File                                                                               |
| :------------------------------------------------------ | :--------------------------------------------------------------------------------- |
| How to use Hud's data: tables, columns and SQL formulas | [references/data-model.md](references/data-model.md)                               |
| Understand an alert, find the root cause and solve it   | [references/triage-hud-alert.md](references/triage-hud-alert.md)                   |
| Find which flows error, which function throws, and why  | [references/investigate-flow-error.md](references/investigate-flow-error.md)       |
| Did a deployment make things slower or more error-prone | [references/analyze-deployment-impact.md](references/analyze-deployment-impact.md) |

## Updates

This skill is versioned and installed from the `code-hud/hud-skills` repository.
It never downloads, applies or checks for updates itself. If the user asks whether
a newer version exists, tell them they can run `npx skills@1.7.4 check` and, if
they want it, `npx skills@1.7.4 update clickhouse-observability-mcp`.
The user decides whether to update.
