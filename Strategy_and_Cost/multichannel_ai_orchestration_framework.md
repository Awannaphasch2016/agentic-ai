
# Multi-Channel AI Orchestration Framework (AWS + OpenRouter + OpenSearch + Neo4j)

This document describes a reference architecture and project skeleton for building a scalable,
multi-channel AI system answering customer service queries with 2-10s latency targets.

---

## 1. Multi-channel request routing graph

```
[LINE/Discord/Slack/M365] -> [Ingress API] -> [Auth+RateLimit] -> [Router]
                                                    |
                                                    v
                                                [Session KV]
                                                    |
                                                    v
                                      +-------------+--------------+
                                      |                            |
                              [Known-answer cache]          [Intent Classifier]
                                   (semantic)                       |
                                      |                             v
                   cache hit -> [Answer -> format -> reply]   [Choose Subgraph]
                                                              /       |        \
                                                     [FAQ/RAG]   [Tool-Use]  [Escalate]
                                                        |           |          |
                                                  [Retrieve+Rerank] |     [Human handoff]
                                                        |           |
                                                    [Synthesize]    +--> [Long job enqueue]
                                                        |                     |
                                                        v                     v
                                                  [Eval+Telemetry]       [Worker/Agent]
                                                        |                     |
                                                        v                     v
                                                   [Reply + Log]         [Callback event]
```

---

## 2. Component choices and defaults

- **Orchestration:** in-process for 2-5s flows; EventBridge/SQS for long jobs.
- **Frameworks:** DSPy for simple fast chains; LangGraph for tool workflows (choose per intent).
- **Models:** via OpenRouter (small for FAQ, mid for tool-use, large for synthesis).
- **Retrieval:** OpenSearch (BM25 + vector); Neo4j GraphRAG enrichment for entity/procedural Qs.
- **Storage:** S3 for docs/blobs; DynamoDB/Redis for locks, rate limits, and semantic cache.
- **Evaluation:** LangFuse/LangSmith for traces; RAGAS for retrieval quality.

---

## 3. Latency budget (target p95 <= 5s)

- Transport + auth: 100-200ms
- Cache check: <20ms
- Retrieval: 60-150ms
- Rerank: 80-200ms
- Graph hop (optional): 40-120ms
- Synthesis: 0.8s - 2.5s
- Post-formatting: <40ms

---

## 4. Scaling phases

**Phase A (10 users):** Single ECS Fargate service, small OpenSearch + Neo4j Aura Free, Redis t4g.small.  
**Phase B (100-1,000 users):** Split services, provisioned concurrency, multi-node OpenSearch, Redis cluster.  
**Phase C (10,000+ users):** Multi-AZ, shard OpenSearch, reranker microservice, blue/green deploy.

---

## 5. Ops and guardrails

- Idempotency keys for every request.
- Retries with jitter, DLQs for SQS, Catch/Retry for Step Functions.
- Correlation IDs across logs/traces.
- Schema versioning for events.
- Observability: traces in LangFuse, metrics in CloudWatch/Prometheus.

---

## 6. Concrete dispatcher pseudocode

```
if is_duplicate(idempotency_key): return cached_result
if semantic_cache_hit(q, tenant): return cached_answer

intent = classify(q)
if intent in {"faq","policy"}:
    ctx = retrieve_opensearch(q, k=8)
    if need_graph_hop(q, ctx): ctx = enrich_with_neo4j(ctx)
    answer = synthesize_small_or_mid_model(q, ctx, timeout=3s)
    return format_for_channel(answer)

if intent == "tool_use":
    if requires_long_job(q):
        job_id = enqueue_sqs(q); return ack_with_status(job_id)
    else:
        plan = plan_tools(q); result = execute_tools(plan)
        answer = synthesize_mid_model(q, result, timeout=4s)
        return answer

if intent == "escalate":
    ticket_id = create_ticket(q, user_context)
    return escalate_to_human(ticket_id)
```

---

## 7. FastAPI Project Skeleton

```
project_root/
├── app/
│   ├── main.py               # FastAPI entrypoint
│   ├── deps.py               # shared dependencies (auth, rate limits, cache)
│   ├── routers/
│   │   ├── line.py           # LINE webhook handler
│   │   ├── discord.py        # Discord bot endpoints
│   │   ├── slack.py          # Slack event handler
│   │   ├── m365.py           # Microsoft 365 chat connector
│   │   ├── common.py         # shared response formatting
│   ├── pipelines/
│   │   ├── dispatcher.py     # intent routing, calls DSPy/LangGraph pipelines
│   │   ├── rag_pipeline.py   # retrieval + synthesis logic
│   │   ├── tool_pipeline.py  # tool-use orchestration
│   │   ├── escalate.py       # human handoff logic
│   ├── services/
│   │   ├── opensearch.py     # retrieval client
│   │   ├── neo4j.py          # graph queries
│   │   ├── openrouter.py     # model calls
│   │   ├── cache.py          # redis/semantic cache
│   │   ├── queue.py          # SQS enqueue/dequeue
│   │   ├── eval.py           # LangFuse/LangSmith hooks
│   └── utils/
│       ├── idempotency.py
│       ├── logging.py
│       ├── config.py
├── tests/
│   ├── test_routing.py
│   ├── test_retrieval.py
│   ├── test_integration.py
├── requirements.txt
├── Dockerfile
└── README.md
```

---

## 8. Minimum viable configs

- **API**: FastAPI on ECS Fargate behind ALB, OAuth/JWT middleware.  
- **Cache**: Redis (ElastiCache) for semantic + rate limiting.  
- **Search**: OpenSearch vector index, nightly batch ingest from S3.  
- **Graph**: Neo4j Aura (simple schema: Product, Issue, Step).  
- **Queue**: SQS for long jobs, EventBridge for ingestion schedules.  
- **Eval**: LangFuse SDK, nightly RAGAS eval on sampled queries.

---
