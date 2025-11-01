# AWS System Design Trade-off Framework

## The Big Axes

### 1) Orchestration vs Choreography
- **Orchestration** = one “conductor” coordinates steps, has end-to-end visibility, error handling, retries, compensation.  
  - **AWS fit**: Step Functions (state machines with Choice/Parallel/Map, visual history, per-state retries/timeouts). Standard workflows are durable (up to ~1 year). Express trades durability/history for high throughput and lower cost.
- **Choreography** = services publish/subscribe events; no central conductor; each service reacts to events it cares about.  
  - **AWS fit**: EventBridge (event bus + rules to route events to targets; decoupled pub/sub across AWS and SaaS).

**When to prefer**:  
- Business transaction with strict ordering, branching, retries, compensations, auditable history -> Step Functions.  
- Loose coupling, fan-out, many producers/consumers, cross-account routing -> EventBridge.

### 2) Sync vs Async
- **Sync** = API calls, low latency, request/response.  
  - API Gateway + Lambda/ECS; Step Functions Express sync can front APIs.
- **Async** = events/queues/streams with retries/backoff.  
  - EventBridge, SQS, SNS, Kinesis/MSK.

### 3) Stateless vs Stateful / Execution Duration
- **Stateless**: short-lived compute (ms to minutes) -> Lambda, Step Functions Express.  
- **Stateful/long-running**: hours to months -> Step Functions Standard (up to ~1 year), or Temporal for code-first long-lived processes.

### 4) Batch vs Streaming (Data movement)
- **Batch ETL**: AWS Glue (serverless Spark), EMR/EMR Serverless for more control.  
- **Streaming**: Kinesis/MSK + Lambda/Flink; orchestrate with Step Functions or choreograph via EventBridge.

### 5) Coupling vs Independence
- **Tight coordination** -> Step Functions.  
- **Independent teams/services** -> EventBridge.

### 6) Visibility and Control vs Flexibility and Scale
- **Visibility/control** -> Step Functions (centralized workflow view).  
- **Flexibility/scale** -> EventBridge (massive fan-out, lightweight routing).

### 7) Cost Model
- Step Functions: pay per state transition; Standard = durable, Express = high throughput cheaper.  
- EventBridge: pay per event on bus/rule matches.  
- Temporal: good for chatty, long-running workflows with developer-centric ergonomics.

## Step Functions vs EventBridge in one glance

```
Need end-to-end workflow, branching, retries, compensation?
-> Step Functions (Standard for long-lived; Express for high TPS short flows)

Need decoupled pub/sub routing between services/SaaS across accounts/regions?
-> EventBridge (rules, buses, targets; services react to events)

Often both: Step Functions emits events to EventBridge for observability or downstream reactions.
```

## Long-running “agent” processes
- Step Functions Standard handles long tails (up to ~1 year), good when most work is AWS services.  
- Temporal shines for long-lived logic in app code, durable timers, human-in-the-loop, sagas.

## ETL / “distributed vs serverless” lens
- Glue: serverless Spark ETL.  
- EMR: managed clusters for Spark/Hadoop with custom runtimes.  
- EMR Serverless: no cluster ops, same EMR semantics.

## Principle-based decision process (fast checklist)
1. Clarify interaction style (Step Functions vs EventBridge).  
2. Choose compute by duration/state (Lambda vs Step Functions vs Temporal).  
3. Pick data plane (Glue/EMR vs Kinesis/MSK).  
4. Design for failure (retries + idempotency).  
5. Control blast radius (buses, DLQs, retries).  
6. Observe everything (telemetry, histories, correlation IDs).  
7. Mind quotas/limits (Step Functions duration, history, etc.).

## Rules of Thumb
- Business process -> Step Functions. Ecosystem reactions -> EventBridge. Often both.  
- Avoid coding workflow engines yourself; use Step Functions or Temporal.  
- Don’t force all comms through orchestrator. Default to event choreography, orchestrate when needed.  
- ETL: Glue for standard serverless, EMR(-Serverless) for custom stacks.  
- Bake in idempotency, correlation IDs, DLQs, retries.

## Cheat-sheet diagram

```
[Producers] -> EventBridge (rules/buses) -> [Consumers]
                |                              |
                | emits events                 | decoupled teams
                v                              v
         Step Functions (Standard/Express) -> calls AWS services (Lambda, ECS, Glue, Batch, SageMaker)
                ^                                          |
                | workflow history, retries, saga          | data/ML jobs
                +------------------------------------------+
```
