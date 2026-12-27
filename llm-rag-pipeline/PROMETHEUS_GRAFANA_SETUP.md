# <span style="color:hsl(30,80%,58%)">Observability Setup — Prometheus, Grafana, Tempo, Loki</span>

This service ships a full observability stack mirroring `llm-gateway`:
**metrics** (Prometheus), **traces** (Tempo), **logs** (Loki), visualised in **Grafana**.

<a id="1-start-the-stack"></a>
## <span style="color:hsl(168,80%,58%)">1. <a name="h-01-start-the-stack"><img src="images/icons/heading/PROMETHEUS_GRAFANA_SETUP/01-start-the-stack.svg" height="36" align="middle" alt="Start the stack"></a></span>

```bash
docker compose -f docker-compose.postgres.yml up -d --wait
docker compose up -d
```

This starts Postgres, Redis, RedisInsight, Prometheus, Grafana, Tempo and Loki.
The RAG application itself runs on the **host** (port `8081`), so Prometheus scrapes it at
`host.docker.internal:8081` (see `observability/prometheus.yml`).

<a id="2-run-the-app"></a>
## <span style="color:hsl(305,80%,58%)">2. <a name="h-02-run-the-app"><img src="images/icons/heading/PROMETHEUS_GRAFANA_SETUP/02-run-the-app.svg" height="36" align="middle" alt="Run the app"></a></span>

```bash
export OPENAI_API_KEY=sk-...          # used only for embeddings (required at startup)
./mvnw -pl llm-rag-pipeline spring-boot:run   # from the llm-rag root
```

<a id="3-endpoints"></a>
## <span style="color:hsl(83,80%,58%)">3. <a name="h-03-endpoints"><img src="images/icons/heading/PROMETHEUS_GRAFANA_SETUP/03-endpoints.svg" height="36" align="middle" alt="Endpoints"></a></span>

<img src="images/tables/PROMETHEUS_GRAFANA_SETUP/endpoints.webp" width="700" alt="Table: Endpoints (App health, Prometheus scrape, Prometheus UI, Grafana, Tempo (traces), Loki (logs))">

<details><summary>Table as text (to search, copy and use the links)</summary>

<!-- title: Endpoints -->
| What              | URL                                       |
|-------------------|-------------------------------------------|
| App health        | http://localhost:8081/actuator/health     |
| Prometheus scrape | http://localhost:8081/actuator/prometheus |
| Prometheus UI     | http://localhost:9090                     |
| Grafana           | http://localhost:3000  (admin / admin)    |
| Tempo (traces)    | queried via Grafana                       |
| Loki (logs)       | queried via Grafana                       |

</details>

<a id="4-grafana"></a>
## <span style="color:hsl(220,80%,58%)">4. <a name="h-04-grafana"><img src="images/icons/heading/PROMETHEUS_GRAFANA_SETUP/04-grafana.svg" height="36" align="middle" alt="Grafana"></a></span>

Datasources (Prometheus, Tempo, Loki) and the **LLM RAG Pipeline** dashboard are
auto-provisioned from `observability/grafana/provisioning/`. Open Grafana →
Dashboards → *LLM RAG Pipeline* folder. The starter dashboard includes:

- HTTP request rate & p95 latency (`http_server_requests_*`)
- Retrieval latency p95 (`rag_retrieval_seconds_*`)
- JVM heap usage
- Retrieval quality from the last eval run (`rag_eval_mrr`, `rag_eval_context_precision`,
  `rag_eval_precision_at_k`, `rag_eval_recall_at_k`) — refreshed by `POST /api/admin/eval/run`

<a id="5-tracing--log-correlation"></a>
## <span style="color:hsl(358,80%,58%)">5. <a name="h-05-tracing-log-correlation"><img src="images/icons/heading/PROMETHEUS_GRAFANA_SETUP/05-tracing-log-correlation.svg" height="36" align="middle" alt="Tracing &amp; log correlation"></a></span>

`management.tracing.sampling.probability=1.0` samples every request and exports spans to
Tempo over OTLP (`http://localhost:4318`). JSON logs carry `traceId`/`spanId`, and the
Loki datasource is configured with a derived field so you can jump **log → trace** in Grafana.

<a id="tuning"></a>
## <span style="color:hsl(135,80%,58%)"><a name="h-00-tuning"><img src="images/icons/heading/PROMETHEUS_GRAFANA_SETUP/00-tuning.svg" height="36" align="middle" alt="Tuning"></a></span>

- Reduce trace volume in production by lowering `management.tracing.sampling.probability`.
- Point `OTEL_EXPORTER_OTLP_ENDPOINT` at a remote collector if not using the local Tempo.
