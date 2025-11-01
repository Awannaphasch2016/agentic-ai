
# One-Page Laminated: "8-bit" Orchestration Pattern (AWS)

Keep this on one screen or print it. ASCII-safe.

## 0) TL;DR Defaults
- Business transaction with ordering/compensation -> **Step Functions Standard**
- High-TPS short flows behind APIs -> **Step Functions Express (sync)** + **Lambda**
- Ecosystem events (fan-out, many producers/consumers) -> **EventBridge**
- Work queues with back-pressure -> **SQS + Lambda/ECS**
- Real-time streams -> **Kinesis/MSK**
- Batch ETL -> **Glue**; Custom big data -> **EMR/EMR Serverless**
- Long-lived app logic (code-first) -> **Temporal** (or Step Functions Standard if service-centric)

---

## 1) Yes/No Decision Flow (Answer top-down)

1. Is there a single business transaction that needs strict step ordering, retries, and compensations?
   - Yes -> **Step Functions Standard**
   - No  -> 2

2. Do producers/consumers need to evolve independently (loose coupling, many listeners), possibly cross-account/region?
   - Yes -> **EventBridge** (choreography). Optionally emit to multiple buses.
   - No  -> 3

3. Does the workflow need end-to-end visibility (maps, per-state policies) and branching/parallel/join?
   - Yes -> **Step Functions** (Standard if long; Express if short/high TPS)
   - No  -> 4

4. Is the interaction primarily request/response under seconds (API-like)?
   - Yes -> **API Gateway -> Lambda/ECS**, optionally **SFN Express sync** for short chains
   - No  -> 5

5. Is the load bursty with need for buffering/back-pressure and at-least-once delivery?
   - Yes -> **SQS + Lambda/ECS** (idempotent consumers, DLQ)
   - No  -> 6

6. Do you need pub/sub routing based on event patterns across many targets and SaaS integrations?
   - Yes -> **EventBridge** (rules, buses, schema registry)
   - No  -> 7

7. Is the data plane streaming (seconds) rather than batch (minutes+)?
   - Streaming -> **Kinesis/MSK** + consumers; coordinate with **EventBridge** or **SFN**
   - Batch -> **Glue** or **EMR/EMR Serverless**

8. Will any single execution last hours to months with timers, human-in-loop, or waiting on external processes?
   - Yes -> **Step Functions Standard** or **Temporal** (choose **Temporal** if logic-heavy in app code)
   - No  -> Done (use choices above)

---

## 2) Default Choices Matrix (choose first that applies)

| Constraint | Default |
|---|---|
| Strict ordering + compensation | Step Functions Standard |
| High TPS, short-lived orchestration | Step Functions Express |
| Many producers/consumers, loose coupling | EventBridge |
| Back-pressure, work queue | SQS + Lambda/ECS |
| Real-time streams | Kinesis/MSK |
| Batch ETL (serverless Spark) | Glue |
| Custom/tuned big data stacks | EMR / EMR Serverless |
| Long-lived code-first workflows | Temporal |
| API front-door | API Gateway + Lambda/ECS |

---

## 3) Minimal Patterns You Will Reuse

- **Sagas (compensations):** Step Functions with Try/Catch and compensating tasks per step.
- **Fan-out + async:** EventBridge rule -> targets (Lambda, Step Functions, Kinesis, SQS).
- **Queue worker pool:** SQS -> Lambda/ECS; idempotency keys; DLQ + alarms.
- **Stream processing:** Kinesis -> Lambda/Flink -> (emit events) EventBridge.
- **Batch ETL:** EventBridge schedule -> Glue job -> write to S3 -> emit completion event.
- **API chain (short):** API Gateway -> SFN Express sync -> N states -> response.
- **Human-in-loop long-run:** Step Functions Standard or Temporal with wait states/timers.

---

## 4) Guardrails (never skip)

- **Idempotency:** every consumer must handle duplicate messages (use keys/tokens).
- **Retries + DLQs:** configure backoff and DLQ for SQS/Lambda; Catch/Retry in SFN.
- **Correlation IDs:** propagate across logs, events, and state machines.
- **Schema discipline:** versioned event shapes; reject unknown breaking changes.
- **Blast radius:** separate EventBridge buses per domain; least-privilege IAM per step.
- **Observability:** metrics for throughput, errors, age-of-oldest, DLQ depth; SFN execution history.
- **Quotas/timeouts:** choose Standard vs Express with duration/throughput in mind.

---

## 5) Quick Selection Pseudocode

```
if transaction_needs_compensation: use StepFunctions(Standard)
elif many_independent_consumers or cross_account: use EventBridge
elif short_api_chain: use StepFunctions(Express sync)
elif need_buffering/back_pressure: use SQS + compute
elif streaming_data: use Kinesis/MSK (+ EventBridge for routing)
elif batch_etl: use Glue or EMR(Serverless)
elif long_lived_code_logic: use Temporal
else: favor simple Lambda/ECS + minimal choreography
```

---

## 6) Anti-Patterns (avoid)

- Rebuilding a workflow engine in Lambda/ECS.
- Forcing *all* inter-service comms through one orchestrator.
- Long loops in Lambda for ETL (use Glue/EMR instead).
- No idempotency with at-least-once delivery.
- Giant "God" event with mutable schema and no versioning.

---

## 7) Ops Checklist (day-1)

- DLQs wired and alarms on error rates / age-of-oldest / DLQ depth.
- Correlation ID standard documented.
- Event schema registry and versioning policy.
- Runbooks for retries, replays, and compensations.
- Cost checks: SFN state transitions, EventBridge events, Kinesis shard counts.
- Test: chaos (duplicate events), failure injection, timeout paths.
