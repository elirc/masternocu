# Observability & Operations

"How would I know this broke?" — answered per major flow, using what actually ships.

## The instruments

| Instrument | What it gives | Anchor |
| --- | --- | --- |
| Request logger + reqId | per-request line with duration; reqId correlates app logs to a request | [helper.ts#L70-L80](../../packages/core/server/src/helper.ts#L69-L80); reqId reaches SQL log context ([application.ts#L1395](../../packages/core/server/src/application.ts#L1383-L1399)) |
| SQL logger | every statement + executeTime | [application.ts#L1383-L1399](../../packages/core/server/src/application.ts#L1383-L1399) |
| Structured app loggers | level/transport/format via `LOGGER_*` env ([.env.example](../../.env.example)); core logger package | [packages/core/logger](../../packages/core/logger) |
| Audit manager | who did what, middleware-positioned right after reqId | [helper.ts#L78](../../packages/core/server/src/helper.ts#L78); [audit-manager](../../packages/core/server/src/audit-manager); plugin-audit-logs |
| Telemetry (metrics/traces) | OTel-style instrumentation core | [packages/core/telemetry](../../packages/core/telemetry); workflow queue gauge ([Plugin.ts#L411](../../packages/plugins/@nocobase/plugin-workflow/src/server/Plugin.ts#L411)) |
| Per-workflow loggers | one log stream per workflow id | [Plugin.ts#L258](../../packages/plugins/@nocobase/plugin-workflow/src/server/Plugin.ts#L258) |
| Durable state as observability | executions/jobs tables are queryable history | [Dispatcher](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L385) |
| Error surface | error-handler plugin formats failures | [plugin-error-handler](../../packages/plugins/@nocobase/plugin-error-handler) |

## "How would I know it broke?" per flow

- **API pipeline (Flow 1)**: symptom = 5xx rate or latency in request logs; drill-down = reqId → SQL lines. Gap to know: if a middleware swallows errors before the logger, you see nothing — keep error formatting *after* logging in the onion.
- **Sign-in (Flow 2)**: symptom = 401 spikes (credential stuffing? expired-policy change?). The distinct token-status codes ([auth.ts#L109-L155](../../packages/core/auth/src/base/auth.ts#L109-L155)) make 401s *classifiable* — log dashboards should split by error code, not just status.
- **UI schema (Flow 3)**: symptom = blank blocks client-side with 200s server-side. Server logs won't show it; you need client error boundaries/console. This asymmetry (server-healthy, UI-broken) is the e2e suite's justification.
- **Writes (Flow 4)**: symptom = rollbacks. A listener throwing inside the transaction surfaces as a failed *create* — attribute via the listener's own log lines; when debugging, disable suspicious plugins bisection-style.
- **Workflow (Flow 5)**: the model citizen — dropped events warn with workflow id ([Dispatcher.ts#L99-L120](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L93-L124)), pending counts are gauges, every run leaves rows. Alert on: executions stuck in `queued` (no consumer = worker down), event gauge growth (burst/backpressure).
- **Upgrade (Flow 8)**: migrations log per bucket ([application.ts#L809-L833](../../packages/core/server/src/application.ts#L809-L833)); a failed upgrade should stop boot loudly — verify your deploy surfaces container exit reasons.

## Operations notes

Deploy: Docker (root [Dockerfile](../../Dockerfile), [docker-compose.yml](../../docker-compose.yml)); upgrade runs schema sync on start in containers ([AGENTS.md](../../AGENTS.md)). Scale-out: master/worker modes + `CLUSTER_MODE` ([.env.example](../../.env.example)) with pub-sub for cross-instance sync ([pub-sub-manager](../../packages/core/server/src/pub-sub-manager)). Rollback: code rolls back by image; schema is forward-biased — backup before destructive migrations ([02-data-model](../03-architecture-and-patterns/02-data-model-and-persistence.md#how-to-safely-change-schema-here-the-procedure)).

The senior habit to build: **every feature PR answers "what log line/metric/row proves this is working in prod?"** If the answer is "nothing," you shipped a black box. Interviewers hear this as instant seniority — use it in behavioral answers about incidents.

Drill: for [ticket 16](../06-contribution-practice/01-good-first-tickets.md#ticket-16-add-a-trace-level-log-for-dropped-workflow-events)'s subject (dropped workflow events), write the exact alert rule you'd configure (signal, threshold, runbook line). Self-grade — Strong: your alert fires on the *absence* of expected activity, not just presence of errors.
